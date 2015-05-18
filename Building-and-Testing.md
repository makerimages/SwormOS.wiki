## Dependencies
* A i686-elf cross compiler. The instructions of building one can be found [here](http://wiki.osdev.org/GCC_Cross-Compiler).
* The sources cloned from Github, like so: `git clone https://github.com/makerimages/OSZin`
* GNU Make
* GRUB2
* xorriso
* QEMU

## Building
* Depending on [which branch](https://github.com/makerimages/OSZin/wiki/FAQ#what-is-the-branching-model) you would like to build, run `git checkout branch-name-here` in the project root. The default after cloning is the `master` branch.
* In the project root, simply run `make`
* To fire up a QEMU VM, with OS Zin running, run `make run`. The amount of memory allocated to it can be altered in the project's root `Makefile`.