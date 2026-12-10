# kartstack-catalog-service

Part of the kartstack project, a DevOps learning shop. See the README for what this repo does.

## Rules for this repo
- Node 26, TypeScript strict, ESM, Fastify, zod, Drizzle, Postgres 18. No `any`.
- No hardcoding: settings are read once in `src/config.ts`. Business values are named constants in `src/constants.ts`.
- Each feature folder has `routes.ts` (HTTP only), `schemas.ts` (zod), `service.ts` (rules), `repo.ts` (database only).
- One-line comment above every function and every API route.
- Test first. Each function and route gets a happy path, a bad input case and an edge case. Database tests use real Postgres (Testcontainers).
- Errors use `application/problem+json`. Money is whole paise. API paths are plural nouns, JSON fields are `camelCase`, DB columns are `snake_case`.
- Lint, typecheck and tests pass before every commit.

## Full rules and layout
- Coding rules: https://github.com/nitish7209/kartstack-docs/blob/main/RULES.md
- Folder layout: https://github.com/nitish7209/kartstack-docs/blob/main/STRUCTURE.md
- Design and plans: https://github.com/nitish7209/kartstack-docs

## Always
- No secrets in git. Never log secrets. Commit only `.env.example` with fake values.
- Commit titles: `type(scope): Subject` with an uppercase subject. One task, one commit.
- Ask the owner before pushing or doing anything that costs money.
- Explain things in simple English. The owner writes the code, Claude writes the failing test and reviews.
