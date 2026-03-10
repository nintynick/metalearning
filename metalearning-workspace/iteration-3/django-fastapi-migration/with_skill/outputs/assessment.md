# Metalearning Assessment: Django REST Framework to FastAPI Migration

## Phase 1: Task Classification

- **Task type:** Framework migration (incremental rewrite, not a port)
- **Domains:** Django ORM, Django REST Framework, FastAPI, Pydantic, async Python, PostgreSQL, authentication architecture
- **Domain structure:** Mixed. FastAPI routing is *kind* (tight feedback loops, clear errors). Auth migration is *wicked* (silent failures, security gaps surface late). ORM replacement decisions are *wicked* (downstream consequences unclear until integration).
- **Stakes:** High. Production API with auth -- broken migration means downtime or security holes.

## Phase 2: Knowledge Inventory

| Domain | Rating | Basis |
|---|---|---|
| Django ORM / Models | Proficient+ | Fast-path. Can generate query patterns, explain prefetch vs select_related tradeoffs, predict N+1 scenarios. |
| Django REST Framework | Proficient+ | Fast-path. Serializers, ViewSets, permission classes, throttling -- deep familiarity. |
| FastAPI routing & deps | Proficient+ | Fast-path. Can author Depends() chains, explain DI resolution order, predict startup validation errors. |
| Pydantic v2 models | Proficient | Can explain model_validator vs field_validator, ConfigDict changes. Minor uncertainty on edge cases in v2's strict mode with ORM objects. |
| Async Python + SQLAlchemy | Competent | Can write async endpoints and know asyncpg basics. **Gap:** async SQLAlchemy session lifecycle patterns (scoped sessions, middleware-based injection) -- I know the concepts but may mis-sequence the session teardown. |
| Django auth -> FastAPI auth | **Advanced Beginner** | **DANGER ZONE.** I know the components (JWT, OAuth2PasswordBearer, password hashing) but the *specific migration path* -- preserving Django's password hash format (`pbkdf2_sha256`), session-to-token cutover strategy, middleware equivalents for `login_required` -- is territory where I could confidently produce subtly wrong code. |
| PostgreSQL | Proficient+ | Fast-path. Connection pooling, migrations, constraints. |

## Phase 3: Dunning-Kruger Defense Checks

1. **Version Check** -- Must inspect `requirements.txt` / `pyproject.toml` before writing anything. FastAPI >=0.100 changed annotated dependency syntax. Pydantic v1 vs v2 changes serialization entirely. Django version determines ORM features available during coexistence period.

2. **Similar-But-Different** -- DRF `Serializer` != Pydantic `BaseModel`. DRF serializers handle validation *and* DB writes; Pydantic models are pure validation. Risk of cargo-culting `serializer.save()` patterns into Pydantic where they don't belong. Also: DRF's `permission_classes` are class-based; FastAPI's `Depends()` is functional -- different composition model.

3. **Convention Check** -- Have not read `src/api/views.py` or any file in this codebase. Don't know if they use ViewSets, APIViews, or function-based views. Don't know their serializer patterns, custom permissions, or middleware stack. **Must read before writing.**

4. **Recency Check** -- FastAPI is actively developed. Pydantic v2 (July 2023) was a breaking rewrite. SQLAlchemy 2.0 changed the async story. My training data covers these but edge-case APIs may have shifted.

5. **Composition Check** -- Django ORM + FastAPI is an unusual combo (most FastAPI projects use SQLAlchemy). If the plan is to keep Django ORM during migration, I need to verify that synchronous Django ORM calls inside async FastAPI endpoints are handled correctly (`sync_to_async`, thread pool executors, or running endpoints as `def` not `async def`).

## Phase 4: Investigation Plan

**Must-know (blocking):**
- [ ] Read `requirements.txt` / `pyproject.toml` -- get exact versions of Django, DRF, and target FastAPI/Pydantic
- [ ] Read `src/api/views.py` -- understand current endpoint patterns, how many are CRUD vs custom logic
- [ ] Read auth setup -- `settings.py` (AUTH_USER_MODEL, auth backends, middleware), any custom auth classes in the API
- [ ] Clarify with user: is this a **coexistence migration** (Django + FastAPI side by side) or a **full replacement**? This changes everything about the ORM and auth strategy.

**Should-know (unblocks quality):**
- [ ] Read 2-3 serializer files to understand validation complexity
- [ ] Check for signals, middleware, or custom managers that endpoints depend on implicitly
- [ ] Check if there are existing tests to guide correctness validation

**Ask the user:**
- Coexistence vs full replacement?
- Target ORM: keep Django ORM (via `sync_to_async`) or migrate to SQLAlchemy?
- Auth strategy: JWT tokens, or preserve session auth during transition?

## Phase 5: Verdict

**YELLOW LIGHT.** I can do this migration, but I should not start writing converted endpoints yet.

The auth migration path is in my danger zone, and I haven't read a single file in this codebase. Writing code now would mean pattern-matching from generic Django/FastAPI knowledge rather than from *this project's* actual structure -- exactly the kind of confident-but-wrong output the assessment is designed to prevent.

**Transition to action -- here is what I will do next:**

1. Read `requirements.txt` or `pyproject.toml` for dependency versions (30 seconds)
2. Read `src/api/views.py` to inventory endpoint patterns (1 minute)
3. Read auth-related config and any custom permission classes (1 minute)
4. Ask you the three clarifying questions above
5. Then begin conversion, starting with the simplest CRUD endpoints (no auth coupling) to establish the pattern before tackling auth-dependent routes
