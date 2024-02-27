Steps to follow for a bi-annual SOFA release (here v23.06):
- Make sure all PR have milestones
- Life cycle in the code
  - disable the deprecated features  : SOFA_DEPRECATED_HEADER --> SOFA_DISABLED_HEADER
(`*_DEPRECATED` --> `*_DISABLED`, regex: `_DEPRECATED.*\([^,]*,*"v22.12"`)  
  - remove the features disabled in v22.12
  - it's also the occasion to check for deprecated code / warnings in SOFA
- Creation of the release branch
  - update ChangeLog, using the categories: Architecture, Modules, Plugins / Projects, Examples / Scenes, Scripts / Tools
  - update version of SOFA in CMake (root + plugins)
- Generate binaries
  - see below what to do when issues occur with SOFA
- Test the release
  - check regular examples
  - check the SoftRobots tutorial (more complex scenes)
  - check the out-of-tree build of a plugin
     - [MyAwesomeComponents](https://github.com/sofa-framework/MyAwesomeComponents/)
     - [SofaPython3](https://github.com/sofa-framework/sofapython3/)
- Update SOFA master branch
  - cherry-pick the ChangeLog
  - bump version towards xx.xx.99
- Make sure plugins are following
  - stable branch compatible with the release branch is created
  - possibly .git/workflows are updated
- Web (sofa-framework.org) update
  - release page
  - download page
  - update tag on applications/plugins "Available in v23.06"
  - update doc SofaPython3
- Publish release
  - GitHub [new release note](https://github.com/sofa-framework/sofa/releases/new)
  - Close milestone and open a new one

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
