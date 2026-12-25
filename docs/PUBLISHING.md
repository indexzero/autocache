---
status: "pre-flight for the 0.6.0 release. Nothing in this file is a publish."
checked: "2026-12-25"
sources:
  - "https://docs.npmjs.com/trusted-publishers"
  - "https://docs.npmjs.com/staged-publishing"
  - "https://docs.npmjs.com/cli/v11/commands/npm-trust"
  - "https://pnpm.io/cli/publish"
  - "https://pnpm.io/cli/stage"
---

# Publishing: where the six packages stand

This repository publishes six packages under the `@autocache` scope.
This file records what is ready, what a check found on 2026-12-25, and what a
maintainer must still decide. A maintainer starts every publish by hand.

## Names and versions

| directory | `name` | version here | latest on the registry | bin |
|---|---|---|---|---|
| `src/waybackify` | `@autocache/waybackify` | 0.6.0 | 0.5.0 | none |
| `src/waybackify-cli` | `@autocache/waybackify-cli` | 0.6.0 | 0.5.0 | `waybackify` |
| `src/waybackify-crawl` | `@autocache/waybackify-crawl` | 0.6.0 | 0.5.0 | none |
| `src/waybackify-serve` | `@autocache/waybackify-serve` | 0.6.0 | 0.5.0 | `waybackify-serve` |
| `src/waybackify-site` | `@autocache/waybackify-site` | 0.6.0 | not published | none |
| `src/waybackify-verify` | `@autocache/waybackify-verify` | 0.6.0 | 0.5.0 | none |

The registry column comes from `npm view <name> versions`. Five names hold
`0.0.0-stage` and `0.5.0`. `@autocache/waybackify-site` answers 404, so its
name is new on the registry.

No package sets `"private"`. The root `autocache` package and the example
under `examples/hypertext` are private and never publish.

The six packages move together. They name each other with `workspace:*`, and
pnpm writes the exact version into each tarball. The packed
`@autocache/waybackify-cli@0.6.0` depends on `@autocache/waybackify@0.6.0` and
on no other version. A release is complete only when all six versions are on
the registry.

Publish with pnpm, never with npm. `npm pack` leaves `workspace:*` in the
tarball, and no consumer can install that.

## How a release publishes

The `Publish` workflow (`.github/workflows/publish.yml`) runs when a GitHub
release is published. It installs with the frozen lockfile, builds, and runs
`pnpm -r publish --access public --no-git-checks`.

A recursive publish skips a version that the registry already holds. The pnpm
documentation says that it publishes "all the packages that have versions not
yet published to the registry". A second run after a partial failure
publishes only the packages that are still missing.

A dry run on 2026-12-25 listed the six packages in this order: `waybackify`,
`-serve`, `-site`, `-crawl`, `-verify`, `-cli`.

A GitHub release needs a tag. The links at the foot of `docs/CHANGELOG.md`
expect a tag named after the version, such as `0.6.0`. The 0.5.0 release has
one tag per package instead, such as `@autocache/waybackify@0.5.0`.

### Trusted publishing

The workflow holds no npm token. It authenticates with a short-lived OIDC
token, and the registry accepts that token only from a trusted publisher of
the package. The npm documentation states these rules:

- Each package has its own trusted publisher. For this repository the fields
  are the user `indexzero`, the repository `autocache`, and the workflow
  filename `publish.yml`. The fields are case-sensitive.
- The trusted publisher must allow `npm publish`, because the workflow
  publishes directly. A staged publish is always allowed.
- npm does not check a trusted publisher when you save it. An error appears
  only when the workflow publishes.
- A new trusted publisher must complete its first publish within 2 days. After
  2 days it expires, and nobody can use or edit it. Delete it and create a new
  one.
- The `repository.url` of each `package.json` must match the GitHub
  repository. All six say `git+https://github.com/indexzero/autocache.git`.
- The job must run on a GitHub-hosted runner with `id-token: write`. The
  workflow has both.

The `Publish` workflow has not run yet. The registry records a maintainer
account as the publisher of 0.5.0, not a trusted publisher, and no version
carries a provenance attestation. So this repository has no proof yet that
the OIDC path works. Watch the first release that uses it.

The npm documentation gives its version rule for the npm CLI: 11.5.1 or later
on Node 22.14.0 or later. It does not name pnpm. The workflow publishes with
pnpm 12.14.0 on Node 26. The pnpm documentation says that under trusted
publishing pnpm attaches provenance to a public package from a public
repository.

## The first publish of a new name

A name that the registry does not hold cannot have a trusted publisher. The
`npm trust` documentation says: "The package you're configuring must already
exist on the npm registry." The form on npmjs.com is in the settings of an
existing package. So the `Publish` workflow cannot make the first publish of
a new name. A maintainer makes it from a login on the `@autocache` scope.

Today this applies to `@autocache/waybackify-site`.

The documentation gives a maintainer two ways to create a name. Run either
one with pnpm, from the package directory, on the commit of the release.

- A direct publish: `pnpm publish --access public`. The workflow passes the
  same flag.
- A staged publish: `pnpm stage publish --access public`, then
  `pnpm stage approve <stage-id>` with a one-time password. The npm
  documentation says: "When you stage a package that does not yet exist, npm
  publishes a placeholder version of the package with the version
  0.0.0-stage." The five other names hold that placeholder from 2026-10-19.

Then do these steps in order:

1. Check the name with `npm view <name> versions`. The list must hold the
   release version, and not only `0.0.0-stage`.
2. Publish the GitHub release. The workflow publishes the other packages and
   skips the version that the registry already holds.
3. Add the trusted publisher of the new package just before the next
   release. Use the package settings on npmjs.com, or run
   `npm trust github <name> --file publish.yml --repo indexzero/autocache --allow-publish`.
   The command needs npm 11.15.0 or later and two-factor authentication on
   the account. A trusted publisher that is added earlier makes no publish
   within 2 days and expires.

So the first version of a new name has no provenance from the workflow.

Open point for the maintainer: the npm documentation does not describe a
first publish of a new name by a trusted publisher. It does not say whether a
name that holds only the `0.0.0-stage` placeholder can take a trusted
publisher. If it can, the workflow can publish the first real version with
provenance. Nobody has tried that in this repository.

When the CLI depends on a new package, add the package to the `overrides` in
`examples/hypertext/smoke.mjs`. Without that line the smoke asks the registry
for the new name and fails with E404.

## What a tarball holds

`pnpm run smoke:pack` packs every package and checks that each entry point in
`exports`, `main`, and `bin` names a file in the tarball. It passes for all
six.

No package has a `files` allowlist, so a tarball holds every file that npm
does not exclude by default. The test files ship. In
`@autocache/waybackify@0.6.0`, 56 of 88 files are under `test/`.

## License

Every package declares `"license": "Apache-2.0"`, and the root `LICENSE` is
the Apache License 2.0. No package has its own `LICENSE` file. `pnpm pack`
copies the root `LICENSE` into each tarball, so all six tarballs carry the
license text. A tarball from `npm pack` carries none.

## READMEs

Four packages have a README: the library, the CLI, `-crawl`, and `-site`.
`-serve` and `-verify` have none, so their registry pages show no text.
In this repository, `docs/SERVE.md` covers the serving core and
`docs/SYNC.md` covers `bucket verify`.

The READMEs of the library and the CLI link into `docs/` with relative paths.
Those links work on GitHub and do not work on a registry page.

## The boundary

Nothing under `src/` names the layout, the identifier conventions, or the
paths of a site that embeds these packages. No CI job checks this rule.
Review enforces it, so every change to a package carries that check.

## Open points for the maintainer

1. Check the trusted publisher of each of the six packages on npmjs.com
   before a release. Only a maintainer can read that state. A trusted
   publisher that never published has expired after 2 days.
2. Make the first publish of `@autocache/waybackify-site` by hand, before
   the GitHub release.
3. Choose the tag name of a release. The changelog links expect `0.6.0`.
4. Decide on a `files` allowlist, so that test files stay out of a tarball.
5. Decide on a README for `-serve` and `-verify`.
