# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

An Express and TypeScript server that sells tours and activities search to AI agents over x402. One paid route, `GET /search` ($0.003 in USDC on Solana or Base). It uses the Amadeus Tours and Activities API when `AMADEUS_CLIENT_ID` and `AMADEUS_CLIENT_SECRET` are set and deterministic fixtures (`source: "fixture"`) otherwise.

- Homepage: https://nirholas.github.io/x402-activities/
- Source: https://github.com/nirholas/x402-activities
- License: Apache License 2.0 (see the LICENSE file)
- Runtime: Node.js `^22.20.0` or `>=24.5.0`

## Repository layout

- `src/server.ts`: Express app, route table, `GET /` content negotiation, input validation.
- `src/payments.ts`: dual-rail x402 v2 paywall (builds the 402 challenge for Solana and Base, verifies the payment, runs the route, and settles through one facilitator only if the route answered below 400). `src/x402.ts` is the shared protocol layer (headers, CAIP-2 networks, facilitator client) on the official `@x402/*` packages.
- `src/service.ts`: Amadeus adapter and fixture generator.
- `src/schemas.ts`: route schemas published in the 402 challenge as the x402 v2 Bazaar extension, generated from `openapi.json`.
- `public/`: files the app serves (`index.html`, `openapi.json`, `.well-known/x402`). `docs/` is the GitHub Pages site and is a different set of files.
- `examples/`: agent client, curl walkthrough, MCP tool example.
- `plugins/x402-activities/`: Claude Code plugin with an API usage skill.
- `skill.md`, `openapi.json`, `llms.txt`, `llms-full.txt`: agent-facing descriptions.

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|---|---|
| dev server on :4021 | `npm run dev` |
| build | `npm run build` |
| run built server | `npm start` |
| typecheck | `npm run typecheck` |
| paid client example (Base Sepolia) | `PRIVATE_KEY=0x... npm run client` |

There is no test suite in this repository. Run `npm run typecheck` before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Facts to keep true

- Both rails default to testnets: Base Sepolia, and Solana Devnet, which follows `NETWORK` unless `SOLANA_NETWORK` is set. One facilitator settles both: `https://x402.org/facilitator` on testnets (it settles only Base Sepolia and Solana Devnet), `https://facilitator.payai.network` on mainnet.
- The paywall settles only after the route answers below 400, so 400 and 502 responses are not charged. Keep the docs saying so.
- `llms-full.txt` is the README up to the `three.ws:growth` marker. Regenerate it when the README changes.

## Conventions

- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/x402-activities/issues
- Questions and ideas: https://github.com/nirholas/x402-activities/discussions
- Security issues: report privately at https://github.com/nirholas/x402-activities/security/advisories/new, never in a public issue.
