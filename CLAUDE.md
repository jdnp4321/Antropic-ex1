# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server
npm run dev           # http://localhost:3000

# Tests
npm test              # run all tests
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx  # single test file

# Database
npx prisma migrate dev    # apply new migrations
npx prisma generate       # regenerate client after schema changes
npm run db:reset          # wipe and re-migrate (destructive)

# Build / lint
npm run build
npm run lint
```

> **Windows note:** Scripts use `cross-env` to set `NODE_OPTIONS=--require ./node-compat.cjs`. Run commands via npm scripts, not directly with `next dev`.

## Environment

`.env` at the project root. The only required variable:

```
ANTHROPIC_API_KEY="sk-ant-..."   # optional — falls back to MockLanguageModel if empty
```

`JWT_SECRET` can also be set; defaults to `"development-secret-key"` if absent.

## Architecture

**UIGen** is an AI-powered React component generator. Users describe a component in a chat interface; Claude generates/edits files in a virtual (in-memory) file system; the result is compiled and rendered live in an iframe preview — no files are ever written to disk.

### Request flow

1. **Browser** sends `POST /api/chat` with `{ messages, files, projectId? }`.
2. **`src/app/api/chat/route.ts`** reconstructs the `VirtualFileSystem` from the serialized `files` payload, calls `streamText` (Vercel AI SDK) with two tools, and streams the response back.
3. **Tools** operate on the `VirtualFileSystem` instance:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view/create/edit files via string replacement, mimicking Claude's text editor tool.
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete files.
4. On finish, if `projectId` is provided and the user is authenticated, the updated file system and message history are persisted to SQLite via Prisma.
5. **`PreviewFrame`** (`src/components/preview/PreviewFrame.tsx`) receives updated files via React context, transpiles JSX with `@babel/standalone`, builds an import map, and injects the result into a sandboxed iframe.

### Key abstractions

| Module | Purpose |
|---|---|
| `src/lib/file-system.ts` | `VirtualFileSystem` class — in-memory tree of `FileNode`s. Serializes/deserializes to plain objects for transport. |
| `src/lib/provider.ts` | `getLanguageModel()` — returns `anthropic("claude-haiku-4-5")` when `ANTHROPIC_API_KEY` is set, otherwise returns `MockLanguageModel` which streams static component templates. |
| `src/lib/auth.ts` | JWT-based sessions stored in an `httpOnly` cookie. `server-only` import prevents use in client components. |
| `src/lib/prompts/generation.ts` | System prompt for the AI, injected as the first message with `cacheControl: ephemeral`. |
| `src/lib/transform/jsx-transformer.ts` | Transpiles the virtual file system into an iframe-renderable HTML page using Babel standalone + import maps. |
| `src/lib/contexts/file-system-context.tsx` | React context that holds the live `VirtualFileSystem` and exposes a `refreshTrigger` to re-render the preview. |

### Data model (Prisma / SQLite)

- `User` — email + bcrypt password, owns many `Project`s.
- `Project` — stores `messages` (JSON array) and `data` (serialized `VirtualFileSystem`) as JSON strings. `userId` is nullable, support[text](vscode-webview://0onvt47nd31gmcte63ihsdaicrsugktm4f2lg8ldll2bmbaj31au/index.html?id%3D19c5e990-9aaf-44fd-99e9-1bbde9e0283a%26parentId%3D1%26origin%3D40606692-cdf9-471f-8741-326504ddef13%26swVersion%3D4%26extensionId%3DAnthropic.claude-code%26platform%3Delectron%26vscode-resource-base-authority%3Dvscode-resource.vscode-cdn.net%26parentOrigin%3Dvscode-file%3A%2F%2Fvscode-app%26purpose%3DwebviewView%26session%3D7a2acf9f-1f53-4186-9c03-62b82f903a62)ing anonymous projects.

### Auth

Unauthenticated users can generate components but projects are not saved. Sign-up/sign-in uses bcrypt + JWT. The `middleware.ts` handles route protection.

### Testing

Tests use Vitest + `@testing-library/react` + jsdom. Test files live in `__tests__/` directories adjacent to the components they cover.
