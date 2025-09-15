Join us every Thursday **9:30 am CET** online: [www.sofa-framework.org/sofa-dev-meeting](https://www.sofa-framework.org/sofa-dev-meeting)
# SOFA DEV - Notes

----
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
- Vladimir PhD student at KU Leuven is visiting the SOFA team for 3 mon