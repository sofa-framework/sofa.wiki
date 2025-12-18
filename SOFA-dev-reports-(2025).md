Join us every Thursday **9:30 am CET** online: [www.sofa-framework.org/sofa-dev-meeting](https://www.sofa-framework.org/sofa-dev-meeting)

----
# 25/12/2025
No SOFA dev meeting :christmas_tree: Let's meet next year!

For :two::zero::two::six:, next meeting will be on January 8th :arrow_right: [2026 SOFA dev reports](https://github.com/sofa-framework/sofa/wiki/SOFA-dev-reports-(2026)/)

:gift: :gift_heart: :gift: 

# 18/12/2025

### News
- [Awards 2026 competition](https://www.sofa-framework.org/sofa-events/sofa-week-2026/awards/) will be open thorough the year!
- Possible dates for the STC#21 : June 24-26 in Strasbourg


### Technical discussions
- Release branch creation: TODAY
- Binary release will be done early January
- Remaining unit tests failing, that will be tackled
- spdlog could be generalized for message in SOFA, possibly header-only

### PR review
#### SOFA PR review
- [#5823 [Node] A node name can now be surrounded by quotation marks ](https://github.com/sofa-framework/sofa/pull/5823)
Need to change '/' character into another not breaking one like '|'
→ wip
- [#5822 [Spring] SpringForceField now handles configuration singularity](https://github.com/sofa-framework/sofa/pull/5822)
Review comments pending.
→ keep to review
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
Review comments pending. Let's see if tests scene passes and take comment into account
→ keep to review
- [#5817 [CI] Deactivate timeouting scene](https://github.com/sofa-framework/sofa/pull/5817)
Removing the slash "/Component" might help
→ keep to review
- [#5663 [ODESolver] Lifecycle v25.12 : disable deprecated data](https://github.com/sofa-framework/sofa/pull/5663)
Required in v25.12, wait for CI then ready (and merge [#562](https://github.com/sofa-framework/SofaPython3/pull/562) too)
→ keep to review


#### SOFAPYTHON3 PR review
- [#562 Update advanced_timer.py with comments and fix deprecated data](https://github.com/sofa-framework/SofaPython3/pull/562)
→ ready
- [#561 Clean getRecords in Timer module](https://github.com/sofa-framework/SofaPython3/pull/561)
Review needed here
→ keep to review
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Still not tested
→ keep to review


#### CI PR review
- [#76 Update PR label checks for review and ready status](https://github.com/sofa-framework/ci/pull/76)
→ ready


#### SOFAGLFW PR review
- [#253 [Record] Use rotating PBO to accelerate recording](https://github.com/sofa-framework/SofaGLFW/pull/253)
Hugo will test the PR (merge after release branch is created)
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#5835 [Helper] Replace weird implicit cast with an explicit cast](https://github.com/sofa-framework/sofa/pull/5835)
- [#5834 [BuiltConstraintSolver] Fix for regularization call with empty W and SVD](https://github.com/sofa-framework/sofa/pull/5834)
- [#5792 [Collision] Add ccd collision detection based on TightInclusion method](https://github.com/sofa-framework/sofa/pull/5792)
- [#5801 [CMake] Define generator in cmake-gui](https://github.com/sofa-framework/sofa/pull/5801)
- [#5811 [all] Deprecate contaminating using declarations of BaseObject](https://github.com/sofa-framework/sofa/pull/5811)
- [#5826 [GUI.Common] Fix OperationFactory::getInstance() on macOS + pixi / conda](https://github.com/sofa-framework/sofa/pull/5826)
- [#5833 [image] Try fix linking issue](https://github.com/sofa-framework/sofa/pull/5833)
- [#5830 [image] Remove dependency to Multitreading by modularizing part of the code](https://github.com/sofa-framework/sofa/pull/5830)
- [#5829 [All] Fix small typos](https://github.com/sofa-framework/sofa/pull/5829)
- [#5819 [all] Virtual inheritance of SingleStateAccessor](https://github.com/sofa-framework/sofa/pull/5819)
- [#5804 [Constraints] Rename PGS into BlockGaussSeidel](https://github.com/sofa-framework/sofa/pull/5804)
- [#5816 [CI] Fix bad syntax in trigger build script](https://github.com/sofa-framework/sofa/pull/5816)
- [#5813 [DrawToolGL] Frame: fix crash on macOS](https://github.com/sofa-framework/sofa/pull/5813)
- [#5805 [gui] Cleaning BaseViewer selection](https://github.com/sofa-framework/sofa/pull/5805)
- [#5818 [Helper] Add test with SelectableItem as Data](https://github.com/sofa-framework/sofa/pull/5818)
- [#5810 [CI] Update actions: check label and PR age](https://github.com/sofa-framework/sofa/pull/5810)
- [#5809 [Type] Mimic traits from Mat in MatSym](https://github.com/sofa-framework/sofa/pull/5809)

#### SOFAPYTHON3 PR merged
- [#559 Add example scene using CCDTightInclusion](https://github.com/sofa-framework/SofaPython3/pull/559)
- [#560 Apply name changing on code and examples](https://github.com/sofa-framework/SofaPython3/pull/560)

#### BEAMADAPTER PR merged
- [#208 Apply name changing on code and examples](https://github.com/sofa-framework/BeamAdapter/pull/208)

#### DOC PR merged
- [#209 Add description for SofaViscoElastic SofatRobots.Inverse](https://github.com/sofa-framework/doc/pull/209)

#### SOFAGLFW PR merged
- [#251 Update README with video recording dependencies and shortcuts](https://github.com/sofa-framework/SofaGLFW/pull/251)
- [#249 Alternative: Allow shortcut CTRL+O to open file ](https://github.com/sofa-framework/SofaGLFW/pull/249)
- [#248 Add button to take screenshot](https://github.com/sofa-framework/SofaGLFW/pull/248)
- [#243  Create a shortcut for scene axis ](https://github.com/sofa-framework/SofaGLFW/pull/243)
- [#252 Add display flags menu to the display port parameters](https://github.com/sofa-framework/SofaGLFW/pull/252)
- [#246 [Record] Add a VideoRecorder using libav (ffmpeg)](https://github.com/sofa-framework/SofaGLFW/pull/246)
- [#250 Fix warnings](https://github.com/sofa-framework/SofaGLFW/pull/250)
- [#242 Use CTRL for keyboard events](https://github.com/sofa-framework/SofaGLFW/pull/242)

#### CGALPLUGIN PR merged
- [#40 Fix compilation when not using `image` plugin](https://github.com/sofa-framework/CGALPlugin/pull/40)

#### SOFASPHFLUID PR merged
- [#18 Include base class inl](https://github.com/sofa-framework/SofaSphFluid/pull/18)


---


# 11/12/2025

### News
- Release is coming, the v25.12 branch will be frozen
    - backport flag is available for PR to be merged for v25.12
    - breaking PR will be possible to merge starting from Tomorrow


### Technical discussions
- Several test failures are now detected by the GitHub-based CI, a sprint could be organized to fix them
- METIS compilation fail when building package, warning appeared out of nowhere on CI without any code change with flag -Wall + -Werror. Dirty solution: removed -Wxx flags from compilation. 


### PR review
#### SOFA PR review
- [#5819 [all] Virtual inheritance of SingleStateAccessor](https://github.com/sofa-framework/sofa/pull/5819)
Needed when a component inherits from two components, themselves inheriting from SingleStateAccessor. Compilation fails on CUDA
→ keep to review
- [#5818 [Helper] Add test with SelectableItem as Data](https://github.com/sofa-framework/sofa/pull/5818)
→ ready
- [#5817 [CI] Add timeout option for timeouting scene](https://github.com/sofa-framework/sofa/pull/5817)
→ wip
- [#5816 [CI] Fix bad syntax in trigger build script](https://github.com/sofa-framework/sofa/pull/5816)
→ ready
- [#5813 [DrawToolGL] Frame: fix crash on macOS](https://github.com/sofa-framework/sofa/pull/5813)
→ ready
- [#5811 [all] Deprecate contaminating using declarations of BaseObject](https://github.com/sofa-framework/sofa/pull/5811)
Would be great to 
→ ready 
- [#5810 [GitHub] Update actions: check label and PR age](https://github.com/sofa-framework/sofa/pull/5810)
→ ready
- [#5809 [Type] Mimic traits from Mat in MatSym](https://github.com/sofa-framework/sofa/pull/5809)
→ ready
- [#5805 [gui] Cleaning BaseViewer selection](https://github.com/sofa-framework/sofa/pull/5805)
Next step : GLFW should now allow to change the selectionColor
→ ready
- [#5804 [Constraints] Rename PGS into BlockGaussSeidel](https://github.com/sofa-framework/sofa/pull/5804)
→ ready
- [#5801 [CMake] Define generator in cmake-gui](https://github.com/sofa-framework/sofa/pull/5801)
To test using a custom generator. If working then ready.
→ keep to review
- [#5792 [Collision] Add ccd collision detection based on TightInclusion method](https://github.com/sofa-framework/sofa/pull/5792)
Wait for the CI, then ready
→ keep to review
- [#5782 [Visual] Introduce generic visualization of mesh](https://github.com/sofa-framework/sofa/pull/5782)
Ongoing resolution by Alex
→ keep to review
- [#5663 [ODESolver] Lifecycle v25.12 : disable deprecated data](https://github.com/sofa-framework/sofa/pull/5663)
→ wip


#### SOFAPYTHON3 PR review
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Scene is failing, more testers should assess the PR
→ keep to review


#### SOFAGLFW PR review
- [#250 Fix warnings](https://github.com/sofa-framework/SofaGLFW/pull/250)
Take review into account
→ wip /s
- [#249 Alternative: Allow shortcut CTRL+O to open file ](https://github.com/sofa-framework/SofaGLFW/pull/249)
To be tested 
→ keep to review
- [#248 Add button to take screenshot](https://github.com/sofa-framework/SofaGLFW/pull/248)
To be tested
→ keep to review
- [#243  Create a shortcut for scene axis ](https://github.com/sofa-framework/SofaGLFW/pull/243)
To be tested (through the test on 249)
→ keep to review
- [#242 Use CTRL for keyboard events](https://github.com/sofa-framework/SofaGLFW/pull/242)
To be tested (through the test on 249)
→ keep to review


#### CGALPLUGIN PR review
- [#40 Fix compilation when not using `image` plugin](https://github.com/sofa-framework/CGALPlugin/pull/40)
→ ready 


### PR merged within the week
#### SOFA PR merged
- [#5815 [CI] Fix reboot action](https://github.com/sofa-framework/sofa/pull/5815)
- [#5812 [CI] Fix default preset to launch unit and regression tests](https://github.com/sofa-framework/sofa/pull/5812)
- [#5762 [CI] Add new GitHub-based continuous integration](https://github.com/sofa-framework/sofa/pull/5762)
- [#5795 [DrawToolGL] FIX crash related to Frame drawing](https://github.com/sofa-framework/sofa/pull/5795)
- [#5791 [PersistentContact] Update the plugin according to SOFA changes](https://github.com/sofa-framework/sofa/pull/5791)
- [#5789 [Collision.Geometry] Rename *Model header files to *CollisionModel](https://github.com/sofa-framework/sofa/pull/5789)
- [#5757 [Sofa.GUI.Common] Fix the setting of viewer's camera as it is not working properly currently](https://github.com/sofa-framework/sofa/pull/5757)
- [#5748 [HyperElastic] Add a working version of Ogden's material law](https://github.com/sofa-framework/sofa/pull/5748)


#### BEAMADAPTER PR merged
- [#207 [BeamAction] Fix key event behavior to be able to hold key to move faster](https://github.com/sofa-framework/BeamAdapter/pull/207)


#### REGRESSION PR merged
- [#87 [Regression] Add reference for scene testing Ogden's model](https://github.com/sofa-framework/Regression/pull/87)

---

# 04/12/2025

### News
- [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025) Took place last week
    - Discover the [150+ participants](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Participants)
    - [STC#20](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#STC) led to the definition of a technical roadmap, it will be presented at the next SOFA dev meeting
    - Still technical issues for online participation: our apologies, new technical infrastructure has been prepared for 2026!
    - All feedback are most welcome

### Technical discussions
- Release is coming, the release branch will be frozen by middle of next week. Make sure to milestone all your ongoing PR
- Interest PR on check dynamic allocation : [Add Realtime Sanitizer (RTsan) support](https://github.com/stack-of-tasks/pinocchio/pull/2809)
- [#5794 [Core] Start renaming BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/5794)
    - This renaming comes from the fact that Object is an old nomenclature which is not anymore used in the SOFA lexicography. This corresponds today to a Component
    - Base inherits from IntrusiveObject, this part should also be considered (Base to rename?). This will be done later


### PR review
#### SOFA PR review
- [#5807 [Type] Extern template specialization of MatSym](https://github.com/sofa-framework/sofa/pull/5807)
Here it is important toadd the explicit instantiation to make sure all symbols are compiled. But adding the external symbol will force the compiler to use the binary version of the code and we will loose potential, so we need to benchmark it.
→ wip
- [#5806 [Type] Extern template specialization of Vec](https://github.com/sofa-framework/sofa/pull/5806)
Adding the external symbol will force the compiler to use the binary version of the code and we will loose potential, so we need to benchmark it.
→ wip
- [#5805 [gui] Cleaning BaseViewer selection](https://github.com/sofa-framework/sofa/pull/5805)
Since orange is the color of CollisionModel, we should use another color.
Suggested color : purple to avoid the current yellow (too hard to see)
→ keep to review
- [#5804 [Constraints] Rename PGS into BlockGaussSeidel](https://github.com/sofa-framework/sofa/pull/5804)
Need to fix the CI, integrate changes and try as many plugins as possible
→ wip
- [#5801 [CMake] Define generator in cmake-gui](https://github.com/sofa-framework/sofa/pull/5801)
Give a try specifying another specific generator (ex MakeFile)
→ keep to review
- [#5798 [FileSystem] Add openFileWithDefaultApplication method](https://github.com/sofa-framework/sofa/pull/5798)
Unsafe call to `std::system` might come from this PR. We would need to add a lot of sinitarizing or reduced right to tthe execution.
→ wip
- [#5795 [DrawToolGL] FIX crash related to Frame drawing](https://github.com/sofa-framework/sofa/pull/5795)
→ ready
- [#5794 [Core] Start renaming BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/5794)
PoC, see the above "Technical discussion" comment
→ keep to review
- [#5792 [Collision] Add ccd collision detection based on TightInclusion method](https://github.com/sofa-framework/sofa/pull/5792)
CI fails, need to be fixed. Later optimization will come in future PR.
→ keep to review
- [#5791 [PersistentContact] Update the plugin according to SOFA changes](https://github.com/sofa-framework/sofa/pull/5791)
Merge it then pluginize
→ ready
- [#5789 [Collision.Geometry] Rename Model header files to CollisionModel](https://github.com/sofa-framework/sofa/pull/5789)
Test CPack regarding the Compat folder, moving files
→ keep to review
- [#5782 [Visual] Introduce generic visualization of mesh](https://github.com/sofa-framework/sofa/pull/5782)
CI is failing on CUDA and this PR is milestoned v26.06
→ wip
- [#5762 [CI] Add new GitHub-based continuous integration](https://github.com/sofa-framework/sofa/pull/5762)
:rotating_light: ready to be merged :rotating_light: 
→ ready
- [#5757 [Sofa.GUI.Common] Fix the setting of viewer's camera as it is not working properly currently](https://github.com/sofa-framework/sofa/pull/5757)
→ ready
- [#5748 [HyperElastic] Add a working version of Ogden's material law](https://github.com/sofa-framework/sofa/pull/5748)
Unit tests were fixed in the process of factorizing the code. But the factorization is still not perfect. This factorization will be added in another PR.
→ ready
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
CI is failing. The comment "[ci-build]" shoudl be used to test the PR on the CI
→ wip


#### SOFAPYTHON3 PR review
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Let's make sure to try the scene, if it works, PR is ready
→ keep to review


#### BEAMADAPTER PR review
- [#207 [src] Fix key event behavior to be able to hold key to move faster](https://github.com/sofa-framework/BeamAdapter/pull/207)
→ ready


#### SOFAGLFW PR review
- [#243  Create a shortcut for scene axis ](https://github.com/sofa-framework/SofaGLFW/pull/243)
→ wip


#### CGALPLUGIN PR review
- [#40 Fix compilation when not using `image` plugin](https://github.com/sofa-framework/CGALPlugin/pull/40)
This type of issue should be managed with a dedicated subfolder `image/`. `target_compile_definitions` could be removed since the symbol is already created at `sofa_find_package()`.
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#5800 [Type] getsub for MatSym](https://github.com/sofa-framework/sofa/pull/5800)
- [#5777 [Simulation] Move all files related to tasks into a dedicated folder](https://github.com/sofa-framework/sofa/pull/5777)
- [#5802 [MultiThreading] Missing namespace in extern template instantiation](https://github.com/sofa-framework/sofa/pull/5802)
- [#5797 [Type] Add determinant for 1x1 matrices](https://github.com/sofa-framework/sofa/pull/5797)
- [#5796 [Type] Add determinant tests for 2x2 and 3x3 matrices](https://github.com/sofa-framework/sofa/pull/5796)


#### CI PR merged
- [#66 Jenkins gha migration](https://github.com/sofa-framework/ci/pull/66)



---



# 20/11/2025

### News
- 🔥 Next week is the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025) 🔥
    - Read the [conference program](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Symposium)
    - Discover the [150+ participants](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Participants)
    - Read the [STC#20 program](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#STC)
- Due to SOFA Week, no SOFA dev next week :no_entry: See you at the STC!


### Technical discussions
- CMake presets, need to specify generator for them to show on CMake-GUI 
    - Tests all use cases (basic user, advanced that want another generator on Cmake-GUI, command line user)


### PR review
#### SOFA PR review
- [#5789 [Collision.Geometry] Rename \*Model header files to \*CollisionModel](https://github.com/sofa-framework/sofa/pull/5789)
Compatibility layer, saving the history. Check the install CPack then ready
→ keep to review
- [#5788 [Topology.Mapping] Secure pointers access, remove macro and cache Data](https://github.com/sofa-framework/sofa/pull/5788)
Suggestion done to reserve, merge and ready
→ ready
- [#5784 [Topology] Container for prisms and pyramids](https://github.com/sofa-framework/sofa/pull/5784)
→ ready
- [#5782 [Visual] Introduce generic visualization of mesh](https://github.com/sofa-framework/sofa/pull/5782)
Very nice PR. GUI now proposes visualization option (e.g. adding LineAxis) and also while selecting an object. So a factorization of the drawing code could be done. Enabling the GUI to also draw the FEM but the components are also needed.
Deprecation if the ForceField doDraw could be done by using this component.
→ wip
- [#5777 [Simulation] Move all files related to tasks into a dedicated folder](https://github.com/sofa-framework/sofa/pull/5777)
To avoid loosing history of files, a "Compat" directory is added for the compatibility layer while saving the history. Rework the PR
→ wip
- [#5775 [CMake] Use find or fetch mechanism for nlohmann json](https://github.com/sofa-framework/sofa/pull/5775)
Same as for cxxopts. Might be breaking. Possibly update the expected version
→ ready
- [#5773 [image] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5773)
Registration of the test should be done within the test itself. Thanks Fred for the push. CGAL seems to be still struggling
→ wip
- [#5770 [Visual] Changes trackball to remove precession](https://github.com/sofa-framework/sofa/pull/5770)
→ ready
- [#5753 [Core] Search parent in whole map, not only first element](https://github.com/sofa-framework/sofa/pull/5753)
Comments were added. Linking error on CUDA and one scene test is failing and new review incoming
→ wip
- [#5748 [HyperElastic] Add a working version of Ogden's material law](https://github.com/sofa-framework/sofa/pull/5748)
CUDA and Regression compilation failing
→ keep to review


#### SOFAPYTHON3 PR review
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Scene wasn't working but changes has been made so we need to re test it.
→ to review
- [#556 Remove the implementation of getPathName as it is now in Sofa.Core.BaseData](https://github.com/sofa-framework/SofaPython3/pull/556)
→ ready
- [#548 [Prefab] Modify generic add to support object creation passing parameter for prefab](https://github.com/sofa-framework/SofaPython3/pull/548)
Need to be discussed among the Prefab workgroup
→ remove to-review




### PR merged within the week
#### SOFA PR merged
- [#5766 [Collision.Geometry] Rename TriangleOctreeModel to TriangleOctreeCollisionModel](https://github.com/sofa-framework/sofa/pull/5766)
- [#5722 [BuiltConstraintSolver] Add SVD based regularization strategy](https://github.com/sofa-framework/sofa/pull/5722)
- [#5783 [MeshTopology] Remove unused accessors for edges, faces, and elements](https://github.com/sofa-framework/sofa/pull/5783)
- [#5781 [Core] Remove spamming warning](https://github.com/sofa-framework/sofa/pull/5781)
- [#5779 [Type] Full support of Mat1x1](https://github.com/sofa-framework/sofa/pull/5779)
- [#5769 [All] Eigen: fix cmake to find Eigen 5 and fix compilation](https://github.com/sofa-framework/sofa/pull/5769)
- [#5776 [Type] Add symmetric matrix access test](https://github.com/sofa-framework/sofa/pull/5776)
- [#5755 [SofaCUDA] Link CUDA::cublas to SofaCUDA target](https://github.com/sofa-framework/sofa/pull/5755)
- [#5752 [FileSystem] Avoid race condition when two scenes try to create config dir in same time](https://github.com/sofa-framework/sofa/pull/5752)
- [#5749 [Sofa.Simulation] Change event propagation pruning](https://github.com/sofa-framework/sofa/pull/5749)
- [#5565 [SofaImplicitField] Add FieldToSurfaceMesh component](https://github.com/sofa-framework/sofa/pull/5565)


#### SOFAPYTHON3 PR merged
- [#555 Add Quaternion to python factory](https://github.com/sofa-framework/SofaPython3/pull/555)
- [#554 Improve error message when the SetDataFromArray does not match](https://github.com/sofa-framework/SofaPython3/pull/554)
- [#545 Add context manager behavior to Node()](https://github.com/sofa-framework/SofaPython3/pull/545)
- [#542 Support more types of linear systems](https://github.com/sofa-framework/SofaPython3/pull/542)
- [#558 add missing required plugin in test](https://github.com/sofa-framework/SofaPython3/pull/558)


#### DOC PR merged
- [#208 Update links for videos](https://github.com/sofa-framework/doc/pull/208)


#### SOFAGLFW PR merged
- [#245 FIX rendering when the FBO contains non-opaque image.](https://github.com/sofa-framework/SofaGLFW/pull/245)



---

# 13/11/2025

### News
- ⏲️ Less than 2 weeks left ⏲️ Register now for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
    - Read the [pre-program SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Symposium) (final program incoming)
    - Discover the [participants](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Participants)
- Prepare your slides for the STC#20
- A new Inria team is recruiting on SOFA [ÉPIMETHÉE](https://research.pasteur.fr/en/team/decision-and-bayesian-computation/)



### Technical discussions

- CMake 4 : see the [work done on Nix](https://github.com/NixOS/nixpkgs/issues/445447)
- SOFA Technical Committee : [program](https://www.sofa-framework.org/stc20/program)
- See issues for the [STC#20 sprint](https://github.com/sofa-framework/sofa/issues?q=is%3Aissue+is%3Aopen+label%3ASTC%2320)
- Long discussion about new profiles to recruit 
:briefcase: Looking for a job? Get in touch with the devs :email: consortium@sofa-framework.org



### PR review
#### SOFA PR review
- [#5770 [Visual] Changes trackball to remove precession](https://github.com/sofa-framework/sofa/pull/5770)
Changes not taken into account
→ wip
- [#5769 [All] Eigen: fix cmake to find Eigen 5 and fix compilation](https://github.com/sofa-framework/sofa/pull/5769)
→ ready
- [#5766 [Collision.Geometry] Rename TriangleOctreeModel to TriangleOctreeCollisionModel](https://github.com/sofa-framework/sofa/pull/5766)
Changes not taken into account
→ wip
- [#5760 [Sofa.Core] Add a castTo in fwd.h to support "const" conversion](https://github.com/sofa-framework/sofa/pull/5760)
Rebased, wait for CI
→ keep to review
- [#5757 [Sofa.GUI.Common] Fix the setting of viewer's camera as it is not working properly currently. ](https://github.com/sofa-framework/sofa/pull/5757)
→ wip
- [#5755 [SofaCUDA] Link CUDA::cublas to SofaCUDA target](https://github.com/sofa-framework/sofa/pull/5755)
→ ready
- [#5753 [Core] Search parent in whole map, not only first element](https://github.com/sofa-framework/sofa/pull/5753)
Wait for the CI then ready, short rewriting/expliciting variable names incoming
→ keep to review
- [#5752 [FileSystem] Avoid race condition when two scenes try to create config dir in same time](https://github.com/sofa-framework/sofa/pull/5752)
→ ready
- [#5749 [Sofa.Simulation] Change event propagation pruning](https://github.com/sofa-framework/sofa/pull/5749)
→ ready
- [#5748 [HyperElastic] Add a working version of Ogden's material law](https://github.com/sofa-framework/sofa/pull/5748)
PR would requires Eigen 5 to use one specific SVD solver, but another one is currently being used that does thet work. Do not wait for the Eigen PR. Changes to be taken into account
→ wip
- [#5722 [BuiltConstraintSolver] Add SVD based regularization strategy](https://github.com/sofa-framework/sofa/pull/5722)
Requested changes, small fix on unused variable. Rebase SOFA, wait for the CI
→ keep to review
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
Tests are failing
→ wip


#### SOFAPYTHON3 PR review
- [#558 add missing required plugin in test](https://github.com/sofa-framework/SofaPython3/pull/558)
→ ready
- [#557 Example of a ForceField implemented with JAX ](https://github.com/sofa-framework/SofaPython3/pull/557)
Add the scene to the ignored scenes and test it locally
→ keep to review
- [#556 Remove the implementation of getPathName as it is now in Sofa.Core.BaseData](https://github.com/sofa-framework/SofaPython3/pull/556)
Wait for checks, else ready
→ keep to review 



#### SOFAGLFW PR review
- [#243  Create a shortcut for scene axis ](https://github.com/sofa-framework/SofaGLFW/pull/243)
→ keep to review
- [#242 Use CTRL for keyboard events](https://github.com/sofa-framework/SofaGLFW/pull/242)
→ wip
- [#226 Allow the control+O to shortcut](https://github.com/sofa-framework/SofaGLFW/pull/226)
→ wip


#### REGRESSION PR review
- [#87 [Regression] Add reference for scene testing Ogden's model](https://github.com/sofa-framework/Regression/pull/87)
See SOFA PR
→ keep to review


#### CGALPLUGIN PR review
- [#39 Apply new factory registration mechanism](https://github.com/sofa-framework/CGALPlugin/pull/39)
Check all tests with PR [#5773](https://github.com/sofa-framework/sofa/pull/5773)
→ keep to review


#### REGISTRATION PR review
- [#29 Apply new factory registration mechanism](https://github.com/sofa-framework/Registration/pull/29)
Check all tests with PR [#5773](https://github.com/sofa-framework/sofa/pull/5773)
→ keep to review


#### CSPARSESOLVERS PR review
- [#6 Apply new factory registration mechanism](https://github.com/sofa-framework/CSparseSolvers/pull/6)
Check all tests with PR [#5773](https://github.com/sofa-framework/sofa/pull/5773)
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#5774 [LinearSolver] Fix applyConstraintForce broken in #5648](https://github.com/sofa-framework/sofa/pull/5774)
- [#5759 [Sofa.Core] Add getPathName in BaseData](https://github.com/sofa-framework/sofa/pull/5759)
- [#5680 [Lagrangian] Add corrected Jacobi constraint solving method](https://github.com/sofa-framework/sofa/pull/5680)
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)


#### SOFAPYTHON3 PR merged
- [#528 Fix binding after #5648](https://github.com/sofa-framework/SofaPython3/pull/528)
- [#541 Add validation for numpy array as return type in AddKToMatrix bindings](https://github.com/sofa-framework/SofaPython3/pull/541)


#### BEAMADAPTER PR merged
- [#206 [MultiAdaptiveBeamMapping] use Link instead of a string to set the controller](https://github.com/sofa-framework/BeamAdapter/pull/206)



#### SOFA.QT PR merged
- [#26 Change data field widget so that it is read-only if there is a parent.](https://github.com/sofa-framework/Sofa.Qt/pull/26)

---


# 06/11/2025

### News
- ⏲️ Less than 3 weeks left ⏲️ Register now for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
    - Read the [pre-program SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Symposium) (final program incoming)
    - Discover the [participants](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Participants)
    - Last moment to take part in the [training](https://www.sofa-framework.org/sofa-events/sofa-week-2025/#Training)
    - Vote for the next STC topics : [spreadsheet](https://docs.google.com/spreadsheets/d/1b4jpBgPjLR2zoi3KzZk5fAKkspH9v354j54nc9cqmCE/edit?gid=0#gid=0)
- Save the date of the SOFA Week 2026 : November 23-27


### Technical discussions

- Themis is working on V&V on continuum mechanics
    - Comparing SOFA and FEniCS
    - Linear small strain
        - under constant force, gravity
        - with tetrahedral and hexahedral mesh
        - define the metrics of evaluation : deformed state, 
    - One big difference between FEniCS and SOFA is that the constant forcefield is per node in SOFA and is per element in FEniCS
    - The differences between the tetra under gravity are surprising
- [#5762 [CI] Add new GitHub-based continuous integration](https://github.com/sofa-framework/sofa/pull/5762)
    - Waiting from feedback from devs on the features detailed in the description.
    - v25.12 will soon be frozen :snowflake: 
- [#5726 [Config] Prevent recursive calls to the same directory](https://github.com/sofa-framework/sofa/pull/5726/) Restart the PR
    - This PR has been reverted
- When moving to std::format : this depends on the CI compiler version. Possibly use the fmt beforehand
- Want a check on the CI for code formatting. It would be nice to have a bot that check PR once they have been accepted and make a PR on the PR suggesting formatting changes to be easily merged before. 



### PR review
#### SOFA PR review
- [#5759 [Sofa.Core] Add getPathName in BaseData](https://github.com/sofa-framework/sofa/pull/5759)
→ ready
- [#5757 [Sofa.GUI.Common] Fix the setting of viewer's camera as it is not working properly currently. ](https://github.com/sofa-framework/sofa/pull/5757)
Take comment into account then ready
→ keep to review
- [#5756 [Sofa.GL] Remove the use of optimization for Frame drawing to avoid random crash](https://github.com/sofa-framework/sofa/pull/5756)
The PR [#5718](https://github.com/sofa-framework/sofa/pull/5718) intended to fix the segfault. Nothing indicates that it doesn't solve it. Fred will make a last change to it then it'll be merged to see if that solves the issue. 
→ postponed
- [#5755 [SofaCUDA] Link CUDA::cublas to SofaCUDA target](https://github.com/sofa-framework/sofa/pull/5755)
Cublas is not activated on the CI. Paul will check on his computer before merging. 
→ keep to review
- [#5754 [Visual] VisualGrid: do not update bbox](https://github.com/sofa-framework/sofa/pull/5754)
This doesn't comply with how the API is meant to be used. If we break this for this object then the API will not make sense. So adding a boolean is preferred on our side. 
→ wip
- [#5753 [Core] Search parent in whole map, not only first element](https://github.com/sofa-framework/sofa/pull/5753)
Let's trigger all tests
→ keep to review
- [#5752 [FileSystem] Avoid race condition when two scenes try to create config dir in same time](https://github.com/sofa-framework/sofa/pull/5752)
Three unit tests are failing
→ wip
- [#5749 [Sofa.Simulation] Change event propagation pruning](https://github.com/sofa-framework/sofa/pull/5749)
Restart CI
→ keep to review
- [#5748 [HyperElastic] Add a working version of Ogden's material law](https://github.com/sofa-framework/sofa/pull/5748)
Error `error: cannot convert MatrixSym` to be investigated. Alex and Fred will have a look. Avoid using `SReal`
→ keep to review
- [#5742 [Core][Topology] Replace `PointID` and others with `sofa::Index`](https://github.com/sofa-framework/sofa/pull/5742)
→ closed
- [#5680 [Lagrangian] Add corrected Jacobi constraint solving method](https://github.com/sofa-framework/sofa/pull/5680)
→ ready
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
→ ready
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
Error might come from my wrong-merge, so restart the CI and see what happens
→ keep to review
- [#5591 [StateContainer] Deprecated visualization Data](https://github.com/sofa-framework/sofa/pull/5591)
→ wip
- [#5565 [SofaImplicitField] Add FieldToSurfaceMesh component](https://github.com/sofa-framework/sofa/pull/5565)
Error might come from my wrong-merge, so restart the CI and see what happens
→ keep to review
- [#5557 [Simulation] Introduce function to visit mappings according to the mapping graph](https://github.com/sofa-framework/sofa/pull/5557)
→ wip
- [#5513 [CMake] Add SofaMatrix.Qt to the presets](https://github.com/sofa-framework/sofa/pull/5513)
Since Qt will not be released anymore further to v25.12, this PR can be closed
→ close

#### SOFAPYTHON3 PR review
- [#556 Remove the implementation of getPathName as it is now in Sofa.Core.BaseData](https://github.com/sofa-framework/SofaPython3/pull/556)
Seems fair, just wait for the [#5759](https://github.com/sofa-framework/sofa/pull/5759)
→ keep to review
- [#555 Add Quaternion to python factory so we can create data field with thi…](https://github.com/sofa-framework/SofaPython3/pull/555)
→ ready
- [#554 Improve error message when the SetDataFromArray does not match](https://github.com/sofa-framework/SofaPython3/pull/554)
See the discussion above about libfmt
→ ready
- [#545 Add context manager behavior to Node()](https://github.com/sofa-framework/SofaPython3/pull/545)
→ ready
- [#541 Add validation for numpy array as return type in AddKToMatrix bindings](https://github.com/sofa-framework/SofaPython3/pull/541)
→ ready

#### BEAMADAPTER PR review
- [#206 [MultiAdaptiveBeamMapping] use Link instead of a string to set the controller](https://github.com/sofa-framework/BeamAdapter/pull/206)
→ ready


#### CI PR review
- [#66 Jenkins gha migration](https://github.com/sofa-framework/ci/pull/66)
Linked with [#5762](https://github.com/sofa-framework/sofa/pull/5762)
→ keep to review


#### SOFAGLFW PR review
- [#243  Create a short for scene axis ](https://github.com/sofa-framework/SofaGLFW/pull/243)
Check CTRL is press in a global if statement
→ keep to review
- [#242 Use CTRL for keyboard events](https://github.com/sofa-framework/SofaGLFW/pull/242)
Keep in mind that CTRL is used to send Events into SOFA. A solution could be to change the modifier in SOFA (possibly using SHIFT or ALT or CTRL+SHIFT). Propose to Damien
→ keep to review
- [#226 Allow the control+O to shortcut](https://github.com/sofa-framework/SofaGLFW/pull/226)
Issue on Windows. Remove nfd or the sofa_install_libraries from ImGui module.
→ keep to review


#### SOFA.QT PR review
- [#26 Change data field widget so that it is read-only if there is a parent.](https://github.com/sofa-framework/Sofa.Qt/pull/26)
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5765 [Type] MatSym: Generalize matrix multiplication functions for non-square matrices](https://github.com/sofa-framework/sofa/pull/5765)
- [#5761 [Config] Revert #5726](https://github.com/sofa-framework/sofa/pull/5761)
- [#5746 [CMake] Add SofaViscoElastic as a supported plugin](https://github.com/sofa-framework/sofa/pull/5746)
- [#5745 [CMake] Add SoftRobots.Inverse as supported plugin](https://github.com/sofa-framework/sofa/pull/5745)
- [#5743 [HyperElastic] Enable unit tests for off-diagonal elements of the elasticity tensor](https://github.com/sofa-framework/sofa/pull/5743)
- [#5736 [all] Rename pentahedron to prism](https://github.com/sofa-framework/sofa/pull/5736)
- [#5729 [Sofa.Common] Fix SceneLoaderXML invalid root filename & lineno](https://github.com/sofa-framework/sofa/pull/5729)
- [#5726 [Config] Prevent recursive calls to the same directory](https://github.com/sofa-framework/sofa/pull/5726)

#### SOFAPYTHON3 PR merged
- [#544 Add Rigid3::Coord in the PythonFactory](https://github.com/sofa-framework/SofaPython3/pull/544)
- [#543 Add support for event pruning for the events overriden in python controllers](https://github.com/sofa-framework/SofaPython3/pull/543)




#### SOFAGLFW PR merged
- [#241 Factorize component inspection code ](https://github.com/sofa-framework/SofaGLFW/pull/241)
- [#240 Display path to parent data + allow to close pop up](https://github.com/sofa-framework/SofaGLFW/pull/240)
- [#244 Restore timer begin/end](https://github.com/sofa-framework/SofaGLFW/pull/244)


---

# 30/10/2025

### News
- :rotating_light: :rotating_light: ONE month left :rotating_light: :rotating_light:  Register now for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- ⏲️ Last moment to [apply for the SOFA Awards 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/awards/)
- Next year major dates, you can already save them :floppy_disk: 
    - STC#21 mid-2026 : June 2-4
    - SOFA Week 2026 : November 23-27


### Technical discussions
- Data getValue is maked as const, but uses const cast to update if dirty !
→ Let's try to remove the constness of the method and see if it changes anything in term of compilation , user experience and performance. And if we still think that we need a const version of it, we could add a getDirtyValue that would be const and wouldn't update the value. 
- [#5751 Drift in beam deformation example with tetrahedral mesh and SurfacePressureForceField](https://github.com/sofa-framework/sofa/issues/5751)
→ The drift that you notice for your tetrahedral mesh comes from the fact that you mesh is "oriented". All tetrahedra have an edge in the following direction: ↘ diffusing errors/forces in an anisotropic way. To solve this one can use in the Hexa2TetraTopologicalMapping, the data swapping=True.
- [#5718 [GL] fix segfault when drawing Rigid3d frame](https://github.com/sofa-framework/sofa/pull/5718) 
The changes in this drawing introduced a crash in SOFA. This crash is really difficult to track and randomly appears event when a fix is found. Damien will open a PR to revert those changes to rediscuss them with the core dev and then sate on wether we fix it or just revert it. 

### PR review
#### SOFA PR review
- [#5749 [Sofa.Simulation] Change event propagation pruning](https://github.com/sofa-framework/sofa/pull/5749)
Treats object and node at the same level and will prune directly if a controller prune it without continuing. Launching scene-tests to check if it breaks anything
→ keep to review
- [#5745 [CMake] Add SoftRobots.Inverse as supported plugin](https://github.com/sofa-framework/sofa/pull/5745)
Increase value to prevent time out
→ keep to review
- [#5742 [Core][Topology] Replace `PointID` and others with `sofa::Index`](https://github.com/sofa-framework/sofa/pull/5742)
Wait for Erik's check
→ keep to review
- [#5726 [Config] Prevent recursive calls to the same directory](https://github.com/sofa-framework/sofa/pull/5726)
Restart CI
→ keep to review
- [#5722 [BuiltConstraintSolver] Add SVD based regularization strategy](https://github.com/sofa-framework/sofa/pull/5722)
Need to be cleaned + add parameters to select kernel singular values
→ wip
- [#5720 [Helper] Add Taskflow dependency to CMake build system](https://github.com/sofa-framework/sofa/pull/5720)
→ postponed
- [#5680 [Lagrangian] Add corrected Jacobi constraint solving method](https://github.com/sofa-framework/sofa/pull/5680)
→ keep to review
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
The asked unit tests hasn't been added. Let's wait for the author to come back to discuss it and wait for the unit test.
→ wip
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
→ wip
- [#5565 [SofaImplicitField] Add FieldToSurfaceMesh component](https://github.com/sofa-framework/sofa/pull/5565)
Scene test should be fixed, but CI currently running
→ keep to review

#### SOFAPYTHON3 PR review
- [#546 Add basic support for Data\<Eigen::MatrixXF\> in data](https://github.com/sofa-framework/SofaPython3/pull/546)
Compilation to fix on Windows. This might not the best way. HEre we need to hardcode it because no typeinfo is implemented for EigenMatrices. A 'Better' way to do it would be to enrich the typeinfo of SOFA by adding all meigen matrices needed tehn the binding would work without changes. 
→ wip
- [#545 Add context manager behavior to Node()](https://github.com/sofa-framework/SofaPython3/pull/545)
Detail the PR description. The use of `with` in Python is now possible and can even be overriden to enrich it
→ ready
- [#544 Add Rigid3::Coord in the PythonFactory](https://github.com/sofa-framework/SofaPython3/pull/544)
→ ready
- [#543 Add support for event pruning for the events overriden in python controllers](https://github.com/sofa-framework/SofaPython3/pull/543)
Title is self explaining
→ ready


#### BEAMADAPTER PR review
- [#206 [MultiAdaptiveBeamMapping] use Link instead of a string to set the controller](https://github.com/sofa-framework/BeamAdapter/pull/206)
Wait for review
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#5737 [Solver] Deprecate `computeResidual` method as it is unused](https://github.com/sofa-framework/sofa/pull/5737)

#### SOFAPYTHON3 PR merged
- [#550 Fix usage of MeshMatrixMass](https://github.com/sofa-framework/SofaPython3/pull/550)
- [#549 [Prefabs] cleaning to fix deformable example](https://github.com/sofa-framework/SofaPython3/pull/549)
- [#547 [Prefabs] Reorder files to match concepts](https://github.com/sofa-framework/SofaPython3/pull/547)

---

# 23/10/2025

### News
- Register for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/). It's free and open: [SW 2025 registration](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- Get your open-source contributions awarded at the SOFA Week: [apply for the SOFA Awards 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/awards/)

### Technical discussions
- [#5736 [all] Rename pentahedron to prism](https://github.com/sofa-framework/sofa/pull/5736)
This discussion is on which word we should use, prism or wedge. Let's use prism because is the word used by the simulation community. Same for pyramid.
- [#5724 CMake fails with Eigen 5.0](https://github.com/sofa-framework/sofa/issues/5724)
Let's create a FindEigen5 module then wait for CMake to distribute it. Alex will try to find it using 'NO_MODULE' option
- V&V : Quentin's work has reach a satisfactory point for research, Alex will work with him to release it properly as a static webpage. A goal will be to integrate this in the CI pipline as for the performances tests. 
- Hyperelasticity material: what about anisotropy ? SOFA currently has some pipeline for anisotropy, but is never used. Alex is in the process of implementing hyperelasticity in his plugin (ElasticityPlugin), and will implement anisotropy there. He doesn't plan to make any changes on the current SOFA code. Themis will take a look at it, so they'll work together and have a dedicated call.

### PR review
#### SOFA PR review
- [#5743 [HyperElastic] Enable unit tests for off-diagonal elements of the elasticity tensor](https://github.com/sofa-framework/sofa/pull/5743)
Adds unit tests on off diagonal element of elasticity tensor. Those tests where missing and are important. But a strange thing is done, those elements are actually multiplied by two. But some components are using it as is so we don't know is this is intentionnal or not. To be investigated. 
→ ready
- [#5742 [Core][Topology] Replace `PointID` and others with `sofa::Index`](https://github.com/sofa-framework/sofa/pull/5742)
All special ids (triangleID, edgeID and so on) are deprecated. In fact all of those IDs are sofa::Index. It was there to enable one day to specialize those types for elements. This was also usefull to make the dignature explicit on what input where expected. The use of strong type might be a good solution to even see those errors at the level of compilation code. Or a templated solution to avoid having to implement a lot of newx methods each time a new element type. Remove the deprecation layer and pospone the changes. 
→ wip
- [#5737 [Solver] Remove `computeResidual` method as it is unused](https://github.com/sofa-framework/sofa/pull/5737)
It has never been properly implemented and never used.
→ ready
- [#5736 [all] Rename pentahedron to prism](https://github.com/sofa-framework/sofa/pull/5736)
see technical dicussions
→ ready
- [#5729 [Sofa.Common] Fix SceneLoaderXML invalid root filename & lineno](https://github.com/sofa-framework/sofa/pull/5729)
Discussion on the need of a contextual menu in GLFW. It might be usefull to get linkpath of an object, expand and focus. This might be done in the future. 
→ ready
- [#5726 [Config] Prevent recursive calls to the same directory](https://github.com/sofa-framework/sofa/pull/5726)
This fix a recurcive call of the macro when using the legacy windeppack. Now the legacy one should be avoided.
→ ready
- [#5722 [BuiltConstraintSolver] Add SVD based regularization strategy](https://github.com/sofa-framework/sofa/pull/5722)
There was a suggestion to add a parameter for the filtering of the singular values. 
→ wip 
- [#5720 [Helper] Add Taskflow dependency to CMake build system](https://github.com/sofa-framework/sofa/pull/5720)
Let's wait for a PR using TaskFlow ot merge it and keep it open.
→ postponed 
- [#5680 [Lagrangian] Add corrected Jacobi constraint solving method](https://github.com/sofa-framework/sofa/pull/5680)
Wait for the CI. And wait for more reviews. The multithreaded version will be introduced in another pr using taskflow.
→ keep to review
- [#5667 [Lagrangian] Add stopping condition in NNCG](https://github.com/sofa-framework/sofa/pull/5667)
→ ready
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
`PrecomputedConstraintCorrection` needs to be checked because it was modified but not tested properly. Need to add a unit test to see if the precomputed works as intended (not built each time). The idea of using `gmock` to test how many time methods have been called. This would help building the unit test, same for precondtionners. 
→ wip
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
Need to fix tests
→ wip
- [#5565 [SofaImplicitField] Add FieldToSurfaceMesh component](https://github.com/sofa-framework/sofa/pull/5565)
Scene test is failing
→ wip
- [#5557 [Simulation] Introduce function to visit mappings according to the mapping graph](https://github.com/sofa-framework/sofa/pull/5557)
Currently, the PR is ready but we need an example of scene where using the mapping graph is relevent. And wait for Olivier test with SofaRigidBodyDynamics plugin.  
→ keep to review

#### SOFAPYTHON3 PR review
- [#542 Support more types of linear systems](https://github.com/sofa-framework/SofaPython3/pull/542)
Added support in bindings for more CRS matrix type and full matrices too. Some matrices are still missing like BTD, but they might be added in the future. Also added alternatif names for `A()`, `b()`, and `x()`. 
→ ready
- [#541 Add validation for numpy array as return type in AddKToMatrix bindings](https://github.com/sofa-framework/SofaPython3/pull/541)
Add `else` to throw error whern rteturn type of python overload is wrong.
→ ready

#### SOFA.QT PR review
- [#25 UX improvement when navigating from runSofa to scene file in case of Error/Warning. ](https://github.com/sofa-framework/Sofa.Qt/pull/25)
→ ready



### PR merged within the week
#### SOFA PR merged
- [#5744 [SolidMechanics] Replace dynamic `vector` with static `std::array`](https://github.com/sofa-framework/sofa/pull/5744)
- [#5732 [CI] Update metis version](https://github.com/sofa-framework/sofa/pull/5732)
- [#5738 [ComponentChange] GenericConstraintSolver: fix misleading message](https://github.com/sofa-framework/sofa/pull/5738)
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
- [#5727 [GitHub] Update pr-title-checker.yml](https://github.com/sofa-framework/sofa/pull/5727)

#### SOFAPYTHON3 PR merged
- [#539 Refactored Windows-specific code](https://github.com/sofa-framework/SofaPython3/pull/539)
- [#531 Apply changes from SOFA PR 5666 regarding GenericConstraintSolver](https://github.com/sofa-framework/SofaPython3/pull/531)

#### BEAMADAPTER PR merged
- [#200 Apply changes from SOFA PR 5666 regarding GenericConstraintSolver](https://github.com/sofa-framework/BeamAdapter/pull/200)
- [#205 [IRC] Reset the restPositions while fixed - make consistent StartPosition](https://github.com/sofa-framework/BeamAdapter/pull/205)



#### SOFAGLFW PR merged
- [#238 [ImGui] Enable inspection of node](https://github.com/sofa-framework/SofaGLFW/pull/238)

#### REGRESSION PR merged
- [#86 Improve python script launching the regression tests](https://github.com/sofa-framework/Regression/pull/86)

#### SOFA.QT PR merged
- [#21 Add data inspector](https://github.com/sofa-framework/Sofa.Qt/pull/21)

#### SOFA.METIS PR merged
- [#16 Try using a newer METIS version](https://github.com/sofa-framework/Sofa.Metis/pull/16)

---

# 16/10/2025

### News
- Register for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/). It's free and open: [SW 2025 registration](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- Get your open-source contributions awarded at the SOFA Week: [apply for the SOFA Awards 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/awards/)
- ANR proposal deadline just passed, several projects submitted


### Technical discussions
- VTK loader project started by Alex: [SOFA.VTK](https://github.com/SofaDefrost/SOFA.VTK). Several file formats are supported (vtk, stl, obj etc.), adding other formats including higher order meshes has been made easy. To be tested now!
    - Should be added on the CI
    - Could be distributed in the release
    - Compilation on GitHub is an issue due to the VTK dependency, but Conda/Pixi should ease this. VTK would be shipped along with the plugin
    - Alternative MeshIO but Python only. An example should be written
- Creation of examples of GaussianSplatting (see the ongoing work, [demonstration video](https://youtu.be/nG1IyQjEUgU)). A demonstration could be done using the RigidBodyDynamics plugin
- [#5713 Issue with SofaPython3](https://github.com/sofa-framework/sofa/issues/5713)


### PR review
#### SOFA PR review
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
→ ready
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
Not yet finished, all the tests pass including the regression due to the WarpConditioner. Possibly not enough tests on Preconditioners (frequency of precomputation), PrecomputedWarpConditioner does not seem to work. It would be nice that @courtecuisse tests it
→ keep to review
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
Linking error (missing header)
→ wip
- [#5565 [SofaImplicitFIeld] Add FieldToSurfaceMesh component](https://github.com/sofa-framework/sofa/pull/5565)
Some changes done seem to be out of scope, else OK.
→ keep to review
- [#5557 [Simulation] Introduce function to visit mappings according to the mapping graph](https://github.com/sofa-framework/sofa/pull/5557)
Following the recent discussions, Alex continued this work, he's still looking for examples where it could help (example identified at IT3D). Visitors are still used as usual, but when a visitor calls a mapping the visitor is not in charge of the propagation.
Mapping graph is not built (quadratic order search in the graph). Simple and short-term to manage the mapping graph.
  - Detection of graph changes could be done but out-of-PR-scope 
  - RigidBodyDynamics plugin might be directly affected by this work (to be tested by @olivier-roussel )
  - Linked with TaskFlow
  - Keep track of changes within this visitor forest
  - Simple conflict
→ keep to review



#### SOFAPYTHON3 PR review
- [#539 Refactored Windows-specific code](https://github.com/sofa-framework/SofaPython3/pull/539)
File triggered when importing SOFA.
→ ready

#### BEAMADAPTER PR review
- [#205 [IRC] Reset the restPositions while fixed - make consistent StartPosition](https://github.com/sofa-framework/BeamAdapter/pull/205)
Checking the regression raised the fact that the error on DoFs was significant. This has beem fixed along with a deeper bug on the definition of the initial orientation. Data `startPoint` is only used for the position, the orientation is given by the topology used. Now only the `startPoint` data matters and the PR is more breaking. 
→ ready

#### SOFAGLFW PR review
- [#238 [ImGui] Enable inspection of node](https://github.com/sofa-framework/SofaGLFW/pull/238)
→ ready

#### REGRESSION PR review
- [#86 Improve python script launching the regression tests](https://github.com/sofa-framework/Regression/pull/86)
→ ready

#### SOFA.QT PR review
- [#25 UX improvement when navigating from runSofa to scene file in case of Error/Warning. ](https://github.com/sofa-framework/Sofa.Qt/pull/25)
In tooltip, all the messages (possibly huge) will be displayed. Better if these features were implemented in SofaGLFW. Reminder: the Qt plugin might be just removed from the SOFA distribution packages after the v25.12
→ keep to review
- [#21 Add data inspector](https://github.com/sofa-framework/Sofa.Qt/pull/21)
→ ready




### PR merged within the week
#### SOFA PR merged
- [#5735 [Defaulttype] RigidDeriv: fix out-of-bounds access in ctor with Vec6](https://github.com/sofa-framework/sofa/pull/5735)
- [#5731 [examples] Satisfy checkAlreadyContains in a few scenes](https://github.com/sofa-framework/sofa/pull/5731)
- [#5725 [Lagrangian.Correction] remove debug statement inside loop to improve performances](https://github.com/sofa-framework/sofa/pull/5725)
- [#5730 [Core] Improve TopologicalMapping error messages ](https://github.com/sofa-framework/sofa/pull/5730)
- [#5717 [GitHub] Update label name and rest API in Action pr-label-checker](https://github.com/sofa-framework/sofa/pull/5717)
- [#5692 [Framework] Remove shadow warnings](https://github.com/sofa-framework/sofa/pull/5692)
- [#5676 [Type] BoundingBox: Phase out TBoundingBox\<Real\>](https://github.com/sofa-framework/sofa/pull/5676)
- [#5654 [Sofa.Simulation] minor modernization of Colors](https://github.com/sofa-framework/sofa/pull/5654)
- [#5670 [Sofa.Simulation.Graph] Remove DAGNode related test files ](https://github.com/sofa-framework/sofa/pull/5670)
- [#5719 [Sofa.Core] In BaseViewer, the condition to Hide/Show should work for both rigid and position](https://github.com/sofa-framework/sofa/pull/5719)





#### SOFAGLFW PR merged
- [#239 [Profiling] use dedicated macro for timers](https://github.com/sofa-framework/SofaGLFW/pull/239)
- [#237 [ImGUI] Change selection display layout](https://github.com/sofa-framework/SofaGLFW/pull/237)



---
# 09/10/2025

### News
- Register for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/). It's free and open: [sofa-week-2025/registration](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- As for every year, we organize the SOFA Awards during the next SOFA Week, where contributions to the project are rewarded with cash prizes! **Don't hesitate [to apply!!](https://www.sofa-framework.org/sofa-events/sofa-week-2025/awards/)**


### Technical discussions
- Covering recent issues:
    - [#5721 Problem with MacOS installation](https://github.com/sofa-framework/sofa/issues/5721)
    - [#5714 MeshRefinement plugin is not found](https://github.com/sofa-framework/sofa/issues/5714)
    - [#5713 SofaPython3](https://github.com/sofa-framework/sofa/issues/5713)
    - [#5705 Evaluation computational cost of a simulation](https://github.com/sofa-framework/sofa/issues/5705)
- Discussion with Thibault Tricard
    - plan a discussion at SOFA Week
    - information regarding OpenGL
- Feedback from Journées Thématiques HPC
    - frugality mostly for HPC, not exactly the topic of SOFA
    - scientific computation with a presentation of TaskFlow
    - restarted from scratch with TaskFlow (ongoing work), this will be soon discussed with core-devs
    - another interesting talk about multithreading focused on FEM, possibly use Loic's library, SIMD, GPU Python computing, Guix
- Work on delegate pattern: try creating a branch gathering all diffs to check for the tests and make sure verything is compatible then start merging them. 
- Issue noticed regarding the scene graph for mapping: graph mappings could solve a problem that cannot currently be solved with node graphs



### PR review
#### SOFA PR review
- [#5722 [BuiltConstraintSolver] Add svd based regularization strategy](https://github.com/sofa-framework/sofa/pull/5722)
Introducing a new way to differ constraints that should be regularized from others. A new boolean data is now available to activate it
→ keep to review
- [#5719 [Sofa.Core] In BaseViewer, the condition to Hide/Show should work for both rigid and position.](https://github.com/sofa-framework/sofa/pull/5719)
→ ready
- [#5718 [GL] fix segfault when drawing Rigid3d frame](https://github.com/sofa-framework/sofa/pull/5718)
Instead, use the iterator provided by find or updated by emplace. Include the hash function.
→ wip
- [#5717 [GitHub] Update label name and rest API in Action pr-label-checker](https://github.com/sofa-framework/sofa/pull/5717)
→ ready
- [#5698 [SofaMatrix] Allow newer metis versions](https://github.com/sofa-framework/sofa/pull/5698)
Open a PR with a metis-based regression and see what it gives this PR suite.
→ keep to review
- [#5670 [Sofa.Simulation.Graph] Remove DAGNode related test files ](https://github.com/sofa-framework/sofa/pull/5670)
→ ready
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
SofaPython3 has no SceneCheck but Alex is working on this. In Python, the author can do whatever he/she wants.
A scene check has been added but it polutes the PR quite a lot. A simple ComponentChange (Removed) will be added warning the user with the options to copy-paste
→ keep to review
- [#5654 [Sofa.Simulation] minor modernization of Colors](https://github.com/sofa-framework/sofa/pull/5654)
→ ready
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
Run CI with all tests, then ready
→ keep to review
- [#5565 [SofaImplicitFIeld] Add FieldToSurfaceMesh component](https://github.com/sofa-framework/sofa/pull/5565)
Take the time to review the full PR. 
→ keep to review


#### BEAMADAPTER PR review
- [#205 [IRC] Reset the restPositions while fixed](https://github.com/sofa-framework/BeamAdapter/pull/205)
Let's wait for the regeneration of the regressions
→ keep to review




### PR merged within the week
#### SOFA PR merged
- [#5639 [Sofa.Component.Setting] Add data fields to control the rendering parameters for selections](https://github.com/sofa-framework/sofa/pull/5639)
- [#5715 [BaseViewer] Add configuration save/load for selection](https://github.com/sofa-framework/sofa/pull/5715)
- [#5710 [BaseViewer] Change drawing default value and add a way to deactivate drawing](https://github.com/sofa-framework/sofa/pull/5710)


#### SOFAGLFW PR merged
- [#236 [ImGUI] Add menu to modify selection drawing settings](https://github.com/sofa-framework/SofaGLFW/pull/236)
- [#235 Fix recent CMake changes for external dependencies compat](https://github.com/sofa-framework/SofaGLFW/pull/235)


#### SOFA.QT PR merged
- [#24 Improve UX on the draw selection settings](https://github.com/sofa-framework/Sofa.Qt/pull/24)
- [#19 Refactor RadioDataWidget ](https://github.com/sofa-framework/Sofa.Qt/pull/19)

---

# 02/10/2025

### News
- Register for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/). It's free and open: [sofa-week-2025/registration](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- As for every year, we organize the SOFA Awards during the newt SOFA Week, where contributions to the project are rewarded with cash prizes! **Don't hesitate [to apply!!](https://www.sofa-framework.org/sofa-events/sofa-week-2025/awards/)**
- Next week Alex will be part of the Inria-engineer HPC meeting


### Technical discussions
- Parallel computing with OpenMP: `#pragma omp parallel for` (tetras for loop in FEM)
    - different from SOFA Multithreading approach relying on the thread-pull
    - std execution policy `parallel` which becomes implementation dependent
    - might not be efficient if using a different threading strategy than the one currently being used in SOFA. If both coexist in the same execution, they will fight over ressources. 
- Work at Willow ongoing on coupling Eigen and [FAER](https://faer.veganb.tw/) (linear algebra library) to benefit from Rust implementation, willing to collaborate (Sarah Quinones)
- [Eigen 5](https://gitlab.com/libeigen/eigen/-/releases/5.0.0) might be released this week


### PR review
#### SOFA PR review
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
Preconditioner implementation was refactored. Before up the preconditioner when and how to assemble the matrix. A LinearSystem is now required. Some changes have been done in WarpPreconditioner but regression tests are failing. Questioning the interest of the WarpPreconditioner (in term of performances): not enough tests, validation on this component.
→ wip
- [#5715 [BaseViewer] Add configuration save/load for selection](https://github.com/sofa-framework/sofa/pull/5715)
→ ready
- [#5710 [BaseViewer] Change drawing default value and add a way to deactivate drawing](https://github.com/sofa-framework/sofa/pull/5710)
Cleaning on the BaseViewer so that when drawing a selection, only the BBox is drawn and not all data. Fix wrong data used too.
UX issue due to simple/double click, this should be cleaned later
→ ready
- [#5703 [CI] Update metis version](https://github.com/sofa-framework/sofa/pull/5703)
See #5698 then ready
→ keep to review
- [#5698 [SofaMatrix] Allow newer metis versions](https://github.com/sofa-framework/sofa/pull/5698)
Conda forge is requesting this. In this context, it has been noticed that that the `ci-depends-on` does not work. This must be fixed in the upcoming CI pipeline. Still pretty strange that a permutation changes the result of the resolution.
Open a PR with a metis-based regression and see what it gives this PR suite.
Later we should considered [scotch](https://gitlab.inria.fr/scotch/scotch) instead of metis. Themis will consider coupling scotch and Alex will report on next-week discussions in Bordeaux
→ keep to review
- [#5692 [Framework] Remove shadow warnings](https://github.com/sofa-framework/sofa/pull/5692)
Shadow warnings could be activated sometimes on the CI, this PR fixes them in the SOFA codebase. Some classes (.cpp) were more tricky.
→ ready
- [#5676 [Type] BoundingBox: Phase out TBoundingBox\<Real\>](https://github.com/sofa-framework/sofa/pull/5676)
→ ready
- [#5670 [Sofa.Simulation.Graph] Remove DAGNode related test files ](https://github.com/sofa-framework/sofa/pull/5670)
GTest fails this must be investigated
→ wip
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
Forgotten message to notice users about the method they are using and a suggestion to copy-paste. Question on if the LCPConstraintSolver could follow the same refactoring. It might be tricky because it is optimized and doesn't use the same data structure. It can be thought of in a future PR. 
→ keep to review
- [#5654 [Sofa.Simulation] minor modernization of Colors](https://github.com/sofa-framework/sofa/pull/5654)
All exported symbols have to be considered (`SOFA_SIMULATION_CORE_API`)
→ wip

#### SOFAPYTHON3 PR review
- [#538 Use SOFA_ROOT naming convention everywhere in the docs](https://github.com/sofa-framework/SofaPython3/pull/538)
Paul will take over to make the modifs
→ wip



#### BEAMADAPTER PR review
- [#205 [IRC] Reset the restPositions while fixed](https://github.com/sofa-framework/BeamAdapter/pull/205)
Just need the regeneration of the regression
→ keep to review


#### SOFAGLFW PR review
- [#236 [ImGUI] Add menu to modify selection drawing settings](https://github.com/sofa-framework/SofaGLFW/pull/236)
Add a screenshot, can be reviewed on the code itself but it requires the associated SOFA PR
→ to review
- [#235 Fix recent CMake changes for external dependencies compat](https://github.com/sofa-framework/SofaGLFW/pull/235)
→ ready


#### SOFA.QT PR review
- [#24 Improve UX on the draw selection settings](https://github.com/sofa-framework/Sofa.Qt/pull/24)
→ ready
- [#19 Refactor RadioDataWidget ](https://github.com/sofa-framework/Sofa.Qt/pull/19)
→ ready





### PR merged within the week
#### SOFA PR merged
- [#5708  [Examples] Fix RayTraceCollision scene](https://github.com/sofa-framework/sofa/pull/5708)
- [#5677 [all] Fix out-of-bounds warnings](https://github.com/sofa-framework/sofa/pull/5677)
- [#5675 [Type] Vec: Phase out ctor/assignment from pointers and Vec of different sizes/types](https://github.com/sofa-framework/sofa/pull/5675)
- [#5689 [GL] DrawToolGL: faster rendering for Frame](https://github.com/sofa-framework/sofa/pull/5689)


#### BEAMADAPTER PR merged
- [#204 MultiAdaptiveBeamMapping: Fix collision sampling](https://github.com/sofa-framework/BeamAdapter/pull/204)
- [#203 MultiAdaptiveBeamMapping: Better collision model topology (and fix 3instruments_collis.scn)](https://github.com/sofa-framework/BeamAdapter/pull/203)



#### SOFAGLFW PR merged
- [#233 [ImGUI] Fix crash on exit](https://github.com/sofa-framework/SofaGLFW/pull/233)


---

# 25/09/2025

### News
- Register for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/). It's free and open: [sofa-week-2025/registration](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- :information_source: New schedule of the SOFA dev meeting: Thursday 9:30-11:00 pm


### Lucas' work on the Shell plugin
- Shell plugin :Merge both the DEFROST gitlab version and the GitHub public one
    - The interest is to take all the scenes presents on the gitlab. They needed an update to be able to be run on the current SOFA version (89)
    - Want to add unit/regression/performance tests in the future
- BandSolver plugin
    - Used in the context of Vine Robot simulation
    - inspired from the LAPACK library
    - storing done following the diagonal
    - Based on LU decomposition
    - Unit tests implemented
    - Solver looks still much slower than existing ones


### PR review
#### SOFA PR review
- [#5689 [GL] DrawToolGL: faster rendering for Frame](https://github.com/sofa-framework/sofa/pull/5689)
LGTM
→ ready
- [#5680 [Lagrangian] Add corrected Jacobi constraint solving method](https://github.com/sofa-framework/sofa/pull/5680)
First implementation of the corrected Jacobi. This is ready as is but only monothreaded. A multithreaded version will come later. Wait for #5666 then ready.
→ keep to review
- [#5677 [all] Fix out-of-bounds warnings](https://github.com/sofa-framework/sofa/pull/5677)
Wait for [#5675](https://github.com/sofa-framework/sofa/pull/5675) then ready
→ keep to review
- [#5676 [Type] BoundingBox: Phase out TBoundingBox\<Real\>](https://github.com/sofa-framework/sofa/pull/5676)
Still needs a review
→ keep to review
- [#5675 [Type] Vec: Phase out ctor/assignment from pointers and Vec of different sizes/types](https://github.com/sofa-framework/sofa/pull/5675)
Still needs a review
→ keep to review
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
Comment where made on the fact that the API is not explicit on the imput and output of the "doXXX" methods. We agreed that we need to find a better interface but for the time being we can pass the constraint_problem as input. A future PR will rework the constraintPRoblem to make naming more understandable (like unknown, right hand side and so on...). Fred comment goes in the same way.
→ keep to review
- [#5591 [StateContainer] Deprecated visualization Data](https://github.com/sofa-framework/sofa/pull/5591)
Scene tests are still failing
→ wip


#### SOFAPYTHON3 PR review
- [#538 Use SOFA_ROOT naming convention everywhere in the docs](https://github.com/sofa-framework/SofaPython3/pull/538)
Take the review into account
→ keep to review
- [#534 Update timer example introducing the Newton Raphson](https://github.com/sofa-framework/SofaPython3/pull/534)
This is meant to solve a warning that appears during the lifecycle
→ wip

#### BEAMADAPTER PR review
- [#205 [IRC] Reset the restPositions while fixed](https://github.com/sofa-framework/BeamAdapter/pull/205)
Add a comment explaining the reason of this fix. The ForceField uses the interpolation object to compute transformation that doesn't use the rest shape.
→ keep to review
- [#204 MultiAdaptiveBeamMapping: Fix collision sampling](https://github.com/sofa-framework/BeamAdapter/pull/204)
Wait for 203 to be merged then regenerate the references then ready 
→ keep to review
- [#203 MultiAdaptiveBeamMapping: Better collision model topology (and fix 3instruments_collis.scn)](https://github.com/sofa-framework/BeamAdapter/pull/203)
→ ready







### PR merged within the week
#### SOFA PR merged
- [#5700 [Examples] Fix MultiStepAnimationLoop scene](https://github.com/sofa-framework/sofa/pull/5700)
- [#5650 [all] Matrix: replace all calls to [i][j] with a single call (i,j)](https://github.com/sofa-framework/sofa/pull/5650)
- [#5699 [GUI.Common] Fix crash when selecting a MechanicalObject\<Rigid\>](https://github.com/sofa-framework/sofa/pull/5699)

#### SOFAPYTHON3 PR merged
- [#535 Update Installation.rst](https://github.com/sofa-framework/SofaPython3/pull/535)

#### BEAMADAPTER PR merged
- [#202 MultiAdaptiveBeamMapping: Add the SubMapping(s) in the slave list](https://github.com/sofa-framework/BeamAdapter/pull/202)

#### DOC PR merged
- [#201 Generate doc for image](https://github.com/sofa-framework/doc/pull/201)
- [#200 Generate doc for ModelOrderReduction](https://github.com/sofa-framework/doc/pull/200)
- [#199 Generate doc for BeamAdapter](https://github.com/sofa-framework/doc/pull/199)


#### SOFAGLFW PR merged
- [#234 [All] Remove usage of DAGNode](https://github.com/sofa-framework/SofaGLFW/pull/234)
- [#231 [All] Use BaseViewer members (root, scenefilename, camera)](https://github.com/sofa-framework/SofaGLFW/pull/231)


---

# 18/09/2025

### News
- Register for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/). It's free and open: [sofa-week-2025/registration](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- Presentation of Lucas' work on the Shell plugin 25th of September
- :information_source: New schedule of the SOFA dev meeting: Thursday 9:30-11:00 pm, starting next week Thu 18th of September
- Meeting of Inria engineers in robotics took place, interesting presentations


### Technical discussions

- GitHub : Your total cache usage exceeds upcoming caching limits
- CGAL plugin : to remove from supported plugins
    - what about keeping it in the binary release ?
        - No the idea is to completely sotp building it on the main CI
    - it could bestil built in its own CI and released independently
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
    - Alex has got WIP code for direct solving of constraint that'll gain from this refactoring
- Crashes on the GUI from the newly intoduced mechanism of showing the bbox when object is cclicked on the graph. Need to investigate the changes in SOFA that does the draw. 



### PR review
#### SOFA PR review
- [#5676 [Type] BoundingBox: Phase out TBoundingBox\<Real\>](https://github.com/sofa-framework/sofa/pull/5676)
Wait for alex review. Then ready.
→ keep to review
- [#5675 [Type] Vec: Phase out ctor/assignment from pointers and Vec of different sizes/types](https://github.com/sofa-framework/sofa/pull/5675)
Wait for alex review. Then ready.
→ keep to review
- [#5667 [Lagrangian] Add stopping condition in NNCG](https://github.com/sofa-framework/sofa/pull/5667)
Add a stopping criterion as expressed in the paper. Wait for 5666 then ready
→ keep to review
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
Take reviews into account
→ wip
- [#5650 [all] Matrix: replace all calls to [i][j] with a single call (i,j)](https://github.com/sofa-framework/sofa/pull/5650)
REgarding Damien' comment, the best syntax would be the one coming from C++23, so let's wait for it to be supported. 
ON next step, being compatible with Eigen, this is nice but impossible ot make it enter inside SOFA becaus e alot of current feature will not work anymore.  
→ ready
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
New update will come soon but the PR is looking good right now. It separates properly the building of the system and the solving. 
→ wip
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
PR is not building and is again outdated with master
→ wip
- [#5591 [StateContainer] Deprecated visualization Data](https://github.com/sofa-framework/sofa/pull/5591)
Need to fix scene tests
→ wip
- [#5557 [Simulation] Introduce function to visit mappings according to the mapping graph](https://github.com/sofa-framework/sofa/pull/5557)
This is a ongoing work that need to be done. 
→ remove to-review tag
- [#5513 [CMake] Add SofaMatrix.Qt to the presets](https://github.com/sofa-framework/sofa/pull/5513)
Ci is not building
→ wip
- [#4991 [Collision] ADD optional viscous friction at sliding  contact points](https://github.com/sofa-framework/sofa/pull/4991)
→ wip

#### SOFAPYTHON3 PR review
- [#538 Use SOFA_ROOT naming convention everywhere in the docs](https://github.com/sofa-framework/SofaPython3/pull/538)
Take diff to account then ready
→ keep to review
- [#535 Update Installation.rst](https://github.com/sofa-framework/SofaPython3/pull/535)
→ ready
- [#534 Update timer example introducing the Newton Raphson](https://github.com/sofa-framework/SofaPython3/pull/534)
Doesn't fix the scene test. Need to investigate more
→ wip

#### BEAMADAPTER PR review
- [#204 MultiAdaptiveBeamMapping: Fix collision sampling](https://github.com/sofa-framework/BeamAdapter/pull/204)
Need to regenerate the regression sample then ready
→ keep to review
- [#203 MultiAdaptiveBeamMapping: Better collision model topology (and fix 3instruments_collis.scn)](https://github.com/sofa-framework/BeamAdapter/pull/203)
Need to regenerate the regression sample then ready
→ keep to review
- [#202 MultiAdaptiveBeamMapping: Add the SubMapping(s) in the slave list](https://github.com/sofa-framework/BeamAdapter/pull/202)
→ ready


#### DOC PR review
- [#201 Generate doc for image](https://github.com/sofa-framework/doc/pull/201)
Need to wait for the previous one to have a green CI.
→ ready
- [#200 Generate doc for ModelOrderReduction](https://github.com/sofa-framework/doc/pull/200)
Need to wait for the previous one to have a green CI.
→ ready
- [#199 Generate doc for BeamAdapter](https://github.com/sofa-framework/doc/pull/199)
Need to merge them to confirm that it doesn't crash on the ci. We also need to make sure we have all supported plugins activated.
→ ready


#### SOFAGLFW PR review
- [#234 [All] Remove usage of DAGNode](https://github.com/sofa-framework/SofaGLFW/pull/234)
→ ready


#### SOFA.QT PR review
- [#24 Improve UX on the draw selection settings](https://github.com/sofa-framework/Sofa.Qt/pull/24)
Needs to be tested then ready
→ keep to review




### PR merged within the week
#### SOFA PR merged
- [#5655 [SofaImplicitField] Add getHessian and getGradient to the python binding](https://github.com/sofa-framework/sofa/pull/5655)

#### SOFAPYTHON3 PR merged
- [#532 Add binding for Controller::draw() and drawTools()](https://github.com/sofa-framework/SofaPython3/pull/532)


---
# 10/09/2025

### News
- Register for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/). It's free and open: [sofa-week-2025/registration](https://www.sofa-framework.org/sofa-events/sofa-week-2025/registration)
- Presentation of Lucas' work on the Shell plugin 25th of September
- :information_source: New schedule of the SOFA dev meeting: Thursday 9:30-11:00 pm, starting next week Thu 18th of September.


### Technical discussions
- Fred is working on collision pipeline, and he suggests some refactoring required in the implementation of a new pipeline. A dedicated discussion should be organized with Paul


### PR review
#### SOFA PR review
- [#5689 [GL] DrawToolGL: faster rendering for Frame](https://github.com/sofa-framework/sofa/pull/5689)
Old gl method was very slow, this PR enhance the speed of drawing frames using CPU based buffers. Restore BeamFEMForceField files
→ ready
- [#5677 [All] Fix out-of-bounds warnings](https://github.com/sofa-framework/sofa/pull/5677)
Wait for #5675
→ ready
- [#5676 [Type] BoundingBox: Phase out TBoundingBox\<Real\>](https://github.com/sofa-framework/sofa/pull/5676)
→ wip
- [#5675 [Type] Vec: Phase out ctor/assignment from pointers and Vec of different sizes/types](https://github.com/sofa-framework/sofa/pull/5675)
Need to be carefully reviewed.
→ keep to review
- [#5670 [Sofa.Simulation.Graph] Remove dagnode related test files ](https://github.com/sofa-framework/sofa/pull/5670)
Rebase, solve conflicts and then fix tests are failing.
→ wip
- [#5654 [Sofa.Simulation] minor modernization of Colors](https://github.com/sofa-framework/sofa/pull/5654)
Not compiling (linking) on Windows. Need to fix it
→ wip
- [#5650 [All] Matrix: replace all calls to [i][j] with a single call (i,j)](https://github.com/sofa-framework/sofa/pull/5650)
Wait for one more review then ready
→ keep to review
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
Nice refactoring moving method from linear solver to linear system.
→ keep to review
- [#5626 [CMake] Add SofaViscoElastic as a supported plugin](https://github.com/sofa-framework/sofa/pull/5626)
→ postponed
- [#5625 [CMake] Add SoftRobots.Inverse as supported plugin](https://github.com/sofa-framework/sofa/pull/5625)
→ wip
- [#5610 [Sofa.Simulation.Graph] Remove DAGSimulation and DAGNode](https://github.com/sofa-framework/sofa/pull/5610)
Wait for an update of the branch and for the CI. 
→ keep to review

#### SOFAPYTHON3 PR review
- [#532 Add binding for Controller::draw() and drawTools()](https://github.com/sofa-framework/SofaPython3/pull/532)
→ ready
- [#516 Propagate the removal of DAGNode and DAGSimulation](https://github.com/sofa-framework/SofaPython3/pull/516)
→ ready


#### SOFAGLFW PR review
- [#233 [ImGUI] Fix crash on exit](https://github.com/sofa-framework/SofaGLFW/pull/233)
Fixes crash on exit.
→ ready
- [#232 [CI] Re-enable plugins compilation](https://github.com/sofa-framework/SofaGLFW/pull/232)
→ ready
- [#231 [All] Use BaseViewer members (root, scenefilename, camera)](https://github.com/sofa-framework/SofaGLFW/pull/231)
This PR fixes a crash probably introduced by the changes done on BaseViewer to draw selected object. Now we still have a problem of light in the scene that needs to be investigated. Wait for 232.
→ ready


#### SOFA.QT PR review
- [#24 Improve UX on the draw selection settings.](https://github.com/sofa-framework/Sofa.Qt/pull/24)
Slight more insight needed to understand the changes, else PR would be mergeable. The scene graph was broken in Qt. Load/store mechanism to save visualization would be nice in ImGui
→ to review





### PR merged within the week
#### SOFA PR merged
- [#5686 [SofaCUDA] adding support for CUDA 13.0: remove deprecated API usage](https://github.com/sofa-framework/sofa/pull/5686)
- [#5687 [Sofa.Gui.Common] Fix invalid rendering of Node when selected.](https://github.com/sofa-framework/sofa/pull/5687)
- [#5566 [Sofa.Core] Merge DAGNode in Node](https://github.com/sofa-framework/sofa/pull/5566)
- [#5678 [Core] ObjectFactory: fix warning about string concatenation](https://github.com/sofa-framework/sofa/pull/5678)
- [#5635 [Type] Vec: update equality methods](https://github.com/sofa-framework/sofa/pull/5635)
- [#5630 [Mapping.Linear] BarycentricMappingTopologyContainerMapper: Various cleanups](https://github.com/sofa-framework/sofa/pull/5630)
- [#5628 [Mapping.Linear] BarycentricMappingTopologyContainerMapper: use array for barycentric coefficients](https://github.com/sofa-framework/sofa/pull/5628)
- [#5683 [CImgPlugin] Fix configuration when cmake is reloaded without the fetched dir](https://github.com/sofa-framework/sofa/pull/5683)
- [#5653 [Plugins] Remove SofaAssimp from sources and pluginize it](https://github.com/sofa-framework/sofa/pull/5653)
- [#5660 [all] Fix warnings](https://github.com/sofa-framework/sofa/pull/5660)

#### SOFAPYTHON3 PR merged
- [#529 Add RPyC server/client API](https://github.com/sofa-framework/SofaPython3/pull/529)

#### BEAMADAPTER PR merged
- [#201 [Constraint] remove deprecated usage of Constraint and replace with LagrangianConstraint](https://github.com/sofa-framework/BeamAdapter/pull/201)

#### DOC PR merged
- [#204 Change the default behavior regarding SOFA PR 5550](https://github.com/sofa-framework/doc/pull/204)
- [#206 Update information about windeppack related to #5614](https://github.com/sofa-framework/doc/pull/206)

#### CI PR merged
- [#75 Add rpyc dependency](https://github.com/sofa-framework/ci/pull/75)

#### SOFAGLFW PR merged
- [#229 [All] Fix fetching dependencies when out-of-tree](https://github.com/sofa-framework/SofaGLFW/pull/229)
- [#230 [All] Remove ON default value for projects](https://github.com/sofa-framework/SofaGLFW/pull/230)


#### SOFA.QT PR merged
- [#20 Fix color/styling problems](https://github.com/sofa-framework/Sofa.Qt/pull/20)
- [#22 [CI] Fix cmake for packaging with Pixi](https://github.com/sofa-framework/Sofa.Qt/pull/22)

---

# 03/09/2025

### News
- Get ready for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/): emailing incoming!


### Technical discussions
- CI issue due to Qt (early merge of [PR #18](https://github.com/sofa-framework/Sofa.Qt/pull/18)) solved by Fred, thanks!
- CI issue regarding [FindCImg.cmake](https://ci.inria.fr/sofa-ci-dev/job/sofa-framework/job/master/CI_CONFIG=ubuntu_clang,CI_PLUGINS=options,CI_TYPE=release/6063/console): 

```bash
CMake Error at /builds/workspace/sofa-framework/master/ubuntu_clang_options_release/build/lib/cmake/FindCImg.cmake:61 (file):
  file failed to open for reading (No such file or directory):
```
-  [#5675 [Type] Vec: Phase out ctor/assignment from pointers and Vec of different sizes/types](https://github.com/sofa-framework/sofa/pull/5675)
In the code base (mainly in draw methods) a lot of implicit conversion where done between vectors of different sizes. This is not something that we want, because it is super error prone. Now constructors doing implicit conversions are deprecated and will be removed in the future. This pr adds a lot of safety to the code and avoid potential crashes. 

### PR review
#### SOFA PR review
- [#5678 [Core] ObjectFactory: fix warning about string concatenation](https://github.com/sofa-framework/sofa/pull/5678)
→ ready
- [#5677 [All] Fix out-of-bounds warnings](https://github.com/sofa-framework/sofa/pull/5677)
Continuation of 5675 also removing out of bound warning warning.
→ keep to review
- [#5676 [Type] BoundingBox: Phase out TBoundingBox\<Real\>](https://github.com/sofa-framework/sofa/pull/5676)
This is on the same subject as 5675, but on BoundingBox. 
→ keep to review
- [#5675 [Type] Vec: Phase out ctor/assignment from pointers and Vec of different sizes/types](https://github.com/sofa-framework/sofa/pull/5675)
See technical discussion. This needs a big review.
→ keep to review
- [#5663 [ODESolver] Lifecycle v25.12 : disable deprecated data](https://github.com/sofa-framework/sofa/pull/5663)
Need to fix scenes before merging.
→ wip 
- [#5655 [SofaImplicitField] Add getHessian and getGradient to the python binding.](https://github.com/sofa-framework/sofa/pull/5655)
Relaunch the ci then ready.
→ Keep to review
- [#5654 [Sofa.Simulation] minor modernization of Colors](https://github.com/sofa-framework/sofa/pull/5654)
Adds a way to enrich the default colors of the helper from outside (plugins). Needs unit test then ready.
→ wip
- [#5653 [Plugins] Remove SofaAssimp from sources and pluginize it](https://github.com/sofa-framework/sofa/pull/5653)
→ ready
- [#5650 [All] Matrix: replace all calls to [i][j] with a single call (i,j)](https://github.com/sofa-framework/sofa/pull/5650)
This comes from tests done on matrices. Instead of using vec of vec, using a big vector was way faster to use for simple operations as teranspose and so on. Also if we ever want to use Eigen matrices, the squared brackets syntax is not usable. But this is just one step towards it. It removes the `[][]` mechanism to access information to use a one call instead. This might even simplify the api of CRS matrices. A comment was made on using `()` for vectors on the whole API too. Maybe using curly brackets instead to differenciate from function call would be a good idea. 
→ keep to review
- [#5648 [LinearSolver] Untangle linear solver and linear system](https://github.com/sofa-framework/sofa/pull/5648)
Put to review not so long ago. We need to review it. 
→ keep to review
- [#5635 [Type] Vec: update equality methods](https://github.com/sofa-framework/sofa/pull/5635)
Let's make a PR changing the equality threashold using the std::numeric_limits to see if it breaks anything on the whole code base --> add an issue for STC. 
→ ready
- [#5630 [Mapping.Linear] BarycentricMappingTopologyContainerMapper: Various cleanups](https://github.com/sofa-framework/sofa/pull/5630)
→ ready
- [#5628 [Mapping.Linear] BarycentricMappingTopologyContainerMapper: use array for barycentric coefficients](https://github.com/sofa-framework/sofa/pull/5628)
Relaunch the ci for windows then ready.
→ keep to review
- [#5566 [Sofa.Core] Merge DAGNode in Node](https://github.com/sofa-framework/sofa/pull/5566)
Need a rebase + a relaunch of the CI. Wait for the CI then ready
→ keep to review
- [#5565 [SofaImplicitFIeld] Add FieldToSurfaceMesh component](https://github.com/sofa-framework/sofa/pull/5565)
This work is interesting but should not be a simple engine, it actually fits the API of TopologicalMappings. Anyway, this is a special case that can stay as an engine for now, but a refactoring might clean the API later on. It copy-pasted a marching cube algorithm that already exists in the code. This algorithm will need to be factorized to only have one implementation. 
→ wip


#### SOFAPYTHON3 PR review
- [#532 Add binding for Controller::draw() and drawTools()](https://github.com/sofa-framework/SofaPython3/pull/532)
Very interesting feature: this is in line of the PR [#5991](https://github.com/sofa-framework/sofa/pull/5591). In additional, users often expect a customized rendering/visualization. This is a nice work. It should be split between changes in the existing API and another PR with new feature. Let's discuss the ability to use new feature as experimental in the code in the next STC. 
→ keep to review
- [#531 Apply changes from SOFA PR 5666 regarding GenericConstraintSolver](https://github.com/sofa-framework/SofaPython3/pull/531)
Wait for [#5666](https://github.com/sofa-framework/sofa/pull/5666)
→ keep to review
- [#529 Add RPyC server/client API](https://github.com/sofa-framework/SofaPython3/pull/529)
→ ready
- [#516 Propagate the removal of DAGNode and DAGSimulation](https://github.com/sofa-framework/SofaPython3/pull/516)
Wait for 5610
→ keep to review

#### BEAMADAPTER PR review
- [#201 [Constraint] remove deprecated usage of Constraint and replace with LagrangianConstraint](https://github.com/sofa-framework/BeamAdapter/pull/201)
→ ready
- [#200 Apply changes from SOFA PR 5666 regarding GenericConstraintSolver](https://github.com/sofa-framework/BeamAdapter/pull/200)
Only apply the naming changes. Wait for 5666. 
→ keep to review


#### DOC PR review
- [#206 Update information about windeppack related to #5614](https://github.com/sofa-framework/doc/pull/206)
→ ready


#### SOFAGLFW PR review
- [#230 [All] Remove ON default value for projects](https://github.com/sofa-framework/SofaGLFW/pull/230)
→ ready
- [#229 [All] Fix fetching dependencies when out-of-tree](https://github.com/sofa-framework/SofaGLFW/pull/229)
SOFA_ALLOW_FETCH_DEPENDENCIES wasn't defined in OOT. 
→ ready


#### SOFA.QT PR review
- [#22 [CI] Fix cmake for packaging with Pixi](https://github.com/sofa-framework/Sofa.Qt/pull/22)
Small suggestions where given.
→ ready
- [#20 Fix color/styling problems](https://github.com/sofa-framework/Sofa.Qt/pull/20)
→ ready



### PR merged within the week
#### SOFA PR merged
- [#5659 [all] Lifecycle v25.12 : disable deprecated attributes](https://github.com/sofa-framework/sofa/pull/5659)
- [#5636 [Sofa.GUI.Common] Handle object selection in BaseViewer](https://github.com/sofa-framework/sofa/pull/5636)
- [#5658 [LinearSolver,MechanicalLoad] Lifecycle v25.12 : remove deprecated Data](https://github.com/sofa-framework/sofa/pull/5658)
- [#5662 [all] Lifecycle v25.12 : disable deprecated headers](https://github.com/sofa-framework/sofa/pull/5662)
- [#5657 [all] Lifecycle v25.12 : remove deprecated headers](https://github.com/sofa-framework/sofa/pull/5657)
- [#5656 [all] Lifecycle v25.12 : remove deprecated attributes](https://github.com/sofa-framework/sofa/pull/5656)
- [#5604 [Response] Clean init of CollisionResponse](https://github.com/sofa-framework/sofa/pull/5604)
- [#5614 [CMake] Use cmake and fetch mechanism for windeppack](https://github.com/sofa-framework/sofa/pull/5614)
- [#5634 [Type] Mat: explicit instanciations and fix methods](https://github.com/sofa-framework/sofa/pull/5634)
- [#5633 [examples] Fix stability in RegularGridTopology.scn](https://github.com/sofa-framework/sofa/pull/5633)
- [#5624 [examples] Center default scene in world origin](https://github.com/sofa-framework/sofa/pull/5624)
- [#5568 [SceneChecking] Introduce check on mappings and states in a Node](https://github.com/sofa-framework/sofa/pull/5568)
- [#5562 [CMake] Add way to parametrize globally where to relocate plugins, projects and applications](https://github.com/sofa-framework/sofa/pull/5562)
- [#5550 [Config] Add new macro for fetching dependencies](https://github.com/sofa-framework/sofa/pull/5550)

#### SOFAPYTHON3 PR merged
- [#520 Add Node constructor with kwargs](https://github.com/sofa-framework/SofaPython3/pull/520)
- [#507 Apply modifications for SOFA PR #5562](https://github.com/sofa-framework/SofaPython3/pull/507)

#### BEAMADAPTER PR merged
- [#199 Remove onTearDown and onSetUp](https://github.com/sofa-framework/BeamAdapter/pull/199)

#### SOFAGLFW PR merged
- [#221 Add minimal support for drawSelection in imGui](https://github.com/sofa-framework/SofaGLFW/pull/221)
- [#224 Replace disabled findOrCreateAValidPath](https://github.com/sofa-framework/SofaGLFW/pull/224)
- [#228 Remove printed log message when control pressed](https://github.com/sofa-framework/SofaGLFW/pull/228)
- [#227 Make the time text info more visible](https://github.com/sofa-framework/SofaGLFW/pull/227)
- [#225 Change LineAxis style](https://github.com/sofa-framework/SofaGLFW/pull/225)
- [#205 Apply modification from SOFA PR 5550](https://github.com/sofa-framework/SofaGLFW/pull/205)

#### REGRESSION PR merged
- [#84 [References] Add regression refs for RegularGridTopology.scn](https://github.com/sofa-framework/Regression/pull/84)
- [#85 Update reference according to #5624 LineAxis in fallingSOFA](https://github.com/sofa-framework/Regression/pull/85)

#### SOFA.QT PR merged
- [#23 Fix compilation with Qt5](https://github.com/sofa-framework/Sofa.Qt/pull/23)
- [#18 Use of BaseViewer selection mechanism to add live selection feedback in the 3D view](https://github.com/sofa-framework/Sofa.Qt/pull/18)
- [#11 Apply modification from SOFA PR 5550](https://github.com/sofa-framework/Sofa.Qt/pull/11)

#### CGALPLUGIN PR merged
- [#38 Fix Compilation for newer boost and legacy version of CGAL](https://github.com/sofa-framework/CGALPlugin/pull/38)

#### SOFASPHFLUID PR merged
- [#17 [examples] Specify CollisionResponse](https://github.com/sofa-framework/SofaSphFluid/pull/17)

#### SOFA.METIS PR merged
- [#14 Apply modification from SOFA PR 5550](https://github.com/sofa-framework/Sofa.Metis/pull/14)

---


# 27/08/2025

### News
- Get ready for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/)


### Technical discussions
- Lifecycle for v25.12 over
- [#5666 [Lagrangian] Refactoring of GenericConstraintSolver](https://github.com/sofa-framework/sofa/pull/5666)
    - GenericConstraintSolver structure was messy: constraint problem contained also the solving method. This PR aims at clarifying the constraint problem, the constraint solver. GenericConstraintSolver is now a purely virtual component and a specific component should be used (e.g. ProjectedGaussSeidelConstraintSolver). This design should be able to support both direct or iterative resolution.
LCPConstraintSolver has not been modified in this PR.
- New plugins officially supported on the CI. 
    - [SofaViscoElastic](https://github.com/sofa-framework/sofa/pull/5626): still a question if we want to integrate it (FEM/mechanics validation is missing). Scenes are long to be tested (small time-step). Upcoming discussions will sort it out
    - [SoftRobots.Inverse](https://github.com/sofa-framework/sofa/pull/5625): (racing) issue to be solved


### PR review
#### SOFA PR review
- [#5639 [Sofa.Component.Setting] Add data fields to control the rendering parameters for selections](https://github.com/sofa-framework/sofa/pull/5639)
→ ready
- [#5636 [Sofa.GUI.Common] Handle object selection in BaseViewer](https://github.com/sofa-framework/sofa/pull/5636)
Fix the compilation using the `msg()`, wait for the CI then ready
→ keep to review
- [#5635 [Type] Vec: update equality methods](https://github.com/sofa-framework/sofa/pull/5635)
The threshold defined in Vec.h is mostly used for geometry methods. The cpp numeric limits should be used instead. Possibly remove this threshold.
→ keep to review
- [#5634 [Type] Mat: explicit instanciations and fix methods](https://github.com/sofa-framework/sofa/pull/5634)
→ ready
- [#5633 [examples] Fix stability in RegularGridTopology.scn](https://github.com/sofa-framework/sofa/pull/5633)
→ ready
- [#5628 [Mapping.Linear] BarycentricMappingTopologyContainerMapper: use array for barycentric coefficients](https://github.com/sofa-framework/sofa/pull/5628)
New coding style on method signature is used here. It enable the use of a type defined in the class namespace, making the signature more readable and more elegant.
→ keep to review
- [#5624 [examples] Center default scene in world origin](https://github.com/sofa-framework/sofa/pull/5624)
→ ready
- [#5614 [CMake] Use cmake and fetch mechanism for windeppack](https://github.com/sofa-framework/sofa/pull/5614)
Documentation has been added. Small typo fixed
→ ready
- [#5604 [Response] Clean init of CollisionResponse](https://github.com/sofa-framework/sofa/pull/5604)
This pr adds insight when the CollisionResponse type is either not set or includes a typo. Some scene are failing because they used the default value which is not existing anymore: need to be fixed. 
→ wip
- [#5591 [StateContainer] Deprecated visualization Data](https://github.com/sofa-framework/sofa/pull/5591)
Some tests are failing. And need to apply modifications comming from sofa-dev.
→ wip
- [#5568 [SceneChecking] Introduce check on mappings and states in a Node](https://github.com/sofa-framework/sofa/pull/5568)
Last failing test has been fixed, CI is green.
→ ready
- [#5566 [Sofa.Core] Merge DAGNode in Node](https://github.com/sofa-framework/sofa/pull/5566)
Review noticed that DAGNode_test.cpp and DAG_test.cpp has not been removed. Follow-up PR can merge the tests. Wait for Ubuntu CI/Unit tests.
→ keep to review
- [#5562 [CMake] Add way to parametrize globally where to relocate plugins, projects and applications](https://github.com/sofa-framework/sofa/pull/5562)
→ ready


#### SOFAPYTHON3 PR review
- [#530 Add new generic add method](https://github.com/sofa-framework/SofaPython3/pull/530)
Working branch using the kwargs 
→ wip - experimental
- [#529 Add RPyC server/client API](https://github.com/sofa-framework/SofaPython3/pull/529)
→ keep to review
- [#520 Add Node constructor with kwargs](https://github.com/sofa-framework/SofaPython3/pull/520)
→ ready
- [#516 Propagate the removal of DAGNode and DAGSimulation](https://github.com/sofa-framework/SofaPython3/pull/516)
Wait for work on https://github.com/sofa-framework/sofa/pull/5610
→ keep to review
- [#511 Use real copy instead of converting to string for when calling addObject or addChild](https://github.com/sofa-framework/SofaPython3/pull/511)
Superceeded by the [#530](https://github.com/sofa-framework/SofaPython3/pull/530), while this PR will be a sandbox.
→ to be closed


#### BEAMADAPTER PR review
- [#199 Remove onTearDown and onSetUp](https://github.com/sofa-framework/BeamAdapter/pull/199)
Cleaning related to new lifecycle, don't need the SOFA PR to be merged 
→ ready and merged


#### SOFAGLFW PR review
- [#225 Change LineAxis style](https://github.com/sofa-framework/SofaGLFW/pull/225)
It might be better for the framework to add teh rendering of the axis in the GUI base class instead of in a real SOFA component. It is questionnable to modify the scene graph when viewing such features that are GUI related and non simulated. This goes beyond the scope of this PR, but keep in mind for later.
→ ready
- [#224 Replace disabled findOrCreateAValidPath](https://github.com/sofa-framework/SofaGLFW/pull/224)
To be tested
→ keep to review
- [#221 Add minimal support for drawSelection in imGui](https://github.com/sofa-framework/SofaGLFW/pull/221)
If by next week no changes on the parameter pannel has been done, this pr will be merged.
→ keep to review


#### REGRESSION PR review
- [#85 Update reference according to #5624 LineAxis in fallingSOFA](https://github.com/sofa-framework/Regression/pull/85)
To merge along with [#5624](https://github.com/sofa-framework/sofa/pull/5624)
→ keep to review

#### SOFA.QT PR review
- [#20 Fix color/styling problems](https://github.com/sofa-framework/Sofa.Qt/pull/20)
→ keep to review
- [#18 Use of BaseViewer selection mechanism to add live selection feedback in the 3D view](https://github.com/sofa-framework/Sofa.Qt/pull/18)
Wait for 5636 and ci-depends-on
→ ready
- [#11 Apply modification from SOFA PR 5550](https://github.com/sofa-framework/Sofa.Qt/pull/11)
→ ready


#### CGALPLUGIN PR review
- [#38 Fix Compilation for newer boost and legacy version of CGAL](https://github.com/sofa-framework/CGALPlugin/pull/38)
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5664 [GUI] Fix compilation with clang and boost 1.89](https://github.com/sofa-framework/sofa/pull/5664)
- [#5665 [Framework] Fix compilation with clang20](https://github.com/sofa-framework/sofa/pull/5665)

#### SOFAPYTHON3 PR merged
- [#527 Get timer as a floating-point type instead of an integer](https://github.com/sofa-framework/SofaPython3/pull/527)
- [#514 [Examples] Add a script to access contact forces](https://github.com/sofa-framework/SofaPython3/pull/514)


#### DOC PR merged
- [#197 dispatch component description into dedicated files](https://github.com/sofa-framework/doc/pull/197)
- [#195 Generate the list of SceneCheck](https://github.com/sofa-framework/doc/pull/195)
- [#196 Introduce a section about scene checking](https://github.com/sofa-framework/doc/pull/196)
- [#203 Update installation and build instruction for new release](https://github.com/sofa-framework/doc/pull/203)


#### SOFAGLFW PR merged
- [#222 [GLFW] Add version requirement while find_package()-ing](https://github.com/sofa-framework/SofaGLFW/pull/222)

---

# 20/08/2025

### News
- Get ready for the [SOFA Week 2025](https://www.sofa-framework.org/sofa-events/sofa-week-2025/)
- The SOFA team is back, ready to rock for the second 2025 semester! :guitar: 
- Darmstadt paper promoting paper *[An Open-Source User-Friendly Interface for Simulating Magnetic Soft Robots using Simulation Open Framework Architecture (SOFA)](https://arxiv.org/pdf/2508.10686)*
- CNRS call for projects


### Technical discussions

- Lifecycle for v25.12 ongoing
- LN Robotics attempts to replace SOFA matrices with Eigen ones
- New plugins officially supported on the CI
    - [#5626 [CMake] Add SofaViscoElastic as a supported plugin](https://github.com/sofa-framework/sofa/pull/5626)
    - [#5625 [CMake]  Add SoftRobots.Inverse as supported plugin](https://github.com/sofa-framework/sofa/pull/5625)


### PR review
#### SOFA PR review
- [#5636 [Sofa.GUI.Common] Handle object selection in BaseViewer](https://github.com/sofa-framework/sofa/pull/5636)
This PR adds draw mechanism to Base viewer to draw selected object on the scene graph. It is related to [#222](https://github.com/sofa-framework/SofaGLFW/pull/222) on GLFW and [#18](https://github.com/sofa-framework/Sofa.Qt/pull/18) on Qt. It unify the drawing methods, not using the ones in the objects. It is a new step to remove debug drawing from objects. It is important for the dev team to take a look at this PR more extensively to give feedback on implementation choices to Damien. Missing CI depends-on.
→ keep to review
- [#5626 [CMake] Add SofaViscoElastic as a supported plugin](https://github.com/sofa-framework/sofa/pull/5626)
To be discussed with the dev team again on weather
→ keep to review
- [#5625 [CMake]  Add SoftRobots.Inverse as supported plugin](https://github.com/sofa-framework/sofa/pull/5625)
Wait for ci to try the fix on SoftRobots.Inverse
→ keep to review
- [#5624 [examples] Update new default scene with LineAxis](https://github.com/sofa-framework/sofa/pull/5624)
Remove the LineAxis but keep recentering
→ wip
- [#5614 [CMake] Use cmake and fetch mechanism for windeppack](https://github.com/sofa-framework/sofa/pull/5614)
Requires the update of the windeppack documentation [examples] Update new default scene with LineAxis #5624 
→ keep to review
- [#5591 [StateContainer] Deprecated visualization Data](https://github.com/sofa-framework/sofa/pull/5591)
Wait for CI. Add link to documentaiton page (or github wiki page) on how to add the visualization component to replace this mechanism. 
→ keep to review
- [#5571 [Sofa.Core] Add a registerToFactory template function in ObjectFactory](https://github.com/sofa-framework/sofa/pull/5571)
Applying to SOFA would be too expensive. This would assume to keep two mechanisms in SOFA.
→ close
- [#5568 [SceneChecking] Introduce check on mappings and states in a Node](https://github.com/sofa-framework/sofa/pull/5568)
Still 3 errors in the CI scene tests, some are timeouts but an error comes from applications/plugins/image/examples/loadVolume.scn
→ keep to review
- [#5566 [Sofa.Core] Merge DAGNode in Node](https://github.com/sofa-framework/sofa/pull/5566)
→ keep to review
- [#5562 [CMake] Add way to parametrize globally where to relocate plugins, projects and applications](https://github.com/sofa-framework/sofa/pull/5562)
Add comment on parts that where necessary for SofaPython3
→ keep to review
- [#5550 [Config] Add new macro for fetching dependencies](https://github.com/sofa-framework/sofa/pull/5550)
→ ready


#### SOFAPYTHON3 PR review
- [#529 Add RPyC server/client API](https://github.com/sofa-framework/SofaPython3/pull/529)
Trigger remote SOFA simulations using RPyC. Can be useful even on the same machine to share large data
→ keep to review
- [#527 Get timer as a floating-point type instead of an integer](https://github.com/sofa-framework/SofaPython3/pull/527)
→ ready
- [#520 Add Node constructor with kwargs](https://github.com/sofa-framework/SofaPython3/pull/520)
It would be nice to have a test added
→ keep to review
- [#514 [Examples] Add a script to access contact forces](https://github.com/sofa-framework/SofaPython3/pull/514)
→ ready


#### SOFAGLFW PR review
- [#222 [GLFW] Add version requirement while find_package()-ing](https://github.com/sofa-framework/SofaGLFW/pull/222)
→ ready
- [#221 Add minimal support for drawSelection in imGui](https://github.com/sofa-framework/SofaGLFW/pull/221)
Window menu should be added to be consistent with the Qt proposal. Needs to be tested using ci-depends-on.
→ keep to review



#### SOFA.QT PR review
- [#20 Fix color/styling problems](https://github.com/sofa-framework/Sofa.Qt/pull/20)
Needs tests
→ keep to review
- [#19 Refactor RadioDataWidget ](https://github.com/sofa-framework/Sofa.Qt/pull/19)
Remove the double behavior between list of 4 item or less and longer lists. It always uses a combo now. Wait for CI to be green then ready.
→ keep to review
- [#18 Use of BaseViewer selection mechanism to add live selection feedback in the 3D view](https://github.com/sofa-framework/Sofa.Qt/pull/18)
See PR description. Two usecases for soon-deprecated `show` visualization data. This relates to PR [#5636](https://github.com/sofa-framework/sofa/pull/5636) in SOFA on BaseViewer. A similar PR has been implemented for SofaGLFW, but it misses the new tab with viewer options. Needs to be tested using ci-depends-on.
→ keep to review


---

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

