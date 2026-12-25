# Stam SDK

Define CI workflows in `stam.config.ts` with [TypeScript](./typescript/README.md). `stam ci validate` checks workflow definitions and job dependencies without running your code.

Add the GitHub dependency to your root `package.json` and run `bun install`.

```json
{
  "devDependencies": {
    "@stam/config": "github:stamhq/stam-sdk"
  }
}
```

[Run your first workflow](https://stam.dev/docs/ci) · [Configure jobs and runners](https://stam.dev/docs/ci#configuration)
