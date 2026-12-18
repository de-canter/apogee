# Jeff's TODO (apogee)

Updated 2026-12-18, checked against `main`, the release tags and npm. Things only you can do, plus the queue.

## State of the repo

- All 13 packages are on npm under `@de_canter`, and each `latest` matches the `version` on `main`: kernel 0.2.0, ai 0.3.0, prompts 0.2.0, agent 0.2.1, agent-react 0.2.0, artifacts 0.2.0, rules 0.2.0, documents-ai 0.2.0, knowledge 0.2.0, integrations 0.2.0, chat-kit 0.3.2, chat-kit-app 0.1.0, grid-commander 0.1.0.
- The last change to `main` is apogee#13 (chat-kit 0.3.2, portable tool schemas), merged and published 2026-11-10. No pull request or branch is open.
- Pull request numbers restarted when the repo went public on 2026-09-20 (the fresh repository). Numbers quoted in older plans and outcome notes for work before that date belong to the earlier private history.

## Needs you

- [ ] **Run the live smoke once** — `packages/ai/scripts/smoke.ts` (needs `ANTHROPIC_API_KEY` or `ant auth login`). One Haiku `generateObject` plus one short `stream`; confirms the structured-output and caching wire shapes the tests only type-check. Nothing in the repo records a run.
- [ ] **Decide on `@de_canter/apogee-agent-mongoose` timing** — the products need real `SessionStore`/`MessageStore` adapters before any rewrite. It was planned after B5, which has shipped; the package does not exist yet (not in `packages/`, not on npm).

### In apogee-build (not verified in this refresh)

These live in `de-canter/apogee-build` and its Vercel project, which this refresh did not read. Tick them off or delete them from there.

- [ ] **`ANTHROPIC_API_KEY` in Vercel production** — flips `/demo/chat` and `/demo/rules` from the scripted fake to Claude Haiku. Leave it unset on previews so they stay free.
- [ ] **Documents and knowledge demos** (`/demo/documents`, `/demo/knowledge`; was apogee-build#4).
- [ ] **Integrations demo** (`/demo/integrations`, `/api/webhooks/courier`, the admin assistant's integration tools).

### Done

- [x] **Vercel project for apogee.build** (2026-09-18) — in the **de|canter** Vercel account (de|canter LLC holds the IP; Verve runs the products).
- [x] **B5 integrations package** — released; `integrations-v0.2.0` is on npm.
- [x] **Grid Commander** — apogee#7 merged 2026-10-24, `0.1.0-rc.1` published under `next`; apogee#8 bumped to `0.1.0`, tagged `grid-commander-v0.1.0` and published 2026-10-25.

## Decided

- apogee repo is **public** under Apache-2.0 (since 2026-09-20); consumers install from npm (`@de_canter/apogee-<name>`, see `docs/consuming.md`). Tag pushes publish via `release.yml`. apogee.build installs from npm too, so nothing vendors tarballs any more.
- The reference product adopts by **clean-room rewrite**, not migration, once Track A and Track B are tagged.

## Queue (Claude runs these)

Open, in order:

1. **B6b** apogee.build API reference (typedoc from the installed `.d.ts`), and one demo per package. Not started in this repo: nothing here references typedoc.
2. **Track A Phase 2** kernel entity categories (Party, Place, Resource tiers, Document, Event, Activity, Commitment + Fulfillment, Transaction) and `extendEntity`; then `@de_canter/apogee-kernel-mongoose`. Not started: the kernel is still the Phase 1 primitives at 0.2.0, and `kernel-ontology.md` §5 calls for a separate plan that has not been written.
3. **Workflow-engine hook**: `StateMachine` accepts a kernel `LifecycleDefinition`. Not started: the kernel declares `LifecycleDefinition`, and no workflow-engine package exists in this repo.
4. **`@de_canter/apogee-agent-mongoose`**, once you decide the timing above.
5. The reference product's clean-room rewrite plan (in its own repo), gated on 1–4.

Shipped (plans filed under `docs/plans/completed/`):

- **B3** `@de_canter/apogee-rules` — now 0.2.0.
- **B4** `@de_canter/apogee-documents-ai` + `@de_canter/apogee-knowledge` — both now 0.2.0.
- **B5** `@de_canter/apogee-integrations` — now 0.2.0.
- **C1** `@de_canter/apogee-chat-kit` + `@de_canter/apogee-chat-kit-app` — apogee#3.
- **C2** chat-kit 0.2.0 (manifest + remote kit) — apogee#5.
- **Grid Commander** `@de_canter/apogee-grid-commander` 0.1.0 — apogee#7, apogee#8.
- Since then, without a plan file: agent 0.2.1 (apogee#9, compaction cuts at a turn boundary) and chat-kit 0.3.0 to 0.3.2 (apogee#10, #11, #13: MCP tool annotations, a title and description for the get capability, portable tool schemas).

## Local gotchas

- Your shell exports `NODE_ENV=development`; `next build` fails on that. Site build script sets production.
- `rm -rf` and `cd <other repo> && git …` are denied by the shared settings; use `git -C`.
