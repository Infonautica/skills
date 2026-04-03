---
name: proceed
description: Read a HANDOFF.md file from a previous session and deeply learn the codebase context by reading all referenced files, then present a human-readable summary.
---

Pick up context from a previous coding session by reading and deeply understanding the HANDOFF.md file and all code it references.

## Step 1 — Find the handoff file

Look for `HANDOFF.md` in the current working directory (`pwd`). If not found, check the repo root (`git rev-parse --show-toplevel`).

If no `HANDOFF.md` is found in either location, tell the user and stop.

## Step 2 — Read the handoff file

Read `HANDOFF.md` in full. Extract:

1. The **Overview** — what the feature/change is about
2. The **Files to Browse First** list
3. All **Code References** organized by category (schemas, resolvers, services, helpers, components, config, tests)
4. **Key Decisions & Context**
5. **Open Items**

## Step 3 — Deep-read the codebase

Use subagents to read the referenced code files **in parallel**. Launch one subagent per category grouping (or per batch of ~5 files if a category is large). Each subagent should:

- Read each file listed in its batch
- For each file, find and understand the specific functions, types, or components named in the handoff
- Note how pieces connect: what calls what, what depends on what, data flow from schema → resolver → service → repository

Prioritize the "Files to Browse First" list — these must all be read. Then read remaining files from the Code References sections.

For each subagent, provide the full list of files and the specific function/type names to look for from the handoff. Ask the subagent to return:
- A short summary of what each file does in the context of this feature
- The key functions/types and their signatures
- How they connect to other referenced files (imports, calls, data flow)

## Step 4 — Present what you learned

After all subagents complete, synthesize their findings and present a comprehensive summary to the user. Structure it as:

### Feature Overview
Restate the overview from the handoff in your own words, enriched with what you now understand from reading the code.

### Architecture & Data Flow
Describe how the pieces fit together end-to-end. For example: "A client calls the `createOrder` mutation → resolved by `orderResolver.ts:createOrder()` → delegates to `orderService.ts:create()` → persists via `orderRepository.ts:insert()` → returns the `Order` type from `schema.graphql`."

### Code Reference Summary
For each category that has entries, list:
- `file_path:line_number` — `functionName()` — one-line description of what it does and how it fits in

### Key Decisions
Restate decisions from the handoff, now with additional context from having read the code.

### Open Items
List anything unfinished, with your assessment of complexity or risk based on what you've read.

### Questions or Concerns
If you noticed anything that seems off — inconsistencies between the handoff and the code, potential bugs, missing pieces — flag them here.

Keep the summary detailed but scannable. Use `file_path:line_number` references throughout so the user can jump to any location.
