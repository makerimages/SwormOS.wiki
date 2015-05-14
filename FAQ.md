## What is the branching model?
> Simple. The `master` branch is the stable, release branch. Everything else are either feature branches, or version branches. `keyboard-dev`, introduced in May 2015, for an example, was created for the development of the PS/2 and Keyboard drivers. Things end up in `master` after development of them has reached feature-completeness fot that specific branch. Version branches, such as `type-dev`for 0.0.X versions are Synced into `master` as frequently as possible, given bugfreeness.

## Name?
> `OSZin` and `OSZin` only. Anything else is wrong.

## Is this a Linux distro?
> NOPE! OSZin is completely written in-house. Though based off of some code examples for getting started with osdev. The C library is a port of Musl. No software ports are made for OSZin yet, as it is still in the early days of dev.