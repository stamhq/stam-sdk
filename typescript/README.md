# Stam CI for TypeScript

Install [`@stamhq/config`](https://www.npmjs.com/package/@stamhq/config) from npm in your project root.

```sh
npm install --save-dev @stamhq/config
```

Import `defineConfig` from `@stamhq/config` in your root `stam.config.ts`. The [SDK README](../README.md) shows how to run a first workflow and how to run lint and tests in parallel before building.

## Develop the SDK

From this repository's `typescript/` directory, install the locked compiler, build the JavaScript and type declarations, and run the tests.

```sh
npm ci
npm run build
npm test
```

Commit any changes to `dist/` with the corresponding source changes. The distribution test compares a fresh build with the checked-in files.
