# linux-audio

[![HDA Patch Series CI](https://github.com/tengutake/linux-audio/actions/workflows/hda-ci.yml/badge.svg?branch=ci)](https://github.com/tengutake/linux-audio/actions/workflows/hda-ci.yml)

Public fork of `tiwai/sound` for testing and archiving ALSA HDA core patch
series.

## 1. Branch layout

| Branch or tag | Base commit | Status | Purpose |
| --- | --- | --- | --- |
| `ci` | orphan | active | Holds only `README.md`, `branches.json`, and `.github/workflows/hda-ci.yml`. |
| `master` | upstream | mirror | Clean mirror of `tiwai/sound`. |
| `v7.4-hda-unbind` | `87b69755cfd3` (Linux v7.4) | frozen | Snapshot of 5 HDA patches for runtime-PM deadlock reports. |
| `hda-unbind-v7.4-20261229` | `v7.4-hda-unbind` | frozen tag | Annotated tag pinning the frozen Linux v7.4 snapshot. |
| `for-next-hda-unbind` | `e98de5351ed1` (`tiwai/sound` `for-next`) | active | Working series rebased on `tiwai/sound` `for-next`. |

Kernel patch branches contain zero `.github/` files.
All CI automation lives on the orphan `ci` branch so patch series remain clean
for `git format-patch` and upstream review.

## 2. Continuous integration

The `HDA Patch Series CI` workflow runs on a daily schedule and via manual
`workflow_dispatch`.
The `prepare` job reads `branches.json` to generate job matrices dynamically.
Adding a new active branch to CI only requires adding an entry in
`branches.json`.

The workflow runs four checks on `ubuntu-latest`:

- `checkpatch-and-maintainers`: verifies pure kernel branches, checks `Fixes:`
  tags against fetched commits, runs `scripts/checkpatch.pl --strict`, and
  summarizes `scripts/get_maintainer.pl` output.
- `build-hda-matrix`: runs fast targeted `W=1 KCFLAGS=-Werror` builds of
  `sound/hda/` across the branch's configured `build_profiles`
  (`v7.4-gcc-debug`, `for-next-gcc`, `for-next-clang`,
  `for-next-gcc-edge-nopm`, and `for-next-sparse`).
- `bisect-build`: builds `sound/hda/common/` and `sound/hda/codecs/` at every
  commit for branches with `run_bisect: true`.
- `upstream-drift`: applies the branch patches onto live `tiwai/sound`
  `for-next` with strict `git am --no-3way` and reports upstream `sound/hda/`
  commits since the base for branches with `run_drift: true`.
