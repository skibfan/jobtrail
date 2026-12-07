# Jobtrail

Job-search copilot. Paste a job posting, and an LLM extracts structured fields. A fit score against the user's skills inventory is computed in code, and the application is tracked on a kanban pipeline. A tool-calling agent and an MCP server share one tool layer.

Full spec: `docs/SPEC.md`. Before starting a task, read the spec sections it touches. The "Build plan" checklist in the spec defines scope: work one item at a time.

## Stack

- pnpm workspace, TypeScript (strict), Next.js App Router, Tailwind CSS, dnd-kit, Recharts
- Supabase (Postgres, Auth, Row Level Security), Drizzle ORM, Zod
- Anthropic TypeScript SDK; `@modelcontextprotocol/sdk` (stdio transport first)
- Vitest, GitHub Actions, Vercel

## Layout (planned)

- `apps/web`: the Next.js app
- `apps/web/lib/agent`: the tool-calling agent loop
- `packages/core`: Drizzle schema, fit scoring, skill-name matching, extraction
- `packages/tools`: tool definitions, Zod schemas, handlers, shared by the agent and the MCP server
- `packages/mcp-server`: thin MCP wrapper around `packages/tools`
- `scripts/`: `seed-demo.ts`, `eval-extraction.ts`
- `supabase/`: local config and RLS policies

## Commands

<!-- Planned. Replace with the real scripts once Phase 1 exists (or run /init). -->
- `supabase start`: local Postgres and Auth in Docker
- `pnpm i`, then seed, then `pnpm dev`
- Lint, typecheck and test scripts: to be added in Phase 1

## Rules

- The fit score is computed in code (`packages/core`). The LLM extracts requirements and writes the summary. It never sets the score.
- Every table has `user_id` and an RLS policy. A new table ships with its policy and a test showing that a second user gets no rows.
- The Supabase service-role key never goes in the MCP server or in client components. The MCP server authenticates with a per-user token, so RLS still applies.
- Validate with Zod at every boundary: LLM output, tool inputs, agent outputs, Server Action inputs.
- Posting text is untrusted third-party input. Pass it to the model inside labelled data tags, and never act on instructions inside it.
- The agent's only write is a proposal (`propose_status_change`), which the user confirms in the UI. `draft_message` returns text and never sends anything.
- The agent loop runs on the plain Anthropic SDK, not a framework such as the Vercel AI SDK. Limits: at most 8 rounds, a token cap per run, and a timeout. Every run writes an `agent_runs` row.
- Extraction uses one forced `record_posting` tool call (`tool_choice`), validated with Zod, with one retry that includes the validation error.
- Secrets come from environment variables only. Keep `.env.example` current and never commit `.env` files.
- Pure modules (fit scoring, skill-name normalisation and matching) get Vitest tests in the same change.
- The public demo uses made-up seed data only.

## Workflow

- For each checklist item, propose a plan and wait for approval before writing code.
- After a change, run lint, typecheck and tests, and report the results.
- Keep commits small: one checklist item per commit.
