# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup
npm run setup          # Install deps + Prisma generate + migrate

# Development
npm run dev            # Next.js dev server with Turbopack
npm run build          # Production build
npm run lint           # ESLint
npm run test           # Vitest (run all tests)
npx vitest run <file>  # Run a single test file

# Database
npx prisma migrate dev # Apply migrations
npm run db:reset       # Reset database (destructive)
```

The `NODE_OPTIONS='--require ./node-compat.cjs'` prefix is handled automatically by npm scripts.

Set `ANTHROPIC_API_KEY` in `.env` for real AI responses; without it the app falls back to a `MockLanguageModel` that generates a static demo component.

## Architecture

UIGen is a Next.js 15 App Router app. Users describe React components in a chat; Claude generates them using tool calls; the output is previewed live in an iframe — all without writing to disk.

### Core Data Flow

1. **Chat → API**: User message hits `/api/chat/route.ts`, which reconstructs a `VirtualFileSystem` from the serialized project state, then streams a response from Claude (or mock) using Vercel AI SDK.

2. **Tool Calls → VFS**: Claude uses two tools to build the file system:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`): view/create/edit files via string replacement
   - `file_manager` (`src/lib/tools/file-manager.ts`): rename/delete files

3. **VFS → Preview**: `FileSystemContext` holds the in-memory `VirtualFileSystem`. When files change, `PreviewFrame` picks up the entry point (App.jsx, index.jsx, etc.), transforms JSX to JS via Babel Standalone, builds an import map pointing to esm.sh CDN, and renders the result in a sandboxed iframe.

4. **Persistence**: On stream completion, `/api/chat` saves the serialized VFS and messages to SQLite (Prisma) if the user is authenticated.

### Key Modules

| Path | Purpose |
|------|---------|
| `src/lib/file-system.ts` | `VirtualFileSystem` — Map-based in-memory tree; all file operations; serialize/deserialize for DB |
| `src/lib/transform/jsx-transformer.ts` | Babel JSX transform + import map + HTML shell for iframe preview |
| `src/lib/contexts/file-system-context.tsx` | React context wrapping VFS; exposes CRUD + `refreshTrigger` |
| `src/lib/contexts/chat-context.tsx` | Wires `useAIChat` (ai-sdk) to the file system context; handles tool results |
| `src/lib/auth.ts` | JWT session (HS256, httpOnly cookie, 7-day expiry) |
| `src/lib/provider.ts` | Returns `anthropic('claude-haiku-4-5')` or `MockLanguageModel` based on env |
| `src/lib/prompts/generation.tsx` | System prompt injected into every chat request |
| `src/app/api/chat/route.ts` | Streaming chat endpoint; ephemeral cache hint on system prompt |
| `src/middleware.ts` | JWT verification for `/api/projects` and `/api/filesystem` |
| `src/actions/` | Server actions for auth (bcrypt + session) and project CRUD |

### UI Layout (`src/app/main-content.tsx`)

Three-panel layout via `ResizablePanel`:
- **Left (35%)**: `ChatInterface` (messages + input)
- **Right (65%)**: Tabs — **Preview** (`PreviewFrame` iframe) | **Code** (`FileTree` + `CodeEditor` Monaco)

### Database

SQLite via Prisma. Schema at `prisma/schema.prisma`. Two models:
- `User`: email + bcrypt password
- `Project`: name, JSON `messages`, JSON `data` (serialized VFS), belongs to User

Generated client outputs to `src/generated/prisma`.

### UI Components

shadcn/ui ("new-york" style) primitives live in `src/components/ui/`. Feature components are grouped under `src/components/chat/`, `src/components/editor/`, `src/components/preview/`, and `src/components/auth/`.
