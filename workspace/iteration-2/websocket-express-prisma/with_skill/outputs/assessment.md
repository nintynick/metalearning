# Metalearning Assessment: WebSocket Support for Express.js + Prisma Server

**Task**: Add WebSocket support to an existing Express.js API (`/src/server.ts`) so clients receive real-time updates when database records change. Node 18, Prisma ORM.

**Task type**: New feature (real-time layer on top of existing HTTP server)
**Domain structure**: Mixed. Express + WebSockets = kind domain (mature, well-documented). Prisma change detection = wicked-leaning (the "right" approach depends heavily on Prisma version and what change-detection mechanism is available or absent). Composition of the two = wicked (integration is the hard part).
**Stakes**: Medium. Additive feature on existing server -- unlikely to break existing REST endpoints if done correctly, but a bad WebSocket integration can destabilize the process, introduce memory leaks, or create race conditions.

---

## Phase 2: Knowledge Inventory

| Domain | Level | Key Concern | Path |
|--------|-------|-------------|------|
| TypeScript / Node 18 | Proficient | None | Fast |
| Express.js | Proficient | Verify version (v4 vs v5 matters for server setup) | Fast |
| `ws` library | Proficient | Standard WebSocket lib; verify project isn't using Socket.IO instead | Fast |
| HTTP server sharing (Express + WS) | Competent | Need to attach WS to the same HTTP server, not `app.listen()` directly | Fast |
| Prisma ORM | Competent | Can write queries, know middleware concept | Deep |
| Prisma change detection / events | Adv. Beginner | **Core risk.** Prisma does not have built-in DB change streams. `$use` middleware was deprecated. Prisma Pulse exists but is a paid cloud product. Need to verify what version is in use and what mechanism is viable. | Deep |
| This codebase | Novice | Never seen it; unknown architecture, patterns, existing middleware | Deep |

---

## Phase 3: Defense Checks

**Version Check -- FLAGGED.** Three critical unknowns:
- Prisma version: `$use` middleware was removed in Prisma 5.x. If on v4, middleware-based interception works. If on v5+, must use Prisma Client extensions (`$extends`) or query-level event wrappers. Prisma Pulse (real-time subscriptions) requires Prisma 5+ and a Prisma Data Platform account -- likely not what we want.
- Express version: v4 vs v5 changes how the HTTP server is created and shared with `ws`.
- `ws` vs `socket.io`: Need to check if a WebSocket library is already in `package.json`.

**Similar-But-Different -- FLAGGED.** Easy to pattern-match from "database triggers push events" (PostgreSQL LISTEN/NOTIFY, MongoDB change streams) to Prisma. But Prisma is an ORM abstraction layer -- it doesn't expose raw DB event streams. The change-detection strategy must be application-level (intercepting Prisma calls), not database-level, unless we bypass Prisma for the event part.

**Convention Check -- FLAGGED.** Haven't seen any files in this codebase. Don't know: how the Express app is exported, whether there's a separate `server.ts` vs `app.ts` split, error handling patterns, existing middleware stack, testing conventions.

**Recency Check -- FLAGGED.** Prisma evolves rapidly. The middleware API (`$use`) was removed in Prisma 5. Client extensions (`$extends`) replaced it. My training data may have stale patterns. Must verify against `package.json` before writing any Prisma interception code.

**Composition Check -- FLAGGED.** Express + `ws` on the same HTTP server is well-trodden. But Prisma mutation interception -> WebSocket broadcast is a custom integration. The specific pattern (intercept Prisma writes, serialize change events, broadcast to relevant WS clients) involves combining three systems in a way that has no single canonical example. Integration seams are where bugs hide.

---

## Phase 4: Investigation Plan

### Must-know before acting
1. **Read `package.json`** -- get exact versions of `express`, `prisma`, `@prisma/client`, and check for existing WS libraries (`ws`, `socket.io`, etc.)
2. **Read `/src/server.ts`** -- understand how the Express app is created, how it starts listening, and whether the HTTP server object is accessible
3. **Read `prisma/schema.prisma`** -- understand data models to know what "record changes" means (which models, which operations)
4. **Check Prisma client instantiation** -- find where `PrismaClient` is created; determine if `$extends` or `$use` is already in play

### Should-know for quality
5. Read 2-3 route files to learn codebase conventions (error handling, response format, middleware patterns)
6. Check if there's an existing event/pub-sub system (e.g., EventEmitter, Redis pub/sub)
7. Check `tsconfig.json` for module system and strictness settings

### Ask the user
8. Which models/operations should trigger real-time updates? (All writes? Specific tables?)
9. Should clients subscribe to specific record types, or receive all changes?
10. Any authentication/authorization requirements for WS connections?
11. Is horizontal scaling a concern? (Multiple server instances = need external pub/sub like Redis)

---

## Phase 5: Verdict

**Yellow light** -- I am confident on Express, TypeScript, and WebSocket server setup. The dangerous gap is Prisma change detection: the right approach depends entirely on the Prisma version in `package.json`, and I cannot reliably distinguish v4-era patterns (`$use` middleware) from v5-era patterns (`$extends` with query component) without checking. Getting this wrong means writing code against a deprecated or nonexistent API.

**Transition to action**: Let me start by reading `package.json` and `/src/server.ts` to resolve the version and architecture questions. Once I know the Prisma version, I can commit to the right interception strategy and start building.
