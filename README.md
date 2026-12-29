# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for `prule` projects, so dependency policy lives in one place instead of drifting across repos.

## Usage

A Node/TypeScript project:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>prule/renovate-config:node"]
}
```

A Java/Gradle project:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>prule/renovate-config:java"]
}
```

Anything else can extend the baseline directly with `github>prule/renovate-config`.

Repo-specific rules still belong in that repo's own `renovate.json` — add them to `packageRules` after the `extends`, and they take precedence over the preset.

## What's here

| Preset | Extends | Adds |
| --- | --- | --- |
| `default.json` | `config:best-practices`, `:maintainLockFilesMonthly`, `schedule:monthly` | Monthly UTC schedule (first of the month, before 4am) with no hourly PR cap and at most 5 open PRs, monthly lock file maintenance, 3-day minimum release age on every datasource, minor/patch automerge once checks pass (majors held), OSV vulnerability alerts (security fixes ignore the schedule and release age), a `# renovate:` comment manager for version pins in workflows and `./run`, devcontainer digest automerge, GitHub Actions grouping (minor/patch automerged, majors held) |
| `node.json` | `default`, `group:vite` | `rangeStrategy: pin`, `pnpm dedupe` after updates, Node.js majors behind dashboard approval, devDependencies minor/patch automerge, Serenity/JS, WebdriverIO and testing-utility groups |
| `java.json` | `default` | Spring grouping, test-dependency automerge, Gradle wrapper automerge, Mockito/Byte Buddy and JDK majors behind dashboard approval |

## Notes

React and Vite grouping come from Renovate's own presets rather than hand-written rules: `group:react` and `monorepo:react` are already pulled in by `config:recommended`, and `group:vite` is added explicitly by `node.json` because it is *not* part of `group:recommended`. Prefer an upstream preset over a custom `matchPackageNames` rule where one exists.

## Pinning tool versions in workflows and `./run`

The baseline's custom manager picks up any value annotated like this in a workflow, or as `NAME=1.2.3` in a repo's root `run` script:

```yaml
env:
  # renovate: datasource=github-releases depName=gohugoio/hugo extractVersion=^v(?<version>.+)$
  HUGO_VERSION: "0.147.0"
```

## Validating a change

```bash
pnpm dlx --package renovate renovate-config-validator
```

Run it with no arguments from a directory containing the file as `renovate.json` — passing a filename validates it as *global* config, which is a different and weaker schema.
