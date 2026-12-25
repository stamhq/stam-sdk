# Stam CI for TypeScript

[Install `@stam/config`](../README.md) and save this example as `stam.config.ts` at the repository root.

```ts
import { defineConfig } from '@stam/config';

export default defineConfig({
  ci: {
    environments: ({ container, runner }) => ({
      node: container('node:24')
        .runner(runner.linux_x86_4vcpus),
    }),
    jobs: ({ job }) => ({
      greet: job('Greet')
        .run('Say hello', 'echo "Hello from Stam CI"'),
    }),
    workflows: ({ workflow, environments, jobs }) => ({
      hello: workflow('Hello world')
        .onProposed()
        .using(environments.node)
        .next(jobs.greet),
    }),
  },
});
```

Run `stam ci validate` in a signed-in Stam checkout. Commit the configuration and dependency files, then run `stam submit`. Open **Hello world** in the Change’s Checks to see the greeting.

[Build a parallel workflow](https://stam.dev/docs/ci#dependencies) · [Configuration reference](https://stam.dev/docs/ci#configuration)
