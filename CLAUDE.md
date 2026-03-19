# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (installs deps, generates Prisma client, runs migrations)
npm run setup

# Development (Windows — uses cross-env for NODE_OPTIONS)
npm run dev

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Lint
npm run lint

# Reset database
npm run db:reset

# After schema changes
npx prisma migrate dev
npx prisma generate
```

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY`. Without it the app runs with a `MockLanguageModel` that returns static components (counter/card/form depending on prompt keywords). Max steps is reduced to 4 in mock mode vs 40 with a real key.

`JWT_SECRET` defaults to `"development-secret-key"` if unset.

## Architecture

### Request flow

1. User types a prompt → `ChatContext` (via Vercel AI SDK `useChat`) streams to `POST /api/chat`
2. The route reconstructs a `VirtualFileSystem` from the serialized `files` payload, calls `streamText` with two tools, and streams back
3. On each tool call response, `FileSystemContext.handleToolCall()` applies mutations to the in-memory VFS on the client
4. `PreviewFrame` re-renders the iframe on every `refreshTrigger` increment by generating a full HTML blob with an import map

### Virtual File System (`src/lib/file-system.ts`)

`VirtualFileSystem` is a tree of `FileNode` objects (files/dirs) held in a `Map<path, FileNode>`. It is **never written to disk**. Two separate instances exist simultaneously:
- **Server-side**: reconstructed per-request in `route.ts` from JSON, mutated by tool calls, then serialized back to the DB
- **Client-side**: held in `FileSystemContext`, mutated by `handleToolCall` as streaming tool calls arrive

Serialization uses `serialize()` → `Record<string, FileNode>` (strips `Map` children). Deserialization uses `deserializeFromNodes()`.

### AI Tools (`src/lib/tools/`)

- **`str_replace_editor`**: Anthropic-style editor supporting `create`, `str_replace`, and `insert` commands. Operates on the server-side VFS.
- **`file_manager`**: Supports `rename` and `delete`. Also operates on the server-side VFS.

The client mirrors these mutations via `handleToolCall` in `FileSystemContext`.

### Preview (`src/components/preview/PreviewFrame.tsx`)

Uses `@babel/standalone` (via `src/lib/transform/jsx-transformer.ts`) to transpile JSX/TSX files in-browser. Builds an ES module import map as blob URLs, injects extracted CSS, and sets `iframe.srcdoc`. Entry point discovery order: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx` → `/src/App.jsx` → `/src/App.tsx` → first `.jsx/.tsx` found.

### Authentication (`src/lib/auth.ts`)

Server-only. JWT sessions via `jose` (HS256, 7-day expiry), stored in an `httpOnly` cookie named `auth-token`. Passwords hashed with bcrypt. `middleware.ts` protects `/[projectId]` routes — unauthenticated users are redirected to `/`.

### Database schema

The database schema is defined in `prisma/schema.prisma`. Reference it whenever you need to understand the structure of data stored in the database.

### Data persistence

- Authenticated users: projects saved to SQLite via Prisma on `onFinish` in the chat route. `messages` and `data` (serialized VFS) stored as JSON strings in the `Project` model.
- Anonymous users: work tracked in `localStorage` via `src/lib/anon-work-tracker.ts`.

### Provider / model selection (`src/lib/provider.ts`)

`getLanguageModel()` returns `anthropic("claude-haiku-4-5")` if `ANTHROPIC_API_KEY` is set, otherwise a `MockLanguageModel`. To change the model, edit the `MODEL` constant in that file.

### Contexts

- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`): wraps Vercel AI SDK `useChat`, exposes messages and handles routing tool calls from the stream to `FileSystemContext`
- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`): owns the client-side `VirtualFileSystem` instance, exposes CRUD operations, increments `refreshTrigger` on mutations to drive `PreviewFrame` updates

### Key path aliases

`@/` maps to `src/` (configured in `tsconfig.json`).
