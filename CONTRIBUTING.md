# Contributing

Thanks for your interest in contributing to the BrowserStack Flutter Action.
These are guidelines, not strict rules. Use your best judgment and feel free to propose changes to this document in a pull request.

## Code of Conduct

This project and everyone participating in it is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).
By participating, you are expected to uphold this code.

## Found an Issue?

If you find a bug or a mistake in the documentation, please [submit an issue](https://github.com/SchweizerischeBundesbahnen/browserstack-flutter-action/issues/new).
Helpful information:

* **Overview of the issue**, including error output or stack traces
* **Environment details**: runner OS, action version, Flutter platform (Android/iOS)
* **Steps to reproduce** (a workflow snippet helps a lot, please remove any secrets)
* **Suggested fix**, if you have one

You can help even more by [submitting a pull request](#submitting-a-pull-request) with a fix.

## Want a Feature?

Open an issue with a proposal first, so we can discuss it before you invest time.
Small changes can be submitted directly as a pull request.

## Submitting a Pull Request

* Create a new branch from `main`:
  ```shell
  git checkout -b my-fix-branch main
  ```
* Make your change, **including appropriate tests** in `test/`.
* Install dependencies and run the tests:
  ```shell
  npm ci
  npm test
  ```
* Follow the [Coding Standards](CODING_STANDARDS.md).
* Commit using the [commit message guidelines](#commit-message-guidelines).
* Push your branch and open a pull request against `main`. The PR title must follow the commit message guidelines as well.

## Commit Message Guidelines

This project uses [Conventional Commits](https://www.conventionalcommits.org/).
In addition, an issue reference is required, e.g. `feat: add notifications (#99)`.
The PR title is checked automatically by CI.
