# Branching

Branch topology, mirror rules, and the upstream sync workflow for Sylius Mx Starter.

## Topology

```text
Sylius/Sylius-Standard            upstream, read-only
        |
        +-- upstream/2.2 --ff--> 2.2 --merge--> main
        |                                       |
        +-- upstream/2.3 --ff--> 2.3            +-- feat/*, fix/*, docs/* --PR--> main
                                                +-- tags (v0.x.y)
```

| Branch | Role | Rules |
|---|---|---|
| `main` | Product branch and GitHub default. Carries the starter docs, configuration, and application work. | PRs target it. Features branch from it. Tags are cut from it. |
| `2.2` | Pristine mirror of `Sylius/Sylius-Standard` 2.2 (LTS baseline). | Fast-forward only. No local commits, no PRs, no docs, no dependency updates. |
| `2.3` | Pristine mirror of `Sylius/Sylius-Standard` 2.3 (evaluation and upgrade path). | Same rules as `2.2`. |
| `feat/*`, `fix/*`, `docs/*`, `chore/*`, `refactor/*` | Short-lived work branches. | Branch from `main`, delete after merge. |

`main` is rooted at `upstream/2.2` so upstream merges stay ordinary fast-forward-friendly merges. It is our line, not an unrelated history.

## Why not commit to the mirrors

A branch that tracks upstream must stay byte-for-byte identical to it. Any local commit on `2.2` or `2.3`:

- makes the next `git merge --ff-only upstream/2.2` fail;
- turns the mirror into a fork, so upstream PRs contain unrelated work;
- hides real upstream changes behind local drift;
- breaks the rule that dependency updates and product work belong to `main`.

This is the standard downstream-fork layout: one pristine branch per upstream line, one product branch, and short-lived topic branches.

## Daily workflow

```bash
git switch main
git pull --ff-only
git switch -c feat/mx-shipping-quote
# work, commit
git push -u origin feat/mx-shipping-quote
```

Open the pull request against `main`, squash-merge it, and delete the branch.

## Syncing a mirror

```bash
git fetch upstream --prune
git switch 2.2
git merge --ff-only upstream/2.2
git push origin 2.2
git switch main
git merge 2.2
```

Use `2.3` in the same commands when syncing the evaluation line. Never merge `main` into a mirror.

If `git merge --ff-only` fails, the mirror has local commits. Stop, find them with `git log upstream/2.2..2.2`, move them to a topic branch, and reset the mirror to upstream. Do not force an ordinary merge.

## Merging upstream into the product branch

```bash
git switch main
git merge 2.2
```

Resolve conflicts on `main`, never by rebasing or rewriting the mirror. Merge `2.3` only when intentionally moving the baseline; see `docs/UPGRADING.md`.

## Upstream contributions

Branch from the mirror, not from `main`:

```bash
git fetch upstream --prune
git switch -c fix/upstream-checkout-total 2.2
# change, commit, push to origin
```

Open the pull request against `Sylius/Sylius-Standard:2.2`. Do not include starter docs or local configuration in that PR. After it merges:

```bash
git fetch upstream --prune
git switch 2.2
git merge --ff-only upstream/2.2
git push origin 2.2
git switch main
git merge 2.2
```

## Tags and releases

- Tag releases from `main` as `v0.x.y` and push the tag explicitly.
- Create a release branch lazily, only when an older release line needs a fix.
- The mirrors are never tagged for a starter release.

## Force pushes

- Force-push only our fork (`origin`), only with `--force-with-lease`, and never `upstream`.
- Mirrors are force-pushed only to follow an upstream history rewrite, after verifying the new upstream tip.
- `main` is not force-pushed once it is shared; fix forward with a revert or a new commit.

## Remote configuration

```bash
git remote -v
# origin    git@github.com:kinetanorte/sylius-mx-starter.git
# upstream  https://github.com/Sylius/Sylius-Standard.git
```

- `origin` push URL is enabled; `upstream` push URL is disabled (`no_push`).
- `origin` fetches all branches through `+refs/heads/*:refs/remotes/origin/*`.
- `2.2` tracks `upstream/2.2`; `2.3` tracks `upstream/2.3`; both push to `origin`.
- `main` tracks `origin/main`.

## GitHub protection

- `2.2` and `2.3`: block force pushes and deletion; restrict direct pushes to maintainers.
- `main`: require pull requests, block force pushes and deletion, require status checks once their names are stable.
- The default branch is `main`.
- Discussions stay disabled; support goes to issues and email.

## Related documents

- `docs/UPGRADING.md` - upstream sync and extension release process.
- `docs/DECISIONS.md` - ADR-016 (topology) and ADR-017 (Dependabot).
- `CONTRIBUTING.md` - contribution rules.
