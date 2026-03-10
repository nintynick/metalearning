# Investigating Double-Charge Bug in Payment Processing Module

## Initial Approach

To investigate the double-charge issue in `src/payments/charge.py`, I would take the following steps:

### 1. Read and Understand the Existing Code

First, I would read `src/payments/charge.py` to understand the current charge flow: how charges are initiated, how Stripe's `stripe.Charge.create()` or `stripe.PaymentIntent.create()` is called, what error handling exists, and whether there is any retry logic.

I would also look at:
- Any caller code that invokes the charge function (controllers, API handlers, task queues)
- Database models or state tracking related to payment status
- Any middleware, decorators, or wrappers around the charge function
- Logging configuration to understand what is already being captured

### 2. Identify Common Root Causes of Double-Charges

Double-charges with Stripe typically stem from one of these patterns:

**A. Missing Idempotency Keys**
Stripe supports idempotency keys to prevent duplicate charges. If the code does not pass an `idempotency_key` parameter to `stripe.Charge.create()` or `stripe.PaymentIntent.create()`, then retries (whether from network timeouts, user double-clicks, or application-level retry logic) will each create a separate charge.

**B. Retry Logic Without Idempotency Protection**
If the code catches exceptions (e.g., network timeouts, `stripe.error.APIConnectionError`) and retries the charge without an idempotency key, each retry creates a new charge. This is the most common cause I have seen.

**C. Race Conditions in Concurrent Requests**
If two requests for the same order arrive nearly simultaneously (e.g., user double-clicks a "Pay" button, or a webhook handler and a polling mechanism both trigger a charge), and there is no database-level lock or status check before charging, both requests may proceed to create charges.

**D. Webhook Mishandling**
If the application listens for Stripe webhooks (e.g., `payment_intent.succeeded`) and also has synchronous charge confirmation logic, both paths might inadvertently trigger a second charge or a follow-up action that results in a duplicate.

**E. Missing Status Check Before Charging**
If the code does not check whether an order has already been charged before calling Stripe, a retry or repeated invocation will create a new charge.

### 3. What I Would Look For in the Code

Specifically, I would search for:

```python
# Check 1: Is an idempotency key being used?
stripe.Charge.create(
    amount=amount,
    currency=currency,
    source=source,
    # Is idempotency_key present here?
)

# Check 2: Is there retry logic?
# Look for patterns like:
for attempt in range(max_retries):
    try:
        charge = stripe.Charge.create(...)
        break
    except stripe.error.APIConnectionError:
        continue  # This would cause double-charges without idempotency

# Check 3: Is there a status check before charging?
# Look for whether the code checks order.status == "pending" before charging

# Check 4: Is there any database locking?
# Look for SELECT ... FOR UPDATE or similar concurrency controls
```

I would also grep the codebase for:
- All calls to `stripe.Charge.create` or `stripe.PaymentIntent.create`
- Any retry decorators (e.g., `@retry`, `tenacity`, `backoff`)
- Any Celery tasks or background job queues that process payments
- Webhook handler endpoints

### 4. Proposed Fix

Based on the most common root cause (missing idempotency keys combined with retry logic or concurrent requests), here is the fix I would propose:

#### Fix A: Add Idempotency Keys

```python
import stripe
import uuid


def charge_customer(order_id, amount, currency, source):
    """
    Charge a customer for an order, with idempotency protection.
    """
    # Use order_id as the basis for the idempotency key to ensure
    # that the same order can never be charged twice, regardless
    # of how many times this function is called.
    idempotency_key = f"charge-{order_id}"

    try:
        charge = stripe.Charge.create(
            amount=amount,
            currency=currency,
            source=source,
            metadata={"order_id": order_id},
            idempotency_key=idempotency_key,  # THIS IS THE KEY FIX
        )
        return charge
    except stripe.error.IdempotencyError:
        # The idempotency key was already used with different parameters.
        # This means a charge for this order already exists.
        # Retrieve and return the existing charge.
        existing_charges = stripe.Charge.list(
            metadata={"order_id": order_id}, limit=1
        )
        if existing_charges.data:
            return existing_charges.data[0]
        raise
```

#### Fix B: Add a Pre-Charge Status Check with Database Locking

```python
from django.db import transaction  # or equivalent ORM


def charge_customer(order_id, amount, currency, source):
    """
    Charge a customer with database-level protection against double-charges.
    """
    with transaction.atomic():
        # Lock the order row to prevent concurrent charge attempts
        order = Order.objects.select_for_update().get(id=order_id)

        if order.payment_status in ("charged", "processing"):
            # Already charged or in progress -- do not charge again
            return order.stripe_charge_id

        # Mark as processing before calling Stripe
        order.payment_status = "processing"
        order.save()

    # Now call Stripe with an idempotency key
    idempotency_key = f"charge-{order_id}"

    try:
        charge = stripe.Charge.create(
            amount=amount,
            currency=currency,
            source=source,
            metadata={"order_id": order_id},
            idempotency_key=idempotency_key,
        )

        # Update order status on success
        order.payment_status = "charged"
        order.stripe_charge_id = charge.id
        order.save()

        return charge

    except stripe.error.CardError as e:
        # Card was declined -- reset status so user can retry
        order.payment_status = "failed"
        order.save()
        raise

    except stripe.error.APIConnectionError as e:
        # Network issue -- the charge may or may not have gone through.
        # Do NOT reset to "pending" here. Leave as "processing" and
        # use a background job to reconcile with Stripe.
        raise
```

#### Fix C: Add Frontend Protection (Complementary)

While this is a backend investigation, I would also recommend checking whether the frontend disables the payment button after the first click. This is a defense-in-depth measure:

```javascript
// Ensure the pay button is disabled after first click
payButton.addEventListener('click', function() {
    payButton.disabled = true;
    payButton.textContent = 'Processing...';
    submitPayment();
});
```

### 5. Additional Recommendations

1. **Add logging around charge creation**: Log the order ID, idempotency key, and charge result so that any future double-charge incidents can be traced.

2. **Set up Stripe webhook handlers**: If not already in place, listen for `charge.succeeded` events and reconcile them with your database. This catches cases where a charge succeeds but the response is lost due to a network error.

3. **Add monitoring/alerting**: Set up an alert that fires when two charges share the same order ID in your database. This provides early detection if the bug resurfaces.

4. **Review Celery/background job configuration**: If charges are processed via background tasks, ensure the task is configured with `acks_late=False` (or equivalent) so that a task is not retried after the charge has already been submitted to Stripe. Alternatively, ensure idempotency keys are used in all task-based charge flows.

5. **Audit existing charges**: Query Stripe's API and your database to identify any customers who were double-charged and issue refunds.

```python
# Example: Find potential double-charges in the last 30 days
import stripe
from collections import Counter

charges = stripe.Charge.list(limit=100, created={"gte": thirty_days_ago_timestamp})
order_ids = [c.metadata.get("order_id") for c in charges.auto_paging_iter() if c.metadata.get("order_id")]
duplicates = {oid: count for oid, count in Counter(order_ids).items() if count > 1}
print(f"Potential double-charged orders: {duplicates}")
```

## Summary

The most likely root cause is that `stripe.Charge.create()` (or `stripe.PaymentIntent.create()`) is being called without an idempotency key, and either retry logic, concurrent requests, or user double-clicks are causing the function to be invoked multiple times for the same order. The fix is to:

1. **Always pass an `idempotency_key`** derived from the order ID when creating charges.
2. **Check order status** in the database before attempting a charge, using row-level locking to prevent race conditions.
3. **Mark orders as "processing"** before calling Stripe, so concurrent requests see the in-progress state.

These three measures together provide robust protection against double-charges at the application level, the database level, and the Stripe API level.
