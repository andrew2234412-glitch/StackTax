# StackTax

A  Clarity smart-contract project with TypeScript tests. This repository contains a Clarity contract (in `contracts/`) and tests that exercise the contract using the project's test tooling.

## Repository layout

- `Clarinet.toml` — Clarinet configuration for building/checking contracts.
- `contracts/StackTax.clar` — The Clarity smart contract source.
- `settings/Devnet.toml` — Local devnet / chain settings used by Clarinet.
- `tests/StackTax.test.ts` — TypeScript tests (Vitest) for the contract.
- `package.json` / `tsconfig.json` / `vitest.config.js` — JS/TS project configuration.

## Requirements

- Node.js (LTS recommended)
- npm (or yarn/pnpm)
- Clarinet (for contract checks and local devnet) — see Clarinet docs: https://github.com/hirosystems/clarinet

Notes:
- The project uses a mix of Clarinet (for Clarity contract tooling) and Vitest (for TypeScript tests). The repository already includes tasks for running the checks and tests.

## Quick start

1. Install JavaScript dependencies:

```bash
npm install
```

2. Check the Clarity contracts (uses Clarinet):

```bash
clarinet check
```

This validates the contracts via the configuration in `Clarinet.toml`.

3. Run the TypeScript tests (Vitest):

```bash
npm test
```

If you prefer to run a specific test or to run vitest directly, you can use the project's vitest configuration. Example:

```bash
npx vitest -c vitest.config.js
```

## Development notes

- Edit Clarity smart contracts in the `contracts/` folder. After changes, run `clarinet check` to validate.
- Tests live in `tests/`. They are standard TypeScript test files executed by Vitest and may use any project fixtures or helpers.
- `settings/Devnet.toml` contains any custom devnet config used when running Clarinet locally.

## Recommended workflow

- Make contract changes in `contracts/`.
- Run `clarinet check` to confirm contract compiles and passes any contract-only validations.
- Update or add tests in `tests/` and run `npm test`.
- When all checks and tests pass, open a PR describing the change.

## Contributing

Contributions are welcome. Please open an issue or PR with a clear description of the change and associated tests.

## License

Add your license here (e.g. MIT) or keep the appropriate company/license header.
