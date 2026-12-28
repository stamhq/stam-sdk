# Stam SDK

Use [`@stamhq/config`](https://www.npmjs.com/package/@stamhq/config) to define Stam CI workflows in TypeScript. The SDK checks job references and runner names as you edit.

## Install from npm

Run this command at the root of your repository.

```sh
npm install --save-dev @stamhq/config
```

If you previously installed the SDK from GitHub, remove the old GitHub dependency from `package.json` before installing. Update your imports to use `@stamhq/config` and commit the updated lockfile.

## Run your first workflow

Save the following as **`stam.config.ts` at the repository root**. Keep only one root configuration file. This example runs a single command when you propose a Change. It needs no checkout or project scripts.

```ts
import { defineConfig } from '@stamhq/config';

export default defineConfig({
  ci: {
    environments: ({ container, runner }) => ({
      node: container('node:24').runner(runner.linux_x86_4vcpus),
    }),
    jobs: ({ job }) => ({
      greet: job('Greet').run('Say hello', 'echo "Hello from Stam CI"'),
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

In a [signed-in Stam checkout](https://stam.dev/docs/cli#first-checkout) with CI enabled, validate and submit the workflow.

```sh
stam ci validate
git add stam.config.ts package.json package-lock.json
git commit -m "Add a Stam CI workflow"
stam change submit
```

Validation checks the workflow definition and job dependencies without running the commands. To see the output, open **Checks → Hello world → Greet** on the Change and look for `Hello from Stam CI`.

## Run lint and tests in parallel before building

Replace the contents of `stam.config.ts` with this example for an npm project with a committed `package-lock.json` and `lint`, `test`, and `build` scripts.

```ts
import { defineConfig } from '@stamhq/config';

export default defineConfig({
  ci: {
    environments: ({ container, runner }) => ({
      node: container('node:24')
        .runner(runner.linux_x86_4vcpus)
        .checkout()
        .run('Install dependencies', 'npm ci'),
    }),
    jobs: ({ job }) => ({
      lint: job('Lint').run('npm run lint'),
      tests: job('Tests').run('npm test'),
      build: job('Build').run('npm run build'),
    }),
    workflows: ({ workflow, environments, jobs, parallel }) => ({
      verify: workflow('Verify')
        .onProposed()
        .onlyOpen()
        .required()
        .using(environments.node)
        .next(parallel(jobs.lint, jobs.tests))
        .next(jobs.build),
    }),
  },
});
```

Each job checks out its own copy of the repository and runs `npm ci`. The build starts after both lint and tests pass. With `.onlyOpen()`, the workflow skips Draft Changes. With `.required()`, it must pass before the Change can land.

See the [configuration reference](https://stam.dev/docs/ci#configuration) for runners and environments and the [job dependency guide](https://stam.dev/docs/ci#dependencies) for more scheduling examples.
