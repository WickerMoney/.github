<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/wickermoney-logo-primary-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/wickermoney-logo-primary-light.png">
  <img alt="Wicker Money" src="assets/wickermoney-logo-primary-light.png" height="64">
</picture>

# Wicker Money

Self-hosted personal finance. Budgets and imports are plugins.

**Try it:** [source](https://github.com/wickermoney/wicker-money) | [roadmap](https://github.com/wickermoney/wicker-money/blob/main/ROADMAP.md)

Wicker Money is pre-1.0 and has a single maintainer.

## What works today

Released in `v0.8.0`:

- Dashboard with widgets from plugins (until payday, budget breakdown, money in and out, spending trends) and a single time range
- Ledger with accounts, splits and transfers (a transfer is two linked legs and is not counted as spending)
- CSV import with saved column mapping, duplicate flagging and batch undo, files up to 8 MB (CSV only, one import plugin)
- Categories with rules, plus a starter-setup wizard
- Recurring items (income, bills, debt payments, transfers), matching them to what landed, and a per-account "will I make it to payday?" check
- Forecasting: each account's projected daily balance from its recurring items, with the first day it would dip below zero or its buffer
- Monthly budgets with per-line rollover, budget windows and account allowances (one budgeting plugin ships)
- Debt payoff: snowball or avalanche plans with a debt-free date, deferred loans, promotional rates and a dashboard widget
- A plugin picker: owners turn bundled plugins on and off from Settings, applied live, with the data kept
- Owner and member roles, a full JSON data export, and a way to erase your data
- Light and dark themes
- Runs in Docker, with a sample compose file and reverse-proxy HTTPS guidance

On `main` and not released yet (planned for `v0.9.0`; these move to the list above when it is tagged):

- Undo for a deleted transaction
- Debt payoff: lump sums and a what-if, a custom payoff order, a page for each debt, and a balance estimated from the payments you record
- Reports: where the money went for a month, quarter or year, plus a Share view that saves a picture with no dollar amounts unless you choose to show them
- Themes a plugin can declare, listed in the theme switcher (no theme plugin ships yet)

## Not built yet

- Third-party plugin install: a flow, a catalog and signing. This waits for an independent security review of the plugin sandbox. An operator can add a plugin by hand today, as an experimental feature
- A bundled theme plugin, and a way to make a theme in the app
- An envelope budgeting plugin, and FIRE and net worth plugins
- A plugin reading data another plugin owns
- A hosted version (undecided)

The plugin API is not frozen. Every bundled plugin's UI runs in a sandboxed frame, which has known gaps and has not been independently reviewed, so third-party plugin install is not supported yet. See [Security](https://github.com/wickermoney/.github/blob/main/SECURITY.md).

## Where things live

| What | Where |
| --- | --- |
| App, `plugin-sdk`, `ui-kit`, bundled plugins, templates | [wickermoney/wicker-money](https://github.com/wickermoney/wicker-money) |
| Docs site | [wickermoney/wicker-money-dev](https://github.com/wickermoney/wicker-money-dev), published at [wickermoney.dev](https://wickermoney.dev) |
| npm packages | `@wickermoney/plugin-sdk`, `@wickermoney/ui-kit` (published with `v0.1.0`) |
| Container image | `ghcr.io/wickermoney/wicker-money` (published with `v0.1.0`) |

## Community

[Contributing](https://github.com/wickermoney/.github/blob/main/CONTRIBUTING.md) | [Security](https://github.com/wickermoney/.github/blob/main/SECURITY.md) | [Code of Conduct](https://github.com/wickermoney/.github/blob/main/CODE_OF_CONDUCT.md)

Licenses: Apps and bundled plugins: AGPL-3.0. `plugin-sdk`, `ui-kit` and templates: Apache-2.0.
