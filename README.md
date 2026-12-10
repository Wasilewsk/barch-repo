# barch-repo

The pacman repository of barch. This repository holds no package by hand. The
**Repository** workflow builds the packages of
[barch-packages](https://github.com/Wasilewsk/barch-packages) in an `archlinux`
container and publishes the result, with its database, to the `gh-pages`
branch. GitHub Pages serves that branch.

## Use it

Add this to `/etc/pacman.conf`:

```
[barch]
SigLevel = Optional TrustAll
Server = https://wasilewsk.github.io/barch-repo/x86_64
```

Then:

```sh
sudo pacman -Sy barch-installer barch-store
```

The packages are not signed yet, so `SigLevel` says `TrustAll`. Read
[barch-packages](https://github.com/Wasilewsk/barch-packages) before you trust
them.

## When it runs

- on every push to `main`;
- every Monday at 04:00 UTC, which picks up a new tag of a source repository;
- by hand, from the Actions tab.

A run needs about 5 minutes. `x86_64/` on the `gh-pages` branch holds
`barch.db`, `barch.db.tar.zst`, `barch.files` and the packages.

## If Pages is not on

The workflow asks GitHub to serve Pages from the `gh-pages` branch. If that
step prints a note, turn Pages on by hand: Settings, Pages, Source: the
`gh-pages` branch, folder `/`.

## Notes

- A package is built from a tag of its source repository. If a build fails,
  check that the tag exists.
- The working copy of this repository on a laptop gets `x86_64/` and
  `index.html` only on the `gh-pages` branch, not on `main`.
