Steps to follow for a bi-annual SOFA release (here v23.06):
- Make sure all PR have milestones
- Life cycle in the code
  - deprecated features to disable : SOFA_DEPRECATED_HEADER --> SOFA_DISABLED_HEADER
(`*_DEPRECATED` --> `*_DISABLED`, regex: `_DISABLED.*\([^,]*,*"v22.12"`)  
  - disabled features to remove (v23.06)
  - it's also the occasion to check for deprecated code / warnings in SOFA
- Creation branch
  - update ChangeLog, using the categories: Architecture, Modules, Plugins / Projects, Examples / Scenes, Scripts / Tools
  - update version of SOFA in CMake (root + plugins)
- Generate binaries
  - see below what to do when issues occur with SOFA
- Test the release
  - check the examples
  - check a complex example like the SoftRobots tutorial
  - check the out-of-tree build of a plugin like SofaPython3
- Update SOFA master branch
  - cherry-pick the ChangeLog
  - bump version towards xx.xx.99
- Make sure plugins are following
  - branch is created
  - possibly .git/workflows are updated
- Web update
  - release page
  - download page
- Publish release
  - GitHub release note
  - Close milestone and open a new one

![](https://media.tenor.com/AY7Ykibnf4YAAAAC/god-of-thunder-thor.gif)

====================================
Issues detected in SOFA while creating the release
====================================
- fix with a PR
- when fix is merged, cherry-pick the commit from master to the release branch
- we update the Changelog on the release branch
- in case of problems in external plugins :
   - if we have time : fix the plugins in their respective repository
   - if we don't have time : fix plugins in forks (to be proposed in PR later)
====================================