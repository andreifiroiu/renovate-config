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
| Security | anything with a Dependabot or OSV advisory | opens at once in its own PR, label `security`, never waits for the schedule or a tickbox |
| Weekly tooling | minor/patch of Composer `require-dev`, npm devDependencies, frontend build tools and GitHub Actions | one PR; with `:automerge`, merged by Renovate once every check is green, after a 3-day release age |
| Weekly app packages | minor/patch of everything else from Composer and npm, `laravel/framework` included | one PR, merged by a person |
| On their own | Cashier + stripe-php; Nova; Filament, while its openspout 4 has an open advisory that Composer refuses; minor updates of packages below 1.0, which may break things | separate PRs, merged by a person |
| Majors | any major | only when ticked on the Dependency Dashboard; packages whose majors only work together (Tailwind, Alpine, Vite, Filament with Livewire, Pest/PHPUnit) share a PR |
| Lock file | `composer.lock` / `package-lock.json` refresh | once in the first week of the month, reviewed |

If one package breaks a weekly PR, hold it back in that repo and the rest goes through:

```json5
packageRules: [{ matchPackageNames: ['vendor/package'], allowedVersions: '<2.5' }],
```

Throttled to 5 open PRs and 2 new PRs an hour. Weekly PRs open on Mondays or Tuesdays. Schedules use whole days only,
never a time of day: hosted runs start whenever they start, and a single slot can be missed every week without anything
failing.

The `:automerge` rules must match the weekly tooling rules in `default.json`: a grouped PR automerges only when every
update in it may.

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
