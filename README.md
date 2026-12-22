# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) policy for my Laravel apps, run by the Mend-hosted Renovate GitHub app.
Change the rules here and every app picks them up on its next run.

## Use

Every app's `.github/renovate.json5`:

```json5
{
  extends: ['github>andreifiroiu/renovate-config'],
  baseBranchPatterns: ['main'],   // the branch that deploys
}
```

Repos whose CI runs the real test suite on every PR add the automerge tier:

```json5
{
  extends: ['github>andreifiroiu/renovate-config', 'github>andreifiroiu/renovate-config:automerge'],
  baseBranchPatterns: ['main'],
}
```

Merged code deploys automatically (Forge quick deploy), so CI is the only gate on automerged updates.
**Never add `:automerge` to a repo without CI.** Repo-specific rules (`ignoreDeps`, extra groups) go after `extends`
and override the preset.

## What it does

| Tier | What | How |
|---|---|---|
| Security | anything with a Dependabot or OSV advisory | opens at once, label `security`, never waits for the schedule or a tickbox |
| Automerge (`:automerge` only) | Composer `require-dev` and npm devDependencies minor/patch, frontend build tooling, GitHub Actions, npm runtime patches | merged by Renovate once every check is green, after a 3-day release age |
| Weekly review | runtime Composer packages, grouped: `laravel/framework` alone; other `laravel/*`; Cashier + stripe-php; Nova; `symfony/*`; `spatie/*`; Livewire + tables; Filament | PRs on Mondays, merged by a person |
| Majors | any major | only when ticked on the Dependency Dashboard |
| Lock file | `composer.lock` / `package-lock.json` refresh | first day of the month, reviewed |

Throttled to 5 open PRs and 2 new PRs an hour. Schedules use whole days only, never a time of day: hosted runs start
whenever they start, and a time window can be missed every week without anything failing.

## Laravel Nova

Repos that install `laravel/nova` need credentials for `nova.laravel.com`, or Renovate cannot build their lock files.
Add `NOVA_USERNAME` and `NOVA_LICENSE_KEY` as org secrets in the Mend developer portal, then in that repo's config:

```json5
hostRules: [{ matchHost: 'nova.laravel.com', hostType: 'packagist',
              username: '{{ secrets.NOVA_USERNAME }}', password: '{{ secrets.NOVA_LICENSE_KEY }}' }],
```

This lives in the repo, not in this preset, so repos without the secrets are not broken by a missing secret.

## Dependabot

Turn on Dependabot **alerts** (they feed the security tier) but not Dependabot version updates, which would duplicate
Renovate's PRs.
