# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- Every virtual address (`PageSource::map_page`, `initialize`, `initialize_source`,
  `base_virtual_address`, `DEFAULT_BASE_VIRTUAL_ADDRESS`) is a
  `memory_address_kinds::VirtualCpuAddress` in place of a `u64`, so that a physical address or a
  length cannot take its place.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
