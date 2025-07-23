Join us every Wednesday **9 am CET** online: [www.sofa-framework.org/sofa-dev-meeting](https://www.sofa-framework.org/sofa-dev-meeting)
# SOFA DEV - Notes

----


# 23/07/2025

### News
- Get ready for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/)
- The team wishes you a nice summer 2025 :beach_with_umbrella: 



### Technical discussions

- Info: [Revert "[Type] Replace fixed_array with std::array"](https://github.com/sofa-framework/sofa/pull/5620)
    - TypeInfo for std::array was missing, leading to 2700 + scene test errors
    - a PR will be reopen to implement it
- [Viser](https://github.com/nerfstudio-project/viser): a library for interactive 3D visualization in Python
- CGAL plugin: responsible for recurrent CI compilation fails. The CGAL or Gmsh projects already providing Python bindings, it sounds reasonable. Let's discuss the reason why we shall keep SOFA components using CGAL
    - Tough template meta programming
    - Attempt using explicit instantiation which did not succceed
    - Could be removed from the CI and still compiled on GitHub
    - Examples using the CGAL codes could be rewritten in Python
    - See issue [#37](https://github.com/sofa-framework/CGALPlugin/issues/37)
- SofaGLFW plugin
    - many [PRs](https://github.com/sofa-framework/SofaGLFW/pulls/) to fix/improve it
    - [Inconsistency with other GUIs #70](https://github.com/sofa-framework/SofaGLFW/issues/70) → closed
    - Keyboard event are layout dependent in ImGui
- Two plugins added as decided by the SOFA Technical Members
    - [#5626 [CMake] Add SofaViscoElastic as a supported plugin](https://github.com/sofa-framework/sofa/pull/5626)
        - Might be some implementation issue. We will wait before supporting it. Request Quentin's feedback
    - [#5625 [CMake] Add SoftRobots.Inverse as supported plugin](https://github.com/sofa-framework/sofa/pull/5625)
        - Already distributed in the release through the CI

### PR review
#### SOFA PR review
- [#5630 [Mapping.Linear] BarycentricMappingTopologyContainerMapper: Various cleanups](https://github.com/sofa-framework/sofa/pull/5630)
Based on 5628. It adds some small cleanups. 
→ keep to review
- [#5628 [Mapping.Linear] BarycentricMappingTopologyContainerMapper: use array for barycentric coefficients](https://github.com/sofa-framework/sofa/pull/5628)
Further to some profiling on the BarycentricMapping, barycentric coefficient are passed by pointers and vectors are allocated and deallocated continuously. This PR optimizes it by creating arrays, which makes it a bit faster. Need more extensive review.
→ keep to review
- [#5624 [examples] Update new default scene with LineAxis](https://github.com/sofa-framework/sofa/pull/5624)
Share a screenshots displaying the change
→ keep to review
- [#5614 [CMake] Use cmake and fetch mechanism for windeppack](https://github.com/sofa-framework/sofa/pull/5614)
Looks good for conda. Documentation page describing how to setup the WinDepPack
→ keep to review
- [#5611 [All] CMake: an other round of speedup (configure stage)](https://github.com/sofa-framework/sofa/pull/5611)
→ ready & merged
- [#5603 [SceneChecking] Add checks for PenalityContactForceField](https://github.com/sofa-framework/sofa/pull/5603)
→ ready
- [#5595 [Engine.Generate] Cleaning volume engines](https://github.com/sofa-framework/sofa/pull/5595)
Both components are computing the volume from a mesh (volumetric or surface mesh). Rename might be necessary. We could merge both components. All this could be done in another PR. Let's wait for Eulalie's feedback regarding the error message
→ keep to review
- [#5571 [Sofa.Core] Add a registerToFactory template function in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5571)
An example was expected on TrailRenderer since it was templated. But the suggested approach works only for a single template, will need to use a template parameter pack to solve it.
→ to be rediscussed
- [#5566 [Sofa.Core] Merge DAGNode in Node](https://github.com/sofa-framework/sofa/pull/5566)
Expected changes were done, another pass of review is required. To be noted, a lot of comments involving TODOs are present.
→ keep to review
- [#5562 [CMake] Add way to parametrize globally where to relocate plugins, projects and applications](https://github.com/sofa-framework/sofa/pull/5562)
Just need to check if the scene tests are passing. Wait for the CI
→ keep to review
- [#5558 [CMake] Clean CMake lists to be able to enforce global configuration of output folders](https://github.com/sofa-framework/sofa/pull/5558)
Errors, the PR needs to be refreshed
→ wip
- [#5557 [Simulation] Introduce function to visit mappings according to the mapping graph](https://github.com/sofa-framework/sofa/pull/5557)
This is a first brute force version. This replicates the scene graph behavior onto the mapping graph. Not the most optimized one, but a working one taking dynamic changes into account. Performances could be kept in mind for future optimization
→ to be rediscussed with Christian

#### SOFAPYTHON3 PR review
- [#524 Update version in package.nix](https://github.com/sofa-framework/SofaPython3/pull/524)
→ ready
- [#522  Update documentation: ImGui, Qt, and Python env](https://github.com/sofa-framework/SofaPython3/pull/522)
Possibly remove the mention to SofaRuntime to load ImGui and use `import SofaImGui` instead
→ keep to review
- [#520 Add Node constructor with kwargs](https://github.com/sofa-framework/SofaPython3/pull/520)
CI is failing due to the setup environment. Harmless for SofaPython3 but useful for the Prefab (or later, e.g. to handle transformation). Relaunch CI
→ keep to review
- [#517 CMake: avoid searching Python files multiple times](https://github.com/sofa-framework/SofaPython3/pull/517)
Speed up the CMake process of SofaPython3. Especially for `CMake > 3.24.0`
→ ready & merged
- [#514 [Examples] Add a script to access contact forces](https://github.com/sofa-framework/SofaPython3/pull/514)
Update the example using the VisualVectorField component recently introduced
→ wip
- [#513 register objects from auto-loaded plugins](https://github.com/sofa-framework/SofaPython3/pull/513)
Register all objects from the default plugin list, as done in runSofa
→ ready
- [#511 Use real copy instead of converting to string for when calling addObject or addChild](https://github.com/sofa-framework/SofaPython3/pull/511)
This PR was meant for adding numpy 2 compatibility. But it is too heavy just for the compatibility. Another fix has been introduced. Now this PR is more on avoiding passing through a string representation of the input data and instead use a copy. But this is not possible with the current state of the factory. A roadmap on the refactoring of the factory needs to be defined by Damien and Paul.
→ wip
- [#505 Add python binding for Mappings](https://github.com/sofa-framework/SofaPython3/pull/505)
Feature already successfully tested. Examples might be too simple, more advanced should be showcased. This could be done in another PR
→ ready

#### DOC PR review
- [Many PRs are open](https://github.com/sofa-framework/doc/labels/pr%3A%20status%20to%20review), including several on the documentation generation for plugins. It will be reviewed in the coming days

#### CI PR review
- [#74 Update numpy version for python over 3.10](https://github.com/sofa-framework/ci/pull/74)
→ ready


#### CGALPLUGIN PR review
- [#36 Try reducing object file creation ram requirement](https://github.com/sofa-framework/CGALPlugin/pull/36)
See technical discussions
→ closed


### PR merged within the week
#### SOFA PR merged
- [#5623 [Plugins] Fix compilation regarding qt code now activated](https://github.com/sofa-framework/sofa/pull/5623)
- [#5629 [Helper] Add path to icons to fix release error not finding icons](https://github.com/sofa-framework/sofa/pull/5629)
- [#5627 [image] Deactivate image gui by default](https://github.com/sofa-framework/sofa/pull/5627)
- [#5619 [GitHub] Add new label in label-checker.yml](https://github.com/sofa-framework/sofa/pull/5619)
- [#5618 [Project] Start dev phase v25.12](https://github.com/sofa-framework/sofa/pull/5618)
- [#5622 [Helper] Add path to icons to fix release error not finding icons](https://github.com/sofa-framework/sofa/pull/5622)
- [#5621 [All] Fix last use of Sofa.GUI.Qt](https://github.com/sofa-framework/sofa/pull/5621)
- [#5620 Revert "[Type] Replace fixed_array with std::array"](https://github.com/sofa-framework/sofa/pull/5620)
- [#5617 [CHANGELOG] Update for v25.06](https://github.com/sofa-framework/sofa/pull/5617)

#### SOFAPYTHON3 PR merged
- [#521 [examples] Update examples using imgui as default](https://github.com/sofa-framework/SofaPython3/pull/521)
- [#503 [STLIB] Add the unified "add" in Sofa.Core.Node](https://github.com/sofa-framework/SofaPython3/pull/503)
- [#523 Fix legacy version in RAII mechanism for numpy compatibility ](https://github.com/sofa-framework/SofaPython3/pull/523)
- [#518 Use built in method numpy.set_printoptions in addObject/addChild methods to enable numpy 2 ](https://github.com/sofa-framework/SofaPython3/pull/518)

#### BEAMADAPTER PR merged
- [#198 Change notify step according to changes made to REST API of server](https://github.com/sofa-framework/BeamAdapter/pull/198)



#### SOFAGLFW PR merged
- [#220 Fix signature loadFile in ImGuiGUIEngine](https://github.com/sofa-framework/SofaGLFW/pull/220)
- [#219 Fix lights when reloading the scene](https://github.com/sofa-framework/SofaGLFW/pull/219)
- [#218 Remove reset function and call load instead](https://github.com/sofa-framework/SofaGLFW/pull/218)
- [#217 Allow selection in Log window](https://github.com/sofa-framework/SofaGLFW/pull/217)
- [#216 Fix scale of the repeated background image](https://github.com/sofa-framework/SofaGLFW/pull/216)
- [#215 Add F11 for usual full screen](https://github.com/sofa-framework/SofaGLFW/pull/215)


#### SOFA.QT PR merged
- [#14 adapt to #5539](https://github.com/sofa-framework/Sofa.Qt/pull/14)
- [#17 Change notify step according to changes made to REST API of server](https://github.com/sofa-framework/Sofa.Qt/pull/17)


#### CGALPLUGIN PR merged
- [#34 adapt to #5539](https://github.com/sofa-framework/CGALPlugin/pull/34)
- [#35 Change notify step according to changes made to REST API of server](https://github.com/sofa-framework/CGALPlugin/pull/35)

#### REGISTRATION PR merged
- [#28 Change notify step according to changes made to REST API of server](https://github.com/sofa-framework/Registration/pull/28)

#### PLUGINEXAMPLE PR merged
- [#20 Change notify step according to changes made to REST API of server](https://github.com/sofa-framework/PluginExample/pull/20)



#### SOFA.METIS PR merged
- [#15 Change notify step according to changes made to REST API of server](https://github.com/sofa-framework/Sofa.Metis/pull/15)


---

# 16/07/2025

### News
- Get ready for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/)
- The team wishes you a nice summer 2025 :beach_with_umbrella: 

### Technical discussions

- [#518 Use built in method numpy.set_printoptions in addObject/addChild methods to enable numpy 2](https://github.com/sofa-framework/SofaPython3/pull/518)
Enforce numpy to use the legacy representation in order to support string conversion for Data. Using the RAII mechanism. PR is ready
- AdaptiveBeamMapping in BeamAdapter: this component allows to map a 3D  model onto a beam model and thus calculate forces on the mesh (pneumatic, elastic) and project them onto the beam. API changed since Paul Chaillou's PhD thesis. Await Quentin's feedback regarding the BeamInterpolation object
- SofaGLFW / ImgGui : some features are still missing
    - :leftwards_arrow_with_hook: button ImGui is doing `reset()`
    - Other features: align on axis, changing the focus point, recently opened files; mouse incision, select in Logs
- [#5611 [All] CMake: an other round of speedup (configure stage)](https://github.com/sofa-framework/sofa/pull/5611)
    - This PR exploits the optimization available in `sofa_find_packages()`. Applying it to all \*Config.in, it avoids re-finding packages that are already found. This is already enough to gain time on configure on windows. PR seems ready, just awaits for Alex's feedback
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
    - Follow-up of a DAG-related discussion with Alex. All DAG-XXX is meaningless since we support nothing else than DAG (before Tree was existing). All could be simply Node, Context and Simulation. This PR is based on [#5566](https://github.com/sofa-framework/sofa/pull/5566). See below
- [#5566 [Sofa.Core] Merge DAGNode in Node](https://github.com/sofa-framework/sofa/pull/5566)
    - This PR merges both DAGNode and Node. Some part of the code where DAG used the design pattern 'call super' has been refactored in a quick way (just changed the call to super to a call to self method). But it might be better to refactor it completely because there is no purpose of having this call to another method anymore.
- [#5608 [Sofa.Core] Merge BaseContext and Context](https://github.com/sofa-framework/sofa/pull/5608)
    - Node implementation is inheriting from BaseNode and BaseContext. Merging the two is a complex move. Damien is looking for Context and BaseContext: again no clear explanation why we keep two layers. Context would be merged into BaseContext since it requires less code change (testing purpose). See diff in [this commit](https://github.com/sofa-framework/sofa/pull/5608/commits/94fc28d54f0a1322db9bd491b1d3139808444355). The question that arised is:
        - why keeping DAGSimulation → [#5610](https://github.com/sofa-framework/sofa/pull/5610)
        - why does the Node class inherits from both BaseNode and BaseContext. We must clarify why we want to differ a Node and a Context (*architecture questioning*)
- [#5571 [Sofa.Core] Add a registerToFactory template function in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5571)
    - This removes the class name from the method symbol, using templates to pass the class name. This eases the process of refactoring using IDE.  
    - The specialization of the `registerToFactory<template class T>` could be done automatically by providing a default templated implementation. But in that case we would need a static argument in all classes containing the help string of the factory along with a SFINAE-like mechanism to enable this default implementation when this help string is available.  
- Data in components for rendering : two purposes are supported. 1) Live introspecting (debug) 2) actual expected visualization of Data in a scene. For the 1) we should have options in ImGui that is supporting the user in its scene development


### PR review
#### SOFA PR review
- [#5614 [CMake] Use cmake and fetch mechanism for windeppack](https://github.com/sofa-framework/sofa/pull/5614)
Relying on #5550. We need to merge it before this one.
→ ready
- [#5611 [All] CMake: an other round of speedup (configure stage)](https://github.com/sofa-framework/sofa/pull/5611)
→ approved, await Alex's review
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
→ discussed in technical discussions
- [#5608 [Sofa.Core] Merge BaseContext and Context](https://github.com/sofa-framework/sofa/pull/5608)
→ discussed in technical discussions
- [#5605  [Helper] Remove default value on OptionGroup ](https://github.com/sofa-framework/sofa/pull/5605)
It might be better to keep track of the fact that this OptionGroup has been set or not. And if it hasn't been set when calling the 'get' method, then throw a warning. 
→ wip
- [#5604 [Response] Clean init of CollisionResponse](https://github.com/sofa-framework/sofa/pull/5604)
Missing scene tests
→ Wait for the CI
- [#5603 [SceneChecking] Add checks for PenalityContactForceField](https://github.com/sofa-framework/sofa/pull/5603)
Missing scene tests, it may trigger massive warnings in scene which do not define the contactStiffness data in the case of PenalityContactForceField
→ wait the CI
- [#5601 [Sofa.Core] Refactor extern template to minimize code duplication](https://github.com/sofa-framework/sofa/pull/5601)
This PR avoids having to write multiple times the extern explicit instantiation. But it is currently failing on some OS. It might be because it is in the header and the inclusion order doesn't allow the compilator to have access to all templated instantiations when needed.
→ wip
- [#5595 [Engine.Generate] Cleaning volume engines](https://github.com/sofa-framework/sofa/pull/5595)
Implements changes expected in [#5525](https://github.com/sofa-framework/sofa/pull/5525). Missing changes asked for links.
→ keep to review
- [#5591 [StateContainer] Deprecated visualization Data](https://github.com/sofa-framework/sofa/pull/5591)
CI says no. Tests on scenes might massively fail (since the `showObject` Data will disappear). What about the ability to show indices ? HAs it been moved to a new component ? 
→ wip
- [#5590 [Visual] introduce component to visualize a vector field](https://github.com/sofa-framework/sofa/pull/5590)
→ ready & merged
- [#5571 [Sofa.Core] Add a registerToFactory template function in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5571)
→ See technical discussions
- [#5568 [SceneChecking] Introduce check on mappings and states in a Node](https://github.com/sofa-framework/sofa/pull/5568)
Scene tests need ot be fixed
→ keep to review
- [#5566 [Sofa.Core] Merge DAGNode in Node](https://github.com/sofa-framework/sofa/pull/5566)
Clean the refactoring regarding the call super, else seems fine
→ wip
- [#5562 [CMake] Add way to parametrize globally where to relocate plugins, projects and applications](https://github.com/sofa-framework/sofa/pull/5562)
Wait for the scene tests then ready
→ keep to review
- [#5539 [Type] Replace fixed_array with std::array](https://github.com/sofa-framework/sofa/pull/5539)
Unit tests are just timeouting, PR is fine
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5613 [CMake] Bump SOFA version v25.06.00](https://github.com/sofa-framework/sofa/pull/5613)
- [#5222 [tools] generate stubfiles during packaging](https://github.com/sofa-framework/sofa/pull/5222)
- [#5602 [Helper] Add check in OptionGroup](https://github.com/sofa-framework/sofa/pull/5602)
- [#5588 [Visual] Introduce component to visualize a point cloud](https://github.com/sofa-framework/sofa/pull/5588)
- [#5587 [Scene] Modernize DataDisplay scene](https://github.com/sofa-framework/sofa/pull/5587)
- [#5559 [SofaImplicitField] Add python binding to ScalarField](https://github.com/sofa-framework/sofa/pull/5559)
- [#5585 [Rendering2d] Support change of color scheme with callback](https://github.com/sofa-framework/sofa/pull/5585)
- [#5584 [Mapping.Linear] DistanceFromTargetMapping: Build indices list if not defined by user](https://github.com/sofa-framework/sofa/pull/5584)
- [#5583 [Spring] Fix empty stiffness container](https://github.com/sofa-framework/sofa/pull/5583)
- [#5598 [Core] Fix DisplayFlags with showCollision](https://github.com/sofa-framework/sofa/pull/5598)

#### SOFAPYTHON3 PR merged
- [#515 Update notify dash](https://github.com/sofa-framework/SofaPython3/pull/515)
- [#509 Add explicit getter and setter for datas](https://github.com/sofa-framework/SofaPython3/pull/509)
- [#508 Introduce bindings for SceneCheck](https://github.com/sofa-framework/SofaPython3/pull/508)


#### SOFAGLFW PR merged
- [#211 Shortcut to reload, plus cleaning](https://github.com/sofa-framework/SofaGLFW/pull/211)
- [#212 Install dependencies libraries glfw and nfd on Windows](https://github.com/sofa-framework/SofaGLFW/pull/212)


#### SOFA.QT PR merged
- [#13 Fix relocation of Sofa.Qt](https://github.com/sofa-framework/Sofa.Qt/pull/13)
- [#16 Add find module for QGLViewer](https://github.com/sofa-framework/Sofa.Qt/pull/16)


---
# 09/07/2025

### News
- Get ready for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/)
- [Roadmap v25.12](https://www.sofa-framework.org/consortium/roadmap/) is out


### Technical discussions

- Check needed features for GLFW
    - Fred is in the process of improving the node searching behavior
    - Maybe the most important one listed in issue and still missing are the keyboard shortcut
    - We are also missing the ability to create a video of the execution in the GUI (e.g. save automatically a screenshot by frame)
- Refactoring of the SofaPython [Bindings/Modules](https://github.com/sofa-framework/SofaPython3/tree/master/bindings/Modules/src/SofaPython3)
    - To ease the use of modules/bindings, we should rename them to match the one in SOFA since SOFA NG
    - It would require a compatibility layer which doesn't seem trivial
    - Maybe a coding sprint would be good for this task
- [#5571 [Sofa.Core] Add a registerToFactory template function in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5571)
    - TrailRenderer is the only component that is templated here. But it is the case of most of the components in SOFA. So we would like to see how it works with such a component to decide whether we want this in the core or not.
- [#4991 [Collision] ADD optional viscous friction at sliding  contact points](https://github.com/sofa-framework/sofa/pull/4991)
    - Paul will do the work on adding it into SOFA, the feature is interesting.


### PR review
#### SOFAPYTHON3 PR review
- [#511 Use real copy instead of converting to string for when calling addObject or addChild](https://github.com/sofa-framework/SofaPython3/pull/511)
This PR fix the issue with numpy 2. But it increases the strictness of data list formatting. Seems dangerous for a release. But it seems important to be compatible with numpy 2. Let's push it to enable this for the release. 
→ keep to review
- [#509 Add explicit getter and setter for datas](https://github.com/sofa-framework/SofaPython3/pull/509)
→ ready
- [#508 Introduce bindings for SceneCheck](https://github.com/sofa-framework/SofaPython3/pull/508)
→ ready

### PR merged within the week
#### SOFA PR merged
- [#5577 [IO] Clean VTKExporter](https://github.com/sofa-framework/sofa/pull/5577)
- [#5576 [Core,StateContainer] Remove unused aliases](https://github.com/sofa-framework/sofa/pull/5576)
- [#5569 [Core] Visitor to have the same logic for backward and forward](https://github.com/sofa-framework/sofa/pull/5569)
- [#5525 [Engine.Generate] New components to compute volume from meshes](https://github.com/sofa-framework/sofa/pull/5525)
- [#5589 [Collision.Geometry] SphereModel: remove duplicated return statement](https://github.com/sofa-framework/sofa/pull/5589)
- [#5518 [CollisionModel] Rename proximity data to contactDistance](https://github.com/sofa-framework/sofa/pull/5518)
- [#5586 [Rendering3D] Minor cleaning of DataDisplay](https://github.com/sofa-framework/sofa/pull/5586)
- [#5528 [SlidingLagrangianConstraint] Fix SlidingLagrangianConstraint and make it compatible with Rigids](https://github.com/sofa-framework/sofa/pull/5528)


#### BEAMADAPTER PR merged
- [#195 Apply modification from SOFA PR 5518](https://github.com/sofa-framework/BeamAdapter/pull/195)


#### CI PR merged
- [#73 Activate imgui on fedora](https://github.com/sofa-framework/ci/pull/73)

#### SOFAGLFW PR merged
- [#209 Backport all fix commits and new widgets](https://github.com/sofa-framework/SofaGLFW/pull/209)
- [#208 Inform vparams OpenGL is supported](https://github.com/sofa-framework/SofaGLFW/pull/208)
- [#207 Adapt to 5539](https://github.com/sofa-framework/SofaGLFW/pull/207)

#### REGRESSION PR merged
- [#82 Apply modification from SOFA PR 5518](https://github.com/sofa-framework/Regression/pull/82)

#### SOFA.QT PR merged
- [#15 Set the least priority to the deprecated GUIs](https://github.com/sofa-framework/Sofa.Qt/pull/15)

----

# 02/07/2025

### News
- Get ready for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/)
- [Roadmap v25.12](https://www.sofa-framework.org/consortium/roadmap/) is out


### Technical discussions

- Feedback from Slicer Week
    - Many people interested in SOFA (medical, soft-robotics)
    - SOFA launchable on any server using rpyc
    - Several fixes on CMake
- Interest in Gaussian Splatting
    - CNRS call is an opportunity
    - Create easily 3D environment, use for collision detection (LDI)
    - e.g. method [Nerf](https://github.com/graphdeco-inria/nerfshop)
- Roadmap topics
    - Create GitHub projects
    - Notify persons in charge
- PoC about the DataTypes
    - Plugin SOFA to test the creation of a new DataType: https://github.com/alxbilger/DataTypes
    - Understand what was needed to create a new DataType
        - it depends on how you use it, and which class is using it
        - here : case where it is used by a MechanicalObject
        - :warning: this work has only been done until the build of a templated MechanicalObject passed. No runtime tests has been performed
    - Observations
        - Heavy to implement : [500 lines](https://github.com/alxbilger/DataTypes/blob/master/src/DataTypes/CustomDataType.h) just to describe a new DataType
        - VecCoord, Real etc. are cumbersome to redefine but using std::vector it can be shorten
        - Important underlying dependency on MatrixDeriv: a function was introduced in MechanicalObject when working on the new matrix type for constraints (note that MatrixDeriv looks very much like a CompressedRawSparseMatrix which makes it not generic at all)
        - Link between Data (relying on AbstractDataTypeInfo) might need to be refactored too
        - All this is a large project, not urgent to rush in
    - Strategy
        - A reasonable strategy could be to work on a more generic refactoring of MatrixDeriv in MechanicalObject
        - It could be design as a `C++` concept
- Windows remarks
    - Execution of Python unit tests on Windows should be re-activated
    - Slow configuration on CMake since some weeks (generation takes +180s)



### PR review
#### SOFA PR review
- [#5580 [StateContainer] More efficient draw](https://github.com/sofa-framework/sofa/pull/5580)
Might soon be closed and a new component will be introduced later to extact all drawing features from the MechanicalObject.
→ closed
- [#5576 [Core,StateContainer] Remove unused aliases](https://github.com/sofa-framework/sofa/pull/5576)
→ ready
- [#5571 [Sofa.Core] Add a registerToFactory template function in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5571)
Discussion ongoing
→ keep to review
- [#5569 [Core] Visitor to have the same logic for backward and forward](https://github.com/sofa-framework/sofa/pull/5569)
`testTags` is already implemented `runVisitorTask` the code is therefore simplified and homogeneized
→ ready
- [#5568 [SceneChecking] Introduce check on mappings and states in a Node](https://github.com/sofa-framework/sofa/pull/5568)
Check that when a mapping is defined, a state should be defined in the same node. This is a strong condition on the design for visitors to execute properly. Make it an error.
→ keep to review
- [#5562 [CMake] Add way to parametrize globally where to relocate plugins, projects and applications](https://github.com/sofa-framework/sofa/pull/5562)
Trigger the scene-tests and then ready
→ keep to review
- [#5559 [SofaImplicitField] Add python binding to ScalarField](https://github.com/sofa-framework/sofa/pull/5559)
Trigger the scene-tests and then ready
→ keep to review
- [#5558 [CMake] Clean CMake lists to be able to enfore global configuration of output folders](https://github.com/sofa-framework/sofa/pull/5558)
CMake properties could be defined in Config. Could be done as a macro.
→ keep to review
- [#5550 [Config] Add new macro for fetching dependencies](https://github.com/sofa-framework/sofa/pull/5550)
Add as many comments as possible. Homogeneize the macro used in SOFA and in plugins
→ keep to review
- [#5539 [Type] Replace fixed_array with std::array](https://github.com/sofa-framework/sofa/pull/5539)
Require more changes (fix in plugins)
→ wip
- [#5528 [SlidingLagrangianConstraint] Fix SlidingLagrangianConstraint and make it compatible with Rigids](https://github.com/sofa-framework/sofa/pull/5528)
Math have been checked and geometrically validated. Simplification is done due to the missing Hessian information. This would require an API evolution
→ ready
- [#5525 [Engine.Generate] New components to compute volume from meshes](https://github.com/sofa-framework/sofa/pull/5525)
This PR transfers code from plugin. The code contains some little mistakes (e.g. cosmetic changes, raw pointers instead of links, semantic consistency). But this should not be fixed in this PR but in a future one. To rebase then merge.
→ ready
- [#5518 [CollisionModel] Rename proximity data to contactDistance](https://github.com/sofa-framework/sofa/pull/5518)
Reviews taken into account
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5552 [GitHub] Add dependabot for monthly update of github-actions](https://github.com/sofa-framework/sofa/pull/5552)
- [#5564 [Lagrangian.Model] BilateralLagrangianConstraint: enforce disabled state in getConstraintResolution](https://github.com/sofa-framework/sofa/pull/5564)
- [#5527 [Visual] Add a new component drawing an AABB](https://github.com/sofa-framework/sofa/pull/5527)


#### SOFAPYTHON3 PR merged
- [#504 Add a function to get the kinetic and potential energy of a node from a python script](https://github.com/sofa-framework/SofaPython3/pull/504)


#### SOFAGLFW PR merged
- [#204 Add support of custom GUIs](https://github.com/sofa-framework/SofaGLFW/pull/204)
- [#192 Add option to Draw the scene Bounding Box](https://github.com/sofa-framework/SofaGLFW/pull/192)


---
# 25/06/2025

### News
- SOFA Technical Committee took place, now heading towards the SOFA Week 2025
    - [Symposium](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Symposium)
    - [STC#20](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#STC)
    - [Training](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Training)
    - [Awards contest](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Awards)
- DEFROST team will again organize a soft robotics summer school in 2026 in Lille, sponsored by IEEE RAS! 
- Consortium took part in the 2RM meeting gathering French engineers in soft-robotics
- [Roadmap v25.12](https://www.sofa-framework.org/consortium/roadmap/) is out


### Technical discussions

- Discuss and collectively decide about the mapping graph
    - where to store the mapping graph
        - root context
        - assembly component
        - animation loop
        - Simulation data structure for each simulation (started refactoring of this singleton) with: node (root), graph (mapping), execparams
    - when to trigger its update
        - each usage
        - each time step\*
        - each change in the scene graph\*
        - each change in the mapping graph (using callbacks on Links)
    - see PR [#5557](https://github.com/sofa-framework/sofa/pull/5557) which introduces a function to visit mappings according to the mapping graph
        - way simpler approach
        - relying on brute force approach (quadratic-order search on the number of "edges"/mapping connection)
        - ongoing work to evaluate the need to create the mapping graph
        - exploiting parallelism would be possible, but manually
- COAL
    - SIMD data structure x8 speedup expected
    - for SOFA, it was intended to use Eigen (vector and matrices) which is using SIMD structure too





### PR review
#### SOFAPYTHON3 PR review
- [#504 Add a function to get the kinetic and potential energy of a node from a python script](https://github.com/sofa-framework/SofaPython3/pull/504)
Some functions of the SOFA Forcefields do not implement the getPotentialEnergy, thus returning 0. The PR is fine as is.
→ ready




#### DOC PR review
- [#194 [GitHub] Add the SofaGLFW README to describe the new GUI](https://github.com/sofa-framework/doc/pull/194)
Path issues to be solved
→ wip
- [#193 Clarify how to run SOFA, mention SofaPython3 and the new GLFW-ImGUI](https://github.com/sofa-framework/doc/pull/193)
→ keep to review


#### SOFAGLFW PR review
- [#204 Add support of custom GUIs](https://github.com/sofa-framework/SofaGLFW/pull/204)
Possibility to create a new GUI based on ImGui. This is done for a C++ implementation (CameraGUI is based on the BaseAdditionalGUI) however the Python version to create a new GUI using the ImGui binding (based on our version of ImGui) is not yet implemented. PR is ready, another review would be welcome
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#5555 [FEM.Elastic] Use triangle area function](https://github.com/sofa-framework/sofa/pull/5555)
- [#5532 [Elastic] Generalize the use of Tetrahedron::volume](https://github.com/sofa-framework/sofa/pull/5532)
- [#5494 [CMake] Add SofaSphFluid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5494)
- [#5530 [Visual] VisualStyle: Set flags at init()](https://github.com/sofa-framework/sofa/pull/5530)
- [#5491 [CMake] Add BeamAdapter.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5491)
- [#5493 [CMake] Add SofaDistanceGrid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5493)
- [#5492 [CMake] Add SoftRobots.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5492)
- [#5544 [FEM.Elastic] Avoid copy when reading rest position](https://github.com/sofa-framework/sofa/pull/5544)
- [#5512 [SofaMatrix] Introduce widget to visualize a matrix in the GUI using imgui](https://github.com/sofa-framework/sofa/pull/5512)

#### BEAMADAPTER PR merged
- [#196 [CUDA] Fix compilation with GCC](https://github.com/sofa-framework/BeamAdapter/pull/196)

#### CI PR merged
- [#72 Filter CUDA extensions](https://github.com/sofa-framework/ci/pull/72)

#### SOFAGLFW PR merged
- [#202 Introduce material widget](https://github.com/sofa-framework/SofaGLFW/pull/202)
- [#203 Fix MacOS build](https://github.com/sofa-framework/SofaGLFW/pull/203)

#### CGALPLUGIN PR merged
- [#33 Fix CGAL >=4.13 compat for tests with image plugin](https://github.com/sofa-framework/CGALPlugin/pull/33)


---

# 18/06/2025

### News
- SOFA Technical Committee took place last week in Strasbourg
    - Report incoming
    - Interesting discussions and good times :beers: as always!
- DEFROST team will again organize a soft robotics summer school in 2026 in Lille, sponsored by IEEE RAS! 


### Technical discussions
- Internship ended in Lille on a customized GUI in C++. In Python, the internship did not successfully completed a demo (no best ImGui Python library).
- [#5539 [Type] Replace fixed_array with std::array](https://github.com/sofa-framework/sofa/pull/5539)
    - Complex to inherit from `std::array` when using advanced mechanisms such as traits or concepts
    - Super breaking currently, still need a lot of work to make it work. It therefore questioned the interest in pursuing further this change. Dev team estimates it worth changing.
    - Possibly push towards removing Vec and Mat
    - Wait the PR progresses a bit before notifying reviewers


### PR review
#### SOFA PR review
- [#5539 [Type] Replace fixed_array with std::array](https://github.com/sofa-framework/sofa/pull/5539)
→ see technical discussions (to be continued)
- [#5532 [Elastic] Generalize the use of Tetrahedron::volume](https://github.com/sofa-framework/sofa/pull/5532)
Test failing to be fixed. This might also be used in the Mass objects
→ wip
- [#5530 [Visual] VisualStyle: Set flags at init()](https://github.com/sofa-framework/sofa/pull/5530)
This fixes the fact that the cube was not shoing int he first frame of the new main simulation. 
→ ready
- [#5528 [SlidingLagrangianConstraint] SlidingLagrangianConstraint and make it compatible with Rigids](https://github.com/sofa-framework/sofa/pull/5528)
This PR fixes the failing scene on the CI. Thinking about how to check constraint derivatives. Take into account the comment reviews
→ keep to review
- [#5527 [Visual] Add a new component drawing an AABB](https://github.com/sofa-framework/sofa/pull/5527)
Take reviews into account
→ keep to review
- [#5525 [Engine.Generate] New components to compute volume from meshes](https://github.com/sofa-framework/sofa/pull/5525)
Naming convention about Tetrahedra vs Tetrahedrons. We would prefer tetrahedra. Renaming could be performed
→ ready
- [#5518 [CollisionModel] Rename proximity data to contactDistance](https://github.com/sofa-framework/sofa/pull/5518)
Add a comment and take suggestions into account
→ keep to review 
- [#5494 [CMake] Add SofaSphFluid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5494)
Strange behavior that everything is passing, check this. Based on two previous PR, run [force-full-build]
→ keep to review
- [#5493 [CMake] Add SofaDistanceGrid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5493)
Run [force-full-build]
→ ready
- [#5492 [CMake] Add SoftRobots.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5492)
Run [force-full-build]
→ ready
- [#5491 [CMake] Add BeamAdapter.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5491)
Run [force-full-build]
→ keep to review


#### CI PR review
- [#72 Filter CUDA extensions](https://github.com/sofa-framework/ci/pull/72)
→ ready

#### SOFAGLFW PR review
- [#192 Add option to Draw the scene Bounding Box](https://github.com/sofa-framework/SofaGLFW/pull/192)
Linked to [#5527](https://github.com/sofa-framework/sofa/pull/5527). In Qt GUI, qglviewer was implementing this feature. Now, a dedicated component is implementing the rendering of the visual bounding box. This component is added dynamically in the scene.
Why not creating a filtering of such components (also like RequiredPlugin) to make them invisible in the graph.
→ ready

---

# 04/06/2025

### News
- :loudspeaker: SOFA Technical Committee
    - [Last minute registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration/):exclamation: 
    - Program online: [sofa-framework.org/stc19/program](https://www.sofa-framework.org/stc19/program)


### Technical discussions
- Discussion about the Assimp plugin
    - Outsource the code
    - Deactivate on the CI
- Addressed topics at "*Réseaux Thématiques Inria*"
    - Scientific computing : date being defined
    - Robotics : differentiable simulation
    - LLM : Lyon in October
- Plugin dashboard : make sure to get the triggered Actions updating the dashboard
- SOFA dashboard is currently having one scene time-outing : SlidingLagrangianConstraint.scn. Alex will investigate it


### PR review
#### SOFA PR review
- [#5520 [SofaCUDA] Fix warning regarding type of deviceIsValid](https://github.com/sofa-framework/sofa/pull/5520)
Merge first [#5517](https://github.com/sofa-framework/sofa/pull/5517) and rebase.
→ ready
- [#5518 [CollisionModel] Rename proximity data to contactDistance](https://github.com/sofa-framework/sofa/pull/5518)
Suggestion has been made to rename it instead proximityDistance since it is a proximity used, then the contact/alarmDistance will be used in the process
→ keep to review
- [#5517 [SofaCUDA] Fix OOT compilation of plugin depending on SofaCUDA](https://github.com/sofa-framework/sofa/pull/5517)
→ ready
- [#5513 [CMake] Add SofaMatrix.Qt to the presets](https://github.com/sofa-framework/sofa/pull/5513)
Export of target in some plugins has not been updated (cmake.in)
→ wip
- [#5512 [SofaMatrix] Introduce widget to visualize a matrix in the GUI using imgui](https://github.com/sofa-framework/sofa/pull/5512)
The RequiredPlugin is a bit heavy to use for a widget
→ ready
- [#5511 [CMake] Add flag to enable the use of a local directory for external projects](https://github.com/sofa-framework/sofa/pull/5511)
The associated [doc page](https://sofa-framework.github.io/doc/getting-started/build/build-options/#SOFA-CMake-options) could be updated
→ keep to review (and merge along the doc PR)
- [#5508 [Collision.Geometry] Contribute to the BoundingBox only if drawn](https://github.com/sofa-framework/sofa/pull/5508)
The `onlyVisible` variable should be documented and possibly renamed because its use is pretty unclear. It is true if the BoundingBox is only computed for visible objects. This would be eased using the template method pattern. Open an issue on that subject (make this mechanism more robost)
→ ready
- [#5494 [CMake] Add SofaSphFluid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5494)
Relaunch the CI and then merge
→ keep to review
- [#5493 [CMake] Add SofaDistanceGrid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5493)
Relaunch the CI and then merge
→ keep to review
- [#5492 [CMake] Add SoftRobots.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5492)
Relaunch the CI and then merge
→ keep to review
- [#5491 [CMake] Add BeamAdapter.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5491)
Relaunch the CI and then merge
→ keep to review



#### BEAMADAPTER PR review
- [#190 [BeamAdapter.CUDA] Fix for refactored SofaCUDA cmake, and overall fix compilation](https://github.com/sofa-framework/BeamAdapter/pull/190)
Works on both the plugin CI and the SOFA CI (activating CUDA)
→ ready


#### DOC PR review
- [#190 Fix for which matrix is diagonal](https://github.com/sofa-framework/doc/pull/190)
→ ready


#### SOFAGLFW PR review
- [#191 Make imgui available outside the library](https://github.com/sofa-framework/SofaGLFW/pull/191)
Visualizing matrices in the ImGui led to this PR 
→ ready


#### CSPARSESOLVERS PR review
- [#5 Add CI on CSparseSolvers](https://github.com/sofa-framework/CSparseSolvers/pull/5)
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5509 [SofaCUDA] Reorder inclusion of SofaCUDA plugin and fix name of Sofa.Qt target](https://github.com/sofa-framework/sofa/pull/5509)
- [#5504 [Constraint] replace bwdInit by init](https://github.com/sofa-framework/sofa/pull/5504)
- [#5506 [Core] The Jacobian matrix of the constraints must be evaluated at the previous state](https://github.com/sofa-framework/sofa/pull/5506)
- [#5372 [Lagrangian] Remove multigrid support in LCPConstraintSolver](https://github.com/sofa-framework/sofa/pull/5372)
- [#5505 [Core] Deprecate unused method rebuildSystem](https://github.com/sofa-framework/sofa/pull/5505)
- [#5487 [Core] Remove not relevant comment](https://github.com/sofa-framework/sofa/pull/5487)
- [#5507 [Lagrangian.Model] Redundant reading of free position](https://github.com/sofa-framework/sofa/pull/5507)
- [#5503 [Constraint] Introduce correctionFactor function for factorization](https://github.com/sofa-framework/sofa/pull/5503)
- [#5490 [Core] Apply template method design pattern to CollisionModel::draw](https://github.com/sofa-framework/sofa/pull/5490)
- [#5480 [SofaCUDA] Modernize cmake](https://github.com/sofa-framework/sofa/pull/5480)

#### SOFAPYTHON3 PR merged
- [#501 [stlib-splib] work on prefabs: cleaning](https://github.com/sofa-framework/SofaPython3/pull/501)
- [#499 [Bindings.Helper] Add bindings to retrieve config directories](https://github.com/sofa-framework/SofaPython3/pull/499)


#### DOC PR merged
- [#191 Rename Lexicography into Terminology](https://github.com/sofa-framework/doc/pull/191)

#### CI PR merged
- [#70 Apply changes introduced by modernization of SofaCUDA cmake](https://github.com/sofa-framework/ci/pull/70)
- [#71 Exit build when ci-depends-on is broken and notify user](https://github.com/sofa-framework/ci/pull/71)
- [#69 Add option to limit number of job pool for CGAL](https://github.com/sofa-framework/ci/pull/69)





#### CGALPLUGIN PR merged
- [#32 Fix windows compilation](https://github.com/sofa-framework/CGALPlugin/pull/32)
- [#31 Fix compilation MeshGenerationFromPolyhedron](https://github.com/sofa-framework/CGALPlugin/pull/31)
- [#29 Add option allows to activate JOB pool limitation](https://github.com/sofa-framework/CGALPlugin/pull/29)
- [#30 Fix mesh_criteria_3 parameters name change in CGAL >= v3.8](https://github.com/sofa-framework/CGALPlugin/pull/30)



#### SOFASPHFLUID PR merged
- [#15 Fix cuda compilation with revamped SofaCUDA](https://github.com/sofa-framework/SofaSphFluid/pull/15)

---

# 28/05/2025

### News
- :loudspeaker: SOFA Technical Committee
    - [Last minute registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration/):exclamation: 
    - Program online: [sofa-framework.org/stc19/program](https://www.sofa-framework.org/stc19/program)


### Technical discussions
- On the support of the [CGAL plugin](https://www.sofa-framework.org/applications/plugins/cgal-mesh-generation/)
    - Attempt to provide a maximum of resources (space and memory) for the CGAL plugin, but we reached the point where the plugin can not be decently compiled on VM
    - Suggestion :
        - avoid compiling it on the Ubuntu CI
        - test to remove the optimization (o0 or o1)
- Template method pattern: Shall we disable polymorphism by simply removing the virtual keyword (risking shadowing) or lock it by using final keyword ? 
Related PRs:
    -  [#5487 [Core] Unvirtualize drawVisual](https://github.com/sofa-framework/sofa/pull/5487) 
    -  [#5456 [Framework] Apply template method design pattern to Contact](https://github.com/sofa-framework/sofa/pull/5456)
    -  [#5466 [Framework] Apply template method design pattern to BaseMapping](https://github.com/sofa-framework/sofa/pull/5466)
→ It is agreed to use the final keyword to give strong guarantee that the deactivaiton of object will work. But we need to keep in mind that this might not be always wanted, blocking overriding is somehow a bad C++ habit. 

### PR review
#### SOFA PR review
- [#5509 [SofaCUDA] Reorder inclusion of SofaCUDA plugin and fix name of Sofa.Qt target](https://github.com/sofa-framework/sofa/pull/5509)
GUIs are included before the plugins but not the case when they are used in external directories. CUDA extension in Sofa.Qt.
→ ready
- [#5508 [Collision.Geometry] Contribute to the BoundingBox only if drawn](https://github.com/sofa-framework/sofa/pull/5508)
Removing the `!` operator on `onlyVisible` seems strange. 
→ keep to review
- [#5507 [Lagrangian.Model] Redundant reading of free position](https://github.com/sofa-framework/sofa/pull/5507)
→ ready
- [#5506 [Core] The Jacobian matrix of the constraints must be evaluated at the previous state](https://github.com/sofa-framework/sofa/pull/5506)
This wasn't breaking until now because codes using the API where either not using the passed data, patching their implementation or the constraint directions where constant during the simulation. 
→ ready
- [#5505 [Core] Deprecate unused method rebuildSystem](https://github.com/sofa-framework/sofa/pull/5505)
Fix mis-definition of the DEPRECATED compatibility layer
→ keep to review then ready
- [#5504 [Constraint] replace bwdInit by init](https://github.com/sofa-framework/sofa/pull/5504)
Avoid uses of the `bwdInit()` function in favor of `init()` and Data dependencies should manage the update
→ ready
- [#5503 [Constraint] Introduce correctionFactor function for factorization](https://github.com/sofa-framework/sofa/pull/5503)
Remove duplicated code by introducing a static method. 
→ ready
- All following PRs need the [#5509](https://github.com/sofa-framework/sofa/pull/5509). Filter to be done in the CI scripts on all plugins names XXX.CUDA (possibly not just based on the name SofaCUDA)
    - [#5494 [CMake] Add SofaSphFluid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5494)
    - [#5493 [CMake] Add SofaDistanceGrid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5493)
    - [#5492 [CMake] Add SoftRobots.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5492)
    - [#5491 [CMake] Add BeamAdapter.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5491)
- [#5490 [Core] Apply template method design pattern to CollisionModel::draw](https://github.com/sofa-framework/sofa/pull/5490)
Reviews taken into account
→ ready
- [#5487 [Core] Unvirtualize drawVisual](https://github.com/sofa-framework/sofa/pull/5487)
See technical discussions. Keep the removal of comment
→ keep to review
- [#5480 [SofaCUDA] Modernize cmake](https://github.com/sofa-framework/sofa/pull/5480)
→ ready
- [#5372 [Lagrangian] Remove multigrid support in LCPConstraintSolver](https://github.com/sofa-framework/sofa/pull/5372)
Removing un-used codes and variables. Use deprecation before removal.
→ ready


#### SOFAPYTHON3 PR review
- [#499 [Bindings.Helper] Add bindings to retrieve config directories](https://github.com/sofa-framework/SofaPython3/pull/499)
Mirror the API introduced by Eulalie adding `getSofaUserLocalDirectory` to the `setConfigDirectoryPath`
→ ready


#### DOC PR review
- [#190 Fix for which matrix is diagonal](https://github.com/sofa-framework/doc/pull/190)
Add sentence to state that the final W matrix is also diagonal. 
→ keep to review then ready

#### CI PR review
- [#71 Exit build when ci-depends-on is broken and notify user](https://github.com/sofa-framework/ci/pull/71)
Message is now added when a PR (i.e. branch) in a plugin cannot be merged with the master branch of the plugin.
→ ready
- [#70 Apply changes introduced by modernization of SofaCUDA cmake](https://github.com/sofa-framework/ci/pull/70)
Requires SOFA PR [#5480](https://github.com/sofa-framework/sofa/pull/5480)
→ ready
- [#69 Add option to limit number of job pool for CGAL](https://github.com/sofa-framework/ci/pull/69)
→ ready


#### CGALPLUGIN PR review
- [#30 Fix mesh_criteria_3 parameters name change in CGAL >= v3.8](https://github.com/sofa-framework/CGALPlugin/pull/30)
Fix the compilation with the newer version of CGAL
→ ready
- [#29 Add option allows to activate JOB pool limitation](https://github.com/sofa-framework/CGALPlugin/pull/29)
Allow to deactivate the limiting pool mechanism during the plugin compilation. 
Needs the PR [#69](https://github.com/sofa-framework/ci/pull/69) on CI
→ ready


#### SOFASPHFLUID PR review
- [#15 Fix cuda compilation with revamped SofaCUDA](https://github.com/sofa-framework/SofaSphFluid/pull/15)
SofaCUDA there is a core (`sofa/gpu/`) and the components (`src/SofaCUDA/`). 
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5500 [Core,Lagrangian] Add some useful comments](https://github.com/sofa-framework/sofa/pull/5500)
- [#5499 [Core] Replace raw pointer by SingleStateAccessor](https://github.com/sofa-framework/sofa/pull/5499)
- [#5427 [Type] Mat: Fix unsafe methods (constructor and assignement) from ptr](https://github.com/sofa-framework/sofa/pull/5427)
- [#5498 [Core] Simplify constraint force computation](https://github.com/sofa-framework/sofa/pull/5498)
- [#5472 [Core] Rename Constraint to LagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5472)





#### SOFAGLFW PR merged
- [#190 Spring widget](https://github.com/sofa-framework/SofaGLFW/pull/190)


#### SOFA.QT PR merged
- [#9 Use right method for margin set](https://github.com/sofa-framework/Sofa.Qt/pull/9)





---
# 21/05/2025

### News
- :loudspeaker: [Last minute registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) for STC#19:exclamation: 
- Vote for the STC discussion topics will take place at the SOFA dev meeting



### Technical discussions
- Feedback from the SED Sprint on the [application of the template method pattern](https://github.com/orgs/sofa-framework/projects/18)
    - Successful experience, 34 PR opened (set to WIP) will be post-processed by Paul and Hugo
    - Application on all Base classes (inheriting from BaseObject)
    - One PR remains to be completed (hugtalbot)
    - One other PR remains focused on BaseObject itself
    - Deprecation purpose : base function is made final to trigger an error message on overriding function (see [online code snippet](https://godbolt.org/z/o965n63ve)). Later, base functions could be made non-virtual.
- Presentation of the [dashboard for plugins](https://sofa-framework.org:5000/dashboard) made by Paul for the [supported plugins](https://sofa-framework.github.io/doc/plugins/suported-plugins-list/)
    - Soon a dedicated static webpage will be created
    - PR are currently open in various plugin repos
    - Remaining TODO : fix failing plugins
- [#5500 [Core,Lagrangian] Add some useful comments](https://github.com/sofa-framework/sofa/pull/5500)
    - Constraint code is hard to catch. Need a review
    - Suggestion not to wait for the PR to be complete
- Alex wrote a XML-scheme script which can be used in IDE to make code autocompletion. Feel free to check the [SOFA.xsd](https://github.com/alxbilger/sofaXSD)
- Alex also created a plugin "maker", see [GitHub Discussion #5486](https://github.com/sofa-framework/sofa/discussions/5486)



### PR review
#### SOFA PR review
- [#5499 [Core] Replace raw pointer by SingleStateAccessor](https://github.com/sofa-framework/sofa/pull/5499)
→ ready
- [#5498 [Core] Simplify constraint force computation](https://github.com/sofa-framework/sofa/pull/5498)
MatrixLinearSolver and ConstraintCorrection are computing similar things. Now it uses existing functions `addMulTranspose` and `multTransposeBaseVector`. For later:
    - Since both functions compute the same thing on different matrix type, we should investigate if this could be factorized
    - Note that the matrix type is the SparseMatrix, but we could use a smarter matrix type (without map of map). This needs to be tested
→ ready
- CUDA for plugins in presets
Discuss with Paul but this means the [configure.sh](https://github.com/sofa-framework/ci/blob/89ea771570555d6f59a1acbadd09415ccfff2c96/scripts/configure.sh#L377) file should be updated. Possibly find a way to automatize the detection of CUDA plugins
→ keep to review
    - [#5494 [CMake] Add SofaSphFluid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5494)
    - [#5493 [CMake] Add SofaDistanceGrid.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5493)
    - [#5492 [CMake] Add SoftRobots.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5492)
    - [#5491 [CMake] Add BeamAdapter.CUDA to the presets](https://github.com/sofa-framework/sofa/pull/5491)
- [#5490 [Core] Apply template method design pattern to CollisionModel::draw](https://github.com/sofa-framework/sofa/pull/5490)
Use the `isComponentStateInvalid()` else it mimics the pattern of the VisualModel. Possibly add a comment specifying that this functions should be removed once the delegation is applied on BaseObject
→ keep to review
- [#5487 [Core] Unvirtualize drawVisual](https://github.com/sofa-framework/sofa/pull/5487)
virtual final functions are a trick to warn developers but it helps developers and understanding of the behavior. PR is fine but nee to be rediscussed (either ready or close it) : how valuable it is preventing the shadowing ease understanding of the code and prevent error
→ keep to review
- [#5480 [SofaCUDA] Modernize cmake](https://github.com/sofa-framework/sofa/pull/5480)
Changing file architecture (but it remains strangely organized sofa/gpu vs SofaCUDA). It should be split in two : SofaCUDA/Component and SofaCUDA/framework/. This PR also updates the CMake to be compatible with latest version of CUDA. Native keyword allows not to specify the architecture but it requires 3.24+ CMake version. This PR fixes also the compilation on Win with latest CUDA 12 versions. TriangularFEMForceFieldOptim code is requesting the CUDA 6+, a proper check should be done with a warning (else atomic_add will fail in double). One conflict remains, then ready.
→ keep to review
- [#5472 [Core] Rename Constraint to LagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5472)
→ ready
- [#5372 [Lagrangian] Remove multigrid support in LCPConstraintSolver](https://github.com/sofa-framework/sofa/pull/5372)
CI does not successfully configure, to be investigated
→ back to wip


#### BEAMADAPTER PR review
- [#190 [BeamAdapter.CUDA] Fix for refactored SofaCUDA cmake, and overall fix compilation](https://github.com/sofa-framework/BeamAdapter/pull/190)
Possibly depends on the [#5491](https://github.com/sofa-framework/sofa/pull/5491), let's wait for it. PR looks fine, restart the CI after #5491 is merged
→ keep to review



#### SOFA.QT PR review
- [#9 Use right method for margin set](https://github.com/sofa-framework/Sofa.Qt/pull/9)
→ ready






### PR merged within the week
#### SOFA PR merged
- [#5458 [SofaCUDA] Remove code related to SPH](https://github.com/sofa-framework/sofa/pull/5458)
- [#5406 [VolumetricRendering] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5406)
- [#5497 [Simulation.Core] Deprecate AnimateVisitor](https://github.com/sofa-framework/sofa/pull/5497)
- [#5426 [SofaDistanceGrid] Substitute pointer-sharing and ref-counting mechanism of the DistanceGrid class with std smart pointers](https://github.com/sofa-framework/sofa/pull/5426)
- [#5495 [Core] Update comment to reflect code](https://github.com/sofa-framework/sofa/pull/5495)
- [#5425 [SOFADistanceGrid] Replace pointer to the mstate with a link in the collision models of the plugin](https://github.com/sofa-framework/sofa/pull/5425)
- [#5411 [SofaDistanceGrid] New scenes and regression tests for the plugin](https://github.com/sofa-framework/sofa/pull/5411)
- [#5488 [ODESolver] Fix warnings in StaticSolver](https://github.com/sofa-framework/sofa/pull/5488)
- [#5479 [Core] Remove useless inheritance in BaseInteractionProjectiveCS](https://github.com/sofa-framework/sofa/pull/5479)
- [#5469 [Core] Update deprecation date](https://github.com/sofa-framework/sofa/pull/5469)
- [#5431 [Topology.Container.Dynamic] Missing call to super init](https://github.com/sofa-framework/sofa/pull/5431)

#### SOFAPYTHON3 PR merged
- [#498 Remove quote to send real boolean](https://github.com/sofa-framework/SofaPython3/pull/498)
- [#497 Add step to publish status](https://github.com/sofa-framework/SofaPython3/pull/497)

#### BEAMADAPTER PR merged
- [#187 Cleaning of AdaptiveBeamForceFieldAndMass](https://github.com/sofa-framework/BeamAdapter/pull/187)
- [#192 Remove quote to send real boolean](https://github.com/sofa-framework/BeamAdapter/pull/192)
- [#191 Add 'notify dashboard' step to CI](https://github.com/sofa-framework/BeamAdapter/pull/191)
- [#185 [Interpolations] Remove raw ptr for mstate and topology](https://github.com/sofa-framework/BeamAdapter/pull/185)

#### DOC PR merged
- [#189 Fix some wrong variable names in SofaCUDA](https://github.com/sofa-framework/doc/pull/189)


#### SOFAGLFW PR merged
- [#188 DisplayFlags widget](https://github.com/sofa-framework/SofaGLFW/pull/188)
- [#189 Add 'Notify dasboard' step to CI](https://github.com/sofa-framework/SofaGLFW/pull/189)
- [#185 [ImGui] QoL: Remember last window position/size](https://github.com/sofa-framework/SofaGLFW/pull/185)
- [#180 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaGLFW/pull/180)
- [#186 [GLFW] macOS/cocoa: do not set icon on window](https://github.com/sofa-framework/SofaGLFW/pull/186)
- [#187 [CI] Fix deployment](https://github.com/sofa-framework/SofaGLFW/pull/187)

#### REGRESSION PR merged
- [#81 [References] Add files for regression tests in the SofaDistanceGrid plugin](https://github.com/sofa-framework/Regression/pull/81)

#### SOFA.QT PR merged
- [#10 Add 'Notify dasboard' step to CI](https://github.com/sofa-framework/Sofa.Qt/pull/10)


#### CGALPLUGIN PR merged
- [#28 Remove quote to send real boolean](https://github.com/sofa-framework/CGALPlugin/pull/28)
- [#27 Add 'Notify dashboard' step to CI](https://github.com/sofa-framework/CGALPlugin/pull/27)

#### REGISTRATION PR merged
- [#26 Remove quote to send real boolean](https://github.com/sofa-framework/Registration/pull/26)
- [#25 Add 'Notify dasboard' step to CI](https://github.com/sofa-framework/Registration/pull/25)

#### PLUGINEXAMPLE PR merged
- [#19 Remove quote to send real boolean](https://github.com/sofa-framework/PluginExample/pull/19)
- [#18 Add 'Notify dasboard' step to CI](https://github.com/sofa-framework/PluginExample/pull/18)

#### SOFASPHFLUID PR merged
- [#13 Move CUDA code related to SPH from SofaCUDA to a SofaSphFluid extension](https://github.com/sofa-framework/SofaSphFluid/pull/13)
- [#9 Update regarding changes done in #7](https://github.com/sofa-framework/SofaSphFluid/pull/9)
- [#12 Change from gitter to discord](https://github.com/sofa-framework/SofaSphFluid/pull/12)


#### SOFA.METIS PR merged
- [#12 Remove quote to send real boolean](https://github.com/sofa-framework/Sofa.Metis/pull/12)
- [#11 Add 'Notify dasboard' step to CI](https://github.com/sofa-framework/Sofa.Metis/pull/11)

---

# 14/05/2025

### News
- :loudspeaker: STC#19 registration is open: [register online now](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) :exclamation: 
- [Release branch v25.06](https://github.com/sofa-framework/sofa/tree/v25.06) has just been created on the SOFA repository as well as on every [supported plugins](https://sofa-framework.github.io/doc/plugins/suported-plugins-list/)
- Ongoing sprint with SED Nancy on the application of the [template method pattern](https://github.com/orgs/sofa-framework/projects/18) on the base API



### Technical discussions
- `ODESolver::solve(params,dt)` used in AnimateVisitor and MechanicalIntegrationVisitor (only used in CollisionAnimationLoop and its MT version)
    - keep only one makes sense (full signature with VecIds)
    - issue created about this [#5467](https://github.com/sofa-framework/sofa/issues/5467)
- [#5466 [Framework] Apply template method design pattern to BaseMapping](https://github.com/sofa-framework/sofa/pull/5466)
    - each function should have a dedicated / different name
    - alternative: focus on the level 2 (Mapping, ForceField, Mass classes). Not preferred regarding the consistency
    - does not prevent/block this PR (and similar ones) anyone
- Resurrection of SOFA dev repository: TriangleSubdivisionTopologicalMapping. Could be brought back to SOFA or Shell plugin
    - This code can be brought in SOFA since it has interest beyond the Shell plugin
- SOFA GL is not checked using GLFW GUI: error at first configuration
    - should remove GLFW active by default
    - set a log that says that SOFA_OPENGL is needed



#### DOC PR review
- [#189 Fix some wrong variable names in SofaCUDA](https://github.com/sofa-framework/doc/pull/189)
→ ready


#### SOFAGLFW PR review
- [#187 [CI] Fix deployment](https://github.com/sofa-framework/SofaGLFW/pull/187)
→ ready
- [#186 [GLFW] macOS/cocoa: do not set icon on window](https://github.com/sofa-framework/SofaGLFW/pull/186)
→ ready
- [#185 [ImGui] QoL: Remember last window position/size](https://github.com/sofa-framework/SofaGLFW/pull/185)
Last check to be done
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#5438 [IO.Mesh] Add check on VTK format version](https://github.com/sofa-framework/sofa/pull/5438)
- [#5440 [Core] isComponentStateInvalid function](https://github.com/sofa-framework/sofa/pull/5440)
- [#5423 [Core] Rename BaseConstraint to BaseLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5423)
- [#5116 [Engine.Select] Automatically find topology in MeshBoundaryROI](https://github.com/sofa-framework/sofa/pull/5116)
- [#5430 [LinearSolver] Fix usage of a wrong pointer](https://github.com/sofa-framework/sofa/pull/5430)

#### SOFAPYTHON3 PR merged
- [#494 [doc] Fix examples given in the First Steps](https://github.com/sofa-framework/SofaPython3/pull/494)

#### BEAMADAPTER PR merged
- [#186 [CI] Update workflow to match branch name](https://github.com/sofa-framework/BeamAdapter/pull/186)
- [#184 [Interpolations] Fix init stage](https://github.com/sofa-framework/BeamAdapter/pull/184)



#### SOFAGLFW PR merged
- [#182 Add CMake flag to optionnaly deactivate x11](https://github.com/sofa-framework/SofaGLFW/pull/182)
- [#181 Refactor window closing logic](https://github.com/sofa-framework/SofaGLFW/pull/181)
- [#184 increase precision when displaying a scalar](https://github.com/sofa-framework/SofaGLFW/pull/184)
- [#183 Show jacobian matrix using prettyPrint function](https://github.com/sofa-framework/SofaGLFW/pull/183)


---
# 07/05/2025

### News
- :loudspeaker: STC#19 registration is open: [register online now](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) :exclamation: 
- SOFA [release branch v25.06](https://github.com/sofa-framework/sofa/tree/v25.06) has just been created, ready for stabilization and release
- SOFA consortium will take part to the [Slicer Week #43](https://projectweek.na-mic.org/PW43_2025_Montreal/) in Montreal from June 23rd to June 27th


### Technical discussions
- SOFA GFLW - new GUI : [missing features & bugs to solve](https://github.com/sofa-framework/SofaGLFW/issues?q=is%3Aissue%20state%3Aopen%20project%3Asofa-framework%2F11), development effort
    - Depending on the advancement on fixing these bugs, we might have to distribute Qt GUI and set by default in the v25.06 release
    - Consortium staff focuses on GitHub Actions until mid-June
- Migration Jenkins to GitHub Actions : Linux and MacOS is done, only Windows remains. One compilation issue with Cuda + one alst unknown remains: the tests, there might be issues with the paths (length). 
- Template method pattern : why not only check the component state in visitors ?
    - Do not target the componentState process in the sprint
    - [#3317](https://github.com/sofa-framework/sofa/pull/3904/files), [#3904](https://github.com/sofa-framework/sofa/pull/3904/files), [#4943](https://github.com/sofa-framework/sofa/pull/4943/files) already started this work
    - [Discussion](https://github.com/sofa-framework/sofa/pull/4943#issuecomment-2340099920) on naming
    - [Issue](https://github.com/sofa-framework/sofa/issues/5020) describing a recipe to apply such changes
    - Performance is a real concern with this mechanism: e.g.`addDForce` for iterative solvers -> We will need 'less lazy' update mechanism of the component state to avoid checking the graph each call of those simple methods. 
        - A good thing is that now we have the performance regression scripts : we will need to test the PR with this before merging them 


### PR review
#### SOFA PR review
- [#5431 [Topology.Container.Dynamic] Missing call to super init](https://github.com/sofa-framework/sofa/pull/5431)
Let's wait for the tests then ready
→ ready
- [#5430 [LinearSolver] Fix usage of a wrong pointer](https://github.com/sofa-framework/sofa/pull/5430)
→ ready
- [#5427 [Type] Mat: Fix unsafe methods (constructor and assignement) from ptr](https://github.com/sofa-framework/sofa/pull/5427)
Fred will do a new PR to depreciate those unesafe methods
→ ready
- [#5426 [SofaDistanceGrid] Substitute pointer-sharing and ref-counting mechanism of the DistanceGrid class with std smart pointers](https://github.com/sofa-framework/sofa/pull/5426)
Same, waiting for the [#5411](https://github.com/sofa-framework/sofa/pull/5411) and add ci-depends
→ keep to review
- [#5425 [SOFADistanceGrid] Replace pointer to the mstate with a link in the collision models of the plugin](https://github.com/sofa-framework/sofa/pull/5425)
Rebase will be needed, waiting for the [#5411](https://github.com/sofa-framework/sofa/pull/5411)
→ keep to review
- [#5423 [Core] Rename BaseConstraint to BaseLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5423)
Merge PRs on plugin (warning: create the release branches before those commits)
→ ready
- [#5411 [SofaDistanceGrid] New scenes and regression tests for the plugin](https://github.com/sofa-framework/sofa/pull/5411)
No time to investigate the problematic scenes so far, only two scenes added. Windows tests will be re-run, but it should not be related to the PR. See le results of the tests 
→ then ready
- [#5116 [Engine.Select] Automatically find topology in MeshBoundaryROI](https://github.com/sofa-framework/sofa/pull/5116)
Might neet to update clang versions on ubuntu/fedora to be able to use std::view. Need to wait for a rebuild on fedora. Milestone updated: v25.12
→ keep to review


#### BEAMADAPTER PR review
- [#185 [Interpolations] Remove raw ptr for mstate and topology](https://github.com/sofa-framework/BeamAdapter/pull/185)
Add inheritance to SingleStateAccessor. 
→ keep to review
- [#184 [Interpolations] Fix init stage](https://github.com/sofa-framework/BeamAdapter/pull/184)
Very young PR, replacing the `bwdInit` function.
→ ready



### PR merged within the week

#### BEAMADAPTER PR merged
- [#183 IRC: Fix compilation for clang](https://github.com/sofa-framework/BeamAdapter/pull/183)
- [#181 [IRC] Fix things about xTips](https://github.com/sofa-framework/BeamAdapter/pull/181)
- [#180 Add more regression tests](https://github.com/sofa-framework/BeamAdapter/pull/180)
- [#179 [Scenes] Fix runtime warnings, and consistent behavior between python and xml](https://github.com/sofa-framework/BeamAdapter/pull/179)

#### DOC PR merged
- [#188 Documentation for FixedLagrangianConstraint](https://github.com/sofa-framework/doc/pull/188)

#### CI PR merged
- [#67 changes pybind11 version to 2.12.0 for all OS](https://github.com/sofa-framework/ci/pull/67)

#### SOFAGLFW PR merged
- [#174 [SofaGLFW] Force using x11 platform on Linux](https://github.com/sofa-framework/SofaGLFW/pull/174)

#### REGRESSION PR merged
- [#80 Update regression_test.py](https://github.com/sofa-framework/Regression/pull/80)

---

# 30/04/2025

### News
- :loudspeaker: STC#19 registration is open: [register online now](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) :exclamation:
- SOFA release branch v25.06 will be created early May
- Autogeneration of [activable](https://sofa-framework.github.io/doc/getting-started/build/activate-plugins/) and [supported plugins](https://sofa-framework.github.io/doc/plugins/suported-plugins-list/) has been added to the doc
- SOFA consortium will take part to the [Slicer Week #43](https://projectweek.na-mic.org/PW43_2025_Montreal/) in Montreal from June 23rd to June 27th


### Technical discussions
- Scene errors: ```[ERROR]   [FileSystem::createdirectory()] /home/runner/.config/SOFA: File exists``` further to [#5096](https://github.com/sofa-framework/sofa/pull/5096)
    - Linux error only since when the folder is existing, an error is thrown. We should either use `std::filesystem` instead of `sofa::helper::system::FileSystem` (see [Fred's comment](https://github.com/sofa-framework/sofa/pull/5096#issuecomment-2785039809))
    - Decision : use `std::filesystem` directly in the SOFA `FileSystem`
- [#5411 [SofaDistanceGrid] New scenes and regression tests for the plugin](https://github.com/sofa-framework/sofa/pull/5411)
    - Problem with Regression tests: not the same tests are failing on all OS because of numerical precision discrepencies. Investigation should be performed in VM + on ubuntu use gcc and clang to see compiler differencies.


### PR review####
#### SOFA PR review
- [#5426 [SofaDistance Grid] Substitute pointer-sharing and ref-counting mechanism of the DistanceGrid class with std smart pointers](https://github.com/sofa-framework/sofa/pull/5426)
Add ci-depends Erik
→ keep to review
- [#5425 [SOFADistanceGrid] Replace pointer to the mstate with a link in the collision models of the plugin](https://github.com/sofa-framework/sofa/pull/5425)
Wait for [#5411](https://github.com/sofa-framework/sofa/pull/5411). Possibly rely on the SingleStateAccessor instead to take advantage of init mechanism
→ keep to review
- [#5423 [Core] Rename BaseConstraint to BaseLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5423)
Plugins need to be updated (e.g. MOR)
→ keep to review
- [#5419 [SofaImplicitField] A bit of cleaning in the plugin](https://github.com/sofa-framework/sofa/pull/5419)
→ ready
- [#5411 New scenes and regression tests for the SofaDistanceGrid plugin](https://github.com/sofa-framework/sofa/pull/5411)
See technical discussions
→ keep to review
- [#5406 [VolumetricRendering] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5406)
Errors where thrown when using namespace `volumetricrendering::cuda` because of the explicit instanciation. Either put it in the right namespage or use absolute namespace when instanciating it.
→ wip
- [#25383 [_MechanicalLoad] Factorize damping forcefields](https://github.com/sofa-framework/sofa/pull/5383)
Get back to regular C++ loops
→ back to wip

#### SOFAPYTHON3 PR review
- [#494 [doc] Fix examples given in the First Steps](https://github.com/sofa-framework/SofaPython3/pull/494)
It has been fixed and tested. But they will be outdated for next release (Use of QGL instead of IMGUI) --> need to update it.
Tests should be added in SofaPython3 to test scenes ran within a Python environment.
→ ready


#### BEAMADAPTER PR review
- [#181 [IRC] Fix things about xTips](https://github.com/sofa-framework/BeamAdapter/pull/181)
→ ready
- [#180 Add more regression tests](https://github.com/sofa-framework/BeamAdapter/pull/180)
Related to #179
→ keep to review
- [#179 [Scenes] Fix runtime warnings, and consistent behavior between python and xml](https://github.com/sofa-framework/BeamAdapter/pull/179)
Investigation has still to be performed. Wait for discussion wi27th Christian (STC)→ keep to review

#### DOC PR review
- [#188 Documentation for FixedLagrangianConstraint](https://github.com/sofa-framework/doc/pull/188)
Paul wants to suggest some additional doc text
→ keep to review


#### REGRESSION PR review
- [#80 Update regresion_test.py](https://github.com/sofa-framework/Regression/pull/80)
Need to update the script
→ keep to review
- [#81 Reference files for regression tests in the SofaDistanceGrid plugin](https://github.com/sofa-framework/Regression/pull/81)
Need to be at least reviewed to make sure it has not been generated using a DEBUG configuration. 
→ wip




### PR merged within the week
#### SOFA PR merged
- [#5394 [ArticulatedSystemPlugin] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5394)
- [#5392 [SofaImplicitField] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5392)
- [#5391 [SofaDistanceGrid] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5391)
- [#5421 [Lagrangian.Model] Remove extra endEdit](https://github.com/sofa-framework/sofa/pull/5421)
- [#5404 [CollisionOBBCapsule] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5404)
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
- [#5415 [examples] Run PluginFinder](https://github.com/sofa-framework/sofa/pull/5415)


#### BEAMADAPTER PR merged
- [#178 [IRC] Add checks/warnings at init stage](https://github.com/sofa-framework/BeamAdapter/pull/178)
- [#177 [Wire Shape] Fix the confusion between the nbEdgesCollision and the number of mechanical Beams](https://github.com/sofa-framework/BeamAdapter/pull/177)
- [#176 [InterventionalRadiologyController] Remove remnant of the "broken" feature ](https://github.com/sofa-framework/BeamAdapter/pull/176)
- [#175 [All] Clean types](https://github.com/sofa-framework/BeamAdapter/pull/175)


#### REGRESSION PR merged
- [#79 Make the scene test name to include extension](https://github.com/sofa-framework/Regression/pull/79)

---

# 23/04/2025

### News
- :one: :zero: :zero: :zero:  :star2:  on the SOFA GitHub repository!
- :loudspeaker: STC#19 registration is open: [register online now](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) :exclamation: 
- SOFA release branch v25.06 will be created early May
- Autogeneration of [activable](https://sofa-framework.github.io/doc/getting-started/build/activate-plugins/) and [supported plugins](https://sofa-framework.github.io/doc/plugins/suported-plugins-list/) has been added to the doc.


### Technical discussions

- [#5411 About the SofaDistanceGrid plugin](https://github.com/sofa-framework/sofa/pull/5411)
  - The collision model is shifted with respect to the object. Confusion comes from the fact that the collision is not mapped and acts directly on the mstate of the object. To remove the shift, only one point should be placed in the mstate and it should be at the origin. 
      - It might be great to fix that and enable a mechanism of `localToGlobalCoord` as in the rigid mapping. To allow any relative position at the begining of the simulation between the dof and the mesh.
  - It need to be refactored:
    - warn user when object is wrongly used
    - explodes files to have one file per object
    - use links instead of pointers for mstate or inherits from `SingleStateAccessor`
    - rely on a loader instead of loading the file internaly. This will enable the mechanisms availables into loaders.  
  - There is a current dependency `MiniFlowVR` that is quite old and we would like to remove it. But right now it seems to be required. We need to investigate to see if the plugin can use more common filename to know if we can get rid of it.  




### PR review
#### SOFA PR review
- [#5415 [examples] Run PluginFinder](https://github.com/sofa-framework/sofa/pull/5415)
Wait for scene tests 
→ then ready
- [#5411 About the SofaDistanceGrid plugin](https://github.com/sofa-framework/sofa/pull/5411)
→ see technical discussions
- [#5394 [ArticulatedSystemPlugin] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5394)
Wait to see if the scene tests failing are real fails. 
→ keep to review
- [#5391 [SofaDistanceGrid] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5391)
The embeded namespace `sofadistancegrid::cuda` should be the right one. It shows that it is part of the CUDA extension of SOFADistanceGrid. 
And still some comments to be answered. 
→ keep to review
- [#5383 [MechanicalLoad] Factorize damping forcefields](https://github.com/sofa-framework/sofa/pull/5383)
Alex is doubtful that the code could be factoried because of the use of accessors, and the need to be compatible with both Vec and Rigid types. 
→ keep to review
- [#5375 [Mass,MechanicalLoad] Use enumeration to clarify the code](https://github.com/sofa-framework/sofa/pull/5375)
Take suggestion into account
→ wip

#### SOFAPYTHON3 PR review
- [#494 [doc] Fix examples given in the First Steps](https://github.com/sofa-framework/SofaPython3/pull/494)
Need to be tested. Might be good to use ImGui instead of QGLViewer 
→ keep to review

#### BEAMADAPTER PR review
- [#180 Add more regression tests](https://github.com/sofa-framework/BeamAdapter/pull/180)
Wait for PR on Regression
→ keep to review
- [#179 [Scenes] Fix runtime warnings, and consistent behavior between python and xml](https://github.com/sofa-framework/BeamAdapter/pull/179)
Investigate if, which, and when the component are used for mass contribution. This could be done using tool to export mass matrix for instance. 
→ keep to review
- [#178 [IRC] Add checks/warnings at init stage](https://github.com/sofa-framework/BeamAdapter/pull/178)
Add warning when size of MState and Topology is incompatible with the maximum size of deployed beam because it will break at one point.
We will need to rethink this mechanism to maybe enable the dynamic modification of both the topology and the mstate to avoid having to set this beforehand.  
→ ready
- [#177 [Wire Shape] Fix the confusion between the nbEdgesCollision and the number of mechanical Beams](https://github.com/sofa-framework/BeamAdapter/pull/177)
Remove correlation between topologies for collision model, visual model and mechanical model. Now you can have different number of edges for collision, mechanical computation. Erik wants to have time to review it and make sure this is mechanically possible.  
(Out of scope: Investigate why unit tests are failling even in master).
→ keep to review
- [#176 [InterventionalRadiologyController] Remove remnant of the "broken" feature ](https://github.com/sofa-framework/BeamAdapter/pull/176)
Remove old artifact of the feature 'Broken in two' that allowed to not simulate a part of the beam. It was not working anyway.  
→ ready
- [#175 [All] Clean types](https://github.com/sofa-framework/BeamAdapter/pull/175)
Type cleaning, use const, remove ref when possible and use SOFA types. 
→ ready


#### REGRESSION PR review
- [#79 Make the scene test name to include extension](https://github.com/sofa-framework/Regression/pull/79)
Use it in a SOFA PR with a ci-depends-on before merge
→ keep it to review



### PR merged within the week
#### SOFA PR merged
- [#5417 [examples] remove non-existing plugin](https://github.com/sofa-framework/sofa/pull/5417)
- [#5416 [examples] Remove scenes with SleepController](https://github.com/sofa-framework/sofa/pull/5416)
- [#5418 [Examples] Remove examples using Monitor](https://github.com/sofa-framework/sofa/pull/5418)
- [#5397 [SofaMatrix] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5397)
- [#5403 [SofaCarving] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5403)
- [#5395 [SofaEulerianFluid] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5395)
- [#5387 [Geomagic] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5387)
- [#5382 [ODESolver.Backward] Refactor StaticSolver to use NewtonRaphsonSolver](https://github.com/sofa-framework/sofa/pull/5382)
- [#5313 [CMake] Remove cmake ignore path install prefix](https://github.com/sofa-framework/sofa/pull/5313)



#### DOC PR merged
- [#186 Fix markdown of lists](https://github.com/sofa-framework/doc/pull/186)
- [#185 Finalize doc gen for plugin](https://github.com/sofa-framework/doc/pull/185)
- [#184 Fix description](https://github.com/sofa-framework/doc/pull/184)
- [#183 Fix enumerations](https://github.com/sofa-framework/doc/pull/183)
- [#182 Change the note for plugins and fix an image](https://github.com/sofa-framework/doc/pull/182)
- [#179 Add headers for auto generated plugin list](https://github.com/sofa-framework/doc/pull/179)
- [#181 25 04 fix doc build](https://github.com/sofa-framework/doc/pull/181)
- [#180 Allow workflow dispatch to specify a script branch to run](https://github.com/sofa-framework/doc/pull/180)
- [#178 Add scripts for auto generation](https://github.com/sofa-framework/doc/pull/178)
- [#177 Introduction of BDFOdeSolver](https://github.com/sofa-framework/doc/pull/177)
- [#176 Introduction of NewtonRaphsonSolver](https://github.com/sofa-framework/doc/pull/176)


#### PLUGINEXAMPLE PR merged
- [#14 Apply new factory registration mechanism](https://github.com/sofa-framework/PluginExample/pull/14)

#### SOFASPHFLUID PR merged
- [#11 Apply new factory registration mechanism](https://github.com/sofa-framework/SofaSphFluid/pull/11)

---


# 16/04/2025

### News
- :one: :zero: :zero: :zero:  :star2:  on the SOFA GitHub repository!!!!!
- :loudspeaker: STC#19 registration is open: [register online now](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) :exclamation: 
- SOFA release branch v25.06 will be created early May
- Nice InfinyTech3D booth at Laval Virtual: see the [LinkedIn post here](https://www.linkedin.com/posts/infinytech3d_lavalvirtual-surgiviz4d-simulation-activity-7315687457520328704-M_wi?utm_source=share&utm_medium=member_android&rcm=ACoAAASQLHMBTuxJ4hupnz7AR4ACPSjHW4L_1X4)
- InfinyTech3D will take part in the SOFA-Slicer workshop organized at Universidad Carlos III de Madrid in Spain

### Technical discussions
- Continuous integration was down for two days due to an "update" on Inria servers. Now back up and running!
- Prefabs project still ongoing, we might be discussing about it at the STC#19!

### PR review
#### SOFA PR review
- [#5383 [MechanicalLoad] Factorize damping forcefields](https://github.com/sofa-framework/sofa/pull/5383)
Wait for the CI
→ keep to review
- [#5382 [ODESolver.Backward] Refactor StaticSolver to use NewtonRaphsonSolver](https://github.com/sofa-framework/sofa/pull/5382)
The polar decomposition does not seem to converge using 100 Newton iterations, which is highly suspicious (see [#5400](https://github.com/sofa-framework/sofa/issues/5400)). Explicit link added.
→ ready
- [#5375 [Mass,MechanicalLoad] Use enumeration to clarify the code](https://github.com/sofa-framework/sofa/pull/5375)
→ keep to review
- [#5313 [CMake] Remove cmake ignore path install prefix](https://github.com/sofa-framework/sofa/pull/5313)
We need to add information in the documentation on good practice on how to set the install dir (or where not to put it, aka the build dir...)
→ ready
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
Just wait for the CI
→ ready

#### DOC PR review
- [#179 Add headers for auto generated plugin list](https://github.com/sofa-framework/doc/pull/179)
→ keep to review
- [#178 Add scripts for auto generation.](https://github.com/sofa-framework/doc/pull/178)
→ keep to review
- [#177 Introduction of BDFOdeSolver](https://github.com/sofa-framework/doc/pull/177)
→ ready
- [#176 Introduction of NewtonRaphsonSolver](https://github.com/sofa-framework/doc/pull/176)
→ ready

#### PLUGINEXAMPLE PR review
- [#14 Apply new factory registration mechanism](https://github.com/sofa-framework/PluginExample/pull/14)
CI needs to be restarted
→ keep to review

#### SOFASPHFLUID PR review
- [#11 Apply new factory registration mechanism](https://github.com/sofa-framework/SofaSphFluid/pull/11)
→ ready

### PR merged within the week
#### SOFA PR merged
- [#5385 [Type] Template deduction guide for fixed_array and Vec](https://github.com/sofa-framework/sofa/pull/5385)
- [#5401 [CI] Nix: Fix CI](https://github.com/sofa-framework/sofa/pull/5401)
- [#5356 [All] Move fetched guis folders into dedicated folder](https://github.com/sofa-framework/sofa/pull/5356)

#### PLUGINEXAMPLE PR merged
- [#13 Fix warnings when Qt is not found](https://github.com/sofa-framework/PluginExample/pull/13)


---


# 09/04/2025

### News
- :loudspeaker: STC#19 registration is open: [register online now](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) :exclamation: 
- Welcome to Lucas Burel ! He is a new intern at the DEFROST team who will work on the shell models.


### Technical discussions
- Interest in simple models for wave propagation in a volume
    - Discussion to have again with InfinyTech3D
    - Demo could be done by Fred later
- Integration of COAL (HPP-FCL)
    - Problem was documentation and access on response data
    - Get in touch with Louis Manteau directly would ease the integration
- Project [candlewick](https://github.com/Simple-Robotics/candlewick): a cross-platform real-time 3D renderer for robotics powered by SDL3-gpu 
    - This is really a choice for technology but a lot of other technical solutions exist, let's wait and see. Not yet mature


### PR review
#### SOFA PR review
- [#5397 [SofaMatrix] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5397)
Paul will change the namespaces in this pr then ready
→ keep to review
- [#5395 [SofaEulerianFluid] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5395)
Paul will change the namespaces in this pr then ready
→ keep to review
- [#5394 [ArticulatedSystemPlugin] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5394)
Paul will change the namespaces in this pr then ready
→ keep to review
- [#5392 [SofaImplicitField] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5392)
Paul will change the namespaces in this pr then ready
→ keep to review
- [#5391 [SofaDistanceGrid] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5391)
Paul will change the namespaces in this pr then ready
→ keep to review
- [#5390 [Presets] Activate Cosserat and clean postinstall-fixup](https://github.com/sofa-framework/sofa/pull/5390)
Scene test are failing
→ wip
- [#5387 [Geomagic] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5387)
Paul will change the namespaces in this pr then ready
→ keep to review
- [#5385 [Type] Template deduction guide for fixed_array and Vec](https://github.com/sofa-framework/sofa/pull/5385)
→ ready
- [#5383 [MechanicalLoad] Factorize damping forcefields](https://github.com/sofa-framework/sofa/pull/5383)
Tests are failing
→ wip
- [#5382 [ODESolver.Backward] Refactor StaticSolver to use NewtonRaphsonSolver](https://github.com/sofa-framework/sofa/pull/5382)
Static solver is now using the recently-introduced NewtonRaphson to avoid code duplication. `correction_norm` is not computed anymore, the associated has been removed. Timers have been updated too. A compatiblity layer has also been added.
Expliciting the Newton-Raphson link should be added. The polar decomposition does not seem to converge using 100 Newton iterations, which is highly suspicious.
→ wip
- [#5375 [Mass,MechanicalLoad] Use enumeration to clarify the code](https://github.com/sofa-framework/sofa/pull/5375)
Need more feedback
→ keep to review
- [#5372 [Lagrangian] Remove multigrid support in LCPConstraintSolver](https://github.com/sofa-framework/sofa/pull/5372)
Need to fix tests failing
→ back to wip
- [#5356 [All] Move fetched guis folders into dedicated folder](https://github.com/sofa-framework/sofa/pull/5356)
Wait for Fred's feedback, else seems fine.
→ keep to review
- [#5313 [CMake] Remove cmake ignore path install prefix](https://github.com/sofa-framework/sofa/pull/5313)
Paul tested whether having the install within the build breaks and it does with gtest. But no problem when the install dir is defined outside the build directory. So this is ok
→ ready
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
Pending feedback from authors/contributors
→ keep to review
- [#1618 [plugins] Beam plastic](https://github.com/sofa-framework/sofa/pull/1618)
This can now be closed the plugin repository has been added, see [BeamPlastic plugin](https://github.com/sofa-framework/BeamPlastic).
→ close


#### DOC PR review
- [#177 Introduction of BDFOdeSolver](https://github.com/sofa-framework/doc/pull/177)
→ ready
- [#176 Introduction of NewtonRaphsonSolver](https://github.com/sofa-framework/doc/pull/176)
An example snipped will be added.
→ keep to review then ready


#### PLUGINEXAMPLE PR review
- [#14 Apply new factory registration mechanism](https://github.com/sofa-framework/PluginExample/pull/14)
Paul will change the namespaces in this pr then ready
→ keep to review

#### SOFASPHFLUID PR review
- [#11 Apply new factory registration mechanism](https://github.com/sofa-framework/SofaSphFluid/pull/11)
Paul will change the namespaces in this pr then ready
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#5388 [Defaulttype, Helper] Return empty string instead of zero](https://github.com/sofa-framework/sofa/pull/5388)
- [#5386 [Engine] Remove docstring for GenerateCylinder](https://github.com/sofa-framework/sofa/pull/5386)
- [#5376 [ODESolver.Backward] BDFOdeSolver: Fix assertions](https://github.com/sofa-framework/sofa/pull/5376)
- [#5332 [CMake] Fetch in build dir instead of source to avoid lots of cmake errors](https://github.com/sofa-framework/sofa/pull/5332)
- [#5373 [examples] Minor update default scene](https://github.com/sofa-framework/sofa/pull/5373)
- [#5374 [Mapping] Remove warning in DistanceToPlaneMapping_test.cpp](https://github.com/sofa-framework/sofa/pull/5374)

#### SOFAPYTHON3 PR merged
- [#491 Fix indentation](https://github.com/sofa-framework/SofaPython3/pull/491)
- [#489 [SofaGui] Remove Sofa.Gui.Qt references](https://github.com/sofa-framework/SofaPython3/pull/489)


#### DOC PR merged
- [#173 [Linux] installation of GUIs](https://github.com/sofa-framework/doc/pull/173)
- [#175 Update 40_Create_your_scene_in_Cpp.md](https://github.com/sofa-framework/doc/pull/175)

#### CI PR merged
- [#65 Modify regression settings for fetch in build](https://github.com/sofa-framework/ci/pull/65)
- [#64 Modify ci-depends-on for fetching in build](https://github.com/sofa-framework/ci/pull/64)
- [#63 Modify scene tests for fetching in build](https://github.com/sofa-framework/ci/pull/63)


#### REGRESSION PR merged
- [#78 Add a way to correctly handle references that are in Regression](https://github.com/sofa-framework/Regression/pull/78)

#### SOFA.QT PR merged
- [#7 Add bindings for SofaPython3](https://github.com/sofa-framework/Sofa.Qt/pull/7)

---

# 02/04/2025

### News
- :loudspeaker: STC#19 registration is open: [register online now](https://www.sofa-framework.org/sofa-events/technical-committees/registration/) :exclamation: 
- Welcome to Lucas Burel ! He is a new intern at the DEFROST team who will xork on the shel models.


### Technical discussions
- Presentation the new visitors by Alex (3rd edition)
    - Current visitors are based on the scene graph, it therefore depends on how it has been built by the user (e.g. ordering influences the execution order)
    - Working on visitors based on the mapping graph : would guarantee a desired execution order
    - Mapping graph does not exist yet
    - The header-only [TaskFlow](https://github.com/taskflow/taskflow) library is used to define and order the tasks
    - Questions arise:
        - how/when to do conversion from the scene graph to mapping graph (convert/recompute it or cache it)
        - how to make sure to detect all changes affecting the mapping  : cache invalidation is the complex part
        - would it be possible to handle that by introducing callbacks on mappings links to invalidate the cache whe a change modifies the graph?
        - we should work on a scene stress-case (rigidification, topological change, node removal/addition, dynamic contacts)
        - might be possible to have an intermediate version where we could activate the recomputation of the graph
- Status of the BeamPlastic plugin ([#1618](https://github.com/sofa-framework/sofa/pull/1618))
    - The plugin will be open-sourcely released with a LGPL license
    - We should think merging the various beam models though
- Add a documentation page about SOFA environment variables that are used explicitly or as fallback (e.g. SOFA_ROOT, SOFA_PLUGIN_PATH, and more !)
    - Make a troubleshooting page whith all the env variables and other stuff pointing as much as possible to already existing doc pages. 
- Possible participation of InfinyTech3D at the SOFA-Slicer workshop
- Interesting PR to keep in mind using precompiled headers on GitHub Actions: [#2627 Fix PCH and ccache build](https://github.com/stack-of-tasks/pinocchio/pull/2627)


### PR review
#### SOFA PR review
- [#5376 [ODESolver.Backward] BDFOdeSolver: Fix assertions ](https://github.com/sofa-framework/sofa/pull/5375)
Alex is going to take a look at it
→ keep to review
- [#5375 [Mass,MechanicalLoad] Use enumeration to clarify the code](https://github.com/sofa-framework/sofa/pull/5375)
Fix the tests
→ wip
- [#5374 [Mapping] Remove warning in DistanceToPlaneMapping_test.cpp](https://github.com/sofa-framework/sofa/pull/5374)
→ ready
- [#5373 [examples] Minor update default scene](https://github.com/sofa-framework/sofa/pull/5373)
To be tested before merge
→ keep to review
- [#5372 [Lagrangian] Remove multigrid support in LCPConstraintSolver](https://github.com/sofa-framework/sofa/pull/5372)
Request of a compatibility layer for the `getConstraintInfo` function. Tests failing to be fixed too.
→ wip
- [#5332 [CMake] Fetch in build dir instead of source to avoid lots of cmake errors](https://github.com/sofa-framework/sofa/pull/5332)
Merge CI - PR and ci-depends-on in the right order. Update the CMakeLists in plugins so that it lists the fetchable plugins without empty folders. List in the documentation the supported plugins. Then ready
→ ready
- [#5313 [CMake] Remove cmake ignore path install prefix](https://github.com/sofa-framework/sofa/pull/5313)
Paul did check this contribution. A risk is that a cmake after installation might point to the install dir instead of the build dir. Try an install out from SOFA, comment and merge
→ keep to review
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
Failure may come from the fact that Ubuntu is using docker. To be investigated. Tests should also not fail on local computer. Scene tests have still to be fixed. 
→ keep to review
- [#1618 [plugins] Beam plastic](https://github.com/sofa-framework/sofa/pull/1618)
→ see technical discussions

#### SOFAPYTHON3 PR review
- [#489 [SofaGui] Remove Sofa.Gui.Qt references](https://github.com/sofa-framework/SofaPython3/pull/489)
→ ready


#### DOC PR review
- [#175 Update 40_Create_your_scene_in_Cpp.md](https://github.com/sofa-framework/doc/pull/175)
→ ready
- [#173 [Linux] installation of GUIs](https://github.com/sofa-framework/doc/pull/173)
→ wip


#### SOFA.QT PR review
- [#7 Add bindings for SofaPython3](https://github.com/sofa-framework/Sofa.Qt/pull/7)
→ ready





### PR merged within the week
#### SOFA PR merged
- [#5362 [Examples] Add an option to (not) build SimpleAPI examples](https://github.com/sofa-framework/sofa/pull/5362)
- [#5369 [All] Fix warnings](https://github.com/sofa-framework/sofa/pull/5369)
- [#5361 [CMake] Remove references to deleted projects/option](https://github.com/sofa-framework/sofa/pull/5361)
- [#5360 [all] Lifecycle : Disable SOFA_ATTRIBUTE_DEPRECATED ](https://github.com/sofa-framework/sofa/pull/5360)
- [#5336 [GUI.Common] Clean and fix MouseOperation](https://github.com/sofa-framework/sofa/pull/5336)
- [#5367 [examples] Fix wrong topology Data arrays on the surface mesh in HexahedralFEMForceField.scn ](https://github.com/sofa-framework/sofa/pull/5367)
- [#5363 [CMake] Fix install process with default option SOFA_INSTALL_RESOURCES_FILES](https://github.com/sofa-framework/sofa/pull/5363)
- [#5359 [all] Lifecycle : Remove SOFA_ATTRIBUTE_DISABLED, forgotten files](https://github.com/sofa-framework/sofa/pull/5359)
- [#5349 [CMake] Remove compatibility layer in macro](https://github.com/sofa-framework/sofa/pull/5349)
- [#5341 [All] Spring cleaning 5: reduce size of ressources](https://github.com/sofa-framework/sofa/pull/5341)
- [#5339 [Tutorials] Spring cleaning 3: remove old c++ tutorials](https://github.com/sofa-framework/sofa/pull/5339)
- [#5325 [All] Spring cleaning 1: clean main & tools directories](https://github.com/sofa-framework/sofa/pull/5325)
- [#5324 [examples] Propose a new default scene](https://github.com/sofa-framework/sofa/pull/5324)
- [#5173 [ODESolver] Introduction of generic Newton-Raphson algorithm](https://github.com/sofa-framework/sofa/pull/5173)
- [#5347 [all] Lifecycle : Remove SOFA_ATTRIBUTE_DEPRECATED (part 2)](https://github.com/sofa-framework/sofa/pull/5347)

#### SOFAPYTHON3 PR merged
- [#488 [Test] Fix test_dump_json test](https://github.com/sofa-framework/SofaPython3/pull/488)
- [#465 Nix: initial packaging & flake](https://github.com/sofa-framework/SofaPython3/pull/465)

#### BEAMADAPTER PR merged
- [#174 Fix warnings](https://github.com/sofa-framework/BeamAdapter/pull/174)
- [#173 Fix compilation BeamInterpolation_test.cpp](https://github.com/sofa-framework/BeamAdapter/pull/173)
- [#172 Remove SteerableCatheter](https://github.com/sofa-framework/BeamAdapter/pull/172)
- [#169 [BeamInterpolation] Generalize parameters per edge](https://github.com/sofa-framework/BeamAdapter/pull/169)


#### CI PR merged
- [#60 Update macos install script used during macos builder update](https://github.com/sofa-framework/ci/pull/60)

#### SOFAGLFW PR merged
- [#170 [CMake, GLFW, NFD] Upgrade glfw, nfd version](https://github.com/sofa-framework/SofaGLFW/pull/170)

#### REGRESSION PR merged
- [#77 Add reference file for faillingSofa.scn](https://github.com/sofa-framework/Regression/pull/77)


---

# 26/03/2025

### News
- Registration to the [19th SOFA Technical Committee](https://www.sofa-framework.org/sofa-events/technical-committees/) is open (and still free): [online registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration/)


### Technical discussions

- Binary signature process: shall we start the discussion ?
:arrow_right: [Info here](https://notes.inria.fr/Lo9EpScLQxi0tZcn3gx_JQ#)
    - that might be good, but maybe not the higher priority. We need to prioritize. Jenkins 2 Github migration has higher priority : start after this. 
- CMake : generate dependency graph and edit it to make it simpler
    - Currently the tree is generated using CMake : but a svg is directly produced
    - Alex has an option it its IDE (jetbrain) to generate such graph using [yFiles](https://www.yworks.com/yfiles-overview) for visualization. --> Very difficult to read
- Node editor librairies for SofaGLFW (ImGui) to draw simulation/mapping/data tree
    - Tried 'imgui-node-editor' from themd and ImNodeFlow. --> Problem: imgui-node-editor is the best but is not developped anymore (them main branch is not even building with ImGui master)
    - We need to decide wether visualization is a priority -> need to be discussed at **next STC**. If it is, we need to either decide if maintaining imgui-node-editor is worth the time, find an active fork or find another library upon which we can rely. 
- [#5356 [All] Move fetched guis folders into dedicated folder](https://github.com/sofa-framework/sofa/pull/5356)
    - Problem: Python bindings in GUI will never be compiled. 
    - Quick and dirty solution : add SofaPython3 before anything else. (transfer adding of application subfolders in a CMakeLists.txt)
    - Better solution: add all plugins directly in a main CMakeLists file in application (directly adding plugin/SofaPython3 for instance). Could be simplified byt segmenting inclus with subfiled (e.g. plugins.cmake)


### PR review
#### SOFA PR review
- [#5355 [Type] Fix cmake warning for boost](https://github.com/sofa-framework/sofa/pull/5355)
Fix windows and fedora and update the minimal versio of Boost required. 
→ WIP
- [#5349 [CMake] Remove compatibility layer in macro](https://github.com/sofa-framework/sofa/pull/5349)
This has been introduced 5 years ago. It can be removed now.
→ ready
- [#5341 [All] Spring cleaning 5: reduce size of ressources](https://github.com/sofa-framework/sofa/pull/5341)
→ ready
- [#5339 [Tutorials] Spring cleaning 3: remove old c++ tutorials](https://github.com/sofa-framework/sofa/pull/5339)
It would be great to have all the python bindings using the simplAPI. This would ensure that the pythons bindings are mirrored in SimpleAPI. Currently the GUIs are dealt with python but not SimpleAPI, but it could be shared. It might exists some automation tool that synchronize bindings ? Add an issue on enriching SimpleAPI to discuss it at the next STC. ConstraintAttachButtonSetting was not being added. This might be tranformed as an issue.
→ ready
- [#5336 [GUI.Common] Clean and fix MouseOperation](https://github.com/sofa-framework/sofa/pull/5336)
investigate the compilation error
→ keep to review
- [#5325 [All] Spring cleaning 1: clean main & tools directories](https://github.com/sofa-framework/sofa/pull/5325)
→ ready
- [#5324 [examples] Propose a new default scene](https://github.com/sofa-framework/sofa/pull/5324)
→ ready
- [#5313 [CMake] Remove cmake ignore path install prefix](https://github.com/sofa-framework/sofa/pull/5313)
Try it with the install folder in build and try to put the install folder outside the build folder. 
→ Then ready 


#### SOFAPYTHON3 PR review
- [#489 [SofaGui] Remove Sofa.Gui.Qt references](https://github.com/sofa-framework/SofaPython3/pull/489)
Update the scenes (import SofaQt) 
→ then ready
- [#488 [Test] Fix test_dump_json test](https://github.com/sofa-framework/SofaPython3/pull/488)
→ already merged

#### BEAMADAPTER PR review
- [#172 Remove SteerableCatheter](https://github.com/sofa-framework/BeamAdapter/pull/172)
Not working anymore, very old.
→ ready
- [#169 [BeamInterpolation] Generalize parameters per edge](https://github.com/sofa-framework/BeamAdapter/pull/169)
→ ready

#### DOC PR review
- [#173 [Linux] installation of GUIs](https://github.com/sofa-framework/doc/pull/173)
→ wip

#### CI PR review
- [#60 Update macos install script used during macos builder update](https://github.com/sofa-framework/ci/pull/60)
→ ready
- [#57 Configure plugin Cosserat](https://github.com/sofa-framework/ci/pull/57)
Use preset in the PR on SOFA
→ closed



#### SOFA.QT PR review
- [#7 Add bindings for SofaPython3](https://github.com/sofa-framework/Sofa.Qt/pull/7)
Wait for SofaPython3/pull/489 to be ready, then merge both in the same time
→ ready




### PR merged within the week
#### SOFA PR merged
- [#5338 [GUI.Common] Change inheritance of ConstraintAttachOperation](https://github.com/sofa-framework/sofa/pull/5338)
- [#5334 [IO.Mesh.BlenderExporter] Inherit from BaseSimulationExporter](https://github.com/sofa-framework/sofa/pull/5334)
- [#5353 [examples] Fix SofaScene not launched during scene tests](https://github.com/sofa-framework/sofa/pull/5353)
- [#5346 [all] Lifecycle : Remove SOFA_ATTRIBUTE_DEPRECATED (part 1)](https://github.com/sofa-framework/sofa/pull/5346)
- [#5315 [Lagrangian] Add loading capability for bilateral constraints](https://github.com/sofa-framework/sofa/pull/5315)
- [#5340 [projects] Spring cleaning 4: Remove forgotten projects](https://github.com/sofa-framework/sofa/pull/5340)
- [#5335 [scripts] Spring cleaning 2: Move old scripts in deprecated folder](https://github.com/sofa-framework/sofa/pull/5335)
- [#5352 [LinearSystem] Fix mass access on macos](https://github.com/sofa-framework/sofa/pull/5352)
- [#5321 [IO.Mesh.VTKExporter] Inherit from BaseSimulationExporter](https://github.com/sofa-framework/sofa/pull/5321)
- [#5342 [Type] Add tests on Vec default constructor](https://github.com/sofa-framework/sofa/pull/5342)
- [#5317 [Core] SingleStateAccessor: add explicit instantiations](https://github.com/sofa-framework/sofa/pull/5317)
- [#5344 [tests] Prevent test leaks when loading plugins](https://github.com/sofa-framework/sofa/pull/5344)

#### SOFAPYTHON3 PR merged
- [#487 [examples] Remove data applyPermutation](https://github.com/sofa-framework/SofaPython3/pull/487)

#### BEAMADAPTER PR merged
- [#170 [Tentative] Uniformize namespace](https://github.com/sofa-framework/BeamAdapter/pull/170)



#### SOFAGLFW PR merged
- [#167 support all buttons in cursor callback](https://github.com/sofa-framework/SofaGLFW/pull/167)


#### SOFA.QT PR merged
- [#6 Remove unused 'config/object' mechanism](https://github.com/sofa-framework/Sofa.Qt/pull/6)
- [#5 Auto activate NODEGRAPH if NodeEditor is found](https://github.com/sofa-framework/Sofa.Qt/pull/5)
- [#2 Remove GUI from target name](https://github.com/sofa-framework/Sofa.Qt/pull/2)






#### SOFA.METIS PR merged
- [#8 Add function to specify API version](https://github.com/sofa-framework/Sofa.Metis/pull/8)


---

# 19/03/2025

### News
- Registration to the [19th SOFA Technical Committee](https://www.sofa-framework.org/sofa-events/technical-committees/) is open (and still free): [online registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration/)
- Sprint SED, two topics were suggested
    - propagate the [template-method pattern](https://refactoring.guru/design-patterns/template-method)
    - dashboard of plugins
- Demo of haptics from Haply Robotics


### Technical discussions

- Short presentation about ImGui
    - Update the list of desired features and noticed bugs (see [Issues](https://github.com/sofa-framework/SofaGLFW/issues))
- Compilation of SoftRobots.Inverse, Cosserat ([#5113](https://github.com/sofa-framework/sofa/pull/5113)) on the CI
    - Make a PR with SoftRobots.Inverse
- [#5332 [CMake] Fetch in build dir instead of source to avoid lots of cmake errors](https://github.com/sofa-framework/sofa/pull/5332)
    - we should avoid fetching sources into the SOFA sources
    - this PR suggest to include external plugins in the build dir
    - in plugins, only one file (`GitConfig.cmake`) remains containing name of the repository and the tag
    - issue with SofaPython3 which does not behave properly (all internal folders/targets are copied in the build), it should therefore be refactored
- [#5324 [examples] Propose a new default scene](https://github.com/sofa-framework/sofa/pull/5324)
    - Everyone agrees with the new scene 
    - Problem of center of view noticed
    - Comments could be added in the scene


### PR review
#### SOFA PR review
- [#5335 [scripts] Spring cleaning 2: Move old scripts in deprecated folder](https://github.com/sofa-framework/sofa/pull/5335)
Might be great to also execute the script for dox comments on the CI. 
→ keep to review
- [#5334 [IO.Mesh.BlenderExporter] Inherit from BaseSimulationExporter](https://github.com/sofa-framework/sofa/pull/5334)
Check if the exported file is readable (not mandatory for the PR to pass). Same comment on reinit than #5321
→ keep to review
- [#5332 [CMake] Fetch in build dir instead of source to avoid lots of cmake errors](https://github.com/sofa-framework/sofa/pull/5332)
→ see technical discussions
- [#5325 [All] Spring cleaning 1: clean main & tools directories](https://github.com/sofa-framework/sofa/pull/5325)
sofa-launcher should have its own repository. astyle could also disappear but clang style should be used on the CI
→ keep to review
- [#5324 [examples] Propose a new default scene](https://github.com/sofa-framework/sofa/pull/5324)
→ see technical discussions
- [#5321 [IO.Mesh.VTKExporter] Inherit from BaseSimulationExporter](https://github.com/sofa-framework/sofa/pull/5321)
Wait for last modification then ready
→ keep to review
- [#5317 [Core] SingleStateAccessor: add explicit instantiations](https://github.com/sofa-framework/sofa/pull/5317)
→ ready 
- [#5315 [Lagrangian] Add loading capability for bilateral constraints](https://github.com/sofa-framework/sofa/pull/5315)
Change WriteOnly into setValue().
Unify the callback api : add a method `addDirectCallback` in another PR.
→ keep to review
- [#5313 [CMake] Remove cmake ignore path install prefix](https://github.com/sofa-framework/sofa/pull/5313)
Make sure all supported plugin doesn't override the install path. Test an installation process. If fine, then ready. (+add in documentation that a good dev process is to put the install dir outside of build directory)
→ keep to review
- [#5173 [ODESolver] Introduction of generic Newton-Raphson algorithm](https://github.com/sofa-framework/sofa/pull/5173)
Introduce a standard way of defining ODE solvers by only passing recurrence coefficient. One familly type of LinearMultistepMethods is already implemented. But it is easy to add more. Last reviews this week, then ready.
Think a an example scene where N-R method is required for good behavior (crushing something ?)
→ keep to review
- [#1618 [plugins] Beam plastic](https://github.com/sofa-framework/sofa/pull/1618)
A repository has been [created here](https://github.com/fredroy/BeamPlastic), but we are waiting for UCA feedback → keep to review


#### BEAMADAPTER PR review
- [#169 [BeamInterpolation] Generalize parameters per edge](https://github.com/sofa-framework/BeamAdapter/pull/169)
Change occurs on a component not used by InfinyTech3D. Tests have been fixed but constant variables should be constexpr
→ keep to review

#### DOC PR review
- [#173 [Linux] installation of GUIs](https://github.com/sofa-framework/doc/pull/173)
Take comment into account
→ keep to review

#### SOFAGLFW PR review
- [#167 support all buttons in cursor callback](https://github.com/sofa-framework/SofaGLFW/pull/167)
→ ready


#### SOFA.QT PR review
- [#6 Remove unused 'config/object' mechanism](https://github.com/sofa-framework/Sofa.Qt/pull/6)
Remove unused symbol
→ keep to review
- [#5 Auto activate NODEGRAPH if NodeEditor is found](https://github.com/sofa-framework/Sofa.Qt/pull/5)
→ ready


#### SOFA.METIS PR review
- [#8 Add function to specify API version](https://github.com/sofa-framework/Sofa.Metis/pull/8)
→ ready



### PR merged within the week
#### SOFA PR merged
- [#5348 [Topology] Fix warning in TriangleSubdividers](https://github.com/sofa-framework/sofa/pull/5348)
- [#5318 [Haptics.tests] Fix LCPForceFeedback blinking tests on ci](https://github.com/sofa-framework/sofa/pull/5318)
- [#5297 [Topology.container.dynamic] Add method computeTriangleBarycentricCoordinates and depreciate old versions](https://github.com/sofa-framework/sofa/pull/5297)
- [#5300 [Topology.container.dynamic] Add new method computeIncisionPath using new PointModifier class](https://github.com/sofa-framework/sofa/pull/5300)
- [#5337 [examples] Remove bad XML artefact](https://github.com/sofa-framework/sofa/pull/5337)
- [#5327 [all] Lifecycle : remove SOFA_HEADER_DISABLED](https://github.com/sofa-framework/sofa/pull/5327)
- [#5331 [GitHub] Change targeted Discord room](https://github.com/sofa-framework/sofa/pull/5331)
- [#5328 [Engine] Lifecycle : remove RemovedData](https://github.com/sofa-framework/sofa/pull/5328)
- [#5326 [Core] Fix warning in LinearSolver.h](https://github.com/sofa-framework/sofa/pull/5326)
- [#5309 [all] Lifecycle : remove SOFA_ATTRIBUTE_DISABLED](https://github.com/sofa-framework/sofa/pull/5309)
- [#5333 [all] Copy Data description as comments](https://github.com/sofa-framework/sofa/pull/5333)
- [#5323 [Nix] Fix Nix CI](https://github.com/sofa-framework/sofa/pull/5323)
- [#5322 [Mapping] Fix assertion error in debug](https://github.com/sofa-framework/sofa/pull/5322)
- [#5319 [examples] Fix F letter collision in SofaScene](https://github.com/sofa-framework/sofa/pull/5319)
- [#5296 [Topology.container] Remove TopologyAlgorithms compatibility headers and some disabled methods](https://github.com/sofa-framework/sofa/pull/5296)
- [#5260 [Topology.dynamic] Add new method computeSegmentTriangulationIntersections in TriangleSetGeometryAlgorithm to replace old versions](https://github.com/sofa-framework/sofa/pull/5260)



#### DOC PR merged
- [#172 Update 70_Geomagic.md for windows](https://github.com/sofa-framework/doc/pull/172)
- [#171 Add SOFAGLFW dependency for ubuntu](https://github.com/sofa-framework/doc/pull/171)


#### SOFAGLFW PR merged
- [#166 GUI passes mouse settings to pick handler](https://github.com/sofa-framework/SofaGLFW/pull/166)
- [#165 Introduce mouse manager](https://github.com/sofa-framework/SofaGLFW/pull/165)
- [#164 EnterReturnsTrue is not supported by imgui for floats](https://github.com/sofa-framework/SofaGLFW/pull/164)

#### REGRESSION PR merged
- [#76 Fix regression test for SofaScene](https://github.com/sofa-framework/Regression/pull/76)

---

# 12/03/2025

### News
- New engineering forces coming in!
- Check out the [2025 SOFA events](https://www.sofa-framework.org/sofa-events/agenda-2025/)
- Dedicated session on matrix assembly will take place around the STC#19 in June in Strasbourg, along with paper presentations
- Sprint SED: joint effort with SED engineers to work on _how to proprerly apply the [delegate pattern](https://refactoring.guru/design-patterns/template-method)_ in SOFA
    - Simple topic with large impact on SOFA
    - Any other suggestions is welcome


### Technical discussions

- Presentation of the Performance Regression dashboard
    - performance tests are now running at each merge in master
    - not run within a PR
    - Results are also in the same repo to be self-contained
    - We need to remember that changing the timers should trigger a change in the script (patch)
    - TODOs:
        - Notify when performances worsen
        - Document how to update the repository when a timer is modified/added
        - Include this check recursively at STC
        - Windows builder could be trickier (LTOptim)
        - Add syntax to add optionnal timers in timer files
- [Plastic beam](https://github.com/sofa-framework/sofa/pull/1618): Fred did some update to make it compile. Let's see if the full CI is OK by activating it by default in the PR.  
- [List of errors on CI](https://notes.inria.fr/cg-ZJCHLRZeO7oc7QDyECQ#)
    - LCPForceFeedback_test should just be more gentle on the frequency (500Hz)
- Discussion about remaining ImGUI issues
    - Add data modification widgets
    - Fix last problem regarding contact mapper and random names making ImGUI crash
    - Mouse interactions
- Collision models with Capsule



### PR review
#### SOFA PR review
- [#5317 [Core] SingleStateAccessor: add explicit instantiations](https://github.com/sofa-framework/sofa/pull/5317)
This pr fixes stange compilation errors on MSVC whren inheriting from SingleStateAccessor. In the mean time, the compilation is speed up by adding explicit instantiation. 
→ ready
- [#5315 [Lagrangian] Add loading capability for bilateral constraints](https://github.com/sofa-framework/sofa/pull/5315)
Add a callback to check value + update the decription
→ wip
- [#5313 [CMake] Remove cmake ignore path install prefix](https://github.com/sofa-framework/sofa/pull/5313)
We need the CI feedback (waiting for Windows feedback). Let's wait for it and for Olivier's feedback.
→ keep to review
- [#5309 [all] Remove SOFA_ATTRIBUTE_DISABLED](https://github.com/sofa-framework/sofa/pull/5309)
Remove the unused part of the code.
→ keep to review
- [#5297 [Topology.container.dynamic] Add method computeTriangleBarycentricCoordinates and depreciate old versions](https://github.com/sofa-framework/sofa/pull/5297)
Use getCPos() instead
→ keep to review then ready
- [#5296 [Topology.container] Remove TopologyAlgorithms compatibility headers and some disabled methods](https://github.com/sofa-framework/sofa/pull/5296)
→ ready
- [#5260 [Topology.dynamic] Add new method computeSegmentTriangulationIntersections in TriangleSetGeometryAlgorithm to replace old versions](https://github.com/sofa-framework/sofa/pull/5260)
→ ready
- [#5173 [ODESolver] Introduction of generic Newton-Raphson algorithm](https://github.com/sofa-framework/sofa/pull/5173)
Review can now be performed. Three new components are introduced: NewtonRaphsonSolver, which can be used within the `StaticOdeSolver` or the `BDFOdeSolver`. The new `StaticSolver` will be added subsequently in another PR where firstly all scenes using StaticSolver should crash then the compatibility layer would be added
→ keep to review
- [#1618 [plugins] Beam plastic](https://github.com/sofa-framework/sofa/pull/1618)
→ see technical discussions


### PR merged within the week
#### SOFA PR merged
- [#5293 [Mapping] Add distance to plane mapping](https://github.com/sofa-framework/sofa/pull/5293)
- [#5311  [CMake] Fix fetching name for Sofa.METIS](https://github.com/sofa-framework/sofa/pull/5311)
- [#5272 [CMake]Modify presets to generalize its use](https://github.com/sofa-framework/sofa/pull/5272)
- [#5299 [Lagrangian] Add regularization term in lagrangian constraints](https://github.com/sofa-framework/sofa/pull/5299)
- [#5295 [DistanceGrid.CUDA] Fix compilation](https://github.com/sofa-framework/sofa/pull/5295)
- [#5306 [all] Set of fixes before lifecycle](https://github.com/sofa-framework/sofa/pull/5306)
- [#5294 [CMake] Update auto generated name for fetching](https://github.com/sofa-framework/sofa/pull/5294)


#### BEAMADAPTER PR merged
- [#171 Remove unavailable/unusable components](https://github.com/sofa-framework/BeamAdapter/pull/171)

#### DOC PR merged
- [#168 Update 45_Lifecycle_mechanisms.md](https://github.com/sofa-framework/doc/pull/168)

#### CI PR merged
- [#62 Use presets for CI configuration](https://github.com/sofa-framework/ci/pull/62)

#### SOFAGLFW PR merged
- [#161 Fix error coming from id not pushed](https://github.com/sofa-framework/SofaGLFW/pull/161)

#### REGISTRATION PR merged
- [#22 Minor clean ICPRegistrationFF](https://github.com/sofa-framework/Registration/pull/22)



---
# 05/03/2025

### News
- New engineering forces coming in!
- Check out the [2025 SOFA events](https://www.sofa-framework.org/sofa-events/agenda-2025/)
- Additional training courses will take place around the STC#19 in June in Strasbourg


### Technical discussions

- Having several ODE solvers in a single node: Alex has a use case where one could use the other. But today all solvers are visited independently
    - SolveVisitor triggers a solve on all ODE solvers in each node
    - Discussion about BDF schemes (order 1-6)
    - Any use case to have several ODE solvers per node ?
    - Pointer towards the first ODE found + warning at scene creation when several ODE solver founds
    - Possibly refactor the NodeSingle
- Status of Shell plugin
    - Different versions at Mimesis (gitlab) and Defrost (github)
    - The open-source version is not functional (not stable) with a bug (rest position)
    - The private older version contains a lot of things (Bezier interpolation, engines, bending plates)
    - Solutions: restart from scratch or revive codes
- [#1618 [plugins] Beam plastic](https://github.com/sofa-framework/sofa/pull/1618)
    - Answer from Camille: agrees to include changes and possibly pluginize it
    - Contact UCA for license definition 


### PR review
#### SOFA PR review
- [#5299 [Lagrangian] Add regularization term in lagrangian constraints](https://github.com/sofa-framework/sofa/pull/5299)
Two methods are proposed : global regularization on the entire matrix W or per object (on constraint correction).
→ ready
- [#5297 [Topology.container.dynamic] Add method computeTriangleBarycentricCoordinates and depreciate old versions](https://github.com/sofa-framework/sofa/pull/5297)
Wait for #5245 to avoid merge conflict. 
→ keep to review
- [#5296 [Topology.container] Remove TopologyAlgorithms compatibility headers and some disabled methods](https://github.com/sofa-framework/sofa/pull/5296)
Wait for #5245 to avoid merge conflict. 
→ keep to review
- [#5295 [DistanceGrid.CUDA] Fix compilation](https://github.com/sofa-framework/sofa/pull/5295)
Without Qt, the headers are not available.
→ ready
- [#5294 [CMake] Update auto generated name for fetching](https://github.com/sofa-framework/sofa/pull/5294)
→ ready
- [#5293 [Mapping] Add distance to plane mapping](https://github.com/sofa-framework/sofa/pull/5293)
The value to compare with is a threshold and not really an epsilon. Be careful of the floating type used : generalize the use of SReal. 
→ keep to review
- [#5272 [CMake] Modify presets to generalize its use](https://github.com/sofa-framework/sofa/pull/5272)
Keep the QT_ENABLE_QDOCBROWSER + QT_ENABLE_NODEGRAPH option with SoftRobots as long as the Qt GUI is availalbe 
→ minor change then ready


#### BEAMADAPTER PR review
- [#171 Remove unavailable/unusable components](https://github.com/sofa-framework/BeamAdapter/pull/171)
→ ready
- [#170 [Tentative] Uniformize namespace](https://github.com/sofa-framework/BeamAdapter/pull/170)
Should the plugin namespace contains the prefix `sofa::beamadapter` or just `beamadapter`. It makes more sense to have simply `beamadapter`. For now same namespace for every component, maybe add sub-namespace for some components. To be tested. 
→ keep to review
- [#169 [BeamInterpolation] Generalize parameters per edge](https://github.com/sofa-framework/BeamAdapter/pull/169)
Tests are failing + wait for Erik feedback
→ keep to review



#### SOFA.QT PR review
- [#2 Remove GUI from target name](https://github.com/sofa-framework/Sofa.Qt/pull/2)
Wait for test by hugo
→ keep to review



#### REGISTRATION PR review
- [#22 Minor clean ICPRegistrationFF](https://github.com/sofa-framework/Registration/pull/22)
→ ready



### PR merged within the week
#### SOFA PR merged
- [#5259 [Geometry] Fix edge-edge intersection method avoiding decimal precision error](https://github.com/sofa-framework/sofa/pull/5259)
- [#5303 [GUI.performer] Fix compilation of TopologicalChangeManager due to ambigous name](https://github.com/sofa-framework/sofa/pull/5303)
- [#5298 [MechanicalLoad] Small update on SphereFF drawing to follow wireframe](https://github.com/sofa-framework/sofa/pull/5298)
- [#5284 [Core] Add 2 new categories (Exporter and OrderingMethod)](https://github.com/sofa-framework/sofa/pull/5284)
- [#5280 [Visual] Replace string by SelectableItem in VisualGrid](https://github.com/sofa-framework/sofa/pull/5280)
- [#5277 [Helper] Readability in ComponentChange](https://github.com/sofa-framework/sofa/pull/5277)
- [#5271 [Core] ObjectFactory: remove message when a plugin has already registered its components](https://github.com/sofa-framework/sofa/pull/5271)
- [#5250  [examples] Add new example showcasing how to attach two bodies ](https://github.com/sofa-framework/sofa/pull/5250)




#### SOFAGLFW PR merged
- [#151 Imgui: Support (macOS) HiDPI font scaling](https://github.com/sofa-framework/SofaGLFW/pull/151)



# 26/02/2025

### News
- New engineering forces coming in!
- [PerformanceRegression plugin](https://github.com/sofa-framework/PerformanceRegression) is out and running! A dedicated presentation will be done later this week and at the STC#19
    - Each new commit in master branch of SOFA now triggers performance testing
    - It does not trigger an error on GitHub CI if performances decrease
    - Can be run locally


### Technical discussions

- [#5245 [all] Lifecycle in preparation of v25.06 release](https://github.com/sofa-framework/sofa/pull/5245)
    - possibly coming from an issue with vec_id changes
- [#1618 Plastic beams](https://github.com/sofa-framework/sofa/pull/1618)
    - old PR from Camille Krewcun
    - updated and compiling again
    - we could pluginize it
    - firstly ask Camille about what he wants / is allowed to do with the PR


### PR review
#### SOFA PR review
- [#5293 [Mapping] Add distance to plane mapping](https://github.com/sofa-framework/sofa/pull/5293)
Investigation on mappings to compute a plane mapping. Can be used to model contact but not with a Coulomb friction law. Use ::spatial_dimension instead for the plane data and use constexpr CPos to access positional data indepently on the DataTypes. PenalityContactForceField could be investigated in the scene
→ keep to review
- [#5284 [Core] Add 2 new categories (Exporter and OrderingMethod)](https://github.com/sofa-framework/sofa/pull/5284)
Mechanism of arbitrary filtering on super class. Else the PR is fine
→ ready
- [#5280 [Visual] Replace string by SelectableItem in VisualGrid](https://github.com/sofa-framework/sofa/pull/5280)
→ ready
- [#5277 [Helper] Readability in ComponentChange](https://github.com/sofa-framework/sofa/pull/5277)
→ ready
- [#5272 [CMake] Modify presets to generalize its use](https://github.com/sofa-framework/sofa/pull/5272)
→ ready
- [#5271 [Core] ObjectFactory: remove message when a plugin has already registered its components](https://github.com/sofa-framework/sofa/pull/5271)
Comment the warning and add a comment explaining for posterity
→ ready
- [#5259 [Geometry] Fix edge-edge intersection method avoiding decimal precision error](https://github.com/sofa-framework/sofa/pull/5259)
Intersection with edge test failing on Ubuntu
→ keep to review
- [#5250  [examples] Add new example showcasing how to attach two bodies ](https://github.com/sofa-framework/sofa/pull/5250)
→ ready
- [#5245 [all] Lifecycle in preparation of v25.06 release](https://github.com/sofa-framework/sofa/pull/5245)
→ see technical discussions


#### BEAMADAPTER PR review
- [#169 [BeamInterpolation] Generalize parameters per edge](https://github.com/sofa-framework/BeamAdapter/pull/169)
Tests on CI are failing and Erik did not have time to review
→ keep to review


#### SOFAGLFW PR review
- [#151 Imgui: Support (macOS) HiDPI font scaling](https://github.com/sofa-framework/SofaGLFW/pull/151)
Compatibility with retina/non-retina screens. Tested on MacOS only. Might not be relevant on other OS. → test PR on Ubuntu/Win beforehands
→ will be merged within the day


#### SOFA.QT PR review
- [#2 Remove GUI from target name](https://github.com/sofa-framework/Sofa.Qt/pull/2)
→ keep to review



#### REGISTRATION PR review
- [#22 Minor clean ICPRegistrationFF](https://github.com/sofa-framework/Registration/pull/22)
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#5287 [github] Use token for performance regression launching](https://github.com/sofa-framework/sofa/pull/5287)
- [#5282 [ODESolver] Update data comment in EulerImplicit](https://github.com/sofa-framework/sofa/pull/5282)
- [#5286 [github] Add workflow for performance testing launch](https://github.com/sofa-framework/sofa/pull/5286)
- [#5279 [IO.Mesh] Fix missing `iomanip` header in tests](https://github.com/sofa-framework/sofa/pull/5279)
- [#5263 [ODESolver] Add option to compute residual at the end of the solving](https://github.com/sofa-framework/sofa/pull/5263)
- [#5264 [Helper] Deprecate findOrCreateAValidPath and introduce clearer functions](https://github.com/sofa-framework/sofa/pull/5264)
- [#5269 [All] Fix compilation with FLOATING_POINT_TYPE=float](https://github.com/sofa-framework/sofa/pull/5269)
- [#5241 [SceneUtility] Remove *AliasComponent](https://github.com/sofa-framework/sofa/pull/5241)

#### SOFAPYTHON3 PR merged
- [#484 [doc] Update .readthedocs.yml](https://github.com/sofa-framework/SofaPython3/pull/484)
- [#482 [doc] Towards automatic documentation generation for SofaPython3](https://github.com/sofa-framework/SofaPython3/pull/482)
- [#483 [doc] Update Python version 3.10 -> 3.12](https://github.com/sofa-framework/SofaPython3/pull/483)
- [#481 [doc] Update conf.py](https://github.com/sofa-framework/SofaPython3/pull/481)

#### BEAMADAPTER PR merged
- [#168 Fix compilation with FLOATING_POINT_TYPE=float](https://github.com/sofa-framework/BeamAdapter/pull/168)


#### SOFAGLFW PR merged
- [#154 use ensureFolderForFileExists instead](https://github.com/sofa-framework/SofaGLFW/pull/154)
- [#157 Color picker](https://github.com/sofa-framework/SofaGLFW/pull/157)
- [#160 Bump version of simpleini](https://github.com/sofa-framework/SofaGLFW/pull/160)
- [#159 Fix call to EndChild](https://github.com/sofa-framework/SofaGLFW/pull/159)
- [#158 Bump imgui version](https://github.com/sofa-framework/SofaGLFW/pull/158)
- [#156 Set dirty outputs when changing a SelectableItem](https://github.com/sofa-framework/SofaGLFW/pull/156)
- [#155 Open component window with auto-resize according to its content](https://github.com/sofa-framework/SofaGLFW/pull/155)


#### SOFA.QT PR merged
- [#4 Fix compilation further to lifecycle v25.06](https://github.com/sofa-framework/Sofa.Qt/pull/4)
- [#3 Add Action (Build & Install)](https://github.com/sofa-framework/Sofa.Qt/pull/3)

#### SOFAMJEDFEM PR merged
- [#8 Fix compilation further to Lifecycle v25.06](https://github.com/sofa-framework/SofaMJEDFEM/pull/8)

#### CGALPLUGIN PR merged
- [#25 Refresh ci action](https://github.com/sofa-framework/CGALPlugin/pull/25)
- [#24 Fix compilation further to lifecycle v25.06](https://github.com/sofa-framework/CGALPlugin/pull/24)

#### REGISTRATION PR merged
- [#21 Fix compilation further to lifecycle v25.06](https://github.com/sofa-framework/Registration/pull/21)
- [#20 Update macos builder for arm support](https://github.com/sofa-framework/Registration/pull/20)

#### PLUGINEXAMPLE PR merged
- [#12 Fix compilation further to lifecycle v25.06](https://github.com/sofa-framework/PluginExample/pull/12)



---

# 19/02/2025

### News
- Recruitment Gaetan Desrue (Epione) to work on electrophysiology simulations for 6 months
- Themis just arrived at [InfinyTech3D](https://infinytech3d.com/) as software engineer on SOFA

### Technical discussions
- [#5272 [CMake] Modify presets to generalize its use](https://github.com/sofa-framework/sofa/pull/5272)
    - Explicit and centralize the various SOFA configuration used for the CI, the release generation etc. This PR should help significantly in the lifecycle on plugins and the technical steering of plugins by SOFA consortium members
    - Fine by Olivier (for pixi) might be changed slightly in the future
    - Add hidden configuration named 'core' that would not integrate the applications
- Dump a newer version of ImGUI 
    - Related to the issue [#152](https://github.com/sofa-framework/sofaglfw/issues/152)
    - The plugin uses some ImGUI options : ImGUI has no packaging, two branches in parallel (docking-branch & master). We rely on docking-branch but no Conda packaging exists about it. Discussions ongoing with the ImGUI devs
    - We'll continue to fetch the docking-branch, deliver the binary version, link statically and not shipping symbols to avoid inconsistency with users ImGUI versions
- All SOFA repository officially supported now have the proper PR-related flags. Note that flags on Defrost plugins: SoftRobots, SoftRobots.Inverse and ModelOrderReduction do not have PR-related flags
- Plugins
    - [ManualMapping plugin](https://github.com/sofa-framework/ManualMapping)
    - [ExternalBehaviorModel plugin](https://github.com/sofa-framework/ExternalBehaviorModel)
- [#5245 [all] Lifecycle in preparation of v25.06 release](https://github.com/sofa-framework/sofa/pull/5245)
- Update on SofaPython3 documentation incoming (see [#481](https://github.com/sofa-framework/SofaPython3/pull/481), [#482](https://github.com/sofa-framework/SofaPython3/pull/482) and [#483](https://github.com/sofa-framework/SofaPython3/pull/483))


### PR review
#### SOFA PR review
- [#5272 [CMake] Modify presets to generalize its use](https://github.com/sofa-framework/sofa/pull/5272)
→ see technical discussions
- [#5270 [Nix] Fix Nix CI](https://github.com/sofa-framework/sofa/pull/5270)
Not actually fixing it, a CMake error is still there with SofaGLFW
→ wip
- [#5269 [All] Fix compilation with FLOATING_POINT_TYPE=float](https://github.com/sofa-framework/sofa/pull/5269)
→ ready
- [#5264 [Helper] Deprecate findOrCreateAValidPath and introduce clearer functions](https://github.com/sofa-framework/sofa/pull/5264)
→ ready
- [#5263 [ODESolver] Add option to compute residual at the end of the solving](https://github.com/sofa-framework/sofa/pull/5263)
→ ready
- [#5259 [Geometry] Fix edge-edge intersection method avoiding decimal precission error](https://github.com/sofa-framework/sofa/pull/5259)
Erik will take a look at it
→ keep to review
- [#5250  [examples] Add new example showcasing how to attach two bodies](https://github.com/sofa-framework/sofa/pull/5250)
Why not use LinearVelocityProjectiveConstraint to be able to use its feature 'continueAfterEnd'
→ keep to review 
- [#5246 [Tests] Factorize code and add new tests on adding/removing triangles in TriangleSetTopology_test](https://github.com/sofa-framework/sofa/pull/5246)
→ closed
- [#5245 [all] Lifecycle in preparation of v25.06 release](https://github.com/sofa-framework/sofa/pull/5245)
Tests are failing (due to some last errors) and the compilation of the plugin SofaCUDA needs to be fixed too
→ keep to review (quick merge will be needed as soon as it is ready)
- [#5238 [Core] Warn when input/output of mapping is deduced automatically](https://github.com/sofa-framework/sofa/pull/5238)
Scenes are still failing
→ wip


#### SOFAPYTHON3 PR review
- [#483 [doc] Update Python version 3.10 -> 3.12](https://github.com/sofa-framework/SofaPython3/pull/483)
Updating the version of SOFA suggested for each OS.
→ ready
- [#482 [doc] Towards automatic documentation generation for SofaPython3](https://github.com/sofa-framework/SofaPython3/pull/482)
Actual automation of the doc generation
→ keep to review
- [#481 [doc] Update conf.py](https://github.com/sofa-framework/SofaPython3/pull/481)
Add right link to github repository
→ ready

#### BEAMADAPTER PR review
- [#169 [BeamInterpolation] Generalizes parameters per egde](https://github.com/sofa-framework/BeamAdapter/pull/169)
To be properly reviewed (tests are not passing)
→ keep to review
- [#168 Fix compilation with FLOATING_POINT_TYPE=float](https://github.com/sofa-framework/BeamAdapter/pull/168)
→ ready


#### SOFAGLFW PR review
- [#151 Imgui: Support (macOS) HiDPI font scaling](https://github.com/sofa-framework/SofaGLFW/pull/151)
Compatibility with retina/non-retina screens. Tested on MacOS only. Might not be relevant on other OS.
→ test PR on Ubuntu/Win beforehand


#### SOFA.QT PR review
- [#3 Add Action (Build & Install)](https://github.com/sofa-framework/Sofa.Qt/pull/3)
CI which is Ubuntu only. A later PR could add MacOS and Windows using the sofa-setup-action
→ ready
- [#2 Remove GUI from target name](https://github.com/sofa-framework/Sofa.Qt/pull/2)
Make sure that all CMake variable are properly updated `SOFA_GUI_QT_XXX` becomes `SOFA_QT_XXX`
→ keep to review

#### REGISTRATION PR review
- [#22 Minor clean ICPRegistrationFF](https://github.com/sofa-framework/Registration/pull/22)
Replace the error message by `msg_info()`
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#5276 [SceneChecking] Check if a Node has an empty name](https://github.com/sofa-framework/sofa/pull/5276)
- [#5258 [visual] Adds features to LineAxis and DrawTools](https://github.com/sofa-framework/sofa/pull/5258)
- [#5176 [GUI] Remove Qt and make SofaImGUI as default viewer](https://github.com/sofa-framework/sofa/pull/5176)
- [#5261 [Contact] Clean FrictionContact](https://github.com/sofa-framework/sofa/pull/5261)


#### BEAMADAPTER PR merged
- [#167 Fix compilation further to lifecycle v25.06](https://github.com/sofa-framework/BeamAdapter/pull/167)


#### SOFAGLFW PR merged
- [#153 Use external dependencies](https://github.com/sofa-framework/SofaGLFW/pull/153)
- [#147  Fix compilation further to lifecycle v25.06 ](https://github.com/sofa-framework/SofaGLFW/pull/147)
- [#149 Set priority to force Imgui as the default GUI](https://github.com/sofa-framework/SofaGLFW/pull/149)

---- 
# 12/02/2025

### News
- We did move from Twitter to Reddit, discover [our new Reddit account](https://www.reddit.com/user/SOFAFramework/)!
- 2025 Executive Committee of SOFA took place on January 28th with Strategic Partners

### Technical discussion 
- :warning: [#5176](https://github.com/sofa-framework/sofa/pull/5176) has been merged to remove Qt and make SofaImGUI as default viewer :warning: 
- Various flags / SOFA configurations
    - too many different definitions
        - CMakePresets.json
        - sofa-framework/ci
        - CMakeLists.txt
        - Document "CI Scope
    - this could be simplified using only the Presets (generating a document on the wiki)


### PR review
#### SOFA PR review
- [#5269 [All] Fix compilation with FLOATING_POINT_TYPE=float](https://github.com/sofa-framework/sofa/pull/5269)
→ wait for CI then ready
- [#5264 [Helper] Fix findOrCreateAValidPath when given a file path](https://github.com/sofa-framework/sofa/pull/5264)
The .h could be cleaned to have the same declaration/definition
→ keep to review
- [#5263 [ODESolver] Add option to compute residual at the end of the solving](https://github.com/sofa-framework/sofa/pull/5263)
It seems that the call to `computeForce()` could be avoided for the seek of performance
→ keep to review
- [#5261 [Contact] Clean FrictionContact](https://github.com/sofa-framework/sofa/pull/5261)
→ ready and merged
- [#5259 [Geometry] Fix edge-edge intersection method avoiding decimal precision error](https://github.com/sofa-framework/sofa/pull/5259)
→ ready
- [#5258 [visual] Adds features to LineAxis and DrawTools](https://github.com/sofa-framework/sofa/pull/5258)
→ ready
- [#5252 [Pixi][CI] Add pixi support](https://github.com/sofa-framework/sofa/pull/5252)
A clear configuration file will be proposed (possibly as Presets, see technical discussions). Once it will be done, this PR could be updated accordingly
→ wip
- [#5250  [examples] Add new example showcasing how to attach two bodies ](https://github.com/sofa-framework/sofa/pull/5250)
UncoupledConstraintCorrection to be added in the RigidBody
→ wip
- [#5246 [Tests] Factorize code and add new tests on adding/removing triangles in TriangleSetTopology_test](https://github.com/sofa-framework/sofa/pull/5246)
The PR [#5127](https://github.com/sofa-framework/sofa/issues/5127) has been merged before this one while the #5127 was based on this PR. The fix of conflict should be done by epernod to avoid errors. Our apologies for the early merge!
→ keep to review
- [#5245 [all] Lifecycle in preparation of v25.06 release](https://github.com/sofa-framework/sofa/pull/5245)
Still plugins to be fixed and fix conflicts
→ keep to review (to have the CI feedback)
- [#5241 [SceneUtility] Remove *AliasComponent](https://github.com/sofa-framework/sofa/pull/5241)
Scene example using the C++ class should be removed, then check CI
→ back to wip
- [#5238 [Core] Warn when input/output of mapping is deduced automatically](https://github.com/sofa-framework/sofa/pull/5238)
→ wip
- [#5176 [GUI] Remove Qt and make SofaImGUI as default viewer](https://github.com/sofa-framework/sofa/pull/5176)
Changes in the PR on Sofa.Qt have to be performed (out of the PR scope)
→ ready (and merged)
- [#5106 [Mapping] Implement tetrahedral-topological changes in SubsetTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5106)
Need to be fixed or at least rediscussed with epernod
→ keep to review


#### BEAMADAPTER PR review
- [#167 Fix compilation further to lifecycle v25.06](https://github.com/sofa-framework/BeamAdapter/pull/167)
→ ready
- [#164 [WIP/POC] Use new regression](https://github.com/sofa-framework/BeamAdapter/pull/164)
→ wip

#### DOC PR review
- [#168 Update 45_Lifecycle_mechanisms.md](https://github.com/sofa-framework/doc/pull/168)
Since DeprecatedAndRemoved has no constructor (see code [config.h](https://github.com/sofa-framework/sofa/blob/d2f194d5c1631bc90ebb70b2e6669e2d92cef612/Sofa/framework/Config/src/sofa/config.h.in#L134)), we need a refactoring to distinguish deprecation/removal of data for users and in the C++ code (symbols)
→ ready

#### SOFAGLFW PR review
- [#149 Set priotity to force Imgui as the default GUI](https://github.com/sofa-framework/SofaGLFW/pull/149)
The priority on Qt GUI should be set to 0
→ ready
- [#147  Fix compilation further to lifecycle v25.06 ](https://github.com/sofa-framework/SofaGLFW/pull/147)
The [[maybe_unsused]] will be removed, then ready
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#5253 [StateContainer] Allow coord difference in vOp for rigids](https://github.com/sofa-framework/sofa/pull/5253)
- [#5188 [Topology.Container] Add new method computeSegmentTriangleIntersectionInPlane in TriangleSetGeometryAlgorithm](https://github.com/sofa-framework/sofa/pull/5188)

#### SOFAPYTHON3 PR merged
- [#479 Fix bindings cmake config for missing simpleApi](https://github.com/sofa-framework/SofaPython3/pull/479)


#### DOC PR merged
- [#169 Fix Newton-Raphson equation](https://github.com/sofa-framework/doc/pull/169)

#### SOFAGLFW PR merged
- [#141 Set compilation of plugins by default](https://github.com/sofa-framework/SofaGLFW/pull/141)
- [#150 (Again) Update macos image version to macos14 (arm64 by default) #145 ](https://github.com/sofa-framework/SofaGLFW/pull/150)
- [#148 Don't use range](https://github.com/sofa-framework/SofaGLFW/pull/148)
- [#143 Feature: Change background (color, texture)](https://github.com/sofa-framework/SofaGLFW/pull/143)


---

# 05/02/2025

### News
- We did move from Twitter to Reddit, discover [our new Reddit account](https://www.reddit.com/user/SOFAFramework/)!
- 2025 Executive Committee of SOFA took place on January 28th with Strategic Partners

### Technical discussion
- Scene explosion: how to detect/avoid this by pausing SOFA.
    - The Animation loop could inspect the mstates : 
        - Might be good to try to detect when a NaN appears. 
        - Energy based detection ? 
    - Or the ODE
        - Newton Raphson has a residue that might also be good to tak einto account
    - Look at Bordas's work on how to detect when the FEM model is not precise enough

### PR review
#### SOFA PR review
- [#5259 [Geometry] Fix edge-edge intersection method avoiding decimal precission error](https://github.com/sofa-framework/sofa/pull/5259)
→ keep to review
- [#5258 [visual] Adds features to LineAxis and DrawTools](https://github.com/sofa-framework/sofa/pull/5258)
Take comment into account.
→ wip
- [#5253 [StateContainer] Allow coord difference in vOp for rigids](https://github.com/sofa-framework/sofa/pull/5253)
Issue 5256 has been opened because this difference doesn't exist in Cuda -> need to add the method for it to work in another pr. 
→ ready
- [#5252 [Pixi][CI] Add pixi support](https://github.com/sofa-framework/sofa/pull/5252)
Need to change configurations to use the ones from the Conda CI to replace this. We will have a meeting on this.
→ wip
- [#5250  [examples] Add new example showcasing how to attach two bodies ](https://github.com/sofa-framework/sofa/pull/5250)
Simplify scene. Use real dynamics for rigid body. 
Add a post on github discussion to present it. 
→ wip
- [#5246 [Tests] Factorize code and add new tests on adding/removing triangles in TriangleSetTopology_test](https://github.com/sofa-framework/sofa/pull/5246)
Need to add an issue regarding comment
→ ready
- [#5245 [all] Lifecycle in preparation of v25.06 release](https://github.com/sofa-framework/sofa/pull/5245)
See lifecycle discussion on renamed data. Update maniforld topology
→ wip
- [#5241 [SceneUtility] Remove *AliasComponent](https://github.com/sofa-framework/sofa/pull/5241)
→ wip
- [#5238 [Core] Warn when input/output of mapping is deduced automatically](https://github.com/sofa-framework/sofa/pull/5238)
Segfaults appear -> need to investigate
→ wip
- [#5188 [Topology.Container] Add new method computeSegmentTriangleIntersectionInPlane in TriangleSetGeometryAlgorithm](https://github.com/sofa-framework/sofa/pull/5188)
→ ready
- [#5176 [GUI] Remove Qt and make SofaImGUI as default viewer](https://github.com/sofa-framework/sofa/pull/5176)
Currently the default GUI is SofaGLFW because it appears before SofaImGUI in order, this should be modified.
→ keep to review
- [#5106 [Mapping] Implement tetrahedral-topological changes in SubsetTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5106)
This component is somewhat broken and will require a lot of refactoring to make it work properly -> open issue.
Anyway this PR can be merged if it works for him, because in any cases we need to fix this component.
→ keep to review

#### SOFAPYTHON3 PR review
- [#479 Fix bindings cmake config for missing simpleApi](https://github.com/sofa-framework/SofaPython3/pull/479)
Might be good to automatise the find_package part of the cmake.config.in files regarding dependencies of the lib
→ ready
- [#465 Nix: initial packaging & flake](https://github.com/sofa-framework/SofaPython3/pull/465)
→ ready

#### BEAMADAPTER PR review
- [#167 Fix compilation further to lifecycle v25.06](https://github.com/sofa-framework/BeamAdapter/pull/167)
→ ready
- [#164 [WIP/POC] Use new regression](https://github.com/sofa-framework/BeamAdapter/pull/164)
→ wip

#### DOC PR review
- [#168 Update 45_Lifecycle_mechanisms.md](https://github.com/sofa-framework/doc/pull/168)
Discussion on whether it might be better to guide the compilation error instead of removing the symbol directly. Normally we should use DeprecatedAndRemoved. 
It is necessary to unify the lifecycle API -> make a clear difference between C++ symbol and factory datas. 
→ keep to review

#### SOFAGLFW PR review
- [#147  Fix compilation further to lifecycle v25.06 ](https://github.com/sofa-framework/SofaGLFW/pull/147)
→ ready
- [#141 Set compilation of plugins by default](https://github.com/sofa-framework/SofaGLFW/pull/141)
Might be good in near future to split this repo
→ wait for 5176


### PR merged within the week
#### SOFA PR merged
- [#5237 [StateContainer] Extend the possible vector operations in vOp](https://github.com/sofa-framework/sofa/pull/5237)
- [#5212 [Simulation] Trigger warning when Node already contains component](https://github.com/sofa-framework/sofa/pull/5212)
- [#5166 [SofaCUDA] Print CUDA standard at init of the module](https://github.com/sofa-framework/sofa/pull/5166)
- [#5249 Bump version of Tracy from v0.9.1 to v0.11.1](https://github.com/sofa-framework/sofa/pull/5249)
- [#5239 [Core] Remove some static functions create](https://github.com/sofa-framework/sofa/pull/5239)
- [#5233 [StateContainer] Extensive tests of MechanicalObject::vOp](https://github.com/sofa-framework/sofa/pull/5233)
- [#5231 [Playback] Remove deprecated macro](https://github.com/sofa-framework/sofa/pull/5231)
- [#5230 [CMake] Add possibility to remove auto installing of resource files](https://github.com/sofa-framework/sofa/pull/5230)

#### SOFAPYTHON3 PR merged
- [#480 Update macos builder for arm support](https://github.com/sofa-framework/SofaPython3/pull/480)

#### BEAMADAPTER PR merged
- [#166 Update macos builder for arm support](https://github.com/sofa-framework/BeamAdapter/pull/166)

#### DOC PR merged
- [#170 fix typo CMakeList.txt to CMakeLists.txt](https://github.com/sofa-framework/doc/pull/170)
- [#167 Move static solver from forward to backward](https://github.com/sofa-framework/doc/pull/167)

---

# 29/01/2025

### News
- We did move from Twitter to Reddit, discover [our new Reddit account](https://www.reddit.com/user/SOFAFramework/)!
- 2025 Executive Committee of SOFA took place on January 28th with Strategic Partners


### Technical discussions
- Tour of the dashboard: persistent or flashing errors/warnings/crashes
- Windows VM are extremely slow: It is urgent now to move from Jenkins to GitHub Actions, with GitHub VM and possible hybrid setup with self-hosted machines (CUDA)
- Re-discuss the compliance with C++20
    - Proxsuite has fixed its issue
    - Support clang-cl on windows VM builders (half of the builder could use clang-cl)
    - Start with a CI with Pixi on GitHub
- Binary signature: service is open and in production but some bugs remain
- Conda: saturation of memory with the ModelOrderReduction plugin
    - Sort the examples to keep (only finger)
    - Make sure to use the flag introduced by Paul to filter the resources at installation
- Make warning for the double loading of plugin as a developer warning
    
### PR review
#### SOFA PR review
- [#5246 [Tests] Factorize code and add new tests on adding/removing triangles in TriangleSetTopology_test](https://github.com/sofa-framework/sofa/pull/5246)
Looks good, not 7 days old
→ review then ready
- [#5241 [SceneUtility] Remove *AliasComponent](https://github.com/sofa-framework/sofa/pull/5241)
Make it Removed in ComponentChange
→ wip
- [#5239 [Core] Remove some static functions create](https://github.com/sofa-framework/sofa/pull/5239)
→ ready
- [#5238 [Core] Warn when input/output of mapping is deduced automatically](https://github.com/sofa-framework/sofa/pull/5238)
Investigate the change of behavior in the scenes
→ wip
- [#5237 [StateContainer] Extend the possible vector operations in vOp](https://github.com/sofa-framework/sofa/pull/5237)
API changes needed for operations mixing Coord and Deriv (ex: \Delta v = x(t+dt)-x(t)). If the operation is now supported by the type, an error messages would be emitted
→ wait for #5233, then ready
- [#5233 [StateContainer] Extensive tests of MechanicalObject::vOp](https://github.com/sofa-framework/sofa/pull/5233)
→ ready
- [#5231 [Playback] Remove deprecated macro](https://github.com/sofa-framework/sofa/pull/5231)
→ ready
- [#5230 [CMake] Add possibility to remove auto installing of ressource files](https://github.com/sofa-framework/sofa/pull/5230)
→ ready
- [#5223 [Core] No longer support links to Node in Links](https://github.com/sofa-framework/sofa/pull/5223)
→ postponed
- [#5222 [tools] generate stubfiles during packaging](https://github.com/sofa-framework/sofa/pull/5222)
Add a script that is launched right after CPack copied the install files and before the package is built. At stubfile on Windows with ZIP, the generation fails. Possibly linked to: issues with path and slash, with a library which fails at loading due to failing link.
→ wip
- [#5212 [Simulation] Trigger warning when Node already contains component](https://github.com/sofa-framework/sofa/pull/5212)
→ wait for CI then ready
- [#5195 [All] Refactor  create/cancreate in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5195)
Take comments into account (add a compatibility layer)
→ wip
- [#5188 [Topology.Container] Add new method computeSegmentTriangleIntersectionInPlane in TriangleSetGeometryAlgorithm](https://github.com/sofa-framework/sofa/pull/5188)
CI is failing on the added test
→ wip
- [#5176 [GUI] Remove Qt and make SofaImGUI as default viewer](https://github.com/sofa-framework/sofa/pull/5176)
Make sure to add the reference to the new Sofa.Qt repository + make a PR in CI to activate this plugin in PR.
→ keep to review
- [#5166 [SofaCUDA] Print CUDA standard at init of the module](https://github.com/sofa-framework/sofa/pull/5166)
→ ready


#### SOFAPYTHON3 PR review
- [#480 Update macos builder for arm support](https://github.com/sofa-framework/SofaPython3/pull/480)
→ ready
- [#461 Proposal for code helper to fix the binding docstring to make code documentation and completion happy](https://github.com/sofa-framework/SofaPython3/pull/461)
→ wip 

#### BEAMADAPTER PR review
- [#166 Update macos builder for arm support](https://github.com/sofa-framework/BeamAdapter/pull/166)
→ ready
- [#164 [WIP/POC] Use new regression](https://github.com/sofa-framework/BeamAdapter/pull/164)
Wait for [#69 of Regression](https://github.com/sofa-framework/Regression/pull/69)
→ wip

#### DOC PR review
- [#167 Move static solver from forward to backward](https://github.com/sofa-framework/doc/pull/167)
Check website to make sure it looks good
→ ready

#### SOFAGLFW PR review
- [#146 Update macos builder for arm support](https://github.com/sofa-framework/SofaGLFW/pull/146)
→ close

### PR merged within the week
#### SOFA PR merged
- [#5183 [examples] Fix warnings of all examples](https://github.com/sofa-framework/sofa/pull/5183)
- [#5242 [ODESolver] Remove repeated class name in log messages](https://github.com/sofa-framework/sofa/pull/5242)
- [#5234 [SofaMatrix] Put Qt dependent code into an extension](https://github.com/sofa-framework/sofa/pull/5234)
- [#5191 [Base] Fix a minor bug related to the printing of info message while parsing & minor upgrade to c++11](https://github.com/sofa-framework/sofa/pull/5191)
- [#5240 [plugins] Change remote of ConstraintGeomtery and CollisionAlgorithm](https://github.com/sofa-framework/sofa/pull/5240)
- [#5224 [GL] OglSceneFrame: fix background](https://github.com/sofa-framework/sofa/pull/5224)
- [#5215 [all] Replace find by contains](https://github.com/sofa-framework/sofa/pull/5215)
- [#5169 [Backward] Fix trapezoidal rule in EulerImplicitSolver](https://github.com/sofa-framework/sofa/pull/5169)
- [#5211 [All] Remove last deprecated VecId and use constexpr vecids](https://github.com/sofa-framework/sofa/pull/5211)
- [#4747 [Topology.Container.Dynamic] Add class TriangleSubdividers to store methods to subdivide a triangle in differents configurations](https://github.com/sofa-framework/sofa/pull/4747)
- [#5177 [examples] Add proposition for a new default scene](https://github.com/sofa-framework/sofa/pull/5177)
- [#5162 [tests] Template method design pattern from BaseTest in derived classes](https://github.com/sofa-framework/sofa/pull/5162)


#### BEAMADAPTER PR merged
- [#165 Fix tests compilation with respect to SOFA](https://github.com/sofa-framework/BeamAdapter/pull/165)

#### DOC PR merged
- [#166 Fix EulerImplicitSolver with trapezoidal option](https://github.com/sofa-framework/doc/pull/166)

#### SOFAGLFW PR merged
- [#145 Update macos image version to macos14 (arm64 by default)](https://github.com/sofa-framework/SofaGLFW/pull/145)
- [#144 Allow repeating steps while the mouse button is pressed](https://github.com/sofa-framework/SofaGLFW/pull/144)

#### REGRESSION PR merged
- [#75 Add references for new SofaScene demo](https://github.com/sofa-framework/Regression/pull/75)
- [#74 Add references for pendulum](https://github.com/sofa-framework/Regression/pull/74)


---

# 22/01/2025

### News

- [SOFA v24.12 is now out](https://www.sofa-framework.org/download/), give it a try!
- [Agenda 2025](https://www.sofa-framework.org/sofa-events/agenda-2025/) is available too!
    - Next STC#19 will take place in Strasbourg on June 11-13
- We did move from Twitter to Reddit, discover [our new Reddit account](https://www.reddit.com/user/SOFAFramework/)!


### Technical discussions
- [New regression](https://github.com/sofa-framework/Regression/pull/69) architecture proposed
    - Less environment variables
    - Simplified through only Python
    - Applied in BeamAdapter as in [#164](https://github.com/sofa-framework/BeamAdapter/pull/164)
    - TODO (see #69)
        - use .csv extension for regression files instead of .json
        - regenerate all dependencies
        - test with a SOFA PR and a sofa-depends-on
        - check new references files with old ones
- Complexity in handling the lifecycle of [renamed data](https://sofa-framework.github.io/doc/contributing-to-sofa/lifecycle-mechanisms/)
    - Once the date of disabling is reached the c++ symbol could simply be deleted
    - The compiler (clang at least) would probably suggest since the name difference is only `d_`


### PR review
#### SOFA PR review
- [#5234 [SofaMatrix] Put Qt dependent code into an extension](https://github.com/sofa-framework/sofa/pull/5234)
Wait for CI
→ then ready
- [#5224 [GL] OglSceneFrame: fix background](https://github.com/sofa-framework/sofa/pull/5224)
→ ready
- [#5223 [Core] No longer support links to Node in Links](https://github.com/sofa-framework/sofa/pull/5223)
958 scenes are failing! Avoiding impliciting a link to a component, this PR aims at linking components between them but not nodes. 
Goal is to force explicit link to the mstate. Warning modifying can create only might not be sufficient for template inference because one of the mastate could be not existing.
Add a new PR just for mappings displaying warnings for Mappings stating the mstate found and that it should be explicitly linked.  
→ postponed
- [#5221 [all] use std::views::keys/values](https://github.com/sofa-framework/sofa/pull/5221)
Compilation error on Windows to fix
→ wip
- [#5215 [all] Replace find by contains](https://github.com/sofa-framework/sofa/pull/5215)
→ ready
- [#5212 [Simulation] Trigger error when Node already contains component](https://github.com/sofa-framework/sofa/pull/5212)
Fix unit tests
→ wip 
- [#5211 [All] Remove last deprecated VecId and use constexpr vecids](https://github.com/sofa-framework/sofa/pull/5211)
→ ready
- [#5195 [All] Refactor  create/cancreate in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5195)
PR investigating the locations of usage create/cancreate
  - implement a new type inference method [#3938](https://github.com/sofa-framework/sofa/pull/3938)
  - delete create/canCreate and fix the errors in the SOFA code base See [#3992](https://github.com/sofa-framework/sofa/pull/3992)
  - use concept
  - add a compatibility layer
→ wip
- [#5191 [Base] Fix a minor bug related to the printing of info message while parsing & minor upgrade to c++11](https://github.com/sofa-framework/sofa/pull/5191)
→ ready
- [#5188 [Topology.Container] Add new method computeSegmentTriangleIntersectionInPlane in TriangleSetGeometryAlgorithm](https://github.com/sofa-framework/sofa/pull/5188)
Add unit test
→ wip
- [#5183 [examples] Fix warnings of all examples](https://github.com/sofa-framework/sofa/pull/5183)
→ ready
- [#5177 [examples] Add proposition for a new default scene](https://github.com/sofa-framework/sofa/pull/5177)
Simple default scene: LagrangianBeamFall (with a nice rendering). This one is now ready, just add a regression reference
→ ready
- [#5176 [GUI] Remove Qt and make SofaImGUI as default viewer](https://github.com/sofa-framework/sofa/pull/5176)
Wait for [#5234](https://github.com/sofa-framework/sofa/pull/5234). Make PR on ci to compile it for each PR and release
→ then ready
- [#5173 [ODESolver] Introduction of generic Newton-Raphson algorithm](https://github.com/sofa-framework/sofa/pull/5173)
Struggling in the manipulation of Coord with Deriv types for Rigids
→ still draft
- [#5169 [Backward] Fix trapezoidal rule in EulerImplicitSolver](https://github.com/sofa-framework/sofa/pull/5169)
Merge regression first
→ ready
- [#5162 [tests] Template method design pattern from BaseTest in derived classes](https://github.com/sofa-framework/sofa/pull/5162)
→ ready
- [#4747 [Topology.Container.Dynamic] Add class TriangleSubdividers to store methods to subdivide a triangle in differents configurations](https://github.com/sofa-framework/sofa/pull/4747)
→ ready



#### BEAMADAPTER PR review
- [#164 [WIP/POC] Use new regression](https://github.com/sofa-framework/BeamAdapter/pull/164)
As mentioned in the technical discussions, the new regression process should be tested against SOFA then officially supported
→ keep to review


#### SOFAGLFW PR review
- [#144 Allow repeating steps while the mouse button is pressed](https://github.com/sofa-framework/SofaGLFW/pull/144)
→ ready
- [#143 Feature: Change background (color, texture)](https://github.com/sofa-framework/SofaGLFW/pull/143)
→ ready
- [#129 [GUI] Mouse Manager window](https://github.com/sofa-framework/SofaGLFW/pull/129)
→ This pr introduced mainly GUI elements. The interaction is still broken and doesn't seem to work for every scene. Will need to work on it if we want to have GLFW as new GUI. 



### PR merged within the week
#### SOFA PR merged
- [#5218 [Project] Start dev phase v25.06](https://github.com/sofa-framework/sofa/pull/5218)
- [#5168 [Helper] XCode: run in Debug (and load debug plugins)](https://github.com/sofa-framework/sofa/pull/5168)
- [#5228 [Helper] WriteAccessorVector: add resize method with default filler value](https://github.com/sofa-framework/sofa/pull/5228)
- [#5225 [Core] Move all LifeCycle classes in a dedicated namespace](https://github.com/sofa-framework/sofa/pull/5225)
- [#5208 [Type] Support structured binding for tuple-like types](https://github.com/sofa-framework/sofa/pull/5208)
- [#5200 [Type] Simplification of the Rebind trait using concepts](https://github.com/sofa-framework/sofa/pull/5200)
- [#5210 [Type] Deprecate is_container trait](https://github.com/sofa-framework/sofa/pull/5210)
- [#5205 [Type] Convert enable_if to concepts in fixed_array](https://github.com/sofa-framework/sofa/pull/5205)
- [#5209 [Type] Convert is_fixed_array trait to concept](https://github.com/sofa-framework/sofa/pull/5209)
- [#5201 [Type] Convert is_vector trait to concept](https://github.com/sofa-framework/sofa/pull/5201)
- [#5199 [Type] A concept for isRigidType](https://github.com/sofa-framework/sofa/pull/5199)
- [#5163 [Helper] Fix warning in SelectableItem](https://github.com/sofa-framework/sofa/pull/5163)



#### DOC PR merged
- [#165 Add reference to RenamedData](https://github.com/sofa-framework/doc/pull/165)
- [#164 Bump SOFA version v24.12](https://github.com/sofa-framework/doc/pull/164)
- [#161 Add Nix in the Linux documentation](https://github.com/sofa-framework/doc/pull/161)

---
# 15/01/2025

### News

- Release v24.12 is now out (both source and binary versions)
- [Agenda 2025](https://www.sofa-framework.org/sofa-events/agenda-2025/) is available!


### Technical discussions
- Release
    - New script using CPack at the end of the install
    - Working for all, just failing with the ZIP on Windows
- Clean of SOFA and SofaPython3 repository branches
- [CI Conda](https://github.com/sofa-framework/conda-ci)
    - Release done with v24.12
    - Now work on plugins
    - Nightly packages being generated (integrate GLFW) for a new CI fully based on Conda. This was required due to the coupling between SOFA and Pinocchio (plugin Sofa.RigidBodyDynamics)
    - Test of the Conda release is welcome
    - Remove support to 3.8 and 3.9 to fit what SOFA supports
- Overview of the introduced C++20 concepts ([#5196](https://github.com/sofa-framework/sofa/pull/5196/files), [#5199](https://github.com/sofa-framework/sofa/pull/5199/files), [#5200](https://github.com/sofa-framework/sofa/pull/5200/files), [#5201](https://github.com/sofa-framework/sofa/pull/5201/files), [#5205](https://github.com/sofa-framework/sofa/pull/5205/files) and more recent ones), SOFA is leveling :up:
- [#5212 [Simulation] Trigger error when Node already contains component](https://github.com/sofa-framework/sofa/pull/5212)
    - Generate many errors in the scene which are not following the Node rules
    - Might be good to first merge this PR only with warnings 
    - Then open a PR with an ERROR throw and make it pass (mainly ogl + mechanicalObject OR two topology)
    - Why not removing the rule of having only one instance of a certain type of component ? If we base mechanics on mapping graph that should be explicited with link then nodes have no more utility except sorting components.




### PR review
#### SOFA PR review
- [#5169 [Backward] Fix trapezoidal rule in EulerImplicitSolver](https://github.com/sofa-framework/sofa/pull/5169)
Add documentation, add an example scene of the Trapezoidal rule and add regression on this new scene
→ wip
- [#5168 [Helper] XCode: run in Debug (and load debug plugins)](https://github.com/sofa-framework/sofa/pull/5168)
→ ready
- [#5167 [SofaCUDA] Check that the CUDA standard is the one specified in CMake](https://github.com/sofa-framework/sofa/pull/5167)
→ close
- [#5166 [SofaCUDA] Print CUDA standard at init of the module](https://github.com/sofa-framework/sofa/pull/5166)
Remove empty scene
→ then ready
- [#5163 [Helper] Fix warning in SelectableItem](https://github.com/sofa-framework/sofa/pull/5163)
→ ready
- [#5162 [tests] Template method design pattern from BaseTest in derived classes](https://github.com/sofa-framework/sofa/pull/5162)
Set functions `SetUp` and `TearDown` in BaseTest to final. `TearDown` unloads the plugins and then, later tests should use the loadPlugin function.
→ then ready
- [#5154 [Simulation] In-place creation of mechanical visitors](https://github.com/sofa-framework/sofa/pull/5154)
This could be a future implementation but it has complexity. Let's wait for the work on mapping visiors to be done. Then we would possibly reopen it.
→ postponed
- [#5126 [Core] Modern visitor creation](https://github.com/sofa-framework/sofa/pull/5126)
New mechanical visitors will be created. For now, we can close it.
→ close
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
Add tests to check if directories given by `getUserHomeDirectory()` exists and matches the one of the CI and same for the other methods (`getSofaDataDirectory`, `getConfigDiretoryPath`, `getScreenshotDiretoryPath`)
→ wip


#### DOC PR review
- [#161 Add Nix in the Linux documentation](https://github.com/sofa-framework/doc/pull/161)
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5203 [SolidMechanics] Make Data innerRadius of BeamFEMFF not required](https://github.com/sofa-framework/sofa/pull/5203)
- [#5204 [Mapping] Fix draw in RigidMapping](https://github.com/sofa-framework/sofa/pull/5204)
- [#5197 [tools] Update post-install fixup to fix rpath](https://github.com/sofa-framework/sofa/pull/5197)
- [#5206 [Engine] Fix drawLines from ValuesFromPositions](https://github.com/sofa-framework/sofa/pull/5206)
- [#5148 [Config] Introduce SOFA modules data structure](https://github.com/sofa-framework/sofa/pull/5148)
- [#5198 [DefaultType] Aliases defined twice](https://github.com/sofa-framework/sofa/pull/5198)
- [#5149 [Core] Isolate the intrusive reference counting](https://github.com/sofa-framework/sofa/pull/5149)
- [#3368 [Topology] Add function in BaseMeshTopology to compute all topology containers](https://github.com/sofa-framework/sofa/pull/3368)

#### SOFAPYTHON3 PR merged
- [#476 [examples] Use initRoot instead of init](https://github.com/sofa-framework/SofaPython3/pull/476)
- [#477 [fork] Fix type forward declaration in the bindings](https://github.com/sofa-framework/SofaPython3/pull/477)
- [#478 [SofaStubgen] Remove the generation of the parameter "hack" for first release.](https://github.com/sofa-framework/SofaPython3/pull/478)
- [#453 Add stubgen autogeneration](https://github.com/sofa-framework/SofaPython3/pull/453)

#### BEAMADAPTER PR merged
- [#162 Apply new factory registration mechanism + refresh](https://github.com/sofa-framework/BeamAdapter/pull/162)

#### DOC PR merged
- [#162 Remove deprecated section](https://github.com/sofa-framework/doc/pull/162)

---

# 08/01/2025

### News

- [Happy New Year 2025 to you all](https://www.linkedin.com/posts/sofa-framework_community-activity-7277353598697570304-bqLn?utm_source=share&utm_medium=member_desktop)!!
- Read our article about the [SOFA Week 2024 experience](https://www.sofa-framework.org/about/news/the-sofa-week-2024-experience/)!
- [v24.12 branch](https://github.com/sofa-framework/sofa/tree/v24.12) is created and the release is almost ready. Stay tuned for the official binary release!
    - version for x86-64  should be ready by Friday (v24.12.00)
    - version for arm architecture will be targeted but could come in a second minor release (v24.12.01)

### Technical discussions
- Signature of binary release should be done through a Inria-GitLab pipeline (picking up the SOFA binaries). A dedicated runner is available on the Inria infrastructure. We will contact the first developers / admin using it. Possibly to integrate within the new GitHub CI (action-driven)
- Plugin namespace organization
    - all namepsaces should be prefixed with the plugin name (e.g. `cosserat::...{}`)
    - all register methods should be done within the namespace with the plugin name, e.g. `namepace cosserat{}`
- New GUI using GLFW ([roadmap topic](https://www.sofa-framework.org/consortium/roadmap/))
    - [#5177 [runSofa] Change default scene](https://github.com/sofa-framework/sofa/pull/5177)
    --> modify this PR to remove the set to default and include the scene in the Demo folder. 
        - the rendering of SOFA should be improved
        - should the default scene be that complex?
        - use the config to define whether or nor to use a default scene
        - Problem: BeamAdapter being fetched and activated by default 
            - Not a real problem because it can be deactivated with CMake 
(`-DPLUGIN_BEAMADAPTER=OFF`)
    - [#5176 [GUI] Remove Qt and make SofaImGUI as default viewer](https://github.com/sofa-framework/sofa/pull/5176)
        - Merge first to see how dev goes with an auto-fetched 
        - Agreement has been met to get SofaImGUI as default so that we can improve/clean it for the next release v25.06


### PR review
#### SOFA PR review
- [#5149 [Core] Isolate the intrusive reference counting](https://github.com/sofa-framework/sofa/pull/5149)
To use boost instrusive pointer, an object must have two functions (`intrusive_ptr_add_ref` and `intrusive_ptr_release`). An additional level of inheritance has been added  to clarifies what is `Base` and an `IntrusiveObject`
→ ready
- [#5148 [Config] Introduce SOFA modules data structure](https://github.com/sofa-framework/sofa/pull/5148)
→ ready
- [#5106 [Mapping] Implement tetrahedral-topological changes in SubsetTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5106)
Take a look at the [associated issue](https://github.com/sofa-framework/sofa/issues/5127) and then come back on the PR
→ keep to review
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
Reviews merged. The default proposal meets an agreement. The only things to be added would be the possibility to redefine the screenshot folder through the config file and a documentation page should be added about it. This could be done in a separate PR.
→ keep to review
- [#4991 [Collision] ADD optional viscous friction at sliding  contact points](https://github.com/sofa-framework/sofa/pull/4991)
This PR has to be rebased/merged with the AugmentedLagrangian method.
→ wip
- [#4939 [Mass] Fix rigid uniform mass](https://github.com/sofa-framework/sofa/pull/4939)
→ wip
- [#4935 [Mass] Add unit test to test rotation of inertia matrix for rigid objects](https://github.com/sofa-framework/sofa/pull/4935)
→ wip
- [#4747 [Topology.Container.Dynamic] Add class TriangleSubdividers to store methods to subdivide a triangle in differents configurations](https://github.com/sofa-framework/sofa/pull/4747)
Add comment to notify that the methods only works when the number of point is smaller than 1000000
→ wip and then ready
- [#3368 [Topology] Add function in BaseMeshTopology to compute all topology containers](https://github.com/sofa-framework/sofa/pull/3368)
The computation of all topological structures is not added by default in the `init()` method from MeshTopology. This could be made as an option by adding boolean Data to activate the computation in init.
→ wip and then ready

#### SOFAPYTHON3 PR review
- [#476 [examples] Use initRoot instead of init](https://github.com/sofa-framework/SofaPython3/pull/476)
→ ready
- [#465 Nix: initial packaging & flake](https://github.com/sofa-framework/SofaPython3/pull/465)
Not yet tested, to do asap.
→ keep to review
- [#461 Proposal for code helper to fix the binding docstring to make code documentation and completion happy](https://github.com/sofa-framework/SofaPython3/pull/461)
Wait for Damien's update
→ keep to reivew
- [#457 Fix type forward declaration in the bindings](https://github.com/sofa-framework/SofaPython3/pull/457)
Wait for Damien to solve conflicts + backport
→ ready
- [#453 Add stubgen autogeneration](https://github.com/sofa-framework/SofaPython3/pull/453)
→ ready

#### BEAMADAPTER PR review
- [#162 Apply new factory registration mechanism + refresh](https://github.com/sofa-framework/BeamAdapter/pull/162)
→ ready

#### DOC PR review
- [#162 Remove deprecated section](https://github.com/sofa-framework/doc/pull/162)
→ ready

#### SOFAGLFW PR review
- [#141 Set compilation of plugins by default](https://github.com/sofa-framework/SofaGLFW/pull/141)
This might have an impact on the GitHub Actions (compilation SofaGLFW alone and compilation with ImGui). Actions should be updated to hard-impose the `SofaImGui OFF`. Do we want to have separate repositories? 
→ wait for [#5176](https://github.com/sofa-framework/sofa/pull/5176)


### PR merged within the week
#### SOFA PR merged
- [#5190 [GUI.Qt] Fix invalid color of the warning sign on object](https://github.com/sofa-framework/sofa/pull/5190)

#### SOFAPYTHON3 PR merged
- [#475 [doc] Update Installation.rst](https://github.com/sofa-framework/SofaPython3/pull/475)

#### BEAMADAPTER PR merged
- [#163 Use constexpr VecIds](https://github.com/sofa-framework/BeamAdapter/pull/163)


#### SOFAGLFW PR merged
- [#142 [ImGui, GLFW] Fix crash when quitting](https://github.com/sofa-framework/SofaGLFW/pull/142)


---
# 18/12/2024

### News

- The open source SOFA project has been [awarded by the Jury's Prize](https://www.sofa-framework.org/about/news/coso-award-2024/) of the French OpenSource Software Committee (COSO)
- Read our article about the [SOFA Week 2024 experience](https://www.sofa-framework.org/about/news/the-sofa-week-2024-experience/)!
- [v24.12 branch](https://github.com/sofa-framework/sofa/tree/v24.12) is now created. Don't hesitate to test it!

### Technical discussions
- SOFA scene Python
    - Without controllers: runSofa and Python are the same with all OS
    - Linux and windows : no difference performance between runSofa and python3 
    - On MacOS : controller induces a signficant lag when using runSofa instead of Python3 directly. Having a controller with an handleEvent in python kills the perf: this might be linked to the Trampoline bindings
    - Loading of libraries in MacOS might also slow down the process
- Remove CGAL from Ubuntu CI?
    - PR on the CGALPlugin enforcing the job pull equals to one (`JOB_POOL_COMPILE`)
    - Injecting this CMake property only for the CI would be cleaner, using [CMAKE_PROJECT_PROJECT-NAME_INCLUDE](https://cmake.org/cmake/help/latest/variable/CMAKE_PROJECT_PROJECT-NAME_INCLUDE.html) (later PR)

### PR review
#### SOFA PR review
- [#5155 [Core, Simulation.Core] Registration: (re)enable deprecation warnings](https://github.com/sofa-framework/sofa/pull/5155)
To be backported, this PR should also the fix related to the AugmentedLagrangian (regitration). Wait for CI then ready
→ ready
- [#5154 [Simulation] In-place creation of mechanical visitors](https://github.com/sofa-framework/sofa/pull/5154)
Wait for Christian's feedback
→ wip
- [#5133 [Helper] PluginManager: support loading from Non-MSVC Multi-Configuration Build](https://github.com/sofa-framework/sofa/pull/5133)
→ ready
- [#5126 [Core] Modern visitor creation](https://github.com/sofa-framework/sofa/pull/5126)
Need to chose between this new mechanism and a refactoring of the existing SOFA visitor proposed here in [#5154](https://github.com/sofa-framework/sofa/pull/5154). This new mechanism is however possibly slightly too simple for some visitor applications (e.g. prune a part of the graph to work on a part of the DoFs).
→ wip
- [#5116 [Engine.Select] Automatically find topology in MeshBoundaryROI](https://github.com/sofa-framework/sofa/pull/5116)
Apply same mechanism as what is currently done in SOFA: keep the automatic search. Need to check if pointer is not null. Add warning at the end of Init if no topology is found and not data is set (as in BaseROI). Later remove all implicit search and only use input data and rely on user to input the data correctly.
→ wip
- [#5111 [Config] Upgrade to C++20](https://github.com/sofa-framework/sofa/pull/5111)
→ ready
- [#5106 [Mapping] Implement tetrahedral-topological changes in SubsetTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5106)
PR is pending and an associated issue has been created. Catch up with Paul, Erik will take a look at it
→ wip
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
Default folder could be the first one proposed by Eulalie. Config path on MacOS seems undefined (some in App some others in .config). Although the config folder is OS dependent and quite straightforward, we need to be able to modify the screenshot folder -> configuration of this path in the GUI. 
→ wip
- [#4750 [Spring] Add fixed weak constraint and examples](https://github.com/sofa-framework/sofa/pull/4750)
Too many failing tests to target the milestone v24.12. Take the time to fix them.
→ wip

#### SOFAPYTHON3 PR review
- [#476 Update actions/cache version to 4.0](https://github.com/sofa-framework/SofaPython3/pull/473)
→ ready
- [#465 Nix: initial packaging & flake](https://github.com/sofa-framework/SofaPython3/pull/465)
Test before merge
→ keep to review
- [#453 Add stubgen autogeneration](https://github.com/sofa-framework/SofaPython3/pull/453)
Error at linking : `libSofa.Simulation.Graph.so.24.12.99: cannot open shared object file: No such file or directory` or possibly a path issue. We aim at having it for the release
→ wip

#### SOFAGLFW PR review
- [#137 Selectableitem](https://github.com/sofa-framework/SofaGLFW/pull/137)
Actions restarted now that the SOFA PR has been merged
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#5124 [Visual] Move, rename and clean OglCylinderModel](https://github.com/sofa-framework/sofa/pull/5124)
- [#5152 [All] Fix visualisation](https://github.com/sofa-framework/sofa/pull/5152)
- [#5003 [Constraint.Lagrangian] Add augmented lagrangians](https://github.com/sofa-framework/sofa/pull/5003)
- [#5159 [examples] Make symplectic option explicit](https://github.com/sofa-framework/sofa/pull/5159)
- [#5025 [Constraint.Projective] Make LinearVelocityProjectiveConstraint work with FreeMotionAL](https://github.com/sofa-framework/sofa/pull/5025)
- [#5156 [All] Remove spam warnings](https://github.com/sofa-framework/sofa/pull/5156)

#### REGRESSION PR merged
- [#72 Add references for new exemples](https://github.com/sofa-framework/Regression/pull/72)

---

# 11/12/2024

### News

- The open source SOFA project has been awarded by the Jury's Prize of the French OpenSource Software Committee (COSO): https://www.sofa-framework.org/about/news/coso-award-2024/
- As 2024 is coming to its end, christmas bells are ringing to remind us that it is the moment to publish the second minor release of the year: the v24.12. In this process the branch v24.12 will soon be created. 
→ If you've got some changes you need in this release **it is now time to make a PR and milestone it for v24.12**
    - Dec 11th: next dev meeting, all PR are milestoned and only v24.12 PR will be reviews and merged (by 13th)
    - Dec 20th: release objective date

### Technical discussions

- SOFA-dev mailing list: create a short survey to evaluate its interest
- [#5155 [Core, Simulation.Core] Registration: (re)enable deprecation warnings](https://github.com/sofa-framework/sofa/pull/5155)
    - Messages could be addressed to developer only (using `dmsg` based on the CMake flag `SOFA_WITH_DEVTOOLS`)
- [#5152 [All] Fix visualisation](https://github.com/sofa-framework/sofa/pull/5152)
    - Test to remove the inheritance of VisualStyle from VisualModel
    - VisualParams are a kind of singleton
    - This topic is very similar to the gravity
    - Need to create an issue detailing the steps for a future refactoring project
- We should make sure that the CMake flag `SOFA_WITH_DEVTOOLS` should be set to FALSE in the Release


### PR review
#### SOFA PR review
- [#5156 [All] Remove spam warnings](https://github.com/sofa-framework/sofa/pull/5156)
Ready for merge just need a rebase
→ ready
- [#5155 [Core, Simulation.Core] Registration: (re)enable deprecation warnings](https://github.com/sofa-framework/sofa/pull/5155)
→ see technical discussions
- [#5152 [All] Fix visualisation](https://github.com/sofa-framework/sofa/pull/5152)
→ see technical discussions
- [#5124 [Visual] Move, rename and clean OglCylinderModel](https://github.com/sofa-framework/sofa/pull/5124)
Take into account the review about the cache and fix conflicts
→ wip
- [#5025 [Constraint.Projective] Make LinearVelocityProjectiveConstraint work with FreeMotionAL](https://github.com/sofa-framework/sofa/pull/5025)
Tests were added, checks of the flag are not cleaned. Last thing to be done: factorize the check of flags as one function `bool isConstraintActive()`
→ then ready
- [#5003 [Constraint.Lagrangian] Add augmented lagrangians](https://github.com/sofa-framework/sofa/pull/5003)
→ ready
- [#4991 [Collision] ADD optional viscous friction at sliding  contact points](https://github.com/sofa-framework/sofa/pull/4991)
→ Moved to the v25.06 milestone
- [#4750 [Spring] Add fixed weak constraint and examples](https://github.com/sofa-framework/sofa/pull/4750)
Compilation is failing, now a clean inheritance is added. The data `point` defining the indices of the points selected for the springs. It has been renamed `indices` which makes this PR breaking.
→ to review


#### SOFAPYTHON3 PR review
- [#472 [Simulation] Add initRoot binding](https://github.com/sofa-framework/SofaPython3/pull/472)
The fact that the user need to perform this init is somewhat a flaw of the API. We should find a better way to handle the initialization.
→ ready 


### PR merged within the week
#### SOFA PR merged
- [#5097 [GL, GUI] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5097)
- [#5098 [Simulation.Core] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5098)
- [#5147 [CollisionOBBCapsule] Fix Capsule destructor](https://github.com/sofa-framework/sofa/pull/5147)
- [#5136 [Spring] Add warning when user tries to override MeshSpringForcefield indices](https://github.com/sofa-framework/sofa/pull/5136)
- [#5082 [Core] Constexprification of VecId](https://github.com/sofa-framework/sofa/pull/5082)
- [#5114 [Helper] Add Accessors for Array types](https://github.com/sofa-framework/sofa/pull/5114)
- [#5115 [Mapping.Linear] Cleaning of SubsetMultiMapping](https://github.com/sofa-framework/sofa/pull/5115)
- [#5104 [Core] Introduction of strong types](https://github.com/sofa-framework/sofa/pull/5104)
- [#5087 [LinearAlgebra] CompressedRowSparseMatrixConstraint: make consistent the serialization/deserialization process](https://github.com/sofa-framework/sofa/pull/5087)
- [#5062 [Helper] A static alternative to OptionsGroup: SelectableItem](https://github.com/sofa-framework/sofa/pull/5062)
- [#5059 [workflow][Nix] initial packaging & flake](https://github.com/sofa-framework/sofa/pull/5059)

#### SOFAGLFW PR merged
- [#139 Set global scale from the settings at startup](https://github.com/sofa-framework/SofaGLFW/pull/139)


---

# 04/12/2024

### News
- Last week our annual event, the [SOFA Week 2024](https://www.sofa-framework.org/about/news/the-sofa-week-2024-experience/), gathered more than 70 participants on site in Lille! It was a pleasure to meet the community, listen to the high quality presentations and test the demos during the symposium day. 
→ The quality of this event is down to you, your involvement in the project makes it possible. A big thank you to you all!
- The 18th SOFA Technical Committee took place during the three last days of the week. Stay tuned for the roadmap to the v25.06 release!
- As 2024 is coming to its end, christmas bells are ringing to remind us that it is the moment to publish the second minor release of the year: the v24.12. In this process the branch v24.12 will soon be created. 
→ If you've got some changes you need in this release **it is now time to make a PR and milestone it for v24.12**
    - Dec 11th: next dev meeting, all PR are milestoned and only v24.12 PR will be reviews and merged (by 13th)
    - Dec 20th: release objective date
    


### Technical discussions
- Slicer-SOFA: Boost seems to be an issue. boost is header only in SOFA. It is still used in:
    - Topology : dependency to boot for graph structure 
    - Shared pointers: `intrusive_ptr` some programming work to be done to replace it
    - Maybe put boost as a `find_or_fetch`
- [#5148 [Config] Introduce SOFA modules data structure](https://github.com/sofa-framework/sofa/pull/5148)
    - Interesting feature to bring autocompletion and explicit dependency
    - Autocompletion for SofaPython3 is similar
    - CMake could automatically generate this Modules.h (used both for the SOFA and SofaPython3 uses)
    - A test could be added from CMake checking all Sofa.Component.* modules and comparing with the Modules.h
- [#5133 [Helper] PluginManager: support loading from Non-MSVC Multi-Configuration Build](https://github.com/sofa-framework/sofa/pull/5133)
    - XCode does like MSVC and create folders in multi-configuration build
    - When loading libraries at compilation time, we need to know whether we are in debug or release
    - PluginManager encapsulate the knowledge of the config
    - Milestoned v25.06 and then could be merged as is
    - For later, symbols could even be made `PUBLIC`, we would just need to check other plugins (SofaCUDA, SofaPython3)
- Reactivate warnings for deprecated registration mechanism
- Further to the v24.12 release, SofaGLFW will be made the default GUI
    - Activate and auto-fetch it by default
    - Remove the Qt dependency and make the old GUI as a plugin
    - Merge the SofaGLFW plugin in the SOFA source code


### PR review
#### SOFA PR review
- [#5133 [Helper] PluginManager: support loading from Non-MSVC Multi-Configuration Build](https://github.com/sofa-framework/sofa/pull/5133)
See technical discussions. Wait for v24.12 branch creation then merge
→ ready
- [#5114 [Helper] Add Accessors for Array types](https://github.com/sofa-framework/sofa/pull/5114)
→ ready
- [#5111 [Config] Upgrade to C++20](https://github.com/sofa-framework/sofa/pull/5111)
Wait for v24.12 branch creation then merge
→ ready
- [#5106 [Mapping] Implement tetrahedral-topological changes in SubsetTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5106)
Take time to dig that matter
→ keep to review
- [#5104 [Core] Introduction of strong types](https://github.com/sofa-framework/sofa/pull/5104)
→ ready
- [#5098 [Simulation.Core] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5098)
wait for Hugo's last review
→ then ready
- [#5097 [GL, GUI] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5097)
wait for Hugo's last review
→ then ready
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
Wait for damien's ffeedback
→ keep to review
- [#5087 [LinearAlgebra] CompressedRowSparseMatrixConstraint: make consistent the serialization/deserialization process](https://github.com/sofa-framework/sofa/pull/5087)
→ ready
- [#5082 [Core] Constexprification of VecId](https://github.com/sofa-framework/sofa/pull/5082)
→ wait for CI then ready
- [#5062 [Helper] A static alternative to OptionsGroup: SelectableItem](https://github.com/sofa-framework/sofa/pull/5062)
Merge PR in SofaGLFW first
→ ready
- [#5059 [workflow][Nix] initial packaging & flake](https://github.com/sofa-framework/sofa/pull/5059)
Filter the GitHub Action for sofa-framework / branch master / v\*\*
→ then ready
- [#5025 [Constraint.Projective] Make LinearVelocityProjectiveConstraint work with FreeMotionAL](https://github.com/sofa-framework/sofa/pull/5025)
Changes to take into account + change `finished` name.
→ keep to review
- [#5003 [Constraint.Lagrangian] Add augmented lagrangians](https://github.com/sofa-framework/sofa/pull/5003)
Changes to take into account
→ keep to review




#### SOFAGLFW PR review
- [#139 Set global scale from the settings at startup](https://github.com/sofa-framework/SofaGLFW/pull/139)
→ ready

#### REGRESSION PR review
- [#72 Add references for new exemples](https://github.com/sofa-framework/Regression/pull/72)
→ wait for [#5025](https://github.com/sofa-framework/sofa/pull/5025)

### PR merged within the week
#### SOFA PR merged
- [#5146 [Backward] Fix typo](https://github.com/sofa-framework/sofa/pull/5146)


---

# 20/11/2024

### News

- Last week to register for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week-2024/)!
→ Meet the first [registered participants and industrial demos](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#Participants)! 
- SOFA Symposium 2024: [final conference program](https://www.sofa-framework.org/sw24/program)
- SOFA Technical Comitee #18: [final program available](https://www.sofa-framework.org/stc18/program)


### Technical discussions
- [#5126 [Core] Modern visitor creation](https://github.com/sofa-framework/sofa/pull/5126)
While working on the visitor definition, Alex proposes two alternative methods: the creation of classical SOFA visitors or a new implementation of the original visitor design pattern. It is a known pattern, slightly more verbous but the implementation follows modern C++ format (accept combined with lambda). A second version of these modern visitors is presented (see MechanicalOperations.cpp) with a function e.g. `makeMechanicalVisitor`. This might lead to code duplication.
Objective is to improve the visitor readability at first sight. This work is done with the objective to apply visitors on a "mapping-based graph".
→ draft


### PR review
#### SOFA PR review

- [#5104 [Core] Introduction of strong types](https://github.com/sofa-framework/sofa/pull/5104)
Introduce strong types to explicit the role of some variables. Avoid the use of implicit casts and force the user to know what he/she is using. Use `sreal` then ready
→ ready
- [#5102 [Mapping.Linear] Introduce CellAveragingMapping](https://github.com/sofa-framework/sofa/pull/5102)
Ongoing work: averaging the volume of surrounding tetra on a node so that it reduces the number of constraints. But for now, it is not yet working.
→ wip
- [#5098 [Simulation.Core] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5098)
Add registerObjects method to fit the rest of the plugins to be able to register them in another factory
→ then ready
- [#5097 [GL, GUI] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5097)
→ ready
- [#5096 [runSofa,Helper] Changes screenshots and config directories location](https://github.com/sofa-framework/sofa/pull/5096)
This links with [#4926](https://github.com/sofa-framework/sofa/pull/4926) from @fredroy, wait for Damien's feedback
→ wip
- [#5087 [LinearAlgebra] CompressedRowSparseMatrixConstraint: make consistent the serialization/deserialization process](https://github.com/sofa-framework/sofa/pull/5087)
→ ready
- [#5082 [Core] Constexprification of VecId #5082](https://github.com/sofa-framework/sofa/pull/5082)
Deprecation has been added to the API, few conflicts to solve then ready
→ keep to review then ready
- [#5062 [Helper] A static alternative to OptionsGroup: SelectableItem](https://github.com/sofa-framework/sofa/pull/5062)
DataSelectableItem do not get dynamically cast as a SelectableItem. The Widget mechanism relies on this BaseData cast on a templated Data<>. Might be fixed by introducing a DataCast method in the Data class. 
→ wip
- [#5059 [workflow][Nix] initial packaging & flake](https://github.com/sofa-framework/sofa/pull/5059)
The issue with Wayland has been fixed. To be tested !!!!
→ keep to review then ready
- [#5025 [Constraint.Projective] Make LinearVelocityProjectiveConstraint work with FreeMotionAL](https://github.com/sofa-framework/sofa/pull/5025) 
Add regression and in another PR rename the variable `finished`
→ keep to review then ready
- [#5003 [Constraint.Lagrangian] Add augmented lagrangians](https://github.com/sofa-framework/sofa/pull/5003)
→ last review then ready


#### SOFAPYTHON3 PR review
- [#468 Python packaging automation](https://github.com/sofa-framework/SofaPython3/pull/468)
→ close and rediscuss (Paul and Damien)
- [#465 Nix: initial packaging & flake](https://github.com/sofa-framework/SofaPython3/pull/465)
→ wait for [#5059](https://github.com/sofa-framework/sofa/pull/5059)
- [#461 Proposal for code helper to fix the binding docstring to make code documentation and completion happy](https://github.com/sofa-framework/SofaPython3/pull/461)
→ wip
- [#457 Example on how fix type forward declaration in the binding](https://github.com/sofa-framework/SofaPython3/pull/457)
→ wip
- [#453 Add stubgen autogeneration](https://github.com/sofa-framework/SofaPython3/pull/453)
Fusion with 468 is needed + translation in python. Make it modularizable to specify the modules names
→ wip




### PR merged within the week
#### SOFA PR merged
- [#5129 [all] Minor esthetic changes](https://github.com/sofa-framework/sofa/pull/5129)
- [#5109 [Constraint] Clean BilateralLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5109)
- [#5103 [Config] Minor cleaning of config.h](https://github.com/sofa-framework/sofa/pull/5103)
- [#5079 [Test] Refactor Mapping_test](https://github.com/sofa-framework/sofa/pull/5079)
- [#5122 [example] Update scene to display colors representing triangle areas](https://github.com/sofa-framework/sofa/pull/5122)
- [#5121 [Type] Consistent string to color conversion](https://github.com/sofa-framework/sofa/pull/5121)
- [#5120 [GL.Component] Fix min max computation in DataDisplay](https://github.com/sofa-framework/sofa/pull/5120)
- [#5119 [test] Add test on Data link between 1d vectors](https://github.com/sofa-framework/sofa/pull/5119)
- [#5081 [Core] Fix isSet flag when setting a link to a not-yet created data](https://github.com/sofa-framework/sofa/pull/5081)
- [#5118 [Gl.Component] Swap data description in OglColorMap](https://github.com/sofa-framework/sofa/pull/5118)
- [#5075 [Core] Test for nullptr in force field creation](https://github.com/sofa-framework/sofa/pull/5075)
- [#5056 [all] Compatibility with C++20](https://github.com/sofa-framework/sofa/pull/5056)
- [#5042 [All] Clean collision detection in FreeMotionAnimationLoop](https://github.com/sofa-framework/sofa/pull/5042)

#### SOFAPYTHON3 PR merged
- [#449 Updated version of documentation](https://github.com/sofa-framework/SofaPython3/pull/449)


#### DOC PR merged
- [#160 Fix parameter inputs in NeoHookean](https://github.com/sofa-framework/doc/pull/160)
- [#158 Add section on mappings nomenclature](https://github.com/sofa-framework/doc/pull/158)
- [#159 Line break to fix markdown rendering](https://github.com/sofa-framework/doc/pull/159)

---

## 13/11/2024

### News

- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week-2024/) are open. It's now time for all developers to register: https://www.sofa-framework.org/sofa-events/sofa-week-2024/registration/
→ Meet the first [registered participants and industrial demos](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#Participants)! 
- Student project: presented on Dec 5th
- SOFA Symposium 2024: [final conference program](https://www.sofa-framework.org/sw24/program)

### Technical discussions
- [#5081 [Core] Fix isSet flag when setting a link to a not-yet created data](https://github.com/sofa-framework/sofa/pull/5081)
Suggestion to add a test with a wrong link. Creation of the object with a wrong link does not send an error/warning. Link can therefore be set bu invalid if the parent is invalid.
Ideas: 
    - add an additional checker when data isLinked and getParent is null
    - Remove lazy link (might be braking for XML) and use strong link
- New PR [#57](https://github.com/sofa-framework/ci/pull/57) including the Cosserat plugin in the CI. Let's make a PR including it in SOFA, thus allowing to fix errors and problems in the PR before updating the CI config.
- Find solution for RAM shortage on Ubuntu compilation (due to CGAL plugin compilation)
    - Use more swap
    - Use zram
    - Skip the file
    - Use more efficient linker

### PR review
#### SOFA PR review
- [#5082 [Core] Constexprification of VecId](https://github.com/sofa-framework/sofa/pull/5082)
Each time we were accessing a state vector, a new instance of the VecId class was created. This is not the case anymore with this PR. A compatibility layer could be added with a namespace (named with the class name VecCoordId/VecDerivId) including free functions.
→ wip
- [#5081 [Core] Fix isSet flag when setting a link to a not-yet created data](https://github.com/sofa-framework/sofa/pull/5081)
See technical discussions
→ ready
- [#5079 [Test] Refactor Mapping_test](https://github.com/sofa-framework/sofa/pull/5079)
Make class easier to read.
→ keep to review
- [#5075 [Core] Test for nullptr in force field creation](https://github.com/sofa-framework/sofa/pull/5075)
→ ready
- [#5062 [Helper] A static alternative to OptionsGroup: SelectableItem](https://github.com/sofa-framework/sofa/pull/5062)
Still an issue : difficult to have an imgui widget for each new option group. Might be fixed by modifying the behavior of `Data::getValueTypeString`. Wait for fix in GLFW and possibly add a ci-depends on
→ keep to review 
- [#5059 [workflow][Nix] initial packaging & flake](https://github.com/sofa-framework/sofa/pull/5059)
Test it more and try to fix the ubuntu runtime
→ keet to review
- [#5056 [Config] Upgrade to C++20](https://github.com/sofa-framework/sofa/pull/5056)
Make the current code compatible with C++20 and update the compile flag. Separate in two PR so that the compile flag is modified separately.
→ ready
- [#5042 [All] Clean collision detection in FreeMotionAnimationLoop](https://github.com/sofa-framework/sofa/pull/5042)
→ ready
- [#3928 [Mass] Replace doUpdateInternal by callback: MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3928)
Share a scene with access to the mass matrix, highlighting the issue.
→ wip


#### SOFAPYTHON3 PR review
- [#461 Proposal for code helper to fix the binding docstring to make code documentation and completion happy](https://github.com/sofa-framework/SofaPython3/pull/461)
Hard to read the diff since it includes the commits from #457. The changes allow to improve the doc string in stubgen.
→ wip (wait for #457)
- [#457 Example on how fix type forward declaration in the binding](https://github.com/sofa-framework/SofaPython3/pull/457)
To be able to deploy it we will need to have an extensive documentation on why and how to do this. 
→ wip
- [#453 Add stubgen autogeneration](https://github.com/sofa-framework/SofaPython3/pull/453)
Take comment into account
→ wip
- [#449 Updated version of documentation](https://github.com/sofa-framework/SofaPython3/pull/449)
Since the entire PR is fine and the GitHub action should be assessed, we would suggest to remove the action from the PR and merge. It would allow to test the action separately.
→ wip


### PR merged within the week
#### SOFA PR merged
- [#5107 [GitHub] Remove dev meeting action](https://github.com/sofa-framework/sofa/pull/5107)
- [#5094 [Mapping.Linear] Test IdentityMapping](https://github.com/sofa-framework/sofa/pull/5094)
- [#5077 [Mapping.NonLinear] Add tests for DistanceMultiMapping](https://github.com/sofa-framework/sofa/pull/5077

---


## 06/11/2024

### News

- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week-2024/) are open. It's now time for all developers to register: https://www.sofa-framework.org/sofa-events/sofa-week-2024/registration/
→ Meet the first [registered participants and industrial demos](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#Participants)! 
- Feedback from the "Reseaux Thématiques" Inria: summary to be done later this week
- Intership topics to come


### Technical discussions
- Update from STC with consortium members
    - Cosserat plugin will be added in the CI
    - InvertibleFVM, SensableEmulation, SofaSimpleGui plugins will be archived
- Information further to the development of the [RigidBodyDynamics plugin ](https://github.com/olivier-roussel/Sofa.RigidBodyDynamics)
    - URDF models can be loaded in SOFA
    - Built-in Pinocchio feature: geometry, Jacobian (and transpose)
    - Example being developed with an haptic hand grasping a sponge
    - To be done: autocollision, parse SRDF format, CI integration
- Nix integration [#5059](https://github.com/sofa-framework/sofa/pull/5059)
- Migration of the Conda recipe using `rattler-build` 
    - Tool to generate conda packages from conda recipe
    - Faster to generate, less verbosity (avoid overlinking/overdepending)
    - Improved feature (experimental): multi-output. Looking forward to it!
- [#5087 [LinearAlgebra] CompressedRowSparseMatrixConstraint: make consistent the serialization/deserialization process](https://github.com/sofa-framework/sofa/pull/5087)
    - Infinite loop due to inconsistent format
    - Serialization can be used to save and to visualize in GUI
    - We could implement a new "pretty" print function, used in Widget or in Python



### PR review
#### SOFAPYTHON3 PR review
- [#461 Proposal for code helper to fix the binding docstring to make code documentation and completion happy](https://github.com/sofa-framework/SofaPython3/pull/461)
Same 
→ keep to review
- [#457 Example on how fix type forward declaration in the binding](https://github.com/sofa-framework/SofaPython3/pull/457)
PR looks clean :+1:  but I would need some insight (the link with #456)
→ keep to review
- [#453 Add stubgen autogeneration](https://github.com/sofa-framework/SofaPython3/pull/453)
Why not using python script instead of bash. It might also need #456 and #461 Let's rediscuss it.
→ keep to review
- [#449 Updated version of documentation](https://github.com/sofa-framework/SofaPython3/pull/449)
Deep review to be done
→ keep to review


### PR merged within the week
- [#5085 [CUDA] Update CudaHexahedronTLEDForceField.cpp](https://github.com/sofa-framework/sofa/pull/5085)
- [#5037 [LinearAlgebra] Add CompressedRowSparseMatrixConstraint tests](https://github.com/sofa-framework/sofa/pull/5037)
- [#5070 [Mapping] Deprecate module Sofa.Component.Mapping.MappedMatrix](https://github.com/sofa-framework/sofa/pull/5070)



---
## 02/10/2024

### News

- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week-2024/) are open. It's now time for all developers to register: https://www.sofa-framework.org/sofa-events/sofa-week-2024/registration/
→ Meet the first [registered participants and industrial demos](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#Participants)! 



### Technical discussions
- Review of the progress regarding each roadmap topic
- Review of the maintained plugins (e.g. DiffusionSolver)


### PR review
#### SOFA PR review
- [#5034 [ODESolver] Rename files to match class name](https://github.com/sofa-framework/sofa/pull/5034)
→ ready
- [#5027 [SolidMechanics] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5027)
Review class names and take first review into account
→ keep to reviewOFA_OPENMP CMake 
- [#5025 [Constraint.Projective] Make LinearVelocityProjectiveConstraint work with FreeMotionAL](https://github.com/sofa-framework/sofa/pull/5025)
Add an example scene the ready
→ wip
- [#5017 [all] Various changes relative to the constraint matrix](https://github.com/sofa-framework/sofa/pull/5017)
Wait to validate that scene errors are due to the VM and not the PR
→ then ready 
- [#5012 [Topology] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5012)
→ ready
- [#5011 [LinearSolver] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5011)
→ ready
- [#5010 [Engine] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5010)
→ ready
- [#5003 [Constraint.Lagrangian] Add augmented lagrangians](https://github.com/sofa-framework/sofa/pull/5003)
Just review by next week
→ keep to review
- [#4991 [Collision] ADD optional viscous friction at sliding  contact points](https://github.com/sofa-framework/sofa/pull/4991)
PR on ModelOrderReduction to test the compilation + tests. Then, check with Alexandre the interest of using a single constraint for both the friction and the viscosity forces. And possibly, merge with [#5003](https://github.com/sofa-framework/sofa/pull/5003). Anyway, we should merge [#5003](https://github.com/sofa-framework/sofa/pull/5003) first.
→ keep to review
- [#4878 [SofaCUDA,SofaDistanceGrid] Move DistanceGrid CUDA files in a SofaDistanceGrid extension](https://github.com/sofa-framework/sofa/pull/4878)
Possibly check the post-install fixup ([common.sh](https://github.com/sofa-framework/sofa/blob/master/tools/postinstall-fixup/common.sh)). Then, restart the tests to check then ready.
→ keep to review
- [#3928 [Mass] Replace doUpdateInternal by callback: MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3928)
Now the PR is passing (only the scene test on EulerExplicit is failing but it is unstable independently from the PR). The review should only focus on MeshMatrixMass.h and  MeshMatrixMass.inl
Export the mass matrices before and after the PR.
→ keep to review


#### SOFAGLFW PR review
- [#133 [icons] Upgrade to font awesome 6](https://github.com/sofa-framework/SofaGLFW/pull/133)
→ ready


#### SOFAPYTHON3 PR review
- [#459 Access to the constraint matrix](https://github.com/sofa-framework/SofaPython3/pull/459)
→ see -> [5017](https://github.com/sofa-framework/sofa/pull/5017)
- [#457 Example on how fix type forward declaration in the binding](https://github.com/sofa-framework/SofaPython3/pull/457)
Stubgen generation was not working sometimes due to undefined symbol (e.g. when stubgen uses Sofa.Core.Node before having created the Python class binding Sofa.Core.Node). To avoid this, we enforce forward declaration so that stubgen visits objects in a well-defined order (following C++ logic).
We will have to follow the same process when stubgen fails.
Add comment on why we do this forward then ready.
→ rebase then ready
- [#456 Remove Sofa.Components](https://github.com/sofa-framework/SofaPython3/pull/456)
Modify tests to make the CI pass
→ wip
- [#453 Add stubgen autogeneration](https://github.com/sofa-framework/SofaPython3/pull/453)
Towards autocompletion in python!
→ wip
- [#449 Updated version of documentation](https://github.com/sofa-framework/SofaPython3/pull/449)
Wait for rebase (to make the CI pass) and review the added documentation
→ wip


#### DOC PR review
- [#157 Fix sentence and equations in constraints](https://github.com/sofa-framework/doc/pull/157)
Nice fix
→ ready
- [#155 Introduce VolumeMapping doc](https://github.com/sofa-framework/doc/pull/155)
Reviews taken into account
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5036  [examples] Update example scene of RungeKutta to make it stable](https://github.com/sofa-framework/sofa/pull/5036)
- [#5006 [Mapping.NonLinear] A base class for (almost) all non linear mappings](https://github.com/sofa-framework/sofa/pull/5006)
- [#4985 [Core] Move DevBaseMonitor in SofaValidation](https://github.com/sofa-framework/sofa/pull/4985)
- [#5016 [LinearAlgebra] Rename class MatrixSubstraction to MatrixSubtraction](https://github.com/sofa-framework/sofa/pull/5016)
- [#5015 [DefaultType] Fix RigidDeriv name](https://github.com/sofa-framework/sofa/pull/5015)
- [#5002 [FrameSpringForceField] Fix invalid data field's name](https://github.com/sofa-framework/sofa/pull/5002)

#### SOFAPYTHON3 PR merged
- [#458 Fix missing plugins](https://github.com/sofa-framework/SofaPython3/pull/458)

#### SOFAGLFW PR merged
- [#132 MacOS: dont change workding directory when glfwinit()](https://github.com/sofa-framework/SofaGLFW/pull/132)

#### DOC PR merged
- [#156 Trigger doc weekly using cron](https://github.com/sofa-framework/doc/pull/156)

#### REGRESSION PR merged
- [#71 Add regression for RungeKutta](https://github.com/sofa-framework/Regression/pull/71)

---



## 25/09/2024

### News

- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week-2024/) are open. Meet the first [registered participants and industrial demos](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#Participants)!
- New paper from NTNU with SOFA [Haptic Rendering of Arthroscopic Meniscus Examination in SOFA](https://ieeexplore.ieee.org/abstract/document/10670937)
- Meeting about differentiable simulation coming soon
- Update BGFX
    - Done : CMake, integration within SOFA
    - no repository yet but branches in GLFW and a BGFX plugin
    - remaining work: implementation of the DrawTools
- PhD defense of Tanguy Naver on October 4th at 2pm


### Technical discussions
- List hot topics to prepare [SOFA Technical Committee](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#STC)
- We could remove the folder: [examples/Tutorials/OldTutorials/](https://github.com/sofa-framework/sofa/blob/master/examples/Tutorials/OldTutorials) using old files, formats etc.
- Prototype of a static ObjectFactory: this would reqiure an ObjectFactory per SOFA module


### PR review
#### SOFA PR review
- [#5016 [LinearAlgebra] Rename class MatrixSubstraction to MatrixSubtraction](https://github.com/sofa-framework/sofa/pull/5016)
Does not compile yet, then probably fast merge
→ wip
- [#5015 [DefaultType] Fix RigidDeriv name](https://github.com/sofa-framework/sofa/pull/5015)
→ ready
- [#5012 [Topology] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5012) 
[#5011 [LinearSolver] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5011) 
[#5010 [Engine] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5010) 
All these PR use the new factory. It removes the aliases, missing licenses, fixing associated scenes (also in plugins).
→ ALL PR to review
- [#5006 [Mapping.NonLinear] A base class for (almost) all non linear mappings](https://github.com/sofa-framework/sofa/pull/5006)
Private variables could be renamed with `K`  would become `m_geometricStiffnessMatrix`
→ wip
- [#5003 [Constraint.Lagrangian] Add augmented lagrangians](https://github.com/sofa-framework/sofa/pull/5003)
Seems to be ready for review, we should take some time. CI somplains on MacOS about linking, check restarting the compilation
→ keep to review
- [#5002 [FrameSpringForceField] Fix invalid data field's name](https://github.com/sofa-framework/sofa/pull/5002)
→ ready
- [#4991 [Collision] ADD optional viscous friction at sliding  contact points](https://github.com/sofa-framework/sofa/pull/4991)
MOR need to be fixed (we will take care of it) and take reviews into account regarding the object registration. Later, the contact API should be refactored
→ wip
- [#4985 [Core] Deprecate the class DevBaseMonitor](https://github.com/sofa-framework/sofa/pull/4985)
Ongoing work
→ keep to review
- [#4945 [FEM] Add method computeVonMisesStress in TetrahedralCorotationalForceField and option to draw them](https://github.com/sofa-framework/sofa/pull/4945)
Take suggestions into account then ready
→ wip
- [#4943 [Core] Clean pu blic API of components](https://github.com/sofa-framework/sofa/pull/4943)
Create an associated issue listing all steps
→ postponed
- [#4878 [SofaCUDA,SofaDistanceGrid] Move DistanceGrid CUDA files in a SofaDistanceGrid extension](https://github.com/sofa-framework/sofa/pull/4878)
Rebase after having merge [#4990](https://github.com/sofa-framework/sofa/pull/4990) and change back CudaDistanceGrid to OFF and do a PR in CI repository.
→ keep to review
- [#3928 [Mass] Replace doUpdateInternal by callback: MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3928)
PR is ready for review after a long time. Just a scene is failing (regression) but it is completely instable. Investigate why.
→ keep to review


#### SOFAPYTHON3 PR review
- [#458 Fix missing plugins](https://github.com/sofa-framework/SofaPython3/pull/458)
→ ready

#### SOFAGLFW PR review
- [#132 MacOS: dont change workding directory when glfwinit()](https://github.com/sofa-framework/SofaGLFW/pull/132)
MacOS, glfwInit change the current working directory. Giving this hint avoids doing the change
→ ready


#### REGRESSION PR review
- [#69 New regression in python](https://github.com/sofa-framework/Regression/pull/69)
Export done in json which is not that satisfactory for Erik, why not using csv. Change format, regenerate all references and test the CI with these new references. Hopefully before [STC#18](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#STC)
→ wip

### PR merged within the week
#### SOFA PR merged
- [#4983 [MechanicalLoad] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4983)
- [#4976 [IO] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4976)
- [#4977  [Controller, Haptics, Diffusion] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4977)
- [#4981 [LinearSystem] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4981)
- [#4996 [Mapping.Linear] Use links instead of raw pointers](https://github.com/sofa-framework/sofa/pull/4996)
- [#4982 [FEM] Components override the template API instead of the generic one](https://github.com/sofa-framework/sofa/pull/4982)
- [#4995 [all] Use isComponentStateValid](https://github.com/sofa-framework/sofa/pull/4995)

#### SOFAPYTHON3 PR merged
- [#455 Fix missing name in ClassEntry Binding_ObjectFactory.cpp](https://github.com/sofa-framework/SofaPython3/pull/455)
- [#454 Fix missing plugin and deprecation](https://github.com/sofa-framework/SofaPython3/pull/454)


---



## 18/09/2024

### News

- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) are open: make sure to save the date and join us next November in Lille!

### Technical discussions
- List hot topics to prepare [SOFA Technical Committee](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#STC)
- Presentation of the Slicer-SOFA extension by Rafael Palomar -> [github project](https://github.com/Slicer/SlicerSOFA)



### PR review
#### SOFA PR review
No PR review has been done due to external presentation. 

### PR merged within the week
#### SOFA PR merged
- [#4999 [LinearSolver.Direct] Fix packaging](https://github.com/sofa-framework/sofa/pull/4999)
- [#4975 [ODESolver] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4975)
- [#4906 [Mapping.NonLinear] Introduce VolumeMapping ](https://github.com/sofa-framework/sofa/pull/4906)

#### SOFAPYTHON3 PR merged
- [#452 Update __init__.py](https://github.com/sofa-framework/SofaPython3/pull/452)
- [#448 CI upload artifact version update](https://github.com/sofa-framework/SofaPython3/pull/448)
- [#451 Update __init__.py](https://github.com/sofa-framework/SofaPython3/pull/451)
- [#424 Add two testing features ](https://github.com/sofa-framework/SofaPython3/pull/424)

#### BEAMADAPTER PR merged
- [#157 [ci] Sanitize the github workflow](https://github.com/sofa-framework/BeamAdapter/pull/157)

#### REGRESSION PR merged
- [#70 Sanitize the github workflow](https://github.com/sofa-framework/Regression/pull/70)

---

## 11/09/2024

### News

- The [IRE project](https://ire4health.eu/about/) will save 36 months of engineering dedicated on SOFA: differentiability of SOFA will be investigated (collision)
- Jury for the [SOFA Awards 2024](https://www.sofa-framework.org/sofa-events/sofa-week-2024/#Awards) is being defined!
- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) are open: make sure to save the date and join us next November in Lille!

### Technical discussions
- Implementation of [_**A Surface-to-Surface Finite Element Algorithm for Large Deformation Frictional Contact**_](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6056201/pdf/bio-17-1579_081013.pdf) --> interesting results but might be more useful in a Newton Raphson algorithm.
Interesting to integrate it to SOFA : Open a PR to include this and try to implement the variable epsilon per element. 
- Reimplementation of regression tests in python in [PR #69](https://github.com/sofa-framework/Regression/pull/69) : need feedback and ideas on metrics
    - comparison of each dofs at the specified end time
        - infinity norm
        - mean value
    - over several time steps
        - compute the 75% of the infinity norm to allow some tolerance
- Deprecation of HexahedralFEMForceFieldAndMass


### SOFA PR review

- [#4982 [FEM] Components override the template API instead of the generic one](https://github.com/sofa-framework/sofa/pull/4982)
Missing some changes: it should include Masses from [#4982](https://github.com/sofa-framework/sofa/pull/4943).
→ wip
- [#4945 [FEM] Add method computeVonMisesStress in TetrahedralCorotationalForceField and option to draw them](https://github.com/sofa-framework/sofa/pull/4945)
Conflicts and take reviews
→ wip
- [#4943 [Core] Clean public API of components](https://github.com/sofa-framework/sofa/pull/4943)
A first PR [#4982](https://github.com/sofa-framework/sofa/pull/4982) has been open to introduce the two first points. Comment has been made on adding a prefix on delegates `doFunctionName()`. A PR with compat layer should be done to add this to the Core. Maybe wait the next release cycle to give enought delay for those changes --> add v25.06 milestone for this breaking PR
→ keep to review
- [#4906 [Mapping.NonLinear] Introduce VolumeMapping ](https://github.com/sofa-framework/sofa/pull/4906)
Wait for maths
→ keep to review
- [#4878 [SofaCUDA,SofaDistanceGrid] Move DistanceGrid CUDA files in a SofaDistanceGrid extension](https://github.com/sofa-framework/sofa/pull/4878)
Compilation issue on Windows. Modernize the CUDA Cmake before this PR. This plugin adds C source file, making it harder than other reordering done before. Problem arise from the fact that CMake passes compile option to NVCC that the compiler doesn't understand. 
→ wip

### SOFAPYTHON3 PR review
- [#446 Bump actions/download-artifact from 2 to 4.1.7 in /.github/workflows](https://github.com/sofa-framework/SofaPython3/pull/446)
TODO : apply patch by Alex
→ keep to review
- [#424 Add two testing features ](https://github.com/sofa-framework/SofaPython3/pull/424)
Rebase ongoing
→ ready


### SOFA PR merged within the week
- [#4980 [FEM.Elastic] missing override keyword](https://github.com/sofa-framework/sofa/pull/4980)
- [#4944 [Engine] Add draw method in NearestPointROI](https://github.com/sofa-framework/sofa/pull/4944)
- [#4852 [FEM.Elastic] Some FEM inherits from BaseLinearElasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/4852)
- [#4933 [Playback] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4933)
- [#4971 [all] Cleanings on debug symbols](https://github.com/sofa-framework/sofa/pull/4971)
- [#4967 [GUI] Minor cleaning in GUIManager](https://github.com/sofa-framework/sofa/pull/4967)
- [#4957 [All] Add scoped timers for tracy profiler](https://github.com/sofa-framework/sofa/pull/4957)
- [#4958 [Engine.Select] Clean, extend and test MeshSubsetEngine](https://github.com/sofa-framework/sofa/pull/4958)
- [#4932  [SceneUtility] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4932)
- [#4928 [Sofa.GUI, Plugins] Pluginize HeadlessRecorder](https://github.com/sofa-framework/sofa/pull/4928)

### SOFAPYTHON3 PR merged within the week
- [#447 Use PyMem_RawFree when resetting PythonEnvironmentData](https://github.com/sofa-framework/SofaPython3/pull/447)


### SOFAGLFW PR merged within the week
- [#131 Bump actions/download-artifact from 2 to 4.1.7 ](https://github.com/sofa-framework/SofaGLFW/pull/131)

### DOC PR merged within the week
- [#153 Describe src attribute](https://github.com/sofa-framework/doc/pull/153)
- [#154 doc for AreaMapping](https://github.com/sofa-framework/doc/pull/154)

### REGRESSION PR merged within the week
- [#68 Add option to set period (nb of steps)](https://github.com/sofa-framework/Regression/pull/68)

---

## 04/09/2024

### News
- New SOFA documentation released: https://sofa-framework.github.io/doc/
- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) are open: make sure to save the date and join us next November in Lille!
- :new: [SOFA Unity asset](https://assetstore.unity.com/packages/tools/physics/sofa-physics-engine-for-unity-270170) has been published on the Unity Asset store ! This amazing work has been released by InfinyTech3D, check it out



### Technical discussions
- Merge the GitHub security advisory PR on all repositories: "Bump actions/download-artifact from 2 to 4.1.7 in /.github/workflows dependencies"
- [#4943 [Core] Clean public API of components](https://github.com/sofa-framework/sofa/pull/4943): proposal to define base class functions as final and override these functions, templated in child classes, as a protected  function -> this is breaking. Tests compilation would fail because of change of accessor. We should then change the tests to use the public virtual class (access protected functions). What does this PR is:
    1. set the function of the abstract class to final
    2. fix the components which were overriding this function
    3. set the functions overriding the templated one as protected
    4. TODO: fix/update the associated tests
    5. add the check on the component state:
        - first check non-invalidity
        - then, check the validity

Conclusion : keep two first points on the PR then open new PR to test the point 5. Open draft PR with points 3&4 to get feedback from @sofa-reviewers
- [#4939 [Mass] Fix rigid uniform mass](https://github.com/sofa-framework/sofa/pull/4939): issue with rigid mass matrices when the inertia matrix is not an homothety. This PR fixes this with tests but it seems that centrifugal forces are not properly computed.
- [Issue 4954](https://github.com/sofa-framework/sofa/issues/4954) : Mass for hexahedra and quads is wrong. Distribution of the mass is wrongly computed on the element. Take a look at Caribou and what other soft does and try to compute mass matrix chape regarding the hexa shape funciton.
- Make sure that each PR belongs to a roadmap objective (Project)



### SOFA PR review
- [#4967 [GUI] Minor cleaning in GUIManager](https://github.com/sofa-framework/sofa/pull/4967)
→ ready
- [#4958 [Engine.Select] Clean, extend and test MeshSubsetEngine](https://github.com/sofa-framework/sofa/pull/4958)
→ ready
- [#4957 [All] Add scoped timers for tracy profiler](https://github.com/sofa-framework/sofa/pull/4957)
Change name MBKBuild to be more explicit and fit also for unbuilt scenarios. Then ready
→ ready
- [#4945 [FEM] Add method computeVonMisesStress in TetrahedralCorotationalForceField and option to draw them](https://github.com/sofa-framework/sofa/pull/4945)
Need to factorise TetrahedonFEMForceField and TetrahedralCorotationalForceField at some point to remove this copy-paste. Take suggestions into account then ready 
→ keep to review
- [#4944 [Engine] Add draw method in NearestPointROI](https://github.com/sofa-framework/sofa/pull/4944)
Take suggestions into account then ready 
→ keep to review
- [#4943 [Core] Clean public API of components](https://github.com/sofa-framework/sofa/pull/4943)
→ see technical note
- [#4939 [Mass] Fix rigid uniform mass](https://github.com/sofa-framework/sofa/pull/4939)
Changeis_same with is_rigid and check dimension instead
→ keep to review
- [#4935 [Mass] Add unit test to test rotation of inertia matrix for rigid objects](https://github.com/sofa-framework/sofa/pull/4935)
→ Check meaningfulness of tests
- [#4933 [Playback] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4933)
→ ready
- [#4932  [SceneUtility] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4932)
→ ready
- [#4928 [Sofa.GUI, Plugins] Pluginize HeadlessRecorder](https://github.com/sofa-framework/sofa/pull/4928)
→ ready
- [#4898 [Mapping.NonLinear] Introduce AreaMapping](https://github.com/sofa-framework/sofa/pull/4898)
→ ready


### SOFAPYTHON3 PR review
- [#424 Add two testing features. ](https://github.com/sofa-framework/SofaPython3/pull/424)
Example has been added.
→ ready


### DOC PR review
- [#154 doc for AreaMapping](https://github.com/sofa-framework/doc/pull/154)
Minor suggestions
→ ready
- [#153 Describe src attribute](https://github.com/sofa-framework/doc/pull/153)
Minor suggestions
→ ready


### Regression PR review
- [#69 New regression in python](https://github.com/sofa-framework/Regression/pull/69)
Regression application has been reimplemented in python. Some question resides, like which norm to use to compute errors. Discuss it in the technical discussion of the next SOFA-dev meeting.
→ keep to review
- [#68 Add option to set period (nb of steps)](https://github.com/sofa-framework/Regression/pull/68) 
→ ready


### SphFluid PR review
- [#5 [doc] Update readme](https://github.com/sofa-framework/SofaSphFluid/pull/5)
Remove modifications to ci.yml then ready
→ keep to review
- [#4 [ci] Add regression tests](https://github.com/sofa-framework/SofaSphFluid/pull/4)
→ ready


### SOFA PR merged within the week
- [#4931 [Setting] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4931)
- [#4930 [Visual] Apply new factory registration mechanism ](https://github.com/sofa-framework/sofa/pull/4930)
- [#4946 [Spring] Enable spring by default if Data enabled is not set](https://github.com/sofa-framework/sofa/pull/4946)
- [#4947 [GUI.Common] ArgumentParser: catch exceptions when same options are added](https://github.com/sofa-framework/sofa/pull/4947)
- [#4927 [All] Apply renamed data on codebase](https://github.com/sofa-framework/sofa/pull/4927)
- [#4925 [runSofa] Removed obsolete options](https://github.com/sofa-framework/sofa/pull/4925)
- [#4916 [Collision.Detection.Intersection] Delete compat layer for intersection](https://github.com/sofa-framework/sofa/pull/4916)


### SOFAPYTHON3 PR merged within the week
- [#445 [Sofa.Gui] Add dependant option to not bind qt/qglviewer to Sofa.Gui (even if present)](https://github.com/sofa-framework/SofaPython3/pull/445)
- [#432 [Bindings] Remove static SofaInitializer, call unload into each respective module and clear cache](https://github.com/sofa-framework/SofaPython3/pull/432)
- [#409 Add way to deactivate gui bindings ](https://github.com/sofa-framework/SofaPython3/pull/409)

---

## 28/08/2024

### News
- New SOFA documentation released: https://sofa-framework.github.io/doc/
- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) are open: make sure to save the date and join us next November in Lille!
- :new: [SOFA Unity asset](https://assetstore.unity.com/packages/tools/physics/sofa-physics-engine-for-unity-270170) has been published on the Unity Asset store ! This amazing work has been released by InfinyTech3D, check it out


### Technical discussions
- Issue with rigids dynamic : [PR #4935](https://github.com/sofa-framework/sofa/pull/4935) and [Issue 4936](https://github.com/sofa-framework/sofa/issues/4936). A try into fixing it --> [PR #4939](https://github.com/sofa-framework/sofa/pull/4939)
→ Unit test not testing centrifugal forces that are still wrongly computed. Need to add this unit test and make it pass. Take a look at other rigid simulation framework for meaningfull unit tests. 
- [PR #4878](https://github.com/sofa-framework/sofa/pull/4878), moves cuda implementation of SofaDistanceGrid inside the SofaDistanceGrid plugin. 
→ Two problem arised : a cmake configuration on the CI and NVCC compilation error locally. Alex will fix the cmake error and we will need to investigate the compilaiton error. 


### SOFA PR review
- [#4927 [All] Apply renamed data on codebase](https://github.com/sofa-framework/sofa/pull/4927)
This compat layer only works for `Data<T>` every types that inherits from it, will only see the original `Data<T>` methods. This lead to adopting the old mechanism for `DataFilename` and only allowing to use the data methods for every topological datas. 
→ ready
- [#4925 [runSofa] Removed obsolete options](https://github.com/sofa-framework/sofa/pull/4925)
→ ready
- [#4918  [Mass,MechanicalLoad] Use enumeration to clarify the code ](https://github.com/sofa-framework/sofa/pull/4918)
Unit tests are still failing even after the merge of [#4917](https://github.com/sofa-framework/sofa/pull/4917)
→ wip 
- [#4916 [Collision.Detection.Intersection] Delete compat layer for intersection](https://github.com/sofa-framework/sofa/pull/4916)
→ ready
- [#4906 [Mapping.NonLinear] Introduce VolumeMapping](https://github.com/sofa-framework/sofa/pull/4906)
Same python script descibing the math is on its way. It is needed to review the PR. Maths are way simplier so it will be quick to check. The comments on [#4898](https://github.com/sofa-framework/sofa/pull/4898) can also be applie don this one.
→ wip
- [#4898 [Mapping.NonLinear] Introduce AreaMapping](https://github.com/sofa-framework/sofa/pull/4898)
Prefix missing on attribute name is intentionnal du to a planned refactoring of all the mappings, using the same old name will ease the refactoring. An error and not a warning should be thrown when usign quads. Quads will be supported in the future, some questions arised on the validity of the strategy of dividing the quad into triangles and applying the same method. Quesiton on the support of heterogeneous mesh (including triangles and quad). It is difficult to differentiate between the two types in the code so it should not be authorized. 
Add comments.
→ then ready
- [#4876 [Core] Allow different gravity vectors in Nodes](https://github.com/sofa-framework/sofa/pull/4876)
The mechanism of 4876 is prefered because of possibility of moving a node around. The mechanism need to be modified silghtly to ensure that we continue to inherit from the parent when we did once, because isSet will be set to true after the first pass inside the if statement. The unit test added in [#4910](https://github.com/sofa-framework/sofa/pull/4910) should be added here, and the isSet mechanism in the SimpleAPI should be corrected. 
- [#3927 [Mass] Replace doUpdateInternal by callback: UniformMass](https://github.com/sofa-framework/sofa/pull/3927)
Unit tests are still failing
→ wip

### SOFAPYTHON3 PR review
- [#445 [Sofa.Gui] Add dependant option to not bind qt/qglviewer to Sofa.Gui (even if present)](https://github.com/sofa-framework/SofaPython3/pull/445)
This pr aims at allowing to deactivate parts of the bindings (e.g. Qt based gui) when not wanted. It keeps the old behavior to not disturb the users. A better solution would be to divide the binding into specified modules for every GUI.
→ ready
- [#432 [Bindings] Remove static SofaInitializer, call unload into each respective module and clear cache](https://github.com/sofa-framework/SofaPython3/pull/432)
Fix meany issues regarding SofaPython3 using cleaning strategies recommanded by pybind11. 1. Cleanups, 2. Clearing the cache, 3. Testing (loading of SofaPython3 by the plugin manager).
→ ready
- [#424 Add two testing features. ](https://github.com/sofa-framework/SofaPython3/pull/424)
add an example 
→ then ready
- [#409 Add way to deactivate gui bindings ](https://github.com/sofa-framework/SofaPython3/pull/409)
→ ready

### REGRESSION PR review
- [#69 New regression in python](https://github.com/sofa-framework/Regression/pull/69)
Think about the right metrics to use to evaluate the regression : infinit norm, norm 2, normalize error by the bbox size... 
→ keep to review
- [#68 Add option to set period (nb of steps)](https://github.com/sofa-framework/Regression/pull/68)
Test it with a ci-depends-on
→ keep to review

### SOFA PR merged within the week
- [#4840 [GUI.Qt] Add find or fetch for qgl viewer](https://github.com/sofa-framework/sofa/pull/4840)
- [#4897 [Test] Add generic test on buildGeometricStiffnessMatrix for mappings](https://github.com/sofa-framework/sofa/pull/4897)
- [#4848 [ODESOlver] Fix RHS computation of the backward Euler implicit solver](https://github.com/sofa-framework/sofa/pull/4848)
- [#4828 [Helper] Added cleanup callback](https://github.com/sofa-framework/sofa/pull/4828)

### BEAMADAPTER PR merged within the week
- [#152 [IRC] Add a Link for the mandatory FixedConstraint](https://github.com/sofa-framework/BeamAdapter/pull/152)

### REGRESSION PR merged within the week
- [#67 Update regression further to #4848](https://github.com/sofa-framework/Regression/pull/67)

---


## 21/08/2024

### News
- New SOFA documentation released: https://sofa-framework.github.io/doc/
- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) are open: make sure to save the date and join us next November in Lille!
- :new: [SOFA Unity asset](https://assetstore.unity.com/packages/tools/physics/sofa-physics-engine-for-unity-270170) has been published on the Unity Asset store ! This amazing work has been released by InfinyTech3D, check it out


### Technical discussions
- SofaPython3 cleanup ([#4828](https://github.com/sofa-framework/sofa/pull/4828), [#432](https://github.com/sofa-framework/SofaPython3/pull/432), [#425](https://github.com/sofa-framework/SofaPython3/pull/425)), what are the next steps ?
No better solution arised for RAII mechanism. So the one proposed will be the one merged. Fuse the two SofaPython3's PRs, merge SOFA's PR then merge SofaPython ones. 
- A refactoring of the Regression plugin passing everything in python scripts was proposed in [PR #69](https://github.com/sofa-framework/Regression/pull/69). Feedbacks are needed ! 
- Status `to review` might have two meanings : 1) we want a point of view but we don't think it is ready and 2) we think it is ready and we want to merge it. Might be useful to add a status : `merge candidate` that is the only one that can be transformed to `ready`. So for a PR to be merged it will need to first have `to review` and `merge candidate` in the same time and to then be accepted and transformed to `ready`. 

### SOFA PR review
- [#4926 [runSofa] Centralize configuration into the user local directory](https://github.com/sofa-framework/sofa/pull/4926)
Might be better to have a mechanism where, if local config exists then we use it, otherwise we use the "global" one in the config directory of the user. But this PR in its state is not what we want.  
→ close
- [#4925 [runSofa] Removed obsolete options](https://github.com/sofa-framework/sofa/pull/4925)
Some parameters might be used somewhere else (See RealGUI). Must check that all parameters are really unused.
→ wip
- [#4921 [all] Spread API isComponentValid](https://github.com/sofa-framework/sofa/pull/4921)
Keep comments into account
→ wip
- [#4918 [Mass,MechanicalLoad] Use enumeration to clarify the code ](https://github.com/sofa-framework/sofa/pull/4918)
Clean class declaration. Wait for previous PR then ready.
→ keep to review
- [#4916 [Collision.Detection.Intersection] Delete compat layer for intersection](https://github.com/sofa-framework/sofa/pull/4916)
Add PR number to the comment then ready
→ ready
- [#4910 [Core,Simulation] Inherit and link gravity from parent context if not set](https://github.com/sofa-framework/sofa/pull/4910)
The idea is good but some situation might break this mechanism (is the node changes the parent context, the link will not be changed for instance). This is due to the link that is added. The question is more if this mechanism is ok for us ? Or if we want to be able to modify this link when the node is moved. Maybe remove this link ? Wait for #4911 to be fixed and verify that is solves the test.
→ wip
- [#4906 [Mapping.NonLinear] Introduce VolumeMapping ](https://github.com/sofa-framework/sofa/pull/4906)
Integrate comments (comments #4898 one can also be applied on this one). Missing the 'math' file --> the review is therfore harder. Does this file exist ?
→ wip
- [#4898 [Mapping.NonLinear] Introduce AreaMapping](https://github.com/sofa-framework/sofa/pull/4898)
Integrate comments. Maybe add the python script to the sofa documentation. 
→ wip
- [#4852 [FEM.Elastic] Some FEM inherits from BaseLinearElasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/4852)
Fix compile
→ wip
- [#4848 [ODESOlver] Fix RHS computation of the backward Euler implicit solver](https://github.com/sofa-framework/sofa/pull/4848)
→ ready
- [#4828 [Helper] Added cleanup callback](https://github.com/sofa-framework/sofa/pull/4828)
See technical discussion. Remove CI depends on that was there to test the effect but is not mendatory for it to compile and work. 
→ ready
- [#3928 [Mass] Replace doUpdateInternal by callback: MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3928)
Fix tests.
→ wip
- [#3927 [Mass] Replace doUpdateInternal by callback: UniformMass](https://github.com/sofa-framework/sofa/pull/3927)
Wait for test. Make sure the mass changing is tested somewhere then ready.
→ keept to review

### SOFAPYTHON3 PR review
- [#432 [Bindings] Remove static SofaInitializer and call unload into each respective module](https://github.com/sofa-framework/SofaPython3/pull/432)
Wait for fusion with 425
→ then ready
- [#425 Add cleanup to core and ensure that the cleanup happens in runSofa](https://github.com/sofa-framework/SofaPython3/pull/425)
fuse with 432 then close
→ close
- [#424 Add two testing features. ](https://github.com/sofa-framework/SofaPython3/pull/424)
→ wip

### BEAMADAPTER PR review
- [#152 [IRC] Add a Link for the mandatory FixedConstraint](https://github.com/sofa-framework/BeamAdapter/pull/152)
→ ready

### REGRESSION PR review
- [#68 Add option to set period (nb of steps)](https://github.com/sofa-framework/Regression/pull/68)
Test it on a SOFA pr with a `ci-depends-on` to make sure ot doesn't break the regression tests
→ keep to review
- [#67 Update regression further to #4848](https://github.com/sofa-framework/Regression/pull/67)
→ ready

### SOFA PR merged within the week
- [#4922 [examples] Change rendering option in the TetrahedronFEMForceField.scn](https://github.com/sofa-framework/sofa/pull/4922)
- [#4917  [Core] Fix check and use of componentState in SingleStateAccessor ](https://github.com/sofa-framework/sofa/pull/4917)
- [#4919 [Playback] Fix WriteStateCreator to pass period only if it has a value. Because WriteState use isSet value...](https://github.com/sofa-framework/sofa/pull/4919)
- [#4891 [Mapping.NonLinear] Fix rigid types in SquareDistanceMapping](https://github.com/sofa-framework/sofa/pull/4891)
- [#4875 [Helper] Retrieve the current user local configuration directory](https://github.com/sofa-framework/sofa/pull/4875)

### SOFAPYTHON3 PR merged within the week
- [#443 [examples] Fix warnings](https://github.com/sofa-framework/SofaPython3/pull/443)
- [#441 Display attribute_error with msg_error](https://github.com/sofa-framework/SofaPython3/pull/441)

### DOC PR merged within the week
- [#152 Mention qtwayland support](https://github.com/sofa-framework/doc/pull/152)

---


## 14/08/2024


### News
- New SOFA documentation released: https://sofa-framework.github.io/doc/
- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) are open: make sure to save the date and join us next November in Lille!
- :new: [SOFA Unity asset](https://assetstore.unity.com/packages/tools/physics/sofa-physics-engine-for-unity-270170) has been published on the Unity Asset store ! This amazing work has been released by InfinyTech3D, check it out


### Technical discussions
- [Test failing in #4901](https://www.sofa-framework.org/dash/?branch=origin/PR-4901) before merge: we often have doubts on the reports from the CI. The migration from Jenkins to GitHub Actions will be very beneficial on this aspect.
- Qt Wayland on the doc, [Aimen's PR](https://github.com/sofa-framework/doc/pull/109) should provide information in Linux cases: X11 being the old display protocol, it happens that recent Linux distributions rely on a new protocol/server named Wayland.
    - Share the command to check which protocol is used on your distribution `echo $XDG_SESSION_TYPE`
    - Share the command to install it if Wayland is used
- An issue has been created about the SimpleAPI which does not define data isSet. This may affect also SofaPython3. This isSet feature is important and the issue should therefore be fixed soon


### SOFA PR review
- [#4920 [MechanicalLoad] Factorize damping forcefields](https://github.com/sofa-framework/sofa/pull/4920)
Factorize the PR. We need to choose which can of input we want. Then fix the tests and spread new name in scenes.
→ wip
- [#4917  [Core] Fix check and use of componentState in SingleStateAccessor ](https://github.com/sofa-framework/sofa/pull/4917)
Make it independent from [#3928] and add a test
→ wip
- [#4897 [Test] Add generic test on buildGeometricStiffnessMatrix for mappings](https://github.com/sofa-framework/sofa/pull/4897)
SquareDistanceMapping test fails with the introduced test
→ wip
- [#4891 [Mapping.NonLinear] Fix rigid types in SquareDistanceMapping](https://github.com/sofa-framework/sofa/pull/4891)
→ ready
- [#4876 [Core] Allow different gravity vectors in Nodes](https://github.com/sofa-framework/sofa/pull/4876)
If [#4911](https://github.com/sofa-framework/sofa/pull/4911) is solved, then [#4910](https://github.com/sofa-framework/sofa/pull/4910) could replace this PR.
→ keep to review + postponed
- [#4875 [Helper] Retrieve the current user local configuration directory](https://github.com/sofa-framework/sofa/pull/4875)
Test fixed (very CI specific)
→ ready
- [#4852 [FEM.Elastic] Some FEM inherits from BaseLinearElasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/4852)
Conflict solved during the meeting.
→ Wait for CI then ready
- [#4848 [ODESOlver] Fix RHS computation of the backward Euler implicit solver](https://github.com/sofa-framework/sofa/pull/4848)
The `auto` introduced in comment does not work. Commit to revert then ready
→ ready
- [#3928 [Mass] Replace doUpdateInternal by callback: MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3928)
A lot of faling tests
→ wip
- [#3927 [Mass] Replace doUpdateInternal by callback: UniformMass](https://github.com/sofa-framework/sofa/pull/3927)
Fix the tests and force-full-build
→ wip
- [#3912 [Mass] Deprecate and make DiagonalMass inherit from MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3912)
Revert the DiagonalMass.cpp to be able to instantiate it. Changing all scenes has not been done yet to keep the PR readable.
→ wip

### SOFAPYTHON3 PR review
- [#441 Display attribute_error with msg_error](https://github.com/sofa-framework/SofaPython3/pull/441)
attribute_error was considered as a deprecation warning by the pybind API.  Now we differentiate `AttributeError` from `DeprecationError`
→ ready


### REGRESSION PR review
- [#68 Add option to set period (nb of steps)](https://github.com/sofa-framework/Regression/pull/68)
Need more insight since it affects Regression
→ keep to review
- [#67 Update regression further to #4848](https://github.com/sofa-framework/Regression/pull/67)
→ wait for [#4848](https://github.com/sofa-framework/sofa/pull/4848)
- [#62 Fix warnings](https://github.com/sofa-framework/Regression/pull/62)
→ ready
- [#46 Generate an error instead of warning when a reference is missing enhancement](https://github.com/sofa-framework/Regression/pull/46)
→ ready


### SOFA PR merged within the week
- [#4909 [all] Fix various summer warnings](https://github.com/sofa-framework/sofa/pull/4909)
- [#4901 [image] convert unsigned char to int when streaming](https://github.com/sofa-framework/sofa/pull/4901)
- [#4649 [Spring] Merging StiffSpringForceField and its parent](https://github.com/sofa-framework/sofa/pull/4649)
- [#4908 [Core] ObjectFactory: fix typo when an object is not found](https://github.com/sofa-framework/sofa/pull/4908)
- [#4882 [all] Rename lifecycle names for HEADER](https://github.com/sofa-framework/sofa/pull/4882)
- [#4902 [Core] Revert thread local changes on exec params](https://github.com/sofa-framework/sofa/pull/4902)
- [#4904 [Core] pointer checking](https://github.com/sofa-framework/sofa/pull/4904)
- [#4900 [Core] Replace non-utf8 chars by special char with error message](https://github.com/sofa-framework/sofa/pull/4900)
- [#4899 [SolidMechanics.FEM.Elastic] Fix compilation on clang{12, 13}](https://github.com/sofa-framework/sofa/pull/4899)
- [#4903 [Type] Fix wrong use of std::empty](https://github.com/sofa-framework/sofa/pull/4903)
- [#4886 [CMake] Update all cmake_minimum_required in plugins](https://github.com/sofa-framework/sofa/pull/4886)
- [#4893 [VolumetricRendering] Fix target name in OglTetrahedralModel](https://github.com/sofa-framework/sofa/pull/4893)
- [#4888 [Visual] Camera: do not export/import lookat info](https://github.com/sofa-framework/sofa/pull/4888)
- [#4887 [Topology.Dynamic] GeometryAlgoritims: disable lighting when drawing topologies](https://github.com/sofa-framework/sofa/pull/4887)
- [#4858 [AnimationLoop] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4858)

### SOFAPYTHON3 PR merged within the week
- [#439 add binding to unload a plugin](https://github.com/sofa-framework/SofaPython3/pull/439)
- [#440 Update PythonEnvironment regarding GIL deprecation](https://github.com/sofa-framework/SofaPython3/pull/440)
- [#438 Fix wrong doc string for dump_json](https://github.com/sofa-framework/SofaPython3/pull/438)

### BEAMADAPTER PR merged within the week
- [#156 Score pointer access](https://github.com/sofa-framework/BeamAdapter/pull/156)

### DOC PR merged within the week
- [#151 Final cleaning for the doc](https://github.com/sofa-framework/doc/pull/151)
- [#150 Fix Latex equations to fit MathJax format ](https://github.com/sofa-framework/doc/pull/150)
- [#149 Try MathJax](https://github.com/sofa-framework/doc/pull/149)
- [#148 Latex: add Katex to mkdocs ](https://github.com/sofa-framework/doc/pull/148)
- [#147 Suggestion to make light mode simpler](https://github.com/sofa-framework/doc/pull/147)
- [#146 Fix merge of folders with similar names](https://github.com/sofa-framework/doc/pull/146)
- [#145 A few more cleanings](https://github.com/sofa-framework/doc/pull/145)
- [#144 Add contributing file](https://github.com/sofa-framework/doc/pull/144)
- [#143 Attempt to fix relative url](https://github.com/sofa-framework/doc/pull/143)
- [#138 Introduce Python script to generate automatically the doc](https://github.com/sofa-framework/doc/pull/138)
- [#136 Massive cleaning of the documentation in prevision of the new documentation](https://github.com/sofa-framework/doc/pull/136)
- [#141 Update 45_Lifecycle_mechanisms.md](https://github.com/sofa-framework/doc/pull/141)

### SOFAGLFW PR merged within the week
- [#130 [Imgui] Fix Display Flags](https://github.com/sofa-framework/SofaGLFW/pull/130)
- [#128 Fix not existing folder](https://github.com/sofa-framework/SofaGLFW/pull/128)
- [#126 Logs: Add option for autoscroll](https://github.com/sofa-framework/SofaGLFW/pull/126)
- [#127 Logs: Always show options](https://github.com/sofa-framework/SofaGLFW/pull/127)
- [#123 Implement Mouse Interaction Handling](https://github.com/sofa-framework/SofaGLFW/pull/123)


---


## 07/08/2024


### News
- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) are open: make sure to save the date and join us next November in Lille!
- :new: [SOFA Unity asset](https://assetstore.unity.com/packages/tools/physics/sofa-physics-engine-for-unity-270170) has been published on the Unity Asset store ! This amazing work has been released by InfinyTech3D, go [check it out here
- :information_source: email redirection @sofa-framework.org are broken due to Inria's subcontractor. Our apologies


### Technical discussions
- V&V40 for SOFA
- Shell plugin should be 
    - Fetchable by default
    - Activate by default
    - Tested on CI
    - Build-in in the release

### SOFA PR review
- [#4876 [Core] Allow different gravity vectors in Nodes](https://github.com/sofa-framework/sofa/pull/4876)
Regression appeared in QuadBendingFEMForceField example scene. Should use the main gravity since it was the default behavior so far. Last test : 2 different gravities and modify the root node one.
→ ready
- [#4875 [Helper] Retrieve the current user local configuration directory](https://github.com/sofa-framework/sofa/pull/4875)
Test failing
→ wip
- [#4868 [SofaCUDA] Add constructor based on initializer_list](https://github.com/sofa-framework/sofa/pull/4868)
→ ready
- [#4858 [AnimationLoop] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/4858)
Good example on how to apply the new ObjectFactory API. For more see the wiki : [New explicit registration method of component in the ObjectFactory
](https://github.com/sofa-framework/sofa/wiki/New-explicit-registration-method-of-component-in-the-ObjectFactory)→ ready
- [#4852 [FEM.Elastic] Some FEM inherits from BaseLinearElasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/4852)
Wait for [#4868](https://github.com/sofa-framework/sofa/pull/4868)
 and solve conflicts
→ keep to review
- [#4848 [ODESOlver] Fix RHS computation of the backward Euler implicit solver](https://github.com/sofa-framework/sofa/pull/4848)
Add associated test
→ wip
- [#4840 [GUI.Qt] Add find or fetch for qgl viewer](https://github.com/sofa-framework/sofa/pull/4840)
Reviews to take into account (backport todo) and conflict to solve
→ wip
- [#4839 [Component.Engine.Select] Refactoring of ROI classes](https://github.com/sofa-framework/sofa/pull/4839)
Reviews taken into account. Create function : check type when taking position data field as input (get inspiration on mappings)
→ ready


### SOFAPYTHON3 PR review
- [#437 [SofaRuntime] Check if numpy and/or scipy (optional) are available](https://github.com/sofa-framework/SofaPython3/pull/437)
Ideally we would need to enforce numpy but this PR makes a simple and clean check
→ ready
- [#432 [Bindings] Remove static SofaInitializer and call unload into each respective module](https://github.com/sofa-framework/SofaPython3/pull/432)
→ wait for Paul then ready
- [#425 Add cleanup to core and ensure that the cleanup happens in runSofa](https://github.com/sofa-framework/SofaPython3/pull/425)
→ wait for Paul


### DOC PR review
- [#141 Update 45_Lifecycle_mechanisms.md](https://github.com/sofa-framework/doc/pull/141)
Linked to [#4882](https://github.com/sofa-framework/sofa/pull/4882)
→ to review
- [#138 Introduce Python script to generate automatically the doc](https://github.com/sofa-framework/doc/pull/138)
GitHub Action fails to generate the doc while it's running locally
→ wip
 

### SOFAGLFW PR review
- [#123 Implement Mouse Interaction Handling](https://github.com/sofa-framework/SofaGLFW/pull/123)
Use local variables. Camera should use the vparams. 
→ wip
- [#121 [ImGui] Put config files into a folder](https://github.com/sofa-framework/SofaGLFW/pull/121)
Config files were dropped at the location of the executable loose. Now a dedicated ImGui config folder is generated. Linked to [#4875](https://github.com/sofa-framework/sofa/pull/4875) in SOFA
→ ready

### SOFA PR merged within the week
- [#4889 [Core] Fix compilation warnings with addClambda](https://github.com/sofa-framework/sofa/pull/4889)
- [#4885 [Core] Add filtering for unloaded plugins in ObjectFactory::getAllEntries](https://github.com/sofa-framework/sofa/pull/4885)
- [#4884 [Visual] BaseCamera: Fix return value when saving a view file](https://github.com/sofa-framework/sofa/pull/4884)
- [#4863 [Helper, AnimationLoop] ComponentChange: add Dealiased state](https://github.com/sofa-framework/sofa/pull/4863)
- [#4883 [FEM.Elastic] remove static variable](https://github.com/sofa-framework/sofa/pull/4883)
- [#4872 [Qt] Register objects when loading from Qt](https://github.com/sofa-framework/sofa/pull/4872)
- [#4813 [All] Remove SOFA_ENABLE_LEGACY_HEADERS usage](https://github.com/sofa-framework/sofa/pull/4813)
- [#4859 [Plugin] Add Cosserat as a fetchable plugin](https://github.com/sofa-framework/sofa/pull/4859)
- [#4880 [GUI] Improve Error Handling in createPerformer](https://github.com/sofa-framework/sofa/pull/4880)
- [#4879 [VolumetricRendering.CUDA] Fix compilation after SOFA changes](https://github.com/sofa-framework/sofa/pull/4879)
- [#4842 [All] Add way to disable windeppack](https://github.com/sofa-framework/sofa/pull/4842)
- [#4844 [CMake] Allow the out-of-tree for  Sofa.GL Gui.Qt and runSofa](https://github.com/sofa-framework/sofa/pull/4844)
- [#4877 [GitHub] Update sofa-dev action to check timezone](https://github.com/sofa-framework/sofa/pull/4877)
- [#4881 [Mapping] Fix draw in DistanceMultiMapping](https://github.com/sofa-framework/sofa/pull/4881)
- [#4722 [Core,Helper] Prevent to create objects from unloaded plugins](https://github.com/sofa-framework/sofa/pull/4722)
- [#4869 [all] Fix type of renamed Data](https://github.com/sofa-framework/sofa/pull/4869)
- [#4864 [SofaCUDA] Simplify definition of CudaVector type](https://github.com/sofa-framework/sofa/pull/4864)

### SOFAPYTHON3 PR merged within the week
- [#436 [Bindings.Gui] Add binding on BaseGui::setConfigDirectoryPath](https://github.com/sofa-framework/SofaPython3/pull/436)
- [#435 Update README.md](https://github.com/sofa-framework/SofaPython3/pull/435)
- [#431 Add functions to load plugins automatically](https://github.com/sofa-framework/SofaPython3/pull/431)
- [#426 Add new env.var to set a build configuration at runtime](https://github.com/sofa-framework/SofaPython3/pull/426)
- [#434 Add binding for GUI::centerWindow](https://github.com/sofa-framework/SofaPython3/pull/434)

### DOC PR merged within the week
- [#135 Suggest SOFA_ROOT env var when buidling a plugin](https://github.com/sofa-framework/doc/pull/135)
- [#117 Update 20_Build_a_plugin_from_sources.md](https://github.com/sofa-framework/doc/pull/117)

### SOFAGLFW PR merged within the week
- [#125 [ImGui] Add "Reset View" Option to Restore Default Windows Positions](https://github.com/sofa-framework/SofaGLFW/pull/125)
- [#124 [GLFW, ImGui] Automatically restore camera at startup if a view file is present](https://github.com/sofa-framework/SofaGLFW/pull/124)
- [#122 Save global scale in Settings](https://github.com/sofa-framework/SofaGLFW/pull/122)
- [#119 Fix triggered assert](https://github.com/sofa-framework/SofaGLFW/pull/119)
- [#118 Implement centerWindow()](https://github.com/sofa-framework/SofaGLFW/pull/118)
- [#120 Replace deprecated Data](https://github.com/sofa-framework/SofaGLFW/pull/120)

---

## 31/07/2024


### News
- The SOFA Physics engine for Unity asset has been published on the Unity Asset store ! Congrat to InfinyTech3D for this amaysing work ! Go check it out [here](https://assetstore.unity.com/packages/tools/physics/sofa-physics-engine-for-unity-270170) :tada: 
- Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) in Lille next November are OPEN!



### Technical discussions

- Live demo from Aimen: work on mouse interactions within the [GLFW-ImGUI plugin](https://github.com/sofa-framework/SofaGLFW/)
    - Mouse interaction is available with SofaGLFW GUI :clap:
    - Bugs moving viewport are fixed
    - Remaining TODOs
        - [ ] Data should become editable
        - [ ] Settings should allow for changing interactions (constraint-based)
        - [ ] OGLSceneFrame to be corrected
        - [ ] Scaling window should not change the scale of the scene view
        - [ ] Responsive font
- Discussion with partners like Anatoscope
    - Their technical feedback is always interesting to hear
    - Bringing our technical topics in order to benefit from their experience would be great: created dedicated flag "[expert discussion required](https://github.com/sofa-framework/sofa/labels/expert%20discussion%20required)" to identify topics
        - [Discussions](https://github.com/sofa-framework/sofa/discussions?discussions_q=label%3A%22expert+discussion+required%22)
        - [Issue / PR](https://github.com/sofa-framework/sofa/pulls?q=label%3A%22expert+discussion+required%22+)
- Incompatibility of the MeshVTKLoader with the VTK5+ file format
    - Find a way to benefit from an easy-to-use library making the coupling with VTK (including the VTK binary format)
- [[Core,Helper] Prevent to create objects from unloaded plugins](https://github.com/sofa-framework/sofa/pull/4722)
    - Explicit registering might solve this issue in a better way
    - PR can be merged but it adds complexity on the PluginManager
    - Fix failing tests due to the factorization
- [[ODESOlver] Fix RHS computation of the backward Euler implicit solver](https://github.com/sofa-framework/sofa/pull/4848)
    - This new computation formula should be expanded on visco-elastic cases to asses the proper assembly
    - Investigate further Rayleigh damping
    - Fix regression DistanceMultiMapping scene: examples/Component/Mapping/NonLinear/DistanceMultiMapping.scn


### SOFA PR review
- [#4722 [Core,Helper] Prevent to create objects from unloaded plugins](https://github.com/sofa-framework/sofa/pull/4722)
see above technical discussions
→ wip

### SOFAPYTHON3 PR review
- [#434 Add binding for GUI::centerWindow](https://github.com/sofa-framework/SofaPython3/pull/434)
wait for GLFW
→ ready
- [#432 [Bindings] Remove static SofaInitializer and call unload into each respective module](https://github.com/sofa-framework/SofaPython3/pull/432)
Would replace [#424](https://github.com/sofa-framework/SofaPython3/pull/424) and add clear cash function from this.
→ wait for Paul feedback
- [#431 Add functions to load plugins automatically](https://github.com/sofa-framework/SofaPython3/pull/431)
This raises the fact that runSofa loads by default the plugins. Else PR which adds a function to have this auto load in Python
→ ready
- [#426 Add new env.var to set a build configuration at runtime](https://github.com/sofa-framework/SofaPython3/pull/426)
→ ready
- [#425 Add cleanup to core and ensure that the cleanup happens in runSofa](https://github.com/sofa-framework/SofaPython3/pull/425)
Should be replaced by [#432](https://github.com/sofa-framework/SofaPython3/pull/432)
→ wait for Paul feedback
- [#424 Add two testing features](https://github.com/sofa-framework/SofaPython3/pull/424)
Add function to load a scene from a file. Suggestion made to rename
→ wait for author feedback then ready


### SOFAGLFW PR review
- [#118 Implement centerWindow()](https://github.com/sofa-framework/SofaGLFW/pull/118)
This function of BaseGUI is now available in SofaGLFW. Binding for SofaPython3 has been added.
→ keep to review

### SOFA PR merged within the week
- [#4866 [SofaCUDA] Apply rename of some Data](https://github.com/sofa-framework/sofa/pull/4866)
- [#4865 [Constraint.Projective] Fix internal data allocation](https://github.com/sofa-framework/sofa/pull/4865)
- [#4847 [Config] Add CMake option for memory sanitizer](https://github.com/sofa-framework/sofa/pull/4847)
- [#4846 [Core] Remove m_cId deprecation warning spam](https://github.com/sofa-framework/sofa/pull/4846)
- [#4860 [Helper] Fix deprecation warning for BackgroundSetting component](https://github.com/sofa-framework/sofa/pull/4860)
- [#4827 [All] VisualModel: implement NVI for init/updateVisual()](https://github.com/sofa-framework/sofa/pull/4827)
- [#4854 [Core] Fix string comparison in factory](https://github.com/sofa-framework/sofa/pull/4854)
- [#4849 [CMake] Change CMake version in preset](https://github.com/sofa-framework/sofa/pull/4849)
- [#4788 [Core] Proposition to reduce the number of alias declarations](https://github.com/sofa-framework/sofa/pull/4788)
- [#4838 [All] Reduce use of raw pointers](https://github.com/sofa-framework/sofa/pull/4838)
- [#4843 [Topology.Dynamic] Fix wrong deprecation](https://github.com/sofa-framework/sofa/pull/4843)
- [#4822 [Sofa.GL] OglModel: Deprecate/Remove isEnabled Data](https://github.com/sofa-framework/sofa/pull/4822)
- [#4801 [GUI.Component] ConstraintAttachBodyPerformer: Add RigidType support](https://github.com/sofa-framework/sofa/pull/4801)
- [#4835 [FEM.Elastic] Example of using structured binding](https://github.com/sofa-framework/sofa/pull/4835)
- [#4832 [FEM.Elastic] Hexa FEM inherits from BaseLinearElasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/4832)
- [#4814 [Core] Add RenamedData component for data symbol renaming](https://github.com/sofa-framework/sofa/pull/4814)

### SOFAPYTHON3 PR merged within the week
- [#423 Follow SOFA change for init/updatevisual](https://github.com/sofa-framework/SofaPython3/pull/423)
- [#430 Support for Debug DLLs](https://github.com/sofa-framework/SofaPython3/pull/430)

### BEAMADAPTER PR merged within the week
- [#155 [src] Update RodSection, WireRestShape and All BeamInterpolation to correctly redirect the getters to the Data](https://github.com/sofa-framework/BeamAdapter/pull/155)
- [#154 [src] Fix AdaptiveBeamMapping mapping at init with none deployed beam](https://github.com/sofa-framework/BeamAdapter/pull/154)

### DOC PR merged within the week
- [#137 [workflow] Add contributing from SOFA sources](https://github.com/sofa-framework/doc/pull/137)
- [#140 Navcase](https://github.com/sofa-framework/doc/pull/140)
- [#139 Change case](https://github.com/sofa-framework/doc/pull/139)
- [#125 Introduce page for SquareMapping](https://github.com/sofa-framework/doc/pull/125)
- [#126 Add categories to the generated doc](https://github.com/sofa-framework/doc/pull/126)

---

## 24/07/2024


### News
 - Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) in Lille next November are OPEN!
- The SOFA Physics engine for Unity asset has been published on the Unity Asset store ! Congrat to InfinyTech3D for this amaysing work ! Go check it out [here](https://assetstore.unity.com/packages/tools/physics/sofa-physics-engine-for-unity-270170) !!


### Technical discussions
- [#4828 [Helper] Added cleanup callback](https://github.com/sofa-framework/sofa/pull/4828) (SOFA) and [#425 Add cleanup to core and ensure that the cleanup happens in runSofa](https://github.com/sofa-framework/SofaPython3/pull/425) (SofaPython3)
Related also to the issue [#429](https://github.com/sofa-framework/SofaPython3/issues/429) on SofaPython3. Warning due to the missing cleanups appears in a python environment when SofaRuntime is not imported. Cleanup should be handled by the one importing the package (Sofa.Helper should do its own cleanup). 
We should document ourselves on the pybind mechanism: make sure we cleanup the proper ways

### SOFA PR review
- [#4838 [All] Reduce use of raw pointers](https://github.com/sofa-framework/sofa/pull/4838)
Use `std::make_unique` also `thread_local`. Curious to assess again with clang sanitizer
→ ready
- [#4835 [FEM.Elastic] Example of using structured binding](https://github.com/sofa-framework/sofa/pull/4835)
Nice modern way to write C++ with structured binding
→ ready
- [#4832 [FEM.Elastic] Hexa FEM inherits from BaseLinearElasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/4832)
→ ready
- [#4828 [Helper] Added cleanup callback](https://github.com/sofa-framework/sofa/pull/4828)
See above technical discussion
→ keep to review
- [#4827 [All] VisualModel: implement NVI for init/updateVisual()](https://github.com/sofa-framework/sofa/pull/4827)
Real nice cleaning of the visual API, now massive use of delegate functions (NVI pattner). Ease a lot the cleaning and readibility
→ ready
- [#4822 [Sofa.GL] OglModel: Deprecate/Remove isEnabled Data](https://github.com/sofa-framework/sofa/pull/4822)
→ ready
- [#4814 [Core] Add RenamedData component for data symbol renaming](https://github.com/sofa-framework/sofa/pull/4814)
This feature should be extended to all RENAMED data and `setParent` function should be replaced with `setOriginalData`. See issue [#4845](https://github.com/sofa-framework/sofa/issues/4845)
→ ready
- [#4813 [All] Remove SOFA_ENABLE_LEGACY_HEADERS usage](https://github.com/sofa-framework/sofa/pull/4813)
Remove SleepController and move SofaValidation under the sofa-framework organization
→ wip
- [#4801 [GUI.Component] ConstraintAttachBodyPerformer: Add RigidType support](https://github.com/sofa-framework/sofa/pull/4801)
Suggestion to keep the orientation where the picking took place does not work. This is related to the BilateralLagrangianConstraint API (see [issue #4834](https://github.com/sofa-framework/sofa/issues/4834)). Minor remark: Data is SOFA should always be public
→ ready
- [#4788 [Core] Proposition to reduce the number of alias declarations](https://github.com/sofa-framework/sofa/pull/4788)
Revert changes in TriangleFEMForcefield 
→ minor change then ready 
- [#4649 [Spring] Merging StiffSpringForceField and its parent](https://github.com/sofa-framework/sofa/pull/4649)
Two tests are failing, new review to do as well
→ wip


### SOFAPYTHON3 PR review
- [#425 Add cleanup to core and ensure that the cleanup happens in runSofa](https://github.com/sofa-framework/SofaPython3/pull/425)
See above technical discussion
→ keep to review


### BEAMADAPTER PR review
- [#155 [src] Update RodSection, WireRestShape and All BeamInterpolation to correctly redirect the getters to the Data](https://github.com/sofa-framework/BeamAdapter/pull/155)
→ ready
- [#154 [src] Fix AdaptiveBeamMapping mapping at init with none deployed beam](https://github.com/sofa-framework/BeamAdapter/pull/154)
→ ready


### DOC PR review
- [#137 Last improvement for the doc generation](https://github.com/sofa-framework/doc/pull/137)
- [#136 Massive cleaning of the documentation in prevision of the new documentation](https://github.com/sofa-framework/doc/pull/136)
- [#135 Suggest SOFA_ROOT env var when buidling a plugin](https://github.com/sofa-framework/doc/pull/135)
→ ALL these PRs go towards a new documentation, which will be released very soon this summer!!
- [#126 Add categories to the generated doc](https://github.com/sofa-framework/doc/pull/126)
→ ready


### SOFA PR merged within the week
- [#4841 [CMake] Add QGLViewer2 name in FindQGLViewer.cmake](https://github.com/sofa-framework/sofa/pull/4841)
- [#4824 [FEM.Elastic] Remove unused methods](https://github.com/sofa-framework/sofa/pull/4824)
- [#4823 [Projective] FixedProjectiveConstraint: Remove draw specializations and compute bbox](https://github.com/sofa-framework/sofa/pull/4823)
- [#4837 [Helper] Move string utils from Utils to StringUtils](https://github.com/sofa-framework/sofa/pull/4837)
- [#4820 [All] Reduce includes to helper/set.h](https://github.com/sofa-framework/sofa/pull/4820)
- [#4818 [Core] Test json dump on the main object factory](https://github.com/sofa-framework/sofa/pull/4818)
- [#4780 [FEM.Elastic] Fix small deformation in TriangleFEMForceField](https://github.com/sofa-framework/sofa/pull/4780)
- [#4805 [all] Clean some warnings](https://github.com/sofa-framework/sofa/pull/4805)
- [#4763 [Lagrangian.Model] Use base class Data instead of protected class member for constraint id](https://github.com/sofa-framework/sofa/pull/4763)

### SOFAPYTHON3 PR merged within the week
- [#422 Introduce binding to dump the object factory in json format](https://github.com/sofa-framework/SofaPython3/pull/422)
- [#421  [Slicer-SOFA integration] Add compatibility with GCC](https://github.com/sofa-framework/SofaPython3/pull/421)


### DOC PR merged within the week
- [#134 Make all url lowercase](https://github.com/sofa-framework/doc/pull/134)


---


## 17/07/2024

### News
 - The [Soft Robotic Summer School](https://www.sofa-framework.org/about/news/soft-robotics-summer-school-in-lille/) took place in Lille, it was a real success, congratulations to the Defrost Team and every one who helped making this possible!
 - Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) in Lille next November are OPEN!



### Technical discussions
- SofaGym : RL with BeamAdapter (warm restart)
    - member variables moved as Data
    - instead of exposing all variables as Data, a cleaner approach would be to make components serializable
    - test/regression should be done to confirm the warm restart state
- [#4813 [All] Remove SOFA_ENABLE_LEGACY_HEADERS usage](https://github.com/sofa-framework/sofa/pull/4813)
    - Karscher cleaning
    - Still some component to state on : 
        - **Gravity** : required if we want an API that separate the gravity and the root node, to move in MechanicalLoad
        - **SleepControler** : to check, might be interesting to bring it back
        - **SofaValidation** : to archive in external plugins
        - **SofaExporter** : to import components which have examples
        - **SofaMiscCollision** : should be fully removed
    - Check for SimpleAPI compatibility layer
- [#4801 [GUI.Component] ConstraintAttachBodyPerformer: Add RigidType support](https://github.com/sofa-framework/sofa/pull/4801) 
    - Many unused parameters in the method addContact(), the API should be updated (simplified) accordingly
    - Create an issue to rethink the API 



### SOFA PR review
- [#4828 [Helper] Added cleanup callback ](https://github.com/sofa-framework/sofa/pull/4828)
Involve Damien regarding the proposed cleanup mechanism to see if there might be some better way.
→ keep to review
- [#4820 [All] Reduce includes to helper/set.h](https://github.com/sofa-framework/sofa/pull/4820)
In helper/set, an operator string is defined in the namespace std.
→ ready
- [#4818 [Core] Test json dump on the main object factory](https://github.com/sofa-framework/sofa/pull/4818)
→ ready
- [#4814 [Core] Add RenamedData component for data symbol renaming](https://github.com/sofa-framework/sofa/pull/4814)
Remove inheritage from Data and use composition, encapsulate data. Then, recreate the data API.
→ wip
- [#4813 [All] Remove SOFA_ENABLE_LEGACY_HEADERS usage](https://github.com/sofa-framework/sofa/pull/4813)
See technical discussion above
→ wip
- [#4805 [all] Clean some warnings](https://github.com/sofa-framework/sofa/pull/4805)
→ ready
- [#4801 [GUI.Component] ConstraintAttachBodyPerformer: Add RigidType support](https://github.com/sofa-framework/sofa/pull/4801)
See technical discussion above. Work to do on the orientation of the constraint before merge
→ wip
- [#4788 [Core] Proposition to reduce the number of alias declarations](https://github.com/sofa-framework/sofa/pull/4788)
Keep alias (using traits) on components having only one template. For components with multiple templates, traits can be used directly. Revert changes in TriangleFEMForcefield
→ minor change then ready
- [#4780 [FEM.Elastic] Fix small deformation in TriangleFEMForceField](https://github.com/sofa-framework/sofa/pull/4780)
This part of this code is never tested. Small version of the TriangleFEMForceField is broken and should be updated soon (upcoming task)
→ ready
- [#4763 [Lagrangian.Model] Use base class Data instead of protected class member for constraint id](https://github.com/sofa-framework/sofa/pull/4763)
Might still need to apply it to other constraint components
→ ready
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
→ ready

### SOFAPYTHON3 PR review
- [#426 Add new env.var to set a build configuration at runtime](https://github.com/sofa-framework/SofaPython3/pull/426)
Updated pybind version makes the tests pass (2.12.0 instead of 2.11.2). Revert diff on workflow file.
A new environment variable is added to define the folder name into which looking for the SOFA dynamic libraries. 
New issue [#427](https://github.com/sofa-framework/SofaPython3/issues/427) to explain why this solution is not good and should be changed. 
→ ready
- [#425 Add cleanup to core and ensure that the cleanup happens in runSofa](https://github.com/sofa-framework/SofaPython3/pull/425)
Merge [#4828](https://github.com/sofa-framework/sofa/pull/4828) and move the output in the lambda function
→ ready
- [#423 Follow Sofa change for init/updatevisual](https://github.com/sofa-framework/SofaPython3/pull/423)
→ Wait for [#4827](https://github.com/sofa-framework/sofa/pull/4827)
- [#422 Introduce binding to dump the object factory in json format](https://github.com/sofa-framework/SofaPython3/pull/422)
→ ready
- [#421  [Slicer-SOFA integration] Add compatibility with GCC](https://github.com/sofa-framework/SofaPython3/pull/421)
→ ready
- [#414 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaPython3/pull/414)
→ wip

### BEAMADAPTER PR review
- [#152 [IRC] Add a Link for the mandatory FixedConstraint](https://github.com/sofa-framework/BeamAdapter/pull/152)
Remove auto instantiation and only output error and let it crash. Add the componentState flag anyway
→ wip

### SOFA PR merged within the week
- [#4831 [FEM.Elastic] Fix dynamic symbols](https://github.com/sofa-framework/sofa/pull/4831)
- [#4778 [FEM.Elastic] Start unification of tetra FF and division of tests](https://github.com/sofa-framework/sofa/pull/4778)
- [#4819 [Collision] Secure pointers dereferences](https://github.com/sofa-framework/sofa/pull/4819)
- [#4817 [Core] Deprecate typeName with parameter](https://github.com/sofa-framework/sofa/pull/4817)
- [#4816 [Core] Explicit type instead of calling function with side effect](https://github.com/sofa-framework/sofa/pull/4816)


### BEAMADAPTER PR merged within the week
- [#153 [scenes] Fix scene warnings in xml and python](https://github.com/sofa-framework/BeamAdapter/pull/153)
- [#151 WireRestShape: getBeamSection() must return a const ref in any case](https://github.com/sofa-framework/BeamAdapter/pull/151)


---


## 10/07/2024

❌ No meeting due to the [Soft Robotic Summer School](https://www.sofa-framework.org/about/news/soft-robotics-summer-school-in-lille/) in Lille!

---

## 03/07/2024
### News
 - Discover the new [release v24.06](https://www.sofa-framework.org/about/sofa-v24-06/)!
 - Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) in Lille next November are OPEN!
 - The [Soft Robotic Summer School](https://www.sofa-framework.org/about/news/soft-robotics-summer-school-in-lille/) is coming in two weeks in Lille!


### Technical discussions
- Caribou plugin status
    - updates from JNB to fix the compilation with the more recent versions of SOFA
    - several branches on Fenics (Ask Sidaty)
    - updating the plugin and possible merges with SOFA need to be rediscussed



### SOFA PR review
- [#4804 [SofaTest] Rename deprecated data](https://github.com/sofa-framework/sofa/pull/4804)
→ ready
- [#4802 [All] Remove compat layer for Intersection methods](https://github.com/sofa-framework/sofa/pull/4802)
→ ready
- [#4795 [All] Plugins: Deprecate entrypoint getModuleComponentList()](https://github.com/sofa-framework/sofa/pull/4795)
→ ready
- [#4788 [Core] Proposition to reduce the number of alias declarations](https://github.com/sofa-framework/sofa/pull/4788)
Defining this as private could not work because nothing prevents from using it elsewhere.
Example on Multi2Mapping is satisfactory (readibility improved, no public/private scopes) but when a single template is used, the verbosity is not satisfactory `using Real = Real_t<DataTypes>;`.
SReal is a generic declaration of types (simplify the codebase). To target a specific architecture, all what is needed is to modify this SReal definition. The SofaCUDA plugin prevents from the full usage of SReal.
→ to be further discussed
- [#4787 [Project] Start dev phase v24.12](https://github.com/sofa-framework/sofa/pull/4787)
Depends on #4802
→ ready
- [#4780 [FEM.Elastic] Fix small deformation in TriangleFEMForceField](https://github.com/sofa-framework/sofa/pull/4780)
→ keep to review (Erik)
- [[FEM.Elastic] Start unification of tetra FF and division of tests #4778](https://github.com/sofa-framework/sofa/pull/4778)
Fix conflicts then ready (it was ready just before)
→ wip
- [#4775 [Core] Dump ObjectFactory in json](https://github.com/sofa-framework/sofa/pull/4775)
Destination type for links has been added. An executable or a Python binding could be generated from this to automatically dump the file.
→ ready
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
The PR is now ready but it will have a **massive impact on all the code base**. We suggest to merge it but silently (remove temporarily all the warnings: compilation-time and runtime). Another PR will start the cleaning within SOFA and its official plugins.
→ keep to review


### SOFA PR merged within the week
- [#4786 [Core] Factorize two variables with the same meaning (constraint id)](https://github.com/sofa-framework/sofa/pull/4786)
- [#4771 [Component] Rename Data](https://github.com/sofa-framework/sofa/pull/4771)
- [#4797 [GUI] Fix typo in comments](https://github.com/sofa-framework/sofa/pull/4797)
- [#4781 [FEM.Elastic] Add test of TriangleFEMForceField](https://github.com/sofa-framework/sofa/pull/4781)
- [#4793 [GUI] initialize pointer to nullptr to avoid crash](https://github.com/sofa-framework/sofa/pull/4793)
- [#4777 [Mapping.NonLinear] Cleaning of DistanceMapping ](https://github.com/sofa-framework/sofa/pull/4777)
- [#4792 [Simulation.Core] Fix assert due to #4776](https://github.com/sofa-framework/sofa/pull/4792)

### DOC PR merged within the week
- [#129 Add action triggering the doc generation](https://github.com/sofa-framework/doc/pull/129)
- [#128 Update doc.yml](https://github.com/sofa-framework/doc/pull/128)
- [#123 Move mapping from SOFA/Component to its plugin directory](https://github.com/sofa-framework/doc/pull/123)
- [#122 Update README](https://github.com/sofa-framework/doc/pull/122)

---

# 26/06/2024
### News
 - Discover the new [release v24.06](https://www.sofa-framework.org/about/sofa-v24-06/)!
 - Registrations for the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) in Lille next November are OPEN!
 - The [Soft Robotic Summer School](https://www.sofa-framework.org/about/news/soft-robotics-summer-school-in-lille/) is coming in two weeks in Lille!


### Technical discussions
- Failing tests on the CI: https://ci.inria.fr/sofa-ci-dev/job/sofa-framework/job/PR-4788/CI_CONFIG=ubuntu_gcc,CI_PLUGINS=options,CI_TYPE=release/2/testReport/
→ Update pybind version for all python version in builders


### SOFA PR review
- [#4793 [GUI] initialize pointer to nullptr to avoid crash](https://github.com/sofa-framework/sofa/pull/4793)
→ ready
- [#4788 [Core] Proposition to reduce the number of alias declarations](https://github.com/sofa-framework/sofa/pull/4788)
This is a proposal. The use of aliases in the public scope of the class is not desirable. The use of macro is not desirable either. The traits mechanism seems good and is the one selected. A new use case with the traits will be proposed + an example where the aliases are defined through the traits. The goal is then to apply that to the whole core. 
→ keep to review
- [#4787 [Project] Start dev phase v24.12](https://github.com/sofa-framework/sofa/pull/4787)
Fix collision uses
→ back to wip
- [#4786 [Core] Factorize two variables with the same meaning (constraint id)](https://github.com/sofa-framework/sofa/pull/4786)
Integrate awesome suggestion by Fred then ready
→ ready
- [#4781 [FEM.Elastic] Add test of TriangleFEMForceField](https://github.com/sofa-framework/sofa/pull/4781)
Test made with the "large" elastic formulation. Add testing on ForceFields (on various parameters), the [roadmap](https://www.sofa-framework.org/consortium/roadmap/) has been updated accordingly
→ ready
- [#4780 [FEM.Elastic] Fix small deformation in TriangleFEMForceField](https://github.com/sofa-framework/sofa/pull/4780)
Erik will investigate the reason why the "small" elastic formulation crashes. Add a const attribute to remove all the `getValue()`
→ keep to review
- [#4778 [FEM.Elastic] Start unification of tetra FF and division of tests](https://github.com/sofa-framework/sofa/pull/4778)
→ ready
- [#4777 [Mapping.NonLinear] Cleaning of DistanceMapping ](https://github.com/sofa-framework/sofa/pull/4777)
→ ready
- [#4775 [Core] Dump ObjectFactory in json](https://github.com/sofa-framework/sofa/pull/4775)
Minor remark: in a test, the typename field of a Class which is not portable (use of type_id). Add the type which is targeted by Links.
In a later PR, we could introduce a field "status" for data when they are either undefined, input or output (see STC#17 [discussions on update of components](https://docs.google.com/document/d/1Uxw7tJmye3KNVNsDlRpKwVhccFvKuCKq5m-3SVi3hUI/edit?usp=sharing)).
→ to review
- [#4771 [Component] Rename Data](https://github.com/sofa-framework/sofa/pull/4771)
Wait for last Paul's review then ready
→ ready
- [#4766 [All] Introduce cmake unified configurations](https://github.com/sofa-framework/sofa/pull/4766)
Use presets in new PR (essentially update them)
→ close
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
Renaming loadPlugin() into registerPlugin(). Last review then ready before applying this change to all SOFA
→ back to wip


### SOFAPYTHON3 PR review
- [#409 Add way to deactivate gui bindings](https://github.com/sofa-framework/SofaPython3/pull/409)
Change the Cmake option comment 
→ then ready

### BEAMADAPTER PR review
- [#151 WireRestShape: getBeamSection() must return a const ref in any case](https://github.com/sofa-framework/BeamAdapter/pull/151)
Make sure default values are zeros
→ then ready

### SOFAGLFW PR review
- [#115 [ImGUI] Add PIC property when on Fedora](https://github.com/sofa-framework/SofaGLFW/pull/115)
→ ready

### SOFA PR merged within the week
- [#4792 [Simulation.Core] Fix assert due to #4776](https://github.com/sofa-framework/sofa/pull/4792)
- [#4784 [Core] Introduce category for LinearSystem](https://github.com/sofa-framework/sofa/pull/4784)
- [#4785 [SofaAssump] Fix shadow variable in SceneColladaLoader](https://github.com/sofa-framework/sofa/pull/4785)
- [#4776 [Core] Deprecate Compliant API in force fields](https://github.com/sofa-framework/sofa/pull/4776)
- [#4779 [FEM.Elastic] Remove addKToMatrix override as it is duplicated from base class](https://github.com/sofa-framework/sofa/pull/4779)

### DOC PR merged within the week
- [#121 attempt to update doc page setup](https://github.com/sofa-framework/doc/pull/121)
- [#111 various fixes](https://github.com/sofa-framework/doc/pull/111)
- [#120 Add discreet link to sofa website](https://github.com/sofa-framework/doc/pull/120)
- [#119 Add details](https://github.com/sofa-framework/doc/pull/119)

### SOFAGLFW PR merged within the week
- [#111 [SofaImGui] Fix window positioning and state persistence issues](https://github.com/sofa-framework/SofaGLFW/pull/111)

---


# 19/06/2024
### News
 - The [Soft Robotic Summer School](https://www.sofa-framework.org/about/news/soft-robotics-summer-school-in-lille/) is coming in two weeks! See you on 8-12 July in Lille (France)
 - The [STC took place last week in Strasbourg]() ! Thank you to all the attendants ! A closing mail containing all the defined roadmaps and pictures of the event is on its way, stay updated !
 - It will soon time to register to the [SOFA Week 2024](https://www.sofa-framework.org/sofa-events/sofa-week/) in Lille next November

### Technical discussions
- [#4766 [All] Intoduce cmake unified configurations](https://github.com/sofa-framework/sofa/pull/4766)
    - Make converge all plugin configurations (build, release, conda, website)
    - Presets would be preferred
    - Name of configurations could be made more clear: e.g. does `FULL` include all possible plugins or only the consortium-supported ones?
    - Plan various levels of plugins: tested, supported, maintained

### SOFA PR review
- [#4778 [FEM.Elastic] Start unification of tetra FF and division of tests](https://github.com/sofa-framework/sofa/pull/4778)
Freshly open PR targeting unit tests (also on Triangle)! Common inheritance, in parent class a scalar Poisson ratio and a Young's modulus vector. Ready for review. Subsequently, create a class similar to TriangleFEMUtils, create callback on data.
→ keep to review
- [#4777 [Mapping.NonLinear] Cleaning of DistanceMapping ](https://github.com/sofa-framework/sofa/pull/4777)
Wait for #4776 the restart CI (MacOS) and then merge
→ keep to review
- [#4776 [Core] Deprecate Compliant API in force fields](https://github.com/sofa-framework/sofa/pull/4776)
→ ready
- [#4775 [Core] Dump ObjectFactory in json](https://github.com/sofa-framework/sofa/pull/4775)
Issue with the target (module in which the component is defined) and empty entry due to the absence of template. Overloading of the `int()` operator could conflict with #4429 but mechanism should be close anyway. TODO: waiting for Damien's feedback. Adding the parent class and the category
→ keep to review
- [#4771 [Component] Rename Data](https://github.com/sofa-framework/sofa/pull/4771)
Test failing. Review to be done shortly since it's a large PR. Dates of deprecation should be updated as well (next release is v24.12).
→ wip
- [#4766 [All] Introduce cmake unified configurations](https://github.com/sofa-framework/sofa/pull/4766)
See technical discussions. Use presets else approved by dev community.
→ wip
- [#4763 [Lagrangian.Model] Use base class Data instead of protected class member for constraint id](https://github.com/sofa-framework/sofa/pull/4763)
Proposal: the variable `m_constraintIndex` is set when `buildConstraintMatrix()` is called in the parent class PairInteractionConstraint. TODO: possibly rename with `d_`, make sure that to fix all uses of m_constraintIndex (in BaseConstraintSet, a `m_cid` seems to be used, to be investigated)
→ wip
- [#4747 [Topology.Container.Dynamic] Add class TriangleSubdividers to store methods to subdivide a triangle in differents configurations](https://github.com/sofa-framework/sofa/pull/4747)
→ back to wip
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
Further to STC#17 discussions, this PR got reopened. It should be ready, registration has been moved : each module registers itself. Fred is currently working on renaming `loadPlugin()` into `registerPlugin()`. Last review then ready before applying this change to all SOFA.
→ keep to review


### BEAMADAPTER PR review
- [#150 Fix typos](https://github.com/sofa-framework/BeamAdapter/pull/150)
→ ready and merged

### SOFAPYTHON3 PR merged within the week
- [#420 add method to check if node has ode solver](https://github.com/sofa-framework/SofaPython3/pull/420)


---
# 12/06/2024

❌ No meeting due to the [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/)!

---

# 05/06/2024

### News
- Check out and register to our upcoming events!
    - [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France)
    - [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France)
- The SOFA America Workshop (SAW) was a success !! Thank you to all the presenters for their amazing work, and all the attendees for their presence ! 


### Technical discussions
- Don't forget to freeze a v24.06 branch on your plugin as the next release is on its way. 
- Discussion on the new SOFA Doc
    - Existing doc is merged with generated one : might need to clean the existing one by removing info that are generated
    - xml/python example are displayed when they exist. The python translation might need some improvement
    - The merged doc is pushed on a branch and can directly be used on the website
    - Need to correct example names for some components that have been renamed (constraints)
- SofaPython3 auto completion
    - Also need introspection in factory to generate documentation. Those needs are the same as the one of the doc generator: common ground required to export those data from the factory (into json ?)
    - Difference in type of completion : static (without execution) and dynamic (with the component existing). 
    - Need `.pyi` file describing the methods and signature of each binfdings : generated automatically using python tools. 
    - Problem with SOFA bindings: to simplify sometimes we state that the returning type is `object` but this gives no real informaiton. Might need to review cpp binding signaturee to be more specific. 
    - Last part would be to be able to find all the attribute of the object by changing the addObject signature and passing the type instead of the string. But this requires the automatic generation of the description.
    - Following STC dicsussion on what features we want. 

### SOFA PR review
- [#4763 [Lagrangian.Model] Use base class Data instead of protected class member for constraint id](https://github.com/sofa-framework/sofa/pull/4763)
Remove overriden mechanism of saving the constraint ID. Use the base constraint attribute instead. Maybe fix all the other constraint in this PR or do another one ? 
→ wip
- [#4751 [all] Update data comments](https://github.com/sofa-framework/sofa/pull/4751)
→ ready
- [#4750 [Spring] Add fixed weak constraint and examples](https://github.com/sofa-framework/sofa/pull/4750)
→ wip
- [#4747 [Topology.Container.Dynamic] Add class TriangleSubdividers to store methods to subdivide a triangle in differents configurations](https://github.com/sofa-framework/sofa/pull/4747)
Need for the review of all devs. Maybe put the base geometric methods in a more generic lib to ease the use. 
→ keep to review
- [#4746 [Topology.Container] Various clean in TriangleSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4746)
→ ready
- [#4743 [MechanicalLoad] Update TrianglePressureForceField to remove plan selection and add callback on Data pressure and triangleList](https://github.com/sofa-framework/sofa/pull/4743)
Regression test failing
→ wip

### SOFAPYTHON3 PR review
- [#416 Update python version to 3.10 in doc](https://github.com/sofa-framework/SofaPython3/pull/416)
Add automatic doc generation on github action for SofaPython3. Complete PR on Doc https://github.com/sofa-framework/SofaPython3/pull/352.
→ ready
- [#415 [Core] bindings for topology functions](https://github.com/sofa-framework/SofaPython3/pull/415)
Rerun MacOS action
→ then ready

### DOC PR review
- [#118 Update build instructions](https://github.com/sofa-framework/doc/pull/118)
→ ready
- [#116 add empty lines and 4 spaces indentation](https://github.com/sofa-framework/doc/pull/116)
Can we add specification on the factory description do enable for instance the use of markdown in the description. Enable to display markdown in ImGUI ? Question on having a description string in the cpp file or external file (STC) ? 
→ ready
- [#115 Move files according to code structure](https://github.com/sofa-framework/doc/pull/115)
→ ready

### SOFAGLFW PR review

- [#116 [SofaGLFWBaseGUI] Handle Keyboard events](https://github.com/sofa-framework/SofaGLFW/pull/116)
Handle keyboard events. Remove the need of pressing `ctrl` to have something that is more logical sending the event only to the active part (gui/rendering/widget). Might be good to take inspiration from existing software. Need to invatigate for better UX strategy (only send event when on play ?).
→ wip
- [#115 [ImGUI] Add PIC property when on Fedora](https://github.com/sofa-framework/SofaGLFW/pull/115)
Remove OS filtering to fix it to all OS. Verify in SOFA if it is already set globaly. Test on compilation, might actually be nfd that needs to be compiled as PIC. 
→ wip
- [#111 [SofaImGui] Fix window positioning and state persistence issues](https://github.com/sofa-framework/SofaGLFW/pull/111)
Enable to have the same window state after closing/repopening the windows. Still need to fix the destructo call to make it work.
→ keep to review

### SOFA PR merged within the week
- [#4764 [examples] Rename FixedConstraint example](https://github.com/sofa-framework/sofa/pull/4764)
- [#4749 [tools] Add new dependency to fix in MacOS post-install-fixup](https://github.com/sofa-framework/sofa/pull/4749)
- [#4755 [all] Rename  depreciation macros in config.h.in for unique module id…](https://github.com/sofa-framework/sofa/pull/4755)
- [#4687 [examples] Use MeshMatrixMass in hyperelastic examples](https://github.com/sofa-framework/sofa/pull/4687)
- [#4738 [Core] Add topology subset indices test](https://github.com/sofa-framework/sofa/pull/4738)

### SOFAGLFW PR merged within the week
- [#114 Explicit call to destructor as expected by BaseGUI design](https://github.com/sofa-framework/SofaGLFW/pull/114)

### BEAMADAPTER PR merged within the week
- [#149 [src] Use BaseBeamInterpolation in BeamMapping](https://github.com/sofa-framework/BeamAdapter/pull/149)

---

# 22/05/2024

### News
- Check out and register to our upcoming events!
    - [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France)
    - [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France)
- Freeze of v24.06 branch **this week**
- No meeting next week  (preparation of the above mentioned SAW :point_up:)

### Technical discussions
- Review of the [STC program](https://www.sofa-framework.org/stc17/program)
- Let's prepare the STC technical discussions (e.g. preliminary discussions about the documentation, design of prefabs etc.)
- [#4748 [tools] Factorize and clean plugin list filtering](https://github.com/sofa-framework/sofa/pull/4748)
    - Add SofaPython3 ?
    - Keep Sofa.Metis, Multithreading
    - Create an issue to remove autoload or only autoload the core plugins
    


### SOFA PR review
- [#4751 [all] Update data comments](https://github.com/sofa-framework/sofa/pull/4751)
Small compilation error got fixed. Review should be done else ready
→ keep to review
- [#4750 [Spring] Add fixed weak constraint and examples](https://github.com/sofa-framework/sofa/pull/4750)
Add tests and modify the object description. Try to factorize as much as possible the code of spring models -> create an issue.
→ wip
- [#4749 [tools] Add new dependency to fix in MacOS post-install-fixup](https://github.com/sofa-framework/sofa/pull/4749)
Investigate whether the broken symbolic link can be fixed (libzstd.1.5.6.dylib) else the tiff format could be unsupported.
→ keep to review
- [#4748 [tools] Factorize and clean plugin list filtering](https://github.com/sofa-framework/sofa/pull/4748)
→ see technical discussion
- [#4747 [Topology.Container.Dynamic] Add class TriangleSubdividers to store methods to subdivide a triangle in differents configurations](https://github.com/sofa-framework/sofa/pull/4747)
Adds new method that will replace the current methods in the TriangleTopology modifier. Need to review the PR as it is enriched. Open to discussion on how the object are istributed in therm of files etc... 
→ wip
- [#4746 [Topology.Container] Various clean in TriangleSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4746)
PR not compiling and comments
→ wip
- [#4745 [PlayBack] Update playback scenes to write/read and compare a beam under gravity motion](https://github.com/sofa-framework/sofa/pull/4745)
→ ready
- [#4743 [MechanicalLoad] Update TrianglePressureForceField to remove plan selection and add callback on Data pressure and triangleList](https://github.com/sofa-framework/sofa/pull/4743)
Feature of selection of triangle (using plan and a distance) should not be within TrianglePressureForceField. Unit test failing and regression test to be fixed.
→ keep to review
- [#4738 [Core] Add topology subset indices test](https://github.com/sofa-framework/sofa/pull/4738)
Along the refactoring of springs, it has been noticed that subset of indices does not support the case where it contains several times the same indices (case where several springs are attached to one same point). Fix this before v24.06
→ keep to review
- [#4732 [tests] Fix and test value type string of topology primitives](https://github.com/sofa-framework/sofa/pull/4732)
→ ready
- [#4628 [ODESolver] Explicit link to linear solver](https://github.com/sofa-framework/sofa/pull/4628)
Test are rising an issue in MOR. To be fixed before merge.
→ keep to review


### DOC PR review
- [#114 Introduce a single example of an automatically generated documentation of a component](https://github.com/sofa-framework/doc/pull/114)
Merge this PR to check how does such a page looks like on the website. Possibly revert it later.
→ ready
- [#113 Categories are not plural](https://github.com/sofa-framework/doc/pull/113)
→ ready

### BEAMADAPTER PR review
- [#147 [Interpolation] Add BaseBeamInterpolation class to gather all methods linked to interpolation](https://github.com/sofa-framework/BeamAdapter/pull/147)
Check error on unit tests
→ then ready

### SOFA PR merged within the week
- [#4744 [PlayBack] Add option to set period in the WriteStateCreator visitor](https://github.com/sofa-framework/sofa/pull/4744)
- [#4742 [Analyze] Fix typos](https://github.com/sofa-framework/sofa/pull/4742)
- [#4741 [image_gui] Fix module name](https://github.com/sofa-framework/sofa/pull/4741)
- [#4740 [MultiThreading] Fix module name in BeamLinearMapping_mt](https://github.com/sofa-framework/sofa/pull/4740)
- [#4725 [Core] Warn when module name is empty](https://github.com/sofa-framework/sofa/pull/4725)
- [#4719 [image_gui] Make it a cleaner SOFA module](https://github.com/sofa-framework/sofa/pull/4719)

### SOFAGLFW PR merged within the week
- [#109 [SofaImGui] Refactor Windows menu bar methods](https://github.com/sofa-framework/SofaGLFW/pull/109)
- [#110 Fix forcing OpenGL2 when using macOS](https://github.com/sofa-framework/SofaGLFW/pull/110)

---

# 14/05/2024

### News
- Check out and register to our upcoming events!
    - [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France)
    - [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France)
- Next SOFA-dev meetings back on Wednesdays (next meeting: 22/05)


### Technical discussions
- Freeze of v24.06 branch next week
    - Finish refactoring on modules (related to the doc generation) 
    - Use milestone
- Share your interest among the [discussion topics](https://docs.google.com/spreadsheets/d/1o-qW1u_mLh15BRWg-_qQayadk90JlwoH5lDddSdUaLc/edit?usp=sharing)
    - Maybe not all subject need to be assessed during the STC (e.g. Newton Raphson)
    - Scene header : global solvers might need some rethinking to ease the integration of a NewtonRaphson


### SOFA PR review
- [#4732 [tests] Add tests on value type string](https://github.com/sofa-framework/sofa/pull/4732)
Required for ImGUI Widget factory. Three solutions : 1) Create a `topology::Point` as a vector of index of size 1 to generalize, 2) add a specialization for Point to only store one Index or 3) accept that this doesn't make sens and skip it. 
→ wip
- [#4725 [Core] Warn when module name is empty](https://github.com/sofa-framework/sofa/pull/4725)
Launch scene and regression test. Might need to fix the modules of internal plugins in this PR if there is only a few, to provide an example on how to do it. 
→ keep to review
- [#4724 [tests] Adapt code to any Eigen version](https://github.com/sofa-framework/sofa/pull/4724)
More info from Hugo required : new full build ? + Add milestone
→ keep to review
- [#4722 [Core,Helper] Prevent to create objects from unloaded plugins](https://github.com/sofa-framework/sofa/pull/4722)
Explicit registering might solve this issue in a better way. Or a "failsafe" mechanism (such as the one imagines for the macos libSofaPython3 solution). Discussed it again at the STC for the best solution. 
→ postponed
- [#4719 [image_gui] Make it a cleaner SOFA module](https://github.com/sofa-framework/sofa/pull/4719)
Looking at the parameters used in the macro, the include used in the sources is passing through another target include interface. A good solution would be to move all the files inside a sub folder and include this subfolder. 
→ wip
- [#4628 [ODESolver] Explicit link to linear solver](https://github.com/sofa-framework/sofa/pull/4628)
Still need the depreciation layer.
→ keep to review

### BEAMADAPTER PR review
- [#147 [Interpolation] Add BaseBeamInterpolation class to gather all methods linked to interpolation](https://github.com/sofa-framework/BeamAdapter/pull/147)
Add a virtualization layer to factorize internal data used by bot the BeamInterpolation component and the WireInterpolation. More pr with examples will come in the future. Wait for tests results and need to be checked by the reviewer. 
→ keep to review
- [#134 Geometric stiffness in BeamLengthMapping](https://github.com/sofa-framework/BeamAdapter/pull/134)
Marked as 'Do not merge' because we don't have an usage example. Still need to validtae the use of geometric stiffness.
→ wip


### SOFA PR merged within the week
- [#4726 [image,Mapping.NonLinear] Properly includes config.h before ObjectFactory.h](https://github.com/sofa-framework/sofa/pull/4726)
- [#4686 [CMake] Start finding Qt6 then Qt5](https://github.com/sofa-framework/sofa/pull/4686)
- [#4682 [Setting] Rename Data](https://github.com/sofa-framework/sofa/pull/4682)
- [#4679 [IO] Rename Data](https://github.com/sofa-framework/sofa/pull/4679)
- [#4676 [Collision.Geometry+Response] Rename Data](https://github.com/sofa-framework/sofa/pull/4676)
- [#4715 [AnimationLoop] Remove duplicated Constraint Visitors ](https://github.com/sofa-framework/sofa/pull/4715)
- [#4720 [image] Fix module name](https://github.com/sofa-framework/sofa/pull/4720)
- [#4714 [SofaCUDA] extern template instantiations](https://github.com/sofa-framework/sofa/pull/4714)
- [#4681 [Playback] Rename Data](https://github.com/sofa-framework/sofa/pull/4681)
- [#4680 [ODESolver] Rename Data](https://github.com/sofa-framework/sofa/pull/4680)
- [#4646 [Constraint.Lagrangian] Add fixed lagrangian constraint](https://github.com/sofa-framework/sofa/pull/4646)
- [#4651 [FEM.HyperElastic] Convert string Data to OptionsGroup](https://github.com/sofa-framework/sofa/pull/4651)

### SOFAPYTHON3 PR merged within the week
- [#411 Replace deprecated imp by importlib](https://github.com/sofa-framework/SofaPython3/pull/411)

### BEAMADAPTER PR merged within the week
- [#124 Example: apply SOFA's fix on TopologicalMapping](https://github.com/sofa-framework/BeamAdapter/pull/124)
- [#148 Fix empty module name](https://github.com/sofa-framework/BeamAdapter/pull/148)
- [#146 Remove old deprecation](https://github.com/sofa-framework/BeamAdapter/pull/146)
- [#145 Fix crash if pointer is null](https://github.com/sofa-framework/BeamAdapter/pull/145)

### DOC PR merged within the week
- [#112 Qt6 for Windows](https://github.com/sofa-framework/doc/pull/112)

---

# 07/05/2024

### News
- Check out and register to our upcoming events!
    - [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France)
    - [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France)
- Pre-STC#17 discussions took place with roadmap leaders and consortium members
- Next SOFA-dev meeting **next Tuesday the 14th of May at 10 a.m.!**


### Technical discussions
- Post-install scripts : why modifying the `plugin_list.conf`? 
Paul will refactor this removed plugin list and think of removing it completely.
- Python bindings : Slicer community identified problems of IDE/interpreter auto-completion.
The Slicer team proposed to show their fox for this same problem on their bindings. Before organizing a meeting, ask Damien about current auto-completion ability of vanilla interpreter on the current python3 bindings. 
- [Add Qt Wayland plugin installation instructions #109](https://github.com/sofa-framework/doc/pull/109/files)
Proposes new instruction for qt installation when using wayland. Instead of adding a troubleshoot section, add an item in the installation doc with "if using wayland, then..."
-  [[Sofa.Http] Introduction of a latest release checker #4702](https://github.com/sofa-framework/sofa/pull/4702)
OpenSSL is too much of a dependency for such not important. It might be better to make a request on a http adress instead to avoid this dependency. Talk with Fred. 
- Small discussion on paper [Chen, Anka He, *et al.* **Vertex Block Descent.** ACM Transactions on Graphics (2024)](https://arxiv.org/pdf/2403.06321)
Results are interesting on either performance or stability. 
Use an energy formulation with an Euler integration scheme at the dof level which increases parallelism and stability. It would be worth at looking more in details. Lib used for collision detection : [Embree](https://github.com/embree/embree/) which could also be interesting to dig in. Based on SYCL to have a cross-platform 
- Using the [WriterSide](https://www.jetbrains.com/writerside/) tool, Alex presented a way to generate markdown pages for all SOFA components (see https://alxbilger.github.io/SofaDocGenerator). This could be used in the SOFA GUI to guide users regarding Data etc. We could also envisage to merge such a code-based doc with the user documentation.

### SOFA PR review
- [#4715 [AnimationLoop] Remove duplicated Constraint Visitors ](https://github.com/sofa-framework/sofa/pull/4715)
Fwd declaration with using in header to fasten compilation, includes in the cpp.
→ ready
- [#4714 [SofaCUDA] extern template instantiations](https://github.com/sofa-framework/sofa/pull/4714)
Create an issue to solve problem on SOFA_TARGET generation
→ ready
- [#4702 [Sofa.Http] Introduction of a latest release checker](https://github.com/sofa-framework/sofa/pull/4702)
See above technical discussion
→ wip
- [#4687 [examples] Use MeshMatrixMass in hyperelastic examples](https://github.com/sofa-framework/sofa/pull/4687)
→ wip
- [#4686 [CMake] Start finding Qt6 then Qt5](https://github.com/sofa-framework/sofa/pull/4686)
→ ready
- [#4684 [Visual] Rename Data](https://github.com/sofa-framework/sofa/pull/4684)
Lots of scene test crashing
→ wip
- [#4682 [Setting] Rename Data](https://github.com/sofa-framework/sofa/pull/4682)
Wait for CI
→ keep to review 
- [#4681 [Playback] Rename Data](https://github.com/sofa-framework/sofa/pull/4681)
→ ready
- [#4680 [ODESolver] Rename Data](https://github.com/sofa-framework/sofa/pull/4680)
→ ready
- [#4679 [IO] Rename Data](https://github.com/sofa-framework/sofa/pull/4679)
Still need some review
→ keep to review
- [#4676 [Collision.Geometry+Response] Rename Data](https://github.com/sofa-framework/sofa/pull/4676)
Still need some review
→ keep to review
- [#4673 [Modeler] : WIP : Compatible Modeler project with last version](https://github.com/sofa-framework/sofa/pull/4673)
Work attempting to revive the Modeler but this based on a very old version of SOFA. The PR should be restarted from a fresh master version and changes should be only focusing on Modeler. As an information, an implementation of a new Modeler are being prepared. To be cleaned (remove reverted changes from master commits) or closed.
→ wip
- [#4651 [FEM.HyperElastic] Convert string Data to OptionsGroup](https://github.com/sofa-framework/sofa/pull/4651)
wait for CI 
→ then ready
- [#4648 [GUI.Qt] Notice user a new version is available](https://github.com/sofa-framework/sofa/pull/4648)
See technical discussions, this PR can be closed
→ closed
- [#4646 [Constraint.Lagrangian] Add fixed lagrangian constraint](https://github.com/sofa-framework/sofa/pull/4646)
→ ready
- [#4163 [all] Deprecates the hard coded interactions in components](https://github.com/sofa-framework/sofa/pull/4163)
→ wip



### SOFA PR merged within the week
- [#4675 [Collision.Detection.Intersection] Rename Data](https://github.com/sofa-framework/sofa/pull/4675)
- [#4674 [Collision.Detection.Algorithm] Rename Data](https://github.com/sofa-framework/sofa/pull/4674)
- [#4721 [SensableEmulation] Fix module name](https://github.com/sofa-framework/sofa/pull/4721)
- [#4711 [Engine.Analyze] Fix initialization of distance type](https://github.com/sofa-framework/sofa/pull/4711)
- [#4698 [all] Remove some warnings](https://github.com/sofa-framework/sofa/pull/4698)
- [#4710 [Contact] Fix crash if collision models are not provided](https://github.com/sofa-framework/sofa/pull/4710)
- [#4709 [CollisionOBBCapsule] Fix duplicated registration in the factory](https://github.com/sofa-framework/sofa/pull/4709)
- [#4712 [SceneUtility] Initialize pointer to nullptr](https://github.com/sofa-framework/sofa/pull/4712)
- [#4708 [examples] Remove examples using DefaultCollisionGroupManager](https://github.com/sofa-framework/sofa/pull/4708)
- [#4707 [examples] Run PluginFinder on examples](https://github.com/sofa-framework/sofa/pull/4707)
- [#4678 [Controller+Engine] Rename Data](https://github.com/sofa-framework/sofa/pull/4678)
- [#4650 [GUI.Qt] Add clickable link to online documentation](https://github.com/sofa-framework/sofa/pull/4650)
- [#4625 [LinearSystem] Cache mapped mass matrix](https://github.com/sofa-framework/sofa/pull/4625)

---

# 30/04/2024

### News
- Check out and register to our upcoming events!
    - [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France)
    - [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France)
- Pre-STC#17 discussions took place with roadmap leaders and consortium members
- Next SOFA-Dev meeting on **next Tuesday the 7th of may at 10 a.m. !**


### Technical discussions
- Update Qt6 on the Continuous Integration (further to [#4686](https://github.com/sofa-framework/sofa/pull/4686))
- Alex worked with [Writerside](https://www.jetbrains.com/writerside/), a documentation-focused IDE. Here is an example for SOFA: https://alxbilger.github.io/sofaWriterside/. Unit test failing. Might be a good tool to track errors, and construct the doc locally. 

### SOFA PR review
- [#4684 [Visual] Rename Data](https://github.com/sofa-framework/sofa/pull/4684)
Forwarding of default constructor has been added in topologicalData. It could be removed to keep only a regular Data which has the new data as parent.
→ keep to review
- [#4678 [Controller+Engine] Rename Data](https://github.com/sofa-framework/sofa/pull/4678)
→ ready
- [#4674 [Collision.Detection.Algorithm] Rename Data](https://github.com/sofa-framework/sofa/pull/4674)
Missing compatibility layer to deprecate the dDraw data
→ keep to review
- [#4651 [FEM.HyperElastic] Convert string Data to OptionsGroup](https://github.com/sofa-framework/sofa/pull/4651)
Wait for tests to re-run, wait for ci-depends-on 
→ then ready
- [#4650 [GUI.Qt] Add clickable link to online documentation](https://github.com/sofa-framework/sofa/pull/4650)
This would work if the associated PR on the documentation is merged: [#108](https://github.com/sofa-framework/doc/pull/108)
→ ready
- [#4649 [Spring] Merging StiffSpringForceField and its parent](https://github.com/sofa-framework/sofa/pull/4649)
Test CUDA compilation
→ keep to review then ready
- [#4648 [GUI.Qt] Notice user a new version is available](https://github.com/sofa-framework/sofa/pull/4648)
Review of existing libraries is ongoing. Question about the ability to dev a server with curl to replace the QWebBrowser. 
→ keep draft
- [#4646 [Constraint.Lagrangian] Add fixed lagrangian constraint](https://github.com/sofa-framework/sofa/pull/4646)
Implement Vec specialization.
→ wip
- [#4625 [LinearSystem] Cache mapped mass matrix](https://github.com/sofa-framework/sofa/pull/4625)
→ ready
- [#4163 [all] Deprecates the hard coded interactions in components](https://github.com/sofa-framework/sofa/pull/4163)
→ keep to review
- [#3368 [Topology] Add function in BaseMeshTopology to compute all topology containers](https://github.com/sofa-framework/sofa/pull/3368)
Problem with SoftRobots mesh not properly structured because this PR increase the topological constraints on the meshes. All level of element should be consistant even when only the tetra are used. GMesh generated mesh file register only the surface triangles in the file which is inconsistent with all the tetrahedral elements. 
Erik will test if the example scene work with dynamic topo that recompute the lesser elements. 
→ to be discussed at STC#17

### PR merged within the week
- [#4695 [Guidelines] Format cpp code](https://github.com/sofa-framework/sofa/pull/4695)

---

# 17/04/2024

### News
- Check out and register to our upcoming events!
    - [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France)
    - [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France)
- Next SOFA dev meeting will be held online on _**TUESDAY 30th April at 10 a.m. !**_

### Technical discussions
- What to do with SofaOpenCL ?
→ Externalize and make it an achive 
- [#4648 [Gui.Qt] Notice user a new version is available](https://github.com/sofa-framework/sofa/pull/4648)
→ Use external lib instead of QT to do the http request. To be commonly defined. 
- SOFA release as conda packages: https://github.com/sofa-framework/conda-ci
→ Try it out to provide feedback. Conda PR is pushed again with help of core-dev of Conda (through TIRREX)
- Problem with QWebEngineView pointed in [#4656](https://github.com/sofa-framework/sofa/issues/4656)
→ Again, might be great not to use a Qt based library for the DocBrowser and instead use the web browser -> will require to have a server on SOFA's side. And maybe think about UX (where and when to put it)


### SOFA PR review
- [#4651 [FEM.HyperElastic] Convert string Data to OptionsGroup](https://github.com/sofa-framework/sofa/pull/4651)
CI shows errors and test failures
→ wip
- [#4650 [GUI.Qt] Add clickable link to online documentation](https://github.com/sofa-framework/sofa/pull/4650)
An automatic link could be generated from namespace and a check could be added if page exists (list of documented components). A discussion should be planned at STC#17! Damien suggests to reactivate the python script generating the documented components.
→ closed ?
- [#4649 [Spring] Merging StiffSpringForceField and its parent](https://github.com/sofa-framework/sofa/pull/4649)
Further to issue [#248](https://github.com/sofa-framework/sofa/issues/248), this PR merged StiffSpringForceField and SpringForceField, becoming one single SpringForceField. A data could be added in ForceField (Base class) to enforce an explicit-only behavior of the ForceField. Need some time to review
→ keep to review
- [#4648 [Gui.Qt] Notice user a new version is available](https://github.com/sofa-framework/sofa/pull/4648)
See the above technical discussion
→ wip
- [#4646 [Constraint.Lagrangian] Add fixed lagrangian constraint](https://github.com/sofa-framework/sofa/pull/4646)
At init, the SingleStateAccessor already does the check done in the FixedLagrangianConstraint. Remove it then ready.
→ wip
- [#4641 [QtGui] Some cleaning in qt RealGui](https://github.com/sofa-framework/sofa/pull/4641)
→ ready
- [#4639 [Fem] Small update on container access to avoid unecessary check](https://github.com/sofa-framework/sofa/pull/4639)
→ ready
- [#4638 [GUI.Component] Add virtualization for attachment performer](https://github.com/sofa-framework/sofa/pull/4638)
Add issue to rethink performers api
→ ready
- [#4637 [SofaGuiQt] Add PenalityContact vector Data display](https://github.com/sofa-framework/sofa/pull/4637)
→ ready
- [#4628 [ODESolver] Explicit link to linear solver](https://github.com/sofa-framework/sofa/pull/4628)
Add deprecation layer on the function `m_setSystemMBKMatrix()` else perfect!
→ wip
- [#4625 [LinearSystem] Cache mapped mass matrix](https://github.com/sofa-framework/sofa/pull/4625)
Reviews taken into accound for the Mass and change in all linear mapping so that `isLinear()` returns true. Stiffness matrix could be implemented later on. TODO: add an observer on the mapping.
→ keep to review
- [#4163 [all] Deprecates the hard coded interactions in components](https://github.com/sofa-framework/sofa/pull/4163)
Asked reimplementation of controlers was done. Date for deprecation should be added, to do so check other usages of `msg_deprecated()`
→ keep to review then ready


### SOFA PR merged within the week
- [#4634 [Core] Missing call to super init](https://github.com/sofa-framework/sofa/pull/4634)
- [#4630 [LinearAlgebra] Trigger error on the Eigen version](https://github.com/sofa-framework/sofa/pull/4630)
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
- [#4643 [Demos] Fix regression for fallingBeamLagrangianCollision.scn](https://github.com/sofa-framework/sofa/pull/4643)
- [#4603 [HyperElastic] Introduce stable Neo Hookean hyperelastic material](https://github.com/sofa-framework/sofa/pull/4603)

### SOFAPYTHON3 PR merged within the week
- [#412 [CI] enable tag release](https://github.com/sofa-framework/SofaPython3/pull/412)

---

# 10/04/2024

### News
- Release 23.12 patched → [v23.12.01](https://github.com/sofa-framework/sofa/releases/tag/v23.12.01) is available
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [Pre-program](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/#Program) is available
    - [Registration](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/registration) is open!
- [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France).
    - [Registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration) is open!
- [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France).
    - [Registration](https://defrobotics2024.sciencesconf.org/) is open! Don't forget to submit an abstract for a poster contribution after registration! Deadline has been extended to the 15th of April (Monday next week !)


### Technical discussions
- minor topic: [measuring projection/distances on a surface #4519](https://github.com/sofa-framework/sofa/discussions/4519)
Should rely on the RayCollisionModel to take advantage of the collision pipeline (BroadPhase) 
- [#4625](https://github.com/sofa-framework/sofa/discussions/4625) : interest according to InSimo, no feedback from Mimesis


### SOFA PR review
- [#4625 [LinearSystem] Cache mapped mass matrix](https://github.com/sofa-framework/sofa/pull/4625)
The feature caching a mapped mass matrix is interesting and it can be added directly in SOFA. Adding a similar mechanism for the stiffness matrix could be implemented (not yet in the PR).
Use of DDG to update the data value when input data is modified (dt, and mstate.size). However, we do not detect changes in mapping for now (update), tracking the componentState of mapping could be a solution (if callbacks are well implemented in mappings).
About the stiffness, it usually depends on the current dofs. Therefore, it is often non-constant (apart from stiff springs, constantFF, small deformation elasticity).
Question on dynamic changes in the DDG : what append when the object owning a data in the graph is deleted ? 
Investigate a new solution for cache invalidation that would work with the Stiffness.
→ wip
- [#4603 [HyperElastic] Introduce stable Neo Hookean hyperelastic material](https://github.com/sofa-framework/sofa/pull/4603)
→ ready
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
Add issue on LCPForceFeedback test because it result is random. Update the depreciation versions. 
→ update then ready
- [#3927 [Mass] Replace doUpdateInternal by callback: UniformMass](https://github.com/sofa-framework/sofa/pull/3927)
Question on the usage of 'default value' if some are meant to be set (required). Here the component is invalid if none of the data (total mass or vertexMass) is set although a default value exists. This mechanism is not great but it is the best we can get with the current API. It would require to modify the global initialization mechanism and data framework (input, output, inout, required...) to have something better. Create issue to discuss this API update at the STC.
Replace `componentState.getValue()` with `isComponentStateValid()` in the `init()` function
→ update then ready
- [#3368 [Topology] Add function in BaseMeshTopology to compute all topology containers](https://github.com/sofa-framework/sofa/pull/3368)
Test failing
→ wip

### SOFAPYTHON3 PR review
- [#412 [CI] enable tag release](https://github.com/sofa-framework/SofaPython3/pull/412)
PR applied to all plugins where we need a release of the sources (using both a branch or a tag)
→ ready

### SOFA PR merged within the week
- [#4631 [Simulation.Core] Remove useless and annoying timers](https://github.com/sofa-framework/sofa/pull/4631)
- [#4626 [GitHub] Add timezone info on cron Actions](https://github.com/sofa-framework/sofa/pull/4626)
- [#4627 [all] Minor last fixes using SimpleApi](https://github.com/sofa-framework/sofa/pull/4627)

--- 

# 03/04/2024

### News
- Release 23.12 patched → [v23.12.01](https://github.com/sofa-framework/sofa/releases/tag/v23.12.01) is available
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [Pre-program](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/#Program) is available
    - [Registration](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/registration) is open!
- [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France).
    - [Registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration) is open!
- [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France).
    - [Registration](https://defrobotics2024.sciencesconf.org/) is open! Don't forget to submit an abstract for a poster contribution after registration! Deadline is April 8th.


### Technical discussions
- [#4625 [LinearSystem] Cache mapped mass matrix](https://github.com/sofa-framework/sofa/pull/4625) 
Discussion on J^T M J pre-computation: with a mapped node, we build a node-local matrix which is then projected in the global system. ForceFields and Masses can be concerned. It requires changes in Sofa/Core and in MatrixLinearSystem involving the Observer design pattern.
This could be extended to stiffness as well but we lack of application cases. A data could also be added to activate or de-activate this feature.
→ ask other dev teams
- SOFA release versions
    - v23.12 for Ubuntu 20.04 → generate unsupported binaries on forum
    - Soon MacOS release


### SOFA PR review
- [#4603 [HyperElastic] Introduce stable Neo Hookean hyperelastic material](https://github.com/sofa-framework/sofa/pull/4603)
Get a deeper understanding on Kronecker operator and evaluate how to implement eigenvalues clamping
→ keep to review
- [#3928 [Mass] Replace doUpdateInternal by callback: MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3928)
same as #3927
→ wip
- [#3927 [Mass] Replace doUpdateInternal by callback: UniformMass](https://github.com/sofa-framework/sofa/pull/3927)
Similar feature is merged for the ConstantForceField in [#3924](https://github.com/sofa-framework/sofa/pull/3924). It adds separate callbacks for each data but a hacky flag allows to avoid data cross-dependency by de-activating all inputs non-set at the initialization. It could be done here as well but a more robust implementation (Data, callback) could be found.
Add a unit test to make sure that no data cross-dependency is triggered. Manual test as well.
Note: later, if a callback simply raises a flag change, we could define non-laizy callbacks.
→ wip

### SOFA PR merged within the week
- [#4582 [Collision.Response.Contact] Make contactId thread-safe](https://github.com/sofa-framework/sofa/pull/4582)
- [#4601 [GUI] Add ConstraintAttachButtonSetting](https://github.com/sofa-framework/sofa/pull/4601)
- [#4620 [LinearSystem] Remove development artifact](https://github.com/sofa-framework/sofa/pull/4620)
- [#4583 [Collision.Detection] Give current intersection methods as parameter to intersection functions](https://github.com/sofa-framework/sofa/pull/4583)
- [#4608 [plugins] Add fetchable ModelOrderReduction](https://github.com/sofa-framework/sofa/pull/4608)
- [#4580 [Simulation] Tests: introduce multiple parallel simulations](https://github.com/sofa-framework/sofa/pull/4580)
- [#4588 [LinearSystem.Direct] Remove metis dependency](https://github.com/sofa-framework/sofa/pull/4588)

### SOFAPYTHON3 PR merged within the week
- [#408 Update cmake minimal version in cmake](https://github.com/sofa-framework/SofaPython3/pull/408)


---


# 27/03/2024

### News
- Release 23.12 patched → [v23.12.01](https://github.com/sofa-framework/sofa/releases/tag/v23.12.01) is available
- First training session on Soft robotics took place online on Thursday ! You can be part of a next session by [registering here !](https://www.sofa-framework.org/community/sofa-training-sessions/)
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [Pre-program](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/#Program) is available
    - [Registration](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/registration) is open!
- [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France).
    - [Registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration) is open!
- [Soft Robotic summer school](https://team.inria.fr/defrost/deformation-in-robotics-summer-school/): on 8-12 July in Lille (France).
    - [Registration](https://defrobotics2024.sciencesconf.org/) is open! Don't forget to submit an abstract for a poster contribution after registration! Deadline is April 8th.

### Technical discussions
- Release 23.12 remaining tasks: last issues are fixed, one remaining in SoftRobots.Inverse. We're on it!
- Technical skills in CI/CMake: share the associated knowledge among the core-devs

### SOFA PR review
- [#4608 [plugins] Add fetchable ModelOrderReduction](https://github.com/sofa-framework/sofa/pull/4608)
Script added on CI and compiles
→ ready
- [#4603 [HyperElastic] Introduce stable Neo Hookean hyperelastic material](https://github.com/sofa-framework/sofa/pull/4603)
Take time to look at maths: Hugo, Rémi and maybe Francois :fire: 
→ keep to review
- [#4601 [GUI] Add ConstraintAttachButtonSetting](https://github.com/sofa-framework/sofa/pull/4601)
Example added and alias removed. Add description of C++ class and example.
→ keep to review
- [#4589 [plugins] Externalize all remaining plugins](https://github.com/sofa-framework/sofa/pull/4589)
→ closed
- [#4588 [LinearSystem.Direct] Remove metis dependency](https://github.com/sofa-framework/sofa/pull/4588)
Sofa.Metis plugin not compatible with Sofa version older thant this PR because of multiple target definition. TODO: Create a CI and add readme to the plugin. 
→ ready
- [#4583 [Collision.Detection] Give current intersection methods as parameter to intersection functions](https://github.com/sofa-framework/sofa/pull/4583)
Keep compatibility layer which implies the boiler-plate code. Let's keep it this way until the v24.06 release and the lifecycle tasks further to the release
→ ready
- [#4582 [Collision.Response.Contact] Make contactId thread-safe](https://github.com/sofa-framework/sofa/pull/4582)
Remove the mechanism of `availableId` because its type is uint64. This should not required to have these integers in a list.
→ ready
- [#4580 [Simulation] Tests: introduce multiple parallel simulations](https://github.com/sofa-framework/sofa/pull/4580)
→ ready
- [#4575 [plugins] Externalize haptic/interface plugins](https://github.com/sofa-framework/sofa/pull/4575)
→ closed
- [#4573 [plugins] Externalize SofaDistanceGrid plugin ](https://github.com/sofa-framework/sofa/pull/4573)
Wait for next release to identify the points to automatize
→ closed
- [#4536 Refactor a bit the way runSofa is implementing the scenegraph colors](https://github.com/sofa-framework/sofa/pull/4536)
Keep only the 2-line change if the full API is not addressed
→ wip

### SOFAPYTHON3 PR review
- [#409 Deactivate gui bindings when lib is not found](https://github.com/sofa-framework/SofaPython3/pull/409)
Change mechanism to fit SOFAExporter
→ wip
- [#408 Update cmake minimal version in cmake](https://github.com/sofa-framework/SofaPython3/pull/408)
→ ready
- [#383 Update readme](https://github.com/sofa-framework/SofaPython3/pull/383)
→ closed

### SOFA PR merged within the week
- [#4600 [Type] Clean and test MatSym](https://github.com/sofa-framework/sofa/pull/4600)
- [#4586 [CMake] Upgrade cmake_minimum_required to 3.22](https://github.com/sofa-framework/sofa/pull/4586)
- [#4591 [runsofa] Allowing multiple argv](https://github.com/sofa-framework/sofa/pull/4591)
- [#4619 [Multithreading] fix multithread packaging](https://github.com/sofa-framework/sofa/pull/4619)
- [#4607 [tests] Use appropriate gtest macro](https://github.com/sofa-framework/sofa/pull/4607)
- [#4576 [Geomagic] Update GeomagicDriver.cpp to fire error when hd.h is not found](https://github.com/sofa-framework/sofa/pull/4576)

### SOFAPYTHON3 PR merged within the week
- [#375 [Environment] Fix test for plugins envvars ](https://github.com/sofa-framework/SofaPython3/pull/375)

---

# 20/03/2024

### News
- Release 23.12 is out !! --> https://github.com/sofa-framework/sofa/releases/tag/v23.12.00
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [Pre-program](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/#Program) is available
    - [Registration](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/registration) is open!
- [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France).
    - [Registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration) is open!

### Technical discussions
- [#4583 [Collision.Detection] Give current intersection methods as parameter to intersection functions](https://github.com/sofa-framework/sofa/pull/4583)
This PR is part of a bigger task which aims at enabling multithreaded simulations (launching multiple simulations in parallel). The intersection mechanism allows to add methods for intersection through a factory. At runtime, an intersection object is created for the proximity in use in the simulation. The problem is that this pointer is created at runtime, is global and saved as pointer, creating race conditions. Here instead of refering to this singleton, it is passed through parameter to make it thread safe.
Question is raised about shall we keep the compatibility layer or not regarding the method lacking the output parameter.

### SOFA PR review
- [#4603 [HyperElastic] Introduce stable Neo Hookean hyperelastic material](https://github.com/sofa-framework/sofa/pull/4603)
This pr add tests of the hyperelastic materials (existing one and this new one) and some tests on the existing one are not passing. 
The code is a good first implementation but might miss some features (clamping). Parts of the implementation are uncertain (even if validated by tests) because of the lack of documentation on the hyperelastic materials.
Would be great to test high compression with a beam fixed with springs instead of projective constraint.
Need to have a more profound review.
→ wait for #4600
- [#4601 [GUI] Add ConstraintAttachButtonSetting](https://github.com/sofa-framework/sofa/pull/4601)
An example could be added, remove addAlias
→ keep to review
- [#4600 [Type] Clean and test MatSym](https://github.com/sofa-framework/sofa/pull/4600)
Compilation error in MatSym, storing the dense symmetric matrices.
→ wip
- [#4591 [runsofa] Allowing multiple argv](https://github.com/sofa-framework/sofa/pull/4591)
Wait for CI scene tests 
→ then ready
- [#4589 [plugins] Externalize all remaining plugins](https://github.com/sofa-framework/sofa/pull/4589)
Need to make a PR on the ci project before merging.
→ keep to review
- [#4588 [LinearSystem.Direct] Remove metis dependency](https://github.com/sofa-framework/sofa/pull/4588)
Need to make a PR on the ci project before merging. Add fetchable mechanism (in SOFA and in ci repository)
→ keep to review
- [#4586 [CMake] Upgrade cmake_minimum_required to 3.22](https://github.com/sofa-framework/sofa/pull/4586)
Conflict to be solved and documentation to be added
→ ready
- [#4582 [Collision.Response.Contact] Mark contactId pool as thread local storage](https://github.com/sofa-framework/sofa/pull/4582)
Windows compilation is broken. Might break the parrallel resolution of one single simulation (multithread plugin), to be checked.
→ wip
- [#4581 [Constraint.Lagrangian.Solver] Make problemId counter id atomic](https://github.com/sofa-framework/sofa/pull/4581)
→ ready
- [#4580 [Simulation] Tests: introduce multiple parallel simulations](https://github.com/sofa-framework/sofa/pull/4580)
Wait for CI compilation
→ then ready
- [#4576 [Geomagic] Update GeomagicDriver.cpp to fire error when hd.h is not found](https://github.com/sofa-framework/sofa/pull/4576)
→ ready
- [#4575 [plugins] Externalize haptic/interface plugins](https://github.com/sofa-framework/sofa/pull/4575)
Need to make a PR on the ci project before merging.
→ keep to review
- [#4573 [plugins] Externalize SofaDistanceGrid plugin ](https://github.com/sofa-framework/sofa/pull/4573)
SofaImplicitField requires this plugin to compile, so we need to update the cmake error to tell user to fetch SofaDistanceGrid to compile SofaImplicitField. Automatization and homogeneity should be ensured on plugins.
Need to make a PR on the ci project before merging.
→ keep to review

### SOFA PR merged within the week
- [#4599 [LinearAlgebra] Remove empty source file](https://github.com/sofa-framework/sofa/pull/4599)
- [#4572 [plugins] Add SimpleApi as a dependency in SofaCarving_test](https://github.com/sofa-framework/sofa/pull/4572)
- [#4598 [LinearAlgebra] Fix compilation of assert](https://github.com/sofa-framework/sofa/pull/4598)
- [#4596 [Core] cmake: Remove last traces of Sofa.Component.Compat](https://github.com/sofa-framework/sofa/pull/4596)
- [#4590 [Core] Remove unused debug trace](https://github.com/sofa-framework/sofa/pull/4590)
- [#4552 [LinearSystem] Introduce ConstantSparsityProjectionMethod](https://github.com/sofa-framework/sofa/pull/4552)
- [#4540 [all] Additional fixes further to v24.06 lifecycle](https://github.com/sofa-framework/sofa/pull/4540)
- [#4565 [plugins] Remove ExternalBehaviorModel and ManualMapping plugins](https://github.com/sofa-framework/sofa/pull/4565)
- [#4547 [LinearAlgebra] Refactor sparse matrix product](https://github.com/sofa-framework/sofa/pull/4547)
- [#4544 [Project] Start dev phase v24.06](https://github.com/sofa-framework/sofa/pull/4544)
- [#4529 [all] Fix some warnings](https://github.com/sofa-framework/sofa/pull/4529)
- [#4533 [all] Lifecycle for v24.06 (2): remove Compat](https://github.com/sofa-framework/sofa/pull/4533)
- [#4523 [GUI] Remove the New/Save/SaveAs menu options](https://github.com/sofa-framework/sofa/pull/4523)


---

# 13/03/2024

### News
- Release 23.12 is out !! --> https://github.com/sofa-framework/sofa/releases/tag/v23.12.00
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada)
    - [Pre-program](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/#Program) is available
    - [Registration](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/registration) is open!
- [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France).
    - [Registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration) is open!

### Technical discussions
- `cmake_minimum_required` should be updated regarding CMake `FetchContent` (find or fetch mechanism
→ skip, see [#4586](https://github.com/sofa-framework/sofa/pull/4586)
- Question on the fusion of SoftRobot and SoftRobot.Inverse and of SofaPython and STLIB plugins
    - SoftRobot and SoftRobot.Inverse: complex for license reasons (two distinct repositories and conda packages)
    - SofaPython3 and STLIB for now stay separated for Conda.
- Discuss supported plugins → https://github.com/sofa-framework/sofa/wiki/Supported-SOFA-plugins
- Update in ci.yml to be done in order to publish GitHub releases for plugins
- Plugin naming : our policy should now be: adding `Sofa.` prefix to all plugins and the suffix should be light e.g. `Sofa.Metis`, `Sofa.CGAL`, `Sofa.image`. This allows for extern users to understand that it is a SOFA-related code, which follows the SOFA NG format (no need to keep the `Plugin` keyword). Will require to also update c++ namespace.

### SOFA PR review
- [#4552 [LinearSystem] Introduce ConstantSparsityProjectionMethod](https://github.com/sofa-framework/sofa/pull/4552)
This method has a strong interest in the case of a mapping which propagates a sparse K matrix. Performance could even be more improved, looking at the cache management. Adding an example (membrane + volumetric model)
→ ready
- [#4547 [LinearAlgebra] Refactor sparse matrix product](https://github.com/sofa-framework/sofa/pull/4547)
Efficient matrix product exploiting the format of constant matrices: keep the structure and update the values. The configuration of these matrices (row major or column major) changes the matrix product. Instead of manually computing the product (assuming one specific configuration), this PR uses Eigen to be agnostic of the (8-possible) matrix configuration and to become more generic. A new scalar type is introduced which includes the scalar value and its indices in the matrix product.
→ ready
- [#4544 [Project] Start dev phase v24.06](https://github.com/sofa-framework/sofa/pull/4544)
→ ready
- [#4540 [all] Additional fixes further to v24.06 lifecycle](https://github.com/sofa-framework/sofa/pull/4540)
→ wait for merge of #4533 then ready
- [#4533 [all] Lifecycle for v24.06 (2): remove Compat](https://github.com/sofa-framework/sofa/pull/4533)
Merge all depends-on
→ ready
- [#4529 [all] Fix some warnings](https://github.com/sofa-framework/sofa/pull/4529)
Missing include
→ wip
- [#4523 [GUI] Remove the New/Save/SaveAs menu options](https://github.com/sofa-framework/sofa/pull/4523)
→ to be tested and then ready

### SofaPython3 PR review
- [#404 fix Versioning to allow patches](https://github.com/sofa-framework/SofaPython3/pull/404)
→ ready
- [#384 [SceneLoader] Add a special error message handler for DeprecationWarning](https://github.com/sofa-framework/SofaPython3/pull/384)
→ ready
- [#383 Update readme](https://github.com/sofa-framework/SofaPython3/pull/383)
Not needed because the pip installed package is sufficient, it is just needed to modify the CMAKE_PREFIX_PATH to add the path to the cmake files insite of the installed Pybind11.
→ close
- [#381 [GUIManager] Add SofaGLFW and SofaImgui at runtime](https://github.com/sofa-framework/SofaPython3/pull/381)
→ close
- [#380 [GUIManager] Add SofaGLFW and SofaImgui](https://github.com/sofa-framework/SofaPython3/pull/380)
Add issue to externalise Qt gui from SofaPython3 and force to import it as well. The user experience aspects should be kept in mind.
→ close 


### SOFA PR merged within the week
- [#4562 [README] Update link to Discord](https://github.com/sofa-framework/sofa/pull/4562)
- [#4560 [script] Stale action: remove temporary layer and activate closing](https://github.com/sofa-framework/sofa/pull/4560)
- [#4554 [cmake] Remove error in Findcxxopt](https://github.com/sofa-framework/sofa/pull/4554)
- [#4564 [Config] Fix findcxxopt when version is not specified](https://github.com/sofa-framework/sofa/pull/4564)
- [#4570 [Config] Fix Findmetis module when using config mode](https://github.com/sofa-framework/sofa/pull/4570)
- [#4574 [all] Fix tinyxml2 dependency](https://github.com/sofa-framework/sofa/pull/4574)
- [#4557 [Core] Update NarrowPhaseDetection.cpp use prefix](https://github.com/sofa-framework/sofa/pull/4557)
- [#4535 [Simulation.Core] Make TSAN pass for caduceus](https://github.com/sofa-framework/sofa/pull/4535)


### SofaPython3 PR merged within the week
- [#402 Update ci.yml](https://github.com/sofa-framework/SofaPython3/pull/402)
- [#403 Fix out-of-tree compilation of dependencies](https://github.com/sofa-framework/SofaPython3/pull/403)
- [#398 Add headers to the library so they're visible in IDE](https://github.com/sofa-framework/SofaPython3/pull/398)
- [#396 Introduce bindings to linear system](https://github.com/sofa-framework/SofaPython3/pull/396)
- [#392 Minor update of README.md](https://github.com/sofa-framework/SofaPython3/pull/392)

---
# 06/03/2024

### News
- Release 23.12 is out !! --> https://github.com/sofa-framework/sofa/releases/tag/v23.12.00
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/): on 30-31 May in Montreal (Canada). [Registration is open](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/registration)!
- [SOFA Technical Committee #17](https://www.sofa-framework.org/sofa-events/technical-committees/): on 10-12 June in Strasbourg (France). [Registration is open](https://www.sofa-framework.org/sofa-events/technical-committees/registration)!

### Technical discussions
- Discuss supported plugins → https://github.com/sofa-framework/sofa/wiki/Supported-SOFA-plugins
- Update in ci.yml to be done in order to publish GitHub releases for plugins

### SOFA PR review
- [#4560 [script] Remove temporary layer and activate closing](https://github.com/sofa-framework/sofa/pull/4560)
→ ready
- [#4554 [cmake] Remove error in Findcxxopt](https://github.com/sofa-framework/sofa/pull/4554)
If cxxopts is found but not the right version, it throws a warning only and then it fetches the right version.
→ ready
- [#4552 [LinearSystem] Introduce ConstantSparsityProjectionMethod](https://github.com/sofa-framework/sofa/pull/4552)
Looks fine, and impressive speed-ups are presented!
→ wait for #4547 (else ready)
- [#4547 [LinearAlgebra] Refactor sparse matrix product](https://github.com/sofa-framework/sofa/pull/4547)
Significant PR, needs a careful review
→ keep to review
- [#4544 [Project] Start dev phase v24.06](https://github.com/sofa-framework/sofa/pull/4544)
Wait (PR drafted) for last cherry-picks in v23.12 to udpate changelog. Then ready.
→ keep to review
- [#4540 [all] Additional fixes further to v24.06 lifecycle](https://github.com/sofa-framework/sofa/pull/4540)
→ wait for #4533 (else ready)
- [#4533 [all] Lifecycle for v24.06 (2): remove Compat](https://github.com/sofa-framework/sofa/pull/4533)
Merge all ci depends on
→ ready
- [#4529 [all] Fix some warnings](https://github.com/sofa-framework/sofa/pull/4529)
Add narrow_cast
→ keep to review


### SOFA Python 3 PR review
- [#403 Fix out-of-tree compilation of dependencies](https://github.com/sofa-framework/SofaPython3/pull/403)
Let's merge this PR is MacOS compilation passes. However, tests will have to be fixed subsequently
→ wait for CI, then ready
- [#398 Add headers to the library so they're visible in IDE](https://github.com/sofa-framework/SofaPython3/pull/398)
→ ready
- [#396 Introduce bindings to linear system](https://github.com/sofa-framework/SofaPython3/pull/396)
→ ready
- [#392 Minor update of README.md](https://github.com/sofa-framework/SofaPython3/pull/392)
→ ready
- [#384 [SceneLoader] Add a special error message handler for DeprecationWarning](https://github.com/sofa-framework/SofaPython3/pull/384)
Requesting update on it
→ keep to review
- [#383 Update readme](https://github.com/sofa-framework/SofaPython3/pull/383)
Need some clarification on why pip is not working
→ will probably be closed
- [#381 [GUIManager] Add SofaGLFW and SofaImgui at runtime](https://github.com/sofa-framework/SofaPython3/pull/381)
Need to be decided with @alxbilger and @fredroy
→ keep to review
- [#380 [GUIManager] Add SofaGLFW and SofaImgui](https://github.com/sofa-framework/SofaPython3/pull/380)
Need to be decided with @alxbilger and @fredroy
→ keep to review
- [#372 [CI] Update ci.yml](https://github.com/sofa-framework/SofaPython3/pull/372)
PR is neither up to date and nor relevant anymore
→ closed


### PR merged within the week
- [#4558 [GUI.qt] Set link to tinyxml2 to PRIVATE and fix config file](https://github.com/sofa-framework/sofa/pull/4558)
- [#4555 [Visual] Fix cmake config ](https://github.com/sofa-framework/sofa/pull/4555)
- [#4545 [all] Install FindTinyXML2 ](https://github.com/sofa-framework/sofa/pull/4545)
- [#4542 [Sofa.Testing] Add SimpleApi in Config.cmake.in](https://github.com/sofa-framework/sofa/pull/4542)
- [#4538 [Config] Add cxxopts cmake find module](https://github.com/sofa-framework/sofa/pull/4538)
- [#4534 [Config] Add TSAN option](https://github.com/sofa-framework/sofa/pull/4534)
- [#4526 [SofaSphFluid] Externalize SofaSphFluid](https://github.com/sofa-framework/sofa/pull/4526)

---
# 28/02/2024

### News
- Lifecycle for v24.06 started
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/) : 30-31 May in Montreal. See [all events online](https://www.sofa-framework.org/sofa-events/agenda-2024)!
Save the dates, call for presentation is coming soon!
- _Reminder_, we migrated our chat to [Discord](https://discord.gg/CdeE4ETA)


### Technical discussions
- Temporary workaround for [MacOS users to use non-signed binary](https://github.com/sofa-framework/doc/pull/102)
- GUI list through conda: at install of various packages through conda, the gui list file could be edited at each new GUI installed. But it needs to be tested since the path to the plugin_list.conf is edited using CMake variables (CMakeLists of runSofa)
- If it is using the sofa-setup-actions script, the CI of plugins should be updated using the @v5
- Invertible FE Model → to archive
- [#4459 [Sofa.Testing] Do not build Sofa.Testing if SOFA_BUILD_TESTS is OFF](https://github.com/sofa-framework/sofa/pull/4459): Sofa.Testing should externalized in order to bring real modularization
→ close again


### SOFA PR review
- [#4538 [Config] Add cxxopts cmake find module](https://github.com/sofa-framework/sofa/pull/4538)
→ ready
- [#4536 Refactor a bit the way runSofa is implementing the scenegraph colors](https://github.com/sofa-framework/sofa/pull/4536)
Several points are below this PR:
  - define a new design for managing colors by component
  - should the color API allow for new colors
  - Should Prefab be refactored in Sofa.Core ?
→ wip (keep only the 2-line change)
- [#4535 [Simulation.Core] Make TSAN pass for caduceus](https://github.com/sofa-framework/sofa/pull/4535)
Have discussion on making taskSchedueler thread safe during the STC
→ ready
- [#4534 [Config] Add TSAN option](https://github.com/sofa-framework/sofa/pull/4534)
Option name should be more explicit: ThreadSanitizer. Try all scene tests with this option. 
→ ready
- [#4533 [all] Lifecycle for v24.06 (2): remove Compat](https://github.com/sofa-framework/sofa/pull/4533)
Fix Windows compilation then ready. Remove `SOFA_SIMULATION_CORE_API` to prevent Windows error.
→ wip
- [#4532 [all] Lifecycle for v24.06 (1)](https://github.com/sofa-framework/sofa/pull/4532)
Is aimed at being closed.
→ close
- [#4529 [all] Fix some warnings](https://github.com/sofa-framework/sofa/pull/4529)
C style cast are bad.
→ wip
- [#4526 [SofaSphFluid] Externalize SofaSphFluid](https://github.com/sofa-framework/sofa/pull/4526)
Add flags on the new repository, README and license should be added.
→ ready
- [#4523 [GUI] Remove the New menu option](https://github.com/sofa-framework/sofa/pull/4523)
Need to remove corresponding code in RealGUI then ready. Later, remove save button
→ wip
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
Meta module usefulness ? Maybe pass by regex in the plugin manager to include all plugin with same prefix (e.g. including `Sofa.Component` will include all `Sofa.Component.*`). One workaround to have an acceptable solution would be to pass through a static `getModuleName` to avoid dynamic string comparison.
PluginManager is not satisfactory as the existing design of "meta-modules". ObjectFactory
On the user side, RequiredPlugin
Objects of concern:
    - PluginManager -> is singleton the right design?
    - ObjectFactory
    - RequiredPlugin
    - Are meta module necessary ?
Create a diagram linking those various objects.
→ postponed
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
One unit test on a scene is failing, this does not appear as a false-positive. Should be investigated
→ wip
### PR merged within the week
- [#4513 [DefaultType] Extract inner classes from SolidTypes in files](https://github.com/sofa-framework/sofa/pull/4513)
- [#4450 [LinearSolver.Direct] Fix metis dependency](https://github.com/sofa-framework/sofa/pull/4450)
- [#4525 [Simulation.Common] Fix tinyXML2 install for windows](https://github.com/sofa-framework/sofa/pull/4525)
- [#4530 [GitHub] Fix GH Discussions Announcements for Discord](https://github.com/sofa-framework/sofa/pull/4530)
- [#4522  [GitHub] Update version of the actions/github-script ](https://github.com/sofa-framework/sofa/pull/4522)
- [#4521 [Share] Remove DefaultCollisionGroupManager in the default scenes](https://github.com/sofa-framework/sofa/pull/4521)
- [#4517 [image] Fix scene test](https://github.com/sofa-framework/sofa/pull/4517)
- [#4482 [all] Apply nested namespaces](https://github.com/sofa-framework/sofa/pull/4482)
- [#4494 [Topology] Fix method isQuadDeulaunayOriented and its use in splitAlongPath](https://github.com/sofa-framework/sofa/pull/4494)
- [#4490 [LinearSystem] Introduce components to map matrices](https://github.com/sofa-framework/sofa/pull/4490)
- [#4504 [Plugins] Move MeshSTEPLoader to an external repository](https://github.com/sofa-framework/sofa/pull/4504)
- [#4507 [All] Display reference name when pulling external plugins](https://github.com/sofa-framework/sofa/pull/4507)
- [#4509 [Simulation.Core] RequiredPlugin: Avoid calling loadPlugin() twice on start-up](https://github.com/sofa-framework/sofa/pull/4509)
- [#4495 [Simulation.Graph] Move SimpleApi into its own library](https://github.com/sofa-framework/sofa/pull/4495)

---

# 21/02/2024

### News
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/) : 30-31 May in Montreal. See [all events online](https://www.sofa-framework.org/sofa-events/agenda-2024)!
Save the dates, call for presentation is coming soon!
- _Reminder_, we migrated our chat to [Discord](https://discord.gg/CdeE4ETA)
- We are thinking about implementing additional mechanical constitutive laws in SOFA
:arrow_right: Let us know what you would expect in discussion [#4499](https://github.com/sofa-framework/sofa/discussions/4499)!


### Technical discussions
- [Prefabs] PoC will be done to better think their design
- Update about CI builders: seems all fine now (first release binaries being generated). You should update your CI by using ubuntu22.04 and windows-2022 builder and use sofa-setup-action@v5. This is not yet rock solid but will be fixed in the following days. MacOS CI is in a transitive state, will be updated soon. 
- [\[Plugins\] Gather external plugins configs in a same folder (proposal) #4505 ](https://github.com/sofa-framework/sofa/pull/4505)

### SOFA PR review
- [#4513 [DefaultType] Extract inner classes from SolidTypes in files](https://github.com/sofa-framework/sofa/pull/4513)
Missing deprecation layer (due to the move). TODO for the next PR. Move to `sofa::type` instead of `sofa::defaulttype`.
→ wip
- [#4509 [Simulation.Core] RequiredPlugin: Avoid calling loadPlugin() twice on start-up](https://github.com/sofa-framework/sofa/pull/4509)
→ ready
- [#4507 [All] Display reference name when pulling external plugins](https://github.com/sofa-framework/sofa/pull/4507)
→ ready
- [#4505 [Plugins] Gather external plugins configs in a same folder (proposal)](https://github.com/sofa-framework/sofa/pull/4505)
Idea to better identify fetched and in source plugins. Better would be to externalize all plugins (except Multithreading, SofaCUDA and SofaPython3) for a cleaner understanding.
→ close
- [#4504 [Plugins] Move MeshSTEPLoader to an external repository](https://github.com/sofa-framework/sofa/pull/4504)
Should be hosted under the sofa-framework organization.
Add SOFA_FETCH_MESHSTEPLOADER=ON in the CI
→ ready
- [#4494 [Topology] Fix method isQuadDeulaunayOriented and its use in splitAlongPath](https://github.com/sofa-framework/sofa/pull/4494)
→ ready
- [#4490 [LinearSystem] Introduce components to map matrices](https://github.com/sofa-framework/sofa/pull/4490)
Added example to illustrate the definition of MatrixProjectionMethod. As a reminder, this component by default is automatically added as a Slave 
→ ready
- [#4482 [all] Apply nested namespaces](https://github.com/sofa-framework/sofa/pull/4482)
Issue with CI, restart to test one last time. Test on SofaPython3 failing due to missing scipy.
→ CI then ready
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
Remame RegisterObject as ObjectRegistrationData and add a deprecation layer. Handle the meta-module (e.g. Sofa.Component) to make sure that objects are not registered twice. ObjectFactory keeps this information but requires the PluginManager singleton. Not yet satisfied about the way we detect multiple registration of objects. Alex will take a look at it.
→ keep to review
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
Wait for [#4494](https://github.com/sofa-framework/sofa/pull/4494) then ready
→ ready

### PR merged within the week
- [#4506 [Simulation.Common] Fix downstream project compilation with tinyXML2](https://github.com/sofa-framework/sofa/pull/4506)
- [#4326 [SofaAssimp] Fix the FindAssimp.cmake](https://github.com/sofa-framework/sofa/pull/4326)
- [#4240 [all] Replace tinyxml by external tinyxml2](https://github.com/sofa-framework/sofa/pull/4240)

---

# 14/02/2024 :two_hearts: 

### News
- We are thinking about implementing additional mechanical constitutive laws in SOFA
:arrow_right: Let us know what you would expect in discussion [#4499](https://github.com/sofa-framework/sofa/discussions/4499)!
- [SOFA America Workshop](https://www.sofa-framework.org/sofa-events/sofa-america-workshop/) : 30-31 May in Montreal.
Save the dates, call for presentation is coming soon!
- _Reminder_, we migrated our chat to [Discord](https://discord.gg/CdeE4ETA) :love_letter: 


### Technical discussions
- [SofaGym] Use several SOFA simulations in python: 2 SOFA is parallel can run but not more using `os.fork`. Alex experienced C++ parallelism but less of python. `tools/sofa-launcher` could be useful to launch several well-separated SOFA. A meeting with Samuel will be schedueled. 
- [Prefabs] Discussion incoming this week
- The process of actually updating the builders started. The new builders should be up and running by the end of the week.
- The PR[#4496 [Config] POC: enable assertions even in release mode](https://github.com/sofa-framework/sofa/pull/4496) shows errors in scene tests coming from asserts that are not usually tested in release mode. Those error should be fixed in the following weeks. 


### SOFA PR review
- [#4498 Update badge README.md](https://github.com/sofa-framework/sofa/pull/4498)
→ ready
- [#4495 [Simulation.Graph] Move SimpleApi into its own library](https://github.com/sofa-framework/sofa/pull/4495)
→ ready
- [#4494 [Topology] Fix method isQuadDeulaunayOriented and its use in splitAlongPath](https://github.com/sofa-framework/sofa/pull/4494)
Failing test to fix.
→ wip
- [#4491 [Helper] PluginManager Fix test in debug](https://github.com/sofa-framework/sofa/pull/4491)
→ ready
- [#4490 [LinearSystem] Introduce components to map matrices](https://github.com/sofa-framework/sofa/pull/4490)
Goal is to accelerate computation for cases where J (the mapping jacobian) is dense (e.g. MOR). In the future : develop new method for mappings for different usecases (e.g. ConstantSparsityPattern or Multithread). TODO: Add a scene to show the usage & use appropriate class names
→ then ready
- [#4487 [VolumetricRendering][SofaCUDA] Move CUDA files related to VolumetricRendering](https://github.com/sofa-framework/sofa/pull/4487)
→ ready
- [#4486 [Config] CMake: fix warning about upper/lowercase for Difflib](https://github.com/sofa-framework/sofa/pull/4486)
Testing the reactivation of the regression tests on windows
→ ready
- [#4485 [all] Convert some loops to range-based](https://github.com/sofa-framework/sofa/pull/4485)
Need some more careful review before merging.
→ keep to review
- [#4484 [image] Fix compilation on Windows](https://github.com/sofa-framework/sofa/pull/4484)
Ambiguity related to CImg code.
→ ready
- [#4482 [all] Apply nested namespaces](https://github.com/sofa-framework/sofa/pull/4482)
Need to revert modifications on Indicators.hpp
→ then ready
- [#4450 [LinearSolver.Direct] Fix metis dependency](https://github.com/sofa-framework/sofa/pull/4450)
Need to update the fetch to checkout the right branch on our fork (5.1.0)
→ keep to review
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
We must first deprecate old way then modify all plugins to follow this new way of doing. The full propagation of the new API must be done before merging it. TODO: add warning at runtime
→ keep to review
- [#4326 [SofaAssimp] Fix the FindAssimp.cmake](https://github.com/sofa-framework/sofa/pull/4326)
Last core-dev review then ready
→ to review
- [#4316 [SofaSPHFluid] Add option in ParticleSource to add/remove random values in the particles generation. Remove noise for CI scenes](https://github.com/sofa-framework/sofa/pull/4316)
→ ready
- [#4240 [all] Replace tinyxml by external tinyxml2](https://github.com/sofa-framework/sofa/pull/4240)
Last core-dev review then ready
→ to review
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
Depends on #4494 fixing the `isQuadDeulaunayOriented` method. Then this will fix the failing regression test
→ then ready


### PR merged within the week
- [#4477 [Core][LinearSolver] Introduction of ordering method components](https://github.com/sofa-framework/sofa/pull/4477)
- [#4428 [LinearSystem] Detect changes in sparsity pattern when using ConstantSparsityPatternSystem](https://github.com/sofa-framework/sofa/pull/4428)
- [#4464 [Helper] PluginManager: testing loading a plugin with a dependency on an other plugin](https://github.com/sofa-framework/sofa/pull/4464)
- [#4489 [Testing] Fix installation of gtest headers](https://github.com/sofa-framework/sofa/pull/4489)
- [#4483 [all] Missing override keyword](https://github.com/sofa-framework/sofa/pull/4483)
- [#4471 [Testing] Externalize (find_package() or fetch) googletest/gtest](https://github.com/sofa-framework/sofa/pull/4471)
- [#4466 [Helper] PluginManager: Check symbol (real) location and avoid calling wrong entrypoint (Mac/Linux)](https://github.com/sofa-framework/sofa/pull/4466)

---

# 07/02/2024

### News
- Feedback from the [Sofa-Slicer integration project](https://projectweek.na-mic.org/PW40_2024_GranCanaria/Projects/SlicerSofaIntegration/) at Slicer Project Week. 


### Technical discussions
- New plugin tree instanciations, pr to review : [BeamAdapter](https://github.com/sofa-framework/BeamAdapter/pull/132) and [SoftRobots](https://github.com/SofaDefrost/SoftRobots/pull/259)
→ Need to add these requirements to the doc itself to officialize this. 
- Regression tests not working on Windows because the exe cannot open libPython38.dll although the test scenes work
→ Investigate the path at the execution of Regression_test.exe and runSofa.exe to see if there are any differences.
- Issue [#393](https://github.com/sofa-framework/SofaPython3/issues/393) on SofaPython3 linking on libPython
→ Try to use an intermediate lib that link to SofaPython3 and libPython that load libPython first bootstraping the loading. This is heavy and should be transparent for users and may affecty every distribution.



### SOFA PR review
- [#4477 [Core][LinearSolver] Introduction of ordering method components](https://github.com/sofa-framework/sofa/pull/4477)
Modularization of the ordering method in a component allowing to remove Metis dependency in a plugin.
→ ready
- [#4471 [Testing] Externalize (find_package() or fetch) googletest/gtest](https://github.com/sofa-framework/sofa/pull/4471)
Remove gtest sources and update the version of this library.
→ ready
- [#4450 [LinearSolver.Direct] Fix metis dependency](https://github.com/sofa-framework/sofa/pull/4450)
It overrides the PR 4266, at the end we want to. Problem with install (copying of tinyXML2 and metis) should be discussed later on. 
→ keep to review
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
Waiting for 4466 and 4464, wait for rebase and decide if the new design is good for all of us. Would require to add a documentation before the merge.
→ keep to review
- [#4428 [LinearSystem] Detect changes in sparsity pattern when using ConstantSparsityPatternSystem](https://github.com/sofa-framework/sofa/pull/4428)
The PR introduces a mechanism avoiding crashes when the pattern changes by ignoring new matrix entry, resulting in an explicit formulation of those new forces. This requires to monitor the pattern at each timestep which takes a lot of time : this is indeed only for debugging purposes.
→ ready

### PR merged within the week
- [#4478 [SofaCUDA] Fix spatial grid compilation with double](https://github.com/sofa-framework/sofa/pull/4478)
- [#4474 [framework] Fix typo](https://github.com/sofa-framework/sofa/pull/4474)
- [#4476 [GitHub] Use finally pull_request_target](https://github.com/sofa-framework/sofa/pull/4476)
- [#4469 [All] CMake: Remove deprecation warnings](https://github.com/sofa-framework/sofa/pull/4469)
- [#4475  [GitHub] Fix PR messages not properly sent ](https://github.com/sofa-framework/sofa/pull/4475)
- [#4467 [Testing] Deprecate BaseSimulationTest::importPlugin](https://github.com/sofa-framework/sofa/pull/4467)

---

# 31/01/2024

### News
- Project on integrating SOFA into Slicer has been accepted at the Slicer Project Week. SOFA will be represented there!
- Migration from Gitter to Discord : share your feedback
- New paper comparing SOFA for sim-2-real gap in robotics: https://arxiv.org/abs/2310.09543



### Technical discussions
- Prefab discussion ongoing
- Issue [#393](https://github.com/sofa-framework/SofaPython3/issues/393) on SofaPython3 linking on libpython
    - [#394](https://github.com/sofa-framework/SofaPython3/pull/394/files) proposes:
        - remove pybind embed in CMakeLists of SofaPython3
        - use the modern command pybind ([pybind_add_module](https://pybind11.readthedocs.io/en/stable/compiling.html#building-with-cmake)) which was reimplemented in SOFA (see [SofaPython3Tools.cmake](https://github.com/sofa-framework/SofaPython3/blob/f1ac0f03efd6f6e7c30df8b18259e16da523f0b2/CMake/SofaPython3Tools.cmake#L117-L121)). 
    - however, the change could be applied at plugin initialization, to early manage the libpython loading


### SOFA PR review
- [#4471 [Testing] Externalize (find_package() or fetch) googletest/gtest](https://github.com/sofa-framework/sofa/pull/4471)
PR should be tested: e.g. compile SP3 out-of-tree with an install version of SOFA. To be backported and tested at released
→ keep to review
- [#4469 [All] CMake: Remove deprecation warnings](https://github.com/sofa-framework/sofa/pull/4469)
→ ready
- [#4467 [Testing] Deprecate BaseSimulationTest::importPlugin](https://github.com/sofa-framework/sofa/pull/4467)
→ ready
- [#4466 [Helper] PluginManager: Check symbol (real) location and avoid calling wrong entrypoint (Mac/Linux)](https://github.com/sofa-framework/sofa/pull/4466)
See [#4464](https://github.com/sofa-framework/sofa/pull/4464) discussion
→ ready
- [#4464 [Helper] PluginManager: testing loading a plugin with a dependency on an other plugin](https://github.com/sofa-framework/sofa/pull/4464)
When a plugin depends on another plugin, and when the former does not define some plugin symbols, the PluginManager seeks for these symbols in the dependencies. See [issue #4462 here](https://github.com/sofa-framework/sofa/issues/4462). This PR along with [#4466](https://github.com/sofa-framework/sofa/pull/4466)
→ ready
- [#4459 [Sofa.Testing] Do not build Sofa.Testing if SOFA_BUILD_TESTS is OFF](https://github.com/sofa-framework/sofa/pull/4459)
Link with gtest was performed even if SOFA_BUILD_TESTS is off, this PR prevents this. However, we might rather need to distinguish two cases: build the tests vs the test API (Testing). [#4471](h://github.com/sofa-framework/sofa/pull/4471) should be sufficient on conda but another 
→ wip, to possibly find a CMake alternative
- [#4450 [LinearSolver.Direct] Fix metis dependency](https://github.com/sofa-framework/sofa/pull/4450)
Replace #4266. `find_package` and if not existing use the fork 5.2.1 created by Paul. Due to the conda community timing, we might have to backport the fork to the 5.1.0
→ keep to review
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
Test of int operator depreciation (not yet committed). Wait for the other PR on plugin configuration
→ keep to review

### PR merged within the week
- [#4468 [GitHUb] Fix actions using cron condition](https://github.com/sofa-framework/sofa/pull/4468)
- [#4455 [SofaDistanceGrid] remove shadow variable](https://github.com/sofa-framework/sofa/pull/4455)
- [#4454 [Spring] Extract LinearSpring class in its own file](https://github.com/sofa-framework/sofa/pull/4454)
- [#4465 [Defaulttype, LinearAlgera] Fix warnings](https://github.com/sofa-framework/sofa/pull/4465)
- [#4456  [GitHub] Fix action using github.context](https://github.com/sofa-framework/sofa/pull/4456)
- [#4448 [All] Add GIT_REF option for external plugins](https://github.com/sofa-framework/sofa/pull/4448)
- [#4443 [StateContainer] Accelerate copy of MatrixDeriv for CRS matrices](https://github.com/sofa-framework/sofa/pull/4443)
- [#4442 [LinearAlgebra] Factorize value filtering](https://github.com/sofa-framework/sofa/pull/4442)
- [#4430 [SofaCUDA] Generalize the use of MessageDispatcher in SofaCUDA](https://github.com/sofa-framework/sofa/pull/4430)
- [#4445 [GitHub] Add new actions to connect GitHub and Discord](https://github.com/sofa-framework/sofa/pull/4445)
- [#4370 [LinearSolver.Direct] Introduce other ordering methods in SparseLDL through Eigen](https://github.com/sofa-framework/sofa/pull/4370)

---

# 24/01/2024

### News
- Project on integrating SOFA into Slicer has been accepted at the Slicer Project Week. SOFA will be represented there ! 
- Ubuntu builder are finished. Windows still pending
- SOFA America Workshop may occur early June: what about STC#17 dates?


### Technical discussions
- Migration from Gitter to Discord
- Issue [#393](https://github.com/sofa-framework/SofaPython3/issues/393) on SofaPython3 : Conda binaries are linked statically with libpython, which causes segfault on MacOS when loading another lib that is dynamivally linked to libpython. This is the case of libSofaPython3 linking with pybind11::embed (the python interpreter) which it self links to libpython.
    - Good first idea seems to be decouple the library and extract the 'interpreter' part in order to remove the dynamic link
    - A quick fix would be to compile on mac with the option `-undefined dynamic_linking` and force the libpython loading with `DYLD_INSERT_LIBRARIES=$CONDA_PREFIX/lib/libpython3.10.dylib ./runSofa` libpython with runSofa. The PR [#394](https://github.com/sofa-framework/SofaPython3/pull/394) can be a temporary fix/hack using pybind
    - Too many RPath defined in Bindings, this should be fixed in a later PR
- METIS version distributed by conda and the reason it is not fit for our package (GKRand, segfault): more recent versions of 5.1.0 have been tested to be compatible with conda but not GKRand and 5.1.1 fails. More recent versions are not available on conda-forge
:arrow_right: we use a `find_package` and remove the embeded METIS version and rely on the 5.1.0 without GKRand and wait for the 24.06 to pluginize METIS-based code


### SOFA PR review
- [#4450 [LinearSolver.Direct] Dynamically link with embedded metis](https://github.com/sofa-framework/sofa/pull/4450)
Need to add the find (v5.1.0) of fetch (our fork) mechanism. 
→ keep to review
- [#4448 [All] Add GIT_REF option for external plugins](https://github.com/sofa-framework/sofa/pull/4448)
→ ready
- [#4445 [GitHub] Add new actions to connect GitHub and Discord](https://github.com/sofa-framework/sofa/pull/4445)
Preparation for the SOFA Discord channels migration. Add many action that send insights messages on the discord server 
→ ready 
- [#4443 [StateContainer] Accelerate copy of MatrixDeriv for CRS matrices](https://github.com/sofa-framework/sofa/pull/4443)
Copy is now faster, especially with large mapped matrices. `copyToBaseMatrix` now takes about 2ms. This could be improved again for MOR were the mapping jacobian is constant so no copy is needed.
→ ready
- [#4442 [LinearAlgebra] Factorize value filtering](https://github.com/sofa-framework/sofa/pull/4442)
CompressedRowSparseMatrixMechanical includes a `filterValues()` function which is templated. CompressedRowSparseMatrixMechanical.cpp defines 4 specialization of this function. Now everything is factorized. The object is that the `filterValues(TMatrix& ...)` handles only CompressedRowSparseMatrixMechanical but we would like also the CompressedRowSparseMatrixConstraint to be supported
→ ready
- [#4430 [SofaCUDA] Generalize the use of MessageDispatcher in SofaCUDA](https://github.com/sofa-framework/sofa/pull/4430)
→ ready
- [#4429 [All] POC: ObjectFactory: Explicit components registration](https://github.com/sofa-framework/sofa/pull/4429)
Still need to think about the compatibility/depreciation layer. The next PR about it should suggest this layer. Remove the static boolean `registered` and remove compatibility for the component MappedObject. To be rediscussed next week
→ keep to review
- [#4428 [LinearSystem] Detect changes in sparsity pattern when using ConstantSparsityPatternSystem](https://github.com/sofa-framework/sofa/pull/4428)
Still one unit test failing
→ rebase and keep to review 
- [#4395 [VolumetricRendering][SofaCUDA] Move CUDA files related to VolumetricRendering](https://github.com/sofa-framework/sofa/pull/4395)
Document the plugin ordering to make it easier to apply it to new plugin creations
→ to be closed and restarted in a fresh PR
- [#4370 [LinearSolver.Direct] Introduce other ordering methods in SparseLDL through Eigen](https://github.com/sofa-framework/sofa/pull/4370)
A test was failing and AMD was failing
→ ready


### PR merged within the week
- [#4453 [SofaCUDA] Initialize module from another module](https://github.com/sofa-framework/sofa/pull/4453)
- [#4447 [Helper] Fix new[]/delete mismatch](https://github.com/sofa-framework/sofa/pull/4447)
- [#4451  [CMake] Fix SOFA install ](https://github.com/sofa-framework/sofa/pull/4451)
- [#4410 [All] Rename license file into LICENSE-LGPL.md to follow github repository rules](https://github.com/sofa-framework/sofa/pull/4410)
- [#4425 [plugins] Update license to LGPL of remaining files](https://github.com/sofa-framework/sofa/pull/4425)
- [#4444 [GitHub] Clean existing actions](https://github.com/sofa-framework/sofa/pull/4444)
- [#4436 [VolumetricRendering] Fix crashes in batch mode](https://github.com/sofa-framework/sofa/pull/4436)

---

# 17/01/2024

### News
- Project on integrating SOFA into Slicer has been proposed to Slicer project week
- Preparation of the upcoming release v23.12 started
    - Builder Windows: template being set up : 
    - might need to update METIS version https://ci.inria.fr/sofa-ci-dev/job/sofa-custom/CI_CONFIG=ubuntu_gcc,CI_PYTHON3_VERSION=3.10,CI_TYPE=release/7632/testReport/ --> cette compil est faite avec metis 5.2.1 (branche creee sur notre repo.) parce que la 5.1.1 segfaultait malgré les modifs d'Alex. (Oui c'est build avec GKRand à ON)

### Technical discussions
- [All] POC: ObjectFactory: Explicit components registration [#4429](https://github.com/sofa-framework/sofa/pull/4429)
    - In an effort to include SOFA into a browser, a compilation of SOFA as a static library was needed. Several issues were faced : one of them being the RegisterObject functions (ObjectFactory). There was therefore the need to remove singleton like ObjectFactory and to explicit component registration
    - Static compilation would be good anyway
    - Choice is made to go further with Alex's first suggestion and refactoring of registerObject could be done later: factory triggers the commit → another pass will be done by Fred
- [plugins] Update license to LGPL of remaining files [#4425](https://github.com/sofa-framework/sofa/pull/4425)


### SOFA PR review
- [#4436 [VolumetricRendering] Fix crashes in batch mode](https://github.com/sofa-framework/sofa/pull/4436)
→ ready
- [#4430 [SofaCUDA] Generalize the use of MessageDispatcher in SofaCUDA](https://github.com/sofa-framework/sofa/pull/4430)
Wait for the scene tests then ready
→ keep to review
- [#4429 [All] POC: ObjectFactory: Explicit components registration ](https://github.com/sofa-framework/sofa/pull/4429)
See above discussion
→ keep to review
- [#4428 [LinearSystem] Detect changes in sparsity pattern when using ConstantSparsityPatternSystem](https://github.com/sofa-framework/sofa/pull/4428)
One last test in MatrixLinearSystem_test is failing and last review needed. Else the concept works.
→ keep to review
- [#4425 [plugins] Update license to LGPL of remaining files](https://github.com/sofa-framework/sofa/pull/4425)
→ ready
- [#4410 [All] Rename license file into LICENSE-LGPL.md to follow github repository rules](https://github.com/sofa-framework/sofa/pull/4410)
→ ready
- [#4395 [VolumetricRendering][SofaCUDA] Move CUDA files related to VolumetricRendering](https://github.com/sofa-framework/sofa/pull/4395)
Discussions lately last week converged to an ideal format of a plugin [described here](https://github.com/sofa-framework/sofa/pull/4395#issuecomment-1884626282)
→ keep to review


### PR merged within the week
- [#4432 [Core] Call super init() in MultiMapping and Multi2Mapping](https://github.com/sofa-framework/sofa/pull/4432)
- [#4431 [Core] Add documentation for the method BaseMapping::buildGeometricStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/4431)
- [#4396 [Type] Refactor Mat](https://github.com/sofa-framework/sofa/pull/4396)
- [#4422 [sofaInfo] Fix compilation and behavior](https://github.com/sofa-framework/sofa/pull/4422)
- [#4420 [All] Fix subplugin regression tests](https://github.com/sofa-framework/sofa/pull/4420)
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)

----



# 10/01/2024

### News
- [Agenda 2024](https://www.sofa-framework.org/sofa-events/agenda-2024/) is released! **_Save the dates!!_**
    - Next STC#17 will be held in Strasbourg on June 10-12
    - SOFA Week 2024 will be held in Lille on Nov 25-29
- Preparation of the upcoming release v23.12 started
    - Builder Windows: template being set up


### Technical discussions
- Questions on the python [find_package](https://github.com/sofa-framework/SofaPython3/blob/master/CMakeLists.txt#L86) in SofaPython3
    - CMakeLists.txt : the variable [PYBIND11_PYTHON_VERSION](https://github.com/sofa-framework/SofaPython3/blob/master/CMakeLists.txt#L83) is declared and only used here in place of the Python version --> why not use [PYTHON_VERSION](https://github.com/sofa-framework/SofaPython3/blob/master/CMakeLists.txt#L98). 
    - It might also be usefull to add the parameter EXACT that'll help force the python version to one (this is cumbersome on MAC OS where it is current to have multiple python version installed)
- Licenses: some remaining GPL codes remain mostly SceneCreator and in SofaTest. What should we do? Pass it to LGPL or externalize (see [#4416](https://github.com/sofa-framework/sofa/issues/4416))
- [NanoBind](https://github.com/wjakob/nanobind) an interesting alternative to pybind
- When using constant parsity pattern, a check can be added when inserting to make sure that the pattern is respected. This test has a cost
    - It could be conditioned though a data (checkIndices already existing)
    - Ideas on the use of flags set by downstream components if their pattern has changed can be more efficient
    - Doubt about the interest of the block3x3 optimization case


### SOFA PR review
- [#4422 [sofaInfo] Fix compilation and behavior](https://github.com/sofa-framework/sofa/pull/4422)
Depends on PR on ci
→ ready
- [#4420 [All] Fix subplugin regression tests](https://github.com/sofa-framework/sofa/pull/4420)
Create issue to rethink the way it is done: maybe centralize the regression-tests files in Regression plugin.
→ ready
- [#4410 [All] Rename license file into LICENSE-LGPL.md to follow github repository rules](https://github.com/sofa-framework/sofa/pull/4410)
Wait for removing of remaining GPL files then ready
→ keep to review
- [#4396 [Type] Refactor Mat](https://github.com/sofa-framework/sofa/pull/4396)
→ ready
- [#4395 [VolumetricRendering][SofaCUDA] Move CUDA files related to VolumetricRendering](https://github.com/sofa-framework/sofa/pull/4395)
Add symetry and remove entrelacing folders. A dedicated discussion took place, we came up to [this proposal](https://github.com/sofa-framework/sofa/pull/4395/#issuecomment-1884626282)
→ keep to review
- [#4370 [LinearSolver.Direct] Introduce other ordering methods in SparseLDL through Eigen](https://github.com/sofa-framework/sofa/pull/4370)
Create issue for AMD : not compiling and correct the unit tests.
→ keep to review
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
Add comments
→ ready
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
→ keep to review

### PR merged within the week
- [#4417 [README] Minor update badges](https://github.com/sofa-framework/sofa/pull/4417)
- [#4389 [Constraint.Lagrangian.Solver] Fix assert in GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/4389)
- [#4398 [VolumetricRendering] Fix the compilation](https://github.com/sofa-framework/sofa/pull/4398)


----
# 03/01/2024

### News
- [Agenda 2024](https://www.sofa-framework.org/sofa-events/agenda-2024/) is released! **_Save the dates!!_**
    - Next STC#17 will be held in Strasbourg on June 10-12
    - SOFA Week 2024 will be held in Lille on Nov 25-29
- Preparation of the upcoming release v23.12 started

### Technical discussions
- Issue raised in discussions [#4281](https://github.com/sofa-framework/sofa/discussions/4281) about update of anisotropic inertia matrix for rigids

### SOFA PR review
- [#4410 [All] Rename license file into LICENSE-LGPL.md to follow github repository rules](https://github.com/sofa-framework/sofa/pull/4410)
Changed the license file to allow github to display the license in the *about* part of github.
This would add problems with the gui and/or the plugins that are not in LGPL. Still requires some discussion. 
→ keep to review
- [#4398 [VolumetricRendering] Fix the compilation](https://github.com/sofa-framework/sofa/pull/4398)
→ ready
- [#4396 [Type] Refactor Mat](https://github.com/sofa-framework/sofa/pull/4396)
PR is fine, just a change had to be done in Multithreading FF. Alex's review would be needed
→ keep to review
- [#4395 [VolumetricRendering][SofaCUDA] Move CUDA files related to VolumetricRendering](https://github.com/sofa-framework/sofa/pull/4395)
New suggestion has been made, conclude about it with Alex
→ keep to review
- [#4389 [Constraint.Lagrangian.Solver] Fix assert in GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/4389)
→ ready
- [#4370 [LinearSolver.Direct] Introduce other ordering methods in SparseLDL through Eigen](https://github.com/sofa-framework/sofa/pull/4370)
Still one unit test failing and reviews added
→ keep to review
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
Still one unit test failing
→ keep to review

### PR merged within the week
- [#4388 [Topology.Mapping] Edge2QuadTopologicalMapping: use States directly](https://github.com/sofa-framework/sofa/pull/4388)
- [#4362 [Topology.Container.Dynamic] GeometryAlgorithms: support generic State](https://github.com/sofa-framework/sofa/pull/4362)
- [#4361 [Topology.Mapping] Edge2QuadTopologicalMapping: use Links for required QuadSet components](https://github.com/sofa-framework/sofa/pull/4361)

---


# 20/12/2023

### News
- [Agenda 2024](https://www.sofa-framework.org/sofa-events/agenda-2024/) is released! 
    - Next STC#17 will be held in Strasbourg on June 10-12
    - SOFA Week 2024 will be held in Lille on Nov 25-29
    **_Save the dates!!_**
- Preparation of the upcoming release v23.12 started

### Technical discussions
- GitHub Discussions
    - Stale action running
    - Centralized for all plugins (except SoftRobot for now)
    - Add links to the proper discussion category in each plugin README
- Metis upgrade to 5.2.1


### SOFA PR review
- [#4395 [VolumetricRendering][SofaCUDA] Move CUDA files related to VolumetricRendering](https://github.com/sofa-framework/sofa/pull/4395)
This begins a big refactoring of the SofaCUDA plugin. Externalizaing the cuda-based code of external plugins into the plugins themselves. This is a first suggestion, that will then be applied to the rest of the code. Alex wants to continue thinking about a hat plugin (having the cuda plugin inside the cpu plugin) to ease the user comprehension of what is compiled and where is everything.  
→ wip
- [#4390 [SofaSimpleGUI] Fix calls to deprecated functions](https://github.com/sofa-framework/sofa/pull/4390)
→ ready
- [#4389 [Constraint.Lagrangian.Solver] Fix assert in GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/4389)
An assert in the creation of the MultiVecCoordId appeared in Debug when constraints were not solved in velocity. See if an optional pointer would better work than a unique one.
→ keep to review
- [#4388 [Topology.Mapping] Edge2QuadTopologicalMapping: use States directly](https://github.com/sofa-framework/sofa/pull/4388)
The condition used to know if the state is mechanical to know if ApplyJ has to be called seems weak. An issue will be opened. 
→ ready
- [#4386 [github] Add new action checking PR age](https://github.com/sofa-framework/sofa/pull/4386)
→ ready
- [#4370 [LinearSolver.Direct] Introduce other ordering methods in SparseLDL through Eigen](https://github.com/sofa-framework/sofa/pull/4370)
Failing test in StaticSolver. Need to investigate and test performances. 
→ wip
- [#4362 [Topology.Container.Dynamic] GeometryAlgorithms: support generic State](https://github.com/sofa-framework/sofa/pull/4362)
→ ready
- [#4361 [Topology.Mapping] Edge2QuadTopologicalMapping: use Links for required QuadSet components](https://github.com/sofa-framework/sofa/pull/4361)
→ ready
- [#4360 [Core] BaseMapping: link mapConstraints to the "meta-alias" isMechanical](https://github.com/sofa-framework/sofa/pull/4360)
→ ready
- [#4357 [CImgPlugin] Add fetchable CImg and remove embedded cimg](https://github.com/sofa-framework/sofa/pull/4357)
→ ready
- [#4356 [Config] CMake: support interface-type target for install macro](https://github.com/sofa-framework/sofa/pull/4356)
→ ready
- [#4334 [Core] POC introduction of iterators on scene graph](https://github.com/sofa-framework/sofa/pull/4334)
Work on merging BaseContext and BaseNode should first be addressed since the iterator would need to be able to iterate on both, but they have a different inheritance.
→ suggest to close
- [#4333 [Core] Refactor VMultiOpEntry](https://github.com/sofa-framework/sofa/pull/4333)
→ wip
- [#4309 [Constraint.Projective] Implement applyConstraint from new matrix assembly API](https://github.com/sofa-framework/sofa/pull/4309)
Renamed data got reverted, now ready
→ ready
- [#4302 [Constraint] Make name of constraints more explicit](https://github.com/sofa-framework/sofa/pull/4302)
Constraints (Lagrangian and projective) got renamed. A new feature has been added to define in the ComponentChange renamed components. A check is added in the ObjectFactory to check whether the class is renamed and if so it creates the class with a warning.
→ ready


### PR merged within the week
- [#4392 [MultiThreading] Fix failing test on ParallelImplementationsRegistry](https://github.com/sofa-framework/sofa/pull/4392)
- [#4393 [Core] Remove pragma directive in cpp file](https://github.com/sofa-framework/sofa/pull/4393)
- [#4355 [LinearAlgebra] Factorize template specializations of filterValues in CRS matrix](https://github.com/sofa-framework/sofa/pull/4355)
- [#4391 [Type] Remove test of a deprecated constructor](https://github.com/sofa-framework/sofa/pull/4391)
- [#4363 [Mapping.Linear] Replace a few beginEdit by accessors](https://github.com/sofa-framework/sofa/pull/4363)
- [#4354 [GUI] Fix compilation using QDocBrowser](https://github.com/sofa-framework/sofa/pull/4354)
- [#4352 [LinearAlgebra] constexpr if statement when possible](https://github.com/sofa-framework/sofa/pull/4352)
- [#4351 [LinearAlgebra] Use class template argument deduction with MatrixExpr](https://github.com/sofa-framework/sofa/pull/4351)
- [#4348 [github] fix stale action](https://github.com/sofa-framework/sofa/pull/4348)
- [#4328 [Simulation.Core] Remove usage of ill-used nodeData in MechanicalGetNonDiagonalMassesCountVisitor and MechanicalVDotVisitor](https://github.com/sofa-framework/sofa/pull/4328)

---

# 13/12/2023

### News
- Preparation of the upcoming release v23.12 started
- Welcome to new InfinyTech3D member : Ronak Molazem. She also joined the SOFA dev team ! 

### Technical discussions
- GitHub Discussions
    - Reordering upcoming to welcome dedicated area for Community Help on Plugins
        - Question on the case of SoftRobot
        - Question on regrouping InfinyTech3D plugins (Unity ?)
    - [#4348 [github] fix stale action](https://github.com/sofa-framework/sofa/pull/4348) --> ready to update all discussions
- Test SoftRobots on CI with scene `examples/tutorials/Tripod/myproject/step7.py` and it will be fixed by adding the `serial` python package on the new builders
- Auto differentiation of simulation in SOFA: roadmap defined at the DEFROST team

### SOFA PR review
- [#4357 [CImgPlugin] Add fetchable CImg and remove embedded cimg](https://github.com/sofa-framework/sofa/pull/4357)
→ to review
- [#4356 [Config] CMake: support interface-type target for install macro](https://github.com/sofa-framework/sofa/pull/4356)
Work to go for a fetch of CImg instead of using the heavy embedded cimg. However, this is an interface and it requires some work with not-recent versions of CMake.
→ to review
- [#4355 [LinearAlgebra] Factorize template specializations of filterValues in CRS matrix](https://github.com/sofa-framework/sofa/pull/4355)
→ ready
- [#4354 [GUI] FIX QDocBrowser](https://github.com/sofa-framework/sofa/pull/4354)
To be tested in the compilation (hugtalbot)
→ then ready
- [#4352 [LinearAlgebra] constexpr if statement when possible](https://github.com/sofa-framework/sofa/pull/4352)
→ ready
- [#4351 [LinearAlgebra] Use class template argument deduction with MatrixExpr](https://github.com/sofa-framework/sofa/pull/4351)
→ ready
- [#4350 [Simulation.Core] BaseMechanicalVisitor: Deprecate rootData](https://github.com/sofa-framework/sofa/pull/4350)
→ ready
- [#4348 [github] fix stale action](https://github.com/sofa-framework/sofa/pull/4348)
→ ready 
- [#4334 [Core] POC introduction of iterators on scene graph](https://github.com/sofa-framework/sofa/pull/4334)
POC is good, doesn't compile and allow to not rely on visitors, but still rely on a need of a global conductor (not entirely "visitor-less" as we might think of). The mechanism is of interest for some core components to make the call of their methods more explicit. 
→ wip
- [#4333 [Core] Refactor VMultiOpEntry](https://github.com/sofa-framework/sofa/pull/4333)
The code doesn't compile rigth now and the goal is not yet reached. A question arised on the performance impact regarding the complexity : is it really worth it ? The cuda version may be worth it actually. 
→ wip
- [#4328 [Simulation.Core] Remove usage of ill-used nodeData in MechanicalGetNonDiagonalMassesCountVisitor and MechanicalVDotVisitor](https://github.com/sofa-framework/sofa/pull/4328)
→ ready
- [#4326 [SofaAssimp] Fix the FindAssimp.cmake](https://github.com/sofa-framework/sofa/pull/4326)
Failing on Windows, will work on future builders
→ wait for new builder and keep to review
- [#4324 [All] Changed message for scene check](https://github.com/sofa-framework/sofa/pull/4324)
Wait for [#4302](https://github.com/sofa-framework/sofa/pull/4302)
→ wait for new builder and keep to review
- [#4309 [Constraint.Projective] Implement applyConstraint from new matrix assembly API](https://github.com/sofa-framework/sofa/pull/4309)
Review to be taken into account
→ wip
- [#4302 [Constraint] Make name of constraints more explicit](https://github.com/sofa-framework/sofa/pull/4302)
UnilateralInteractionConstraint will become UnilateralLagrangeConstrainst. PR seems ready. Issue with the `SofaConstraintSolver_matrix_access_test_matrix_access`, check aliases with templates
→ to review (quickly)
- [#4266 [all] Externalize metis](https://github.com/sofa-framework/sofa/pull/4266)
Add fork of METIS to ease the process of building/packaging
→ wait for new builder
- [#4240 [all] Replace tinyxml by external tinyxml2](https://github.com/sofa-framework/sofa/pull/4240)
→ wait for new builder
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
Need to talk to Christian
→ wip


### PR merged within the week
- [#4296 [Type] Refactor Vec](https://github.com/sofa-framework/sofa/pull/4296)
- [#4242 [Topology] Check indices out-of-bound in TriangleSetTopologyContainer](https://github.com/sofa-framework/sofa/pull/4242)
- [#4338 [Haption] Partially fix the plugin](https://github.com/sofa-framework/sofa/pull/4338)
- [#4347 [github] quick fix for GHD script](https://github.com/sofa-framework/sofa/pull/4347)
- [#4330 [image] image_gui to compile with Qt6](https://github.com/sofa-framework/sofa/pull/4330)
- [#4327 [Simulation.Core] Deprecate LocalStorage feature](https://github.com/sofa-framework/sofa/pull/4327)
- [#4268  [GitHub] Add a python-based action managing discussions ](https://github.com/sofa-framework/sofa/pull/4268)
- [#4325 [ODESolver] Fix compilation with SOFA_NO_VMULTIOP ](https://github.com/sofa-framework/sofa/pull/4325)
- [#4301 [SolidMechanics] Implement buildStiffnessMatrix for PolynomialSpringsFF](https://github.com/sofa-framework/sofa/pull/4301)

---

# 06/12/2023

### News
- SOFA consortium will be at Inria’s Programme santé numérique doing a demo during the SOFA-dev meeting, Alex will be your host
- New hire at InfinyTech3D

### Technical discussions
- Haption plugin: no longer maintained. Could be externalized. In the meantime, we could make some changes so it can be compiled on the CI (to maintain compatibility with SOFA) using a fake virtuoseAPI header. Probably same conclusion with Xitact.

### SofaPython3 PR review
- [#383]
-> More information requested
- [#381 [GUIManager] Add SofaGLFW and SofaImgui at runtime](https://github.com/sofa-framework/SofaPython3/pull/381)
→ need more time to review. Review requested from the consortium
- [#380 [GUIManager] Add SofaGLFW and SofaImgui](https://github.com/sofa-framework/SofaPython3/pull/380)
→ need more time to review. Review requested from the consortium
- [#379 [Environment] Use standard python paths](https://github.com/sofa-framework/SofaPython3/pull/379)
→ ready
- [#376 [all] Fix warnings](https://github.com/sofa-framework/SofaPython3/pull/376)
→ Changes requested
- [#375 [Environment] Fix test for plugins envvars ](https://github.com/sofa-framework/SofaPython3/pull/375)
→ ready
- [#372 [CI] Update ci.yml](https://github.com/sofa-framework/SofaPython3/pull/372)
→ Question if the PR is still relevent?
- [#352 [doc] Rebuild the sphinx documentation for SofaPython3](https://github.com/sofa-framework/SofaPython3/pull/352)
→ WIP because of merge problems. @hugo BACK TO WORK!!!

### SOFA PR review
- [#4341 [ODESolver.Backward] Convert double to SReal in NewmarkImplicitSolver](https://github.com/sofa-framework/sofa/pull/4341)
→ 
- [#4338 [Haption] Partially fix the plugin](https://github.com/sofa-framework/sofa/pull/4338)
→ 
- [#4334 [Core] POC introduction of iterators on scene graph](https://github.com/sofa-framework/sofa/pull/4334)
→ compilation failing but the feature seems interesting
- [#4333 [Core] Refactor VMultiOpEntry](https://github.com/sofa-framework/sofa/pull/4333)
→ compilation failing but the feature seems interesting 
- [#4330 [image] image_gui to compile with Qt6](https://github.com/sofa-framework/sofa/pull/4330)
→ ready. Consider using Qt6 on the CI
- [#4328 [Simulation.Core] Remove usage of ill-used nodeData in MechanicalGetNonDiagonalMassesCountVisitor and MechanicalVDotVisitor](https://github.com/sofa-framework/sofa/pull/4328)
→ changes requested: convert SReal to an integer
- [#4327 [Simulation.Core] Deprecate LocalStorage feature](https://github.com/sofa-framework/sofa/pull/4327)
→ ready
- [#4326 [SofaAssimp] Fix the FindAssimp.cmake](https://github.com/sofa-framework/sofa/pull/4326)
→ wait for new builders
- [#4325 [ODESolver] Fix compilation with SOFA_NO_VMULTIOP ](https://github.com/sofa-framework/sofa/pull/4325)
→ ready
- [#4324 [All] Changed message for scene check](https://github.com/sofa-framework/sofa/pull/4324)
→ Conflicts, and the base PR must be merged first
- [#4316 [SofaSPHFluid] Investigate CI failing regression](https://github.com/sofa-framework/sofa/pull/4316)
→ Still in WIP
- [#4309 [Constraint.Projective] Implement applyConstraint from new matrix assembly API](https://github.com/sofa-framework/sofa/pull/4309)
→ Depreciation requested
- [#4303 [image] Merge CImgPlugin into image](https://github.com/sofa-framework/sofa/pull/4303)
→ discussion on the CImg dependency. Should we move the dependency out of SOFA instead of hosting the source code?
- [#4302 [Constraint] Make name of constraints more explicit](https://github.com/sofa-framework/sofa/pull/4302)
→ Still WIP
- [#4301 [SolidMechanics] Implement buildStiffnessMatrix for PolynomialSpringsFF](https://github.com/sofa-framework/sofa/pull/4301)
→ ready
- [#4296 [Type] Refactor Vec](https://github.com/sofa-framework/sofa/pull/4296)
→ ready. Another PR is requested to restore some performances on matrices
- [#4268  [GitHub] Add a python-based action managing discussions ](https://github.com/sofa-framework/sofa/pull/4268)
→ postponed
- [#4266 [all] Externalize metis](https://github.com/sofa-framework/sofa/pull/4266)
→ wait for new builders
- [#4240 [all] Replace tinyxml by external tinyxml2](https://github.com/sofa-framework/sofa/pull/4240)
→ wait for new builders
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
→ Still need more information in the rigid case using zero compliance

### PR merged within the week
- [#4270 [All] ColorMap uses RGBAColor](https://github.com/sofa-framework/sofa/pull/4270)
- [#4263 [Type] RGBAColor: remove inheritance from type::fixed_array and use std::array to store its components](https://github.com/sofa-framework/sofa/pull/4263)
- [#4304 [SolidMechanics.Springs] Cleaning of QuadularBendingSprings](https://github.com/sofa-framework/sofa/pull/4304)
- [#4332 [FEM.Elastic] Reference instead of a copy in TriangularFEMForceField](https://github.com/sofa-framework/sofa/pull/4332)
- [#4291 [all] Fix warnings](https://github.com/sofa-framework/sofa/pull/4291)
- [#4295 [SolidMechanics.Spring] Implement buildStiffnessMatrix for TriangularBendingSprings](https://github.com/sofa-framework/sofa/pull/4295)
- [#4322 [All] Changed default plugins](https://github.com/sofa-framework/sofa/pull/4322)

---


# 29/11/2023
### News
- SOFA consortium will make a demo at Inria's [Programme santé numérique](https://gnius.esante.gouv.fr/fr/a-la-une/evenements/le-rendez-vous-du-programme-sante-numerique-dinria) on Dec 6th (Paris Santé Campus)
- Preparation of the agenda 2024

### Technical discussions
- SOFA integration into 3D Slicer: ongoing discussion with core developer team. Better define what is targeted as an integration. 
→ We must be careful of the boundaries of such integration to insure that it stays stable (only projective, only volumetric mesh etc...). Mays also be used for visualization or registration. 
- Question on Jenkins maintenance on Inria's side. They question the use of it given their gitlab solution, but it is not a solution for us because we need to stay on github. May require at some point to only rely on github actions. 
- Metis compilation for windows : maybe compile/use both version 64/32 regarding the `SReal` type
- SolidTypes : includes several pieces of codes like Frame, Transform

--- 

### SOFA PR review
- [#4320 [Collections] Remove reference to non-existing SofaSimulation](https://github.com/sofa-framework/sofa/pull/4320)
→ ready
- [#4319 [SofaCUDA] FIX compilation SofaCUDA along with SparseGrid with Cuda12](https://github.com/sofa-framework/sofa/pull/4319)
→ ready
- [#4317 [LinearSystem] Speedup computation of Jacobian matrices ](https://github.com/sofa-framework/sofa/pull/4317)
When there are interaction forcefields, those forces can be applied to multiples mechanical states. But when there isn't multiple mechanical state, the jacobean computation can be speedup by not computing the same jacobean twice. Other optimization will come in the future (particularly for MOR).
→ ready
- [#4314 [Core] Minor clean of DefaultAnimationLoop ](https://github.com/sofa-framework/sofa/pull/4314)
Cleaning codes that were factorized from the AnimateVisitor but implementing useless Lagrange constraints in the DefaultAnimationLoop
→ ready
- [#4302 [Constraint] Make name of constraints more explicit](https://github.com/sofa-framework/sofa/pull/4302)
Changes were not taken into account and this will be done further to v23.12
→ wip
- [#4301 [SolidMechanics] Implement buildStiffnessMatrix for PolynomialSpringsFF](https://github.com/sofa-framework/sofa/pull/4301)
Change timer name, possibly change `m_dimension` to `Deriv::total_size` and update license header
→ then ready
- [#4296 [Type] Refactor Vec](https://github.com/sofa-framework/sofa/pull/4296)
→ wait for [#4270](https://github.com/sofa-framework/sofa/pull/4270)
- [#4295 [SolidMechanics.Spring] Implement buildStiffnessMatrix for TriangularBendingSprings](https://github.com/sofa-framework/sofa/pull/4295)
→ ready for 24.06
- [#4294 [Sofa/MechanicalLoad/TrianglePressureForceField] Add buildStiffnessMatrix to TrianglePressureForceField](https://github.com/sofa-framework/sofa/pull/4294)
Comments not taken into account
→ back to wip
- [#4291 [all] Fix warnings](https://github.com/sofa-framework/sofa/pull/4291)
Revert change of data nbThread to keep it as int to handle negative values (corresponding to the number of cores minus this value)
→ wip
- [#4290 [Sofa.GUI.Qt] Add cmake module for QGLViewer](https://github.com/sofa-framework/sofa/pull/4290)
→ ready
- [#4270 [All] ColorMap uses RGBAColor](https://github.com/sofa-framework/sofa/pull/4270)
→ wait for [#4263](https://github.com/sofa-framework/sofa/pull/4263)
- [#4263 [Type] RGBAColor: remove inheritance from type::fixed_array and use std::array to store its components](https://github.com/sofa-framework/sofa/pull/4263)
→ ready for 24.06
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
Ask for information about zero compliance in rigid case
→ keep to review


### PR merged within the week
- [#4308 [GUI.Qt] Minor single-line cleaning](https://github.com/sofa-framework/sofa/pull/4308)
- [#4258 [LinearSolver] Remove CSparse-based linear solvers](https://github.com/sofa-framework/sofa/pull/4258)
- [#4293 [LinearAlgera, Core] Fix linking with LTO on MacOS/Clang](https://github.com/sofa-framework/sofa/pull/4293)

---

# 22/11/2023
### News

- Feedback from SOFA Week 2023 & STC #16
    - Awards: 
        - Ask for last release compatibility or a demo video
        - Ask for some slide upon inscription to have some insights on what it does
        - Add a "level of expertise" rating for the jury, for each contribution, to ponderate the grade.
    - Symposium: 
        - Be more strict on registration timeline and abstract review to guaranty quality 
        - Last minute registration for presentation will not be allowed anymore (add dead line for pres inscription)
        - Have more break time to talk and see the booths
        - Add timer to keep a hand on the clock
        - Have a last organized drink on site after the conference to debrief and cool down a bit (instead of more break time)
    - STC:
        - No question when presenting to keep the clock
        - For last six month maybe keep the presentation for the consortium --> only presentation of the next six months
        - Prepare and identify a bit more the roadmap subject to clearly define the person in charge of the roadmap
        - The sprint time is maybe not sound because of the lack of good dev tool (laptop), we cannot really make ground changing PRs. May be good to define more doable issue beforehand. It should maybe stay a place for discussion of technical subject, to be well defined (e.g. conda package)
- Late June 2024: Deformation in Robotics Summer School


### Technical discussions
- Finalize discussion on SOFA Conda packages
    - The following division has been agreed upon:
        - sofa-core (including the core that we said + the batch runSofa)
        - sofa-python3 (+ stlib)
        - sofa-beamadapter
        - sofa-modelorderreduction
        - sofa-softrobots (direct and inverse robotics)
        - sofa-cosserat
        - sofa-gl
        - sofa-gui-qt
        - _sofa-gui-glfw (glfw + imgui) --> not prioritary_
        - _sofa-advanced (with all the rest) --> not prioritary_
    - In SOFA.Gui a part of the code includes component/common which could be part of sofa-core
- Regression tests should be fixed
    - BeamAdapter: 
    - SPHFluid: references should be updated

### SOFA PR review
- [#4302 [Constraint] Make name of constraints more explicit](https://github.com/sofa-framework/sofa/pull/4302)
Discuss on InteractionLagrangian with hugo and remove all the ProjectTo on projective constraints. Add info on the name changing in dedicated file `Sofa/framework/Helper/src/sofa/helper/ComponentChange.cpp`.
→ wip
- [#4301 [SolidMechanics] Implement buildStiffnessMatrix for PolynomialSpringsFF](https://github.com/sofa-framework/sofa/pull/4301)
Launch test to check regression
→ then ready
- [#4296 [Type] Refactor Vec](https://github.com/sofa-framework/sofa/pull/4296)
Wait for rebase, tests and full build 
→ keep to review
- [#4295 [SolidMechanics.Spring] Implement buildStiffnessMatrix for TriangularBendingSprings](https://github.com/sofa-framework/sofa/pull/4295)
Use of the `AsyncSparseLDLSolver` prevents this scene to be used as a regression but highlights the use of this asynchronous direct solver
→ ready
- [#4294 [Sofa/MechanicalLoad/TrianglePressureForceField] Add buildStiffnessMatrix to TrianglePressureForceField](https://github.com/sofa-framework/sofa/pull/4294)
Discrepancy between disabling and deprecating. The PR could be split in two: add the `buildStiffnessMatrix` and deprecated the data for non-constant forces (this latter topic should re-discussed)
→ wip
- [#4291 [all] Fix warnings](https://github.com/sofa-framework/sofa/pull/4291)
Check scene errors
→ wip
- [#4290 [Sofa.GUI.Qt] Add cmake module for QGLViewer](https://github.com/sofa-framework/sofa/pull/4290)
Plugin image fails, investigate qt.config or cmake.in
→ wip
- [#4270 [All] ColorMap uses RGBAColor](https://github.com/sofa-framework/sofa/pull/4270)
Propagate consistency, CI says ok.
→ wait for [#4263](https://github.com/sofa-framework/sofa/pull/4263) ready
- [#4263 [Type] RGBAColor: remove inheritance from type::fixed_array and use std::array to store its compRGBAColoronents](https://github.com/sofa-framework/sofa/pull/4263)
→ ready
- [#4258 [LinearSolver] Remove CSparse-based linear solvers](https://github.com/sofa-framework/sofa/pull/4258)
Unit test are failing, probably due to the mis-use of `ci-depends-on`. CMake version in the plugin should be updated
→ waiting for tests, then ready


### PR merged within the week

None (too busy discussing at the [Technical Committee](https://www.sofa-framework.org/sofa-events/technical-committees/))

---


# 15/11/2023

:x: No meeting due to the [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/)!

---

# 08/11/2023
### News
- :rotating_light::rotating_light::rotating_light: Last week before the [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/):rotating_light::rotating_light::rotating_light:
- Agenda of the SOFA Technical Committee #16 will be presented
- Next July 2024: *Deformation in Robotics* Summer School

### Technical discussion
- Use of vcpkg or conan for external libraries (or simple compilation for the CI)
    - one or the other is more of a guess
    - common work (between olivier and the consortium) will append after the sofa week to speed up the release of the ne ci environement and the binaries

### SOFA PR review
- [#4274 [SofaCUDA] Dont use both version of cublas (legacy or v2)](https://github.com/sofa-framework/sofa/pull/4274)
→ ready
- [#4270 [All] ColorMap uses RGBAColor](https://github.com/sofa-framework/sofa/pull/4270)
→ wait for [#4263](https://github.com/sofa-framework/sofa/pull/4263) and ready
- [#4268  [GitHub] Add a python-based action managing discussions ](https://github.com/sofa-framework/sofa/pull/4268)
Test it internally
→ then ready
- [#4266 [all] Externalize metis](https://github.com/sofa-framework/sofa/pull/4266)
The metis package available on conda is built without the `GKRAND` option which improves the results. So it would require to install it differently, which apparently does not garantee to have the same results. May be fixed by using a mechanism of the type `find or fetch` but compatible with CMake 3.22 (same as what is done for cxxopt). But this will work only if there is one plugin dependent to metis. Eigen could be a source of inspiration
 → keep still to review 
- [#4263 [Type] RGBAColor: remove inheritance from type::fixed_array and use std::array to store its components](https://github.com/sofa-framework/sofa/pull/4263)
The PR lacks some features previously enabled by the fact that it inherited from fixed-array. Those features can be added later if needed (such as multiplication or division by a scalar). Update lifecycle versions and reply to reviews.
→ then ready
- [#4258 [LinearSolver] Remove CSparse-based linear solvers](https://github.com/sofa-framework/sofa/pull/4258)
Solver replaced with the Eigen LLT. Save the previous scenes in the new plugin.
→ wip
- [#4257 [all] Externalize nlohmann_json dependency with find or fetch mechanism](https://github.com/sofa-framework/sofa/pull/4257)
Without the find or fetch mechanism (replaced by a find_package + package manager), it may not make sense anymore
→ close
- [#4240 [all] Replace tinyxml by external tinyxml2](https://github.com/sofa-framework/sofa/pull/4240)
Wait for new CI builders
→ keep still to review
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
Factorize the boiler plate code in traits (sofa::type). In rigid cases, is this normal to have zero compliance?
→ wip

### PR merged within the week
- [#4273 [all] Externalize cxxopts](https://github.com/sofa-framework/sofa/pull/4273)
- [#4279 [Topology.Mapping] SimpleTesselatedHexaTopologicalMapping: use correct type for Index](https://github.com/sofa-framework/sofa/pull/4279)
- [#4267 [github] Fix name of PR author in GitHub workflows](https://github.com/sofa-framework/sofa/pull/4267)
- [#4259 [Helper] ADD option to cmake for advanced timer](https://github.com/sofa-framework/sofa/pull/4259)
- [#4251 [Type, Helper] Remove unused __STL_MEMBER_TEMPLATES parts](https://github.com/sofa-framework/sofa/pull/4251)
- [#4272 [all] Fix headeronly extlibs licenses](https://github.com/sofa-framework/sofa/pull/4272)
- [#4269 [FEM, Mapping] dont mix type::fixed_array and type::Vec](https://github.com/sofa-framework/sofa/pull/4269)

---

# 01/11/2023

:x: No meeting due to the feast of All Saints (French day off). See you next week for the last SOFA dev meeting before the [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/)!

---

# 25/10/2023
### News
- :rotating_light::rotating_light: 3 weeks before the [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/):rotating_light::rotating_light: Register and join the force :zap:
- Training session on [ModelOrderReduction plugin](https://github.com/SofaDefrost/ModelOrderReduction/) took place. [Request](https://www.sofa-framework.org/sofa-events/sofa-training-sessions/) your own anytime!
- Next sessions will be held on webex https://www.sofa-framework.org/sofa-dev-meeting
- MacOS releases for 23.06 has been generated!

### Technical discussions
- Some installation isssues
    - SOFA on MacOS due to Apple certificate
    - Caribou: Paul will propose an install script
- Roadmap of the conda package
    - new versions of libraries are needed (e.g. tinyxml)
    - this needs the `find_or_fetch` feature, therefore an upgrade CMake >= 3.24 -> wait for the 23.12 release, which should be performed as soon as possible early December
    - csparse: we said il last meeting that it could be totally take out of the core. Alexandre will deal with it.
    - Json dependency on AdvancedTimer (header only): make it `find_or_fetch` or remove it? Olivier already made a PR implementing this mechanism but we could remove it totally for the next release
    - add a mechanism making this `find_or_fetch` mechanism optional
- Sort [issues](https://github.com/sofa-framework/sofa/issues?q=is%3Aissue+is%3Aopen+label%3ASTC%2316) in preparation of STC#16
- On the timers we want to add CMake option to have the choice between:
    - No time
    - Tracy
    - Advanced timer
    - Tracy + advanced

### SOFA PR review
- [#4256 [example] Speedup TorusFall with parallel inverse product](https://github.com/sofa-framework/sofa/pull/4256)
→ ready
- [#4255 [LinearSolver] Implement parallel inverse product for all linear solvers](https://github.com/sofa-framework/sofa/pull/4255)
Sometimes SparseLDL is more efficient sometime it's eigen. Need some try to know which one is the best one. May impact the CUDA solvers for Hadrien.
→ ready
- [#4253 [LinearAlgebra] Support 6x6 matrices accumulation in BaseMatrix](https://github.com/sofa-framework/sofa/pull/4253)
Add issue to deprecate the MatrixX typedef and replace in all the code
→ ready
- [#4251 [Type, Helper] Remove unused __STL_MEMBER_TEMPLATES parts](https://github.com/sofa-framework/sofa/pull/4251)
→ ready
- [#4248 [LinearAlgebra] Speedup accumulation on BTDMatrix](https://github.com/sofa-framework/sofa/pull/4248)
Tested by Fred and there is indeed a speedup on Windows but stangely not on Ubuntu. 
→ ready
- [#4242 [Topology] Check indices out-of-bound in TriangleSetTopologyContainer](https://github.com/sofa-framework/sofa/pull/4242)
Maybe the problem is wrongly identified. This may be due to using a wrong component to construct the SubsetTopology. May be fixed by using a `SubsetTopologicalMapping`. 
→ keep to review
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
Ci scene tests still don't work, investigate why.
→ wip
### PR merged within the week
- [#4236 [LinearAlgebra] Robustify accesses to empty matrices](https://github.com/sofa-framework/sofa/pull/4236)
- [#4247 [MatrixAccumulator] adds 6x6 matrix handling](https://github.com/sofa-framework/sofa/pull/4247)
- [#4244 [all] Remove TODO.md](https://github.com/sofa-framework/sofa/pull/4244)
- [#4245 [all] Add the folder sofa-launcher to the resources component](https://github.com/sofa-framework/sofa/pull/4245)
- [#4238 [all] Fix warnings](https://github.com/sofa-framework/sofa/pull/4238)

---

# 18/10/2023
### News
- :rotating_light: Less than a month before the [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/):rotating_light: Make sure you registered!!!
- Felix Vanneste is back in the Defrost team to work on the [ModelOrderReduction plugin](https://github.com/SofaDefrost/ModelOrderReduction/)
- Next sessions will be held on webex https://www.sofa-framework.org/sofa-dev-meeting


### Technical discussions
- The configuration/version of the OS and associated librairies should be updated on the CI : the default rule is use the current ubuntu ditribution version (the one shipped with apt). But the version can be upgraded locally when required and not breaking
  - Future requiremnt will be CMake >= 3.24 
  - Update to a new version of MSVC 2022
  - This will be widely discussed at the [STC#16](https://www.sofa-framework.org/sofa-events/sofa-week-2023/#STC)
- Regression plugin failed running scene from external plugins due to path issues (e.g. BeamAdapter will failed as long as this is not fixed)
- CI minimal configuration should now include the Multithreading plugin
- New SOFA main scene has been presented by Paul: now optimizing it
  - A bit disapointing in term of perf regarding the number of object. May be good to show the number of constraints in real time and/or show mor objects (little logos)
  - May require to ship BeamAdapter with SOFA
  - Paul will release his plugin contining the scene
- Alexandre attempted to assemble matrices faster and shared his feedback
  - Mechanical contribution to a matrix a done in two steps : computation then assembling (insertion in non-neglectible in term of computation time)
  - The idea was to do the insertion in a dedicated asynchronous thread → forced to add an intermediate queue to store local contribution and insert in a lock-free way
  - Contribution computation is sped up with this but the queue reading (depilation) takes a lot of time leading to no speed up at all
  

### SOFA PR review
- [#4242 [Topology] Check indices out-of-bound in TriangleSetTopologyContainer](https://github.com/sofa-framework/sofa/pull/4242)
The test is of interest. But the resulting behavior should be changed. It would require to put the component state to invalid ? Wait for Erik expertise.
→ keep to review
- [#4240 [all] Replace tinyxml by external tinyxml2](https://github.com/sofa-framework/sofa/pull/4240)
Need the find or fetch mechanism otherwise the PR will not work on the CI. 
→ wip
- [#4238 [all] Fix warnings](https://github.com/sofa-framework/sofa/pull/4238)
Change C-style cast into C++ cast (narrow_cast) than ready 
→ keep to review
- [#4236 [LinearAlgebra] Robustify accesses to empty matrices](https://github.com/sofa-framework/sofa/pull/4236)
Paul will test the perf, else use `isInvalid` then ready
→ keep to review
- [#4234 [Mapping] add scale to rigid mapping to scale the initial mapping](https://github.com/sofa-framework/sofa/pull/4234)
Change too specific (done as an example for a user), PR will be closed
→ closed
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
Scene test failing, Erik is notified
→ wip


### PR merged within the week
- [#4213 [Constraint.Lagrangian.Solver] Another step to factorize both constraint solvers](https://github.com/sofa-framework/sofa/pull/4213)
- [#4237 [all] Forgotten scoped timers](https://github.com/sofa-framework/sofa/pull/4237)
- [#4235 [Helper] Update ComponentChange for MechanicalMatrixMapper](https://github.com/sofa-framework/sofa/pull/4235)
- [#4227 [SofaCUDA] Move cuda GUI dependent code](https://github.com/sofa-framework/sofa/pull/4227)
- [#4220 [LinearSolver.Direct] Better distribution of tasks among threads](https://github.com/sofa-framework/sofa/pull/4220)

---

# 11/10/2023
### News
- Are you already registered? [SOFA Week 2023 registration](https://www.sofa-framework.org/sofa-events/sofa-week-2023/registration/) is compulsory to join us in Paris


### Technical discussions
- Now a merge option in PR on GitHub
More rigorous and avoids problems with master. We need to do it in order to not do it multiple times. 
Always merge master on the branch and not rebase: don't lose the history. 
If this system becomes too blocking in terme of testing, consider modifying the CI (remove master compilation and only relly on the nightly build because each commit on the master branch will be tested before the merge) ?
- [#4221](https://github.com/sofa-framework/sofa/issues/4221) Use of embedded external dependencies
Conda integration : Request to clean up external SOFA dependencies linked statically.
For header only libraries -> find or fetch mechanism (if not present in the environmenet, its sources are fetched and compiled by us)
For static libraries -> make them shared
Cas particuliers:
  - *New mat* : take out the plugin to make it stand-alone, so as not to lose the work but no longer include it. 
  - *miniFlowVR* : also to take out
  - *json nlohmann* : in the long term remove this dependency
  - Tiny xml : find or fetch (in the long term isolate the feature and 'find or deactivates')
  - *cspare* : sparseLDL implements nearly everything it uses -> no real dependency on cspare. But other lesser-used objects depend on it, and we could take them out. 
  - *Metis* : no need to worry about 'finding or fetching' as the embedded version is up to date.
- Regression tests on windows are not launching but it will be fixed quickly.

### SOFA PR review
- [#4227 [SofaCUDA] Move cuda GUI dependent code](https://github.com/sofa-framework/sofa/pull/4227)
Strange to have to look for cspare because it is shiped with CUDA.
→ ready
- [#4226 [DetectionOutput] New: added barycentric coords](https://github.com/sofa-framework/sofa/pull/4226)
Provide an example/context (plugin using it) of use to see the interest of the contribution.
Still alot to do to integrate it in a mor standardized way to be more generic regarding the type of element.
Would need unit tests.
→ wip
- [#4220 [LinearSolver.Direct] Better distribution of tasks among threads](https://github.com/sofa-framework/sofa/pull/4220)
→ ready
- [#4219 [CollisionModel] New: added collision layer property](https://github.com/sofa-framework/sofa/pull/4219)
Provide an example/context (plugin using it) of use to see the interest of the contribution. See how he handles differences in groupe/layers.
This might remplace the group mechanism but would require to be able to have have multiple layers.
Add unit tests
→ wip 
- [#4213 [Constraint.Lagrangian.Solver] Another step to factorize both constraint solvers](https://github.com/sofa-framework/sofa/pull/4213)
Factorise code between GenericConstraintSolver and LCPConstraintSolver. LCP is important to keep because it converges more quickly and is a bit faster for only unilateral constraints.
Test performances then ready
→ keep to review
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
Take changes into account
→ wip
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
Fix compilation then ready
→ wip

### PR merged within the week
- [#4210 [all] Fix mismatch on explicit template instantiations](https://github.com/sofa-framework/sofa/pull/4210)
- [#4190 [Topology.Container] Update and rename methods in EdgeSetGeometryAlgorithms to compute barycentric coordinates](https://github.com/sofa-framework/sofa/pull/4190)
- [#4198 [GUI.Qt] Fix libQGLViewer cmake install](https://github.com/sofa-framework/sofa/pull/4198)
- [#4168 [BatchGUI] Show progress bar](https://github.com/sofa-framework/sofa/pull/4168)
- [#4180 [LinearSolver.Direct] SparseLDL: Fix crash in addJMInvJtLocal](https://github.com/sofa-framework/sofa/pull/4180)
- [#4172 [LinearSystem] Assemble non-mapped and mapped matrices in parallel](https://github.com/sofa-framework/sofa/pull/4172)
- [#4158 [LinearSystem] Introduce constant sparsity matrix assembly](https://github.com/sofa-framework/sofa/pull/4158)
- [#4138 [MultiThreading] Introduce parallel CG](https://github.com/sofa-framework/sofa/pull/4138)
- [#4192 [Topology.Container] Remove method writeMSHfile in GeometryAlgorithms components](https://github.com/sofa-framework/sofa/pull/4192)
- [#4195 [Constraint.Lagrangian.Solver] GenericConstraintSolver: avoid repeated allocation in loops](https://github.com/sofa-framework/sofa/pull/4195)
- [#4133 [Core] Store default value in a Data](https://github.com/sofa-framework/sofa/pull/4133)


----

# 04/10/2023
### News
- SOFA Week 2023: [first registered participants are here](https://www.sofa-framework.org/sofa-events/sofa-week-2023/#Participants), book your seats!
- Enjoy the new plugin lists online: https://www.sofa-framework.org/applications/plugins/
- You like checking performances? Discover Alex's [integration of Tracy](https://github.com/sofa-framework/sofa/discussions/4209)


### Technical discussions
- Topological changes: current implementation by InfinyTech3D (higher level like: split a triangle in 2, split a triangle in 3)
    - \*\*SetGeometryAlgorithms: are the only components accessing both the topology and the dofs. It already implements several topological methods
    - an additional folder will be added in `Sofa.Component.Topology.Container.Dynamic` including all these files/header
- Conda package update:
    - Full review received on the PR on conda-forge: management of linking with static libraries, all external projects not header-only should be used through associated conda packages
    - restore the linux support: solved!
    - MacOS failure: `Fatal Python error: PyMUTEX_LOCK(gil->mutex) failed`
- Sort [STC#16 labels](https://github.com/sofa-framework/sofa/labels/STC%2316)
- CI: set up a new Ubuntu v22.04 LTS builder. Question came about the library versions: homogeneize all versions Linux/Mac/Windows


### SOFA PR review
- [#4213 [Constraint.Lagrangian.Solver] Another step to factorize both constraint solvers](https://github.com/sofa-framework/sofa/pull/4213)
Need more time to review the code
→ keep to review
- [#4210 [all] Fix mismatch on explicit template instantiations](https://github.com/sofa-framework/sofa/pull/4210)
→ ready
- [#4205 [Lagrangian.Correction] Add callbacks to check zero compliance ](https://github.com/sofa-framework/sofa/pull/4205)
Suggestion to take into account, then ready
→ keep to review
- [#4198 [GUI.Qt] Fix libQGLViewer cmake install](https://github.com/sofa-framework/sofa/pull/4198)
Wait for the MacOS CI
→ keep to review
- [#4195 [Constraint.Lagrangian.Solver] GenericConstraintSolver: avoid repeated allocation in loops](https://github.com/sofa-framework/sofa/pull/4195)
→ ready
- [#4194 [Geometry] Update method intersectionWithEdge signature and redirect all methods to it in EdgeSetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/4194)
Suggested changes applied but now compilation fails. The PR rised quesiton about the Equality threashold that is currently globally set and should be related to the scene size. To be discussed during the STC. Revert suggestion.
→ wip
- [#4192 [Topology.Container] Remove method writeMSHfile in GeometryAlgorithms components](https://github.com/sofa-framework/sofa/pull/4192)
→ ready
- [#4190 [Topology.Container] Update and rename methods in EdgeSetGeometryAlgorithms to compute barycentric coordinates](https://github.com/sofa-framework/sofa/pull/4190)
Test CI MacOS then ready
→ ready 
- [#4172 [LinearSystem] Assemble non-mapped and mapped matrices in parallel](https://github.com/sofa-framework/sofa/pull/4172)
→ ready
- [#4168 [BatchGUI] Show progress bar](https://github.com/sofa-framework/sofa/pull/4168)
Reviews taken into account. Let's test it on MacOS and check the output on the CI. Then ready
→ ready
- [#4163 [all] Deprecates the hard coded interactions in components](https://github.com/sofa-framework/sofa/pull/4163)
Agreement that interactions should not be in any component but only in controllers. Controllers should be implemented to keep the desired features. Work on the transition / lifecycle. This last element is missing and should be implemented, then ready
→ wip
- [#4158 [LinearSystem] Introduce constant sparsity matrix assembly](https://github.com/sofa-framework/sofa/pull/4158)
Special cases of use will be trated correspondly when necessary
→ ready
- [#4133 [Core] Store default value in a Data](https://github.com/sofa-framework/sofa/pull/4133)
Changes taken into account
→ ready


### PR merged within the week
- [#4187 [examples] Fix warning of UncoupledCC in caduceus](https://github.com/sofa-framework/sofa/pull/4187)
- [#4203 [all] Replace ScopedAdvancedTimers by macros](https://github.com/sofa-framework/sofa/pull/4203)
- [#4177 [all] Generalize the usage of ScopedAdvancedTimer](https://github.com/sofa-framework/sofa/pull/4177)
- [#4182 [Config] Integrate Tracy profiler](https://github.com/sofa-framework/sofa/pull/4182)

---

# 27/09/2023
### News
- SOFA Week 2023: [first registered participants are here](https://www.sofa-framework.org/sofa-events/sofa-week-2023/#Participants), book your seats!
- New plugin for [ViscoElasticity](https://www.sofa-framework.org/applications/plugins/visco-elasticity/) is now available!


### Technical discussions
- Update regarding SofaCUDA plugins: GPU thesis plugins are now open. Would be interesting to compare it to the Defrost [SofaCUDALinearSolver](https://github.com/SofaDefrost/SofaCUDALinearSolver)
- HPC seminar at Inria ([CR available here](https://gitlab.inria.fr/sed-hpc/seminar-dev-tech))
    - [Scotch](https://gitlab.inria.fr/scotch/scotch): package for graph and mesh/hypergraph partitioning, graph clustering, and sparse matrix ordering
    - [SolverStack](https://solverstack.gitlabpages.inria.fr/): HPC linear algebra solver stack
    - [MoReFem](https://showroom.saclay.inria.fr/asset/morefem/): high-performance scientific computing library for numerical simulation of multi-physical phenomena, based on the PETSc linear algebra library
- Revive the [Pardiso plugin](https://www.sofa-framework.org/applications/plugins/pardiso-contact-solver/). Problem : it is not portable and the license is not open. It has been integrated to Intel MKL library, maybe create a plugin on this library for SOFA?


### SOFA PR review 
- [#4187 [examples] Fix warning of UncoupledCC in caduceus](https://github.com/sofa-framework/sofa/pull/4187)
Understand how the `defaultCompliance` data is used. A new PR should be open to filter zero values in `defaultCompliance` or `compliance` (issue [#4202](https://github.com/sofa-framework/sofa/issues/4202))
→ keep to review
- [#4182 [Config] Integrate Tracy profiler](https://github.com/sofa-framework/sofa/pull/4182)
Possible integration of Tracy in ImGUI (an issue is created [#4200](https://github.com/sofa-framework/sofa/issues/4200) to discuss at STC#16).
→ ready
- [#4180 [LinearSolver.Direct] SparseLDL: Fix crash in addJMInvJtLocal](https://github.com/sofa-framework/sofa/pull/4180)
A more global discussion could be about questioning the use of sofa::vectors vs the std version and lighten our implementation. Else ready.
→ ready
- [#4179 [LinearAlgebra] Fix segfault when accessing and empty CSR matrix (through iterators)](https://github.com/sofa-framework/sofa/pull/4179)
Alex wants to go through it more deeply to really indentify the problem.
→ wip
- [#4177 [all] Generalize the usage of ScopedAdvancedTimer](https://github.com/sofa-framework/sofa/pull/4177)
Issue created [#4199](https://github.com/sofa-framework/sofa/issues/4199) on the `valSet` problem then merge.
→ ready
- [#4172 [LinearSystem] Assemble non-mapped and mapped matrices in parallel](https://github.com/sofa-framework/sofa/pull/4172)
A question arised on the default behavior: should it be monothread or multithreaded by default. It has been decided to leave it monothreaded to avoid any result consistency and complete the [Multithread](https://www.sofa-framework.org/community/doc/using-sofa/performances/improve-performances/) dedicated documentation page. Update the `d_parallelAssemblyIndependentMatrices` default value
→ keep to review
- [#4168 [BatchGUI] Show progress bar](https://github.com/sofa-framework/sofa/pull/4168)
Interesting and usefull : require to test the scene tests with the pr to see the behavior of the logs with this output. Update the license requirements for the 'indicators.hpp'. Allow to hide the progress bar. One failing test with `runSofa  -n infinite`
→ keep to review
- [#4163 [all] Deprecates the hard coded interactions in components](https://github.com/sofa-framework/sofa/pull/4163)
This PR removes important mechanism without giving an alternative (recoding a controller). It is necessary to provide those controler to keep the features or remove these components from the PR. An issue will be created regarding the mesh exporter/loader standardization
→ keep to review
- [#4158 [LinearSystem] Introduce constant sparsity matrix assembly](https://github.com/sofa-framework/sofa/pull/4158)
Unitary tests are fixed. Only meaningfull for compressed models. Need one test with needle insertion then merge
→ keep to review
- [#4138 [MultiThreading] Introduce parallel CG](https://github.com/sofa-framework/sofa/pull/4138)
Investigate the timeout. Rebase with the PR reducing logs of Fred, see if this changes something
→ keep to review


### PR merged within the week
- [#4189 [LinearSystem] MatrixLinearSystem: add registration in the factory for BTDMatrix6](https://github.com/sofa-framework/sofa/pull/4189)
- [#4191 [Config] CMake: Dont check for IPO at every configure step](https://github.com/sofa-framework/sofa/pull/4191)
- [#4193 [SofaCarving] Fix warnings in SofaCarving_test due to use of deprecated methods](https://github.com/sofa-framework/sofa/pull/4193)
- [#4185 [Constraint.Lagrangian.Solver] Clean both constraint solvers](https://github.com/sofa-framework/sofa/pull/4185)
- [#4184 [Scene] Eigen3-SVD.scn: disable printLog](https://github.com/sofa-framework/sofa/pull/4184)
- [#4160 [all] Use SimulationInitDoneEvent instead of AnimateBeginEvent](https://github.com/sofa-framework/sofa/pull/4160)
- [#4046 [MechanicalLoad] Use prefix d_ in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/4046)
- [#4151 [Mass] Fix UniformMass vertexMass value should not be set to 0 if nbr of points reach 0](https://github.com/sofa-framework/sofa/pull/4151)
- [#4170  [Constraint.Lagrangian.Solver] LCPConstraintSolver: remove useless computation if printLog is enabled](https://github.com/sofa-framework/sofa/pull/4170)

---

# 27/09/2023
### News
- SOFA Week 2023: [first registered participants are here](https://www.sofa-framework.org/sofa-events/sofa-week-2023/#Participants), book your seats!
- New plugin for [ViscoElasticity](https://www.sofa-framework.org/applications/plugins/visco-elasticity/) is now available!


### Technical discussions
- Update regarding SofaCUDA plugins: GPU thesis plugins are now open. Would be interesting to compare it to the Defrost [SofaCUDALinearSolver](https://github.com/SofaDefrost/SofaCUDALinearSolver)
- HPC seminar at Inria ([CR available here](https://gitlab.inria.fr/sed-hpc/seminar-dev-tech))
    - [Scotch](https://gitlab.inria.fr/scotch/scotch): package for graph and mesh/hypergraph partitioning, graph clustering, and sparse matrix ordering
    - [SolverStack](https://solverstack.gitlabpages.inria.fr/): HPC linear algebra solver stack
    - [MoReFem](https://showroom.saclay.inria.fr/asset/morefem/): high-performance scientific computing library for numerical simulation of multi-physical phenomena, based on the PETSc linear algebra library
- Revive the [Pardiso plugin](https://www.sofa-framework.org/applications/plugins/pardiso-contact-solver/). Problem : it is not portable and the license is not open. It has been integrated to Intel MKL library, maybe create a plugin on this library for SOFA?


### SOFA PR review 
- [#4187 [examples] Fix warning of UncoupledCC in caduceus](https://github.com/sofa-framework/sofa/pull/4187)
Understand how the `defaultCompliance` data is used. And filter zero values. 
→ keep to review
- [#4182 [Config] Integrate Tracy profiler](https://github.com/sofa-framework/sofa/pull/4182)
Possible integration of Tracy in ImGUI (an issue is created [#4200](https://github.com/sofa-framework/sofa/issues/4200) to discuss at STC#16).
→ ready
- [#4180 [LinearSolver.Direct] SparseLDL: Fix crash in addJMInvJtLocal](https://github.com/sofa-framework/sofa/pull/4180)
A more global discussion could be about questioning the use of sofa::vectors vs the std version and lighten our implementation. Else ready.
→ ready
- [#4179 [LinearAlgebra] Fix segfault when accessing and empty CSR matrix (through iterators)](https://github.com/sofa-framework/sofa/pull/4179)
Alex wants to go through it more deeply to really indentify the problem.
→ wip
- [#4177 [all] Generalize the usage of ScopedAdvancedTimer](https://github.com/sofa-framework/sofa/pull/4177)
Issue created [#4199](https://github.com/sofa-framework/sofa/issues/4199) on the `valSet` problem then merge.
→ ready
- [#4172 [LinearSystem] Assemble non-mapped and mapped matrices in parallel](https://github.com/sofa-framework/sofa/pull/4172)
A question arised on the default behavior: should it be monothread or multithreaded by default. It has been decided to leave it monothreaded to avoid any result consistency and complete the [Multithread](https://www.sofa-framework.org/community/doc/using-sofa/performances/improve-performances/) dedicated documentation page. Update the `d_parallelAssemblyIndependentMatrices` default value
→ keep to review
- [#4168 [BatchGUI] Show progress bar](https://github.com/sofa-framework/sofa/pull/4168)
Interesting and usefull : require to test the scene tests with the pr to see the behavior of the logs with this output. Update the license requirements for the 'indicators.hpp'. Allow to hide the progress bar. One failing test with `runSofa  -n infinite`
→ keep to review
- [#4163 [all] Deprecates the hard coded interactions in components](https://github.com/sofa-framework/sofa/pull/4163)
This PR removes important mechanism without giving an alternative (recoding a controller). It is necessary to provide those controler to keep the features or remove these components from the PR. An issue will be created regarding the mesh exporter/loader standardization
→ keep to review
- [#4158 [LinearSystem] Introduce constant sparsity matrix assembly](https://github.com/sofa-framework/sofa/pull/4158)
Unitary tests are fixed. Only meaningfull for compressed models. Need one test with needle insertion then merge
→ keep to review
- [#4138 [MultiThreading] Introduce parallel CG](https://github.com/sofa-framework/sofa/pull/4138)
Investigate the timeout. Rebase with the PR reducing logs of Fred, see if this changes something
→ keep to review


### PR merged within the week
- [#4189 [LinearSystem] MatrixLinearSystem: add registration in the factory for BTDMatrix6](https://github.com/sofa-framework/sofa/pull/4189)
- [#4191 [Config] CMake: Dont check for IPO at every configure step](https://github.com/sofa-framework/sofa/pull/4191)
- [#4193 [SofaCarving] Fix warnings in SofaCarving_test due to use of deprecated methods](https://github.com/sofa-framework/sofa/pull/4193)
- [#4185 [Constraint.Lagrangian.Solver] Clean both constraint solvers](https://github.com/sofa-framework/sofa/pull/4185)
- [#4184 [Scene] Eigen3-SVD.scn: disable printLog](https://github.com/sofa-framework/sofa/pull/4184)
- [#4160 [all] Use SimulationInitDoneEvent instead of AnimateBeginEvent](https://github.com/sofa-framework/sofa/pull/4160)
- [#4046 [MechanicalLoad] Use prefix d_ in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/4046)
- [#4151 [Mass] Fix UniformMass vertexMass value should not be set to 0 if nbr of points reach 0](https://github.com/sofa-framework/sofa/pull/4151)
- [#4170  [Constraint.Lagrangian.Solver] LCPConstraintSolver: remove useless computation if printLog is enabled](https://github.com/sofa-framework/sofa/pull/4170)


----


# 20/09/2023
### News
- SOFA Week 2023: [first registered participants are here](https://www.sofa-framework.org/sofa-events/sofa-week-2023/#Participants), book your seats!
- [SoftRobots.Inverse](https://github.com/SofaDefrost/SoftRobots.Inverse/) plugin is now open-source!



### Technical discussions
- Vladimir Poliakov working on a training simulator for hysteroscopy. He implemented an asynchronous GUI with adaptive time step (with a maximum garanteeing the simulation stability). Vladimir will soon be leaving back in KU Leuven, feel free to take a look at [filosofia](https://gitlab.com/polyakovkrylo/filasofia) and the coupling with [filament](https://github.com/google/filament).
Parallel of simulation and rendering logically shows better performances than runSofa, this is something we could get inspired from.
Vladimir will soon make his pending changes in SOFA as PRs.
- Rising interest in SOFAGLFW+ImGui which could/should replace runSofa. Modularization of ImGui would be a plus
- Scene tests run all examples even in plugins and when multithreading is involved, many timeouts occur
- Prefabs should be deeply rediscussed
- SOFA Vedo : have a visualization tool for python. Robin should discuss with Samuel to evaluate the need of this feature.
- Profiler Tracy [#4182](https://github.com/sofa-framework/sofa/pull/4182) -> nice tool for profiling execution with good insights. (see pr review)


### SOFA PR review
- [#4182 [Config] Integrate Tracy profiler](https://github.com/sofa-framework/sofa/pull/4182)
Presentation done by Alex with a multithreaded example. Each ScopedTimer is replaced by a macro and is visible in the profiler. Tracy needs to be launched first as a server, then runSofa as a client.
Test must still be conducted whether Tracy affects the performances.
We should be able to remove completely timers.
- [#4179 [LinearAlgebra] Fix segfault when accessing and empty CSR matrix (through iterators)](https://github.com/sofa-framework/sofa/pull/4179)
An alternative change should be made to ensure that iterator begin = end when the structure is empty, assess performances and add a test to avoid reproducing the issue
→ wip (keep to review)
- [#4158 [LinearSystem] Introduce constant sparsity matrix assembly](https://github.com/sofa-framework/sofa/pull/4158)
PR to be tested on different use case (needle insertion, beams) + to be reviewed. 
→ keep to review
- [#4151 [Mass] Fix UniformMass vertexMass value should not be set to 0 if nbr of points reach 0](https://github.com/sofa-framework/sofa/pull/4151)
→ ready 
- [#4138 [MultiThreading] Introduce parallel CG](https://github.com/sofa-framework/sofa/pull/4138)
A lot of timeouts. Test with freshly rebooted VM and see if the timeouts are caused by the vm itself or the pr. 
→ keep to review
- [#4046 [MechanicalLoad] Use prefix d_ in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/4046)
→ wait for CI then ready


### PR merged within the week
- [#4144 [Constraint.Projective] Implement applyConstraint in LinearMovementConstraint](https://github.com/sofa-framework/sofa/pull/4144)
- [#4075 [all] Remove some simple uses of bwdInit()](https://github.com/sofa-framework/sofa/pull/4075)
- [#4181 [Helper] Fix warning in MeshTopologyLoader.cpp](https://github.com/sofa-framework/sofa/pull/4181)
- [#4164 [Topology.Grid] Fix SparseGridTopology and SparseGridRamificationTopology crash at init if mesh file is not found](https://github.com/sofa-framework/sofa/pull/4164)
- [#4165 [Topology] Rename Edge::pointBaryCoefs into Edge::getBarycentricCoordinates](https://github.com/sofa-framework/sofa/pull/4165)
- [#4171 [GitHub] filter action if not on sofa-framework repository ](https://github.com/sofa-framework/sofa/pull/4171)
- [#4142 [Sofa.GL] Fix doDrawVisual for OglLabel](https://github.com/sofa-framework/sofa/pull/4142)

---

# 13/09/2023
### News
- SOFA Week 2023: [first registered participants are here](https://www.sofa-framework.org/sofa-events/sofa-week-2023/#Participants), book your seats!
- Final version of the [SofaPython3 documentation is now online](https://sofapython3.readthedocs.io/en/latest/)!
- New open-source plugin for [Design Optimization](https://www.sofa-framework.org/applications/plugins/design-optimization/)



### Technical discussions
- CI MacOS still down
- New Ubuntu CI : 22.04
- Release of GPU codes: discussion incoming to sort codes
- Investigate Jenkins configuration options (minimal/standard/full): CMakePreset.json could be used



### SOFA PR review
- [#4160 [all] Use SimulationInitDoneEvent instead of AnimateBeginEvent](https://github.com/sofa-framework/sofa/pull/4160)
Unit tests failing
→ wip
- [#4138 [MultiThreading] Introduce parallel CG](https://github.com/sofa-framework/sofa/pull/4138)
Performance issues noticed by Paul, now fixed by Alex. To be tested again. A regression test should be added to make sure that the single- and multi-threaded give the same results (make sure it is active, and maybe activated by default)
→ keep to review
- [#4075 [all] Remove some simple uses of bwdInit()](https://github.com/sofa-framework/sofa/pull/4075)
[#4160](https://github.com/sofa-framework/sofa/pull/4160) uses the event to expert at begin. Conflict to solve and unit test failing.
→ wip
- [#4046 [MechanicalLoad] Use prefix d_ in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/4046)
Reviews to take into account 
→ wip
- [#3938 [Sofa.Core] Implements a template deduction system in the object factory](https://github.com/sofa-framework/sofa/pull/3938)
This PR along with the [#3987](https://github.com/sofa-framework/sofa/pull/3987) implements two possible mechanisms (implicit and explicit) to deduct the template of objects, but outside from `canCreate()`. The static version should be preferred but the other method should be removed. The [#3987](https://github.com/sofa-framework/sofa/pull/3987) should be carefully the one reviewed and tested locally to assess the mechanism. Afterwards, further cleanings on `canCreate()` (for example checks transfered to `init()`) will be reviewed.
→ keep to review



### PR merged within the week
- [#4117 [Constraint.Lagrangian.Solver] Unify lists of constraint corrections into a MultiLink](https://github.com/sofa-framework/sofa/pull/4117)
- [#4065 [all] Update code regarding lifecycle in Topology.h](https://github.com/sofa-framework/sofa/pull/4065)
- [#4150 [SofaSphFluid] Fix: internal draw method not restoring default parameters](https://github.com/sofa-framework/sofa/pull/4150)
- [#4149 [SofaSphFluid] Fix: scenes warnings and failing examples](https://github.com/sofa-framework/sofa/pull/4149)
- [#4148 [IO.Mesh.Tests] Reduce number of logs by unactivating printlog](https://github.com/sofa-framework/sofa/pull/4148)
- [#4058 [all] Lifecycle v23.12 4/n](https://github.com/sofa-framework/sofa/pull/4058)
- [#4132 [Constraint.Lagrangian.Solver] GenericConstraintSolver: use given re-ordered list for unbuilt GS](https://github.com/sofa-framework/sofa/pull/4132)
- [#4129 [Constraint.Lagrangian.Solver] Fix default value for computeConstraintForces Data](https://github.com/sofa-framework/sofa/pull/4129)
- [#2999 [IO][Tests] Add basic test for the MeshSTLLoader](https://github.com/sofa-framework/sofa/pull/2999)
- [#4053 [Geometry] Add methods getBarycentricCoordinates and isPointInTriangle in Triangle class](https://github.com/sofa-framework/sofa/pull/4053)
- [#4056 [all] Lifecycle v23.12 3/n](https://github.com/sofa-framework/sofa/pull/4056)
- [#4128 [Mass] Add a callback on the lumping data in MMMass](https://github.com/sofa-framework/sofa/pull/4128)
- [#4126 [test] Make quaternion test deterministic and portable](https://github.com/sofa-framework/sofa/pull/4126)
- [#4116 [MechanicalLoad] Implement buildStiffnessMatrix for TaitSurfacePressureForceField](https://github.com/sofa-framework/sofa/pull/4116)
- [#4063 [LinearAlgebra] Fix matrix sizes when filtering](https://github.com/sofa-framework/sofa/pull/4063)

---

# 06/09/2023
### News
- [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/): a unique occasion to meet all the community, discover live demos and network!
- Final version of the [SofaPython3 documentation is now online](https://sofapython3.readthedocs.io/en/latest/)!
- The [community recruits](https://www.sofa-framework.org/about/jobs/), find out more online!
- Project opened by Alex to compile SOFA compiled [Emscripten](https://emscripten.org/) (compiler toolchain to WebAssembly) and then possibly a rendering engine browser compatible (javascript as well)


### Technical discussions
- Update about the SOFA conda package by Olivier
    - [PR #23085](https://github.com/conda-forge/staged-recipes/pull/23085) opened on conda forge
    - Should be available at the beginning of October
    - A tutorial may be provided during the SOFA Week!
- Continuous integration:
    - very long nightly builds due to pending macos blocking CI
    - this Thursday new infra updates incoming
- Sort out [old SOFA GitHub PR](https://github.com/sofa-framework/sofa/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc)
- [PRs pending on BeamAdapter](https://github.com/sofa-framework/BeamAdapter/pulls)


### SOFA PR review
- [#4133 [Core] Store default value in a Data](https://github.com/sofa-framework/sofa/pull/4133)
May be easier to display the value for every type but the stored value should remain in the original type. Remove the template mechanism and store the default value for every type then ready.
→ wip
- [#4132 [Constraint.Lagrangian.Solver] GenericConstraintSolver: use given re-ordered list for unbuilt GS](https://github.com/sofa-framework/sofa/pull/4132)
The speedup may be increased with a simple optim on memory. New pr will be added. 
Regression fail may be due to difference in the way the convergence criteria is computed.
→ ready
- [#4129 [Constraint.Lagrangian.Solver] Fix default value for computeConstraintForces Data](https://github.com/sofa-framework/sofa/pull/4129)
Default = value can be removed. Then ready
→ ready
- [#4128 [Mass] Add a callback on the lumping data in MMMass](https://github.com/sofa-framework/sofa/pull/4128)
Changing the value doesn't seem to break the simulation but this is not explicitally supported. It is thus important to tell the user that this is not not possible and pass the mass to invalid -> may crash but it's  preferable
→ ready
- [#4126 [test] Make quaternion test deterministic and portable](https://github.com/sofa-framework/sofa/pull/4126)
STL cannot be used since they are not portable
→ ready
- [#4117 [Constraint.Lagrangian.Solver] Unify lists of constraint corrections into a MultiLink](https://github.com/sofa-framework/sofa/pull/4117)
Investigate the use of DoubleLink : What is the behavior and the usage of this ? Wouldn't be single link enough ? Investigate this then ready.
→ keep to review
- [#4116 [MechanicalLoad] Implement buildStiffnessMatrix for TaitSurfacePressureForceField](https://github.com/sofa-framework/sofa/pull/4116)
→ ready
- [#4075 [all] Remove some simple uses of bwdInit()](https://github.com/sofa-framework/sofa/pull/4075)
Further to discussions, an event should be triggered once the initialization is done (init and bwdInit() -> create a new pr to propose a new mechanism for notifying the components that the scene is ready to be run
→ wip
- [#4063 [LinearAlgebra] Fix matrix sizes when filtering](https://github.com/sofa-framework/sofa/pull/4063)
Inspecting values in the filtered system matrix, it has been noticed that the size info was incorrect (metadata, even if the matrix data itself were present)
→ ready
- [#4056 [all] Lifecycle v23.12 3/n](https://github.com/sofa-framework/sofa/pull/4056)
Wait for the CI then ready
→ ready
- [#4053 [Geometry] Add methods pointBaryCoefs and isPointInTriangle in Triangle class](https://github.com/sofa-framework/sofa/pull/4053)
Review done on function naming to make it clear for developers and user "coordinate"
→ wip
- [#4046 [MechanicalLoad] Use prefix d_ in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/4046)
C++ union has been removed, now `setParent()` is used. However, if the child variable is changed, the parent (the one used) is not udpated. Discussion concludes that when renaming a data, we should directly remove the old one by using DepreactedAndRemoved type to emit a compilation error (which cannot be ignored!).
→ wip
- [#3457 [SofaCarving] Add an example written in python](https://github.com/sofa-framework/sofa/pull/3457)
→ ready

### PR merged within the week
- [#4127 [SolidMechanics.TensorMass] Implement buildStiffnessMatrix for TetrahedralTensorMassForceField](https://github.com/sofa-framework/sofa/pull/4127)
- [#4115 [MechanicalLoad] Implement buildStiffnessMatrix for TorsionForceField](https://github.com/sofa-framework/sofa/pull/4115)
- [#4079 [GitHub] Action to check labels](https://github.com/sofa-framework/sofa/pull/4079)
- [#4048 [Visual] ADD a visualization flag and draw method for NarrowPhaseDetection](https://github.com/sofa-framework/sofa/pull/4048)
- [#4040 [all] Lifecycle v23.12 2/n](https://github.com/sofa-framework/sofa/pull/4040)
- [#4110 [FEM.HyperElastic] Implement buildStiffnessMatrix for StandardTetrahedralFEMForceField](https://github.com/sofa-framework/sofa/pull/4110)
- [#4034 [all] Lifecycle v23.12 1/n](https://github.com/sofa-framework/sofa/pull/4034)
- [#4029 [Geometry] Add method intersectionWithEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4029)

---

# 30/08/2023
### News
- [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/) in less than 3 months, you can already register!
- [SofaPython3 documentation](https://sofapython3.readthedocs.io/en/latest/) being updated

### Technical discussions
- access SOFA master nightly build: a change on the CI infrastructure at Inria blocked access to the nightly builds. This is solved, thus restoring the CI for the master branch of external plugins
- SOFA has CMake/plugins multiple configurations: minimal,  standard, full (Jenkins). We should work on homogeneizing these configuration for:
    - the release (full + plugins)
    - the conda package
    - and the [Plugins page](https://www.sofa-framework.org/applications/plugins/)
- Repository site-package python3 for SOFA plugins see [MOR #72](https://github.com/SofaDefrost/ModelOrderReduction/pull/72): can be configured in SofaPython3 plugins but other plugins having bindings do not inherit of this configuration. Using the major.minor version format is fine and this property should be propagated. However, the python path could be added when SOFA binaries get installed (this would be for later)

### SOFA PR review
- [#4096 [GitHub] Add an action closing old discussion topics](https://github.com/sofa-framework/sofa/pull/4096)
File should be yml and test it
→ wip
- [#4079 [GitHub] Action to check labels](https://github.com/sofa-framework/sofa/pull/4079)
Test is failing, check syntax
→ wip
- [#4065 [all] Update code regarding lifecycle in Topology.h](https://github.com/sofa-framework/sofa/pull/4065)
PR needs 4058, let's wait for the CI (fedora already compiles fine)
→ keep to review
- [#4063 [LinearAlgebra] Fix matrix sizes when filtering](https://github.com/sofa-framework/sofa/pull/4063)
PR is fine but an explanation would enlight us
→ keep to review
- [#4053 [Geometry] Add methods pointBaryCoefs and isPointInTriangle in Triangle class](https://github.com/sofa-framework/sofa/pull/4053)
Four tests failing to fix
→ wip
- [#4048 [Visual] ADD a visualization flag and draw method for NarrowPhaseDetection](https://github.com/sofa-framework/sofa/pull/4048)
→ ready but wait for CI
- [#4046 [MechanicalLoad] Use prefix d_ in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/4046)
Union may prevent to use a variable x if you wrote in y which is exactly our case here. Let's use the setParent() on Data.
→ wip
- [#4034 [all] Lifecycle v23.12 1/n](https://github.com/sofa-framework/sofa/pull/4034)
→ ready but wait for CI
- [#4029 [Geometry] Add method intersectionWithEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4029)
Condition in the code is fixed
→ ready

### PR merged within the week
- [#4106 [plugins] Add fetchable ShapeMatchingPlugin](https://github.com/sofa-framework/sofa/pull/4106)
- [#4112 [SofaMatrix] Remove CImgPlugin dependency](https://github.com/sofa-framework/sofa/pull/4112)
- [#4105 [FEM.Elastic] Implement buildStiffnessMatrix for TriangularFEMForceFieldOptim](https://github.com/sofa-framework/sofa/pull/4105)
- [#4081 [GitHub] Action to check PR titles](https://github.com/sofa-framework/sofa/pull/4081)
- [#4103 [Tutorials] Update and fix oneTetrahedron tutorial](https://github.com/sofa-framework/sofa/pull/4103)
- [#4064 [plugins] Fix OptionGroup deprecated constructor in image and SofaCUDA plugin](https://github.com/sofa-framework/sofa/pull/4064)
- [#4120 [Core] VecId: set correct message for the deleted function holonomicC](https://github.com/sofa-framework/sofa/pull/4120)
- [#4118 [all] Replace deprecated wbloc function by its new function name](https://github.com/sofa-framework/sofa/pull/4118)
- [#4102 [GUI.Qt] Fix crash if filename is null](https://github.com/sofa-framework/sofa/pull/4102)
- [#4111 [Helper] Fix wrong function called when writing jpg file](https://github.com/sofa-framework/sofa/pull/4111)
- [#4099 [MechanicalLoad] Implement buildStiffnessMatrix for SphereForceField](https://github.com/sofa-framework/sofa/pull/4099)
- [#4108 [Constraint.Lagrangian.Correction] Decrease the severity of not finding a file in PrecomputedConstraintCorrection](https://github.com/sofa-framework/sofa/pull/4108)
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
- [#4097 [MechanicalLoad] Implement buildStiffnessMatrix in SurfacePressureForceField](https://github.com/sofa-framework/sofa/pull/4097)
- [#4098 [MechanicalLoad] Fix plane force field buildStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/4098)
- [#4001 [LinearSystem] Optim: Only account for affected DoFs](https://github.com/sofa-framework/sofa/pull/4001)

---


# 23/08/2023
### News
- New marketplace online: [sofa-framework.org/applications/plugins](https://www.sofa-framework.org/applications/plugins/)
- Do not forget to early register for the [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week/)!

### Technical discussions
- Folder for python site-packages is *python3/* but it does not help differentiating the versions, best would be e.g. *python3.8.10/site-packages/*. A variable allows this in the plugin SofaPython3 but not in plugins. Discussion with Damien for possible explanation, else :+1: 
- Nightly build of SOFA are working again (branch v23.06 on sofa/ci)
- Close old opened PR on the fly during the week
- SofaPython3 2 PR pending review to be done on the fly during the week
- Issue on SofaGLFW: GitHub action nightly generating releases for master and v23.06. But each nightly add a new set of release. Comparison with Regression to be done and the action in SofaPython3 should be updated to be really nightly.

### SOFA PR review
- [#4099 [MechanicalLoad] Implement buildStiffnessMatrix for SphereForceField](https://github.com/sofa-framework/sofa/pull/4099)
→ ready
- [#4098 [MechanicalLoad] Fix plane force field buildStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/4098)
→ ready
- [#4097 [MechanicalLoad] Implement buildStiffnessMatrix in SurfacePressureForceField](https://github.com/sofa-framework/sofa/pull/4097)
→ ready
- [#4075 [all] Remove some simple uses of bwdInit()](https://github.com/sofa-framework/sofa/pull/4075)
Take reviews into account
→ wip
- [#4065 [all] Update code regarding lifecycle in Topology.h](https://github.com/sofa-framework/sofa/pull/4065)
Waiting for [#4058](https://github.com/sofa-framework/sofa/pull/4058)
→ keep to review
- [#4064 [plugins] Fix OptionGroup deprecated constructor in image and SofaCUDA](https://github.com/sofa-framework/sofa/pull/4064)
→ ready
- [#4063 [LinearAlgebra] Fix matrix sizes when filtering](https://github.com/sofa-framework/sofa/pull/4063)
Still a test to be added
→ wip
- [#4048 [Visual] ADD a visualization flag and draw method for NarrowPhaseDetection](https://github.com/sofa-framework/sofa/pull/4048)
Fixed test but error on DeprecatedData API, soon fixed
→ keep to review
- [#4046 [MechanicalLoad] Use prefix d_ in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/4046)
Ask for explanation on why using `union` would be a problem
→ keep to review
- [#4034 [all] Lifecycle v23.12 1/n](https://github.com/sofa-framework/sofa/pull/4034)
Revert changes on ComponentChange, split to be done in another PR
→ wip
- [#4029 [Geometry] Add method intersectionWithEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4029)
One condition is the code is incorrect, to be fixed.
→ wip
- [#4001 [LinearSystem] Optim: Only account for affected DoFs](https://github.com/sofa-framework/sofa/pull/4001)
With the new matrix API visual mappings were computed. With this PR, we get back to previous perf. Note that with this mechanism we should not need anymore the boolean check `isMechanical` in mappings
→ ready
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
→ ready
- [#3912 [Mass] Deprecate and make DiagonalMass inherit from MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3912)
In `parse()` of a specialized class DiagonalMass : warning for user + deprecation for devs. Add callback on lumping to warn user.
→ wip


### SofaPython3 PR review
- [#366 Binding to setup task scheduler (nb threads) #366 ](https://github.com/sofa-framework/SofaPython3/pull/366)
Comment done for formatting else OK
→ wip then ready



### PR merged within the week
- [#4094 [MechanicalLoad] Fix compilation further to new RemovedData constructor](https://github.com/sofa-framework/sofa/pull/4094)
- [#4059 [all] Add dates for user deprecation classes RemovedData and DeprecatedData](https://github.com/sofa-framework/sofa/pull/4059)
- [#4019 [MechanicalLoad] Remove the data force in ConstantFF and solves circular dependency ](https://github.com/sofa-framework/sofa/pull/4019)

---

# 16/08/2023
### News
- Still many devs in vacations! Getting tanned for the [SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/)

### SOFA PR review
- [#4059 [all] Add dates for user deprecation classes RemovedData and DeprecatedData](https://github.com/sofa-framework/sofa/pull/4059)
→ ready
- [#4048 [Visual] ADD a visualization flag and draw method for NarrowPhaseDetection](https://github.com/sofa-framework/sofa/pull/4048)
Unit test failing due to the increased number of visual flag
→ wip
- [#4034 [all] Lifecycle v23.12 1/n](https://github.com/sofa-framework/sofa/pull/4034)
Object at compilation are considered as too large. Either we clean the ComponentChange file or we split it into several files. To be discussed with more
→ keep to review
- [#4029 [Geometry] Add method intersectionWithEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4029)
Test Edge_test.cpp was failing. Fixed by fredroy, waiting for CI then ready
→ keep to review
- [#4028 [Geometry] Add method isPointOnEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4028)
All changes taken into account
→ ready
- [#4019 [MechanicalLoad] Remove the data force in ConstantFF and solves circular dependency ](https://github.com/sofa-framework/sofa/pull/4019)
→ ready
- [#4001 [LinearSystem] Optim: Only account for affected DoFs](https://github.com/sofa-framework/sofa/pull/4001)
Approved by reviewers, waiting for the author to get back
→ keep to review, ready to be merged
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
It seems strange that the factorization of the mapping propagation at the end of the time step makes the scene crashes, to be discussed further.
→ keep to review 

### PR merged within the summer break

- [#4057 [all] Clean unused warnings in SOFA](https://github.com/sofa-framework/sofa/pull/4057)
- [#4045 [Core] Make doDrawVisual final](https://github.com/sofa-framework/sofa/pull/4045)
- [#4041 [GUI.Qt] Remove unused recorder feature](https://github.com/sofa-framework/sofa/pull/4041)
- [#4027 [FEM] Add option to compute principal stress direction in TriangularFEMForceFieldOptim](https://github.com/sofa-framework/sofa/pull/4027)
- [#4005 [MechanicalLoad] Implement buildStiffnessMatrix in EllipsoidForceField](https://github.com/sofa-framework/sofa/pull/4005)
- [#3991 [FEM.Linear] Implement buildStiffnessMatrix and addKToMatrix for TriangularFEMForceField](https://github.com/sofa-framework/sofa/pull/3991)
- [#3986 [LinearSolver.Direct] Parallelization of H A^-1 H^T in SparseLDLSolver](https://github.com/sofa-framework/sofa/pull/3986)
- [#3945 [all] Unify how Animation/Visual loops are handling their "targetNode"](https://github.com/sofa-framework/sofa/pull/3945)
- [#3924 [MechanicalLoad] Replace doUpdateInternal by callback: ConstantFF](https://github.com/sofa-framework/sofa/pull/3924)


---

# 26/07/2023
### News
- SOFA Week 2023 : registrations are now open!!
- Training sessions are open for august and september, [register now !](https://www.sofa-framework.org/sofa-events/sofa-training-sessions/) 
- It's summer times, the SOFA community will slow down the two first weeks of August. Enjoy your summer and see you in the second half of August!

### Technical discussions
- **[Core] Unification of addDForce and buildStiffnessMatrix [(#4010)](https://github.com/sofa-framework/sofa/pull/4010)**
This is resulting from the matrix refactoring [(#2777)](https://github.com/sofa-framework/sofa/pull/2777). The idea was to unify the two metyhod by always using the build matrix method instead of addDforce. This makes the unbuilt version slower (especially for corotationnal).
→ The idea is to use this unification to make the addDForce override optional but warn the user that the unbuilt version will be slower and that they should override it if they want the real mechanism.

- **[LinearSystem] Optim: Only account for affected DoFs [(#4001)](https://github.com/sofa-framework/sofa/pull/4001)**
The question was why this PR is accelerating the Caduceus given the fact that it isn't using any penality.
→ This maybe due to the fact that the matrix building baypass the mechanical flag of the mappings. Filtering the affected dof has thus the side effect to take the flag into account implicitly. It would be better to take the mapping flags into account explicitly. 

- **[Lifecycle] On the use of union for data name depreciation [(#4046)](https://github.com/sofa-framework/sofa/pull/4046)**
The use of union to enable the use of old data name could become a norm
→ Raises a problem with the destructor. It forces the destructor of the class to be defined. Inside of it we need to explicitly tell which data of the union is destroyed (memory leak if not done but is it really an issue ?). This would also imply to remove the destructor at the end of the lifecycle (this could be eased by destructing the deprecated data instead of the new one as a convention to raise ocmpilation errors). The use of this would require to update the doc and be very explicit on what to do regarding the destructor. 

### SOFA PR review
- [#4045 [Core] Make doDrawVisual final](https://github.com/sofa-framework/sofa/pull/4045)
→ to review 
- [#4041 [GUI.Qt] Remove unused recorder feature](https://github.com/sofa-framework/sofa/pull/4041)
→ ready
- [#4040 [all] Lifecycle v23.12 2/n](https://github.com/sofa-framework/sofa/pull/4040)
→ to review 
- [#4034 [all] Lifecycle v23.12 1/n](https://github.com/sofa-framework/sofa/pull/4034)
No line in ComponentChange should ever be removed to insure that old scene could be easily fixes. Even more because this is practically free for compilation and totaly harmless in run time and maintenance.
This should lead to a technical discussion on ComponentChange doc
→ to review
- [#4029 [Geometry] Add method intersectionWithEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4029)
→ to review
- [#4028 [Geometry] Add method isPointOnEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4028)
→ to review
- [#4027 [fem] Add option to compute principal stress direction in TriangularFEMForceFieldOptim](https://github.com/sofa-framework/sofa/pull/4027)
→ ready
- [#4019 [MechanicalLoad] Remove the data force in ConstantFF and solves circular dependency](https://github.com/sofa-framework/sofa/pull/4019)
Need to fix the output to get the CI to validate the scenes tests 
→ wip
- [#4010 [Core] Unification of addDForce and buildStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/4010)
→ wip (see technical discussions)
- [#4005 [MechanicalLoad] Implement buildStiffnessMatrix in EllipsoidForceField](https://github.com/sofa-framework/sofa/pull/4005)
→ ready 
- [#3991 [FEM.Linear] Implement buildStiffnessMatrix and addKToMatrix for TriangularFEMForceField](https://github.com/sofa-framework/sofa/pull/3991)
Waiting for Erik's review then ready
→ to review
- [#3990 [all] Replace canCreate with init() when approapriate](https://github.com/sofa-framework/sofa/pull/3990)
Depends on #3938 so waiting for the discussion
→ wip 
- [#3987 [all] Replace canCreate with the getTemplateFromMechanicalState deduction rule](https://github.com/sofa-framework/sofa/pull/3987)
Depends on #3938 so waiting for the discussion
→ wip 
- [#3986 [LinearSolver.Direct] Parallelization of H A^-1 H^T in SparseLDLSolver](https://github.com/sofa-framework/sofa/pull/3986)
Regression test is not rigorous enough, the error is the mean over all nodes but in cases like the benchmark introduced here by Paul, it passes easily for any regression over 10e-7. 
We whould discuss how to modify the regression test to catch this : infinite norm ?
Alex would like to add modification and unitary tests 
→ wip
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
Requires an investigation on why the scene in sph is crashing. 
A PR should be added to try and remove the buildConstraintMatrix step. 
→ scene check + new PR then ready 
- [#3945 [all] Unify how Animation/Visual loops are handling their "targetNode"](https://github.com/sofa-framework/sofa/pull/3945)
→ ready
- [#3938 [Sofa.Core] Implements a template deduction system in the object factory](https://github.com/sofa-framework/sofa/pull/3938)
Discussion to plan with Damien and Alex to talk about this PR 
→ wip 
- [#3924 [MechanicalLoad] Replace doUpdateInternal by callback: ConstantFF](https://github.com/sofa-framework/sofa/pull/3924)
→ ready 

### SOFAPYTHON3 PR review
- [#364 Disable MacOS CI build for now.](https://github.com/sofa-framework/SofaPython3/pull/364)
Removing macos ci is not good, we should instead modify the ci to publish the release even when macos is not working
→ to review
- [#362 Follow changes from #3959](https://github.com/sofa-framework/SofaPython3/pull/362)
→ waiting on sofa pr #3959 then ready
- [#357 Follow changes from SOFA #3889](https://github.com/sofa-framework/SofaPython3/pull/357)
→ waiting for ci then ready
- [#356 [examples] Fix all example warnings and add all files in CMakeLists](https://github.com/sofa-framework/SofaPython3/pull/356)
→ ready
- [#335 Prevent division by zero](https://github.com/sofa-framework/SofaPython3/pull/335)
→ ready

### PR merged within the week
- [#4061 [FEM.Elastic] Compute BBox in triangle FEM](https://github.com/sofa-framework/sofa/pull/4061)
- [#3278 [Sofa.Core] minor refactoring for Data::read() to move into BaseData the reading code](https://github.com/sofa-framework/sofa/pull/3278)
- [#4068 Revert "[Sofa.Core] minor refactoring for Data::read() to move into BaseData the reading code"](https://github.com/sofa-framework/sofa/pull/4068)
- [#4067 [all] Fix warnings related to Vec and unused var](https://github.com/sofa-framework/sofa/pull/4067)
- [#4062 [FEM.Elastic] Fix typo in error message](https://github.com/sofa-framework/sofa/pull/4062)
- [#4060 [LinearSolver.Direct] More details in error message](https://github.com/sofa-framework/sofa/pull/4060)
- [#4055 [examples] Introduce falling beam example](https://github.com/sofa-framework/sofa/pull/4055)

---


# 19/07/2023
### News
- The *two first weeks of August* will be down for most of the SOFA community!
Put the sunglasses on 😎 but do not forget to book [the SOFA Week 2023](https://www.sofa-framework.org/sofa-events/sofa-week-2023/)!
- Vladimir PhD student at KU Leuven is visiting: cutting simulation (Harders hybrid cutting approach) and remeshing further to cutting using [MMG](https://www.mmgtools.org/)


### Technical discussions
- [No lifecycle info in RemovedData/DeprecatedData #4043](https://github.com/sofa-framework/sofa/issues/4043): two additional fields should be added to specify the deprecated date and removal date in both RemovedData/DeprecatedData
- [[MechanicalLoad] Implement buildStiffnessMatrix in EllipsoidForceField #4005](https://github.com/sofa-framework/sofa/pull/4005): clean way to rename a data for developers


### SOFA PR review
- [#4029 [Geometry] Add method intersectionWithEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4029)
Test CI along with [#4028](https://github.com/sofa-framework/sofa/pull/4028)
→ keep to review
- [#4028 [Geometry] Add method isPointOnEdge in Edge structure](https://github.com/sofa-framework/sofa/pull/4028)
Scenes are crashing on windows using potentially inyersection methods.
→ investigate the scenes crash and keep to review
- [#4027 [fem] Add option to compute principal stress direction in TriangularFEMForceFieldOptim ](https://github.com/sofa-framework/sofa/pull/4027)
Wait for Alex feedback, else ready
→ keep to review
- [#4019 [MechanicalLoad] Remove the data force in ConstantFF and solves circular dependency ](https://github.com/sofa-framework/sofa/pull/4019)
Several unit tests and scenes tests are failing due to removal of `force`
This PR removes the `force` data but it also proposes a new design for the data update : depending on which data is set initially by the user, only the data used at init can be updated. Drawback : a double udpate is always performed
→ keep to review
- [#4005 [MechanicalLoad] Implement buildStiffnessMatrix in EllipsoidForceField](https://github.com/sofa-framework/sofa/pull/4005)
Validate with Alex about the use of union, else ready
→ keep to review then ready
- [#3991 [FEM.Linear] Implement buildStiffnessMatrix and addKToMatrix for TriangularFEMForceField](https://github.com/sofa-framework/sofa/pull/3991)
Review of epernod still ongoin
→ keep to review
- [#3986 [LinearSolver.Direct] Parallelization of H A^-1 H^T in SparseLDLSolver](https://github.com/sofa-framework/sofa/pull/3986)
Issue in the demo scene, a point behaves strangely when the contact occurs when using the feature branch. To be investigated
→ keep to review
- [#3983 [FEM.Elastic] Minor refactor of buildStiffnessMatrix in TetrahedronFEMForceField](https://github.com/sofa-framework/sofa/pull/3983)
→ ready
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
CI sees apparently twice an error in advancedtimer. Also could be tested to remove `buildConstraintMatrix()` unused in DefaultAnimationLoop
→ keep to review
- [#3924 [MechanicalLoad] Replace doUpdateInternal by callback: ConstantFF](https://github.com/sofa-framework/sofa/pull/3924)
Review needed. This PR comes along with [#4019](https://github.com/sofa-framework/sofa/pull/4019).
→ keep to review


### PR merged within the week
- [#4025 [GuiQt] Remove some unactivated code](https://github.com/sofa-framework/sofa/pull/4025)
- [#3882 [plugin] Add fetchable SoftRobots](https://github.com/sofa-framework/sofa/pull/3882)
- [#3981 [FEM.Elastic] Implement buildStiffnessMatrix for TetrahedralCorotationalFEMForceField](https://github.com/sofa-framework/sofa/pull/3981)
- [#4047 [plugins] Remove PSL files, add ExternalProjectConfig and update CMakeLists](https://github.com/sofa-framework/sofa/pull/4047)
- [#4044 [Core] Fix drawing of Objects when hiding Visual Models ](https://github.com/sofa-framework/sofa/pull/4044)
- [#4026 [constraint] Update PrecomputedConstraintCorrection logs when loading compliance file](https://github.com/sofa-framework/sofa/pull/4026)
- [#3974 [Collision.Response.Contact] Implement buildStiffnessMatrix in PenalityContactForceField](https://github.com/sofa-framework/sofa/pull/3974)
- [#4009 [Spring] Implement buildStiffnessMatrix in PolynomialRestShapeSpringsForceField](https://github.com/sofa-framework/sofa/pull/4009)
- [#3998 [CHANGELOG] Update further to latest changes in v23.06](https://github.com/sofa-framework/sofa/pull/3998)
- [#3942 [Tests] Properly remove exported files](https://github.com/sofa-framework/sofa/pull/3942)

---

# 12/07/2023
### News
- The SOFA consortium staff [moved into a new building in Strasbourg](https://www.sofa-framework.org/about/news/opening-ceremony-of-our-new-building/)!
- Vladimir PhD student at KU Leuven is visiting the SOFA team for 3 months!

### Technical discussions
- [[Core] Unification of addDForce and buildStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/4010)
- [[LinearSystem] Optim: Only account for affected DoFs](https://github.com/sofa-framework/sofa/pull/4001)
At the matrix assembly, @fredroy noticed that the function `assembledMappedMatrix` --> `applytJT()` is called less often thus improving performances. A regression is still present on BeamFEMForceField

### SOFA PR review
- [#4026 [constraint] Update PrecomputedConstraintCorrection logs when loading compliance file.](https://github.com/sofa-framework/sofa/pull/4026)
Some suggestions done
→ else ready
- [#4025 [GuiQt] Remove some unactivated code](https://github.com/sofa-framework/sofa/pull/4025)
Removing code and macro unsused for +15 years. One last macro will be removed, let's do it in this PR!
→ wip
- [#4019 [MechanicalLoad] Remove the data force in ConstantFF and solves circular dependency ](https://github.com/sofa-framework/sofa/pull/4019)
Last reviews done
→ wip then ready
- [#4010 [Core] Unification of addDForce and buildStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/4010)
Looks nice but the transition phase and the PR needs to be further discussed, let's open the discussion next week with Alex !
- [#4009 [Spring] Implement buildStiffnessMatrix in PolynomialRestShapeSpringsForceField](https://github.com/sofa-framework/sofa/pull/4009)
→ ready
- [#4005 [MechanicalLoad] Implement buildStiffnessMatrix in EllipsoidForceField](https://github.com/sofa-framework/sofa/pull/4005)
Reviews to take into account, macro issue.
→ wip
- [#4000 [SofaCUDA] Implement buildStiffnessMatrix and buildDampingMatrix in TLED](https://github.com/sofa-framework/sofa/pull/4000)
→ ready
- [#3999 [MechanicalLoad] Restore computation of derivatives in DiagonalVelocityDampingForceField](https://github.com/sofa-framework/sofa/pull/3999)
Comment done, else the PR is OK
→ ready
- [#3998 [CHANGELOG] Update further to latest changes in v23.06](https://github.com/sofa-framework/sofa/pull/3998)
→ ready
- [#3990 [all] Replace canCreate with init() when approapriate](https://github.com/sofa-framework/sofa/pull/3990)
Wait for [#3938](https://github.com/sofa-framework/sofa/pull/3938)
→ keep to review
- [#3987 [all] Replace canCreate with the getTemplateFromMechaniclState deduction rule.](https://github.com/sofa-framework/sofa/pull/3987)
Wait for [#3938](https://github.com/sofa-framework/sofa/pull/3938)
→ keep to review
- [#3986 [LinearSolver.Direct] Parallelization of H A^-1 H^T in SparseLDLSolver](https://github.com/sofa-framework/sofa/pull/3986)
Benchmark done by Fred but to do it again, since the feature is active by default. It would be nice to have a scene making sure that both sequential and parallel versions give the same result.
→ keep to review
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
Review must be done by all and scenes are crashing (ArticulatedArm.robot.py). In addition the function `buildConstraintMatrix()` could be removed in the DefaultAnimationLoop
→ keep to review
- [#3945 [all] Unify how Animation/Visual loops are handling their "targetNode"](https://github.com/sofa-framework/sofa/pull/3945)
Compilation is failing again: `error: 'gnode' was not declared in this scope; did you mean 'node'?`
→ wip
- [#3942 [Tests] Properly remove exported files](https://github.com/sofa-framework/sofa/pull/3942)
→ ready
- [#3938 [Sofa.Core] Implements a template deduction system in the object factory](https://github.com/sofa-framework/sofa/pull/3938)
Pending discussion
→ keep to review
- [#3924 [MechanicalLoad] Replace doUpdateInternal by callback: ConstantFF](https://github.com/sofa-framework/sofa/pull/3924)
Ready but to be merged with [#4019](https://github.com/sofa-framework/sofa/pull/4019)
→ ready
- [#3882 [plugin] Add fetchable SoftRobots](https://github.com/sofa-framework/sofa/pull/3882)
 Test Result 2 failures (time out). CI restarted let's wait and see
→ keep to review

### PR merged within the week
- [#4015 [SolidMechanics] Implement buildStiffnessMatrix for QuadBendingFEMForceField](https://github.com/sofa-framework/sofa/pull/4015)
- [#3994 [AnimationLoop] Change the default constraint solver in FreeMotionAnimationLoop](https://github.com/sofa-framework/sofa/pull/3994)
- [#4006 [Spring] Implement buildStiffnessMatrix in FastTriangularBendingSprings](https://github.com/sofa-framework/sofa/pull/4006)
- [#4020 [LinearAlgebra] CompressedRowSparseMatrix: add virtual destructor](https://github.com/sofa-framework/sofa/pull/4020)
- [#4007 [MechanicalLoad] Implement buildStiffnessMatrix for OscillatingTorsionPressureForceField](https://github.com/sofa-framework/sofa/pull/4007)
- [#3989 [FEM.Linear] FIX & Minor refactor of buildStiffnessMatrix in TriangleFEMForceField](https://github.com/sofa-framework/sofa/pull/3989)
- [#4018 [MechanicalLoad] Implement buildStiffnessMatrix for QuadPressureForceField](https://github.com/sofa-framework/sofa/pull/4018)
- [#4012 [Diffusion] Fix buildStiffnessMatrix in TetrahedronDiffusionFEMForceField](https://github.com/sofa-framework/sofa/pull/4012)
- [#4004 [MechanicalLoad] Implement buildStiffnessMatrix in EdgePressureForceField](https://github.com/sofa-framework/sofa/pull/4004)
- [#4013 Follow changes from SOFA #3889](https://github.com/sofa-framework/sofa/pull/4013)
- [#3931 [all] Use NVI design pattern for drawVisual](https://github.com/sofa-framework/sofa/pull/3931)
- [#3997 [MechanicalLoad] Implement buildStiffnessMatrix for ConicalForceField](https://github.com/sofa-framework/sofa/pull/3997)
- [#3972 [MechanicalLoad] Implement buildStiffnessMatrix for PlaneForceField](https://github.com/sofa-framework/sofa/pull/3972)

---

# 05/07/2023
### News
- New consortium staff: [Paul Baksic joining the force](https://www.sofa-framework.org/consortium/presentation/#Staff)!
- More than #4000 PR now!

### Technical discussions
- [#4001 [LinearSystem] Optim: Only account for affected DoFs](https://github.com/sofa-framework/sofa/pull/4001)
Optimize the assembly of mapped ForceFields JtKJ by identifying the useful terms of the Jacobian matrix with regards to the K matrix shape. A regression appeared on BeamFEMForceField and a scene test seems to fail SpatialGridPointModel.scn
- [#3977 [Core] Suggestion of a better displayFlag name : ContactInteractions](https://github.com/sofa-framework/sofa/pull/3977)
A new flag could be created displaying the DetectionOuput to visualize contact points whether you are using Penalities or Langrangian (new issue). But the suggestion will not be integrated as is. PR closed
- A proof-of-concept plugin [SofaRaylib](https://github.com/alxbilger/SofaRaylib) which adds a GUI and a new API to draw in SOFA using the raylib library

### SOFA PR review
- [#3994 [AnimationLoop] Change the default constraint solver in FreeMotionAnimationLoop](https://github.com/sofa-framework/sofa/pull/3994)
Setting the componentState as Valid at the end and returning when Invalid, else OK
→ wip
- [#3986 [LinearSolver.Direct] Parallelization of H A^-1 H^T in SparseLDLSolver](https://github.com/sofa-framework/sofa/pull/3986)
Nice PR presenting the parallel version of the SparseLDLSolver, only benchmarks are coming soon.
→ keep to review
- [#3972 [MechanicalLoad] Implement buildStiffnessMatrix for PlaneForceField](https://github.com/sofa-framework/sofa/pull/3972)
Introduce a generalized version of the dyadic operator. Wait for CI then ready
→ ready
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
Scenes are failing
→ back to wip
- [#3945 [all] Unify how Animation/Visual loops are handling their "targetNode"](https://github.com/sofa-framework/sofa/pull/3945)
Compilation failing 
→ back to wip
- [#3942 [Tests] Properly remove exported files](https://github.com/sofa-framework/sofa/pull/3942)
Wait for MacOS CI
→ keep to review
- [#3938 [Sofa.Core] Implements a template deduction system in the object factory](https://github.com/sofa-framework/sofa/pull/3938)
Question pending
→ keep to review
- [#3931 [all] Use NVI design pattern for drawVisual](https://github.com/sofa-framework/sofa/pull/3931)
Reviews have been done, waiting for an answer
→ wip
- [#3930 [Sofa.Type] Reformat code](https://github.com/sofa-framework/sofa/pull/3930)
Remains to test the PR with clang-format + solve conflicts
→ wip
- [#3882 [plugin] Add fetchable SoftRobots](https://github.com/sofa-framework/sofa/pull/3882)
At install, CMake copies python files using `configure_file()`, but when applying on binary files they get corrupted. A pure copy is now used, instead of `configure_file()`. One last scene is failing *examples/thematicalDocs/T1-Elements_TetraHexaBeam/Hexa.Hexa.py*. Scene will be investigated and the SofaPython3 PR [#354](https://github.com/sofa-framework/SofaPython3/pull/354) has been merged
→ wip

### PR merged within the week
- [#3993 [Spring] Implement buildStiffnessMatrix for AngularSpringForceField](https://github.com/sofa-framework/sofa/pull/3993)
- [#3962 [Core.Topology] Restore invalid ids in invalid containers](https://github.com/sofa-framework/sofa/pull/3962)
- [#3978 [Mapping.NonLinear] Fix assert in RigidMapping](https://github.com/sofa-framework/sofa/pull/3978)
- [#3969 [FEM.Elastic] Implement buildStiffnessMatrix in HexahedralFEMForceField](https://github.com/sofa-framework/sofa/pull/3969)
- [#3982 [tests] Restore commented unit tests](https://github.com/sofa-framework/sofa/pull/3982)
- [#3948 [all] Implement empty buildDampingMatrix](https://github.com/sofa-framework/sofa/pull/3948)
- [#3937 [all] Make local variables const](https://github.com/sofa-framework/sofa/pull/3937)
- [#3889 [Sofa.Simulation] First steps to remove the singleton Simulation](https://github.com/sofa-framework/sofa/pull/3889)
- [#3944 [Helper] add the experimental filesystem library for gcc-8 compilation](https://github.com/sofa-framework/sofa/pull/3944)
- [#3894 [LinearAlgebra] Implement CompressedRowSparseMatrixConstraint](https://github.com/sofa-framework/sofa/pull/3894)
- [#3961 [Helper.System] Introduce function append for paths](https://github.com/sofa-framework/sofa/pull/3961)
- [#3985 [LinearSystem.Direct] More details in the error message](https://github.com/sofa-framework/sofa/pull/3985)
- [#3888 [Constraint] Add tag to classify constraints](https://github.com/sofa-framework/sofa/pull/3888)

---


# 28/06/2023
### News
- Release upcoming this week
- MacOS down for 10 days more: a test will be done tomorrow, let's merge PR starting from Thursday evening

### Technical discussions
- Update about data/component update: discussions took place and a report will soon be presented
- [#3968 [FEM.Elastic] Test HexahedralFEMForceField](https://github.com/sofa-framework/sofa/pull/3968): shows that HexahedralFEMForceField and HexahedronFEMForceField do not behave the same way! This should be investigated and fixed in another PR

### SOFA PR review
- [#3961 [Helper.System] Introduce function append for paths](https://github.com/sofa-framework/sofa/pull/3961)
→ ready
- [#3959 [Simulation.Core] Refactor DefaultAnimationLoop + multithreading](https://github.com/sofa-framework/sofa/pull/3959)
Further review will be done. This PR raises the fact that the computation of forces due to InteractionForceFields can not be done anytime in the loop. Another topic to investigate is why the speed up is only x2 instead of x4.
→ keep to review
- [#3956 [Core] Remove macros!!!!!](https://github.com/sofa-framework/sofa/pull/3956)
From this PR a new proposition will be done, maybe template based
→ wip
- [#3948 [all] Implement empty buildDampingMatrix](https://github.com/sofa-framework/sofa/pull/3948)
Fix conflicts then ready
→ keep to review
- [#3945 [all] Unify how Animation/Visual loops are handling their "targetNode"](https://github.com/sofa-framework/sofa/pull/3945)
Few reviews to take into account
→ wip
- [#3944 [Helper] add the experimental filesystem library for gcc-8 compilation](https://github.com/sofa-framework/sofa/pull/3944)
Adds a bit of complexity to access filesystem library, but it ensures compatibility with old compilers
→ ready
- [#3942 [Tests] Properly remove exported files](https://github.com/sofa-framework/sofa/pull/3942)
→ ready
- [#3938 [Sofa.Core] Implements a template deduction system in the object factory](https://github.com/sofa-framework/sofa/pull/3938)
In the strategy to firstly factorize/homogeneize the canCreate function, this PR propose an API to deduct template. Would be nice to apply it on the entire code base
→ wait for CI, then ready
- [#3936  [MechanicalLoad] Break data cross-dependency in CFF ](https://github.com/sofa-framework/sofa/pull/3936)
Duplication of data will finally not be the way to go, an alternative PR will be proposed
→ closed
- [#3931 [all] Use NVI design pattern for drawVisual](https://github.com/sofa-framework/sofa/pull/3931)
Use of a NVI design pattern. Factorize the boolean draw data, the use of getShowVisualModel. Should use the isComponentStateValid() function
→ wip
- [#3930 [Sofa.Type] Reformat code](https://github.com/sofa-framework/sofa/pull/3930)
Suggestion done, remains to test the PR with clang-format
→ keep to review
- [#3928 [Mass] Replace doUpdateInternal by callback: MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3928)
Same as [#3924](https://github.com/sofa-framework/sofa/pull/3924)
→ wip
- [#3927 [Mass] Replace doUpdateInternal by callback: UniformMass](https://github.com/sofa-framework/sofa/pull/3927)
Same as [#3924](https://github.com/sofa-framework/sofa/pull/3924)
→ wip
- [#3924 [MechanicalLoad] Replace doUpdateInternal by callback: ConstantFF](https://github.com/sofa-framework/sofa/pull/3924)
Create a function including all the update process, split the updates in separate functions (recover commits from [#3936](https://github.com/sofa-framework/sofa/pull/3924)), use function `isComponentStateValid()`
→ wip
- [#3894 [LinearAlgebra] Implement CompressedRowSparseMatrixConstraint](https://github.com/sofa-framework/sofa/pull/3894)
→ ready
- [#3888 [Constraint] Add tag to classify constraints](https://github.com/sofa-framework/sofa/pull/3888)
→ ready


### PR merged within the week
- [#3973 [MechanicalLoad] Implement buildStiffnessMatrix for LinearForceField](https://github.com/sofa-framework/sofa/pull/3973)
- [#3929 [FEM.Elastic] Implement buildStiffnessMatrix for FastTetrahedralCorotationalForceField](https://github.com/sofa-framework/sofa/pull/3929)
- [#3934 [all] Add DeprecatedData and RemovedData](https://github.com/sofa-framework/sofa/pull/3934)
- [#3971 [Sofa.Component] FIX default color for TetrahedronFEMForceField](https://github.com/sofa-framework/sofa/pull/3971)
- [#3980 [plugins] Remove references to external deleted plugins](https://github.com/sofa-framework/sofa/pull/3980)
- [#3976 [image] Fix crash in case no parameters provided to TransferFunction](https://github.com/sofa-framework/sofa/pull/3976)
- [#3979 [MechanicalLoad] Remove empty draw function in LinearForceField](https://github.com/sofa-framework/sofa/pull/3979)
- [#3975 [all] Minor clean on indentation and warning](https://github.com/sofa-framework/sofa/pull/3975)
- [#3970 [Spring] Implement buildStiffnessMatrix for SpringForceField](https://github.com/sofa-framework/sofa/pull/3970)
- [#3963 [Project] Start dev phase v23.12](https://github.com/sofa-framework/sofa/pull/3963)
- [#3960 [plugins] Remove references to old plugins](https://github.com/sofa-framework/sofa/pull/3960)
- [#3905 [Constraint.Lagrangian.Solver] LCPConstraintSolver: Fix when mu=0 (no friction)](https://github.com/sofa-framework/sofa/pull/3905)

---


# 21/06/2023
### News
- Feedback on VivaTech 2023
    - [SOFA booth](https://twitter.com/infinyTech3D/status/1669665532750987264) along with InfinyTech3D
    - [Compliance Robotics booth](https://twitter.com/ChristianDuriez/status/1666799824136445952)

### Technical discussions
- Careful: MacOS CI is not yet online :warning: wait before massive merge!
- Preparation of the v23.06 release
    - Linux and Windows are successfully generated, and tested
    - Waiting for MacOS CI to generate them
    - Issues on Caribou:
        - change repo name
        - change project name
        - clean scenes
        - ship scenes within install
        - check the use of the Cosserat bindings
        - add it to the fetchable plugins
- Go further with [#354 Support copy of some binary files](https://github.com/sofa-framework/SofaPython3/pull/354)
    - when preparing the python packages at install, the `configure_file()` is corrupting some files
    - investigate what does the macro and the `configure_file()` file (probably not only a simple copy)
    - Alex will give a try and could be a good first complicated topic for Paul

### SOFA PR review
- [#3963 [Project] Start dev phase v23.12](https://github.com/sofa-framework/sofa/pull/3963)
→ ready
- [#3960 [plugins] Remove references to old plugins](https://github.com/sofa-framework/sofa/pull/3960)
PreassembledMass and RigidScale should be removed to due to the hard link to Compliant and/or Flexible
→ wip
- [#3937 [all] Make local variables const](https://github.com/sofa-framework/sofa/pull/3937)
Ready but wait for the MacOS CI
→ ready (wait MACOS)
- [#3934 [all] Add DeprecatedData and RemovedData](https://github.com/sofa-framework/sofa/pull/3934)
Deeper review on the change in Base will be done. Reviews added, test failing (which is nice, this PR detected them!) and problem of indentation to solve
→ keep to review
- [#3931 Use NVI design pattern for drawVisual](https://github.com/sofa-framework/sofa/pull/3931)
Missing deprecation layer on the data `d_visible` in OglLabel. Else wait for the discussion "component and data update"
→ wip
- [#3930 [Sofa.Type] Reformat code](https://github.com/sofa-framework/sofa/pull/3930)
New rule `AllowShortCaseLabelsOnASingleLine: false` could be added, then the format script should be tested by other devs
→ keep to review
- [#3929 [FEM.Elastic] Implement buildStiffnessMatrix for FastTetrahedralCorotationalForceField](https://github.com/sofa-framework/sofa/pull/3929)
Failing tests are due to a CI machine not cleaned (due to MacOS missing CI), two reviews validating the PR.
→ ready
- [#3894 [LinearAlgebra] Implement CompressedRowSparseMatrixConstraint](https://github.com/sofa-framework/sofa/pull/3894)
Reviews taken into account. In the class, CompressedRowSparseMatrixConstraint a utilitary code was present: Fred removed it. 
Wait for MacOS CI to merge
→ ready (wait MACOS)
- [#3889 [Sofa.Simulation] First steps to remove the singleton Simulation](https://github.com/sofa-framework/sofa/pull/3889)
Change function name `sofa::simulation::node::init(node)` and `sofa::simulation::node::initRoot(rootNode)`
→ ready
- [#3882 [plugin] Add fetchable SoftRobots](https://github.com/sofa-framework/sofa/pull/3882)
Warnings with the topologyHandler in the SoftRobots plugin were remaining. When the scene in constructed, some nodes are initialized before the global initialization. This double `init()` on Mass, the topology handlers are sending a warning. A proposed solution is to use the static MeshTopology instead, a longer term solution would be to avoid these double init.
→ keep to review


### PR merged within the week
- [#3957 [Simulation.Core] Deprecate unused classes *VisitorScheduler](https://github.com/sofa-framework/sofa/pull/3957)
- [#3890 [Plugins] ADD external collisions plugins](https://github.com/sofa-framework/sofa/pull/3890)
- [#3955 [Mapping/tests] Remove dependency on SceneCreator](https://github.com/sofa-framework/sofa/pull/3955)
- [#3954 [Sofa.Simulation] Remove Node::bwdInit](https://github.com/sofa-framework/sofa/pull/3954)
- [#3946 [all] Remove few lines of code that do nothing](https://github.com/sofa-framework/sofa/pull/3946)
- [#3935 [MechanicalLoad] Restore addKToMatrix and test SurfacePressureForceField](https://github.com/sofa-framework/sofa/pull/3935)
- [#3925 [Projective] Fix and test FixedPlaneConstraint](https://github.com/sofa-framework/sofa/pull/3925)
- [#3891 [all] Rename DefaultContactManager into CollisionResponse](https://github.com/sofa-framework/sofa/pull/3891)

---

# 14/06/2023
### News
- VivaTech 2023 is coming, join us in Paris on Friday 16th of June!
- CI MacOS is down due to moving of the SOFA consortium staff and infrastructure
- Still a very nice dev activity (but therefore a lot of review effort)!


### Technical discussions
- [#3930 [Sofa.Type] Reformat code](https://github.com/sofa-framework/sofa/pull/3930)
Such a formatting tool has a great interest for SOFA, but for now not to apply on the whole codebase. With 25+ open PR, applying it to all SOFA would generate conflicts as well as make the comparison with older codes complicated. Moreover, only one rule (e.g. only the code tabulation) can not be applied. Howevever, the script can be applied on separated modules. Alex will test clang-format in command line and a review of the format is needed.
  - Remark: OK to apply it on Sofa.Type. Exntending it to SOFA is not a priority, minimum effort for PR author and for the core-dev
  - it would be simpler to apply it once on the whole code base (easy to do in the Sofa.Core)
  - must be done in a synchronized way (for developer with multiple branches)
  - then suggest/automatize/enforce format in PR (through CI, or GitHub actions) → Paul
- [#3924 [MechanicalLoad] Replace doUpdateInternal by callback: ConstantFF](https://github.com/sofa-framework/sofa/pull/3924)
  - doUpdateInternal API was a DataEngine mechanism in all BaseObject to allow for a triggered update of components through the doUpdateInternal function.
It was allowing for having input and output data but it is not spread and could be replaced by data
  - #3636 is pursueing the work by separating the callback to have one per data, and it adds new data as input while having read-only data which are coherent
    - have the read-only constraint (more than only GUI) and how to implement it (check in `beginEdit()`, BaseData, Data)
    - break circular dependencies seems a good property, but we could keep only one input with an engine allowing to have other input
    - a dedicated discussion will take place next week!




### SOFA PR review
- [#3925 [Projective] Fix and test FixedPlaneConstraint](https://github.com/sofa-framework/sofa/pull/3925)
→ ready
- [#3905 [Constraint.Lagrangian.Solver] LCPConstraintSolver: Fix when mu=0 (no friction)](https://github.com/sofa-framework/sofa/pull/3905)
A discussion remains (but out of the PR scope): how to have a cleaner, simpler and more generic way to define friction
→ ready
- [#3903 [Spring] Rename RestShapeSpringsForceField to a more user-oriented name](https://github.com/sofa-framework/sofa/pull/3903)
Agreement on names found [here](https://github.com/sofa-framework/sofa/pull/3903#issuecomment-1580109913). An issue will be created.
→ closed
- [#3894 [LinearAlgebra] Implement CompressedRowSparseMatrixConstraint](https://github.com/sofa-framework/sofa/pull/3894)
Brings back the InSimo's work to replace MapMapSparseMatrix. Some refactoring could be done but a deep review is needed from a max number of devs.
→ keep to  review
- [#3891 [all] Rename DefaultContactManager into CollisionResponse](https://github.com/sofa-framework/sofa/pull/3891)
→ ready
- [#3890 [Plugins] ADD external collisions plugins](https://github.com/sofa-framework/sofa/pull/3890)
PR on plugins merged, it's ready. Just note that those plugins do not have any CI, use at your own risk.
→ ready
- [#3889 [Sofa.Simulation] First steps to remove the singleton Simulation](https://github.com/sofa-framework/sofa/pull/3889)
Fred noticed the change of `init()` functions which disappeared but `initNode()` has changed and a new `initNodeNoContextUpdate()` has been added. Damien suggests the use of different namespace to explicit the perimeter of the init function but `sofa::simulation::simulation::init()` could be misleading. A coherent renaming will be proposed
→ keep to review
- [#3882 [plugin] Add fetchable SoftRobots](https://github.com/sofa-framework/sofa/pull/3882)
CI works on the SoftRobots scenes and Alex is working on fixing the failing scenes in the plugin. If fixing becomes too complex, some scenes might be added to the ignored files. 
→ wip

### PR merged within the week
- [#3921 [Mapping.NonLinear] Implement buildGeometricStiffnessMatrix for DistanceFromTargetMapping + example](https://github.com/sofa-framework/sofa/pull/3921)
- [#3949 [IO.Mesh] More debug info in the error message in MeshSTLLoader](https://github.com/sofa-framework/sofa/pull/3949)
- [#3933 [Helper] Properly deprecate an already deprecated function](https://github.com/sofa-framework/sofa/pull/3933)
- [#3932 [all] Cosmetic: apply nested namespaces style](https://github.com/sofa-framework/sofa/pull/3932)
- [#3914 [Logging] Suggestion to better highlight warnings in console](https://github.com/sofa-framework/sofa/pull/3914)
- [#3918 [Core] Access cumulative sum of VecIds through proxy class](https://github.com/sofa-framework/sofa/pull/3918)
- [#3922 [Config] Allow fast math mode for gcc/clang](https://github.com/sofa-framework/sofa/pull/3922)
- [#3915 [all] Minor clean of types](https://github.com/sofa-framework/sofa/pull/3915)
- [#3850 [Spring] Limit spring force to some axis](https://github.com/sofa-framework/sofa/pull/3850)

---

# 07/06/2023
### News
- VivaTech 2023 is coming, join us in Paris on Friday 16th of June!
- CI MacOS is down due to [moving of the SOFA consortium staff and infrastructure](https://twitter.com/SofaFramework/status/1665717705813422081)
- Nice dev activity!


### Technical discussions
- Release v23.06 process ongoing
    - SofaPython3: merged PR [#351](https://github.com/sofa-framework/SofaPython3/pull/351)
    - Remove reference:  SofaPython, THMPGSpatialHashing, Flexible, Compliant, OptiTrackNatNet, OpenCTMPlugin
    - Make sure a v23.06 branch is available in your plugins: Tearing, IT3DToolkit, Cosserat, SoftRobots, MOR, STLIB
    - Test the addition of a new plugin: Caribou
- Lifecycle for v23.12 will start after the release
- PR to review
    - [#3903 [Spring] Rename RestShapeSpringsForceField to a more user-oriented name](https://github.com/sofa-framework/sofa/pull/3903)
    The [new nomenclature](https://github.com/sofa-framework/sofa/pull/3903#issuecomment-1580109913) suit all developers, renaming upcoming!
    - [#3912 [Mass] Deprecate and make DiagonalMass inherit from MeshMatrixMass](https://github.com/sofa-framework/sofa/pull/3912)
    Todo:
        - assess again performances on large mesh
        - remove CUDADiagonalMass
        - edge implementation to backport in MMM
        - deprecate XspLoaders (later, create an issue)
    
- Damien is progressing well on the update of the SofaPython3 documentation
 
### SOFA PR review
- [#3918 [Core] Access cumulative sum of VecIds through proxy class](https://github.com/sofa-framework/sofa/pull/3918)
With non-linear mappings, the derivative of J times the forces (on the mapped object) f has to be computed. Several forces apply: physical forces and Lagrangian forces contained in two different data (stored in different VecIds). The refactoring associated to the new matrix assemlby broke the fact that Lagrangian forces were taken into account in the geometric stiffness. This PR fixes this.
→  ready
- [#3882 [plugin] Add fetchable SoftRobots](https://github.com/sofa-framework/sofa/pull/3882)
Now SoftRobots plugin have a repository `examples/`. Force full build triggered, let's wait CI.
→ keep to review
- [#3850 [Spring] Limit spring force to some axis](https://github.com/sofa-framework/sofa/pull/3850)
→ ready

### PR merged within the week
- [#3919 [examples] Remove example for MechanicalMatrixMapper](https://github.com/sofa-framework/sofa/pull/3919)
- [#3920 [applications] remove unused variable](https://github.com/sofa-framework/sofa/pull/3920)
- [#3911 [All] Remove warnings for v23.06](https://github.com/sofa-framework/sofa/pull/3911)
- [#3821 [Components] Add functions to visualization of TetrahedronFemForceField](https://github.com/sofa-framework/sofa/pull/3821)
- [#3913 [Helper] Improve text message for users in ComponentChange](https://github.com/sofa-framework/sofa/pull/3913)
- [#3887 [SolidMechanics] Use accessors & make geometrical data required in BFF](https://github.com/sofa-framework/sofa/pull/3887)
- [#3884 [contact] Add missing call to super init](https://github.com/sofa-framework/sofa/pull/3884)
- [#3871  [all] Deprecate unused verbose data](https://github.com/sofa-framework/sofa/pull/3871)
- [#3870 [Config] Fix cross-compilation for embedded external libs](https://github.com/sofa-framework/sofa/pull/3870)
- [#3868 [SofaCUDA] No longer use deprecated texture references in HexaTLED](https://github.com/sofa-framework/sofa/pull/3868)

---

# 31/05/2023
### News
- Feedback from [SOFA Technical Committee #15](https://www.sofa-framework.org/sofa-events/technical-committees/). A new format could be suggested: separate STC roadmap discussions from the coding sprint, this would have the advantage of taking the time to converge on the roadmap.
- Next event: SOFA at VivaTech 2023 on Friday 16th of June!

### Technical discussions
- [#3903 [Spring] Rename RestShapeSpringsForceField to a more user-oriented name](https://github.com/sofa-framework/sofa/pull/3903)
A common use of RestShapeSpringsForceField is to fix some points using forces and sometimes fixing points to another object. In general this raises the question of: defining a naming convention on such components to distinguish:
  - projective constraints (physicless, forceless)
  - weak force constraints (physicless with forces)
  - Lagrange-based constraints (taking into account the physics and applying forces)
- Process for the v23.06 release will start soon

### SOFA PR review
- [#3888 [Constraint] Add tag to classify constraints](https://github.com/sofa-framework/sofa/pull/3888)
Proof of concept further to STC#15 discussions but so far, no use of this mechanism. Feedback from the community requested. A usecase could be to warn the user in LCPConstraintSolver when adding BilateralInteractionConstraint while this constraint solver does not support it.
→ keep to review
- [#3887 [SolidMechanics] Use accessors & make geometrical data required in BFF](https://github.com/sofa-framework/sofa/pull/3887)
→  ready
- [#3884 [contact] Add missing call to super init](https://github.com/sofa-framework/sofa/pull/3884)
→  ready
- [#3882 [plugin] Add fetchable SoftRobots](https://github.com/sofa-framework/sofa/pull/3882)
An `examples/` folder should be at the root in SoftRobots for the CI to find it. It would be nice to have SoftRobots following this format. Possibly we should add STLIB.
If this does not work, we will ignore the scenes.
→  wip
- [#3871  [all] Deprecate unused verbose data](https://github.com/sofa-framework/sofa/pull/3871)
→ ready
- [#3870 [Config] Fix cross-compilation for embedded external libs](https://github.com/sofa-framework/sofa/pull/3870)
→ ready
- [#3868 [SofaCUDA] No longer use deprecated texture references in HexaTLED](https://github.com/sofa-framework/sofa/pull/3868)
The added scene is failing because CUDA scene are not tested on the CI. Add the scene to the ignore list, then rebase, then ready
→ keep to review
- [#3850 [Spring] Limit spring force to some axis](https://github.com/sofa-framework/sofa/pull/3850)
An idea to avoid this new data was to use a mapping but it has been concluded that it would complexify too much the scene and no one is available for the implementation.
→ wip
- [#3821 [Components] Add functions to visualization of TetrahedronFemForceField](https://github.com/sofa-framework/sofa/pull/3821)
PR still to review, data renaming using d_ should be done in another PR
→ keep to review


### PR merged within the last 2 weeks
- [#3902 [SofaCUDA] Replace deprecated vector types](https://github.com/sofa-framework/sofa/pull/3902)
- [#3886 [examples] Fix unstable scene constantMomentum.scn](https://github.com/sofa-framework/sofa/pull/3886)
- [#3515 [LinearAlgebra] Pull Insimo's CompressedRowSparseMatrix into the main branch](https://github.com/sofa-framework/sofa/pull/3515)
- [#3876 [test] Fix failing unit test](https://github.com/sofa-framework/sofa/pull/3876)
- [#3869 [SofaCUDA] Deprecated CudaTexture.h](https://github.com/sofa-framework/sofa/pull/3869)
- [#3865 [all] include base class inl file](https://github.com/sofa-framework/sofa/pull/3865)
- [#3864 [test] Fix unit test on RestShapeSpringsForceField](https://github.com/sofa-framework/sofa/pull/3864)
- [#3861 [all] Change variable name supportOnlySymmetricMatrix in MParams ](https://github.com/sofa-framework/sofa/pull/3861)
- [#3858 [Constraint.Lagrangian] Add messages when no compliance is given](https://github.com/sofa-framework/sofa/pull/3858)
- [#3857 [Constraint.Lagrangian] Activate the export of lambda forces by default](https://github.com/sofa-framework/sofa/pull/3857)
- [#3855 [plugins] Remove fetching of SofaPython](https://github.com/sofa-framework/sofa/pull/3855)
- [#3848 [Spring] Remove unused dependencies](https://github.com/sofa-framework/sofa/pull/3848)
- [#3843 [SceneChecking] Add check when setting contactStiffness uselessly](https://github.com/sofa-framework/sofa/pull/3843)
- [#3783 [StateContainer] Fix bug in dynamic data registration](https://github.com/sofa-framework/sofa/pull/3783)
- [#3834 [LinearAlgebra] Change access specifier for the method set](https://github.com/sofa-framework/sofa/pull/3834)
 

----
# 24/05/2023
:x: No meeting due to the [SOFA Technical Committee #15](https://www.sofa-framework.org/sofa-events/technical-committees/) taking place in Paris!

----
# 17/05/2023
### News
- [SOFA Technical Committee](https://www.sofa-framework.org/sofa-events/technical-committees/) in Paris from May 23th to 26th - Next week !
- VivaTech 2023 : 3 demos based on SOFA!

### Technical discussions
- Page on [how to release on the wiki](https://github.com/sofa-framework/sofa/wiki/Release-management-for-SOFA%20)
- Issue when changing the `group` data dynamically in CollisionModel [#346](https://github.com/sofa-framework/SofaPython3/issues/346%20)
  - Quick dirty fix suggested
  - AbstractTypeInfo could be updated to offer a consistent API, [see comment](https://github.com/sofa-framework/sofa/pull/3851#issuecomment-1545409905%20)
- Creation and freeze of the v23.06 release branch
  - Share process to release
  - Extend it to plugins : will be done while doing the release
- SOFA in conda by Olivier: packages will be done for each plugin + SOFA
→ first PR on conda forge will soon take place

### SOFA PR review
- [#3865 [all] include base class inl file](https://github.com/sofa-framework/sofa/pull/3865)
    Required if compatibility with CUDA 12 is desired
    → to review
- [#3861 [all] Change variable name supportOnlySymmetricMatrix in MParams](https://github.com/sofa-framework/sofa/pull/3861)
    → ready
- [#3858 [Constraint.Lagrangian] Add messages when no compliance is given](https://github.com/sofa-framework/sofa/pull/3858)
    → ready
- [#3857 [Constraint.Lagrangian] Activate the export of lambda forces by default](https://github.com/sofa-framework/sofa/pull/3857)
    Wait for CI and then merge
    → ready
- [#3855 [plugins] Remove fetching of SofaPython](https://github.com/sofa-framework/sofa/pull/3855)
    → ready
- [#3850 [Spring] Limit spring force to some axis](https://github.com/sofa-framework/sofa/pull/3850)
    Interesting contributions (componentState, cleans) but the feature constraining the direction of the force of a RestShapeSFF is not that interesting for SOFA.
    → to be discussed (waiting feedback from Youness)
- [#3843 [SceneChecking] Add check when setting contactStiffness uselessly](https://github.com/sofa-framework/sofa/pull/3843)
    → ready
- [#3834 [LinearAlgebra] Change access specifier for the method set](https://github.com/sofa-framework/sofa/pull/3834)
    Reviews taken into account
    → ready
- [#3821 [Components] Add functions to visualization of TetrahedronFemForceField](https://github.com/sofa-framework/sofa/pull/3821)
    Review to be done by hugtalbot
    → keep to review
- [#3783 [StateContainer] Fix bug in dynamic data registration](https://github.com/sofa-framework/sofa/pull/3783)
    Reviews to take into account. Small change
    → keep to review

### BeamAdapter PR review
- [#95  Disable BeamLengthMapping test](https://github.com/sofa-framework/BeamAdapter/pull/95)
Test failing to investigate. The issue seems to be a precision issue (1e-13~14), epernod nicely proposed himself
→ keep to review
- [#94 [MultiAdaptiveBeamMapping] Fix potential bug when removing baseEdge](https://github.com/sofa-framework/BeamAdapter/pull/94)
Small fix on type avoiding auto
→ ready and merged


### PR merged within the week
- [#3848 [Spring] Remove unused dependencies](https://github.com/sofa-framework/sofa/pull/3848)
- [#3834 [LinearAlgebra] Change access specifier for the method set](https://github.com/sofa-framework/sofa/pull/3834)
- [#3838 [Mapping.NonLinear] Warns when non-symmetric matrix is produced](https://github.com/sofa-framework/sofa/pull/3838)


----
# 10/05/2023
### News
- [SOFA Technical Committee #15](https://www.sofa-framework.org/sofa-events/technical-committees/) in Paris from May 23th to 26th - Organization
  - [REGISTER NOW!](https://www.sofa-framework.org/sofa-events/technical-committees/registration/)
  - Social events are booked!
- For next STCs, Lille as a location might be preferred regarding the hotel / facilities availability

### Technical discussions
- Merge of the [Matrix Assembly update #2777](https://github.com/sofa-framework/sofa/pull/2777) feedback: not much feedback in general, the SoftRobots plugin has been successfully updated in [#213](https://github.com/SofaDefrost/SoftRobots/pull/213)
- Cosserat plugin:
  - some GitHub CI issue, related to pybind version (forcing to use C++14), used for Cosserat bindings
  - State of code: clean of examples is required
→ a tool is required to test python scenes in plugins
- [Issue when changing the `group` data dynamically in CollisionModel](https://github.com/sofa-framework/SofaPython3/issues/346#issuecomment-1541843730), the change is not taken into account: it seems that setting a value in a set insert the new value, but does not remove the old one
→ feedback from Damien is expected
- Creation of the [v23.06 release branch](https://github.com/sofa-framework/sofa/tree/v23.06): done today. Remaining todo:
  - All PR must now have a milestone specified
  - Share process to release
  - Extend it to plugins
- Reviews on [BeamAdapter PR](https://github.com/sofa-framework/BeamAdapter/pulls) are needed as well!

### SOFA PR review
- [#3843 [SceneChecking] Add check when setting contactStiffness uselessly](https://github.com/sofa-framework/sofa/pull/3843)
Factorize checks in separate functions
→ wip
- [#3838 [Mapping.NonLinear] Warns when non-symmetric matrix is produced](https://github.com/sofa-framework/sofa/pull/3838)
Renaming `mparams->symmetricMatrix` in as `mparams->supportOnlySymmetricMatrix` should be done in another PR
→ wait for CI then ready
- [#3834 [LinearAlgebra] Change access specifier for the method set.](https://github.com/sofa-framework/sofa/pull/3834)
Merge the `public:` area, then ready
→ wip
- [#3833 [Lagrangian.Model] Missing _API keyword](https://github.com/sofa-framework/sofa/pull/3833)
→ wait for CI then ready
- [#3821 [Components] Add functions to visualization of TetrahedronFemForceField](https://github.com/sofa-framework/sofa/pull/3821)
Ziqiu requested some assistance, Hugo should help
→ wip
- [#3806 [SofaCUDA] Explicit instantiation of ForceField class for Cuda types](https://github.com/sofa-framework/sofa/pull/3806)
Include of inl classes inheriting from ForceField should be done. Another PR will be open .
→ closed
- [#3783 [StateContainer] Fix bug in dynamic data registration](https://github.com/sofa-framework/sofa/pull/3783)
Check if when adding an existing alias throws a warning, merge changes and ready
→ keep to review
- [#3515 [LinearAlgebra] Pull I