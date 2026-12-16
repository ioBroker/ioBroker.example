# <img src="icon.png" width=48> ioBroker examples

This is a collection of examples for ioBroker developers to create adapters or VIS widgets. You can use it to get an overview of what ioBroker adapter code and structure look like.

Please use [`@iobroker/create-adapter`](https://github.com/ioBroker/create-adapter) to generate a custom skeleton based on your exact needs. We recommend that way if you start developing an adapter or widget.

<!-- TODO: Links to documentation and stuff -->

## Templates
Currently, the following templates are available (generated with `@iobroker/create-adapter` v4.1.2):

### Adapter and visualization (vis-2 widgets)

#### [JavaScript](JavaScriptVIS)

#### [TypeScript](TypeScriptVIS)

### Adapter with React admin UI (settings and tab)

#### [JavaScript](JavaScriptReact)

#### [TypeScript](TypeScriptReact)

### Adapter only (JSON config admin UI)

#### [JavaScript](JavaScript)

#### [TypeScript](TypeScript)

#### [TypeScript without build step](TypeScriptWithoutBuild)

## [Visualization only (vis-2 widgets)](VIS)


## Features
All templates come with the following features:
* Node.js 22 or newer
* IntelliSense (auto-completion and tooltips) in supporting editors
* JavaScript only:
  * [ESLint](https://github.com/eslint/eslint) for code quality
  * Type checking based on the ioBroker declarations
* TypeScript only:
  * [ESLint](https://github.com/eslint/eslint) for code quality
  * [nyc](https://github.com/istanbuljs/nyc) for code coverage (not in the template without build)
* Built-in component tests using `mocha` and `node:assert` for:
  * Correctly defined package files
  * and your own tests
* GitHub Actions for tests and releases, Dependabot with auto-merge
* Release script ([`@alcalzone/release-script`](https://github.com/AlCalzone/release-script))
* `AGENTS.md` with instructions for AI coding assistants
* ... [and more to come](https://github.com/ioBroker/create-adapter/blob/master/README.md#roadmap)

## Anything missing?
The templates are automatically generated using [`@iobroker/create-adapter`](https://github.com/ioBroker/create-adapter). If you're missing a feature or found a bug, please open an issue in that repository. Or consider using the tool directly for much more configuration goodness.

## For developers
Please don't edit these files directly (except this README). Instead, the CI builds in the `create-adapter` repo should be updated.

## License
The examples are published under the [MIT License](LICENSE). Each template folder also contains the `LICENSE` that `@iobroker/create-adapter` generates for a new adapter; it names the placeholder author of the template, replace it with your own name in your adapter.
