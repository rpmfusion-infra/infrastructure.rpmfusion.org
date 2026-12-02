---
layout: default
title: BranchProcess
---

# Branch Process

## Prepare
* Add new mash configurations files to bodhi-backend01


## Branch
* Clone the koji repository and setup target

* Add new release into pkgdb

* Update update-koji-fedora to setup the new owner and packages

* Update rpmfusion-tools scritps with new Fedora_BRANCH added.

* Mash with repoview repo name changed( branch/release)

* Update rpmfusion*-release symlinks

* Add fedora updates repository to the just release tag (even if updates for the new branch is empty until GA).


