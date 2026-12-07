# Coding Standards

* The action is written in JavaScript (CommonJS) and runs on Node.js, see `runs.using` in [action.yml](action.yml).
* Source code lives in `src/`, tests in `test/` (mocha, chai, sinon).
* All features and bug fixes must be covered by tests. Run them with `npm test`.
* Keep the action's inputs and outputs in sync across `action.yml`, `src/` and the [README](README.md).
* `dist/index.js` is generated from `src/`. Regenerate it before committing source changes, otherwise the published action will not reflect them.
* Never log secrets such as the BrowserStack access key.
