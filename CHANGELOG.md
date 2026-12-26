# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- Every virtual address (`PageSource::map_page`, `initialize`, `initialize_source`,
  `base_virtual_address`, `DEFAULT_BASE_VIRTUAL_ADDRESS`) is a
  `memory_address_kinds::VirtualCpuAddress` in place of a `u64`, so that a physical address or a
  length cannot take its place.
- `moho_abi` moves from commit `a48dd44` to its release tag `v0.1.0-pre.4`, which adds
  `process::CAPABILITY_INSERT` and new `WrongState` refusals; its changelog lists them. No code
  here changes.
- This crate pins `memory_address_kinds` by its release tag `v0.1.0-pre.1`, at the same commit as
  before. Cargo reads a `tag` and a `rev` as two sources, so a caller that adds either crate must
  name the same tag this crate pins.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
