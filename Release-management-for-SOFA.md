For next release:
- flag to identify AI-aided PR (see contributing)

---
Steps to follow for a bi-annual SOFA release (here v2X.XX):

* [ ] Make sure all PR have milestones ([backport-todo](https://github.com/sofa-framework/sofa/pulls?q=is%3Aopen+is%3Apr+label%3A%22pr%3A+backport+todo%22) + [no milestone](https://github.com/sofa-framework/sofa/pulls?q=is%3Aopen+is%3Apr+no%3Amilestone))
* [ ] Create Release branch v2X.XX
  * [ ] creation of the branch v2X.XX
  * [ ] bump version of SOFA in :
    		\- CMakeLists.txt (root)
    * CMakeLists in applications/plugins (GIT_REF), 
    * Nix package
* [ ] Generate binaries
  * [ ] see below what to do when issues occur with SOFA
* [ ] Test the release
  * [ ] check regular examples
  * [ ] check the SoftRobots tutorial (more complex scenes)
  * [ ] check the out-of-tree build of a plugin
    * [ ] [MyAwesomeComponents](https://github.com/sofa-framework/MyAwesomeComponents/)
    * [ ] [SofaPython3](https://github.com/sofa-framework/sofapython3/)
    * [ ] registration/imageregistration.scn
* [ ] Make sure plugins are following
  * [ ] stable branch compatible with the Release v2X.XX branch is created --> see [plugin script to automatize](https://mybox.inria.fr/smart-link/9e49c057-48cc-493d-93ed-b40937a18cc6/) (read the `README.md` !!!)
  * [ ] possibly .git/workflows are updated (`sofa-branch`) 
* [ ] Update post tests
  * [ ] Release branch v2X.XX : update ChangeLog using script `create-changelog`
  * [ ] master branch
    * [ ] cherry-pick the ChangeLog
    * [ ] [bump version](https://github.com/sofa-framework/sofa/commit/57c63c876db80e85eedd2329f6a7fc23595fc0c3) towards xx.xx.99
      * CMakeLists.txt
      * package.nix
      * pixi.toml
      * Filter build action (reference to latest stable release)
* [ ] Regenerate doc python : [see doc "Automatic updates of the SP3 documentation"](https://github.com/sofa-framework/SofaPython3/wiki/Automatic-updates-of-the-documentation)
* [ ] Website (sofa-framework.org) update
  * [ ] [release page](https://www.sofa-framework.org/wp-admin/post.php?post=24768&action=edit)
  * [ ] [download page](https://www.sofa-framework.org/wp-admin/post.php?post=166&action=edit)
  * [ ] compute checksums
  * [ ] update tag on applications/plugins "[Available in v23.12](https://www.sofa-framework.org/wp-admin/edit-tags.php?taxonomy=portfolio_filter&post_type=portfolio)"
  * [ ] update list of supported plugins : WHICH ONE ?
  * [ ] update doc Linux / Win / MacOS
  * [ ] check validity of WinDepPack
  * [ ] GitHub Discussions post
  * [ ] SOFA web post
  * [ ] update doc SofaPython3
* [ ] Publish release
  * [ ] GitHub [new release note](https://github.com/sofa-framework/sofa/releases/new)
  * [ ] Close milestone and open a new one
* [ ] it's also the occasion to check for deprecated code / warnings in SOFA

![](https://media.tenor.com/AY7Ykibnf4YAAAAC/god-of-thunder-thor.gif)

\==============
Issues detected in SOFA while creating the release
\==============
- fix with a PR
- when fix is merged, cherry-pick the commit from master to the release branch
- we update the Changelog on the release branch
- in case of problems in external plugins :
   - if we have time : fix the plugins in their respective repository
   - if we don't have time : fix plugins in forks (to be proposed in PR later)
