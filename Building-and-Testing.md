## Dependencies
* A `i686-elf` targeting cross compiler. The instructions of building and installing one can be found [here](http://wiki.osdev.org/GCC_Cross-Compiler).
* This repository cloned: `git clone https://github.com/makerimages/OSZin`
* GNU Make
* GRUB2
* xorriso
* QEMU

## Building
* Depending on [which branch](https://github.com/makerimages/OSZin/wiki/FAQ#what-is-the-branching-model) you would like to build, run `git checkout branch-name-here` in the project root. The default after cloning is the `master` branch. There may be more up-to-date code on other branches, such as version branches.
* In the project root of your choosen branch, simply run `make`
* To fire up a QEMU VM, with OS Zin running, do `make run`, after building. The amount of memory allocated to the VM can be altered in the project's root `Makefile`.