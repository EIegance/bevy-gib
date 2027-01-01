# bevy-gib

A fork of [Bevy](https://github.com/bevyengine/bevy) with a few changes of our own. This is not an official Bevy repository. For Bevy itself, its documentation and its support, please go to the original.

## Branches

- `gib-0.20` (default): Bevy 0.20.1 plus our changes.
- `main`: a plain copy of Bevy's own `main`. Nothing of ours goes in there.
- A new Bevy version gets its own branch (`gib-0.21` and so on), made from Bevy's release tag. Our changes are brought over one by one.

## Rules for changes

1. Use plain Bevy first, then a plugin. Change the engine only when neither can do it.
2. One change, one branch, one pull request into `gib-0.20`. Keep it small, so it can move to the next Bevy version.
3. Pull requests stay in this repository. Name it every time, because GitHub's tools pick the original by default: `gh pr create --repo EIegance/bevy-gib --base gib-0.20`
4. This repository is public. Write about the engine only: what was missing, what changed, how it was tested. No names of projects that use it, no private code, no private links, no personal data.
5. Keep crate names and version numbers as they are, so plugins made for this Bevy version still fit.
6. Add a line to the list below.

## Our changes

None yet.

## Licence

Same as Bevy: MIT or Apache 2.0, see `LICENSE-MIT` and `LICENSE-APACHE`.
