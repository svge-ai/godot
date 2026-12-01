# This fork

This repository is a fork of [godotengine/godot](https://github.com/godotengine/godot). It has two long-lived branches:

- `master` mirrors upstream's `master` untouched. It carries no commit of ours and is only ever fast-forwarded from godotengine/godot, by `.github/workflows/svge-sync-upstream-main.yml` (daily, or by hand). Upstream's workflows are disabled on this fork; only the sync runs.
- `svge-main`, the default branch, is the tag `4.7.2-stable` plus the commits below. Builds that use this fork pin a commit on `svge-main`.

## What `svge-main` carries

Eighteen commits by Preeternal (5 to 7 November 2026), unchanged, from [Preeternal/godot](https://github.com/Preeternal/godot) at `0c6cef56a`: the LibGodot mobile embedding and lifecycle for Godot 4.7 (a host-supplied native surface, `DisplayServerEmbedded`, the lifecycle calls), with the fixes that followed. Preeternal's work builds on [migeran/godot](https://github.com/migeran/godot)'s LibGodot. LibGodot itself (`libgodot_create_godot_instance`) is upstream since Godot 4.6.

On top of those: this file and the sync workflow.

The commits keep their original authors and hashes. Licence: MIT, as Godot (`LICENSE.txt`, `COPYRIGHT.txt`).

## Moving to a later Godot

Rebase the eighteen commits onto the new upstream tag (`master` has it once the sync has run), on a new branch, and move `svge-main` there once its builds pass. Before the old head is replaced, tag it, so a build that pins it can still fetch it.

A change offered upstream goes in a pull request from a topic branch cut from upstream's `master`.
