# Mocha issue 5599

https://github.com/mochajs/mocha/issues/5599

When using Mocha to test a VS Code extension (per VS Code's official docs [citation needed]), a new VS Code window is supposed to open, Mocha tests are supposed to run and be logged in the original terminal, and then the new VS Code window closes. I, Mark Wiemer, know this because this is how things work for AHK++, an extension I've maintained for years.

In this repro, the VS Code test instance launches but the test never start.

## Repro steps:

```sh
npm i
```

```sh
npm test
```
