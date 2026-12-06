---
title: "Renovate: Automerge past CODEOWNERS in monorepos"
date: 2026-11-10T00:05:24+02:00
draft: true
type: post
showToc: true
tags:
  - blog
  - renovate
  - RenovateBot
  - dependency-management
  - github
  - monorepo
  - best-practices
---

In a monorepo, CODEOWNERS is how many teams share one repository.
Each team owns its directories, and "Require review from Code Owners" makes sure nobody merges into them without that team's approval.
That works well until Renovate opens a PR bumping `typescript` in 14 workspaces.
The PR touches 14 `package.json` files owned by 9 teams, plus the root lock file, and needs an approval from each of them.
Automerge is enabled and the checks are green, but the PR waits until the last team gets to it.
In this blog I will go through why this happens and how to let Renovate automerge past CODEOWNERS without giving up the protection for everything else.

<!--more-->

## Why automerge stops

The Renovate docs warn about this in the [automerge](https://docs.renovatebot.com/key-concepts/automerge/) guide:
having a `CODEOWNERS` file could block automerging.
The reason is that every automerge type Renovate offers ends up at the same branch protection.

- `automergeType: "pr"` (the default) with [`platformAutomerge`](https://docs.renovatebot.com/configuration-options/#platformautomerge) enables GitHub's native auto-merge on the PR. GitHub then waits for all merge requirements, including the code owner review.
- With `platformAutomerge: false` Renovate tries to merge the PR itself, and GitHub rejects the merge for the same reason.
- `automergeType: "branch"` pushes the update directly to the base branch. Branch protection requires a pull request, so the push is rejected and Renovate falls back to creating a PR.

Renovate is doing what it should here.
It is the repository telling it that a human has to look at this.

## Why monorepos hit this first

In a repository owned by one team, a missing code owner review means one team gets pinged.
In a monorepo, Renovate creates one branch per dependency update across all package files by default.
An update of a dependency shared by many workspaces therefore lands as one PR touching all of them, and groups like `group:allNonMajor` add even more files.
Every team which owns one of these files has to approve.
The more teams are involved, the longer the PR stays open, and the further the repository falls behind.

## Why the approve bot does not help

If you only require an approving review, the Renovate docs point you to the approval helper apps.
These mark Renovate's automerging PRs as approved, and the required review count is satisfied.

Code owner reviews are a different requirement.
GitHub requires code owners to be users or teams with write permission on the repository.
The approval from the helper app counts as an approval, but not as one from a code owner of `package.json`.

## Option 1: Carve out files in CODEOWNERS

[CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) allows a pattern without owners.
The last matching line wins, so you can remove the ownership for files which only Renovate touches.

```text title=".github/CODEOWNERS"
*                   @my-org/platform-team

# no owner, any user with write access can approve
/pnpm-lock.yaml
/.github/workflows/
```

This works for lock file maintenance and GitHub Actions pins.
It does not work for `package.json` files, and in a monorepo those are the files spread over all teams.
You probably do not want to remove their ownership either.
The carve-out applies to humans as well, so anybody can now change your workflows with an approval from any colleague.

## Option 2: Let Renovate bypass the review

The cleaner approach is to keep CODEOWNERS as it is and give Renovate itself the right to skip the review.
[Repository rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) support GitHub Apps as bypass actors.
This is the app Renovate runs as, `renovate[bot]` for the hosted Mend app or your own app if you self-host.
Both show up in the bypass list picker like any other installed app.

A bypass applies to every rule in a ruleset.
If you put the required status checks and the code owner review in the same ruleset, Renovate skips both.
So split them:

1. **Ruleset `ci`**: targets the default branch, requires your status checks, no bypass actors.
2. **Ruleset `review`**: targets the default branch, requires a pull request with "Require review from Code Owners", Renovate in the bypass list.

### Who gets the bypass

GitHub does not check who opened the PR or authored the commit.
It checks the actor which performs the merge or the push against the bypass list.

- Renovate merges its own PR, or pushes its branch to the base branch: the bypass applies.
- A colleague clicks the merge button on the same Renovate PR: they are not in the bypass list, so the code owner reviews are required as usual.
- GitHub's native auto-merge performs the merge: this is not Renovate either, so the PR waits for the code owners.

This keeps the bypass where you want it.
Humans cannot use Renovate's PRs to skip the review, and Renovate has to do the merge itself.

The bypass mode decides which automerge type you can use.

### Branch automerge

For direct pushes, the bypass mode has to be "Exempt".
"Always allow" is not enough here.
With "Exempt" the rules of the `review` ruleset are not evaluated for Renovate at all, and GitHub does not create a bypass entry in the audit log.
Combine this with [`automergeType: "branch"`](https://docs.renovatebot.com/configuration-options/#automergetype):

```json title="renovate.json"
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:best-practices"],
  "packageRules": [
    {
      "description": "Automerge non-major devDependencies without opening a PR",
      "matchDepTypes": ["devDependencies"],
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true,
      "automergeType": "branch"
    }
  ]
}
```

Renovate creates the `renovate/` branch, waits for the status checks on it, and pushes the commit to the base branch if they pass.
If they fail, or stay pending too long, you get a PR as usual, and that PR goes through code owner review like any other.
A nice side effect is that successful updates do not produce PR notifications at all.

### PR automerge

With bypass mode "For pull requests only", Renovate cannot push directly, but it can merge a PR without the code owner review.
As native auto-merge does not count as Renovate, let Renovate merge the PR itself:

```json title="renovate.json"
{
  "packageRules": [
    {
      "matchDepTypes": ["devDependencies"],
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true,
      "platformAutomerge": false
    }
  ]
}
```

Renovate checks that the status checks of the branch are green before it merges.
This also makes [`automergeSchedule`](https://docs.renovatebot.com/configuration-options/#automergeschedule) reliable, as native auto-merge is enabled at PR creation time and does not respect the schedule.

## The review moves into renovate.json

With the bypass in place, the code owners do not review the dependency updates any more.
They review the rules which decide what gets automerged.
Whoever can change the `packageRules` decides what skips CODEOWNERS.
So treat the config with the same care:

- **Own the config.** Add `renovate.json` and, if you use one, your shared preset repository to CODEOWNERS. A preset like `github>my-org/renovate-config` is outside the repository's protection, so protect it there.
- **Keep the automerge rules narrow.** `matchUpdateTypes` and `matchDepTypes` are the first filter. I avoid automerging majors and runtime dependencies without good test coverage. My [previous blog](../renovate_prevent_merging_bugs) covers the testing side.
- **Wait before merging.** [`minimumReleaseAge`](https://docs.renovatebot.com/configuration-options/#minimumreleaseage) gives the ecosystem time to find a compromised or broken release before it lands. `config:best-practices` sets 3 days for npm already.
- **Do not set `ignoreTests`.** It is `false` by default, and the status checks are the only gate left.
- **Treat `gitIgnoredAuthors` as a security setting.** Renovate never automerges a branch which contains commits from somebody else, it comments on the PR that automerge is blocked instead. That is what stops a colleague from pushing a commit to a Renovate branch and getting it merged with Renovate's bypass. [`gitIgnoredAuthors`](https://docs.renovatebot.com/configuration-options/#gitignoredauthors) removes this check for the listed authors: Renovate treats their commits as its own and merges them as its own, past CODEOWNERS. Every author on that list effectively shares Renovate's bypass, so leave it empty in this setup.
- **Mind the token when self-hosting.** The bypass belongs to the app, not to Renovate. Every workflow that can mint a token for that app can push to your default branch, and with "Exempt" those pushes do not show up as bypasses in the audit log. Use a dedicated app for Renovate and do not reuse its credentials for other automation.

Before merging a change to the automerge rules, check which updates it actually affects.
The [Renovate Config Debugger](https://renovate.secustor.dev/) answers "would this update automerge?" for a given dependency, so a reviewer does not have to work through the presets in their head.

## Conclusion

In a monorepo, CODEOWNERS turns every shared dependency update into a review by every team involved.
Keep the code owner review for changes made by humans, let Renovate bypass it through a separate ruleset, and keep the status checks out of reach of any bypass.
The review does not disappear, it moves into `renovate.json`, where one approved rule covers hundreds of updates.

If you need support in implementing Renovate
or building your DEV platform, you can find my contacts on the [hire me](../hire) page.
