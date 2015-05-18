## What is the branching model?
> Simple. The `master` branch is the stable, release branch. Everything else are either feature branches, or version branches. `keyboard-dev`, introduced in May 2015, for an example, was created for the development of the PS/2 and Keyboard drivers, but it also ended up including the ACPI drivers, needed for proper PS/2 detection. Things end up in `master` after development of them has reached feature-completeness for that specific branch. Version branches are Synced into `master` as frequently as possible, given bugfreeness.

## Name?
> `OS Zin` and `OS Zin` only. Anything else is wrong. Yes, the repo name is `OSZin` - thanks, Github!

## Is this a Linux distro?
> NOPE! OS Zin is completely written in-house. Though based off of some code examples for getting started with osdev. The C library is a port of Musl. No software ports are made for OS Zin yet, as it is still in the early days of dev.