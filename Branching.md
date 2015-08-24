## OS Zin branches

The OS Zin repository contains various `branches`. These contain different stages of the OS. The master branch should **never-ever-ever** be tinkered with directly, this is stable and goes to release for the users. 

Starting version 0.1 release, `version` branches will be introduced. These are the in-development versions of `master` for different versions of the OS. Version branches are manually merged to `master`, once valid (eg. when a feature or a critical bugfix gets completed). 

Version branches should be deleted when 2 more versions since that versions release merge to `master`, have gotten release merges. 

Feature branches are branches that focus on one specific thing at a time. For example, the `pmm-improve` branch, which focuses on the overall usability of the memory management systems, both Physical and Virtual. 

Starting 0.1 release, Feature branches are versioned. This results in a branch structure similar to this:

* master
* 0.2
* Good thing 0.2
* 0.3
* Good thing 0.3


Bugfixes that are critical to the system's operability, are merged into `master` once ready on the `version `branch they apply to.

Once a newer version is merged to `master`, old `versions` drop support and their improvements are not merged into `master`, since that would downgrade it.** Develop only on the latest branches**

