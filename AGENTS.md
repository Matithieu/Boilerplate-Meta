# Boilerplate-Meta — agent instructions

A full-stack SaaS boilerplate made from the InfoCompanies project. For the stack, the paths and the
commands, read `package.json`, `pnpm-workspace.yaml` and `turbo.json`.

## Rules

- Never make a git commit unless the user asks for one. Finish the change, report it, and stop.
  The user reviews the working tree before each commit.
- Before you add a feature, check that it is not in the "Removed" list below. A request to add it
  back needs the user's yes on scope.

## Scope

Kept: Keycloak auth with JWT, user profile and account, Stripe subscriptions, Spring AI chat with
history, a generic landing page, the Settings, Account, Purchasing, Legal and Error pages,
Prometheus and Grafana.

Removed from InfoCompanies: the company and leader business modules; the Search, Dashboard,
Favorites and Leader pages; the AutoComplete filters (city, region, industry sector, legal form);
UserCompanyStatus; the scraping API service. Only the InfoCompanies history shows these removals.

After login, the app goes to `/ui/ai`. The protected routes are `/ui/ai`, `/ui/settings` and
`/ui/account`.
