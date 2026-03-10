# Adding WebSocket Support to an Express.js + Prisma API Server

## Approach Overview

The goal is to add real-time WebSocket support so that clients receive live updates whenever database records change. Here is the plan:

1. **Install dependencies** -- use the `ws` library (the most mature, low-level WebSocket library for Node.js) alongside Express, sharing the same HTTP server.
2. **Create a WebSocket server** that attaches to the existing Express HTTP server.
3. **Build a notification layer** that Prisma operations call into after mutations (create, update, delete).
4. **Implement channel-based subscriptions** so clients can subscribe to specific resource types or record IDs.
5. **Handle connection lifecycle** -- heartbeats, authentication, reconnection support.

---

## Step 1: Install Dependencies

```bash
npm install ws
npm install -D @types/ws
```

No additional framework is needed. The `ws` library is lightweight, production-proven, and works directly with Node's `http.Server`.

---

## Step 2: Create the WebSocket Manager

Create a new file at `/src/websocket.ts` that encapsulates all WebSocket logic:

```typescript
// /src/websocket.ts
import { WebSocketServer, WebSocket } from 'ws';
import { Server as HttpServer, IncomingMessage } from 'http';
import { URL } from 'url';

// Types for the event system
export interface DBChangeEvent {
  type: 'create' | 'update' | 'delete';
  model: string;
  id: string | number;
  data?: Record<string, unknown>;
  timestamp: string;
}

interface ClientSubscription {
  model: string;
  id?: string | number; // Optional: subscribe to a specific record
}

interface AuthenticatedWebSocket extends WebSocket {
  isAlive: boolean;
  userId?: string;
  subscriptions: ClientSubscription[];
}

// Message types from client to server
interface ClientMessage {
  action: 'subscribe' | 'unsubscribe' | 'ping';
  model?: string;
  id?: string | number;
}

export class WebSocketManager {
  private wss: WebSocketServer;
  private heartbeatInterval: NodeJS.Timer;

  constructor(server: HttpServer) {
    this.wss = new WebSocketServer({
      server,
      path: '/ws',
    });

    this.wss.on('connection', (ws: AuthenticatedWebSocket, req: IncomingMessage) => {
      this.handleConnection(ws, req);
    });

    // Heartbeat to detect broken connections (every 30s)
    this.heartbeatInterval = setInterval(() => {
      this.wss.clients.forEach((ws) => {
        const client = ws as AuthenticatedWebSocket;
        if (!client.isAlive) {
          client.terminate();
          return;
        }
        client.isAlive = false;
        client.ping();
      });
    }, 30_000);

    this.wss.on('close', () => {
      clearInterval(this.heartbeatInterval);
    });
  }

  private handleConnection(ws: AuthenticatedWebSocket, req: IncomingMessage): void {
    ws.isAlive = true;
    ws.subscriptions = [];

    // Extract auth token from query string or headers
    const url = new URL(req.url || '', `http://${req.headers.host}`);
    const token = url.searchParams.get('token') || req.headers['authorization'];

    // Optional: Authenticate the connection
    // If authentication is required, validate the token here
    // and set ws.userId accordingly. Reject if invalid:
    //
    // if (!token || !isValidToken(token)) {
    //   ws.close(4001, 'Unauthorized');
    //   return;
    // }
    // ws.userId = getUserIdFromToken(token);

    // Send a welcome message
    ws.send(JSON.stringify({
      type: 'connected',
      message: 'WebSocket connection established',
      timestamp: new Date().toISOString(),
    }));

    ws.on('pong', () => {
      ws.isAlive = true;
    });

    ws.on('message', (data) => {
      try {
        const message: ClientMessage = JSON.parse(data.toString());
        this.handleClientMessage(ws, message);
      } catch {
        ws.send(JSON.stringify({
          type: 'error',
          message: 'Invalid message format. Expected JSON.',
        }));
      }
    });

    ws.on('close', () => {
      ws.subscriptions = [];
    });

    ws.on('error', (err) => {
      console.error('[WebSocket] Client error:', err.message);
    });
  }

  private handleClientMessage(ws: AuthenticatedWebSocket, message: ClientMessage): void {
    switch (message.action) {
      case 'subscribe': {
        if (!message.model) {
          ws.send(JSON.stringify({ type: 'error', message: 'model is required for subscribe' }));
          return;
        }
        const subscription: ClientSubscription = { model: message.model };
        if (message.id !== undefined) {
          subscription.id = message.id;
        }
        // Avoid duplicate subscriptions
        const exists = ws.subscriptions.some(
          (s) => s.model === subscription.model && s.id === subscription.id
        );
        if (!exists) {
          ws.subscriptions.push(subscription);
        }
        ws.send(JSON.stringify({
          type: 'subscribed',
          model: subscription.model,
          id: subscription.id,
        }));
        break;
      }

      case 'unsubscribe': {
        if (!message.model) {
          ws.send(JSON.stringify({ type: 'error', message: 'model is required for unsubscribe' }));
          return;
        }
        ws.subscriptions = ws.subscriptions.filter(
          (s) => !(s.model === message.model && s.id === message.id)
        );
        ws.send(JSON.stringify({
          type: 'unsubscribed',
          model: message.model,
          id: message.id,
        }));
        break;
      }

      case 'ping': {
        ws.send(JSON.stringify({ type: 'pong', timestamp: new Date().toISOString() }));
        break;
      }

      default:
        ws.send(JSON.stringify({ type: 'error', message: `Unknown action: ${message.action}` }));
    }
  }

  /**
   * Broadcast a database change event to all clients subscribed to the
   * relevant model (and optionally a specific record ID).
   */
  public broadcast(event: DBChangeEvent): void {
    const message = JSON.stringify({
      type: 'db_change',
      ...event,
    });

    this.wss.clients.forEach((ws) => {
      const client = ws as AuthenticatedWebSocket;
      if (client.readyState !== WebSocket.OPEN) return;

      const isSubscribed = client.subscriptions.some((sub) => {
        if (sub.model !== event.model) return false;
        // If the subscription targets a specific ID, match it
        if (sub.id !== undefined && sub.id !== event.id) return false;
        return true;
      });

      if (isSubscribed) {
        client.send(message);
      }
    });
  }

  /**
   * Get the count of connected clients (useful for health checks).
   */
  public getClientCount(): number {
    return this.wss.clients.size;
  }

  /**
   * Gracefully shut down the WebSocket server.
   */
  public close(): void {
    clearInterval(this.heartbeatInterval);
    this.wss.close();
  }
}
```

---

## Step 3: Integrate with the Express Server

Modify `/src/server.ts` to attach the WebSocket server to the same HTTP server that Express uses. The key insight is that Express's `app.listen()` returns a `http.Server`, and we pass that to our `WebSocketManager`.

```typescript
// /src/server.ts
import express from 'express';
import { createServer } from 'http';
import { PrismaClient } from '@prisma/client';
import { WebSocketManager } from './websocket';

const app = express();
const prisma = new PrismaClient();

// Create an HTTP server from the Express app so we can share it with WebSocket
const server = createServer(app);

// Attach WebSocket support
const wsManager = new WebSocketManager(server);

// Make wsManager available to route handlers
app.set('wsManager', wsManager);

app.use(express.json());

// Health check endpoint that includes WebSocket client count
app.get('/health', (_req, res) => {
  res.json({
    status: 'ok',
    wsClients: wsManager.getClientCount(),
  });
});

// -------------------------------------------------------
// Example CRUD routes with WebSocket notifications
// -------------------------------------------------------

// GET /users
app.get('/users', async (_req, res) => {
  const users = await prisma.user.findMany();
  res.json(users);
});

// POST /users
app.post('/users', async (req, res) => {
  const user = await prisma.user.create({ data: req.body });

  // Notify all subscribers of the "user" model
  wsManager.broadcast({
    type: 'create',
    model: 'user',
    id: user.id,
    data: user,
    timestamp: new Date().toISOString(),
  });

  res.status(201).json(user);
});

// PUT /users/:id
app.put('/users/:id', async (req, res) => {
  const { id } = req.params;
  const user = await prisma.user.update({
    where: { id },
    data: req.body,
  });

  wsManager.broadcast({
    type: 'update',
    model: 'user',
    id: user.id,
    data: user,
    timestamp: new Date().toISOString(),
  });

  res.json(user);
});

// DELETE /users/:id
app.delete('/users/:id', async (req, res) => {
  const { id } = req.params;
  await prisma.user.delete({ where: { id } });

  wsManager.broadcast({
    type: 'delete',
    model: 'user',
    id,
    timestamp: new Date().toISOString(),
  });

  res.status(204).send();
});

// -------------------------------------------------------
// Start the server
// -------------------------------------------------------
const PORT = process.env.PORT || 3000;

server.listen(PORT, () => {
  console.log(`HTTP server listening on port ${PORT}`);
  console.log(`WebSocket server available at ws://localhost:${PORT}/ws`);
});

// Graceful shutdown
process.on('SIGTERM', async () => {
  console.log('SIGTERM received. Shutting down gracefully...');
  wsManager.close();
  await prisma.$disconnect();
  server.close(() => {
    process.exit(0);
  });
});

process.on('SIGINT', async () => {
  console.log('SIGINT received. Shutting down gracefully...');
  wsManager.close();
  await prisma.$disconnect();
  server.close(() => {
    process.exit(0);
  });
});
```

---

## Step 4: Optional -- Prisma Middleware for Automatic Notifications

If you want every Prisma mutation to automatically trigger WebSocket notifications without manually calling `wsManager.broadcast()` in every route handler, use Prisma middleware. Create `/src/prisma-ws-middleware.ts`:

```typescript
// /src/prisma-ws-middleware.ts
import { Prisma } from '@prisma/client';
import { WebSocketManager, DBChangeEvent } from './websocket';

/**
 * Prisma middleware that automatically broadcasts WebSocket events
 * for all create, update, and delete operations.
 */
export function createPrismaWSMiddleware(wsManager: WebSocketManager): Prisma.Middleware {
  return async (params: Prisma.MiddlewareParams, next: (params: Prisma.MiddlewareParams) => Promise<unknown>) => {
    const result = await next(params);

    // Map Prisma actions to our event types
    const actionMap: Record<string, DBChangeEvent['type'] | undefined> = {
      create: 'create',
      update: 'update',
      delete: 'delete',
      createMany: 'create',
      updateMany: 'update',
      deleteMany: 'delete',
    };

    const eventType = params.action ? actionMap[params.action] : undefined;

    if (eventType && params.model) {
      const model = params.model.toLowerCase();

      // For single record operations, extract the ID
      if (result && typeof result === 'object' && 'id' in result) {
        wsManager.broadcast({
          type: eventType,
          model,
          id: (result as { id: string | number }).id,
          data: result as Record<string, unknown>,
          timestamp: new Date().toISOString(),
        });
      } else {
        // For batch operations (createMany, updateMany, deleteMany),
        // broadcast a general model-level event
        wsManager.broadcast({
          type: eventType,
          model,
          id: '*',
          data: { batch: true, args: params.args },
          timestamp: new Date().toISOString(),
        });
      }
    }

    return result;
  };
}
```

Then register the middleware in your server setup:

```typescript
// In /src/server.ts, after creating prisma and wsManager:
import { createPrismaWSMiddleware } from './prisma-ws-middleware';

prisma.$use(createPrismaWSMiddleware(wsManager));
```

With this middleware in place, you can remove the manual `wsManager.broadcast()` calls from your route handlers -- every Prisma mutation will automatically emit a WebSocket event.

---

## Step 5: Client Usage Example

Here is how a frontend client would connect and subscribe:

```typescript
// Client-side usage
const ws = new WebSocket('ws://localhost:3000/ws');

ws.onopen = () => {
  console.log('Connected to WebSocket');

  // Subscribe to all user changes
  ws.send(JSON.stringify({
    action: 'subscribe',
    model: 'user',
  }));

  // Or subscribe to a specific user record
  ws.send(JSON.stringify({
    action: 'subscribe',
    model: 'user',
    id: 'user_123',
  }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);

  if (data.type === 'db_change') {
    // Handle the change
    switch (data.type) {
      case 'create':
        // Add new record to local state
        break;
      case 'update':
        // Update record in local state
        break;
      case 'delete':
        // Remove record from local state
        break;
    }
  }
};

ws.onclose = (event) => {
  console.log('Disconnected:', event.code, event.reason);
  // Implement reconnection logic here
};
```

### Reconnection with Exponential Backoff

```typescript
function connectWithRetry(url: string, maxRetries = 10): WebSocket {
  let retries = 0;

  function connect(): WebSocket {
    const ws = new WebSocket(url);

    ws.onopen = () => {
      retries = 0; // Reset on successful connection
      console.log('Connected');
    };

    ws.onclose = (event) => {
      if (event.code !== 1000 && retries < maxRetries) {
        const delay = Math.min(1000 * Math.pow(2, retries), 30000);
        retries++;
        console.log(`Reconnecting in ${delay}ms (attempt ${retries}/${maxRetries})...`);
        setTimeout(connect, delay);
      }
    };

    return ws;
  }

  return connect();
}
```

---

## Key Design Decisions

| Decision | Rationale |
|---|---|
| **`ws` library instead of Socket.IO** | Lighter weight, no extra protocol overhead, Node 18 has good native WebSocket support on the client side. Socket.IO adds fallback transports (long-polling) that are rarely needed in modern browsers. |
| **Shared HTTP server** | Avoids opening a second port. The WebSocket upgrade happens on the same port as the REST API, just at the `/ws` path. |
| **Channel-based subscriptions** | Clients only receive events for models they care about, reducing bandwidth and processing. |
| **Prisma middleware** | Centralizes the notification logic so every database mutation automatically emits events without manual broadcast calls in each route. |
| **Heartbeat (ping/pong)** | Detects and cleans up zombie connections that TCP keepalive might miss (e.g., client lost network without closing cleanly). 30-second interval is a reasonable default. |
| **Graceful shutdown** | Ensures WebSocket connections are properly closed and Prisma disconnects cleanly on SIGTERM/SIGINT. |

---

## Production Considerations

1. **Authentication**: Uncomment and implement the token validation in `handleConnection`. You can validate JWTs or session tokens passed via the `token` query parameter or `Authorization` header.

2. **Horizontal scaling**: If you run multiple server instances behind a load balancer, WebSocket clients connected to instance A will not receive events triggered on instance B. To solve this, use Redis Pub/Sub as a message bus between instances:
   - When a database change occurs, publish the event to a Redis channel.
   - Each server instance subscribes to that Redis channel and broadcasts to its local WebSocket clients.
   - The `ioredis` package works well for this.

3. **Rate limiting**: Consider limiting how frequently clients can send messages (subscriptions, pings) to prevent abuse.

4. **Message queuing**: For high-throughput scenarios, consider batching WebSocket messages (e.g., collect changes over a 100ms window, then send a single message with all changes).

5. **Selective data in events**: The `data` field in change events currently includes the full record. In production, you may want to strip sensitive fields or only include changed fields for updates.

6. **Load balancer configuration**: Ensure your load balancer supports WebSocket upgrades (sticky sessions or proper `Upgrade` header forwarding). For AWS ALB, WebSocket support works out of the box. For Nginx, add:
   ```nginx
   location /ws {
       proxy_pass http://backend;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
       proxy_set_header Host $host;
       proxy_read_timeout 86400;
   }
   ```

---

## Files Created/Modified Summary

| File | Action | Purpose |
|---|---|---|
| `/src/websocket.ts` | **New** | WebSocketManager class -- connection handling, subscriptions, broadcasting |
| `/src/prisma-ws-middleware.ts` | **New** | Prisma middleware for automatic event emission on mutations |
| `/src/server.ts` | **Modified** | Wrap Express app in `createServer()`, attach WebSocketManager, add graceful shutdown |
| `package.json` | **Modified** | Added `ws` and `@types/ws` dependencies |
