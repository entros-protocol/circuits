# Contributing

Thank you for looking at Entros.

**Do not report security problems here.** Read [SECURITY.md](SECURITY.md) first.

## Before you start

Changes in this repository maintain the legacy proof artifacts. Check the pinned generation before changing a circuit or key.
Discuss changes to a public interface before editing.

## Pull requests

Open your pull request against `develop`. `main` is the release branch.

Keep one logical change per pull request. A smaller pull request gets reviewed sooner
and is easier to reason about against on-chain state.

Say what changed and how to test it. Commit style and branch naming are yours to
choose.

## Before you open a pull request

Install Node.js 24.22.1, npm 11.19.1, and Circom 2.2.3. Then run:

```bash
npm ci
npm run setup
npm run typecheck
npm run verify-artifacts
npm test
```

A pull request that fails any of these will not be merged.

## Standards we hold

- No `any` and no `@ts-ignore` in TypeScript. Strict mode stays on.
- Never commit a keypair, a `.env` file, a build artifact or `node_modules/`.

## Verification data

Use fixtures for tests and examples. Keep credentials and user evidence out of reports and repository files.
Review the maintained [browser verification notice](https://entros.io/privacy) for data handling details.

## Licence

By contributing you agree that your contribution is licensed under the same terms as
this repository.
