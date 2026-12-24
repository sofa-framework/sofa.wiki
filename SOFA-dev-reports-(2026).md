Join us every Thursday **9:30 am CET** online: [www.sofa-framework.org/sofa-dev-meeting](https://www.sofa-framework.org/sofa-dev-meeting)


----

# 17/12/2026
### News

- Job offer about SOFA: interviews ongoing

### Technical discussions
- Core-dev seminar
- Vote result: https://openfeedback.io/d2fYDVyns5PgCJB1sO6y (**BaseStateVariables**, BaseSystemState, BaseDofState, BaseVectorState)
- Milestone PRs in order to prepare v26.12 branch freezing
- [#6519 [Snapshot] SnapshotManager Inside Node](https://github.com/sofa-framework/sofa/pull/6519)
    - Design : component vs node. 
    - Not enough time to completely explore this possibility
    - To be closed
- [#6486 [Sofa.Core] ADD second-order push-forward through mappings](https://github.com/sofa-framework/sofa/pull/6486)
    - for now, only the explicit part is computed (so adding the energy to the system, for now)
    - a variable should be added in order to allow or de-activate this computation of second-order terms in the integration scheme when `pushforwardSecondOrderTangent` is triggered
- Work on regressions
    - References for each OS is required
    - Paul is working on an action to generate such references
    - code seems functional and it should be usable by mid-January
- Tests could be run also using the off-screen option, possibly without auto-loading


### PR review
#### SOFA PR review
- [#6517 [Core] DrawColoredMesh: fix crash when drawing a colored mesh without some element types](https://github.com/sofa-framework/sofa/pull/6517)
→ ready
- [#6503 [MultiThreading] ParallelTetrahedronFEMForceField : fix data race and optimize](https://github.com/sofa-framework/sofa/pull/6503)
→ keep to review
- [#6498 [StateContainer] REMOVE rendering from MechanicalObject in favor of VisualPointCloud and VisualVectorField](https://github.com/sofa-framework/sofa/pull/6498)
Conflicts to be solved. Big change for users
→ keep to review
- [#6489 [Core] FIX reference cycle between components and their matrix accumulators](https://github.com/sofa-framework/sofa/pull/6489)
Wait for ci
→ then ready
- [#6486 [Sofa.Core] ADD second-order pushforward through mappings](https://github.com/sofa-framework/sofa/pull/6486)
See technical discussions
→ keep to review
- [#6484  [LinearSolver.Iterative] Set PCG stopping criterion to use the unpreconditioned residual](https://github.com/sofa-framework/sofa/pull/6484)
→ ready
- [#6483 [LinearAlgebra] ADD header-only helpers to iterate over sparse matrix rows and entries](https://github.com/sofa-framework/sofa/pull/6483)
Fix conflict 
→ then ready
- [#6479 [FEM.Hyperealstic] ADD parallel computation of the element stiffness matrices in HyperelasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/6479)
→ merged
- [#6475 [SolidMechanics.FEM.Elastic] FIX stiffness matrix of HexahedralFEMForceField](https://github.com/sofa-framework/sofa/pull/6475)
Depends on [#6474](https://github.com/sofa-framework/sofa/pull/6474)
→ keep to review
- [#6474 [SolidMechanics.Testing] ADD generic derivative checks for force fields](https://github.com/sofa-framework/sofa/pull/6474)
Linking on MacOS is failing
→ keep to review
- [#6472 [Simulation.Core] ADD support for several mechanical states in a Node](https://github.com/sofa-framework/sofa/pull/6472)
The current state won't bring new features (because no multiple mapping can be added currently) so this can wait. This is still unsure about what use-case would require this feature. Bringing use-cases would be nice for the next dev meeting
→ keep to review
- [#6471 [Core] Introduce StateVectorAlgebra to share vector arithmetic between states](https://github.com/sofa-framework/sofa/pull/6471)
→ keep to review
- [#6470 [Mass] ADD FEMCapacity for diffusion problems, sharing a BaseFEMMassMatrix with FEMMass](https://github.com/sofa-framework/sofa/pull/6470)
CUDA version of the mass upcoming after this PR but this PR is fine. Questions about the componentState is done. Order of mass integration has been raised in order to cover non-constant mass density
→ ready
- [#6464 [AnimationLoop] Introduce simulation level NewtonRaphson](https://github.com/sofa-framework/sofa/pull/6464)
Should be merged in v26.12
→ keep to review
- [#6459 [Snapshot] Turn SnapshotManager into a component](https://github.com/sofa-framework/sofa/pull/6459)
Two PR on plugins linked to it. One last review needed
→ keep to review
- [#6448 [IntegrationScheme] Rename mechanics-related nomenclature in Forward Euler](https://github.com/sofa-framework/sofa/pull/6448)
Agreement on name, LGTM
→ ready
- [#6446 [Core] Rename `BaseMechanicalState` to `BaseDOFState`](https://github.com/sofa-framework/sofa/pull/6446)
See technical discussion
→ keep to review
- [#6325 [CI] Use python based ci script on unix ci](https://github.com/sofa-framework/sofa/pull/6325)
Fix timeout and scene failing
→ keep to review


#### SOFAPYTHON3 PR review
- [#660 Fix Timer.getRecords when called from inside a running timer step](https://github.com/sofa-framework/SofaPython3/pull/660)
Timers are a nightmare, this updates also the timer scene. Let's go
→ ready
- Apply changes from SOFA #6464 - #659#659
Requires [#660](https://github.com/sofa-framework/SofaPython3/pull/660) so it needs to be rebased. And it should wait for the Newton PR
→ keep to review
- [#656 [materials] A library of pre-configured materials and models for soft robots](https://github.com/sofa-framework/SofaPython3/pull/656)
Info about the density has been added, then ready
→ ready

### PR merged within the week
#### SOFA PR merged
- [#6525 [GL.Component.Shader] FIX memory leak of the image in OglTexture](https://github.com/sofa-framework/sofa/pull/6525)
- [#6524 [IO.Mesh] FIX memory leaks in MeshVTKLoader](https://github.com/sofa-framework/sofa/pull/6524)
- [#6528 [GitHub] Restore pull_request_target with ref guard](https://github.com/sofa-framework/sofa/pull/6528)
- [#6518 [GitHub] User launcher and associated token](https://github.com/sofa-framework/sofa/pull/6518)
- [#6523 [FEM.Elastic] FIX memory leak of the tetrahedra in TetrahedronFEMForceField](https://github.com/sofa-framework/sofa/pull/6523)
- [#6522 [Mapping.Linear] FIX memory leak in SkinningMapping::getJs](https://github.com/sofa-framework/sofa/pull/6522)
- [#6521 [Mapping.Linear] FIX memory leak of the Jacobian matrix in barycentric mappers](https://github.com/sofa-framework/sofa/pull/6521)
- [#6516 [Scene] DiffusionFEMForceField: add required plugins](https://github.com/sofa-framework/sofa/pull/6516)
- [#6499  [FEM.Elastic] TriangularFEMForceFieldOptim: read the Young modulus and Poisson ratio once per loop](https://github.com/sofa-framework/sofa/pull/6499)
- [#6520 [CI] Add workflow_dispatch action to test PR 6507](https://github.com/sofa-framework/sofa/pull/6520)
- [#6494 [Simulation.Core] Correct sign of negative nbThreads in TaskSchedulerUser](https://github.com/sofa-framework/sofa/pull/6494)
- [#6515 [FEM.Elastic] ADD fixed range in VonMisesStress](https://github.com/sofa-framework/sofa/pull/6515)
- [#6514 [GitHub] Action replacing pull_request_target with pull_request](https://github.com/sofa-framework/sofa/pull/6514)
- [#6496 [examples] ADD twisted bar example](https://github.com/sofa-framework/sofa/pull/6496)
- [#6473 [LinearSolver.Direct] ADD factorization and solve on blocks in SparseLDLSolver](https://github.com/sofa-framework/sofa/pull/6473)
- [#6509 [Simulation] FIX skipped scope](https://github.com/sofa-framework/sofa/pull/6509)
- [#6508 [Sofa.Core] CLEAN Deprecate BaseMapping::disable](https://github.com/sofa-framework/sofa/pull/6508)
- [#6469 [StateContainer] Deprecated c2 in MechanicalObject](https://github.com/sofa-framework/sofa/pull/6469)
- [#6458 [LinearSystem] Fix out-of-bounds crash in MatrixProjectionMethod for coupling terms](https://github.com/sofa-framework/sofa/pull/6458)
- [#6462 [examples] Add validation examples on 2d elements in 2d space](https://github.com/sofa-framework/sofa/pull/6462)
- [#6505 [SofaCUDA] FIX module name not found when registering components](https://github.com/sofa-framework/sofa/pull/6505)
- [#6502 [Config] store SOFA_FLOATING_POINT_TYPE in exported config file](https://github.com/sofa-framework/sofa/pull/6502)
- [#6480 [LinearSolver.Iterative] FIX addMInvJtLocal in MatrixLinearSolver](https://github.com/sofa-framework/sofa/pull/6480)
- [#6481  [LinearSolver] ADD tests for J·A⁻¹·Jᵀ computation in direct solvers](https://github.com/sofa-framework/sofa/pull/6481)
- [#6466 [example] Add example of diffusion on a 2d grid](https://github.com/sofa-framework/sofa/pull/6466)
- [#6463 [SolidMechanics.Spring] RestShapeSpringsForceField on Rigid: Fix torque of small rotations](https://github.com/sofa-framework/sofa/pull/6463)

#### BEAMADAPTER PR merged
- [#248 [Mapping] AdaptiveBeamMapping: fix out-of-bounds accesses with a changing distribution](https://github.com/sofa-framework/BeamAdapter/pull/248)

#### CI PR merged
- [#92 Prepare pre-job hook for regression generation](https://github.com/sofa-framework/ci/pull/92)

#### COSSERAT PR merged
- [#252 Merge Main here on Dec 16 ](https://github.com/SofaDefrost/Cosserat/pull/252)
- [#251 [forcefield] Remove unused and obsolete force fields](https://github.com/SofaDefrost/Cosserat/pull/251)
- [#249 [forcefield] Remove unused and obsolete force fields](https://github.com/SofaDefrost/Cosserat/pull/249)
- [#250 Merge on Dec 14.  ](https://github.com/SofaDefrost/Cosserat/pull/250)
- [#246 [tutorials] Migrate scenes to BeamHookeLawForceField youngModuluses/poissonRatios](https://github.com/SofaDefrost/Cosserat/pull/246)
- [#243 [tutorials] Fix tutorials after BeamHookeLawForceField renaming](https://github.com/SofaDefrost/Cosserat/pull/243)
- [#241 [liegroups] Removes non-needed public API & some public/private confusion](https://github.com/SofaDefrost/Cosserat/pull/241)
- [#234 [Cosserat] Unify stiffness from parameters](https://github.com/SofaDefrost/Cosserat/pull/234)
- [#248 Merge Main on Dec 14.  ](https://github.com/SofaDefrost/Cosserat/pull/248)
- [#247 Merge Main on Dec. 14](https://github.com/SofaDefrost/Cosserat/pull/247)
- [#240 [Cosserat] Fix the broken tutorials using BeamHookForceField and add minimal deprecation layer (as an example)](https://github.com/SofaDefrost/Cosserat/pull/240)
- [#245 Merge Main on dec 14](https://github.com/SofaDefrost/Cosserat/pull/245)
- [#244 FIX window CI ](https://github.com/SofaDefrost/Cosserat/pull/244)
- [#238 Activate tests on the CI.](https://github.com/SofaDefrost/Cosserat/pull/238)
- [#239 Fix failing tests](https://github.com/SofaDefrost/Cosserat/pull/239)
- [#235 Remove unused inner CMakeLists.txt](https://github.com/SofaDefrost/Cosserat/pull/235)
- [#233 [all] Apply clang-format](https://github.com/SofaDefrost/Cosserat/pull/233)

#### SOFTROBOTS PR merged
- [#357 [ci] Fix the missing unzip on windows runner.](https://github.com/SofaDefrost/SoftRobots/pull/357)
- [#356 Convert double to SReal in forcefields](https://github.com/SofaDefrost/SoftRobots/pull/356)

#### SOFTROBOTS.INVERSE PR merged
- [#96 [ci] Fix missing "unzip" on the the windows runner.](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/96)


---

# 10/12/2026
### News

- Job offer about SOFA: [Research Engineer F/M - Software development for an open source simulation framework](https://recrutement.inria.fr/public/classic/fr/offres/2026-10807)
- [Oz project](https://oz-vfx.org/) is getting attention

### Technical discussions
- [#6491 [Plugins] Package SofaCHOLMOD with its CHOLMOD dependency](https://github.com/sofa-framework/sofa/pull/6491)
    - Several solutions:
        - Recompile CholMod without the GPL part activated, meaning without supernodal factorization
        - Or we keep it as is, in a plugin
        - We could also contact the authors
    - One good news: MacOS has a SDK named "accelerate" (blas, MT) which could be faster than CholMod and MKL could be a solution for speeding up (even for lower number of DoFs + metis).
    - For scenes with just a few DoFs, a speed-up is proposed on SparseLDL in a PR[#6473](https://github.com/sofa-framework/sofa/pull/6473)
    - Conclusion: keep CholMod as a plugin and create new plugins for both accelerate and MKL (external plugins so far)
- Update policy of PR merging through GHA
    - Add master protection rule for `Based on previous pr`, no merge is authorized while the flag is set
    - The ci-depends-on mechanism has been revived.
        - It is not correlated to the build action anymore, it has its own action `PR_ci_depends_on_status.yml` that triggers at PR creation and each modification of the PR description. So if at the end, before merging this status is still red although the PR you depend on have been merged, to rerun the check you'll want to go in the Github UI in the checks tab and rerun the check by hand. Another way is to modify the PR description, but this is more a hack. 
        - The protection will be added again after this meeting, meaning every PR currently open will need to be updated to be mergeable. After update, this time (and only this time) you'll not be able to manually launch it in the UI, you'll need to modify the description to run the check.

### PR review
#### SOFA PR review
- [#6466 [example] Add example of diffusion on a 2d grid](https://github.com/sofa-framework/sofa/pull/6466)
→ ready
- [#6463 [SolidMechanics.Spring] RestShapeSpringsForceField on Rigid: Fix torque of small rotations](https://github.com/sofa-framework/sofa/pull/6463)
→ ready
- [#6462 [examples] Add validation examples on 2d elements in 2d space](https://github.com/sofa-framework/sofa/pull/6462)
CI said no + Themis' comment. Wait for CI then ready
→ keep to review
- [#6461 [FEM] Show edges in VonMisesStress](https://github.com/sofa-framework/sofa/pull/6461)
→ ready
- [#6460 [Core] Support colored triangles and quads](https://github.com/sofa-framework/sofa/pull/6460)
→ ready
- [#6459 [Snapshot] Turn SnapshotManager into a component](https://github.com/sofa-framework/sofa/pull/6459)
Using `getRootContext` will access root info instead of the current node `getContext`. Check this more deeply. Design as a component is a good first compromise. One commit will reply to comments
→ keep to review
- [#6458 [LinearSystem] Fix out-of-bounds crash in MatrixProjectionMethod for coupling terms](https://github.com/sofa-framework/sofa/pull/6458)
Reviews to be taken into account. To be merged for v26.12
→ keep to review
- [#6456 [AnimationLoop] Support static equilibrium in FreeMotionAnimationLoop](https://github.com/sofa-framework/sofa/pull/6456)
Skipped because we want to have the Newton for this
→ wip
- [#6448 [IntegrationScheme] Rename mechanics-related nomenclature in Forward Euler](https://github.com/sofa-framework/sofa/pull/6448)
→ ready
- [#6446 [Core] Rename `BaseMechanicalState` to `BaseDOFState`](https://github.com/sofa-framework/sofa/pull/6446)
Vote will be done
→ keep to review
- [#6435 [CI] Set new python version to 3.14](https://github.com/sofa-framework/sofa/pull/6435)
**Milestoned v27.06**
→ ready
- [#6401 [HyperElastic] Introduce StableNeoHookeanMaterial](https://github.com/sofa-framework/sofa/pull/6401)
Initial port of the material existing for the legacy FEM where timestep is very important (issue). In this new implementation, eigen values can be clamped and it now works fine even with large time steps. Formulation is now based on F deformation gradient instead of C (right Cauchy Green) to avoid singularities
→ ready
- [#6358 [all] Rename `applyJ` to `applyJacobianVectorProduct`](https://github.com/sofa-framework/sofa/pull/6358)
Changes applied on the mappings in SOFA. Alex will work again on the PR and update the migration guide. **Milestoned v27.06**
→ keep to review
- [#6325 [CI] Use python based ci script on unix ci](https://github.com/sofa-framework/sofa/pull/6325)
Errors on destinations (bakpaul)
→ wip


### PR merged within the week
#### SOFA PR merged
- [#6476 [FEM.Elastic] Condition matrices in PolarDecomposition and refactor](https://github.com/sofa-framework/sofa/pull/6476)
- [#6497 [CI] Change ci-depend-on check job title ](https://github.com/sofa-framework/sofa/pull/6497)
- [#6495 [CI] Fix ci-depends-on mechanism](https://github.com/sofa-framework/sofa/pull/6495)
- [#6493 [CI] Bring back git configuration as gh is not used naymore](https://github.com/sofa-framework/sofa/pull/6493)
- [#6492 [CI] Fix docker tag guess from CI branch name](https://github.com/sofa-framework/sofa/pull/6492)
- [#6467 [Simulation.Core] Use release/acquire ordering in the task scheduler](https://github.com/sofa-framework/sofa/pull/6467)
- [#6478 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6478)
- [#6490 [CI]Fix path to composite action for github auth](https://github.com/sofa-framework/sofa/pull/6490)
- [#6485 [CI] try to fix github denial of service](https://github.com/sofa-framework/sofa/pull/6485)
- [#6452 [Helper] AdvancedTimer: define IdFactory functions out-of-line](https://github.com/sofa-framework/sofa/pull/6452)
- [#6451 [Config] Trigger an error when a non-void function does not return](https://github.com/sofa-framework/sofa/pull/6451)
- [#6444 [CMake] Fix relocatable install patch command with Xcode generator](https://github.com/sofa-framework/sofa/pull/6444)
- [#6443 [Simulation.Core] Fix: Keep a node bbox written after its creation ](https://github.com/sofa-framework/sofa/pull/6443)

#### SOFAPYTHON3 PR merged
- [#546 Add basic support for Eigen matrices in Data](https://github.com/sofa-framework/SofaPython3/pull/546)
- [#657 FIX multi-config output dir for SofaRuntime and SofaTypes test data](https://github.com/sofa-framework/SofaPython3/pull/657)

#### CI PR merged
- [#90 Use internal GH_TOKEN for posting message](https://github.com/sofa-framework/ci/pull/90)
- [#88 Reduce docker images sizes of ~5Go/20Go](https://github.com/sofa-framework/ci/pull/88)

#### COSSERAT PR merged
- [#236 Remove unused HookeSeratPCSForceFieldRigid](https://github.com/SofaDefrost/Cosserat/pull/236)
- [#237 Add missing files to CMakeLists.txt](https://github.com/SofaDefrost/Cosserat/pull/237)
- [#215 Clean SE3 so it stops redefining multiple ad(). ad(t,t) is now name lieBracket](https://github.com/SofaDefrost/Cosserat/pull/215)
- [#232 Unify the BeamHookeLawForceField\<Vec3\> to rely on a single code path.](https://github.com/SofaDefrost/Cosserat/pull/232)
- [#214 Cosmetic cleaning](https://github.com/SofaDefrost/Cosserat/pull/214)
- [#217 Remove compilation warning caused by ununsed definition](https://github.com/SofaDefrost/Cosserat/pull/217)
- [#231 [forcefield] add LinearStrainElementForceField, strain slopes condens…](https://github.com/SofaDefrost/Cosserat/pull/231)
- [#227 [liegroups] LSE kernel: use the public Lie group interface](https://github.com/SofaDefrost/Cosserat/pull/227)
- [#229 [forcefield] add CosseratFramesForceField, constant strain rod acting…](https://github.com/SofaDefrost/Cosserat/pull/229)
- [#225 Merge pull request #204 from SofaDefrost/fix/cosserat-prefab-strain2f…](https://github.com/SofaDefrost/Cosserat/pull/225)
- [#224 [forcefield] share the beam section stiffness between force fields](https://github.com/SofaDefrost/Cosserat/pull/224)
- [#223 Feat/linear strain element](https://github.com/SofaDefrost/Cosserat/pull/223)
- [#222 [main] merge main in `mapping/frames2strain-bisection`](https://github.com/SofaDefrost/Cosserat/pull/222)
- [#220 [cosserat] Merge main into dev_2 ](https://github.com/SofaDefrost/Cosserat/pull/220)
- [#218 Fix the compilation on windows.](https://github.com/SofaDefrost/Cosserat/pull/218)
- [#213 [liegroups] Make delegated method in child of LieGroup private.](https://github.com/SofaDefrost/Cosserat/pull/213)
- [#216 [cmake] link liegroups publicly and export its target](https://github.com/SofaDefrost/Cosserat/pull/216)

#### SOFTROBOTS PR merged
- [#355 Update addDForce signature](https://github.com/SofaDefrost/SoftRobots/pull/355)

#### SOFTROBOTS.INVERSE PR merged
- [#95 Introduce simple example of a cable actuated soft cylinder](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/95)

#### MODELORDERREDUCTION PR merged
- [#184 remove unused STLIB loading](https://github.com/SofaDefrost/ModelOrderReduction/pull/184)

#### SOFAGYM PR merged
- [#67 Full migration to SOFA 26 and gymnasium](https://github.com/SofaDefrost/SofaGym/pull/67)


---


# 03/12/2026
### News

- Discover our article about the [SOFA Week 2026 experience](https://www.sofa-framework.org/about/news/the-sofa-week-2026-experience)
- Congrats to the [winner of the SOFA Awards 2026](https://www.sofa-framework.org/about/news/two-winners-of-the-sofa-awards-2026)

### Technical discussions
- Eulalie embeded Python binaries
    - Suffering user XP: users often struggle when installing SOFA to find the appropriate Python (same build)
    - Compliance is using
        - the astral version of Python (astral distributes uv)
        - a fork of sofa/tools/post-install-fixup
        - a fork of SofaPython3 initializing a Python environment
    - Changes could be reintegrated within default plugins from SOFA
- SOFA-Emscripten project at UCalgary
    - Teacher ([Christian Frisson](https://profiles.ucalgary.ca/christian-frisson)) in robotics/mechatronics, interested in contributing to SOFA. He wants to put a student to work on SOFA with Emscripten
    - Hugo will make feedback to the teacher about what has already been done
- Updates on plugins
    - [SofaCUDALinearSolver](https://github.com/SofaDefrost/SofaCUDALinearSolver/): let's use it! Performance gain noticed above 1000 dofs. Soon it will also support Lagrangian constraints. Shipping it with the release would be a real plus (cudss which is available on conda). In the plugin, cudss will be made required
    - [Cosserat](https://github.com/SofaDefrost/Cosserat/): many updates ongoing. A lot of refactoring seems required on the code and the component API (*all-in-one components*)
    - SofaScotch : core of SOFA uses Eigen for permutation/reordering methods, previously the default was metis (but no longer maintained). A good candidate would be Scotch
- [#6477 [CI] Pluginize SofaImGui from SofaGLFW](https://github.com/sofa-framework/sofa/pull/6477) & [#311 [CI] Pluginize SofaImGui & plugin refactoring](https://github.com/sofa-framework/SofaGLFW/pull/311)
    - Compilation of SofaImGUI now requires the SofaGLFW
    - We will make the split : keep both plugins as is, but if working with separate repository is too much of a burden, then merge within SOFA main repository (applications/plugins)


### PR review
#### SOFA PR review
- [#6446 [Core] Rename `BaseMechanicalState` to `BaseVectorState`](https://github.com/sofa-framework/sofa/pull/6446)
Then chosen name fits the expectations that a component name should reflect what it does. Change from Vector to Tensor and it will make it even more generic. 
→ ready  


### PR merged within the week
#### COSSERAT PR merged
- [#211 [liegroups] Rename LieGroupBase to LieGroup and RealSpace as Rn.](https://github.com/SofaDefrost/Cosserat/pull/211)
- [#210 Remove un-needed comments in headers and #includes.](https://github.com/SofaDefrost/Cosserat/pull/210)
- [#209 [mapping] Frames2Strain: only access the components of the strain type](https://github.com/SofaDefrost/Cosserat/pull/209)
- [#208 Fix/cosserat prefab strain2frames](https://github.com/SofaDefrost/Cosserat/pull/208)
- [#203 Fix/strain2frames section lookup](https://github.com/SofaDefrost/Cosserat/pull/203)
- [#201 Feat/cosserat prefab bias forcefield](https://github.com/SofaDefrost/Cosserat/pull/201)
- [#199 Fix/cosserat mapping tangent and sections](https://github.com/SofaDefrost/Cosserat/pull/199)
- [#197 [forcefield] BeamHookeLawForceField: fix the sign of the Rayleigh stiffness in addKToMatrix (Vec6d)](https://github.com/SofaDefrost/Cosserat/pull/197)
- [#196 [docs] README: fix image links, document liegroups, articulated rigid…](https://github.com/SofaDefrost/Cosserat/pull/196)
- [#207 Make liegroups a real CMake target](https://github.com/SofaDefrost/Cosserat/pull/207)
- [#206 Minor fixes in CMakeList and a test. ](https://github.com/SofaDefrost/Cosserat/pull/206)
- [#204 [python] Cosserat prefab: use Strain2FramesCosseratMapping and CosseratBiasForceField](https://github.com/SofaDefrost/Cosserat/pull/204)
- [#200 Feat/cosserat bias forcefield](https://github.com/SofaDefrost/Cosserat/pull/200)
- [#198 merge current main in to this branch](https://github.com/SofaDefrost/Cosserat/pull/198)

#### SOFACUDALINEARSOLVER PR merged
- [#17 fix example scenes](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/17)
- [#16 Move cuDSS setup and warm-up to init() in CUDASparseCholeskySolverCUDSS](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/16)
- [#15 FIX mismatched free of CPU work buffer and device memory leak on resize](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/15)
- [#12 FIX cuDSS detection](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/12)
- [#13 cuDSS API compatibility layer](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/13)
- [#14 Rename files to fix typo](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/14)
- [#11 Introduce variant based on cuDSS](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/11)


---


# 26/11/2026

No SOFA-dev meeting since it is the [SOFA Week 2026](https://www.sofa-framework.org/about/news/the-sofa-week-2026-experience/) :tada:

---

# 19/11/2026
### News

- The [program of the symposium](https://www.sofa-framework.org/sw26/program) is out !! This year we will have 9 live demonstrations and 15 presentation divided into 5 themes ! 
- The [program of the STC](https://www.sofa-framework.org/stc22/program) is ready too.

Looking forward to meeting you there.
→ For those of you who didn't do it already, registrations are [still open](https://www.sofa-framework.org/sofa-events/sofa-week-2026/registration/) ! 

### Technical discussions
- BGFX: what to do with it ? Especially, how to parametrize it properly in the scene ? The current version was first done manually, implementing the equivalent to 'OGLModel', then claud eimplemented all drawTools. These needs to be made human-friendly. To make it more versatile, we might need an intermediare layer with buffer that can be then forwarded to any shader. 
- For BaseMatrix and derived classes, if you want to add an element you need to use the virtual 'add' method of BaseMatrix. The issue is that to make it work properly with any types, this method is overloaded multiple times in the base class with the intended types as input. Alex found a new design that make it more efficient and changes this issue but it is quite complexe. A PR will be introduced in the future. 
→ tiny step towards autodiff of a simulation step.


### PR review
#### SOFA PR review
- [#6459 [Snapshot] Turn SnapshotManager into a component](https://github.com/sofa-framework/sofa/pull/6459)
Turns the SnapshotManager into a component to enable to use its functions in bindings in python. It was previously saved into the GUI internat datas, now that it is in the graph it can be accessed by any one. This PR needs to be reviewed
→ keep to review
- [#6458 [LinearSystem] Fix out-of-bounds crash in MatrixProjectionMethod for coupling terms](https://github.com/sofa-framework/sofa/pull/6458)
When running a scene in debug mode, some undefined behavior triggered. This fixes this error. It comes from the fact that for building teh 'off diagonal' block for interaction forcefields, we cannot expect these blocks to be symetric when the spring are linking two different objects. Now this special case is taken into account.  
→ keep to review
- [#6456 [AnimationLoop] Support static equilibrium in FreeMotionAnimationLoop](https://github.com/sofa-framework/sofa/pull/6456)
This pr introduces changes to FreeMotionAnimationLoop that enables the use of StaticEquilibirum with a FreeMotionAnimationLoop.
→ keep to review
- [#6452 [Helper] AdvancedTimer: define IdFactory functions out-of-line](https://github.com/sofa-framework/sofa/pull/6452)
Fix crashes in teh timer. The issue was coming from inlining function with static variables that then didn't match in sub plugins that had their own copy. 
→ ready
- [#6451 [Config] Trigger an error when a non-void function does not return](https://github.com/sofa-framework/sofa/pull/6451)
→ ready
- [#6450 [FEM.HyperElastic] Extend OgdenMaterial to N-term Ogden model](https://github.com/sofa-framework/sofa/pull/6450)
→ ready
- [#6448 [IntegrationScheme] Rename mechanics-related nomenclature in Forward Euler](https://github.com/sofa-framework/sofa/pull/6448)
This pr proposes a more generic naming convention for local variables in the explicit IS. While the idea is good and wanted, it confuses the rhs with the force vector which is not always the same vector. We need to think of another way of naming it like 'Energy gradient' for the forces and rhs for the full rhs vector. 
→ keep to review
- [#6447 [LinearSolver.Iterative] ADD: CompressedRowSparseMatrix support in PCGLinearSolver](https://github.com/sofa-framework/sofa/pull/6447)
Wait for his answer. The PR is interesting but raised some issue, the preconditionned is refactored at each step, or it might also cause issue with multithreading. 
→ keep to review
- [#6446 [Core] Rename `BaseMechanicalState` to `BaseVectorState`](https://github.com/sofa-framework/sofa/pull/6446)
Wait for hugo's review. 
→ keep to review
- [#6444 [CMake] Fix relocatable install patch command with Xcode generator](https://github.com/sofa-framework/sofa/pull/6444)
→ ready
- [#6443 [Simulation.Core] Fix: Keep a node bbox written after its creation ](https://github.com/sofa-framework/sofa/pull/6443)
→ ready
- [#6442 [Simulation.Graph] Add tests for the node bounding box](https://github.com/sofa-framework/sofa/pull/6442)
→ to be closed
- [#6431 [Diffusion] Introduce generic diffusion](https://github.com/sofa-framework/sofa/pull/6431)
→ ready
- [#6411 [Mass] Fix MeshMatrixMass totalMass when initialized from vertexMass/edgemass](https://github.com/sofa-framework/sofa/pull/6411)
→ ready

#### SOFAPYTHON3 PR review
- [#656 [materials] A library of pre-configured materials and models for soft robots](https://github.com/sofa-framework/SofaPython3/pull/656)
This work introduced a python 'prefab' introducing some materials for soft robots. It proposes multiples parameters set given the material law the user whant to use (yeoh, linear...). The issue is that for Mooney Rivling, the parameter set from the litterature doesn't use the same parameter set and order. For now, to merge it quickly we can comment the mooney rivlin part and add a comment stating that those parameters are currently incompatible with SOFA but will be updated int he future. We could add the mass density too in another PR because this is also a parameter of the material. 
→ keep to review
- [#653 [Bindings] Refactor Sofa.Component bindings layout](https://github.com/sofa-framework/SofaPython3/pull/653)
Need to review this. The comment is a good point but out of scope of this PR. Need to review this ! 
→ keep to review
- [#649 [Bindings] Add bindings for the element rotations of CorotationalFEMForceField](https://github.com/sofa-framework/SofaPython3/pull/649)
Themis did the changes requested, avoiding the copy. One good point is that we would need a standardized way of dealing with all SOFA types. 
→ ready
- [#643 Transition to `buildStiffnessMatrix` over `addKToMatrix` in ForceField](https://github.com/sofa-framework/SofaPython3/pull/643)
NEed to solve conflict then have the CI green on at least one OS 
→ then ready
- [#629 [Bindings] Add bindings for Snapshot](https://github.com/sofa-framework/SofaPython3/pull/629)
This introduces bindings for snapshot features. Need to review ! 
→ keep to review
- [#618 Replace deprecated PYBIND11_OVERLOAD* by PYBIND11_OVERRIDE*](https://github.com/sofa-framework/SofaPython3/pull/618)
When CI is green we can merge
→ keep to review
- [#546 Add basic support for Eigen matrices in Data](https://github.com/sofa-framework/SofaPython3/pull/546)
NEed to fix the unit tests on ubuntu. 
→ wip

#### BEAMADAPTER PR review
- [#247 [Mapping] AdaptiveBeamVisualMapping: resize the output state](https://github.com/sofa-framework/BeamAdapter/pull/247)
Fix an issue when the lenght of the beam is 0. Need to factorize to fix another part of the code. 
→ keep to review

#### SOFAGLFW PR review
- [#308 Various changes on style management](https://github.com/sofa-framework/SofaGLFW/pull/308)
Main contribution is that the style now can affect the background of the viewe + the colors of the scene graph.So even after this PR we would need to rework some styles to make they colors more user friendly. 
→ to review

#### VERIFICATION-VALIDATION PR review
- [#2 [verification] Add verification cases for the LinearSmallStrainFEMForceField](https://github.com/sofa-framework/Verification-Validation/pull/2)
→ ready
- [#1 [src] Introduce main verification core classes and scripts](https://github.com/sofa-framework/Verification-Validation/pull/1)
→ ready

#### SOFTROBOTS.INVERSE PR review
- [#94 Introduce an actuator to optimize spring stiffnesses](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/94)
This recreates the SOFA.Diff example. 
→ keep to review

#### SOFAGYM PR review
- [#67 Full migration to SOFA 26 and gymnasium](https://github.com/SofaDefrost/SofaGym/pull/67)
Need to answer the comment
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#6441 [Simulation] Replace calls to accumulateForce by vOp](https://github.com/sofa-framework/sofa/pull/6441)
- [#6445 [Core] Fix vOp operations truncating the target vector when an operand is empty](https://github.com/sofa-framework/sofa/pull/6445)
- [#6424 [FEM] Account for rotation matrix derivatives in tangent stiffness for CorotationalFEMForceField](https://github.com/sofa-framework/sofa/pull/6424)
- [#6457 [Visual] Avoid crash when position is not initialized](https://github.com/sofa-framework/sofa/pull/6457)
- [#6440 [AnimationLoop] Replace `endIntegration` with `resetVec`](https://github.com/sofa-framework/sofa/pull/6440)
- [#6290 [FEM] Expand source term integration to non-constant sources and example](https://github.com/sofa-framework/sofa/pull/6290)
- [#6455 [StateContainer] Fix type casting in MechanicalObject](https://github.com/sofa-framework/sofa/pull/6455)
- [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)
- [#6438 [Framework] Fix remaining warnings](https://github.com/sofa-framework/sofa/pull/6438)

#### SOFAPYTHON3 PR merged
- [#642 Full force field example in Python](https://github.com/sofa-framework/SofaPython3/pull/642)

#### BEAMADAPTER PR merged
- [#245 [tests] Fix RequiredPlugin warnings by using pluginName instead of name](https://github.com/sofa-framework/BeamAdapter/pull/245)
- [#246 [Mapping] AdaptiveBeamVisualMapping: keep a constant output size when the instrument has no beam](https://github.com/sofa-framework/BeamAdapter/pull/246)
- [#244 [ActionController] Add new action to activate/deactivate tool and also expose the last action in a Data](https://github.com/sofa-framework/BeamAdapter/pull/244)
- [#243 [ActionController] Fix keyboard event to change tool and export actions](https://github.com/sofa-framework/BeamAdapter/pull/243)

#### SOFAGLFW PR merged
- [#306 Storage and UI for recent files](https://github.com/sofa-framework/SofaGLFW/pull/306)

#### REGRESSION PR merged
- [#149 Add regression references for source term integration components](https://github.com/sofa-framework/Regression/pull/149)
- [#148 Report an invalid filter regex as an argument error](https://github.com/sofa-framework/Regression/pull/148)
- [#147 Return a non-zero exit code when a scene crashed](https://github.com/sofa-framework/Regression/pull/147)

#### COSSERAT PR merged
- [#195 [liegroups] Audit and fixes of the Lie group library, plus KinematicChain and articulated rigids mapping](https://github.com/SofaDefrost/Cosserat/pull/195)


---

# 12/11/2026
### News
- Hugo is participating in the [Graphiz](https://project.inria.fr/graphyz3/) conference. Very interesting contribution in the domain of simulation for animation where presented and will be of interest for the project !  
- The [program of the symposium](https://www.sofa-framework.org/sw26/program) is out !! This year we will have 9 live demonstrations and 15 presentation divided into 5 themes ! 
→ For those of you who didn't do it already, registrations are [still open](https://www.sofa-framework.org/sofa-events/sofa-week-2026/registration/) ! 


### Technical discussions
- [#653 [Bindings] Refactor Sofa.Component bindings layout](https://github.com/sofa-framework/SofaPython3/pull/653)
→ A full refactoring of the SofaPython3 bindings. It was AI-aided. It also fixes parts of the stubgen. Now the overall bindings structure follows more the SOFA core, making it cleaner to use. 
→ A compat layer has been added and the python scenes inside have been cleaned. But the ones in other plugins should also be fixed at one point. 
→ This will have to wait for the next release
→ We need to review.
- Need to make sure the LTO is activated for the release, which is not the case right now. We need to activate that somehow (maybe the presets ?) : SOFA_ENABLE_LINK_TIME_OPTIMIZATION. 
→ Maybe a message could be thrown by the CMake to remind the user that this option exists, will make the compilation slower, take more RAM but.
→ We could also at one point enable SIMD also in the dev preset (not for the release)
→ We need to make a PR on SOFA enabling it to see if the builders follow. 
- We could update the contributing policies stating that 
    - A PR without description is not allowed
        - We should add a bot closing automatically the PR when no description is given
    - for no answer for sometimes a PR should be closed
 

### PR review
#### SOFA PR review
- [#6446 [Core] Rename `BaseMechanicalState` to `BaseVectorState`](https://github.com/sofa-framework/sofa/pull/6446)
This pr gives a proposition of renaming BaseMachanicalState into BaseVectorState. 
One issue about the name is that the old semantic isn't kept,opting for something like PhysicalState might solve this but this is not the most generic naming possible anyway, and do we really need to keep this old semantics.
This choice was led by the fact that they only dealt with vector algebra + we usually call unknown a 'state vector'.
This PR will not break anything because we keep an alias of the old name.
→ keep to review
- [#6445 [Core] Fix vOp operations truncating the target vector when an operand is empty](https://github.com/sofa-framework/sofa/pull/6445)
Old vOp forced the resize of the vectors from the source size. This was an issue when no forces where added, making the state of size 0. 
The PR 6441 need to be rebased on this to prove this works. So it'll need the ci of 6441 to be green to be merged.
→ keep to review
- [#6444 [CMake] Fix relocatable install patch command with Xcode generator](https://github.com/sofa-framework/sofa/pull/6444)
This fixes a configuration error on macos with XCode.
→ ready
- [#6443 [Simulation.Core] Fix: Keep a node bbox written after its creation ](https://github.com/sofa-framework/sofa/pull/6443)
The bbox data was read only in python. This fixes it. Need to review.
→ keep to review
- [#6442 [Simulation.Graph] Add tests for the node bounding box](https://github.com/sofa-framework/sofa/pull/6442)
These new tests show wrong behavior of the bbox data in the node they should be fixed by the next one.
→ closed
- [#6441 [Simulation] Replace calls to accumulateForce by vOp](https://github.com/sofa-framework/sofa/pull/6441)
Tests are failing because of a mistake that might have been fixed by #6445
→ keep to review
- [#6440 [AnimationLoop] Replace `endIntegration` with `resetVec`](https://github.com/sofa-framework/sofa/pull/6440)
This replaces the deprecated mechanism of begin and end integration. 
→ ready
- [#6438 [Framework] Fix remaining warnings](https://github.com/sofa-framework/sofa/pull/6438)
Let's get this merged then the following one (6145) before other PRs to make sure no new warning is added. 
→ ready
- [#6435 [CI] Set new python version to 3.14](https://github.com/sofa-framework/sofa/pull/6435)
NEed to wait for next release
→ postponed
- [#6431 [Diffusion] Introduce generic diffusion](https://github.com/sofa-framework/sofa/pull/6431)
Still need information on the overhead of compiling for all elements AND real review. 
→ keep to review
- [#6428 Fix CUDA MechanicalObject global vector offsets for multiple states](https://github.com/sofa-framework/sofa/pull/6428)
No answer was given.
→ wip
- [#6424 [FEM] Account for rotation matrix derivatives in tangent stiffness for CorotationalFEMForceField](https://github.com/sofa-framework/sofa/pull/6424)
Need a last review then it'll be ready.
→ keep to review
- [#6411 [Mass] Fix MeshMatrixMass totalMass when initialized from vertexMass/edgemass](https://github.com/sofa-framework/sofa/pull/6411)
Needs Hugo review, next week it'll be merged.
→ keep to review.
- [#6410 [Mass] Make MeshMatrixMass positive definite on hexahedra and quads](https://github.com/sofa-framework/sofa/pull/6410)
Wait the CI 
→ then ready
- [#6290 [FEM] Expand source term integration to non-constant sources and example](https://github.com/sofa-framework/sofa/pull/6290)
These new components are used in the V&V project, so they are validated. 
Regression could be added for the two scenes. 
They also might mirror the behavior of already existing components (like surface pressure component). But we need to check the performances before substituting them.
One issue right now with all the new devs in the FEM we now have a lot of duplicated components. It is difficult to remove the old ones, it depends on many parameters like efficiency or precision -> we need to discuss that in an STC sometimes
Add regression, wait for CI green then ready
→ ready

#### SOFAPYTHON3 PR review
- [#654 [SofaRuntime] Add missing return to non-void functions](https://github.com/sofa-framework/SofaPython3/pull/654)
Fixing non return function
→ ready
- [#653 [Bindings] Refactor Sofa.Component bindings layout](https://github.com/sofa-framework/SofaPython3/pull/653)
see technical discussion
→ keep to review
- [#652 [SofaRuntime] Add findPlugin and isPluginLoaded bindings](https://github.com/sofa-framework/SofaPython3/pull/652)
→ ready
- [#651 [CMake] Make link-time optimization of the python modules optional](https://github.com/sofa-framework/SofaPython3/pull/651)
Doing LTO for Python3 bindings take a lot of time. They are currently forced, this makes it optional. This deactivate the LTO by default. 
→ ready
- [#649 [Bindings] Add bindings for the element rotations of CorotationalFEMForceField](https://github.com/sofa-framework/SofaPython3/pull/649)
Is it possible to not copy the vector ? It would also be good to have a link to the V&V code that uses it in the PR wo people can track it. 
→ keep to review
- [#643 Transition to `buildStiffnessMatrix` over `addKToMatrix` in ForceField](https://github.com/sofa-framework/SofaPython3/pull/643)
Wait for the previous one to be merge, update the branch and wait for the CI green
→ then ready
- [#642 Full force field example in Python](https://github.com/sofa-framework/SofaPython3/pull/642)
→ ready
- [#618 Replace deprecated PYBIND11_OVERLOAD* by PYBIND11_OVERRIDE*](https://github.com/sofa-framework/SofaPython3/pull/618)
Need to update the branch then relaunch the CI
→ then ready
- [#546 Add basic support for Eigen matrices in Data](https://github.com/sofa-framework/SofaPython3/pull/546)
Need to update the branch then relaunch the CI
→ then ready

#### REGRESSION PR review
- [#148 Report an invalid filter regex as an argument error](https://github.com/sofa-framework/Regression/pull/148)
Unclear for users if it was regex or wildcard and an error was thrown at a random point of the code. Now this makes the error clearer. 
→ ready
- [#147 Return a non-zero exit code when a scene crashed](https://github.com/sofa-framework/Regression/pull/147)
→ ready
- [#146 [Legacy] Generate reference for EulerExplicitIntegrationScheme.scn due to MeshMatrixMass fix](https://github.com/sofa-framework/Regression/pull/146)
See sofa pull request
→ keep to review
- [#145 [NewReg] Generate reference for EulerExplicitIntegrationScheme.scn due to MeshMatrixMass fix](https://github.com/sofa-framework/Regression/pull/145) 
→ to be closed

#### VERIFICATION-VALIDATION PR review
- [#2 [verification] Add verification cases for the LinearSmallStrainFEMForceField](https://github.com/sofa-framework/Verification-Validation/pull/2)
Let's run the notebooks then make a small comment
→ keep to review
- [#1 [src] Introduce main verification core classes and scripts](https://github.com/sofa-framework/Verification-Validation/pull/1)
Let's run the notebooks then make a small comment
→ keep to review


#### SOFAGYM PR review
- [#67 Full migration to SOFA 26 and gymnasium](https://github.com/SofaDefrost/SofaGym/pull/67)
Lucas have tested it and it works, Alex did a macro review. This makes the project work with master. Before this the code is broken so we should accept this PR as is. 
→ ready

### PR merged within the week
#### SOFA PR merged
- [#6449 [Helper] Avoid GCC LTO internal compiler error in makeFixedSizeTypeName](https://github.com/sofa-framework/sofa/pull/6449)
- [#6437 [DefaultType] Constexpr construction of fixed-size type names](https://github.com/sofa-framework/sofa/pull/6437)
- [#6426 [LinearSystem] Contributions to the global matrix in the order of the scene graph traversal](https://github.com/sofa-framework/sofa/pull/6426)
- [#6421 [FEM] Refactor PolarDecomposition and add an affine motion fit for rotation extraction](https://github.com/sofa-framework/sofa/pull/6421)
- [#6434 [Component] Rename redisue to residual](https://github.com/sofa-framework/sofa/pull/6434)
- [#6433  [LinearSolver.Direct] BTDLinearSolver: do not clear the dense inverse at each factorization](https://github.com/sofa-framework/sofa/pull/6433)
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
- [#6334 [Core,IntegrationScheme] Replace legacy propagation by mapping-graph based propagation](https://github.com/sofa-framework/sofa/pull/6334)
- [#6381 [Constraint/Lagrangian] Replace d_index by d_indices in StopperLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/6381)
- [#6374 [Core] Simplify Data access from MultiVecId in Multi2Mapping](https://github.com/sofa-framework/sofa/pull/6374)
- [#6332 [Core] Rename `accFromF` to `solveLinearSystem` in `BaseMass`](https://github.com/sofa-framework/sofa/pull/6332)
- [#6370 [Simulation] add warnings if mapping in/out is out of the context](https://github.com/sofa-framework/sofa/pull/6370)
- [#6362 [Core] Deprecate `beginIntegration` method in `BaseMechanicalState` and its visitor](https://github.com/sofa-framework/sofa/pull/6362)
- [#6340 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6340)
- [#6377 [HyperElastic] Fix inverted Stable Neo-Hookean scene and add regression coverage](https://github.com/sofa-framework/sofa/pull/6377)

#### SOFAPYTHON3 PR merged
- [#650 [example] Update quadrature rules example with new integration schemes](https://github.com/sofa-framework/SofaPython3/pull/650)
- [#644 [Bindings] Add bindings for computeStress](https://github.com/sofa-framework/SofaPython3/pull/644)
- [#634 Bindings for quadrature data and element Jacobian](https://github.com/sofa-framework/SofaPython3/pull/634)
- [#648 Fix stubgen ](https://github.com/sofa-framework/SofaPython3/pull/648)

#### BEAMADAPTER PR merged
- [#241 [Mapping] new component : Visual Beam Mapping](https://github.com/sofa-framework/BeamAdapter/pull/241)
- [#231 [src] Add option to get the tip dof id of a beam/wire](https://github.com/sofa-framework/BeamAdapter/pull/231)

#### SOFTROBOTS.INVERSE PR merged
- [#92 Bug fix max iterations](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/92)


---

# 05/11/2026
### News
- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is still open, save your seat!
    - First +100 registered participants
    - Presenters will be contacted today in preparation of the symposium
    - First [awards contributors announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Awards)
    - First [booth holders announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Participants)
- Upcoming SOFA events
    - [Graphyz conference](https://project.inria.fr/graphyz3/program/)
    - RT Calcul Scientifique 9-10 novembre at Saclay
    - [RADI-RAF](https://www.radi-raf.org/) in Angouleme to present Tristan's work
    - SOFA Week (of course!)

### Technical discussions
- Fred merged a large PR from Alex having a ci-depends on which did not block the merge. This has to be fixed


### PR review
#### SOFA PR review
- [#6438 [Framework] Fix remaining warnings](https://github.com/sofa-framework/sofa/pull/6438)
This one needs to be updated with new warnings. And investigate morre on virtual/final changes. We need to remove the 'overriding' of pure virtual function by another pure virtual one. We shouldn't do this. 
→ wip
- [#6437 [DefaultType] Constexpr construction of fixed-size type names](https://github.com/sofa-framework/sofa/pull/6437)
WAit for macos CI
→ then ready
- [#6435 [CI] Set new python version to 3.14](https://github.com/sofa-framework/sofa/pull/6435)
Wait for next release and see with IT3D for support. 
→ keep to review
- [#6434 [Component] Rename redisue to residual](https://github.com/sofa-framework/sofa/pull/6434)
→ ready
- [#6433  [LinearSolver.Direct] BTDLinearSolver: do not clear the dense inverse at each factorization](https://github.com/sofa-framework/sofa/pull/6433)
→ ready
- [#6431 [Diffusion] Introduce generic diffusion](https://github.com/sofa-framework/sofa/pull/6431)
Need to review this and wtill need to get more informaiton to know bout the overhead of compiling everything every template explicitly
→ to review
- [#6428 Fix CUDA MechanicalObject global vector offsets for multiple states](https://github.com/sofa-framework/sofa/pull/6428)
→ wip
- [#6426 [LinearSystem] Contributions to the global matrix in the order of the scene graph traversal](https://github.com/sofa-framework/sofa/pull/6426)
→ ready
- [#6425 [LinearSystem] Add tests: the global matrix depends on the addresses of the components](https://github.com/sofa-framework/sofa/pull/6425)
→ close
- [#6421 [FEM] Refactor PolarDecomposition and add an affine motion fit for rotation extraction](https://github.com/sofa-framework/sofa/pull/6421)
→ ready
- [#6411 [Mass] Fix MeshMatrixMass totalMass when initialized from vertexMass/edgemass](https://github.com/sofa-framework/sofa/pull/6411)
We nee da review from Hugo
→ keep to review
- [#6410 [Mass] Make MeshMatrixMass positive definite on hexahedra and quads](https://github.com/sofa-framework/sofa/pull/6410)
Generate the legacy reference file 
→ then ready
- [#6381 [Constraint/Lagrangian] Replace d_index by d_indices in StopperLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/6381)
Relaunch the CI, if green 
→ then ready
- [#6377 [HyperElastic] Fix inverted Stable Neo-Hookean scene and add regression coverage](https://github.com/sofa-framework/sofa/pull/6377)
→ ready
- [#6374 [Core] Simplify Data access from MultiVecId in Multi2Mapping](https://github.com/sofa-framework/sofa/pull/6374)
Some conflicts to be solved
→ then ready 
- [#6370 [Simulation] add warnings if mapping in/out is out of the context](https://github.com/sofa-framework/sofa/pull/6370)
→ ready
- [#6340 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6340)
→ ready
- [#6334 [Core,IntegrationScheme] Replace legacy propagation by mapping-graph based propagation](https://github.com/sofa-framework/sofa/pull/6334)
Some conflicts to be solved
→ then ready
- [#6332 [Core] Rename `accFromF` to `solveLinearSystem` in `BaseMass`](https://github.com/sofa-framework/sofa/pull/6332)
Some conflicts to be solved
→ then ready
- [#6325 [CI] Use python based ci script on unix ci](https://github.com/sofa-framework/sofa/pull/6325)
→ wip 
- [#6224 [all] Lifecycle v26.12 auto-generated](https://github.com/sofa-framework/sofa/pull/6224)
→ wip
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
Take the time to take into account feedback, then ready
→ keep to review
- [#6190 [Plugins] Set SofaDistanceGrid as supported plugin](https://github.com/sofa-framework/sofa/pull/6190)
→ wip
- [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)
Conflicts to be merged so that we can quickly merge it. Hugo assigned to follow it. Based on another PR, to be merged first (with conflicts)
→ keep to review

#### SOFAPYTHON3 PR review
- [#644 [Bindings] Add bindings for computeStress](https://github.com/sofa-framework/SofaPython3/pull/644)
Trigger unit tests and take review time
→ keep to review
- [#643 Transition to `buildStiffnessMatrix` over `addKToMatrix` in ForceField](https://github.com/sofa-framework/SofaPython3/pull/643)
We should avoid showcasing the use of `addKToMatrix` in ForceField. It could be done in another PR
→ keep to review
- [#642 Full force field example in Python](https://github.com/sofa-framework/SofaPython3/pull/642)
Give the example a try, then ready by next week
→ keep to review
- [#634 Bindings for quadrature data and element Jacobian](https://github.com/sofa-framework/SofaPython3/pull/634)
Themis gives a last look at it, then ready
→ keep to review
- [#618 Replace deprecated PYBIND11_OVERLOAD* by PYBIND11_OVERRIDE*](https://github.com/sofa-framework/SofaPython3/pull/618)
Merge if CI is green
→ keep to review
- [#546 Add basic support for Eigen matrices in Data](https://github.com/sofa-framework/SofaPython3/pull/546)
pybind can bind eigen matrix/vector with numpy arrays. CI is red due to an issue at stubfile generation. Unit tests will be triggered to check and some review time by next week
→ keep to review

#### BEAMADAPTER PR review
- [#241 [Mapping] new component : Visual Beam Mapping](https://github.com/sofa-framework/BeamAdapter/pull/241)
The new mapping dynamically creates a slave MappedObject and an AdaptiveBeamMapping. This might not be visited through the MappingGraph. Check to be performed with #6334, if it fails the mapping should maybe not be a slave
→ keep to review
- [#231 [src] Add option to get the tip dof id of a beam/wire](https://github.com/sofa-framework/BeamAdapter/pull/231)
→ ready

#### REGRESSION PR review
- [#145 [NewReg] Generate reference for EulerExplicitIntegrationScheme.scn due to MeshMatrixMass fix](https://github.com/sofa-framework/Regression/pull/145)
The regression in SOFA still needs to be refactored so that each OS has its own reference. This implies adding a new action that'll generate the references for the devs. 
→ keep to review
- [#142 Add reference states for the Stable Neo-Hookean inverted-tetrahedra scene](https://github.com/sofa-framework/Regression/pull/142)
We are going to remove the regression for this scene as it behavior is not the one intended.
→ closed
- [#141 [scripts] Fix error ouput. All scenes are considered failing](https://github.com/sofa-framework/Regression/pull/141)
→ closed
- [#123 Remove SofaDistanceGrid references](https://github.com/sofa-framework/Regression/pull/123)
→ wip

#### VERIFICATION-VALIDATION PR review
- [#2 [verification] Add verification cases for the LinearSmallStrainFEMForceField](https://github.com/sofa-framework/Verification-Validation/pull/2)
Introduces the Linear validation
→ keep to review
- [#1 [src] Introduce main verification core classes and scripts](https://github.com/sofa-framework/Verification-Validation/pull/1)
Introduction of the V&V core code. It is waiting for two SOFA PR. Check the differentiation happens with simpy
→ keep to review

#### SOFADISTANCEGRID PR review
- [#2 Add regression tests files](https://github.com/sofa-framework/SofaDistanceGrid/pull/2)
→ wip

#### SOFTROBOTS.INVERSE PR review
- [#92 Bug fix max iterations](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/92)
Paul will review it
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#6413 [All] Fix remaining deprecation warnings](https://github.com/sofa-framework/sofa/pull/6413)
- [#6371 [Simulation] Reset solver after each use in PrecomputedConstraintCorrection](https://github.com/sofa-framework/sofa/pull/6371)
- [#6361 [Core] Introduce `resetVec` to deprecate `resetForce` and `resetAcc`](https://github.com/sofa-framework/sofa/pull/6361)

#### DOC PR merged
- [#230 Add documentation for CorotationalFEMForceField, RotationMethods and tangent](https://github.com/sofa-framework/doc/pull/230)
- [#229 move ODESolver to other folder to follow new design](https://github.com/sofa-framework/doc/pull/229)

#### SOFAGLFW PR merged
- [#299 [GLFW] add feature: write rendered frames](https://github.com/sofa-framework/SofaGLFW/pull/299)

#### COSSERAT PR merged
- [#189 adapt to #6281 (`addDForce`)](https://github.com/SofaDefrost/Cosserat/pull/189)
- [#192 [Painless] Add articulated rigid and fix SE3 [phi, rho] ordering in ad, BCH, and Jacobians ](https://github.com/SofaDefrost/Cosserat/pull/192)


---
# 29/10/2026
### News
- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is still open, save your seat!
    - First +80 registered participants
    - 13/15 presentations already announced
    - First [awards contributors announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Awards)
    - First [booth holders announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Participants)
- SOFA dev retreat :no_entry: 
- Social events ready for the SOFA Week
- Upcoming SOFA events
    - [Graphyz conference](https://project.inria.fr/graphyz3/program/)
    - RT Calcul Scientifique 9-10 novembre at Saclay
    - [RADI-RAF](https://www.radi-raf.org/) in Angouleme to present Tristan's work
    - SOFA Week (of course!)

### Technical discussions

- Restart SofaGym : https://github.com/SofaDefrost/SofaGym/pull/67
- [#6410 [Mass] Make MeshMatrixMass positive definite on hexahedra and quads](https://github.com/sofa-framework/sofa/pull/6410)
    - in the new NeoHookean scene, Claude noticed some issues in hexahedra and quad integration 
- [#6340 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6340)
- [#6325 [CI] Use python based ci script on unix ci](https://github.com/sofa-framework/sofa/pull/6325)
    - The system which did its reference should compare with its own
    - ideally reference per configuration, but at least one per OS (*strategy chosen*)
    - It will become complicated to add new references. An GH Action could be created to generate the reference and PR it against the regression repository
    - TODO:
        - Make sure the regression pass on unix
        - After STC we will make a mechanism to have references for each OS
        - This will require to have an action that will create new references for all os using the builders.


### PR review
#### SOFA PR review
- [#6433  [LinearSolver.Direct] BTDLinearSolver: do not clear the dense inverse at each factorization](https://github.com/sofa-framework/sofa/pull/6433)
→ 
- [#6431 [Diffusion] Introduce generic diffusion](https://github.com/sofa-framework/sofa/pull/6431) 
Introducing diffusion. It relies on base class mentioning "mechanics", this should be refactored so that it becomes agnostic from the type of physics. Having higher order elements should not be needed for diffusion (linear phenomenon) but we might still want to perform diffusion AND non-linear elasticity for the same topology, so all cases should be considered. Need to verify the true overhead of compiling everything then decide. 
→ to review
- [#6428 Fix CUDA MechanicalObject global vector offsets for multiple states](https://github.com/sofa-framework/sofa/pull/6428)
Description requested
→ keep to review
- [#6427 [Topology.Grid,Mapping.Linear] BarycentricMapperRegularGridTopology: grid resolution read once per loop](https://github.com/sofa-framework/sofa/pull/6427)
getValue was called too many times in nested loops, this fixes it. We might introduce a new getter tha doesn't check dirtyness and simply return the value to reduce such cost.  
→ ready
- [#6426 [LinearSystem] Contributions to the global matrix in the order of the scene graph traversal](https://github.com/sofa-framework/sofa/pull/6426)
Some performances issue might appear with use of long paths. Review needed on the C++ part.
→ to review
- [#6425 [LinearSystem] Add tests: the global matrix depends on the addresses of the components](https://github.com/sofa-framework/sofa/pull/6425)
Related issue [#6229](https://github.com/sofa-framework/sofa/pull/6229), the following PR [#6426](https://github.com/sofa-framework/sofa/pull/6426) fixes those unit tests
→ to be closed
- [#6421 [FEM] Refactor PolarDecomposition and add an affine motion fit for rotation extraction](https://github.com/sofa-framework/sofa/pull/6421)
Coming from the V&V project, the polar decomposition is improved by adding an affine fit. We need to review the documentation PR too and at least one more reviewer on the math introduced... 
→ to review
- [#6420 [HyperElastic] Projected Newton in HyperelasticityFEMForceField](https://github.com/sofa-framework/sofa/pull/6420)
Take comment into account then ready
→ to review
- [#6419 [CI] Use launcher for display input](https://github.com/sofa-framework/sofa/pull/6419)
→ ready
- [#6414 [All] Fix unused variable and parameter warnings](https://github.com/sofa-framework/sofa/pull/6414)
solve conflicts then ready
→ ready
- [#6413 [All] Fix remaining deprecation warnings](https://github.com/sofa-framework/sofa/pull/6413)
`#define` will be hard to detect to remove them when the visitors will be removed. Comment should be added so that we can note this in future lifecycles. We should also update the newly introduced changes #6346 in the implicit integration scripts
→ merge comment then ready
- [#6411 [Mass] Fix MeshMatrixMass totalMass when initialized from vertexMass/edgemass](https://github.com/sofa-framework/sofa/pull/6411)
→ to review
- [#6410 [Mass] Make MeshMatrixMass positive definite on hexahedra and quads](https://github.com/sofa-framework/sofa/pull/6410)
→ see technical discussions
- [#6409 [Type] Windows: dont export explicit instanciations](https://github.com/sofa-framework/sofa/pull/6409)
Comment from Fred : he thinks that Quaternions should also be inlined everywhere
→ ready
- [#6402 [All] Windows: Fix compilation with clang for MSVC](https://github.com/sofa-framework/sofa/pull/6402)
→ ready
- [#6397 remove MechanicalIdentityBlocksInJacobianVisitor](https://github.com/sofa-framework/sofa/pull/6397)
→ closed
- [#6396 remove MechanicalGetMomentumVisitor](https://github.com/sofa-framework/sofa/pull/6396)
→ closed
- [#6381 [Constraint/Lagrangian] Replace d_index by d_indices in FooterLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/6381)
Launch the scenes tests then ready.
→ keep to review
- [#6379 [IO] Clean MeshExporter](https://github.com/sofa-framework/sofa/pull/6379)
→ wip
- [#6377 [HyperElastic] Fix inverted Stable Neo-Hookean scene and add regression coverage](https://github.com/sofa-framework/sofa/pull/6377)
The scene is not working as expected from the initial PR. Current behavior does not match the original dynamics (GIF). Implementation did not include the eigen value clamping (in another PR). MeshMatrixMass should be used instead of UniformMass. ChangeLog and regression should be removed from the diff
→ keep to review
- [#6374 [Core] Simplify Data access from MultiVecId in Multi2Mapping](https://github.com/sofa-framework/sofa/pull/6374)
Compilation to be fixed (with Fred's suggestion)
→ wip
- [#6371 [Simulation] Reset solver after each use in PrecomputedConstraintCorrection](https://github.com/sofa-framework/sofa/pull/6371)
→ ready
- [#6370 [Simulation] add warnings if mapping in/out is out of the context](https://github.com/sofa-framework/sofa/pull/6370)
→ wip
- [#6362 [Core] Deprecate `beginIntegration` method in `BaseMechanicalState`](https://github.com/sofa-framework/sofa/pull/6362)
Hugo need to review it. This work could be extended to also remove the endIntegration part because it only clear a vector that oculd be performed by the integration scheme. 
→ keep to review 
- [#6361 [Core] Introduce `resetVec` to deprecate `resetForce` and `resetAcc`](https://github.com/sofa-framework/sofa/pull/6361)
Fix one spotted error in Deriv/Coord edition then ready
→ ready
- [#6358 [all] Rename `applyJ` to `applyJacobianVectorProduct`](https://github.com/sofa-framework/sofa/pull/6358)
Conflicts and compilation to be fixed.
→ wip
- [#6357 [GitHub] Update PR label checker with permissions and comments](https://github.com/sofa-framework/sofa/pull/6357)
→ ready
- [#6349 [Pixi] Add a standard environment on the newest python (3.14)](https://github.com/sofa-framework/sofa/pull/6349)
→ closed
- [#6340 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6340)
Conflict to solve
→ wip
- [#6334 [Core,IntegrationScheme] Replace legacy propagation by mapping-graph based propagation](https://github.com/sofa-framework/sofa/pull/6334)
Take the review into account, if the ci is green we can merge it.
→ keep to review
- [#6332 [Core] Rename `accFromF` to `solveLinearSystem` in `BaseMass`](https://github.com/sofa-framework/sofa/pull/6332)
Let's wait for CI
→ keep to review
- [#6325 [CI] Use python based ci script on unix ci](https://github.com/sofa-framework/sofa/pull/6325)
→ see technical discussions 
- [#6281 [Core] Explicit all input vectors in `addDForce`](https://github.com/sofa-framework/sofa/pull/6281)
Re-run the CI, to be check
→ keep to review
- [#6226 [all] Fix compilation warnings](https://github.com/sofa-framework/sofa/pull/6226)
Conflict to be solved
→ wip
- [#6224 [all] Lifecycle v26.12 auto-generated](https://github.com/sofa-framework/sofa/pull/6224)
CI is not compiling
→ wip
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
Hugo must take time
→ keep to review
- [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)
Re-run the CI and merge quicky the PR fixing warnings
→ keep to review
- [#6073 [Diffusion] Explicit MechanicalObject link](https://github.com/sofa-framework/sofa/pull/6073)
→ close


### PR merged within the week
#### SOFA PR merged
- [#6432 [Visual] Fix vertex value range in VisualMesh](https://github.com/sofa-framework/sofa/pull/6432)
- [#6346 [IntegrationScheme] Fix propagation of unknown state](https://github.com/sofa-framework/sofa/pull/6346)
- [#6405 [FEM] Enable potential energy in Hyperelastic force field and strain energy density in materials](https://github.com/sofa-framework/sofa/pull/6405)
- [#6423 [SolidMechanics] Make checkAddKToMatrix conditional in unit tests for Force Fields](https://github.com/sofa-framework/sofa/pull/6423)
- [#6337 [framework] Factor out common Data into an IterativeSolver class](https://github.com/sofa-framework/sofa/pull/6337)
- [#6404 [FEM] Port Hyperelastic material unit tests from Elasticity](https://github.com/sofa-framework/sofa/pull/6404)
- [#6430 [Core] StateVectorStorage : Fix override warnings](https://github.com/sofa-framework/sofa/pull/6430)
- [#6394 [Tests, CMake] Add dependencies in Mapping/Testing CMakeLists.txt](https://github.com/sofa-framework/sofa/pull/6394)

#### SOFAPYTHON3 PR merged
- [#647 Use only major and minor version to enable patch compatibility](https://github.com/sofa-framework/SofaPython3/pull/647)

#### SOFAGLFW PR merged
- [#305 [SofaImGui] Construct the DataWidgetFactory map on first use](https://github.com/sofa-framework/SofaGLFW/pull/305)
- [#301 Access to mapping graphs](https://github.com/sofa-framework/SofaGLFW/pull/301)
- [#289 [ImGui] User interface for Snapshot feature](https://github.com/sofa-framework/SofaGLFW/pull/289)
- [#304 Following v26.12 lifecycle](https://github.com/sofa-framework/SofaGLFW/pull/304)

#### SOFTROBOTS.INVERSE PR merged
- [#93 [ci] Fix: remove pybind11 version assignment](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/93)

----

# 15/10/2026
### News
- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is now open, save your seat!
    - First +50 registered participants
    - First [awards contributors announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Awards)
    - First [booth holders announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Participants)

### Technical discussions
- Updates Tristan: RIG staff, muscular anatomy, 
    - Potentialy go to the conference RADI with Tristan on VFX and simulation to present his extension
- [#6393 [CI] Activate new builder images](https://github.com/sofa-framework/sofa/pull/6393)
    - PR is ready
    - macos15 update
    - RegressionStateScenes: all distance mappings (non-linear mappings) have a regression with precision about 10e-6. Precision has been changed back to 10e-5. Files used for references are using only 5 digits.
    - Should we specify the OS on which the reference has been generated?
- Legacy regression should be dropped, using the new Python-based regression. Then, differentiate the regressions for each configuration.
- Ubuntu new builders added (we now have 8 builders)
- [STLIB : SofaPython3 import leads to segfault](https://github.com/SofaDefrost/STLIB/pull/141)
    - Pierre recently visited Defrost
    - Working in Montpellier as MdC
- [#6370 [Simulation] add warnings if mapping in/out is out of the context](https://github.com/sofa-framework/sofa/pull/6370)
    - Some mappings are using two inputs which one is not in the current context. In such case, this may lead to a crash (VecId from one solver is not necessarily present in other solvers)
    - PR to merge

### PR review
#### SOFA PR review
- [#6346 [IntegrationScheme] Fix propagation of unknown state](https://github.com/sofa-framework/sofa/pull/6346)
Fix problems identified by Compliance Robotics. This PR should be ready
→ keep to review
- [#6340 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6340)
Updated by Paul, should be all green
→ keep to review
- [#6334 [Core,IntegrationScheme] Replace legacy propagation by mapping-graph based propagation](https://github.com/sofa-framework/sofa/pull/6334)
Linked to the technical discussion about the mapping graph with out of the context object. The PR #6375 removes the scene which was badly designed and should be merged fist.
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#6389 Revert "[ODESolver] Add plugin autoloading for ODE compat layer"](https://github.com/sofa-framework/sofa/pull/6389)
- [#6366 [CI] Pin pybind11 version ](https://github.com/sofa-framework/sofa/pull/6366)
- [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)
- [#6390 [CI] Add the last three builders to reboot action and remove the old ones](https://github.com/sofa-framework/sofa/pull/6390)
- [#6369 [Simulation] Introduce `MappingGraphUser` class](https://github.com/sofa-framework/sofa/pull/6369)
- [#6384 [GitHub] Add 'edited' type to PR label checker workflow](https://github.com/sofa-framework/sofa/pull/6384)
- [#6391 [CI] Remove credential auth to gh](https://github.com/sofa-framework/sofa/pull/6391)
- [#6367 [CI] Fix OOT compilation for windows nightly](https://github.com/sofa-framework/sofa/pull/6367)
- [#6388 [CI] Add new builders names to the reboot action](https://github.com/sofa-framework/sofa/pull/6388)
- [#6387 [CI] Fix formating for gh auth](https://github.com/sofa-framework/sofa/pull/6387)
- [#6351 [ODESolver] Add plugin autoloading for ODE compat layer](https://github.com/sofa-framework/sofa/pull/6351)
- [#6321 [IntegrationScheme.Backward] Introduce TrapezoidalIntegrationScheme](https://github.com/sofa-framework/sofa/pull/6321)
- [#6380 [IO.Mesh] remove data members as it is used only locally](https://github.com/sofa-framework/sofa/pull/6380)
- [#6288 [Core] Explicit x vector in `getPotentialEnergy`](https://github.com/sofa-framework/sofa/pull/6288)
- [#6333 [HyperElastic] Fix OgdenMaterial spatial_dimension parameterization](https://github.com/sofa-framework/sofa/pull/6333)
- [#6330 [Core,IntegrationScheme] Mapping graph available for all explicit integration schemes](https://github.com/sofa-framework/sofa/pull/6330)
- [#6327 [Core,StateContainer] Extract vector storage from MechanicalObject](https://github.com/sofa-framework/sofa/pull/6327)
- [#6372 [Correction] Initialize links in PrecomputedConstraintCorrection](https://github.com/sofa-framework/sofa/pull/6372)
- [#6291 [Core] Explicit x and v vectors in `addForce`](https://github.com/sofa-framework/sofa/pull/6291)
- [#6365 [MultiThreading] Remove error from advice-oriented scene check](https://github.com/sofa-framework/sofa/pull/6365)
- [#6225 [FEM] Introduce higher accuracy quadrature rules](https://github.com/sofa-framework/sofa/pull/6225)
- [#6271 [LinearAlgebra] CompressedRowSparseMatrix family: Remove unused/dead code](https://github.com/sofa-framework/sofa/pull/6271)
- [#6270 [LinearAlgebra] CompressedRowSparseMatrix family: Fix problematic cases](https://github.com/sofa-framework/sofa/pull/6270)

#### CI PR merged
- [#87 Add env files for all new builders](https://github.com/sofa-framework/ci/pull/87)
- [#86 Refactor PR data fetching and function parameters](https://github.com/sofa-framework/ci/pull/86)
- [#85 Fix last errors on unix](https://github.com/sofa-framework/ci/pull/85)

#### SOFAGLFW PR merged
- [#298 [GLFW] add Offscreen rendering](https://github.com/sofa-framework/SofaGLFW/pull/298)

#### SOFA.QT PR merged
- [#32 [sofa/qt] Fix compilation with SOFA v26.06 API changes](https://github.com/sofa-framework/Sofa.Qt/pull/32)

#### COSSERAT PR merged
- [#188 adapt to #6288 (`getPotentialEnergy`)](https://github.com/SofaDefrost/Cosserat/pull/188)
- [#187 adapt to #6291 (`addForce`)](https://github.com/SofaDefrost/Cosserat/pull/187)

#### SOFTROBOTS.INVERSE PR merged
- [#88 Refactoring the interface for constraint data](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/88)

#### MODELORDERREDUCTION PR merged
- [#182 [scenes] Update scenes to be compatible with changes in SOFA regarding IntegrationScheme](https://github.com/SofaDefrost/ModelOrderReduction/pull/182)


---

# 08/10/2026
### News
- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is now open, save your seat!
    - First +50 registered participants
    - First [awards contributors announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Awards)
    - First [booth holders announced](https://www.sofa-framework.org/sofa-events/sofa-week-2026/#Participants)

### Technical discussions
- [#6340 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6340)
    - All good, just fix the conflict then ready

### PR review
#### SOFA PR review
- [#6366 [CI] Pin pybind11 version ](https://github.com/sofa-framework/sofa/pull/6366)
This solves segfault with newer version of pybind11. We want to remove Claude from co-authors.  
→ wip
- [#6365 [MultiThreading] Remove error from advice-oriented scene check](https://github.com/sofa-framework/sofa/pull/6365)
→ ready
- [#6362 [Core] Deprecate `beginIntegration` method in `BaseMechanicalState`](https://github.com/sofa-framework/sofa/pull/6362)
This PR removes some empty/dead code related to begin/end integration mechanics. It seems that the 'end' part was the only one being used for reseting external forces. It might be replaced by such a specialized visitor. Need Hugo's review on that. 
→ keep to review
- [#6361 [Core] Introduce `resetVec` to deprecate `resetForce` and `resetAcc`](https://github.com/sofa-framework/sofa/pull/6361)
Wait for the week then ready
→ keep to review
- [#6358 [all] Rename `applyJ` to `applyJacobianVectorProduct`](https://github.com/sofa-framework/sofa/pull/6358)
This renames the method applyJ. It keeps it in the base class with an internal call to the new method. It might be better to remove the 'final' keyword to avoid breaking the compilation directly and wait for the next release. 
→ keep to review
- [#6357 [GitHub] Update PR label checker with permissions and comments](https://github.com/sofa-framework/sofa/pull/6357)
We think it is preferable to have status that lock the pr when the 'based-on-previous-pr' flag is here to force the user to actively remove it and therefore merge the initial one. 
→ wip
- [#6351 [ODESolver] Add plugin autoloading for ODE compat layer](https://github.com/sofa-framework/sofa/pull/6351)
This adds a proper user-side compat layer for loading the newly introduced IntegrationScheme module.  
→ ready
- [#6349 [Pixi] Add a standard environment on the newest python (3.14)](https://github.com/sofa-framework/sofa/pull/6349)
This is not wanted and will be closed. We want to keep only one version to avoid having the euclidean product of the python version in the pixi environnements. This newer version will be pinned at one point by the new
→ closed
- [#6346 [IntegrationScheme] Fix propagation of unknown state](https://github.com/sofa-framework/sofa/pull/6346)
This PR solves unstabilites added by the new integration schemes. One remark has been made by the fact that the position where wrongly computed under non-linear mapping because of the use of a visitor linearly inegrating the velocitiy to compute the new positions under the mappings. This will be solved in future work. 
→ ready
- [#6337 [framework] Factor out common Data into an IterativeSolver class](https://github.com/sofa-framework/sofa/pull/6337)
This factorize the data interface of the iterative solvers. Relaunch the CI then ready
→ keep to review
- [#6334 [Core,IntegrationScheme] Replace legacy propagation by mapping-graph based propagation](https://github.com/sofa-framework/sofa/pull/6334)
One scene test failing to investigate
→ wip
- [#6333 [HyperElastic] Fix OgdenMaterial spatial_dimension parameterization](https://github.com/sofa-framework/sofa/pull/6333)
→ ready
- [#6332 [Core] Rename `accFromF` to `solveLinearSystem` in `BaseMass`](https://github.com/sofa-framework/sofa/pull/6332)
Give better name to AccFromF. What is really done is a linear system inversion. The implementation depends on the mass. Some regression errors
→ wip
- [#6331 [IntegrationScheme.Forward] Solve first order ODEs with Forward Euler](https://github.com/sofa-framework/sofa/pull/6331)
→ wip
- [#6330 [Core,IntegrationScheme] Mapping graph available for all explicit integration schemes](https://github.com/sofa-framework/sofa/pull/6330)
→ ready
- [#6327 [Core,StateContainer] Extract vector storage from MechanicalObject](https://github.com/sofa-framework/sofa/pull/6327)
This PR extract the memory mechanism to store the vecID from the Mechanical objects to ease the creation of new types of states.
→ ready
- [#6321 [IntegrationScheme.Backward] Introduce TrapezoidalIntegrationScheme](https://github.com/sofa-framework/sofa/pull/6321)
Fix class description
→ then ready
- [#6291 [Core] Explicit x and v vectors in `addForce`](https://github.com/sofa-framework/sofa/pull/6291)
→ ready
- [#6288 [Core] Explicit x vector in `getPotentialEnergy`](https://github.com/sofa-framework/sofa/pull/6288)
→ ready
- [#6281 [Core] Explicit all input vectors in `addDForce`](https://github.com/sofa-framework/sofa/pull/6281)
Regression to be fixed
→ keep to review
- [#6271 [LinearAlgebra] CompressedRowSparseMatrix family: Remove unused/dead code](https://github.com/sofa-framework/sofa/pull/6271)
→ ready
- [#6270 [LinearAlgebra] CompressedRowSparseMatrix family: Fix problematic cases](https://github.com/sofa-framework/sofa/pull/6270)
→ ready
- [#6269 [LinearAlgebra] CompressedRowSparseMatrix family: add unit tests on problematic cases](https://github.com/sofa-framework/sofa/pull/6269)
Waiting for the pr that fixes these tests.
→ to be closed
- [#6225 [FEM] Introduce higher accuracy quadrature rules](https://github.com/sofa-framework/sofa/pull/6225)
→ ready
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
To get updated
→ to review

#### BEAMADAPTER PR review
- [#231 [src] Add option to get the tip dof id of a beam/wire](https://github.com/sofa-framework/BeamAdapter/pull/231)
Error on regressions
→ keep to review

#### CI PR review
- [#86 Refactor PR data fetching and function parameters](https://github.com/sofa-framework/ci/pull/86)
Could use Draft PR instead of wip/to-review. Possibly involving a flag ci-do-not-build. Create a branch to test it
→ then ready

#### SOFAGLFW PR review
- [#300 Fix GLFW include path when using an installed package](https://github.com/sofa-framework/SofaGLFW/pull/300)
Activate the CI and review
→ keep to review
- [#299 [GLFW] add feature: write rendered frames](https://github.com/sofa-framework/SofaGLFW/pull/299)
To be tested (and fix the conflicts)
→ then ready
- [#298 [GLFW] add Offscreen rendering](https://github.com/sofa-framework/SofaGLFW/pull/298)
→ ready
- [#289 [ImGui] User interface for Snapshot feature](https://github.com/sofa-framework/SofaGLFW/pull/289)
One last review to be done by Lucas
→ back to wip


#### MODELORDERREDUCTION PR review
- [#182 [scenes] Update scenes to be compatible with changes in SOFA regarding IntegrationScheme](https://github.com/SofaDefrost/ModelOrderReduction/pull/182)
→ ready

### PR merged within the week
#### SOFA PR merged
- [#6364 [Simulation] Deprecate MechanicalAccumulateJacobian](https://github.com/sofa-framework/sofa/pull/6364)
- [#6363 [Simulation] Remove redundant override](https://github.com/sofa-framework/sofa/pull/6363)
- [#6317 [GUI.Batch] Remove duplicated speed result](https://github.com/sofa-framework/sofa/pull/6317)
- [#6360 [Core] Fix wrong deprecation macro](https://github.com/sofa-framework/sofa/pull/6360)
- [#6354 [CI] Force shipping of tight inclusion inbinaries & fix GTest link in pixi](https://github.com/sofa-framework/sofa/pull/6354)
- [#6359 [GitHub] Add permissions for CI build handling](https://github.com/sofa-framework/sofa/pull/6359)
- [#6347 [Helper] ConsoleMessageHandler: restore stderr only for Error and above](https://github.com/sofa-framework/sofa/pull/6347)
- [#6345 [framework] Update TracyMessageHanlder with template method pattern](https://github.com/sofa-framework/sofa/pull/6345)
- [#6344 [CI] Add regression app for pixi nightly](https://github.com/sofa-framework/sofa/pull/6344)
- [#6352 [framework] Fix incorrect scaling of the rhs in 1st order integration](https://github.com/sofa-framework/sofa/pull/6352)
- [#6356 [GitHub] Fix label checker](https://github.com/sofa-framework/sofa/pull/6356)
- [#6328 [IntegrationScheme] Call `setImplicit` in explicit integration schemes base class](https://github.com/sofa-framework/sofa/pull/6328)
- [#6342 [Core] Remove CRSMultiMatrixAccessor](https://github.com/sofa-framework/sofa/pull/6342)
- [#6312 [Core] Deprecate propagate methods](https://github.com/sofa-framework/sofa/pull/6312)
- [#6338 [Simulation] Fix wrong deprecation macro](https://github.com/sofa-framework/sofa/pull/6338)

#### SOFAPYTHON3 PR merged
- [#637 Apply Changes from SOFA PR6295](https://github.com/sofa-framework/SofaPython3/pull/637)

#### CI PR merged
- [#83 Add new label forcing builder](https://github.com/sofa-framework/ci/pull/83)

#### SOFAGLFW PR merged
- [#297 Fix runSofaGLFW crash and update](https://github.com/sofa-framework/SofaGLFW/pull/297)

#### SOFTROBOTS PR merged
- [#350 [constraint] Refactoring the interface for constraint data](https://github.com/SofaDefrost/SoftRobots/pull/350)


---


# 01/10/2026
### News
- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is now open, save your seat!
    - First +45 registered participants
    - First awards contributors (Vlad)
- Kick-off SOFA 2030
- MICCAI 2026 in Strasbourg



### Technical discussion
- Regressions on Windows: still about 30 of them not passing
    - New references were generated by Erik
    - Crash issue on the binding of Mapping
    - Possibly PyBind11 issues with Windows and Pixi
- Compliance Robotics updates
    - Prototyping their own CI with python built-in
    - EulerImplicitSolver breaking inverse solver: lambdas are now forces and no more impulses


### PR review
#### SOFA PR review
- [#6315 [LinearSolver] Fix out-of-bounds write in parallel J M^-1 J^T](https://github.com/sofa-framework/sofa/pull/6315)
→ ready
- [#6312 [Core] Deprecate propagate methods](https://github.com/sofa-framework/sofa/pull/6312)
Check if the right DEPRECATED macro is being used then ready
→ keep to review
- [#6304 [ForceField] Fix stream functions for some ForceField](https://github.com/sofa-framework/sofa/pull/6304)
To review !!!
→ keep to review
- [#6291 [Core] Explicit x and v vectors in `addForce`](https://github.com/sofa-framework/sofa/pull/6291)
→ keep to review
- [#6288 [Core] Explicit x vector in `getPotentialEnergy`](https://github.com/sofa-framework/sofa/pull/6288)
→ keep to review
- [#6281 [Core] Explicit all input vectors in `addDForce`](https://github.com/sofa-framework/sofa/pull/6281)
The PR in Cosserat has not been taken into account, restart CI, when green it is ready to be merged
→ keep to review
- [#6271 [LinearAlgebra] CompressedRowSparseMatrix family: Remove unused/dead code](https://github.com/sofa-framework/sofa/pull/6271)
Remove Claude from contributors then ready
→ keep to review
- [#6270 [LinearAlgebra] CompressedRowSparseMatrix family: Fix problematic cases](https://github.com/sofa-framework/sofa/pull/6270)
Fine but depends on #6269 then ready
→ keep to review
- [#6269 [LinearAlgebra] CompressedRowSparseMatrix family: add unit tests on problematic cases](https://github.com/sofa-framework/sofa/pull/6269)
Update comments to make them meaningful then ready
→ keep to review
- [#6225 [FEM] Introduce higher accuracy quadrature rules](https://github.com/sofa-framework/sofa/pull/6225)
→ keep to review
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
→ keep to review
- [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)
Take last review into account 
→ then ready

#### SOFAPYTHON3 PR review
- [#623 fix after #6162](https://github.com/sofa-framework/SofaPython3/pull/623)
→ back to wip

#### BEAMADAPTER PR review
- [#231 [src] Add option to get the tip dof id of a beam/wire](https://github.com/sofa-framework/BeamAdapter/pull/231)
This PR is used to test
→ keep to review

#### REGRESSION PR review
- [#123 Remove SofaDistanceGrid references](https://github.com/sofa-framework/Regression/pull/123)
:warning: conflicts
→ keep to review

#### SOFTROBOTS PR review
- [#350 [constraint] Refactoring the interface for constraint data](https://github.com/SofaDefrost/SoftRobots/pull/350)
Same as SoftRobots.Inverse
→ ready

#### SOFTROBOTS.INVERSE PR review
- [#88 Refactoring the interface for constraint data](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/88)
Refactoring the interface for data constraint values (delta and lambda) which do have some specific names in different constraints. Each constraint code was redefining these data.
→ ready

### PR merged within the week
#### SOFA PR merged
- [#6336 [CI] Fix nightly binaries generation for windows](https://github.com/sofa-framework/sofa/pull/6336)
- [#6326 [CI] activate nightly binaries](https://github.com/sofa-framework/sofa/pull/6326)
- [#6320 [Simulation] Remove redundant definition](https://github.com/sofa-framework/sofa/pull/6320)
- [#6300 [Simulation.Core] Differential operations](https://github.com/sofa-framework/sofa/pull/6300)
- [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
- [#6319 [CI] Update pixi based ci for windows](https://github.com/sofa-framework/sofa/pull/6319)
- [#6335 [IntegrationScheme] Remove artifact from old solution for bwd compat for ODE](https://github.com/sofa-framework/sofa/pull/6335)
- [#6322 [All] Fix some scenes](https://github.com/sofa-framework/sofa/pull/6322)
- [#6324 [ODESolver] Fix OOT compilation for ODESolvers](https://github.com/sofa-framework/sofa/pull/6324)
- [#6294 [examples] Validation: beam extension/compression](https://github.com/sofa-framework/sofa/pull/6294)
- [#6316 [Helper] MeshOBJ: fix material name fetch](https://github.com/sofa-framework/sofa/pull/6316)
- [#6310 [Framwork] Fix 'unused' warnings (and some others)](https://github.com/sofa-framework/sofa/pull/6310)

#### SOFAPYTHON3 PR merged
- [#615 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/SofaPython3/pull/615)

#### BEAMADAPTER PR merged
- [#232 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/BeamAdapter/pull/232)
- [#236 [InterventionalRadiologyController] Fix various potential bugs](https://github.com/sofa-framework/BeamAdapter/pull/236)

#### DOC PR merged
- [#228 Update tutorial year and video iframe](https://github.com/sofa-framework/doc/pull/228)

#### CI PR merged
- [#81 Final jenkins 2 GitHub migration](https://github.com/sofa-framework/ci/pull/81)
- [#82 Update getSofaNightly script](https://github.com/sofa-framework/ci/pull/82)

#### SOFAGLFW PR merged
- [#283 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/SofaGLFW/pull/283)

#### REGRESSION PR merged
- [#114 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/Regression/pull/114)

#### REGISTRATION PR merged
- [#35 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/Registration/pull/35)

#### PLUGINEXAMPLE PR merged
- [#23 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/PluginExample/pull/23)

#### SOFASPHFLUID PR merged
- [#22 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/SofaSphFluid/pull/22)

#### CSPARSESOLVERS PR merged
- [#8 Apply changes from SOFA PR #6117](https://github.com/sofa-framework/CSparseSolvers/pull/8)

#### SOFAIMPLICITFIELD PR merged
- [#4 Fix required plugins in some scenes](https://github.com/sofa-framework/SofaImplicitField/pull/4)

#### SOFTROBOTS PR merged
- [#346 Apply changes from SOFA PR #6117](https://github.com/SofaDefrost/SoftRobots/pull/346)

#### SOFTROBOTS.INVERSE PR merged
- [#86 Apply changes from SOFA PR #6117](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/86)

#### MODELORDERREDUCTION PR merged
- [#176 Apply changes from SOFA PR #6117](https://github.com/SofaDefrost/ModelOrderReduction/pull/176)


---
# 24/09/2026


Present: Paul Baksic, Alexandre Bilger, Lucas Burel, Erik Pernod, Frederick Roy, Themis Skamagkis, Hugo Talbot

### News
- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is now open, save your seat!

### Technical discussions
- Update on Windows CI. TODOs were:
    - Python scripts are now implemented. It is currently being tested
    - Regressions do not match yet exactly, some remaining work to do
    - Nightly binary is an remaining important task. Later we will need to migrate the binary based plugin ci into conda-based CI using our own forge.
- Key events are somehow broken since we use the CTRL+SHIFT (numerical pad)
    - This was because of the differenciation between the gui interaction and keyboard events
    - An odea would be to add a mode in the GUI 'interaction' and 'visualization', one throwing event and the other one interaction with the GUI


### PR review
#### SOFA PR review
- [#6300 [Simulation.Core] Differential operations](https://github.com/sofa-framework/sofa/pull/6300)
→ ready
- [#6295 [runSofa] Main: add an option "quiet" , ignoring info messages at start-up](https://github.com/sofa-framework/sofa/pull/6295)
This option could be considered as a new Log category (`[LOG]` in opposite to `[INFO]`)
→ ready
- [#6294 [examples] Validation: beam extension/compression](https://github.com/sofa-framework/sofa/pull/6294)
→ ready
- [#6291 [Core] Explicit x and v vectors in `addForce`](https://github.com/sofa-framework/sofa/pull/6291)
→ keep to review 
- [#6288 [Core] Explicit x vector in `getPotentialEnergy`](https://github.com/sofa-framework/sofa/pull/6288)
→ keep to review 
- [#6281 [Core] Explicit all input vectors in `addDForce`](https://github.com/sofa-framework/sofa/pull/6281)
Approved. Some unit tests failing (maybe Cosserat related)
→ keep to review
- [#6271 [LinearAlgebra] CompressedRowSparseMatrix family: Remove unused/dead code](https://github.com/sofa-framework/sofa/pull/6271)
Same
→ keep to review
- [#6270 [LinearAlgebra] CompressedRowSparseMatrix family: Fix problematic cases](https://github.com/sofa-framework/sofa/pull/6270)
Paul would like to take some review time
→ keep to review
- [#6269 [LinearAlgebra] CompressedRowSparseMatrix family: add unit tests on problematic cases](https://github.com/sofa-framework/sofa/pull/6269)
Review first #6270
→ keep to review
- [#6225 [FEM] Introduce higher accuracy quadrature rules](https://github.com/sofa-framework/sofa/pull/6225)
Review needed especially for the quadrature rules
→ keep to review
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
Review needed here too starting with [#6225](https://github.com/sofa-framework/sofa/pull/6225)
→ keep to review
- [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)
Review needed, final reviews with Alex to come
→ keep to review
- [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
→ ready :heart_decoration: 

#### BEAMADAPTER PR review
- [#236 [InterventionalRadiologyController] Fix various potential bugs](https://github.com/sofa-framework/BeamAdapter/pull/236)
→ ready
- [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)
Erik will take over
→ keep to review

#### DOC PR review
- [#228 Update tutorial year and video iframe](https://github.com/sofa-framework/doc/pull/228)
→ ready
- [#227 New integration schemes - new doc ! ](https://github.com/sofa-framework/doc/pull/227)
→ keep to review

#### CI PR review
- [#81 Final jenkins 2 GitHub migration](https://github.com/sofa-framework/ci/pull/81)
Still WIP. This PR introduces all the Python-based scripts
→ keep to review

#### SOFAGLFW PR review
- [#299 [GLFW] add feature: write rendered frames](https://github.com/sofa-framework/SofaGLFW/pull/299)
Same here
→ keep to review
- [#298 [GLFW] add Offscreen rendering](https://github.com/sofa-framework/SofaGLFW/pull/298)
Same here
→ keep to review
- [#297 Fix runSofaGLFW crash and update](https://github.com/sofa-framework/SofaGLFW/pull/297)
Hugo will test it and then ready
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#6318 [CI] Simple clean of the build action](https://github.com/sofa-framework/sofa/pull/6318)
- [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)
- [#6276 [Type] Mat: Fix {add,sub}Transposed() self-aliasing calls](https://github.com/sofa-framework/sofa/pull/6276)
- [#6307 [Hyperelastic] Support von mises stress in HyperelasticMaterial](https://github.com/sofa-framework/sofa/pull/6307)
- [#6309 [Framework] Events: remove deprecation warnings](https://github.com/sofa-framework/sofa/pull/6309)
- [#6299 [Simulation.Core] RequiredPlugin: Clarify "no component registered" warning](https://github.com/sofa-framework/sofa/pull/6299)
- [#6266 [Core] Merge Context into BaseContext](https://github.com/sofa-framework/sofa/pull/6266)
- [#6261 [Simulation] Remove DAGSimulation](https://github.com/sofa-framework/sofa/pull/6261)
- [#6311 [framework] Add TypeInfo for MatSym](https://github.com/sofa-framework/sofa/pull/6311)
- [#6313 [Framework] Clean empty TypeInfo_*.cpp files](https://github.com/sofa-framework/sofa/pull/6313)
- [#6191 [Plugins] Set Cosserat as supported plugin](https://github.com/sofa-framework/sofa/pull/6191)

#### SOFAPYTHON3 PR merged
- [#636 Apply changes from PR #6266](https://github.com/sofa-framework/SofaPython3/pull/636)
- [#635 Apply changes from #6261](https://github.com/sofa-framework/SofaPython3/pull/635)

#### BEAMADAPTER PR merged
- [#239 Apply changes from PR #6261](https://github.com/sofa-framework/BeamAdapter/pull/239)

#### SOFAGLFW PR merged
- [#296 Apply changes from PR #6261](https://github.com/sofa-framework/SofaGLFW/pull/296)

#### REGRESSION PR merged
- [#139 Fix error handling for sofa](https://github.com/sofa-framework/Regression/pull/139)
- [#136 Error logs are written in stderr](https://github.com/sofa-framework/Regression/pull/136)
- [#137 Add topology tests in script](https://github.com/sofa-framework/Regression/pull/137)
- [#132 Refacto logging ](https://github.com/sofa-framework/Regression/pull/132)

#### SOFTROBOTS PR merged
- [#352 Apply changes from PR #6261](https://github.com/SofaDefrost/SoftRobots/pull/352)

#### SOFTROBOTS.INVERSE PR merged
- [#90 Apply changes from PR #6261](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/90)

#### MODELORDERREDUCTION PR merged
- [#181 Apply changes from PR #6261](https://github.com/SofaDefrost/ModelOrderReduction/pull/181)


---


# 17/09/2026

Present: Paul Baksic, Lucas Burel, Erik Pernod, Frederick Roy, Themis Skamagkis

### News
- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is now open, save your seat!
- The consortium is present at the RoboSim conference organized by Google DeepMind in London

### Technical discussions
- Currently in tunnel for the windows CI
    - Generated the transcripted SceneTests python scripts and UnitTests
    - Refactorized some of the Regression scripts. Still some important TODOs:
        - Regression on Topology
        - Make sure mapped states are taken into account

### PR review
#### SOFA PR review
- [#6310 [Framwork] Fix 'unused' warnings (and some others)](https://github.com/sofa-framework/sofa/pull/6310)
→ ready
- [#6309 [Framework] Events: remove deprecation warnings](https://github.com/sofa-framework/sofa/pull/6309)
→ ready
- [#6307 [Hyperelastic] Support von mises stress in HyperelasticMaterial](https://github.com/sofa-framework/sofa/pull/6307)
→ ready
- [#6304 [ForceField] Fix stream functions for some ForceField](https://github.com/sofa-framework/sofa/pull/6304)
Take reviews into account 
→ keep to review
- [#6300 [Simulation.Core] Differential operations](https://github.com/sofa-framework/sofa/pull/6300)
→ ready
- [#6299 [Simulation.Core] RequiredPlugin: Clarify "no component registered" warning](https://github.com/sofa-framework/sofa/pull/6299)
→ ready
- [#6295 [runSofa] Main: add an option "quiet" , ignoring info messages at start-up](https://github.com/sofa-framework/sofa/pull/6295)
Take the reviews into account 
→ then ready
- [#6294 [examples] Validation: beam extension/compression](https://github.com/sofa-framework/sofa/pull/6294)
Might be added as a regression test in future PR
→ ready
- [#6291 [Core] Explicit x and v vectors in `addForce`](https://github.com/sofa-framework/sofa/pull/6291)
→ keep to review
- [#6288 [Core] Explicit x vector in `getPotentialEnergy`](https://github.com/sofa-framework/sofa/pull/6288)
Ci needs to be fixed, we can do more review in the mean time.
→ keep to review
- [#6281 [Core] Explicit all input vectors in `addDForce`](https://github.com/sofa-framework/sofa/pull/6281)
Ci needs to be fixed, we can do more review in the mean time. This PR is wanted because it fixed some current limitation
→ keep to review
- [#6276 [Type] Mat: Fix {add,sub}Transposed() self-aliasing calls](https://github.com/sofa-framework/sofa/pull/6276)
This PR fixes old bugs in matrix functions. 
→ ready
- [#6271 [LinearAlgebra] CompressedRowSparseMatrix family: Remove unused/dead code](https://github.com/sofa-framework/sofa/pull/6271)
Need real review
→ keep to review
- [#6270 [LinearAlgebra] CompressedRowSparseMatrix family: Fix problematic cases](https://github.com/sofa-framework/sofa/pull/6270)
Need real review
→ keep to review
- [#6269 [LinearAlgebra] CompressedRowSparseMatrix family: add unit tests on problematic cases](https://github.com/sofa-framework/sofa/pull/6269)
Add unit tests that are currently failing (like crashes. The following PR are fixing those)
→ keep to review
- [#6266 [Core] Merge Context into BaseContext](https://github.com/sofa-framework/sofa/pull/6266)
Wait for the CI
→ then ready
- [#6261 [Simulation] Remove DAGSimulation](https://github.com/sofa-framework/sofa/pull/6261)
Some commits where made since last week
→ ready 
- [#6226 [all] Fix compilation warnings](https://github.com/sofa-framework/sofa/pull/6226)
Take review into account and solfve merge conflict. NEed to be merge soon because a lot of merging issue might arise.
→ keep to review
- [#6225 [FEM] Introduce higher accuracy quadrature rules](https://github.com/sofa-framework/sofa/pull/6225)
Whanges has been made since the merge of the PR on higher order elements to factorize codes. It is now ready for last reviews from our FEM guys. One last unit test is failing because a tolerance is small. 
→ keep to review
- [#6224 [all] Lifecycle v26.12 auto-generated](https://github.com/sofa-framework/sofa/pull/6224)
PR is broken, need fix
→ wip
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
Wait for reviews from Hugo and Alex and the merge of the PR it is based on
→ keep to review
- [#6191 [Plugins] Set Cosserat as supported plugin](https://github.com/sofa-framework/sofa/pull/6191)
Wait for the CI
→ then ready
- [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)
Waiting for approval then ready
→ keep to review
- [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)
Wait for the CI 
→ then ready
- [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
Will need to regenerate the regression tests for one scene that has been broken by master
→ keep to review


#### SOFAPYTHON3 PR review
- [#634 Bindings for quadrature data and element Jacobian](https://github.com/sofa-framework/SofaPython3/pull/634)
Now scene test has been added. Waiting for the sofa PR to be merged
→ keep to review

#### BEAMADAPTER PR review
- [#236 [InterventionalRadiologyController] Fix various potential bugs](https://github.com/sofa-framework/BeamAdapter/pull/236)
Erik will merge it after his final review
→ ready

#### REGRESSION PR review
- [#136 Error logs are written in stderr](https://github.com/sofa-framework/Regression/pull/136)
Need rebase
→ wip
- [#130 No mstate in scene is forbidden](https://github.com/sofa-framework/Regression/pull/130)
Need ot be fixed after the PR on errors has been merged
→ wip

### PR merged within the week
#### SOFA PR merged
- [#6283 [Core] Merge TMultiVec and its specialization for V_ALL](https://github.com/sofa-framework/sofa/pull/6283)
- [#6289 [FEM.Elastic] Test the class `LinearSmallStrainFEMForceField` for linear tetrahedra](https://github.com/sofa-framework/sofa/pull/6289)
- [#6308 [Elastic] Add element space parameter in VonMisesStress](https://github.com/sofa-framework/sofa/pull/6308)
- [#6262 [Example] Add a scene checking the projection of mapped matrices](https://github.com/sofa-framework/sofa/pull/6262)
- [#6258 [LinearSolver.Direct] EigenDirectSparseSolver: Fix out-of-bounds read on matrices with empty rows](https://github.com/sofa-framework/sofa/pull/6258)
- [#6257 [LinearSystem] MatrixProjectionMethod : add checks while adding to GlobalMatrix (in debug)](https://github.com/sofa-framework/sofa/pull/6257)
- [#6227 [LinearSolver.Direct] BTDLinearSolver::partial_solve: fix members initialization/bad values](https://github.com/sofa-framework/sofa/pull/6227)
- [#6223 [Constraint][Correction] Enable PrecomputedConstraintCorrection to operate with preconditioned systems](https://github.com/sofa-framework/sofa/pull/6223)
- [#6306 [Scenes] Fix all required plugins in scenes](https://github.com/sofa-framework/sofa/pull/6306)

#### SOFAPYTHON3 PR merged
- [#639 Fix required plugins related errors](https://github.com/sofa-framework/SofaPython3/pull/639)
- [#638 [Example] Fix emptyDataEngine method declaration](https://github.com/sofa-framework/SofaPython3/pull/638)

#### REGRESSION PR merged
- [#135 Each error message that should also return should be considered as a failure](https://github.com/sofa-framework/Regression/pull/135)
- [#133 Fix comparison that might alway return true after some timestep](https://github.com/sofa-framework/Regression/pull/133)
- [#134 Fix error by dof](https://github.com/sofa-framework/Regression/pull/134)
- [#131 Epsilon cannot be non finite](https://github.com/sofa-framework/Regression/pull/131)
- [#129 Flag --input can be passed multiple times](https://github.com/sofa-framework/Regression/pull/129)
- [#128 Considere non finite values as failures](https://github.com/sofa-framework/Regression/pull/128)
- [#127 [Regression] Add references for PrecomputedConstraintCorrection](https://github.com/sofa-framework/Regression/pull/127)
- [#122 [Python] Parallelize regression {compare|write} processes](https://github.com/sofa-framework/Regression/pull/122)

#### CGALPLUGIN PR merged
- [#45 [ci] Fix workflow to not automatically create release on push on fork](https://github.com/sofa-framework/CGALPlugin/pull/45)

#### SOFAIMPLICITFIELD PR merged
- [#2 Add vectorized version of the getValue function in ScalarField.](https://github.com/sofa-framework/SofaImplicitField/pull/2)


---

# 10/09/2026

Present: Paul Baksic, Alexandre Bilger, Lucas Burel, Erik Pernod, Frederick Roy, Themis Skamagkis, Hugo Talbot

### News

- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is now open, save your seat!


### Technical discussions
- Issues on GitHub actions: possibly linked to authentification (token-based request). Some issues still take place, to be investigated further. Workaround using http1 will be tested.

### PR review
#### SOFA PR review
- [#6262 [Example] Add a scene checking the projection of mapped matrices](https://github.com/sofa-framework/sofa/pull/6262)
Wait for CI then ready
→ ready
- [#6261 [Simulation] Remove DAGSimulation](https://github.com/sofa-framework/sofa/pull/6261)
Quite a large PR introducing the MainSimulation. This PR is a step towards deleting the singleton
→ ready
- [#6258 [LinearSolver.Direct] EigenDirectSparseSolver: Fix out-of-bounds read on matrices with empty rows](https://github.com/sofa-framework/sofa/pull/6258)
→ ready
- [#6257 [LinearSystem] MatrixProjectionMethod : add checks while adding to GlobalMatrix (in debug)](https://github.com/sofa-framework/sofa/pull/6257)
→ ready
- [#6227 [LinearSolver.Direct] BTDLinearSolver::partial_solve: fix members initialization/bad values](https://github.com/sofa-framework/sofa/pull/6227)
→ ready
- [#6226 [all] Fix compilation warnings](https://github.com/sofa-framework/sofa/pull/6226)
Take review into account 
→ wip
- [#6225 [FEM] Introduce higher accuracy quadrature rules](https://github.com/sofa-framework/sofa/pull/6225)
Compilation is failing
→ keep to review
- [#6224 [all] Lifecycle v26.12 auto-generated](https://github.com/sofa-framework/sofa/pull/6224)
CI failing
→ wip
- [#6223 [Constraint][Correction] Enable PrecomputedConstraintCorrection to operate with preconditioned systems](https://github.com/sofa-framework/sofa/pull/6223)
Strange crash in the regression test of Beam_FEM unrelated to this PR
→ ready
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
This PR is now based on #6225 which is failing. In the meantime, this PR must be further reviewed and discussed in the V&V scope
→ keep to review
- [#6191 [Plugins] Set Cosserat as supported plugin](https://github.com/sofa-framework/sofa/pull/6191)
Work done on scenes, let's check on Windows + ask Younes whether there is any ongoing work
→ keep to review
- [#6190 [Plugins] Set SofaDistanceGrid as supported plugin](https://github.com/sofa-framework/sofa/pull/6190)
To be done after CI update
→ wip
- [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)
Some final fixes will be added then it should be ready
→ keep to review
- [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
Waiting for reviews
→ keep to review

#### SOFAPYTHON3 PR review
- [#639 Fix required plugins related errors](https://github.com/sofa-framework/SofaPython3/pull/639)
→ ready
- [#638 [Example] Fix emptyDataEngine method declaration](https://github.com/sofa-framework/SofaPython3/pull/638)
→ ready
- [#634 Bindings for quadrature data and element Jacobian](https://github.com/sofa-framework/SofaPython3/pull/634)
Waiting for an example using the bindings
→ keep to review

#### BEAMADAPTER PR review
- [#236 [InterventionalRadiologyController] Fix various potential bugs](https://github.com/sofa-framework/BeamAdapter/pull/236)
Comments using AI sometimes include information relative to the previous code or prompt-discussion. Let's be careful with it.
→ keep to review then ready
- [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)
Contact the author again
→ keep to review

#### REGRESSION PR review
- [#122 [Python] Parallelize regression {compare\|write} processes](https://github.com/sofa-framework/Regression/pull/122)
Paul will start to use this script in order to have a unified way to visualize logs and to manage threads. This PR could be merged and the work on CI will rework possibly it subsequently.
→ ready

#### CGALPLUGIN PR review
- [#45 [ci] Fix workflow to not automatically create release on push on fork](https://github.com/sofa-framework/CGALPlugin/pull/45)
→ ready


#### SOFAIMPLICITFIELD PR review
- [#2 Add vectorized version of the getValue function in ScalarField.](https://github.com/sofa-framework/SofaImplicitField/pull/2)
→ ready

### PR merged within the week
#### SOFA PR merged
- [#6305 [Simulation] Deprecate dead code](https://github.com/sofa-framework/sofa/pull/6305)
- [#6302 [all] Remove unused includes](https://github.com/sofa-framework/sofa/pull/6302)
- [#6301 [Simulation] Move events in the dedicated folder](https://github.com/sofa-framework/sofa/pull/6301)
- [#6282 [Core] Merge 8 template specializations into 1](https://github.com/sofa-framework/sofa/pull/6282)
- [#6303 [CI] Fix fetching in cmake configuration](https://github.com/sofa-framework/sofa/pull/6303)
- [#6206 [FEM.HyperElastic] Integration of hyperelasticity from Elasticity plugin to SOFA](https://github.com/sofa-framework/sofa/pull/6206)
- [#6287 [Core] MultiVecId tests](https://github.com/sofa-framework/sofa/pull/6287)
- [#6286 [Core] Complete unit test suite for VecId](https://github.com/sofa-framework/sofa/pull/6286)
- [#6297 [CI] Fix fetching failing ](https://github.com/sofa-framework/sofa/pull/6297)
- [#6296 [GitHub] Update CONTRIBUTING about LLM](https://github.com/sofa-framework/sofa/pull/6296)
- [#6293 [examples] Add Von Mises stress in Validation/cantilever_beam examples](https://github.com/sofa-framework/sofa/pull/6293)
- [#6216 [FEM] Compute and draw von Mises stress](https://github.com/sofa-framework/sofa/pull/6216)
- [#6275 [Type] Mat: Fix invertMatrix self-aliasing bug in Mat2x2/Mat3x3](https://github.com/sofa-framework/sofa/pull/6275)
- [#6260 [Simulation] Mapping graph: restrict construction of edges between groups and mappings](https://github.com/sofa-framework/sofa/pull/6260)
- [#6259 [Sofa.Simulation.Core] MappingGraph: fix memory leak in from parent/child shared_ptr cycle](https://github.com/sofa-framework/sofa/pull/6259)
- [#6264 [Mass] Support matrix lumping in FEMMass](https://github.com/sofa-framework/sofa/pull/6264)
- [#6228 [FEM] Implement getPotentialEnergy for Linear & Corotational FEMForceField](https://github.com/sofa-framework/sofa/pull/6228)
- [#6172 [Core] Second-order elements (physics, visualization)](https://github.com/sofa-framework/sofa/pull/6172)
- [#6256 [LinearSystem] MatrixProjectionMethod: Fix out-of-bounds matrix writes](https://github.com/sofa-framework/sofa/pull/6256)

#### SOFAGLFW PR merged
- [#292 Introduce clamped scalar ensuring value not outside bounds](https://github.com/sofa-framework/SofaGLFW/pull/292)

#### REGRESSION PR merged
- [#126 Update regression due to PR6256 (MatrixProjectionMethod fix)](https://github.com/sofa-framework/Regression/pull/126)

#### COSSERAT PR merged
- [#186 [painless] migrate staggered scenes to tutorials/advanced/staggered/](https://github.com/SofaDefrost/Cosserat/pull/186)
- [#185 Painless/ci ignore legacy examples](https://github.com/SofaDefrost/Cosserat/pull/185)


--- 


# 03/09/2026

Present: Paul Baksic, Alexandre Bilger, Lucas Burel, Erik Pernod, Frederick Roy, Themis Skamagkis, Hugo Talbot
 

### News

- Registration for the [SOFA Week 2026](https://www.sofa-framework.org/sofa-events/sofa-week-2026/) is now open, save your seat!
- InfinyTech3D has been awarded the project funding for V&V on SOFA
- New items on the SOFA plugin page:
    - [Cushion](https://www.sofa-framework.org/applications/plugins/cushion-soft-robotics-simulation-in-grasshopper/)
    - [PiecewiseElasticity](https://www.sofa-framework.org/applications/plugins/piecewiseelasticity/)


### Technical discussions

- Policy regarding AI
    - PR AI-authored: requires a manual decription of what the PR is doing and technical choices, as well as the points where the changes are unclear for the author
    - Review AI-aided: requires a priori analysis from the reviewer before posting it (might add a note at the end explaining his understanding)
    - If no one understand the PR we should put more stress on the unit tests and they need to be understood
    - Paul and Hugo will produce a file summarizing those rules. 
- [#6230 Memory leak](https://github.com/sofa-framework/sofa/issues/6230)
    - Fixed in PR [#6259](https://github.com/sofa-framework/sofa/issues/6259)


### PR review
#### SOFA PR review
- [#6206 [FEM.HyperElastic] Integration of hyperelasticity from Elasticity plugin to SOFA](https://github.com/sofa-framework/sofa/pull/6206)
Reviews from Claude showed that an issue is present in case of embedded elements (element from smaller dimension than the 3D space). It leads to null determinant of the deformation gradient (due to rank deficiency). You need to manipulate other tensors than the classical ones which is not wanted.
→ keep to review    
- [#6196 [FEM] Add component for source term integration based on new FEM framework - constant source terms](https://github.com/sofa-framework/sofa/pull/6196)
→ keep to review
- [#6172 [Core] Second-order elements (physics, visualization)](https://github.com/sofa-framework/sofa/pull/6172)
Part of this PR needs some rework for some elements (prisms pyramids). So these parts will be pruned then the PR should be ready once it has been validated through V&V by IT3D.  
→ keep to review
- [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)
Feature works on 90% of the SOFA scenes. Remains to fix an issue on the Links. Adding a Python example would be nice, with a regression. An ongoing branch is investigating the coverage of member variables (no Data).
→ keep to review
- [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
All comments from Claude Fable are taken into account. Some part of the review pointed critical points, interesting ones and useless ones. Review is now expected within the next two weeks, just looking within Sofa/Component/IntegrationScheme
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#6285 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6285)
- [#6267 [Type] UnitTest: use EXPECT_DOUBLE_EQ as advised for Matrix:trace() test](https://github.com/sofa-framework/sofa/pull/6267)
- [#6268 [LinearAlgebra] Unittests: increase the epsilon for tests with SparseMatrix](https://github.com/sofa-framework/sofa/pull/6268)
- [#6280 [Simulation] Deprecate MechanicalGetNonDiagonalMassesCountVisitor](https://github.com/sofa-framework/sofa/pull/6280)
- [#6279 [Simulation] Clean identical overriden methods in visitors](https://github.com/sofa-framework/sofa/pull/6279)
- [#6217 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6217)
- [#5969 [Collision] Set Data & Links to public in Collision models. Adopt state accessor for mstate](https://github.com/sofa-framework/sofa/pull/5969)

#### SOFTROBOTS PR merged
- [#349 rename based on #6175](https://github.com/SofaDefrost/SoftRobots/pull/349)

---


# 27/08/2026

Attendees: Paul Baksic, Alexandre Bilger, Erik Pernod, Frederick Roy, Themis Skamagkis.

### News

* We are back from vacation ready to make the project even better for the next release !! 
* IT3D has been awarded the project funding for MMS on SOFA ! 


### Technical discussions

* [#6230 Memory leak](https://github.com/sofa-framework/sofa/issues/6230)
The parent and the children was storing SPtr to each other. This has been solved by #6259 by replacing one of the two by weak pointer. It might ease to design to use only weak pointers but as it seems to be working like that we can keep it as is. 
* [#6229 MatrixLinearSystem assembles groups using an address-ordered std::map, causing run-to-run nondeterminism](https://github.com/sofa-framework/sofa/issues/6229)
This is a known issue in SOFA that shouldn't have a big impact on simulation. We expect his change of behavior to rather come from something else like the constraint solving that doesn't seem to be converged in his simulation. But anyway we might want to solve this issue at one point. Alex will have a look at it.  
* Pull requests (6222 6256 6257 6258 6260 6262) are all about a crash when using a linear system with interaction forcefield. This bug was on the matrix assembly. The problem was that when the matrix is assembled it is corrupted (the data structure is not valid anymore). This leads to accessing memory region that are not available. \
--> This tells us that the matrix data structure is weak because no indicators told us that this was happening. \
--> Now we need to understand why the matrix is invalid. \
--> Three solutions have been proposed : \
   - 2 first one are in the matrix projection code. This code is responsible for choosing on which block to make the projection. Two solutions where given by AI, the latest one (one of FRED in 6256) seems to be a good solution. \
   - Last solution by Alex (6260 6262) : when projecting, the contributing state is visited and the parent state is also visited but this mechanism seems to be broken because wrong state are given.   \
--> New tests have been introduced to check for these errors. Now with those PRs these tests are passing. 

### PR review

#### SOFA PR review

* [#6227 BTDLinearSolver::partial_solve: fix members initialization/bad values](https://github.com/sofa-framework/sofa/pull/6227)
In BeamAdapter scenes, when using constraints between two beams a random crash appeared. This was because of a non-initialized member. This pr fixes it. It needs reviews ! 
→ ready

* [#6216 [FEM] Compute and draw von Mises stress](https://github.com/sofa-framework/sofa/pull/6216)
To be reviewed absolutely
→ keep to review

* [#6206 [FEM.HyperElastic] Integration of hyperelasticity from Elasticity plugin to SOFA](https://github.com/sofa-framework/sofa/pull/6206)
Almost done. Few comments to tackle. To be reviewed absolutely 
→ keep to review

* [#6196 [SolidMechanics] Add component for source term integration based on new FEM framework](https://github.com/sofa-framework/sofa/pull/6196)
This PR needs review from Alex and Hugo. A question was raised : why is it OK to have the gradient but not the Hessian ? --> It'll be added later on because it was not used in the V&V project. Another PR (#6225) introducing higher order quadrature rules, this PR is using it so now it depends on it
→ keep to review

* [#6191 [Plugins] Set Cosserat as supported plugin](https://github.com/sofa-framework/sofa/pull/6191)
We need to fix all of the scene tests before merging. 
→ keep to review

* [#6190 [Plugins] Set SofaDistanceGrid as supported plugin](https://github.com/sofa-framework/sofa/pull/6190)
Let's fix the plugin CI, using the sofa-test-action. 
→ keep to review

* [#6172 [Core] Second-order elements (physics, visualization)](https://github.com/sofa-framework/sofa/pull/6172)
This PR need more reviews. 
→ keep to review

* [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)
Waiting for reviews and for the PR on which it is based to be merged. 
→ keep to review

* [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)
→ keep to review

* [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
Some advanced reviews where made touching the compat' layer, the unit tests and the constraint correction. This is being solved 
→ keep to review

* [#6073 [Diffusion] Explicit MechanicalObject link](https://github.com/sofa-framework/sofa/pull/6073)
Nothing has been done since last time let's keep it to review
→ keep to review

* [#5969 [Collision] Set Data & Links to public in Collision models. Adopt state accessor for mstate.](https://github.com/sofa-framework/sofa/pull/5969)
→ ready

#### SOFAPYTHON3 PR review

* [#634 Bindings for quadrature data and element Jacobian](https://github.com/sofa-framework/SofaPython3/pull/634)
These bindings add a way to make computation in python on the quadrature points. This PR needs a example, and we need to compile it on the main CI (ci-depends-on).
→ keep to review



### PR merged within the week

#### SOFA PR merged

* [#6209 [Type] Introduce clamped scalar ensuring value not outside bounds](https://github.com/sofa-framework/sofa/pull/6209)
* [#6263 [LinearSolver] Fix minor typo](https://github.com/sofa-framework/sofa/pull/6263)

#### SOFAPYTHON3 PR merged

* [#633 Binding for getPotentialEnergy](https://github.com/sofa-framework/SofaPython3/pull/633)

---

# 06/08/2026

Present: Erik Pernod, Frederick Roy, Themis Skamagkis, Hugo Talbot

### Technical discussions

* Investigation on Mappings with no physics, using Claude
* Investigation using Fable on constraint solvers
  * UnbuiltConstraintCorrection allowing to accelerate code in BeamAdapter
  * NNCG and other constraint solvers using warm start

### PR review

#### SOFA PR review

* [#6217 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6217)\
Pixi CI is passing
→ ready
* [#6216 [FEM] Compute and draw von Mises stress](https://github.com/sofa-framework/sofa/pull/6216)\
Very nice contribution which will allow to visualize vM stress with any type of element (for now only LinearSmallStrain)
→ keep to review
* [#6211 [SofaMatrix.imgui] Custom style for the rendered matrix](https://github.com/sofa-framework/sofa/pull/6211)
→ ready
* [#6210 [preset] Add SofaMatrix.imgui plugin to the list of supported plugins](https://github.com/sofa-framework/sofa/pull/6210)
→ ready
* [#6208 [mesh] Remove unused mesh files](https://github.com/sofa-framework/sofa/pull/6208)
→ ready
* [#6207 [scripts] Introduce script to identify unused resources in mesh folder](https://github.com/sofa-framework/sofa/pull/6207)
→ ready
* [#6206 [FEM.HyperElastic] Integration of hyperelasticity from Elasticity plugin to SOFA](https://github.com/sofa-framework/sofa/pull/6206)\
Oncoming review at InfinyTech3D
→ keep to review
* [#6205 Update number of steps in regression step of ShewchukPCGLinearSolver.scn](https://github.com/sofa-framework/sofa/pull/6205)
→ ready
* [#6204 [RigidContactMapper] Take radius into account for spheres](https://github.com/sofa-framework/sofa/pull/6204)
→ ready
* [#6196 [SolidMechanics] Add component for source term integration based on new FEM framework](https://github.com/sofa-framework/sofa/pull/6196)\
Discussion about factorizing several loads on a same body, and possibly refactoring the mass
→ keep to review
* [#6191 [Plugins] Set Cosserat as supported plugin](https://github.com/sofa-framework/sofa/pull/6191)\
Ongoing fixes / ignore of scenes
→ keep to review
* [#6190 [Plugins] Set SofaDistanceGrid as supported plugin](https://github.com/sofa-framework/sofa/pull/6190)\
Fix the PR on regressions in SofaDistanceGrid plugin then ready
→ keep to review
* [#6183 [Defaulttype] TypeInfoRegistry: Fix crash at exit in TypeInfoRegistry deleter](https://github.com/sofa-framework/sofa/pull/6183)
→ ready
* [#6181 [Config] Cmake: Skip dependency re-fetch when already at requested reference](https://github.com/sofa-framework/sofa/pull/6181)
→ ready
* [#6172 [Core] Second-order elements (physics, visualization)](https://github.com/sofa-framework/sofa/pull/6172)\
Ready for review
→ keep to review
* [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)\
Ready for review
→ keep to review

#### BEAMADAPTER PR review

* [#236 [InterventionalRadiologyController] Fix various potential bugs](https://github.com/sofa-framework/BeamAdapter/pull/236)\
Erik will take the time to take a look at it
→ keep to review
* [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)\
Poke Lennart at the end of the summer
→ keep to review

#### DOC PR review
* [#227 New integration schemes - new doc !](https://github.com/sofa-framework/doc/pull/227)\
Take the time to understand and review it. Possibly a bot will review it too
→ keep to review

#### SOFAGLFW PR review

* [#294 Plugin: update the button shape to load plugins](https://github.com/sofa-framework/SofaGLFW/pull/294)
→ ready
* [#293 change logic of new records in profiler](https://github.com/sofa-framework/SofaGLFW/pull/293)
→ ready

#### REGRESSION PR review

* [#122 [Python] Parallelize regression {compare|write} processes](https://github.com/sofa-framework/Regression/pull/122)\
Conflicts, then make sure to review it
→ keep to review

#### SOFADISTANCEGRID PR review

* [#2 Add regression tests files](https://github.com/sofa-framework/SofaDistanceGrid/pull/2)\
Missing LD_LIBRARY_PATH on SOFA libs
→ keep to review

### PR merged within the week

#### SOFA PR merged

* [#6218 [SolidMechanics] Lifecycle: remove warning due to change of default value](https://github.com/sofa-framework/sofa/pull/6218)
* [#6202 [LinearSystem] Fix CompositeLinearSystem not invalidating its matrix](https://github.com/sofa-framework/sofa/pull/6202)
* [#6187 [StateContainer] fix warnings ](https://github.com/sofa-framework/sofa/pull/6187)`declaration of * hides class member`

#### SOFAPYTHON3 PR merged

* [#632 Fix comment on triggering controllers](https://github.com/sofa-framework/SofaPython3/pull/632)

#### SOFAGLFW PR merged

* [#288 Fix display of SOFA version in About menu](https://github.com/sofa-framework/SofaGLFW/pull/288)

---


# 30/07/2026

Present: Paul Baksic, Alexandre Bilger, Lucas Burel, Erik Pernod, Frederick Roy

### News

* The v26.06 release is out! Thanks to all the contributors - developers and users - who made this release an even better version of SOFA
  * [Release page v26.06](https://www.sofa-framework.org/about/sofa-v26-06/)
  * [Discover the new release v26.06](https://github.com/sofa-framework/sofa/discussions/6200)
  * [Sofa.Unit : handling your simulation units](https://github.com/sofa-framework/sofa/discussions/6199)
* Training session planned on July 31st: Contact us if you want to take part in this *free* session

### Technical discussions

* Internship proposals by University Calgary
  * New GUI SOFA using web or DearImGui with Emscripten
  * Implement end-2-end tests and Cypress components
  * Minimal version of SOFA
GUI web could be a good idea but it might be also complicated for an intern ?
Other idea : on asynchronous GUI, thread safety implementation + tests
Other idea : on haptic ? Investigation of strange spikes on haptic rendering (some old issues)
Other idea : 3D rendering of some haptic tools are not supported, some new tools could be integrated (Haption ?) 
* [SofaGLFW : Asynchronous simulation loop](https://github.com/sofa-framework/SofaGLFW/pull/290)
  * This PR implement a new thread for the rendering.
  * Two cases : when simulation goes faster that rendering or the contrary. In both cases we want to keep a steady rendering frequency.
  * Uses new cpp feature of shared ptr atomic operation to swap buffers in order to enforce thread safety -> might be adapted to haptic thread
  * Only support debug draws and not visual models.
  * This is linked to the BGFX project, this buffers might be more efficient if stored directly on GPU because rendering is done on GPU -> might ease the integration
  * Will need to also render the FPS of the simulation
  * Need to rethink the mouse interaction
* [#1 Update spdlog version](https://github.com/sofa-framework/Tight-Inclusion/pull/1)
* Regression : 
  * New python script will be used in the main CI in September
  * Still some fix to make (refactoring need to be done to simplify the code)
  * Code coverage of regression tests need to be increased
  * Make it more user friendly with pytests
  * Make its use with Github more flawless (maybe in an action/bot)



### PR review

#### SOFA PR review

* [#6206 [FEM.HyperElastic] Integration of hyperelasticity from Elasticity plugin to SOFA](https://github.com/sofa-framework/sofa/pull/6206)\
This PR brings the hyperelastic models from Hyperelasticity plugin with added examples. It needs reviews. After this nothing will be left in the plugin itself. 
  * Now there is a question on the old Hyperelasticity objects that have other materials, so we will have two sets of materials. We will need to clean this at one point. 
  * We need to create a new plugin "SOFA.LegacyHyperelasticity" to dump all old hyperelasticity code. 
→ keep review

* [#6202 [LinearSystem] Fix CompositeLinearSystem not invalidating its matrix](https://github.com/sofa-framework/sofa/pull/6202)\
This component was broken for 1 year. It is now fixed with a test. 
→ ready

* [#6172 [Core] Second-order elements (physics, visualization)](https://github.com/sofa-framework/sofa/pull/6172)
  * This is a big PR introducing new elements. **We need reviews on this PR**. Only tetra and hexa has been really tested. We need to validate the other too, this requires to also implement rendering of such elements. 
  * Drawing of such elements becomes a new bottleneck.   
→ keep to review

* [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)\
Comments has been taken into account, this PR needs new reviews
→ keep to review

* [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)\
PR is now ready for last reviews as everything that was needed in CPP is now DONE. Still some work on the documentation coming your way. Some things have to be noted : 
  * Some regression files has been regenerated because of non convergence of the CG in the original file
  * Some are regenerated because of the fix of Beamadapter (addMDx)
  * Some where updated because the PR fixes some stuff in the code such as
    * trapezoidal rule
    * first order computation 
  * The forceFeedback component in SOFA wasn't using the contact force but the impulsion `dt*lambda`) because the legacy implementation of the EulerImplicitSolver was multiplying the RHS and the LHS by dt. This is not the case anymore, so now the forces are real forces, and so **you will need to carefully update the force factors in your scene to cope for this missing factor.**  Plus, it has to be noted that the unit test values of forces will be updated with forces instead of impulsion. 
→ keep to review



#### SOFAGLFW PR review

* [#292 Introduce clamped scalar ensuring value not outside bounds](https://github.com/sofa-framework/SofaGLFW/pull/292) \
Depends on SOFA PR [#6209](https://github.com/sofa-framework/sofa/pull/6209)
→ keep to review

* [#291 add missing headers in CMakeLists.txt](https://github.com/sofa-framework/SofaGLFW/pull/291)\
This will break what [olivier-roussel did for Conda distribution](https://github.com/sofa-framework/SofaGLFW/pull/256). To fix this we will need to add a custom target enabling to add those header in the IDE. We will need to make a pass again to see if this hasn't been broken by another pr. 
→ closed



#### REGRESSION PR review

* [#123 Remove SofaDistanceGrid references](https://github.com/sofa-framework/Regression/pull/123)\
Wait for [#6190](https://github.com/sofa-framework/sofa/pull/6190)
→ keep to review

* [#122 [Python] Parallelize regression {compare|write} processes](https://github.com/sofa-framework/Regression/pull/122)\
need review
→ keep to review

* [#120 Update number of steps in regression step of ShewchukPCGLinearSolver.scn](https://github.com/sofa-framework/Regression/pull/120)\
To be merged for the one on SOFA
→ ready

* [#117 [Python] run [write/compare] in isolated process](https://github.com/sofa-framework/Regression/pull/117)\
We will need to investigate why it wasn't working at the first time
→ ready



#### SOFADISTANCEGRID PR review

* [#2 Add regression tests files](https://github.com/sofa-framework/SofaDistanceGrid/pull/2)
Update CI in PR to make it run properly (using sofa-test-action)
→ keep to review



### PR merged within the week

#### SOFA PR merged

* [#6215 [Mapper] Missing ](https://github.com/sofa-framework/sofa/pull/6215)`override`[ keyword](https://github.com/sofa-framework/sofa/pull/6215)
* [#6175 [Engine] Rename VolumeFromTetrahedrons to VolumeFromVolumetricElements](https://github.com/sofa-framework/sofa/pull/6175)
* [#6189 [Plugins] Set SofaImplicitField as supported plugin](https://github.com/sofa-framework/sofa/pull/6189)
* [#6213 [Tests] Fix LCPForceFeedbackTests](https://github.com/sofa-framework/sofa/pull/6213)
* [#6130 [CORE] Add remove function in BaseLink](https://github.com/sofa-framework/sofa/pull/6130)
* [#6212 [Scene] TetrahedronHyperelasticityFEMForceField.scn: add correct plugin for topology](https://github.com/sofa-framework/sofa/pull/6212)
* [#6195 [Project] Start dev phase v26.12](https://github.com/sofa-framework/sofa/pull/6195)
* [#6176 [Plugin] SofaCHOLMOD: Add plugin with a supernodal Cholesky direct solver (EigenCholmodSupernodalLLT)](https://github.com/sofa-framework/sofa/pull/6176)
* [#6194 [MechanicalObject] Fix vOp when lhs is present in rhs](https://github.com/sofa-framework/sofa/pull/6194)
* [#6192 [Helper,Visual] Visualize scalar field on meshes using color palette](https://github.com/sofa-framework/sofa/pull/6192)
* [#6201 [LinearSystem] support BTD matrix in CompositeLinearSystem](https://github.com/sofa-framework/sofa/pull/6201)

#### SOFAPYTHON3 PR merged

* [#630 [SOFA.Units] Fix tests and change list into tuple](https://github.com/sofa-framework/SofaPython3/pull/630)
* [#621 add binding to convert elastic parameters to Lamé's parameters](https://github.com/sofa-framework/SofaPython3/pull/621)

#### BEAMADAPTER PR merged

* [#237 Fix AdaptiveBeamForceFieldAndMass](https://github.com/sofa-framework/BeamAdapter/pull/237)

#### REGRESSION PR merged

* [#121 [Python] Add checks when parsing RegressionStateScenes.regression-tests file](https://github.com/sofa-framework/Regression/pull/121)
* [#119 add references for CompositeLinearSystem example scene](https://github.com/sofa-framework/Regression/pull/119)
* [#118 more verbosity and error detection](https://github.com/sofa-framework/Regression/pull/118)
* [#109 [Python] SofaRegressionProgram: move all related files to a new cmake "project" and install](https://github.com/sofa-framework/Regression/pull/109)

#### SOFAIMPLICITFIELD PR merged

* [#1 Refactorize includes to fix compilation](https://github.com/sofa-framework/SofaImplicitField/pull/1)

#### TIGHT-INCLUSION PR merged

* [#1 Update spdlog version](https://github.com/sofa-framework/Tight-Inclusion/pull/1)

#### COSSERAT PR merged

* [#184 [mapping] Fix compilation (ColorMap)](https://github.com/SofaDefrost/Cosserat/pull/184)
* [#183 Painless/frames2strain decouple](https://github.com/SofaDefrost/Cosserat/pull/183)
* [#175 Feature/strain2rigid fixes](https://github.com/SofaDefrost/Cosserat/pull/175)
* [#182 Painless/frames2strain decouple report: mirror banded-tangent appendix from the paper draft](https://github.com/SofaDefrost/Cosserat/pull/182)



---


# 23/07/2026

Present: Paul Baksic, Alexandre Bilger, Lucas Burel, Erik Pernod, Frederick Roy, Themis Skamagkis, Hugo Talbot

### News

* The v26.06 release is out! Thank's to all the contibutors - developers and users - who made this release an even better version of SOFA
  * [Release page v26.06](https://www.sofa-framework.org/about/sofa-v26-06/)
  * [Discover the new release v26.06](https://github.com/sofa-framework/sofa/discussions/6200)
  * [Sofa.Unit : handling your simulation units](https://github.com/sofa-framework/sofa/discussions/6199)
* Training session planned on July 31st: Contact us if you want to take part in this *free* session



### Technical discussions

* Non-deterministic test case:
  * Compliance Robotics faced a grasping scene with contacts where contacts times and behavior were not deterministic (within the four different processes)
  * LN Robotics had similar issues but for regressions where two runs were not giving the same results. Investigations showed that static member variables in Python are kept in memory. But it seems quite different from Compliance's problem
  * An effort was done in the class *map_ptr_stable_compare*. It might be related to the fact that the content of pointers.
  * Ideas
    * Possibly investigate InSimo's fork
    * Checking convergence of Gauss-Seidel
    * Check behavior while reloading and restarting
* [#6193 CMake: Issues with install and fetched packages (for out-of-tree compilation)](https://github.com/sofa-framework/sofa/issues/6193)
  * When CMake configuring, generating, compiling, installing and then re-configuring, it generates an error
  * In such cases, *CMAKE_FIND_USE_INSTALL_PREFIX* seems to be a solution
* [#6172 [Core] Second-order elements (physics, visualization)](https://github.com/sofa-framework/sofa/pull/6172)
  * Visualization is not the most complicated obviously
  * Structure of containers for the additional degrees of freedom
  * MeshTopology : a data for each type of element (linear and quadratic)
  * Problem with data interface growing wih every new order of element. It might be good to uniformize and make names of such data deterministic like 'P1Triangles' .  

### PR review

#### SOFA PR review

* [#6196 [SolidMechanics] Add component for source term integration based on new FEM framework](https://github.com/sofa-framework/sofa/pull/6196)\
Need review from Hugo and Alex and an example scene
→ keep to review

* [#6195 [Project] Start dev phase v26.12](https://github.com/sofa-framework/sofa/pull/6195)
→ wait for CI then ready

* [#6194 [MechanicalObject] Fix vOp when lhs is present in rhs](https://github.com/sofa-framework/sofa/pull/6194)\
When computing pos = pos using the MechanicalOperations, a segfault was taking place. The fix consists simply in making sure that first ReadAccessor then WriteAccessor are called, in this proper order
→ ready

* [#6192 [Helper,Visual] Visualize scalar field on meshes using color palette](https://github.com/sofa-framework/sofa/pull/6192)
→ ready

* [#6191 [Plugins] Set Cosserat as supported plugin](https://github.com/sofa-framework/sofa/pull/6191)
→ keep to review

* [#6190 [Plugins] Set SofaDistanceGrid as supported plugin](https://github.com/sofa-framework/sofa/pull/6190)
→ keep te review

* [#6189 [Plugins] Set SofaImplicitField as supported plugin](https://github.com/sofa-framework/sofa/pull/6189)
→ keep to review

* [#6187 [StateContainer] fix warnings ](https://github.com/sofa-framework/sofa/pull/6187)`declaration of * hides class member`\
Solve conflicts
→ keep to review

* [#6183 [Defaulttype] TypeInfoRegistry: Fix crash at exit in TypeInfoRegistry deleter](https://github.com/sofa-framework/sofa/pull/6183)\
Run scene tests on all OS
→ wait for CI then ready

* [#6181 [Config] Cmake: Skip dependency re-fetch when already at requested reference](https://github.com/sofa-framework/sofa/pull/6181)\
Suggested solution by Paul added and will be tested by Fred. Need to fix the condition 'FETCHCONTENT_FULLY_DISCONNECTED'
→ keep to review

* [#6176 [Plugin] SofaCHOLMOD: Add plugin with a supernodal Cholesky direct solver (EigenCholmodSupernodalLLT)](https://github.com/sofa-framework/sofa/pull/6176)\
Windows is now supported. Fred used Conda for the setup and it works with a nice speedup. Paul will provide an example scene with collision that is meaningfull. 
→ ready

* [#6175 [Engine] Rename VolumeFromTetrahedrons to VolumeFromVolumetricElements](https://github.com/sofa-framework/sofa/pull/6175)\
Simply requires the renaming of the example scene
→ keep to review

* [#6172 [Core] Second-order elements (physics, visualization)](https://github.com/sofa-framework/sofa/pull/6172)
→ see technical discussions

* [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)\
Reviews are being taken into account. Slaves are taken into account which requires to update the tests
→ wip

* [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)\
Wait for new builders
→ keep to review

* [#6130 [CORE] Add remove function in BaseLink](https://github.com/sofa-framework/sofa/pull/6130)\
A first include of fca (*fast closed addressing*) could be removed
→ then ready

* [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)\
Need to take comment into account
→ keep to review

* [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)\
Paul is actively working on it. Struggling with diffusion
→ keep to review

#### SOFAPYTHON3 PR review

* [#631 [SOFA.Units] Take input unit ratio into account when creating a scaled unit](https://github.com/sofa-framework/SofaPython3/pull/631)
→ ready (conflict)

* [#630 [SOFA.Units] Fix tests and change list into tuple](https://github.com/sofa-framework/SofaPython3/pull/630)
→ ready

* [#621 add binding to convert elastic parameters to Lamé's parameters](https://github.com/sofa-framework/SofaPython3/pull/621)
→ ready

#### BEAMADAPTER PR review

* [#237 Fix AdaptiveBeamForceFieldAndMass](https://github.com/sofa-framework/BeamAdapter/pull/237)\
Add MDx wasn't using the dx id and thus made the new design of integration scheme not working with it. This fixes it. The failing regression test needs to be investigated. 
→ keep to review

* [#236 [InterventionalRadiologyController] Fix various potential bugs](https://github.com/sofa-framework/BeamAdapter/pull/236)\
This bug fixing commits even changed references for regression. Need to review it to make sure this is a real fix and not an issue. 
→ keep to review

#### [REGRESSION](https://github.com/sofa-framework/Regression/pull/117) PR review
* [#117 [Python] run [write/compare] in isolated process](https://github.com/sofa-framework/Regression/pull/117)\
Need to take time for reviews
→ keep to review

#### SOFAIMPLICITFIELD PR review

* [#1 Refactorize includes to fix compilation](https://github.com/sofa-framework/SofaImplicitField/pull/1)
→ ready

### PR merged within the week

#### SOFA PR merged

* [#6198 [Scenes] SofaCUDA: ignore newly introduced scenes (again) for the CI](https://github.com/sofa-framework/sofa/pull/6198)
* [#6171 [SofaCUDA] ElementForceField(s): add support for Prisms and Pyramids](https://github.com/sofa-framework/sofa/pull/6171)
* [#6170 [SofaCUDA] FEMMass: add CUDA instanciations](https://github.com/sofa-framework/sofa/pull/6170)
* [#6169 [Mass] NodalMassDensity: add explicit registrations to float and double instead of SReal](https://github.com/sofa-framework/sofa/pull/6169)
* [#6164 [Helper] Messaging: add msg](https://github.com/sofa-framework/sofa/pull/6164)*[*](https://github.com/sofa-framework/sofa/pull/6164)*[once macros to display a message only once per component instance](https://github.com/sofa-framework/sofa/pull/6164)

#### SOFAPYTHON3 PR merged

* [#628 Fix names in example scenes](https://github.com/sofa-framework/SofaPython3/pull/628)

#### BEAMADAPTER PR merged

* [#235 [InterventionalRadiologyController] Add tests](https://github.com/sofa-framework/BeamAdapter/pull/235)
* [#234 [InterventionalRadiologyController] Remove motionData-related code](https://github.com/sofa-framework/BeamAdapter/pull/234)

#### SOFAGLFW PR merged

* [#287 Support of Data edition](https://github.com/sofa-framework/SofaGLFW/pull/287)

#### CGALPLUGIN PR merged

* [#44 Fix compilation](https://github.com/sofa-framework/CGALPlugin/pull/44)

#### SOFADISTANCEGRID PR merged

* [#1 Fix OOT cmake configuration](https://github.com/sofa-framework/SofaDistanceGrid/pull/1)

#### SOFAVISCOELASTIC PR merged

* [#42 [Bindings] Fix compilation for v26.06](https://github.com/SofaDefrost/SofaViscoElastic/pull/42)
* [#43 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/SofaViscoElastic/pull/43)

---

# 16/07/2026

Present: Paul Baksic, Alexandre Bilger, Lucas Burel, Erik Pernod, Frederick Roy, Themis Skamagkis, Hugo Talbot

### News

* The v26.06 release is out! Thank's to all the contibutors - developers and users - who made this release an even better version of SOFA
* Training session planned on July 31st: available *free* seats

### Technical discussions

* [#6172 [Core] Start discussion about higher-order topologies](https://github.com/sofa-framework/sofa/pull/6172)\
Alex worked on dynamic topologies to assess the implementation of a generic function
* [#6176 [Plugin] SofaCHOLMOD: Add plugin with a supernodal Cholesky direct solver (EigenCholmodSupernodalLLT)](https://github.com/sofa-framework/sofa/pull/6176)\
Performances are strongly impacted by the version of BLAS used (Linux) which is only checked at runtime. Not optimal. MacOS *accelerate* is using the optimized version of BLAS. Not yet tested on Windows. To be tested by core-devs. Cholmod doesn't need a reordering method but the current API forces to provide one that'll be ignored (because an internal one is already used).

### PR review

#### SOFA PR review

* [#6191 [Plugins] Set Cosserat as supported plugin](https://github.com/sofa-framework/sofa/pull/6191)\
Check that Cosserat is well taken into account, and check tests
→ keep to review

* [#6190 [Plugins] Set SofaDistanceGrid as supported plugin](https://github.com/sofa-framework/sofa/pull/6190)\
wait for tests
→ keep to review

* [#6189 [Plugins] Set SofaImplicitFiled as supported plugin](https://github.com/sofa-framework/sofa/pull/6189)\
wait for tests
→ keep to review

* [#6187 [StateContainer] fix warnings ](https://github.com/sofa-framework/sofa/pull/6187)`declaration of * hides class member`\
All data of the MechanicalObject could start with `d_` but renaming C++ data symbols can be sensitive. Instead this PR aims at local fixes and local fixes. Wait for CI to turn green.
→ then ready

* [#6183 [Defaulttype] TypeInfoRegistry: Fix crash at exit in TypeInfoRegistry deleter](https://github.com/sofa-framework/sofa/pull/6183)\
Fix bug happening when deleting the not-owned pointers. Alex might take a bit of time to review this work
→ keep to review

* [#6181 [Config] Cmake: Skip dependency re-fetch when already at requested reference](https://github.com/sofa-framework/sofa/pull/6181)\
Paul will give it a try, to make sure it works with branches
→ keep to review

* [#6176 [Plugin] SofaCHOLMOD: Add plugin with a supernodal Cholesky direct solver (EigenCholmodSupernodalLLT)](https://github.com/sofa-framework/sofa/pull/6176)\
See technical discussions
→ keep to review

* [#6175 [Engine] Rename VolumeFromTetrahedrons to VolumeFromVolumetricElements](https://github.com/sofa-framework/sofa/pull/6175)\
Rename scene + wait for CI
→ then ready

* [#6172 [Core] Start discussion about higher-order topologies](https://github.com/sofa-framework/sofa/pull/6172)\
See technical discussions
→ keep to review

* [#6171 [SofaCUDA] ElementForceField(s): add support for Prisms and Pyramids](https://github.com/sofa-framework/sofa/pull/6171)
→ ready

* [#6170 [SofaCUDA] FEMMass: add CUDA instanciations](https://github.com/sofa-framework/sofa/pull/6170)
→ ready

* [#6169 [Mass] NodalMassDensity: add explicit registrations to float and double instead of SReal](https://github.com/sofa-framework/sofa/pull/6169)
→ ready

* [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)\
CI triggered and now needs review
→ keep to review

* [#6164 [Helper] Messaging: add msg](https://github.com/sofa-framework/sofa/pull/6164)*[*](https://github.com/sofa-framework/sofa/pull/6164)*[once macros to display a message only once per component instance](https://github.com/sofa-framework/sofa/pull/6164)
→ ready

* [#6162 [Core] Rework the component factory](https://github.com/sofa-framework/sofa/pull/6162)
→ wip

* [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)\
Wait for new builders
→ keep to review

* [#6130 [CORE] Add remove function in BaseLink](https://github.com/sofa-framework/sofa/pull/6130)\
A test has been added
→ keep to review

* [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)\
Need reviews
→ keep to review



#### BEAMADAPTER PR review

* [#236 [InterventionalRadiologyController] Fix various potential bugs](https://github.com/sofa-framework/BeamAdapter/pull/236)\
Wait for the previous one to be reviewed
→ keep to review

* [#235 [InterventionalRadiologyController] Add tests](https://github.com/sofa-framework/BeamAdapter/pull/235)
→ ready

* [#234 [InterventionalRadiologyController] Remove motionData-related code](https://github.com/sofa-framework/BeamAdapter/pull/234)
→ ready

* [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)
→ keep to review

#### SOFAGLFW PR review

* [#288 Fix display of SOFA version in About menu](https://github.com/sofa-framework/SofaGLFW/pull/288)\
Would be great to instead modify CMake so that the string is already rightly formed in CMake then use it as is.
→ ready

* [#287 Support of Data edition](https://github.com/sofa-framework/SofaGLFW/pull/287)
→ keep to review

#### CGALPLUGIN PR review

* [#44 Fix compilation](https://github.com/sofa-framework/CGALPlugin/pull/44)
→ ready

### PR merged within the week

#### SOFA PR merged

* [#6186 [StateContainer] Avoid many calls to ](https://github.com/sofa-framework/sofa/pull/6186)`getValue`[ in MechanicalObject](https://github.com/sofa-framework/sofa/pull/6186)
* [#6185 [Visual] LineAxis cleaning](https://github.com/sofa-framework/sofa/pull/6185)
* [#6177 [SceneChecking] Mapping checks are no longer errors](https://github.com/sofa-framework/sofa/pull/6177)
* [#6180 [v26.06] Add changelog](https://github.com/sofa-framework/sofa/pull/6180)
* [#6179 [CMake] Bump SOFA version v26.06.00](https://github.com/sofa-framework/sofa/pull/6179)
* [#6178 [applications] Change remote version for fetched plugins](https://github.com/sofa-framework/sofa/pull/6178)
* [#6174 [CI] Fix relocation in NSIS](https://github.com/sofa-framework/sofa/pull/6174)

#### SOFAPYTHON3 PR merged

* [#625 Introduce rigidification example/tutorial](https://github.com/sofa-framework/SofaPython3/pull/625)
* [#622 Add SOFAUnits, a utilitary lib for unit conversion](https://github.com/sofa-framework/SofaPython3/pull/622)
* [#627 Add all py examples and data to install](https://github.com/sofa-framework/SofaPython3/pull/627)
* [#616 Enable scene checking when launching through python](https://github.com/sofa-framework/SofaPython3/pull/616)
* [#624 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaPython3/pull/624)

#### BEAMADAPTER PR merged

* [#233 [CI] Update workflow to match branch name](https://github.com/sofa-framework/BeamAdapter/pull/233)

#### DOC PR merged

* [#225 Complete build step for Windows](https://github.com/sofa-framework/doc/pull/225)
* [#226 bump version of 26.06](https://github.com/sofa-framework/doc/pull/226)

#### SOFAGLFW PR merged

* [#286 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaGLFW/pull/286)
* [#285 Give more ❤️ to the log window](https://github.com/sofa-framework/SofaGLFW/pull/285)
* [#284 Expand/collapse for element vectors](https://github.com/sofa-framework/SofaGLFW/pull/284)

#### SOFAMJEDFEM PR merged

* [#11 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaMJEDFEM/pull/11)

#### REGISTRATION PR merged

* [#36 [CI] Update workflow to match branch name](https://github.com/sofa-framework/Registration/pull/36)

#### PLUGINEXAMPLE PR merged

* [#24 [CI] Update workflow to match branch name](https://github.com/sofa-framework/PluginExample/pull/24)

#### SOFASPHFLUID PR merged

* [#23 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaSphFluid/pull/23)

#### CSPARSESOLVERS PR merged

* [#9 [CI] Update workflow to match branch name](https://github.com/sofa-framework/CSparseSolvers/pull/9)

#### SOFA.METIS PR merged

* [#19 [CI] Update workflow to match branch name](https://github.com/sofa-framework/Sofa.Metis/pull/19)

#### COSSERAT PR merged

* [#179 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/Cosserat/pull/179)

#### SOFTROBOTS.INVERSE PR merged

* [#87 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/87)

#### MODELORDERREDUCTION PR merged

* [#177 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/ModelOrderReduction/pull/177)

***


# 09/07/2026

### News

* STC#21 took place this month in Strasbourg, the associated report will be soon released online
* The consortium gave a training session at this year edition of the [Summer School on soft robotics](https://defrobotics2026.sciencesconf.org/) in Lille ! 



### Technical discussions

* [#6172 [Core] Start discussion about higher-order topologies](https://github.com/sofa-framework/sofa/pull/6172)
  * This PR is a suggestion to support higher-order topologies. E.g. access topology of quadratic tetrahedron from a BaseMeshTopology. BaseMeshTopology is an abstract class and most functions are hardcoded (plus functions to access neighboring information). To do so, the PR proposes an new homogeneized API which can be extended with new element types.
  * One weak point raised was that we need to explicitly add all types with their corresponding enum, duplicating static knowledge. But it is not easy to do it dynamically, especially for component interfaces. 
  * Compatibility with existing data structure is proposed
  * Implementation should be rigorous on the const aspects. 
  * Missing features (neighboring elements) might not be needed for rendering and physics computation. So next steps would be to test these directly in rendering and FF.  But before going to FF, engine to produce those higher order elements will be needed.
  * For masses, the surrounding elements will be needed. Of course, starting simple with physics is good, but we need to keep an eye on all corner cases (all dynamical topologies will be tricky because of hardcoded topological changes methods)
  * Another issue to think about in the future are mapping which are currently though of for linear elements (especially barycentric mappings).
* Contribution of CholMod linear solver might take place soon (by Fred)
* Coupling with PETSc : could be done through the Python bindings of linear solvers





### PR review

#### SOFA PR review

* [#6172 [Core] Start discussion about higher-order topologies](https://github.com/sofa-framework/sofa/pull/6172)
→ see technical discussions

* [#6171 [SofaCUDA] ElementForceField(s): add support for Prisms and Pyramids](https://github.com/sofa-framework/sofa/pull/6171)
→ ready

* [#6170 [SofaCUDA] FEMMass: add CUDA instanciations](https://github.com/sofa-framework/sofa/pull/6170)
→ ready

* [#6169 [Mass] NodalMassDensity: add explicit registrations to float and double instead of SReal](https://github.com/sofa-framework/sofa/pull/6169)\
This and the following two PR are related to the SOFACuda Work on adding GPU version of the new FEM. Some template types where missing (here float, for the next, the element type and so on...)
→ ready

* [#6168 [All] Introduce Snapshot feature](https://github.com/sofa-framework/sofa/pull/6168)\
`SnapshotJSONExporter` and `SnapshotManager` are introduced. Review is needed. Some changes to come soon since the feature is very GUI-dependent.\
Sanitizing the scene names (without spaces) should be done separately (regarding the associated regression regeneration)
→ keep to review

* [#6164 [Helper] Messaging: add msg](https://github.com/sofa-framework/sofa/pull/6164)*[*](https://github.com/sofa-framework/sofa/pull/6164)*[once macros to display a message only once per component instance](https://github.com/sofa-framework/sofa/pull/6164)\
Add one example of use in the codebase
→ keep to review (then ready)

* [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)\
Need to wait for the CI migration. Plus the Windows compilation is already failing, we will need to fix it
→ keep to review

* [#6130 [CORE] Add remove function in BaseLink](https://github.com/sofa-framework/sofa/pull/6130)\
Lucas did not have time to work on it. This PR is linked to the snapshot feature [#6168](https://github.com/sofa-framework/sofa/pull/6168) and should be close to an end
→ wip

* [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)\
Lucas did not have time to work on it. This PR is linked to the snapshot feature [#6168](https://github.com/sofa-framework/sofa/pull/6168) and should be close to an end
→ wip

* [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)\
A sprint will be done by Paul but some work is needed to regenerated unit tests
→ wip 

* [#6073 [Diffusion] Explicit MechanicalObject link](https://github.com/sofa-framework/sofa/pull/6073)\
It seems that Gaetan faced an issue to use a PCG preconditioner using a CG linear solver, then asked an AI to solve the issue. The original PR is about adding a link. However, all ForceFields are SingleStateAccessor, which are member called `mstate` and already are a link to the mechanical state
→ keep to review

#### SOFAPYTHON3 PR review

* [#625 Introduce rigidification example/tutorial](https://github.com/sofa-framework/SofaPython3/pull/625)\
Further to the changes related to the mapping graph, rigidification can now be done differently, actually in a more simple way. It could even be possible in XML. Text has been AI-generated. To be carefully reviewed, and to be backported.
→ keep to review

* [#622 Add SOFAUnits, a utilitary lib for unit conversion](https://github.com/sofa-framework/SofaPython3/pull/622)\
Hugo will share some reviews
→ keep to review

* [#621 add binding to convert elastic parameters to Lamé's parameters](https://github.com/sofa-framework/SofaPython3/pull/621)\
Need an example of usage of this binding
→ keep to review

* [#618 Replace deprecated PYBIND11_OVERLOAD* by PYBIND11_OVERRIDE*](https://github.com/sofa-framework/SofaPython3/pull/618)\
Requires to update the minimal version of pybind, wait for the update of the CI VM
→ keep to review + postponed

* [#616 Enable scene checking when launching through python](https://github.com/sofa-framework/SofaPython3/pull/616)\
Wait for the CI
→ then ready

#### BEAMADAPTER PR review
* [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)
→ keep to review

#### DOC PR review

* [#225 Complete build step for Windows](https://github.com/sofa-framework/doc/pull/225)
→ keep to review

#### SOFAGLFW PR review

* [#285 Give more ❤️ to the log window](https://github.com/sofa-framework/SofaGLFW/pull/285)
→ ready

* [#284 Expand/collapse for element vectors](https://github.com/sofa-framework/SofaGLFW/pull/284)\
Reimplement the same feature existing for vec3
→ ready

### PR merged within the week

#### SOFA PR merged
* [#6173 [FileSystem] Use generic_string to enfore forward slash in path](https://github.com/sofa-framework/sofa/pull/6173)
* [#6167 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6167)
* [#6159 [examples] Use CCD for example scene](https://github.com/sofa-framework/sofa/pull/6159)
* [#6135 [Helper] FileRepository::findFile(): use the list of paths when given a dotted path](https://github.com/sofa-framework/sofa/pull/6135)
* [#6132 [FEM] Add support of pyramids elements](https://github.com/sofa-framework/sofa/pull/6132)

#### REGRESSION PR merged

* [#116 [CI] Update workflow to match branch name](https://github.com/sofa-framework/Regression/pull/116)
* [#115 Update fallingSOFA reference file for 6159](https://github.com/sofa-framework/Regression/pull/115)

#### SOFAMJEDFEM PR merged

* [#12 Fix namespace of registered object](https://github.com/sofa-framework/SofaMJEDFEM/pull/12)

#### COSSERAT PR merged

* [#181 Correction dans le tuto4 du frames2strain | suppression des logs dans…](https://github.com/SofaDefrost/Cosserat/pull/181)

#### SOFTROBOTS PR merged

* [#348 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/SoftRobots/pull/348)

--- 


# 02/07/2026

### News

* STC#21 took place last week in Strasbourg, the associated report will be soon released online.
* The consortium gave a training session at this year edition of the [Summer School on soft robotics](https://defrobotics2026.sciencesconf.org/) in Lille ! 


### Technical discussions

* The release process for the 26.06 has started. The branch has been frozen on every plugin and in the main repository. The release will be generated once the binaries meet the requirements.
* [#6167 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6167)\
Failing for windows and ubuntu. We want it for the release
* [#6161 [Core] Improve UX when defining template of a Component](https://github.com/sofa-framework/sofa/pull/6161)\
Superseed by 6162 that is more complex
*  [#6162 [Core] Rework the component factory](https://github.com/sofa-framework/sofa/pull/6162)\
Rewrote the factory from scratch to review the process of creating a component. 
   * **Breaking** 
   * Cleaned the data structure defining the component (ClassEntry), replaced by a list.
   * It also changes the way components are registered in the factory. The idea is, instead of having one registration per object per template, the registration is unique with multiple templates. A work has been done to make those entry independents in the factory
   * Now the module has to be defined explicitly
   * Name of the component no longer rely on the reflexion mechanism in SOFA
   * Remove the use of static class function used in the factory (getCustomClassName, create, canCreate). Create could be completely deleted from the API.
   * One effect is that we can create a component even if it doesn't match the current context (like when creating a mapping without mechanical object)
   * Template deduction rule is not implemented in the factory any more, and because the create method doesn't exist anymore, we need to specify it when we register the component
   * Template attribute is not "template" anymore but is set by the registering method. 
   * Same for the element type
 * Comments on reflexion mechanism
   * Reflexion is a complexe mechanism to keep but it is usefull anyway to avoid having names completely unrelated to the C++ symbol name. 
   * Anyway the current implementation will keep it for compatibility issue, we can later think of what we want to do with it 
 * Comment on template name
   * Issue with the fact that now we will have multiple names for the same exact mechanism. It will be difficult to follow for the users.
   * This mechanism adds a new attribute that can be modified by the dev and the issue is that if we force the dev to name it, we will end up with many different template name attribute. 
   * The idea of having a default name so that there is no need to redefine it each time might solve it.  
   * Some idea was proposed on putting the template name in the component but that would be difficult because it removes the template deduction mechanism. 
   * We need a 1h discussion with interested devs (especially Damien)



### PR review

#### SOFA PR review

* [#6167 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6167)
→ see technical discussion

* [#6164 [Helper] Messaging: add msg](https://github.com/sofa-framework/sofa/pull/6164)*[*](https://github.com/sofa-framework/sofa/pull/6164)*[once macros to display a message only once per component instance](https://github.com/sofa-framework/sofa/pull/6164)\
This PR is to ensure that a message is only sent once  (not repeated multiple times). It is using a local structure that register when it has been called. The mechanism is a bit complex but does the job properly. Let's keep it open for next week. 

→ keep to review

* [#6159 [examples] Use CCD for example scene](https://github.com/sofa-framework/sofa/pull/6159)\
test for warning 
→ then ready

* [#6135 [Helper] FileRepository::findFile(): use the list of paths when given a dotted path](https://github.com/sofa-framework/sofa/pull/6135)\
Wait for CI to turn green 
→ then ready

#### SOFAPYTHON3 PR review

* [#622 Add SOFAUnits, a utilitary lib for unit conversion](https://github.com/sofa-framework/SofaPython3/pull/622)\
Might be better to install it in the site-packages of SOFA (directly with the bindings). 
→ ready

#### SOFAGLFW PR review

* [#285 Give more ❤️ to the log window](https://github.com/sofa-framework/SofaGLFW/pull/285)\
Log is broken for long lines. This makes the log window more usable. We would like to have it for the 26.06 release. Need to test it locally 
→ then ready

### PR merged within the week

#### SOFA PR merged

* [#6154 [SolidMechanics][FEM] Fix FastTetrahedralCorotationalForceField stiffness matrix assembly](https://github.com/sofa-framework/sofa/pull/6154)
* [#6128 [FEM] TetrahedralCorotationalFEMForceField fix stream functions](https://github.com/sofa-framework/sofa/pull/6128)
* [#6152 [Core] DrawMesh: add quick test for quads when drawing hexa](https://github.com/sofa-framework/sofa/pull/6152)

#### DOC PR merged

* [#224 Fix html details using pure html code within this section](https://github.com/sofa-framework/doc/pull/224)
* [#223 Update build doc using html within the details scope](https://github.com/sofa-framework/doc/pull/223)
* [#222 Remove unused CMake options](https://github.com/sofa-framework/doc/pull/222)

#### SHELL PR merged

* [#19 [forcefield] TriangularShellForceField: draw element showing the measured values (color map)](https://github.com/SofaDefrost/Shell/pull/19)

---

# 25/06/2026

SOFA dev meeting will not take place because the STC#21 was meeting on that same date in Strasbourg.

---

# 18/06/2026

### News

- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)


### Technical discussions

- Skills for compatibility layer by Paul: https://github.com/bakpaul/AI-skills/tree/main/custom-skills/sofa-compat-layer
    - existing one on CMake, now we have another skill
    - not restricted to Claude
    - next : Lifecycle, integration of SofaPython3, possibly merging the design pattern PR suite
- Plugin [SOFA.FloatPrecision]( https://github.com/alxbilger/SOFA.FloatPrecision) made by Alex to change the floating point precision : if you want to compile it with double precision, and with float, the script creates another dynamic library
    - This investigation led to some fixes (see PR)
    - Mixing precision is common to gain in performance. Instantiation of SparseLDLSolver in float which seems to slow down the simulation (possibly due to many conversions)
    - Another solution would be to add some factors in the linear system so that we have a 'unit' linear system
- Write new material laws in Python is becoming easier and easier. An [example here](https://github.com/alxbilger/Elasticity/blob/bindings/examples/python/stvenant_kirchhoff.py) is available with St Venant Kirchhoff
    - This is a part of the roadmap : providing bindings for hyperelastic materials
    - Hyperelasticity seems to work as expected
    - Only 3 functions to overwrite
    - Next : second type of material using the SPK (Second Piola Kirchhoff). However, this will have downside : huge overhead using python conversion
    - A next step woul dbe to use autodiff to help building such FF.


### PR review
#### SOFA PR review
- [#6159 [examples] Use CCD for example scene](https://github.com/sofa-framework/sofa/pull/6159)
Update comments. And update regression test 
→ Then ready
- [#6154 [SolidMechanics][FEM] Fix FastTetrahedralCorotationalForceField stiffness matrix assembly](https://github.com/sofa-framework/sofa/pull/6154)
Issue when loading mesh from GMesh. If you forward it to the topology container using src, or using link the result is not the same, and worse it is wrong. This is because sourcing will copy the edges but those edges are not computed the same way by the loader and the topology. Wait for the CI with all tests.
→ then ready
- [#6153 [Spring] Enable dynamic update of spring stiffness](https://github.com/sofa-framework/sofa/pull/6153)
Dynamically changing the stifness of springs was not possible until this PR. It is needed for SOFA.Diff
→ ready
- [#6152 [Core] DrawMesh\<Hexahedron\>: add quick test for quads when drawing hexa](https://github.com/sofa-framework/sofa/pull/6152)
This doesn't solve everything, it prevents crash but some topology will still not be drawn. We might fix the topology to compute those sub elements each time. 
→ ready
- [#6150 [Core] Move SceneCheckerVisitor out of the SceneChecking project into the core](https://github.com/sofa-framework/sofa/pull/6150)
Wait for the CI. Then fix/merge the python one.
→ then ready
- [#6146 [Simulation.Core] Fix BoundingBox initialization and updates](https://github.com/sofa-framework/sofa/pull/6146)
UPdates and initilization where broken because of a bug in the visitors. It could be increased but never shrank because it wasn't set to zero properly.
→ ready
- [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)
Wait for the update of builder to merge this PR. Make another PR to an option to activate the warning as error so that they are not activated by default.
→ keep to review
- [#6135 [Helper] FileRepository::findFile(): use the list of paths when given a dotted path](https://github.com/sofa-framework/sofa/pull/6135)
Let's wait for the tests
→ then ready
- [#6132 [FEM] Add support of pyramids elements](https://github.com/sofa-framework/sofa/pull/6132)
→ ready
- [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)
Test if a simple add would work instead of the `_doAdd_`
→ keep to review
- [#6128 [FEM] TetrahedralCorotationalFEMForceField fix stream functions](https://github.com/sofa-framework/sofa/pull/6128)
Wait for the CI then ready
→ then ready
- [#6124 [FEM] Refactor templates in latest FEM classes](https://github.com/sofa-framework/sofa/pull/6124)
Wait for the CI then ready
→ then ready
- [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
Still ongoing. Compatibility layer on C++ and CMake (deleted ODESolver repository is warned in CMake). Use the namespace *integrationscheme*
→ keep to review


#### SOFAPYTHON3 PR review
- [#621 add binding to convert elastic parameters to Lamé's parameters](https://github.com/sofa-framework/SofaPython3/pull/621)
It would be nice to see an example of this binding.
→ keep to review
- [#620 Fix/add/test Mat bindings](https://github.com/sofa-framework/SofaPython3/pull/620)
Related to the technical discussions. Some of the bindings were broken and no test was implemented. This PR fixes the one already implemented and add tests. But anyway, converting to numpy whould be the way to go when using matrix in python. Python "self" should return itsef for the binding to be supported by PyBind11
→ ready
- [#619 export symbols for BindingBase to be used in other libs](https://github.com/sofa-framework/SofaPython3/pull/619)
→ ready
- [#618 Replace deprecated PYBIND11_OVERLOAD* by PYBIND11_OVERRIDE*](https://github.com/sofa-framework/SofaPython3/pull/618)
Update the minimal required 2.6 version for PyBind11
→ keep to review
- [#617 [Python] Set the current cwd to the scene's path](https://github.com/sofa-framework/SofaPython3/pull/617)
We should avoid changing the current working directory. The path of the scene file should be added to the list of path. This PR is too breaking and we should merge the PR in SOFA
→ close
- [#616 Enable scene checking when launching through python](https://github.com/sofa-framework/SofaPython3/pull/616)
Enable scne checking when launching python3 scenes out of runSofa. Add a default bool 'applySceneCheck=true' so that it is possible to deactivate it when launching batches of scenes
→ keep to review

#### BEAMADAPTER PR review
- [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)
Wait for his modifications
→ keep to review


#### SHELL PR review
- [#19 [forcefield] TriangularShellForceField: draw element showing the measured values (color map)](https://github.com/SofaDefrost/Shell/pull/19)
Wait for conflict fixes 
→ then ready

### PR merged within the week
#### SOFA PR merged
- [#6155 [Visual] Instantiate VisualPointCloud for more DataTypes](https://github.com/sofa-framework/sofa/pull/6155)
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
- [#6149 [XML] Error handling when parsing](https://github.com/sofa-framework/sofa/pull/6149)
- [#6140 [Helper] Refactor SimpleTimer](https://github.com/sofa-framework/sofa/pull/6140)
- [#6143 [Topology][Mapping] Add swapping of triangle diagonals when mapping Quads-2-Triangles as an option](https://github.com/sofa-framework/sofa/pull/6143)
- [#6144 [Framework] Fix last warnings](https://github.com/sofa-framework/sofa/pull/6144)
- [#6138 [Type] Remove `VecView` class and update codebase to use `Vec` utilities instead](https://github.com/sofa-framework/sofa/pull/6138)
- [#6137 [Visual] VisualModelImpl: add data to optionally generate uv coords](https://github.com/sofa-framework/sofa/pull/6137)
- [#6136 [Visual] VisualModelImpl: clean apply transformations](https://github.com/sofa-framework/sofa/pull/6136)

#### SOFAPYTHON3 PR merged
- [#612 [Prefabs] Add modifiers](https://github.com/sofa-framework/SofaPython3/pull/612)

#### BEAMADAPTER PR merged
- [#224 [RodStraightSection] Fix rest shape double-offset for non-first sections](https://github.com/sofa-framework/BeamAdapter/pull/224)

#### SOFA.VTK PR merged
- [#4 [scenes] Fix RequiredPlugin warnings by using pluginName instead of name](https://github.com/SofaDefrost/SOFA.VTK/pull/4)


---

# 11/06/2026

### News

- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)


### PR review
#### SOFA PR review
- [#6146 [Simulation.Core] Fix BoundingBox initialization and updates](https://github.com/sofa-framework/sofa/pull/6146)
isSet is sometimes used for other purposes : defined by the user. This could be extended into data as a state. updateBBox should be renamed as updateVisualBBox
→ keep to review
- [#6145 [Framework] Cmake: set warnings-as-errors in all the Framework targets](https://github.com/sofa-framework/sofa/pull/6145)
When updating of VMs / CIs, warnings are to be expected therefore creating errors. Let's discuss this with Paul
→ keep to review
- [#6143 [Topology][Mapping] Add swapping of triangle diagonals when mapping Quads-2-Triangles as an option](https://github.com/sofa-framework/sofa/pull/6143)
In the scope of MMS, need to test locking cases in 2D
→ ready
- [#6140 [Helper] Refactor SimpleTimer](https://github.com/sofa-framework/sofa/pull/6140)
→ ready
- [#6138 [Type] Remove `VecView` class and update codebase to use `Vec` utilities instead](https://github.com/sofa-framework/sofa/pull/6138)
We could let Alex talk more about it, else ready
→ ready
- [#6137 [Visual] VisualModelImpl: add data to optionally generate uv coords](https://github.com/sofa-framework/sofa/pull/6137)
Computation of uv coords is now triggered through a data
→ ready
- [#6136 [Visual] VisualModelImpl: clean apply transformations](https://github.com/sofa-framework/sofa/pull/6136)
In init, the computeVisual was committing changes at each apply call. Minor refactoring and optim
→ ready
- [#6135 [Helper] FileRepository::findFile(): use the list of paths when given a dotted path](https://github.com/sofa-framework/sofa/pull/6135)
This PR is changing the behavior of file search in case of relative paths (relative to the list of paths). But it might bring perturbations with other libs. runSofa (+SofaPython3) and Python do not use the same, respectively the script path and the path from which you run Python. Sofa.Runtime could set the current working directory, consistently with runSofa. To be rediscussed
→ keep to review
- [#6125 [Simulation.Core] WorkerThread: fix memory leak/resource retention](https://github.com/sofa-framework/sofa/pull/6125)
Test has been added and fixed
→ ready
- [#6124 [FEM] Refactor templates in latest FEM classes](https://github.com/sofa-framework/sofa/pull/6124)
This PR should be discussed (it's for now more a PoC). Important we should avoid repeating things. Possibly deducing DoFs template, deducing elements might be more complicated when having mixed elements. Note that it also requires users to know the existing templates. Why not having two solutions : static type definition, or on-the-fly deduction
→ keep to review
- [#6117 [All] Introduce integration schemes](https://github.com/sofa-framework/sofa/pull/6117)
Compatibility layer could be added without effort. Fred might ask a colleague to review this dense work
→ keep to review
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
Wait for the [#6132](https://github.com/sofa-framework/sofa/pull/6132)
→ keep to review

#### SOFAPYTHON3 PR review
- [#612 [Prefabs] Add modifiers](https://github.com/sofa-framework/SofaPython3/pull/612)
Scene tests failing and typo in header
→ keep to review

#### SHELL PR review
- [#19 [forcefield] TriangularShellForceField: draw element showing the measured values (color map)](https://github.com/SofaDefrost/Shell/pull/19)
Conflict to solve then ready
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#6147 [CI] Only launch pixi action in sofa-framework](https://github.com/sofa-framework/sofa/pull/6147)
- [#6122 [LinearAlgebra] Factorize matrix bloc trait using concept](https://github.com/sofa-framework/sofa/pull/6122)
- [#6096 [Helper] FileSystem: refactor using std::filesystem](https://github.com/sofa-framework/sofa/pull/6096)
- [#6116 [Simulation.Core] WorkerThread: fix use-after-free crash with ultra-short Task](https://github.com/sofa-framework/sofa/pull/6116)
- [#6133 [FEM.Elastic] Remove complex unproductive stiffness matrix data structure](https://github.com/sofa-framework/sofa/pull/6133)
- [#6139 [FEM.Elastic] introduce virtual method called before force derivatives](https://github.com/sofa-framework/sofa/pull/6139)
- [#6113 [Framework] Fix more warnings (msvc)](https://github.com/sofa-framework/sofa/pull/6113)
- [#6141 [GUI] Factorize camera related code to use in child class](https://github.com/sofa-framework/sofa/pull/6141)
- [#6087 [Simulation] Mapping graph visitors](https://github.com/sofa-framework/sofa/pull/6087)

#### BEAMADAPTER PR merged
- [#230 [mapping] BeamProjectionDifferenceMultiMapping: cleaning initial value](https://github.com/sofa-framework/BeamAdapter/pull/230)

#### DOC PR merged
- [#221 Drop polyfill as it is a potential threat](https://github.com/sofa-framework/doc/pull/221)

#### SOFAGLFW PR merged
- [#282 Restore the screenshot binding](https://github.com/sofa-framework/SofaGLFW/pull/282)
- [#281 Fix scale issue and gizmo not showing when reloading scene](https://github.com/sofa-framework/SofaGLFW/pull/281)

#### SHELL PR merged
- [#20 [forcefield] TriangularShellForceField: changes inheritance ](https://github.com/SofaDefrost/Shell/pull/20)


---

# 04/06/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
- The SOFA consortium was present at ICRA 2026 in Vienna. We presented the framework at the workshop [**Synthetic Data for Robot Learning**](https://sites.google.com/view/icra-2026-sdrl-workshop/home) ! Many interesting discussions and presentations there ! 

### Technical Discussions

### PR review
#### SOFA PR review
- [#6141 [GUI] Factorize camera related code to use in child class](https://github.com/sofa-framework/sofa/pull/6141)
→ ready
- [#6139 [FEM.Elastic] introduce virtual method called before force derivatives](https://github.com/sofa-framework/sofa/pull/6139)
Not used directly in the COre but needed for the hyperelastic forcefields. It mimics design already present in classical forcefield in addForce.
→ ready
- [#6133 [FEM.Elastic] Remove complex unproductive stiffness matrix data structure](https://github.com/sofa-framework/sofa/pull/6133)
Remove the local factorized version of stiffness matrix because it seems to be slowing down results. This is certainly due to the use of the Voigt mapping that is difficult to be optimized by the compiler. The benchmarks show real speedup. We can see the speedupt everywhere except for tetra on ubuntu. Anyway, this is not a "dealbreaker" because it still simplify the API for not too much loose. 
→ ready
- [#6132 [FEM] Add support of pyramids elements](https://github.com/sofa-framework/sofa/pull/6132)
Alex will add the example scene as a regression test. This PR requires reviews ! 
→ keep to review
- [#6130 [CORE] Add remove function in BaseLink](https://github.com/sofa-framework/sofa/pull/6130)
Add a remove function in the base class. Unit tests incoming
→ wip
- [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)
This fixes an inssue in the BaseLink class implementing an non-virtual add class that is overriden in the child class. Unit tests incoming too.  
→ wip
- [#6128 [FEM] TetrahedralCorotationalFEMForceField fix stream functions](https://github.com/sofa-framework/sofa/pull/6128)
Adds the stream operator to the structure TetrahedronInformation. Internaly precomputed information required for the ForceField to work.
→ wip 
- [#6125 [Simulation.Core] WorkerThread: fix memory leak/resource retention](https://github.com/sofa-framework/sofa/pull/6125)
It only adds a test to show the error, the fix will come soon.
→ WIP
- [#6124 [FEM] Refactor templates in latest FEM classes](https://github.com/sofa-framework/sofa/pull/6124)
We would also like to remove the prefix 'Element' from forcefields names. But the issue is that this name already exists as a "prefab" instanciating the proper template given the topology. In the real prefabs we expect the user to specify the element type once. So it would be great to also have a way to only specify once the element type, as a template for every type or as a component in the scene 'Tetrahedron'. For this PR we will start by removing the templated classes and add it to the template. 
→ keep to review
- [#6122 [LinearAlgebra] Factorize matrix bloc trait using concept](https://github.com/sofa-framework/sofa/pull/6122)
Fix unit tests. And launch all tests then ready
→ keep to review
- [#6116 [Simulation.Core] WorkerThread: fix use-after-free crash with ultra-short Task](https://github.com/sofa-framework/sofa/pull/6116)
→ ready
- [#6087 [Simulation] Mapping graph visitors](https://github.com/sofa-framework/sofa/pull/6087)
We could discuss at one point efficiency of sharing this mapping graph in the scene instead of having local version of it. (matrix assemply + ODE)
→ ready
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
Wait for #6133 
→ then ready

#### BEAMADAPTER PR review
- [#231 [src] Add option to get the tip dof id of a beam/wire](https://github.com/sofa-framework/BeamAdapter/pull/231)
Add a data that gives the tip if f the tool. Scene test is failing, it'll need to be fixed
→ wip
- [#230 [mapping] BeamProjectionDifferenceMultiMapping: cleaning initial value](https://github.com/sofa-framework/BeamAdapter/pull/230)
→ ready
- [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)
Fixing 2 bugs, the first one is real and the fix is good. Second bug might not be a real bug actually. The proposed fix is correct regarding the description, but Erik is not sure the original issue is actually one. Waiting for his answer
→ keep to review
- [#224 [RodStraightSection] Fix rest shape double-offset for non-first sections](https://github.com/sofa-framework/BeamAdapter/pull/224)
Review have been made by Erik, catching mistake in logic. Let's wait for his response
→ keep to review

#### SOFAGLFW PR review
- [#281 Fix scale issue and gizmo not showing when reloading scene](https://github.com/sofa-framework/SofaGLFW/pull/281)
Fixes the reloading of a scene.
→ ready 

#### REGRESSION PR review
- [#109 [Python] SofaRegressionProgram: move all related files to a new cmake "project" and install](https://github.com/sofa-framework/Regression/pull/109)
This will not break compilation because the option is not on by default. Let's merge this and deal with the presets once we have the finale name. 
→ ready

#### SHELL PR review
- [#20 [forcefield] TriangularShellForceField: changes inheritance ](https://github.com/SofaDefrost/Shell/pull/20)
Changes inheritance to inherit from the new elasticity classes. Ci is failing but it is unrealated to this PR, we will need to fix it in another PR.
→ ready
- [#19 [forcefield] TriangularShellForceField: draw element showing the measured values (color map)](https://github.com/SofaDefrost/Shell/pull/19)
Wait for her to tell us that she finished to copy missing features
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#6099 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6099)
- [#6134 [type] Add missing TypeTrait.h in CMakeList](https://github.com/sofa-framework/sofa/pull/6134)
- [#6121 [all] Factorize primitive numeric types reflection](https://github.com/sofa-framework/sofa/pull/6121)
- [#6103 [plugins] Change Cosserat plugin GIT_REF from master to main](https://github.com/sofa-framework/sofa/pull/6103)

#### SOFAPYTHON3 PR merged
- [#613 [Prefabs] Fix ExtractGeometry](https://github.com/sofa-framework/SofaPython3/pull/613)
- [#614 Ensure stdout and stderr are not None before flushing](https://github.com/sofa-framework/SofaPython3/pull/614)


---
# 28/05/2026

### News 
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
### Technical discussions
- [#6099 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6099)
Paul will work on it
→ keep to review


### PR review
#### SOFA PR review
- [#6132 [FEM] Add support of pyramids elements](https://github.com/sofa-framework/sofa/pull/6132)
Alex will add the example scene as a regression test. This PR requires reviews
→ keep to review
- [#6130 [CORE] Add remove function in BaseLink](https://github.com/sofa-framework/sofa/pull/6130)
Work to be done
→ wip
- [#6129 [CORE] Refactoring add functions from BaseLink and Link](https://github.com/sofa-framework/sofa/pull/6129)
Work to be done
→ wip
- [#6128 [FEM] TetrahedralCorotationalFEMForceField fix stream functions](https://github.com/sofa-framework/sofa/pull/6128)
Work to be done
→ wip
- [#6125 [Simulation.Core] WorkerThread: fix memory leak/resource retention](https://github.com/sofa-framework/sofa/pull/6125)
This adds a new test showing a current memory leak in the WorkerThread
→ keep to review
- [#6122 [LinearAlgebra] Factorize matrix bloc trait using concept](https://github.com/sofa-framework/sofa/pull/6122)
→ ready
- [#6121 [all] Factorize primitive numeric types reflection](https://github.com/sofa-framework/sofa/pull/6121)
Now all reflections are available in TypeTrait.h, only the VecTypes are not covered due to constexpr status
→ ready
- [#6113 [Framework] Fix more warnings (msvc)](https://github.com/sofa-framework/sofa/pull/6113)
Reviews taken into account
→ ready
- [#6103 [plugins] Change Cosserat plugin GIT_REF from master to main](https://github.com/sofa-framework/sofa/pull/6103)
CI has been updated
→ ready

#### SHELL PR review
- [#20 [forcefield] TriangularShellForceField: changes inheritance ](https://github.com/SofaDefrost/Shell/pull/20)
Changes inheritance to inherit from the new elasticity classes. Ci is failing but it is unrealated to this PR, we will need to fix it in another PR.
→ ready
- [#19 [forcefield] TriangularShellForceField: draw element showing the measured values (color map)](https://github.com/SofaDefrost/Shell/pull/19)
Wait for her to tell us that she finished to copy missing features
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#6119 [LinearSolver,LinearSystem] Include appropriate inl to no longer on extern symbols](https://github.com/sofa-framework/sofa/pull/6119)
- [#6131 [FEM.Elastic] Expose potential energy getter in FEM force fields](https://github.com/sofa-framework/sofa/pull/6131)
- [#6115 [all] Fix float compilation](https://github.com/sofa-framework/sofa/pull/6115)
- [#6126 [CI] Fix build_and_test script](https://github.com/sofa-framework/sofa/pull/6126)
- [#6123 [GitHub] Prefix actions for better readibility](https://github.com/sofa-framework/sofa/pull/6123)
- [#6075 [Visual] Fix crash when texturename is not leading to a valid texture file](https://github.com/sofa-framework/sofa/pull/6075)
- [#6120 [defaulttype] Fix VecN type when compiling with float](https://github.com/sofa-framework/sofa/pull/6120)
- [#6118 [SofaCarving] Clean the handleEvent method to have less conditions and also remove some Data](https://github.com/sofa-framework/sofa/pull/6118)
- [#6112 [GitHub] Revise CONTRIBUTING.md for clarity and updates](https://github.com/sofa-framework/sofa/pull/6112)
- [#6108 [Pixi] Fix pixi compilation for CUDA related plugins](https://github.com/sofa-framework/sofa/pull/6108)
- [#6093 [Sofa.GL] DrawToolGL: improve indices text rendering quality](https://github.com/sofa-framework/sofa/pull/6093)
- [#5905 [Lifecycle] v26.06 : SOFA_HEADER_DEPRECATED](https://github.com/sofa-framework/sofa/pull/5905)

#### SOFAPYTHON3 PR merged
- [#614 Ensure stdout and stderr are not None before flushing](https://github.com/sofa-framework/SofaPython3/pull/614)
- [#611 Fix float compilation](https://github.com/sofa-framework/SofaPython3/pull/611)

#### SOFASPHFLUID PR merged
- [#21 Update collision model class names in includes](https://github.com/sofa-framework/SofaSphFluid/pull/21)

#### SOFTROBOTS.INVERSE PR merged
- [#85 [constraint] YoungModulusActuator: cleaning](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/85)
- [#84 Update include path for task scheduling](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/84)

#### MODELORDERREDUCTION PR merged
- [#175 Update paths for collision models](https://github.com/SofaDefrost/ModelOrderReduction/pull/175)

#### SOFA.VTK PR merged
- [#3 Propagate 'pentahedra->prisms' rename from SOFA](https://github.com/SofaDefrost/SOFA.VTK/pull/3)


---

# 21/05/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
- Scientific & Technical Committees with members take place this week
- A SOFA paper could be a good idea to:
    - provide a up-to-date pitch for SOFA
    - highlight the current features
    - share our vision of the project


### Technical Discussions
- Fork the CollisionAlgorithm plugin (GPL) at InfinyTech3D, including history and reference to the original project
- Regression in Python is fully home-made
- [#6103 [plugins] Change Cosserat plugin GIT_REF from master to main](https://github.com/sofa-framework/sofa/pull/6103)
    - The actual maintained branch is the main branch
    - We would like to build it in the CI at one point
    - We will test it in the CI by creating a PR adding it to the supported plugins
- SofaImplicitField, SofaDistanceGrid, Cosserat officially supported ?
    - It has been accepted to put the two first as supported as they are already tested and built. We could also take them out of the main repository. 
    - Cosserat will wait for the CI to say it is good
- Documentation of the plugin [SofaPyhon3](https://sofa-framework.github.io/doc/plugins/usual-plugins/python-scripting/)
    - OK to simplify the documentation
    - Having a readthedoc is fine for self-contained Python project, SofaPython3 should be merged within SOFA and its documentation too
    - a first step could be to merged the plugin within the SOFA repository as the Sofa.GL repositories
- Float compilation
    - We want to keep it but we need to test it on the CI somehow


### PR review
#### SOFA PR review
- [#6118 [SofaCarving] Clean the handleEvent method to have less conditions and also remove some Data](https://github.com/sofa-framework/sofa/pull/6118)
Need to incorporate the review changes 
→ then ready
- [#6116 [Simulation.Core] WorkerThread: fix use-after-free crash with ultra-short Task](https://github.com/sofa-framework/sofa/pull/6116)
In the process of parallelizing an algo, Fred found a crash due to the deleting of small task before re-using it. This PR is currently to show the issue, he will push the fix soon in this same PR.  
→ wip
- [#6115 [All] Fix float compilation](https://github.com/sofa-framework/sofa/pull/6115)
→ ready
- [#6113 [Framework] Fix more warnings (msvc)](https://github.com/sofa-framework/sofa/pull/6113)
Need review
→ keep to review
- [#6112 [GitHub] Revise CONTRIBUTING.md for clarity and updates](https://github.com/sofa-framework/sofa/pull/6112)
→ ready
- [#6108 Fix Pixi compilation for CUDA related plugins](https://github.com/sofa-framework/sofa/pull/6108)
→ ready
- [#6105 [Type] Standardize extern template instantiations for vector](https://github.com/sofa-framework/sofa/pull/6105)
We need benchmarks to make sure there is no overhead
→ wip
- [#6103 [plugins] Change Cosserat plugin GIT_REF from master to main](https://github.com/sofa-framework/sofa/pull/6103)
→ see technical discussions
- [#6099 [CI] Update Pixi lockfile](https://github.com/sofa-framework/sofa/pull/6099)
Wait for  [#6108](https://github.com/sofa-framework/sofa/pull/6108)
→ keep to review
- [#6096 [Helper] FileSystem: refactor using std::filesystem](https://github.com/sofa-framework/sofa/pull/6096)
Reviews to be taken into account
→ then ready
- [#6087 [Simulation] Mapping graph visitors](https://github.com/sofa-framework/sofa/pull/6087)
Need full review. This pr enables now more complex mapping configuration unrelated to the simulation graph.
→ keep to review
- [#6075 [Visual] Fix crash when texturename is not leading to a valid texture file](https://github.com/sofa-framework/sofa/pull/6075)
Changes taking into account reviews. Launch the tests then ready
→ wait for CI then ready
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
Benchmarks done by Paul, implementation produces correct results. The support of Prisms could be added to the list
→ keep to review
- [#6069 [FEM.Elastic] Cache stiffness matrices before computations](https://github.com/sofa-framework/sofa/pull/6069)
→ keep to review
- [#5905 [Lifecycle] v26.06 : SOFA_HEADER_DEPRECATED](https://github.com/sofa-framework/sofa/pull/5905)
→ ready

#### SOFAPYTHON3 PR review
- [#611 Fix float compilation](https://github.com/sofa-framework/SofaPython3/pull/611)
This enables the compilation in float. The Python bindings with Vec3 will not be able to generate Vec3f bindings.
→ ready

#### BEAMADAPTER PR review
- [#228 Fix wires with 3+ sections: initTopology accumulation + chained-section rest frame](https://github.com/sofa-framework/BeamAdapter/pull/228)
PR is not passing the tests
→ keep to review
- [#224 [RodStraightSection] Fix rest shape double-offset for non-first sections](https://github.com/sofa-framework/BeamAdapter/pull/224)
A priori AI-assisted PRs. InfinyTech3D will be reviewing it
→ keep to review


#### REGRESSION PR review
- [#109 [Python] SofaRegressionProgram: move all related files to a new cmake "project" and install](https://github.com/sofa-framework/Regression/pull/109)
Conflicts to solve. The CI should activate the flag `APPLICATION_SOFAREGRESSIONPROGRAM=ON` in the presets. Then, ready
→ keep to review

#### SOFAMJEDFEM PR review
- [#7  Update with the new registration mechanism ](https://github.com/sofa-framework/SofaMJEDFEM/pull/7)
→ ready

### PR merged within the week
#### SOFA PR merged
- [#6092 [Sofa.GL] DrawToolGL: Auto-scale indices display based on camera distance](https://github.com/sofa-framework/sofa/pull/6092)
- [#6083 [Framework] Fix more warnings (clang, macos)](https://github.com/sofa-framework/sofa/pull/6083)
- [#6095 [Helper] FileSystem: add more unittests](https://github.com/sofa-framework/sofa/pull/6095)
- [#6110 [Mass] Support prisms in mass](https://github.com/sofa-framework/sofa/pull/6110)
- [#6106 [Type] Add streaming deserialization for vector<std::string>](https://github.com/sofa-framework/sofa/pull/6106)

#### SOFAPYTHON3 PR merged
- [#606 Component is the new controller](https://github.com/sofa-framework/SofaPython3/pull/606)

#### BEAMADAPTER PR merged
- [#229 Fix float compilation](https://github.com/sofa-framework/BeamAdapter/pull/229)

#### REGRESSION PR merged
- [#112 [Python] Add optional flag to disable printing from the SOFA side](https://github.com/sofa-framework/Regression/pull/112)
- [#110 [Python] add duration for all regression test (even if it fails)](https://github.com/sofa-framework/Regression/pull/110)
- [#111 [Python] Fix errors introduced by the ProgressHandler PR](https://github.com/sofa-framework/Regression/pull/111)


---

# 07/05/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)


### Technical Discussions
- Short question from Leo : *how to build an augmented system for constraints so that they can be solved directly*
    - Alex started to work on this, it is paused for now (still on the roadmap)
    - Possibly using InteractionForceField
- Presentation by Lucas Burel : save and load snapshots of a simulation
    - Struggling with using Links extraction
    - Graph structure not saved: need to load the scene
    - Next
        - Work on internal state
        - Use Python to detect corner cases
    - Contact cases could be a bit complex to export
- Disturbances on the CI due to work on VM (Inria's infrastructure)


### PR review
#### SOFA PR review
- [#6109 [SofaCarving] CarvingManager: use checkEventType instead of dynamic_cast-ing](https://github.com/sofa-framework/sofa/pull/6109)
→ ready
- [#6108 Fix pixi compilation for CUDA related plugins](https://github.com/sofa-framework/sofa/pull/6108)
Let's wait for the CI then ready
→ ready
- [#6106 [Type] Add streaming de-serialization for vector<std::string>](https://github.com/sofa-framework/sofa/pull/6106)
Implement a missing serialization for vector of strings. This is for Lucas's work. Wait for the scene tests.
→ keep to review
- [#6105 [Type] Standardize extern template instantiations for vector](https://github.com/sofa-framework/sofa/pull/6105)
Instead of having the compiler to instantiate it every time. This PR ensure the compiler always use the explicitly instantiated version. But overhead might appear. Needs to be investigated.
→ wip
- [#6103 [plugins] Change Cosserat plugin GIT_REF from master to main](https://github.com/sofa-framework/sofa/pull/6103)
Let's discuss it next time.
→ keep to review
- [#6102 [Core] Fix: avoid extra ';' in macro causing massive warnings](https://github.com/sofa-framework/sofa/pull/6102)
Wait for ci then ready
→ ready
- [#6099 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6099)
Need to first merge the one fixing the CUDA compilation. Then update this one to see if it fixes compilation.
→ keep to review
- [#6096 [Helper] FileSystem: refactor using std::filesystem](https://github.com/sofa-framework/sofa/pull/6096)
need real reviews
→ keep to review
- [#6095 [Helper] FileSystem: add more unittests](https://github.com/sofa-framework/sofa/pull/6095)
→ ready
- [#6093 [Sofa.GL] DrawToolGL: improve indices text rendering quality](https://github.com/sofa-framework/sofa/pull/6093)
→ ready
- [#6092 [Sofa.GL] DrawtoolGL: Auto-scale indices display based on camera distance](https://github.com/sofa-framework/sofa/pull/6092)
→ ready
- [#6089 [Example] Convert Torusfall XML scene to SofaPython3 scene](https://github.com/sofa-framework/sofa/pull/6089)
Move this scene in SofaPython3 examples. 
→ closed
- [#6083 [Framework] Fix more warnings (clang, macos)](https://github.com/sofa-framework/sofa/pull/6083)
The fix here really removes a warning on implicit cast to bool. The rest is out of this PR scope. 
→ ready
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
Paul will generate the CPU regression files and test the GPU one. 
→ keep to review
- [#6069 [FEM.Elastic] Cache stiffness matrices before computations](https://github.com/sofa-framework/sofa/pull/6069)
Alex found similar results on Windows. On other OS, we also have increase of performances. Compare Linux performance. A recent change introduced the Voigt mapping, this might have affected the performances.
With the current code, it is better to only rely on the assembled matrix, so if this is the case, we have to remove the currently implemented non-assembled version.
→ keep to review
- [#5899 [Lifecycle] v26.06 : SOFA_ATTRIBUTE_DEPRECATED ](https://github.com/sofa-framework/sofa/pull/5899)
Need to be merged ASAP. Need last reviews then ready
→ ready


#### DOC PR review
- [#218 Update doc with Pixi installation](https://github.com/sofa-framework/doc/pull/218)
Merge comments then ready
→ ready

#### REGRESSION PR review
- [#108 [Python] Remove hard dependency to tqdm if progress bar are not needed](https://github.com/sofa-framework/Regression/pull/108)
Removes tqdm as a required dependency. Now if it is not installed, no progress bar is shown
→ ready
- [#107 [Python] add duration for each regression test](https://github.com/sofa-framework/Regression/pull/107)
Add time tracking for regression test
→ready 
- [#105 [scripts] Fix ReplayState class to use the IO method and add the id of scene to replay form the input list](https://github.com/sofa-framework/Regression/pull/105)
→ waiting for Erik feedback, then ready

#### SOFTROBOTS.INVERSE PR review
- [#83 [Lifecycle] Removal of computeResidual and rebuildSystem](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/83)
Related to [#5899](https://github.com/sofa-framework/sofa/pull/5899)
→ ready


### PR merged within the week
#### SOFA PR merged
- [#6061 [Mass] Introduce element-agnostic FEM mass](https://github.com/sofa-framework/sofa/pull/6061)
- [#6090 [Visual] draw more lines for LineAxis and VisualGrid](https://github.com/sofa-framework/sofa/pull/6090)

#### REGRESSION PR merged
- [#106 [scripts] Fix error check to use error_by_dof](https://github.com/sofa-framework/Regression/pull/106)

#### COSSERAT PR merged
- [#174 Fixing the applyJT function in Strain2RigidCosseratMaping | The way the force propagates along the rod still needs to be verified. ](https://github.com/SofaDefrost/Cosserat/pull/174)
- [#176 Fix the Strain to Rigid  branch : Remove comments  ](https://github.com/SofaDefrost/Cosserat/pull/176)

---

# 30/04/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
- First demos by Tristan Cordeboeuf for VFX with SOFA


### Technical Discussions
- Alex presents his work on symbolic automatic differentiation plugin for SOFA
    - new tool to implement new FEM models
    - based on nothing, on a symbolic library SOFA.Symbolic made with AI that has only one dependency which is SOFA
    - only needs the implementation the energy computation in one element (in the `energyFunction` function)
    - At init the forcefield will generate/compile the derived functions (gradient for the force and hessian for the stiffness matrix)
    - Using hash of the symbolic expression, it is able to cache the compiled functions to avoid rebuilding at each launch
    - Can be used to derive the forces with respect to the parameters for differentiable simulation using the SOFA.Diff plugin
    - Wish-list
        - Python bindings could be added in order to create new forcefield in Python using energy expression 
        - It could be thought how to make so that user could still change the mechanical parameters of the material law while the simulation is running
        - It would be nice to abstract this for all types of elements
- Leo will present in an upcoming SOFA dev meeting his Sofa.Diff plugin. Release and presentation coming soon. Stay tuned!
- Paul is working on a big refactoring of ODESolvers and AnimationLoop to enable the use of NewtonSolver with Lagrangian constraints that'll break a bit the API. He will make a presentation of the design in upcoming meeting. 
- Documentation process should be updated
    - the master branch as a working version
    - the website should display only the latest release (currently v25.12)
- Duplication of FEM based forcefield/mass (with Alex's recent contributions)
    - Promotion and presentation at the next release (v26.06)
    - Switch all scenes using the new components
    - Start the deprecation (v26.12) to plan a deletion (v27.12 or later)
    - We don't ant to delete the old one directly, to make sure demos are stable and behaves the same before. 
    - Still not compatible with topological changes
    - Engine could also be implemented to allow user to input the total mass (instead of mass density)
    
### PR review
#### SOFA PR review
- [#6096 [Helper] FileSystem: refactor using std::filesystem](https://github.com/sofa-framework/sofa/pull/6096)
Wait for the CI to run all tests that might depends on filesystem. 
→ keep to review
- [#6095 [Helper] FileSystem: add more unittests](https://github.com/sofa-framework/sofa/pull/6095)
Take comment into account
→ then ready
- [#6093 [Sofa.GL] DrawToolGL: improve indices text rendering quality](https://github.com/sofa-framework/sofa/pull/6093)
→ ready
- [#6092 [Sofa.GL] DrawtoolGL: Auto-scale indices display based on camera distance](https://github.com/sofa-framework/sofa/pull/6092)
Take review into account
→ then ready
- [#6090 [Visual] draw more lines for LineAxis and VisualGrid](https://github.com/sofa-framework/sofa/pull/6090)
→ ready
- [#6089 [Example] Convert Torusfall XML scene to SofaPython3 scene](https://github.com/sofa-framework/sofa/pull/6089)
A question on the fact that why having this as an exception in the examples ? We should do this for all examples. Wait for Fred's answer.  
→ keep to review
- [#6087 [Simulation] Mapping graph visitors](https://github.com/sofa-framework/sofa/pull/6087)
Continue to work on it, soon to be ready. Needs reviews.
→ keep to review
- [#6083 [Framework] Fix more warnings (clang, macos)](https://github.com/sofa-framework/sofa/pull/6083)
Wait for his answer and for Ubuntu CI
→ then ready
- [#6081 [LinearSystem] Check if state is mapped to contribute to the global vector](https://github.com/sofa-framework/sofa/pull/6081)
This is mergeable because it will not affect non-problematic scenes. And the one that'll break already have warning telling what to do. It actually breaks simulations that should not work normally. 
→ ready
- [#6073 [Diffusion] Explicit MechanicalObject link](https://github.com/sofa-framework/sofa/pull/6073)
Instead of searching it in the init, we should use the feature of the SingleStateAccessor. Hugo will discuss it with him
→ wip
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
Need to generate CPU regression files to test them against a GPU execution of the scenes to make sure it follows the CPU behavior properly. Based on [#6069](https://github.com/sofa-framework/sofa/pull/6069)
→ keep to review
- [#6069 [FEM.Elastic] Cache stiffness matrices before computations](https://github.com/sofa-framework/sofa/pull/6069)
Need to run the tests of increasing the mesh size again (on Windows). Performance comparison with legacy codes. Ideally to be discussed with Fred. Not ready by itself, and if ready, it would be that we can simplify some implementation.
→ keep to review
- [#6061 [Mass] Introduce element-agnostic FEM mass](https://github.com/sofa-framework/sofa/pull/6061)
Nodal definition of properties should then allow us to model real heteregeneous materials. Check nodal values (mass, Poisson ratio) is not always meaningful.
→ ready

#### SOFAPYTHON3 PR review
- [#606 Component is the new controller](https://github.com/sofa-framework/SofaPython3/pull/606)
→ ready

#### DOC PR review
- [#218 Update doc with Pixi installation](https://github.com/sofa-framework/doc/pull/218)
Adds documentation on Pixi, modifying the recommended and alternative methods for building SOFA. 
→ review upcoming from Paul, then ready

#### REGRESSION PR review
- [#106 [scripts] Fix error check to use error_by_dof](https://github.com/sofa-framework/Regression/pull/106)
Error was tested against the wrong one. This PR fixes it and use the real error by DoF
→ ready
- [#105 [scripts] Fix ReplayState class to use the IO method and add the id of scene to replay form the input list](https://github.com/sofa-framework/Regression/pull/105)
Enables to replay the regression when it fails to understand more what's happening
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#6086 [Core] Clarify how the visitor knows if a state is mapped or not](https://github.com/sofa-framework/sofa/pull/6086)
- [#6057 [visual] VisualModelImpl: add resetMaterial variable](https://github.com/sofa-framework/sofa/pull/6057)
- [#6094 [Engine.Select] Explicit template instantiation for BaseROI and export to API](https://github.com/sofa-framework/sofa/pull/6094)
- [#6079 [SofaCUDA] CMake: Remove old options](https://github.com/sofa-framework/sofa/pull/6079)
- [#6078 [FEM.Elastic] FEMForcefield: implement computeBBox](https://github.com/sofa-framework/sofa/pull/6078)
- [#6084 [Core, Simulation.Core] MSVC: fix inconsistent linkages](https://github.com/sofa-framework/sofa/pull/6084)
- [#6067 [LinearSystem] ConstantSparsityPatternSystem: change key type to support bigger meshes](https://github.com/sofa-framework/sofa/pull/6067)

#### SOFAPYTHON3 PR merged
- [#609 Acquire gil for the full scope of the lifetime returned matrix](https://github.com/sofa-framework/SofaPython3/pull/609)

#### BEAMADAPTER PR merged
- [#222 [All] Deprecations: fix type::Vec casting and BaseObject with BaseComponent](https://github.com/sofa-framework/BeamAdapter/pull/222)
- [#219 [InterventionalRadiologyController] fix when giving 0 as index for fixFirstNodesWithUntil](https://github.com/sofa-framework/BeamAdapter/pull/219)


---


# 23/04/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)


### PR review
#### SOFA PR review
- [#6093 [Sofa.GL] DrawToolGL: improve indices text rendering quality](https://github.com/sofa-framework/sofa/pull/6093)
Make the indices readable with white background. Need real review.
→ keep to review
- [#6092 [Sofa.GL] DrawtoolGL: Auto-scale indices display based on camera distance](https://github.com/sofa-framework/sofa/pull/6092)
Make the show indices automatically scaled. Need real review.
→ keep to review
- [#6090 [Visual] draw more lines for LineAxis and VisualGrid](https://github.com/sofa-framework/sofa/pull/6090)
Because those two objects are components, we would prefer this number to be added as a data. Maybe a video or puicture of the artifact to better understand the issue would be good. 
→ keep to review
- [#6089 [Example] Convert Torusfall XML scene to SofaPython3 scene](https://github.com/sofa-framework/sofa/pull/6089)
Might be useful to add it in the PerformanceRegressionTests. Wait for scene and regression tests 
→ then ready
- [#6086 [Core] Clarify how the visitor knows if a state is mapped or not](https://github.com/sofa-framework/sofa/pull/6086)
Unify the check on the mapped state
→ ready
- [#6084 [Core, Simulation.Core] MSVC: fix inconsistent linkages](https://github.com/sofa-framework/sofa/pull/6084)
Wait for the Macos to be green, it crashed
→ then ready
- [#6083 [Framework] Fix more warnings (clang, macos)](https://github.com/sofa-framework/sofa/pull/6083)
Need to take a look at the change on         `FSEventStreamSetDispatchQueue(m_eventStream, dispatch_get_main_queue());`
→ keep to review
- [#6081 [LinearSystem] Check if state is mapped to contribute to the global vector](https://github.com/sofa-framework/sofa/pull/6081)
This pull request fix one bugs which make the scene broken, so what do we do with this PR ? Maybe put the scene as a regression test in the PR at the end. Wait for Alex comment on this PR. 
→ keep to review
- [#6079 [SofaCUDA] CMake: Remove old options](https://github.com/sofa-framework/sofa/pull/6079)
→ ready
- [#6075 [Visual] Fix crash when texturename is not leading to a valid texture file](https://github.com/sofa-framework/sofa/pull/6075)
'findFile' is already used in 'getFullPAth'. So the real check should be to only check if the file exists. 
→ keep to review
- [#6074 [all] Apply template method pattern to SOFA Core](https://github.com/sofa-framework/sofa/pull/6074)
Maybe the rotation finder could be suppressed from the API.
→ keep to review
- [#6073 [Diffusion] Explicit MechanicalObject link](https://github.com/sofa-framework/sofa/pull/6073)
Waiting for the answer of Gaetan. 
→ keep to review
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
We need to compare it against the CPU version using Regression tests. In the future such test might be done using V&V pipeline.
→ keep to review
- [#6069 [FEM.Elastic] Cache stiffness matrices before computations](https://github.com/sofa-framework/sofa/pull/6069)
Wait for Alex investigation
→ keep to review
- [#6067 [LinearSystem] ConstantSparsityPatternSystem: change key type to support bigger meshes](https://github.com/sofa-framework/sofa/pull/6067)
→ ready
- [#6061 [Mass] Introduce element-agnostic FEM mass](https://github.com/sofa-framework/sofa/pull/6061)
Resolve remaining discussions 
→ then ready

#### SOFAPYTHON3 PR review
- [#609 Acquire gil for the full scope of the lifetime returned matrix](https://github.com/sofa-framework/SofaPython3/pull/609)
Fix a crash on addKToMatrix
→ ready
- [#606 Component is the new controller](https://github.com/sofa-framework/SofaPython3/pull/606)
Change the date on the license and wait for Damien's review. 
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#6085 [test] Unit test describing visitor behavior](https://github.com/sofa-framework/sofa/pull/6085)
- [#6080 [Mapping] SkinningMapping: compute weights from position](https://github.com/sofa-framework/sofa/pull/6080)
- [#6068 [LinearSolver.Direct] Add some unit tests](https://github.com/sofa-framework/sofa/pull/6068)

#### COSSERAT PR merged
- [#169 Cosserat: Correction des tutoriels ET ajout de la fonction draw dans HookeSeratDiscretMapping](https://github.com/SofaDefrost/Cosserat/pull/169)

---
# 16/04/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)

### Technical discussion
- Alex talked about a new plugin he made using symbolic calculus to express new forcefield by only giving the energy function. He will make a full demonstration next week.

### PR review
#### SOFA PR review
- [#6084 [Core, Simulation.Core] MSVC: fix inconsistent linkages](https://github.com/sofa-framework/sofa/pull/6084)
This fixes warning because the fwd.h header is forwarding an external implementation, thus breaking the import/export mechanism. The solution is good, but we might think of other ones. Let's discuss it at the next dev-meeting
→ keep to review
- [#6083 [Framework] Fix more warnings (clang, macos)](https://github.com/sofa-framework/sofa/pull/6083)
Need real review because it was made with AI.
→ keep to review
- [#6080 [Mapping] SkinningMapping: compute weights from position](https://github.com/sofa-framework/sofa/pull/6080)
This is mandatory for pre-stressed model.
→ ready
- [#6079 [SofaCUDA] CMake: Remove old options](https://github.com/sofa-framework/sofa/pull/6079)
It would be preferred to leave the possibility to deactivate the DOUBLE compilation. So, let's keep the option but put it to on by default.
→ keep to review
- [#6078 [FEM.Elastic] FEMForcefield: implement computeBBox](https://github.com/sofa-framework/sofa/pull/6078)
→ ready
- [#6075 [Visual] Fix crash when texturename is not leading to a valid texture file](https://github.com/sofa-framework/sofa/pull/6075)
→ keep to review
- [#6074 [all] Apply template method pattern to SOFA Core](https://github.com/sofa-framework/sofa/pull/6074)
→ keep to review
- [#6073 [Diffusion] Explicit MechanicalObject link](https://github.com/sofa-framework/sofa/pull/6073)
All ForceFields are SingleStateAccessor, which are member called mstate and already are a link to the mechanical state. Let's wait for Gaetan's feedback.
→ keep to review
- [#6071 [SofaCUDA] ElementFEMForceField: Generic CUDA implementation](https://github.com/sofa-framework/sofa/pull/6071)
This PR is a first CUDA version that has the merit to exists. We expected that this implementation could be closer to the CPU version. But it is not the case. This makes the code difficult to understand and thus to keep up to date. Maybe doing cross validation (comparing CPU results to the GPU ones) to validate it. This PR will need more review, especially on the kernels. 
→ keep to review
- [#6069 [FEM.Elastic] Cache stiffness matrices before computations](https://github.com/sofa-framework/sofa/pull/6069)
"Tetra don't use the assembled matrix on purpose. It's supposed to be faster to use the factorization. If not, there is something wrong". This PR needs to be investigated by Alex. 
→ keep to review
- [#6068 [LinearSolver.Direct] Add some unit tests](https://github.com/sofa-framework/sofa/pull/6068)
→ ready
- [#6067 [LinearSystem] ConstantSparsityPatternSystem: change key type to support bigger meshes](https://github.com/sofa-framework/sofa/pull/6067)
Try to use unsigned 64 integer
→ keep to review
- [#6061 [Mass] Introduce element-agnostic FEM mass](https://github.com/sofa-framework/sofa/pull/6061)
Hugo made some review, Themis will do it too. 
→ keep to review
- [#6057 [visual] VisualModelImpl: add resetMaterial variable](https://github.com/sofa-framework/sofa/pull/6057)
→ ready


#### SOFAPYTHON3 PR review
- [#606 Component is the new controller](https://github.com/sofa-framework/SofaPython3/pull/606)
Implements binding fo the BaseComponent Class. The issue was that BaseController and BaseComponent are basically the same class with just simple inheritance in between. In order not to duplicate the trampoline code, a CRTP implementation has been proposed. An runtime error on windows is to be fixed.
→ wip


### PR merged within the week
#### SOFA PR merged
- [#6062 [FEM] Add support for elasticity of prisms](https://github.com/sofa-framework/sofa/pull/6062)
- [#6072 [CMake] Remove Qt from all configurations](https://github.com/sofa-framework/sofa/pull/6072)
- [#5987 [Geometry] Bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5987)

#### SOFAPYTHON3 PR merged
- [#608 Fix Clang compilation](https://github.com/sofa-framework/SofaPython3/pull/608)
- [#605 Add binding for modifying and adding entries to sparse matrices](https://github.com/sofa-framework/SofaPython3/pull/605)

#### CI PR merged
- [#80 Remove draft check](https://github.com/sofa-framework/ci/pull/80)

#### SOFAGLFW PR merged
- [#279 Minor cleaning on camera](https://github.com/sofa-framework/SofaGLFW/pull/279)
- [#280 Make both CTRL keys active](https://github.com/sofa-framework/SofaGLFW/pull/280)

#### REGISTRATION PR merged
- [#33 Fix cmakedefine variable to fix the CI](https://github.com/sofa-framework/Registration/pull/33)

#### COSSERAT PR merged
- [#171 Tutorial cleanning](https://github.com/SofaDefrost/Cosserat/pull/171)

#### SOFACUDALINEARSOLVER PR merged
- [#10 Fix solve_impl() mixups args and cusolverSpScsrcholBufferInfoHost() call with wrong values](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/10)
- [#9 Fix compilation with gcc](https://github.com/SofaDefrost/SofaCUDALinearSolver/pull/9)

#### SOFA.VTK PR merged
- [#2 Enable loading cell/point data arrays in the BaseVTKLoader](https://github.com/SofaDefrost/SOFA.VTK/pull/2)

----

# 09/04/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)


### Technical discussions
- SOFAGym project
    - Research initiative on which no one masters it currently
    - Let's contact the researchers that used Gym with SOFA to decide on a direction for this project
- Template Method Pattern : PR sorting has restarted [#6074](https://github.com/sofa-framework/sofa/pull/6074)
- Mateo's work aims at animating via Gaussian Splatting (Interval Shading)
    - use a mesh shader (too recent for our supported OpenGL version)
    - geometry shader, a workaround
    - a work remains to be done to update our rendering API, using BGFX possibly

### PR review
#### SOFA PR review
- [#6075 [Visual] Fix crash when texturename is not leading to a valid texture file](https://github.com/sofa-framework/sofa/pull/6075)
→ keep to review
- [#6074 [all] Apply template method pattern to SOFA Core](https://github.com/sofa-framework/sofa/pull/6074)
→ see technical discussions
- [#6055 [CMake] Activate the errors in scene checking in the dev configurations](https://github.com/sofa-framework/sofa/pull/6055)
About 480 scene check warnings that we would need to fix at one point.
→ close
- [#5987 [Geometry] Bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5987)
Discussion about whether or not the function computing barycentric coordinates for a triangle should return a value (negative) when the point is out from the triangle. This PR should not affect performances
→ ready

#### SOFAPYTHON3 PR review
- [#605 Add binding for modifying and adding entries to sparse matrices](https://github.com/sofa-framework/SofaPython3/pull/605)
Flag auto-compress at compilation exists for sparse matrices. To be checked whether it is used for both mechanical / constraint matrices. Aiming at doing a Mapping written in Python (apply, applyJ, applyJT). The issue is that applyJT works with matrices and the binding does not allow for this
→ ready

#### DOC PR review
- [#218 Update doc with Pixi installation](https://github.com/sofa-framework/doc/pull/218)
→ keep to review

#### CI PR review
- [#80 Remove draft check](https://github.com/sofa-framework/ci/pull/80)
→ ready

#### SOFAGLFW PR review
- [#280 Make both CTRL keys active](https://github.com/sofa-framework/SofaGLFW/pull/280)
→ ready
- [#279 Minor cleaning on camera](https://github.com/sofa-framework/SofaGLFW/pull/279)
→ ready


#### SOFA.VTK PR review
- [#2 Enable loading cell/point data arrays in the BaseVTKLoader](https://github.com/SofaDefrost/SOFA.VTK/pull/2)
→ ready


### PR merged within the week
#### SOFA PR merged
- [#6070 [FEM.Elastic] Fix includes](https://github.com/sofa-framework/sofa/pull/6070)
- [#6066 [FEM.Elastic] FEMForcefield: getExecutionPolicy did not use the provided data](https://github.com/sofa-framework/sofa/pull/6066)
- [#6039 [all] In RequiredPlugin, use pluginName instead of name](https://github.com/sofa-framework/sofa/pull/6039)
- [#6059 [SceneChecking] Update message for missing RequiredPlugin](https://github.com/sofa-framework/sofa/pull/6059)
- [#6063 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6063)
- [#6060 [Framework] Fix warnings from modern gcc/clang](https://github.com/sofa-framework/sofa/pull/6060)

#### SOFAPYTHON3 PR merged
- [#604 [All] Deprecation: replace BaseObject with BaseComponent](https://github.com/sofa-framework/SofaPython3/pull/604)
- [#603 [RequiredPlugin] Use pluginName instead of name](https://github.com/sofa-framework/SofaPython3/pull/603)

#### BEAMADAPTER PR merged
- [#221 [RequiredPlugin] Use pluginName instead of name](https://github.com/sofa-framework/BeamAdapter/pull/221)

#### CI PR merged
- [#79 Check if none type before proceeding with the split](https://github.com/sofa-framework/ci/pull/79)

#### REGISTRATION PR merged
- [#32 Update imageregistration.scn](https://github.com/sofa-framework/Registration/pull/32)


---

# 02/04/2026

### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
- Pixi infrastructure is officially supported since the merge of [#5252](https://github.com/sofa-framework/sofa/pull/5252)



## Technical discussions
- [#6063 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6063)
    - PR is not triggering the Pixi CI, except when a pixi file is modified
    - PR is green on CI :+1:
    - Remark: hard to trust updates of so many packages
- [#6044 Eigen 3.4.1 and 5.01 available and more third party updates](https://github.com/sofa-framework/sofa/issues/6044)
    - SOFA supports the last Ubuntu LTS which means that the version of the dependencies is frozen for two years each time, while allowing ourselves to update some sparsely. All dependencies will be updated at once for the next LTS
- Question : how to generate a mesh with quadratic elements? 
    - MechanicalObject needs to be extended, the elements too
    - Discussions with Mimesis could be of interest
    - VTK seems to support quadratic elements (cell type name, vtkQuadraticTetra)
    - Missing : mappings for quadratic, even if we could use our existing linear mapping
- Cuda code : we might try to implement new version of linear solvers on GPU starting from the example of the [CudaSparseLDLSolver](https://github.com/SofaDefrost/SofaCUDALinearSolver) of Alex, and maybe a CG using AI agents. Might also rework the CPU version of the LDL using a new lib doing sparse work [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse). 


### PR review
#### SOFA PR review
- [#6063 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6063)
→ ready
- [#6062 [FEM] Add support for elasticity of prisms](https://github.com/sofa-framework/sofa/pull/6062)
Add a specilization of FEM for prisms. Add a regression test in the validation folder. Need review from the team. 
→ keep to review
- [#6061 [Mass] Introduce element-agnostic FEM mass](https://github.com/sofa-framework/sofa/pull/6061)
It's similar to the elasticity forcefields. Based on the same design, so working similarly. It relies on a nodal expression of the mass density to better support heterogeneity. Need profound reviews. Even when updating a regression test he didn't have to update the regression reference, meaning that we have the same behavior. An other example using tetraerdra should be updated using this new mass, even using Eulalie's engine that compute the mass density from the total mass. 
→ keep to review
- [#6060 [Framework] Fix warnings from modern gcc/clang](https://github.com/sofa-framework/sofa/pull/6060)
→ merged
- [#6059 [SceneChecking] Update message for missing RequiredPlugin](https://github.com/sofa-framework/sofa/pull/6059)
→ ready
- [#6057 [visual] VisualModelImpl: add resetMaterial variable](https://github.com/sofa-framework/sofa/pull/6057)
Variable should be renamed, set as protected, a getter should be added, a documentation also. And the pointer towards when it is used would be nice
→ keep to review
- [#6055 [CMake] Activate the errors in scene checking in the dev configurations](https://github.com/sofa-framework/sofa/pull/6055)
Good demonstration, that could be the start of a dev sprint. Keep it open and then restart the CI once the [#6039](https://github.com/sofa-framework/sofa/pull/6039) would be merged. Drafted.
→ keep to review + draft
- [#6039 [all] In RequiredPlugin, use pluginName instead of name](https://github.com/sofa-framework/sofa/pull/6039)
One scene missing (Validation/Cantilever)
→ keep to review
- [#5987 [Geometry] Bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5987)
Wait one last week for a last review 
→ then ready

#### SOFAPYTHON3 PR review
- [#604 [All] Deprecation: replace BaseObject with BaseComponent](https://github.com/sofa-framework/SofaPython3/pull/604)
Rebased, wait for CI then ready
→ keep to review
- [#603 [RequiredPlugin] Use pluginName instead of name](https://github.com/sofa-framework/SofaPython3/pull/603)
→ ready

#### BEAMADAPTER PR review
- [#222 [All] Deprecations: fix type::Vec casting and BaseObject with BaseComponent](https://github.com/sofa-framework/BeamAdapter/pull/222)
Simple API should also be renamed, BaseObjectDescription, ObjectFactory, the addObject() Python interface
→ ready
- [#221 [RequiredPlugin] Use pluginName instead of name](https://github.com/sofa-framework/BeamAdapter/pull/221)
Strange regression on MacOS, check then ready
→ keep to review
- [#219 [InterventionalRadiologyController] fix when giving 0 as index for fixFirstNodesWithUntil](https://github.com/sofa-framework/BeamAdapter/pull/219)
→ ready

#### DOC PR review
- [#218 Update doc with Pixi installation](https://github.com/sofa-framework/doc/pull/218)
Remove info about Qt, remove the not-supported plugins. Move the manual installation among the alternative solutions. Other OS to be done.
→ wip


#### REGISTRATION PR review
- [#32 Update imageregistration.scn](https://github.com/sofa-framework/Registration/pull/32)
WARNING scenes using old plugin names are not launched by the CI. This might be the reason why the scene wasn't launched by the CI.
→ ready


#### SOFA.VTK PR review
- [#2 Enable loading cell/point data arrays in the BaseVTKLoader](https://github.com/SofaDefrost/SOFA.VTK/pull/2)
Need review
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#6033 [Mapping.Linear] Add applyJT for matrices for IdentityMultiMapping](https://github.com/sofa-framework/sofa/pull/6033)
- [#6056 [CI] Fix conda ci curl call](https://github.com/sofa-framework/sofa/pull/6056)
- [#6058 [Type] FullySymmetric4Tensor: fix compilation error on macos/xcode 26](https://github.com/sofa-framework/sofa/pull/6058)
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
- [#6038 [Simulation.Core] Add warning if RequiredPlugin uses its name to load a plugin](https://github.com/sofa-framework/sofa/pull/6038)
- [#6048 [SofaCUDA] init: print info about driver and runtime version](https://github.com/sofa-framework/sofa/pull/6048)
- [#6046 [Framework] Remove warnings by adding compilation time checks](https://github.com/sofa-framework/sofa/pull/6046)
- [#6045 [Sofa.Config] Remove already define macro warning](https://github.com/sofa-framework/sofa/pull/6045)
- [#6025 [SceneChecking] Introduce SceneCheckSpecialCharacters](https://github.com/sofa-framework/sofa/pull/6025)
- [#6050 [LinearAlgebra] Fixed element for lower triangular part of BTDMatrix](https://github.com/sofa-framework/sofa/pull/6050)
- [#6042 [SceneChecking] CMake option to treat warnings as errors in SceneChecking](https://github.com/sofa-framework/sofa/pull/6042)

#### SOFAPYTHON3 PR merged
- [#602 [examples] Use pluginName for RequiredPlugin](https://github.com/sofa-framework/SofaPython3/pull/602)
- [#601 Renamed BaseObject to BaseComponent](https://github.com/sofa-framework/SofaPython3/pull/601)

#### BEAMADAPTER PR merged
- [#220 [InterventionalRadiologyController] fix potential div by 0 in computeInstrumentsCurvAbs](https://github.com/sofa-framework/BeamAdapter/pull/220)

#### COSSERAT PR merged
- [#168 Feature/improve hookeserat mapping](https://github.com/SofaDefrost/Cosserat/pull/168)


---

# 26/03/2026
### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
- Pixi infrastructure is officially supported since the merge of [#5252](https://github.com/sofa-framework/sofa/pull/5252)



### Technical discussions

- Pixi installation could be added on each OS documentation to advise using it for install
    - Full replacement for Windows
    - "Manual installation (for developers)" could be kept on Ubuntu
    - For MacOS, it has to be investigated 
- Sofa.VTK
    - Check the Conda packages of VTK, they might be modular
    - The plugin 
    - Make a PR adding the plugin to the supported plugins 
    - Make a Python example scene to load VTK mesh

### PR review
#### SOFA PR review
- [#6050 Fixed element for lower triangular part of BTDMatrix](https://github.com/sofa-framework/sofa/pull/6050)
→ ready
- [#6048 [SofaCUDA] init: print info about driver and runtime version](https://github.com/sofa-framework/sofa/pull/6048)
→ ready
- [#6046 [Framework] Remove warnings by adding compilation time checks](https://github.com/sofa-framework/sofa/pull/6046)
→ ready
- [#6045 [Sofa.Config] Remove already define macro warning](https://github.com/sofa-framework/sofa/pull/6045)
→ ready
- [#6043 [SofaMatrix] Try loading extensions based on the GUI](https://github.com/sofa-framework/sofa/pull/6043)
PR was to ease simply the use of the plugin. It brings a additional way to handle extensions. This PR should be closed and replaced by PR on the extensions to explicitly register objects of the super plugin into the factory
→ close
- [#6042 [SceneChecking] CMake option to treat warnings as errors in SceneChecking](https://github.com/sofa-framework/sofa/pull/6042)
Enable the option on the CI
→ ready
- [#6039 [all] In RequiredPlugin, use pluginName instead of name](https://github.com/sofa-framework/sofa/pull/6039)
Wait for Ci then ready. Might be good to also apply this to the SofaPython3 scenes.
→ keep to review
- [#6038 [Simulation.Core] Add warning if RequiredPlugin uses its name to load a plugin](https://github.com/sofa-framework/sofa/pull/6038)
Replace #[#6026](https://github.com/sofa-framework/sofa/pull/6026)
→ keep to review
- [#6033 [Mapping.Linear] Add applyJT for matrices for IdentityMultiMapping](https://github.com/sofa-framework/sofa/pull/6033)
Think about simplification of such `applyJT()` functions.
→ to review
- [#5995 Robustify links reading](https://github.com/sofa-framework/sofa/pull/5995)
Draft PR to have a workaround on Links for Lucas' & Leo's work.
→ wip
- [#5987 [Geometry] Bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5987)
Review needed here
→ keep to review
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
PR is green, let's get it merged
→ ready

#### SOFAPYTHON3 PR review
- [#601 Renamed BaseObject to BaseComponent](https://github.com/sofa-framework/SofaPython3/pull/601)
→ ready

#### BEAMADAPTER PR review
- [#220 [InterventionalRadiologyController] fix potential div by 0 in computeInstrumentsCurvAbs](https://github.com/sofa-framework/BeamAdapter/pull/220)
→ ready
- [#219 [InterventionalRadiologyController] fix when giving 0 as index for fixFirstNodesWithUntil](https://github.com/sofa-framework/BeamAdapter/pull/219)
Wait for erik to accept the PR 
→ then ready


#### SOFTROBOTS PR review
- [#345 [CI] Add sofa-test-action](https://github.com/SofaDefrost/SoftRobots/pull/345)
Add time out in PR
→ keep to review


#### SOFTROBOTS.INVERSE PR review
- [#81 Add sofa-test-action](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/81)
Investigate Windows error
→ keep to review


#### MODELORDERREDUCTION PR review
- [#174 [CI] Add sofa-test-action](https://github.com/SofaDefrost/ModelOrderReduction/pull/174)
Typos fixed and some tests were failing
→ keep to review


### PR merged within the week
#### SOFA PR merged
- [#6030 [Type] Quat: factorize matrix code](https://github.com/sofa-framework/sofa/pull/6030)
- [#6032 [Core] Introduce WriteAccessor move constructor](https://github.com/sofa-framework/sofa/pull/6032)
- [#6037 [Sofa.Helper] Fix a few warnings](https://github.com/sofa-framework/sofa/pull/6037)
- [#6036 [Helper] ScopedAdvancedTimer: add a compile-time check on string argument in macros](https://github.com/sofa-framework/sofa/pull/6036)
- [#6022 [Type] Vec: Short-circuit toVecN for same-type conversions](https://github.com/sofa-framework/sofa/pull/6022)
- [#5974 [SofaCUDA] FixedProjectiveConstraint:  Fix for double templates](https://github.com/sofa-framework/sofa/pull/5974)
- [#6053 [Conda-CI] Fix launch action](https://github.com/sofa-framework/sofa/pull/6053)
- [#6052 [Conda-ci] Add hash info for glfw in the payload](https://github.com/sofa-framework/sofa/pull/6052)
- [#6040 [Simulation] Update advice to use RequiredPlugin using the Data pluginName](https://github.com/sofa-framework/sofa/pull/6040)
- [#6020 [all] Another round of renaming of BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/6020)
- [#6000 [ODESolver.Forward] Support mapped masses in EulerExplicitSolver](https://github.com/sofa-framework/sofa/pull/6000)
- [#5981 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to improve readability and add unit tests](https://github.com/sofa-framework/sofa/pull/5981)
- [#5979 [Helper] Add `getName` method to all `MessageHandler` implementations and update related tests](https://github.com/sofa-framework/sofa/pull/5979)
- [#5920 [Mass] Add unit test framework and tests for Mass components](https://github.com/sofa-framework/sofa/pull/5920)
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882)
- [#5989 [LinearAlgebra] Various bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5989)
- [#6035 [Type] vector: Fix warning(error) about implicit cast of long into int](https://github.com/sofa-framework/sofa/pull/6035)
- [#6029 [Core] Fix MeshLoader parse method when calling super method](https://github.com/sofa-framework/sofa/pull/6029)

#### SOFAPYTHON3 PR merged
- [#590 Add `getName` method to MessageHandler classes and bindings](https://github.com/sofa-framework/SofaPython3/pull/590)
- [#585 Fix rightBeforeLoadingScene method overloading](https://github.com/sofa-framework/SofaPython3/pull/585)

#### BEAMADAPTER PR merged
- [#217 AdaptiveBeamForceFieldAndMass:move step-constant things out of the loop in addForce](https://github.com/sofa-framework/BeamAdapter/pull/217)
- [#218 AdaptiveBeamMapping: remove unused buffer mechanism](https://github.com/sofa-framework/BeamAdapter/pull/218)

#### REGRESSION PR merged
- [#103 add the hash of the path to the test name](https://github.com/sofa-framework/Regression/pull/103)
- [#104 add references files for #5882](https://github.com/sofa-framework/Regression/pull/104)


---

# 19/03/2026
### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
- Pixi infrastructure is now officially supported ! Since the merge of [#5252](https://github.com/sofa-framework/sofa/pull/5252), you can download and build sofa in only three steps without any environment installation : 
  1. Clone SOFA : https://github.com/sofa-framework/sofa
  2. Install pixi : https://pixi.prefix.dev/latest/installation/
  3. Launch the build : run `pixi run -e supported-plugins build` in the sofa source folder


### Technical discussions
- [#6025 [SceneChecking] Introduce SceneCheckSpecialCharacters](https://github.com/sofa-framework/sofa/pull/6025)
Special characters in object names break links paths. This scene checker ensure that those characters are tracked and warning displayed. PR [#6026 [Simulation.Core] Refactor logic of loading a plugin from a RequiredPlugin name] tries to automatise the required plugins case where the name is used intead of another data. But we really should disable this feature. A compatibility layer will be added by Alex. 
- [#6031 [Tracy] Fix compilation when enabling Tracy](https://github.com/sofa-framework/sofa/pull/6031)
A PR broke the compilation of SOFA with Tracy because it uses a dynamic name when Tracy expects `constexpr`. To fix this a new PR introduced a new set of macro enabling this. It works with Tracy now, but the issue is that still, the CI will not see when it is not used for future dev. [#6036](https://github.com/sofa-framework/sofa/pull/6036) introduced a compile time check so that in the future we will track those errors. 
- Question about dropping explicit solvers. 
They are a good entry point for ODE solvers in term of learning and also for testing dev. It might even be relevant for multiphysics simulations.


### PR review
#### SOFA PR review
- [#6036 [Helper] ScopedAdvancedTimer: add a compile-time check on string argument in macros](https://github.com/sofa-framework/sofa/pull/6036)
→ ready
- [#6035 [Type] vector: Fix warning(error) about implicit cast of long into int](https://github.com/sofa-framework/sofa/pull/6035)
→ ready
- [#6033 [Mapping.Linear] Add applyJT for matrices for IdentityMultiMapping](https://github.com/sofa-framework/sofa/pull/6033)
Wanted to check for mapped mass under multimapping that those masses are correctly transferred to the main DOFS. It was actually not working because of a lack of API implementation in the IdentityMultiMapping. Need reviews. 
→ keep to review
- [#6032 [Core] Introduce WriteAccessor move constructor](https://github.com/sofa-framework/sofa/pull/6032)
Add tests to clarify what appends when the write accessor is moved
→ then ready
- [#6030 [Type] Quat: factorize matrix code](https://github.com/sofa-framework/sofa/pull/6030)
It might be good at one point to simplify this API and give correct names. To deprecate it we could add a warning when using this matrix.
→ ready
- [#6029 [Core] Fix MeshLoader parse method when calling super method](https://github.com/sofa-framework/sofa/pull/6029)
→ ready
- [#6026 [Simulation.Core] Refactor logic of loading a plugin from a RequiredPlugin name](https://github.com/sofa-framework/sofa/pull/6026)
see technical discussions
→ keep to riview
- [#6025 [SceneChecking] Introduce SceneCheckSpecialCharacters](https://github.com/sofa-framework/sofa/pull/6025)
→ ready
- [#6022 [Type] Vec: Short-circuit toVecN for same-type conversions](https://github.com/sofa-framework/sofa/pull/6022)
Avoid overhead when the input and the output type are equivalent. The compiler does it properly most of the time when the compilation is optimized. 
→ ready 
- [#6020 [all] Another round of renaming of BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/6020)
Let's wait for the windows CI  
→ then ready
- [#6000 [ODESolver.Forward] Support mapped masses in EulerExplicitSolver](https://github.com/sofa-framework/sofa/pull/6000)
If a mass is mapped, by default the mass is considered as non diagonal. Loosing the fast property of implicit solvers, but it is not very used. At least this offers a working mechanism.  
→ ready
- [#5989 [LinearAlgebra] Various bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5989)
→ ready
- [#5987 [Geometry] Bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5987)
Need real review
→ keep to review
- [#5981 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to improve readability and add unit tests](https://github.com/sofa-framework/sofa/pull/5981)
→ ready
- [#5979 [Helper] Add `getName` method to all `MessageHandler` implementations and update related tests](https://github.com/sofa-framework/sofa/pull/5979)
Wait for windows CI 
→ then ready
- [#5920 [Mass] Add unit test framework and tests for Mass components](https://github.com/sofa-framework/sofa/pull/5920)
→ ready
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882)
It is ready, Alex added a lot of new scene test. He intend to add them to the regression tests. We can put them also on the performance regression tests, Alex will select a set of heavy load scenes to add them. If the added regression pass then it is ready.
→ keep to review
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
Wait for ubuntu to report status 
→ then ready

#### SOFAPYTHON3 PR review
- [#590 Add `getName` method to MessageHandler classes and bindings](https://github.com/sofa-framework/SofaPython3/pull/590)
Wait for the SOFA PR
→ keep to review
- [#585 Fix rightBeforeLoadingScene method overloading](https://github.com/sofa-framework/SofaPython3/pull/585)
→ ready

#### BEAMADAPTER PR review
- [#219 [InterventionalRadiologyController] fix when giving 0 as index for fixFirstNodesWithUntil](https://github.com/sofa-framework/BeamAdapter/pull/219)
Maybe adding a warning would be great.
→ then ready
- [#218 AdaptiveBeamMapping: remove unused buffer mechanism](https://github.com/sofa-framework/BeamAdapter/pull/218)
→ ready
- [#217 AdaptiveBeamForceFieldAndMass:move step-constant things out of the loop in addForce](https://github.com/sofa-framework/BeamAdapter/pull/217)
→ ready

#### REGRESSION PR review
- [#103 add the hash of the path to the test name](https://github.com/sofa-framework/Regression/pull/103)
Name of scenes where used to give the name of the test to GTest. So if you have two scenes with same name in two separated folders, gtest would break. Need to be tested on a opened SOFA PR with a ci-depends-on.  
→ keep to review

#### SOFTROBOTS PR review
- [#345 [CI] Add sofa-test-action](https://github.com/SofaDefrost/SoftRobots/pull/345)
Need to fix timeout
→ keep to review
- [#344 [behavior] Rename epsilon by energyWeight](https://github.com/SofaDefrost/SoftRobots/pull/344)
→ keep to review

#### SOFTROBOTS.INVERSE PR review
- [#81 Add sofa-test-action](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/81)
Need to fix action
→ keep to reveiew

#### MODELORDERREDUCTION PR review
- [#174 [CI] Add sofa-test-action](https://github.com/SofaDefrost/ModelOrderReduction/pull/174)
Need to fix action
→ keep to review

#### SOFA.VTK PR review
- [#2 Enable loading cell/point data arrays in the BaseVTKLoader](https://github.com/SofaDefrost/SOFA.VTK/pull/2)
Question on some uncommon types (int8) present in VTK. They should be converted in the usual SOFA types. If they are indices we need to cast them to sofa::Index. The team need also to make a review on this PR. 
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#5978 [Helper] Replace console message handler instantiation with singleton usage](https://github.com/sofa-framework/sofa/pull/5978)
- [#6031  [Tracy] Fix compilation when enabling Tracy](https://github.com/sofa-framework/sofa/pull/6031)
- [#6034 [Sofa.Topology] Treat warnings as errors](https://github.com/sofa-framework/sofa/pull/6034)
- [#6024 [CMake] Add path to the windeppack to help cmake find it](https://github.com/sofa-framework/sofa/pull/6024)
- [#6019 [Collision.Detection] SubCollisionPipeline: fix timings](https://github.com/sofa-framework/sofa/pull/6019)
- [#5973 [SofaCUDA] SofaCUDA is now a meta-plugin of two plugins: SofaCUDA.Core and SofaCUDA.Component](https://github.com/sofa-framework/sofa/pull/5973)
- [#6028 [Sofa.Geometry] Treat warnings as errors](https://github.com/sofa-framework/sofa/pull/6028)
- [#6027 [Sofa.Type] Treat warnings as errors](https://github.com/sofa-framework/sofa/pull/6027)
- [#5971 [SofaCUDA] GUI: create extension to use Sofa.GUI with SofaCUDA](https://github.com/sofa-framework/sofa/pull/5971)
- [#5968 [SofaCUDA] move Qt-related code](https://github.com/sofa-framework/sofa/pull/5968)
- [#5967 [SofaCUDA] Reorganize files and components](https://github.com/sofa-framework/sofa/pull/5967)
- [#6023 [CMake] Add missing install compat headers for Sofa.Component.LinearSystem](https://github.com/sofa-framework/sofa/pull/6023)
- [#6021 [Geometry] Prism: remove warning about multiline comment](https://github.com/sofa-framework/sofa/pull/6021)
- [#6004 [Core] Use `toBaseComponent()` instead of `toBaseObject()`](https://github.com/sofa-framework/sofa/pull/6004)
- [#5998 [LinearSystem] Remove stale cached components](https://github.com/sofa-framework/sofa/pull/5998)
- [#6015 [CMake] Fix TinyXML2 cmake module for windeppack](https://github.com/sofa-framework/sofa/pull/6015)
- [#6014 [CI] Fix scene tests by ignoring Cuda scenes from benchmarks](https://github.com/sofa-framework/sofa/pull/6014)
- [#6011 [CI] Update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6011)
- [#6013 [CI] Fix title and label in update pixi lockfile action](https://github.com/sofa-framework/sofa/pull/6013)
- [#6012 [CI] Change name of pr and tags for update pixi lockfile PR](https://github.com/sofa-framework/sofa/pull/6012)
- [#6010 [CI] Add action to update pixi lockfile](https://github.com/sofa-framework/sofa/pull/6010)
- [#5252 [Pixi][CI] Add pixi support](https://github.com/sofa-framework/sofa/pull/5252)
- [#5991 [Simulation] Move MappingGraph class from Sofa.Component.LinearSystem to Sofa.Simulation.Core](https://github.com/sofa-framework/sofa/pull/5991)
- [#5988 [Defaulttype] RigidTypes: Fix various bugs in RigidCoord/RigidMass and add unit tests](https://github.com/sofa-framework/sofa/pull/5988)
- [#5984 [Topology.Mapping] Introduce component `Hexa2PrismTopologicalMapping`](https://github.com/sofa-framework/sofa/pull/5984)
- [#5980 [Type] Quat : Add more unit tests and two bugfixes](https://github.com/sofa-framework/sofa/pull/5980)
- [#5983 [examples] Mitigate mesh-induced anisotropy in cantilever beam simulations](https://github.com/sofa-framework/sofa/pull/5983)
- [#5961 [SofaCUDA] Call register functions in the plugin initialization function](https://github.com/sofa-framework/sofa/pull/5961)
- [#5965 [SofaCUDA] Cleanup cmake file and remove obsolete options](https://github.com/sofa-framework/sofa/pull/5965)

#### SOFAPYTHON3 PR merged
- [#593 Support all types of mappings](https://github.com/sofa-framework/SofaPython3/pull/593)
- [#588 Introduce bindings for MessageDispatcher](https://github.com/sofa-framework/SofaPython3/pull/588)
- [#399 Update on Transform and Quat bindings](https://github.com/sofa-framework/SofaPython3/pull/399)
- [#599 Use sofa-test-action in github action](https://github.com/sofa-framework/SofaPython3/pull/599)

#### SOFAGLFW PR merged
- [#275 Fix some crashes](https://github.com/sofa-framework/SofaGLFW/pull/275)

#### REGRESSION PR merged
- [#102 Update reference files for #5983](https://github.com/sofa-framework/Regression/pull/102)

#### REGISTRATION PR merged
- [#31 [CI] Add sofa-test-action](https://github.com/sofa-framework/Registration/pull/31)

#### PLUGINEXAMPLE PR merged
- [#22 [CI] Add sofa-test-action](https://github.com/sofa-framework/PluginExample/pull/22)


---

# 12/03/2026
### News
- Registration for the [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/) is open: [technical-committees > registration](https://www.sofa-framework.org/sofa-events/technical-committees/registration)
- Master M1 in Lille make some offering for master student to work on desired topics (what started the work on Jupyter Notebook)

### PR review
#### SOFA PR review
- [#6009 [Core] BaseNode: Remove usage of BaseObject alias](https://github.com/sofa-framework/sofa/pull/6009)
→ ready
- [#6004 Use `toBaseComponent()` instead of `toBaseObject()`](https://github.com/sofa-framework/sofa/pull/6004)
CI fails on all OS (find and replace to be further applied)
→ keep to review
- [#6000 [ODESolver.Forward] Support mapped masses in EulerExplicitSolver](https://github.com/sofa-framework/sofa/pull/6000)
Need more reviews
→ keep to review
- [#5998 [LinearSystem] Remove stale cached components](https://github.com/sofa-framework/sofa/pull/5998)
When using penalities, ForceField appears and disappears. But the LinearSystem was keeping references towards them, leading to a crash.
→ ready
- [#5995 Robustify links reading](https://github.com/sofa-framework/sofa/pull/5995)
This work was needed because of the work on serialization. In order to make this work we will need to drop the `@object[int]` 
→ wip
- [#5991 [Simulation] move MappingGraph class from Sofa.Component.LinearSystem to Sofa.Simulation.Core](https://github.com/sofa-framework/sofa/pull/5991)
→ ready
- [#5989 [LinearAlgebra] Various bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5989)
One additional review is expected here
→ keep to review
- [#5988 [Defaulttype] RigidTypes: Fix various bugs in RigidCoord/RigidMass and add unit tests](https://github.com/sofa-framework/sofa/pull/5988)
→ ready 
- [#5987 [Geometry] Bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5987)
Need more review
→ keep to review
- [#5984 [Topology.Mapping] Introduce component `Hexa2PrismTopologicalMapping`](https://github.com/sofa-framework/sofa/pull/5984)
→ ready
- [#5983 [examples] Mitigate mesh-induced anisotropy in cantilever beam simulations](https://github.com/sofa-framework/sofa/pull/5983)
→ ready
- [#5981 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to improve readability and add unit tests](https://github.com/sofa-framework/sofa/pull/5981)
Test triggered on Windows, then ready
→ keep to review
- [#5980 [Type] Quat : Add more unit tests and two bugfixes](https://github.com/sofa-framework/sofa/pull/5980)
→ ready
- [#5979 [Helper] Add `getName` method to all `MessageHandler` implementations and update related tests](https://github.com/sofa-framework/sofa/pull/5979)
Failing on Windows, restart CI
→ keep to review
- [#5978 [Helper] Replace console message handler instantiation with singleton usage](https://github.com/sofa-framework/sofa/pull/5978)
→ keep to review 
- [#5973 [SofaCUDA] SofaCUDA is now a meta-plugin of two plugins: SofaCUDA.Core and SofaCUDA.Component](https://github.com/sofa-framework/sofa/pull/5973)
→ ready
- [#5971 [SofaCUDA] GUI: create extension to use Sofa.GUI with SofaCUDA](https://github.com/sofa-framework/sofa/pull/5971)
→ ready
- [#5968 [SofaCUDA] move Qt-related code](https://github.com/sofa-framework/sofa/pull/5968)
→ ready
- [#5967 [SofaCUDA] Reorganize files and components](https://github.com/sofa-framework/sofa/pull/5967)
→ ready
- [#5965 [SofaCUDA] Cleanup cmake file and remove obsolete options](https://github.com/sofa-framework/sofa/pull/5965)
→ ready
- [#5964 [SofaCUDA] Clean dead code due to required CUDA version](https://github.com/sofa-framework/sofa/pull/5964)
→ ready
- [#5962 [SofaCUDA] examples: replace PHP scenes with python3](https://github.com/sofa-framework/sofa/pull/5962)
→ ready
- [#5952 [Mapping] Introduce SubsetTopologicalMultiMapping with multiple topology inputs and one output](https://github.com/sofa-framework/sofa/pull/5952)
→ wip
- [#5936 [SpringForceField] Add stiffness matrix computation to JointSpringForceField](https://github.com/sofa-framework/sofa/pull/5936)
→ wip
- [#5920 [Mass] Add unit test framework and tests for Mass components](https://github.com/sofa-framework/sofa/pull/5920)
Hugo will review it 
→ keep to review
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882)
→ keep to review
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
Need a file to test
→ keep to review


#### SOFAPYTHON3 PR review
- [#599 Use sofa-test-action in github action](https://github.com/sofa-framework/SofaPython3/pull/599)
→ ready
- [#593 Support all types of mappings](https://github.com/sofa-framework/SofaPython3/pull/593)
Fred suggested to instantiate bindings using SReal. Compiling in float or double would change the name of the class to be used in Python. Either we should remove the option of float compilation or find a solution to name Python objects to avoid influence of the TypeInfo. In XML we had alias for this. Issue created here *[#600 Non-templated Python class names](https://github.com/sofa-framework/SofaPython3/issues/600)*
→ ready
- [#590 Add `getName` method to MessageHandler classes and bindings](https://github.com/sofa-framework/SofaPython3/pull/590)
Related to a SOFA PR
→ keep to review
- [#588 Introduce bindings for MessageDispatcher](https://github.com/sofa-framework/SofaPython3/pull/588)
→ ready
- [#585 Fix rightBeforeLoadingScene method overloading](https://github.com/sofa-framework/SofaPython3/pull/585)
Ready wait for the [#599](https://github.com/sofa-framework/SofaPython3/pull/599) to test the scenes
→ ready
- [#399 Transform bindings](https://github.com/sofa-framework/SofaPython3/pull/399)
Ready wait for the [#599](https://github.com/sofa-framework/SofaPython3/pull/599) to test the scenes
→ ready

#### SOFAGLFW PR review
- [#275 Fix some crash](https://github.com/sofa-framework/SofaGLFW/pull/275)
Wait for CI after merging review
→ keep to review

#### REGISTRATION PR review
- [#31 [CI] Add sofa-test-action](https://github.com/sofa-framework/Registration/pull/31)
→ ready

#### PLUGINEXAMPLE PR review
- [#22 [CI] Add sofa-test-action](https://github.com/sofa-framework/PluginExample/pull/22)
→ ready


#### SOFTROBOTS PR review
- [#345 [CI] Add sofa-test-action](https://github.com/SofaDefrost/SoftRobots/pull/345)
Fix timeout issue
→ keep to review
- [#344 [behavior] Rename epsilon by energyWeight](https://github.com/SofaDefrost/SoftRobots/pull/344)
Depends on [#77](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/77)
→ keep to review

#### SOFTROBOTS.INVERSE PR review
- [#81 Add sofa-test-action](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/81)
Works for most OS apart from Windows. Scene and regression tests are now triggered. To be fixed, then ready.
→ keep to review
- [#77 [solver-constraint] Rename epsilon by energyWeight](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/77)
Wait for #81 to be merged, then launch the sofa-test-action on this one
→ keep to review


#### MODELORDERREDUCTION PR review
- [#174 [CI] Add sofa-test-action](https://github.com/SofaDefrost/ModelOrderReduction/pull/174)
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#6005 [all] Replace `BaseObject::canCreate` by `BaseComponent::canCreate`](https://github.com/sofa-framework/sofa/pull/6005)
- [#6007 [Core] BaseContext: Remove usage of BaseObject alias](https://github.com/sofa-framework/sofa/pull/6007)
- [#6006 [Core] Fix warning unreachable code in BaseClassNameHelper.h](https://github.com/sofa-framework/sofa/pull/6006)
- [#6003 [all] Replace BaseObject.h by BaseComponent.h](https://github.com/sofa-framework/sofa/pull/6003)
- [#5985 [Visual] Compute bounding box in VisualMesh](https://github.com/sofa-framework/sofa/pull/5985)
- [#6002 [Visual] Consider sphere boundaries when computing bbox in VisualPointCloud](https://github.com/sofa-framework/sofa/pull/6002)
- [#6001 [Visual] add support of 2d and 1d for TrailRenderer](https://github.com/sofa-framework/sofa/pull/6001)
- [#5996 [Example] BUFIX: Adjust relative paths in fallingSOFA.scn file](https://github.com/sofa-framework/sofa/pull/5996)
- [#5992 [Constraint.Projective] Fix warning in DirectionProjectiveConstraint](https://github.com/sofa-framework/sofa/pull/5992)
- [#5982 [example] Add a demo scene showcasing mesh-induced anisotropy effects](https://github.com/sofa-framework/sofa/pull/5982)
- [#5917 [Type] Fix type conversion in RGBAColor](https://github.com/sofa-framework/sofa/pull/5917)
- [#5976 [Visual] Scene center and radius are not longer cached](https://github.com/sofa-framework/sofa/pull/5976)
- [#5994 [CMake] Add missing install compat headers for Sofa.Core](https://github.com/sofa-framework/sofa/pull/5994)
- [#5963 [LinearSystem] Update the "M, B, K factors" of the linear system when necessary](https://github.com/sofa-framework/sofa/pull/5963)
- [#5947 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to support MeshTopology output](https://github.com/sofa-framework/sofa/pull/5947)
- [#5934 [Core] Rename BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/5934)
- [#5958 [Constraint] Add PCR direct constraint solver](https://github.com/sofa-framework/sofa/pull/5958)

#### SOFAPYTHON3 PR merged
- [#598 Revert #581](https://github.com/sofa-framework/SofaPython3/pull/598)
- [#572 Update cachix/install-nix-action to version 31](https://github.com/sofa-framework/SofaPython3/pull/572)
- [#573 [Controller] POC: overall speedup](https://github.com/sofa-framework/SofaPython3/pull/573)
- [#581 [CMake] Multi-Config: Avoid creating configuration-related folders for the python packages when building](https://github.com/sofa-framework/SofaPython3/pull/581)
- [#594 Fix typo in method name](https://github.com/sofa-framework/SofaPython3/pull/594)

#### SOFTROBOTS.INVERSE PR merged
- [#80 Update Conda CI to devel conda packages](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/80)


---

# 05/03/2026

### News
- A sprint on Prefabs took place earlier this week. Results will be presented at the upcoming [STC#21](https://www.sofa-framework.org/sofa-events/technical-committees/)

### Technical discussions
- [#5891 [Core] BaseObject: remove components from the slave list](https://github.com/sofa-framework/sofa/pull/5891)
Makes the mouse performer crash, see issue [#111 on Compliance SofaGLFW](https://github.com/SofaComplianceRobotics/SofaGLFW/issues/111). Will be tested. Click using the mouse performer creates a temporary mapper, a mechanical object and a spring. When removing it, someone may refer to it while it's deleted.

### PR review
#### SOFA PR review
- [#5989 [LinearAlgebra] Various bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5989)
Some bug fixes from Claude. Need better review
→ keep to review
- [#5988 [Defaulttype] RigidTypes: Fix various bugs in RigidCoord/RigidMass and add unit tests](https://github.com/sofa-framework/sofa/pull/5988)
Some bug fixes from Claude. Need better review
→ keep to review
- [#5987 [Geometry] Bugfixes and add unit tests](https://github.com/sofa-framework/sofa/pull/5987)
Some bug fixes from Claude. Need better review
→ keep to review
- [#5985 [Visual] Compute bounding box in VisualMesh](https://github.com/sofa-framework/sofa/pull/5985)
Question on when to compute the BBox for this model. Do we compute it even when the object is not drawn ? If this is not the case, we might gain from implementing the template mthod pattern here for every objects.
The conclusion here is that if `computeOnlyVisible` is false, compute it, if it is true, then compute it only when display flags shows visual models. 
→ wip
- [#5984 [Topology.Mapping] Introduce component `Hexa2PrismTopologicalMapping`](https://github.com/sofa-framework/sofa/pull/5984)
Might want to add the swapping in a future PR. Ready next week.
→ keep to review
- [#5983 [examples] Mitigate mesh-induced anisotropy in cantilever beam simulations](https://github.com/sofa-framework/sofa/pull/5983)
Fix SOFA examples where there is mesh_induced anisotropy. Need to update the regression files then ready
→ keep to review
- [#5982 [example] Add a demo scene showcasing mesh-induced anisotropy effects](https://github.com/sofa-framework/sofa/pull/5982)
→ ready
- [#5981 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to improve readability and add unit tests](https://github.com/sofa-framework/sofa/pull/5981)
Let's wait for scene and regression tests, and better reviews
→ keep to review
- [#5980 [Type] Quat : Add more unit tests and two bugfixes](https://github.com/sofa-framework/sofa/pull/5980)
→ ready
- [#5979 [Helper] Add `getName` method to all `MessageHandler` implementations and update related tests](https://github.com/sofa-framework/sofa/pull/5979)
→ keep to review
- [#5978 [Helper] Replace console message handler instantiation with singleton usage](https://github.com/sofa-framework/sofa/pull/5978)
This pr uses a singleton to avoid memory leak. Let's launch the scene tests to see if debug info are well output.
→ keep to review
- [#5976 [Visual] Scene center and radius are not longer cached](https://github.com/sofa-framework/sofa/pull/5976)
→ ready
- [#5974 [SofaCUDA] FixedProjectiveConstraint:  Fix for double templates](https://github.com/sofa-framework/sofa/pull/5974)
Wait for other PR to be merged
→ ready
- [#5973 [SofaCUDA] SofaCUDA is now a meta-plugin of two plugins: SofaCUDA.Core and SofaCUDA.Component](https://github.com/sofa-framework/sofa/pull/5973)
Big boy, aggegating all the previous SofaCuda PRs. Test from Paul, then ready
→ then ready
- [#5971 [SofaCUDA] GUI: create extension to use Sofa.GUI with SofaCUDA](https://github.com/sofa-framework/sofa/pull/5971)
Split the GUI related code to deactivate it easily. Test from Paul, then ready
→ then ready
- [#5970 [Haptics] Double iterations to fix LCPForceFeedback_test](https://github.com/sofa-framework/sofa/pull/5970)
Test failing more then even now. Erik want to try reducing the complexity of the contact problem to be solved
→ close
- [#5968 [SofaCUDA] move Qt-related code](https://github.com/sofa-framework/sofa/pull/5968)
Test from Paul, then ready
→ then ready
- [#5967 [SofaCUDA] Reorganize files and components](https://github.com/sofa-framework/sofa/pull/5967)
Move files around. Test from Paul, then ready
→ then ready
- [#5965 [SofaCUDA] Cleanup cmake file and remove obsolete options](https://github.com/sofa-framework/sofa/pull/5965)
Remove a lot of deprecated codes using cudapp and never used code. Test from Paul, then ready
→ then ready
- [#5964 [SofaCUDA] Clean dead code due to required CUDA version](https://github.com/sofa-framework/sofa/pull/5964)
Remove all guarded codes by deprecated macros. Some classes do not have any namespace (cuda files). Test from Paul, then ready
→ ready
- [#5963 [LinearSystem] Update the "M, B, K factors" of the linear system when necessary](https://github.com/sofa-framework/sofa/pull/5963)
→ ready
- [#5962 [SofaCUDA] examples: replace PHP scenes with python3](https://github.com/sofa-framework/sofa/pull/5962)
Changed the PHP scenes into python scenes. Test from Paul, then ready
→ keep to review
- [#5961 [SofaCUDA] Call register functions in the plugin initialization function](https://github.com/sofa-framework/sofa/pull/5961)
Test from Paul, then ready
→ then ready
- [#5958 [Constraint] Add PCR direct constraint solver](https://github.com/sofa-framework/sofa/pull/5958)
Designed for a system in a NewtonRaphson, further PR will be opened about it. Suggestion will be implemented in another PR.
→ ready
- [#5952 [Mapping] Introduce SubsetTopologicalMultiMapping with multiple topology inputs and one output](https://github.com/sofa-framework/sofa/pull/5952)
Suggestion and reviews to be taken into account
→ keep to review
- [#5947 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to support MeshTopology output](https://github.com/sofa-framework/sofa/pull/5947)
→ ready
- [#5936 [SpringForceField] Add stiffness matrix computation to JointSpringForceField](https://github.com/sofa-framework/sofa/pull/5936)
Create a scene to test the component and fix the inconsistency pointed in the review
→ wip
- [#5934 [Core] Rename BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/5934)
CI now passes (without all tests for now)
→ ready
- [#5921 [Type] Mat: better cache locality for operator*(Mat)](https://github.com/sofa-framework/sofa/pull/5921)
→ ready
- [#5920 [Mass] Add unit test framework and tests for Mass components](https://github.com/sofa-framework/sofa/pull/5920)
Unit test failing. Review to be done and wait for updated CI
→ keep to review
- [#5917 [Type] Fix type conversion in RGBAColor](https://github.com/sofa-framework/sofa/pull/5917)
Still failing on the CI. An exception somewhere from a static point of view
→ keep to review
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882)
Reviews are being taken into account
→ keep to review


#### SOFAPYTHON3 PR review
- [#594 Fix typo in method name](https://github.com/sofa-framework/SofaPython3/pull/594)
We could rename it removing the "constraint" from the name in the future
→ ready
- [#593 Support all types of mappings](https://github.com/sofa-framework/SofaPython3/pull/593)
Reviews to be taken into account
→ keep to review
- [#590 Add `getName` method to MessageHandler classes and bindings](https://github.com/sofa-framework/SofaPython3/pull/590)
Related to a SOFA PR
→ keep to review
- [#589 Message handlers are no longer cleared](https://github.com/sofa-framework/SofaPython3/pull/589)
This PR comes from testing the nodebook in a python context (using `with`). In the notebook, `SofaRuntime.init()` clears all message handlers while one is being used when opening the context. SOFA and Python are both singleton and SofaRuntime behavior interferes with the messages. Work around is using the logs from the Python environment.
→ close
- [#588 Introduce bindings for MessageDispatcher](https://github.com/sofa-framework/SofaPython3/pull/588)
One conflict. The naming should be updated accordingly to current convention. 
→ wip
- [#585 Fix rightBeforeLoadingScene method overloading](https://github.com/sofa-framework/SofaPython3/pull/585)
SofaTestAction will be firstly configured and then this PR will be merged
→ keep to review
- [#581 [CMake] Multi-Config: Avoid creating configuration-related folders for the python packages when building](https://github.com/sofa-framework/SofaPython3/pull/581)
→ ready
- [#573 [Controller] POC: overall speedup](https://github.com/sofa-framework/SofaPython3/pull/573)
→ ready
- [#572 Update cachix/install-nix-action to version 31](https://github.com/sofa-framework/SofaPython3/pull/572)
→ ready

#### SOFAGLFW PR review
- [#275 Fix some crash](https://github.com/sofa-framework/SofaGLFW/pull/275)
→ keep to review

#### SOFTROBOTS PR review
- [#344 [behavior] Rename epsilon by energyWeight](https://github.com/SofaDefrost/SoftRobots/pull/344)
→ keep to review

#### SOFTROBOTS.INVERSE PR review
- [#80 Update Conda CI to devel conda packages](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/80)
CI was done since the CI is now using the conda devel packages (SOFA + SofaPython3). SoftRobots plugin still needs to be compiled.
→ ready
- [#77 [solver-constraint] Rename epsilon by energyWeight](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/77)
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#5914  [Config] Introduce CMake function to treat compilation warnings as errors](https://github.com/sofa-framework/sofa/pull/5914)
- [#5935 [Constraint] Improve initialization and state validation in StopperLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5935)
- [#5948 [Topology.Mapping] Support MeshTopology as output in Tetra2TriangleTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5948)
- [#5975 [Project] Update rules for pull-requests regarding AI](https://github.com/sofa-framework/sofa/pull/5975)
- [#5946 [Topology] Add support for adding prism and pyramid elements in MeshTopology](https://github.com/sofa-framework/sofa/pull/5946)
- [#5957 [All] Clean task scheduler usage](https://github.com/sofa-framework/sofa/pull/5957)
- [#5966 [SofaDistanceGrid] Use the correct flag for miniflowvr activation](https://github.com/sofa-framework/sofa/pull/5966)
- [#5972 [Type] Mat: Add unit tests for operators and related  free functions](https://github.com/sofa-framework/sofa/pull/5972)

#### SOFAPYTHON3 PR merged
- [#583 Add binding for `GetVersion` and associated unit tests](https://github.com/sofa-framework/SofaPython3/pull/583)
- [#586 [doc] Use sphinx-design in order to fix doc generation](https://github.com/sofa-framework/SofaPython3/pull/586)
- [#591 Remove unappropriate comment](https://github.com/sofa-framework/SofaPython3/pull/591)
- [#587 Ignore the meshing scenes](https://github.com/sofa-framework/SofaPython3/pull/587)
- [#570 [RPyC] Add new exposed methods to SOFA server](https://github.com/sofa-framework/SofaPython3/pull/570)
- [#580 nix: update sources & lock](https://github.com/sofa-framework/SofaPython3/pull/580)
- [#567 Add python modules that uses the CGAL binding ](https://github.com/sofa-framework/SofaPython3/pull/567)
- [#204 [examples] Add a thermo-elastic example](https://github.com/sofa-framework/SofaPython3/pull/204)

#### BEAMADAPTER PR merged
- [#215 [All] Lifecycle for v26.06](https://github.com/sofa-framework/BeamAdapter/pull/215)

#### SOFAGLFW PR merged
- [#274 Add gizmos from compliance](https://github.com/sofa-framework/SofaGLFW/pull/274)
- [#278 update continuous_key_pressing in SofaGLFWBaseGUI](https://github.com/sofa-framework/SofaGLFW/pull/278)
- [#272 [Dependency] NFD: use the alias for nfd only if it exists](https://github.com/sofa-framework/SofaGLFW/pull/272)
- [#277 Add spaces for visualization in the documentation](https://github.com/sofa-framework/SofaGLFW/pull/277)
- [#276 Update shortcuts section with key events](https://github.com/sofa-framework/SofaGLFW/pull/276)
- [#269 Fix crashes when changing Mouse operation](https://github.com/sofa-framework/SofaGLFW/pull/269)

#### REGRESSION PR merged
- [#101 improve error message and clean the paths](https://github.com/sofa-framework/Regression/pull/101)

#### SOFA.QT PR merged
- [#31 Rapatriate SofaCUDA code related to Qt](https://github.com/sofa-framework/Sofa.Qt/pull/31)

#### COSSERAT PR merged
- [#160 [forcefield] BeamHookeLawForceField: implements buildStiffnessMatrix](https://github.com/SofaDefrost/Cosserat/pull/160)


---

# 26/02/2026
### News
- The [sofa-test-action](https://github.com/sofa-framework/sofa-test-action/tree/v1.0) is now ready to be used/tested on your plugin CI

### Technical discussions
- Discussion about [Jupyter Notebooks](https://notes.inria.fr/fBXWT4OVTmCqGwWkN8pE2w)
    - Working proof of concept (on a server from mybinder)
    - A local installation with conda could be easily done
- Info : API changes in Eigen5 (PR merged by Traversaro)
- External contributions through AI
    - A human has to be in the loop
    - Our contributing rules will be updated too
- CUDA-less preset
    - Let's amke the PR and see if it is interesting
- [#5973 [SofaCUDA] SofaCUDA is now a meta-plugin of two plugins: SofaCUDA.Core and SofaCUDA.Component](https://github.com/sofa-framework/sofa/pull/5973)
    - Important work re-architecturing the SofaCUDA plugin
    - Tests should be added and run using CUDA

### PR review
#### SOFA PR review
- [#5958 [Constraint] Add PCR direct constraint solver](https://github.com/sofa-framework/sofa/pull/5958)
Wait for review + try implementing a generic LinearConstraintSolver unsing SOFA + Alex will try this solver with the incompressibility.  
→ keep to review
- [#5957 [All] Clean task scheduler usage](https://github.com/sofa-framework/sofa/pull/5957)
Some broadly used components where not using the task scheduler properly (by inheriting from TaskSchedulerUser) and thus forcing the nb of thread at maximum. This PR fixes it.
→ ready
- [#5952 [Mapping] Introduce SubsetTopologicalMultiMapping with multiple topology inputs and one output](https://github.com/sofa-framework/sofa/pull/5952)
Wait for Alex's review and the regression tests
→ keep to review
- [#5948 [Topology.Mapping] Support MeshTopology as output in Tetra2TriangleTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5948)
Wait for review from IT3D
→ keep to review
- [#5947 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to support MeshTopology output](https://github.com/sofa-framework/sofa/pull/5947)
Wait for review from IT3D
→ keep to review
- [#5946 [Topology] Add support for adding prism and pyramid elements in MeshTopology](https://github.com/sofa-framework/sofa/pull/5946)
→ ready
- [#5936 [SpringForceField] Add stiffness matrix computation to JointSpringForceField](https://github.com/sofa-framework/sofa/pull/5936)
Create a scene to actually test the component
→ keep to review
- [#5935 [Constraint] Improve initialization and state validation in StopperLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5935)
Take comment into account
→ wip
- [#5934 [Core] Rename BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/5934)
sofa-reviewers got notified. All OS CI are failing. Removing the CI depends on should fix it.
→ keep to review
- [#5921 [Type] Mat: better cache locality for operator*(Mat)](https://github.com/sofa-framework/sofa/pull/5921)
New unit tests have been added as asked. This PR is now based on [#5972](https://github.com/sofa-framework/sofa/pull/5972). Let's wait for the merge of 5972 
→ then ready
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882)
→ changes to be taken into account


#### SOFAPYTHON3 PR review
- [#586 [doc] Use sphinx-design in order to fix doc generation](https://github.com/sofa-framework/SofaPython3/pull/586)
→ ready
- [#585 Fix rightBeforeLoadingScene method overloading](https://github.com/sofa-framework/SofaPython3/pull/585)
Waiting for Damien's feedback
→ keep to review
- [#583 Add binding for `GetVersion` and associated unit tests](https://github.com/sofa-framework/SofaPython3/pull/583)
Could be added in the `__init__` of the SOFA python package so that we can call `sofa.getVersion()`
→ keep to review
- [#581 [CMake] Multi-Config: Avoid creating configuration-related folders for the python packages when building](https://github.com/sofa-framework/SofaPython3/pull/581)
Check nothing has been broken on MSVC
→ keep to review
- [#573 [Controller] POC: overall speedup](https://github.com/sofa-framework/SofaPython3/pull/573)
→ Feedback to be taken into account
- [#572 Update cachix/install-nix-action to version 31](https://github.com/sofa-framework/SofaPython3/pull/572)
Waiting for Nix CI
→ keep to review
- [#570 [RPyC] Add new exposed methods to SOFA server](https://github.com/sofa-framework/SofaPython3/pull/570)
Pedagogical reasons are enough to keep the duplication
→ ready
- [#204 [examples] Add a thermo-elastic example](https://github.com/sofa-framework/SofaPython3/pull/204)
→ ready

#### BEAMADAPTER PR review
- [#215 [All] Lifecycle for v26.06](https://github.com/sofa-framework/BeamAdapter/pull/215)
→ ready

#### SOFAGLFW PR review
- [#276 Update shortcuts section with key events](https://github.com/sofa-framework/SofaGLFW/pull/276)
Need more communication on this
→ ready
- [#275 Fix some crash](https://github.com/sofa-framework/SofaGLFW/pull/275)
→ changes to be taken into account
- [#274 Add gizmos from compliance](https://github.com/sofa-framework/SofaGLFW/pull/274)
Agreement with Alex. Let's create a fork and see if we can fetch it and add the header. Let's wait for Olivier's feedback. Make sure that the header does not include Compliance one.
→ keep to review
- [#269 Fix crashes when changing Mouse operation](https://github.com/sofa-framework/SofaGLFW/pull/269)
→ ready

#### SOFA.QT PR review
- [#31 Rapatriate SofaCUDA code related to Qt](https://github.com/sofa-framework/Sofa.Qt/pull/31)
→ ready

#### COSSERAT PR review
- [#160 [forcefield] BeamHookeLawForceField: implements buildStiffnessMatrix](https://github.com/SofaDefrost/Cosserat/pull/160)
→ ready


### PR merged within the week
#### SOFA PR merged
- [#5959 [Collision] CompositeCollisionPipeline: propagate reset calls on the sub collision pipelines](https://github.com/sofa-framework/sofa/pull/5959)
- [#5953 [HyperElastic] Enable the SelfAdjointEigenSolver in Ogden ](https://github.com/sofa-framework/sofa/pull/5953)
- [#5943 [Mapping] Fix rigid mapping init ](https://github.com/sofa-framework/sofa/pull/5943)
- [#5960 [Mass] Add missing Vec2 template to DiagonalMass in the ObjectFactory](https://github.com/sofa-framework/sofa/pull/5960)
- [#5956 [CI] Fix workflow that trigger conda-ci for devel conda packages](https://github.com/sofa-framework/sofa/pull/5956)
- [#5942 [Collision] CompositeCollisionPipeline: add bwdInit for subcollision pipelines](https://github.com/sofa-framework/sofa/pull/5942)
- [#5938 [Type] Default constructor zero-initialized](https://github.com/sofa-framework/sofa/pull/5938)
- [#5918 [Testing] Modularize functions in ForceFieldTestCreation and add test of buildStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/5918)
- [#5907 [Type] Array/Vec: small refresh for modern C++](https://github.com/sofa-framework/sofa/pull/5907)
- [#5904 [All] Security : memory management, destructors and al](https://github.com/sofa-framework/sofa/pull/5904)
- [#5902 [All] Security: unsafe string operations](https://github.com/sofa-framework/sofa/pull/5902)
- [#5885 [GitHub] Update install-nix-action to version 31](https://github.com/sofa-framework/sofa/pull/5885)

#### SOFAPYTHON3 PR merged
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
- [#582 Fix code block indentation for createScene function](https://github.com/sofa-framework/SofaPython3/pull/582)

#### BEAMADAPTER PR merged
- [#216 Use sofa-test-action ](https://github.com/sofa-framework/BeamAdapter/pull/216)
- [#212 [mapping] BeamProjectionDifferenceMultiMapping: new feature and refactoring](https://github.com/sofa-framework/BeamAdapter/pull/212)

#### SOFAGLFW PR merged
- [#273 [SofaGLFW] Add FPS in the title bar](https://github.com/sofa-framework/SofaGLFW/pull/273)

#### REGRESSION PR merged
- [#100 [scripts] Adding RegressionHelper file with methods to write Error/Warning/Logs highlighted with colors](https://github.com/sofa-framework/Regression/pull/100)
- [#93 [scripts] Add option to load and compare old regression files](https://github.com/sofa-framework/Regression/pull/93)
- [#92 [scripts] Update SofaRegressionProgram to support both JSON and CSV format](https://github.com/sofa-framework/Regression/pull/92)

#### SOFA.QT PR merged
- [#25 UX improvement when navigating from runSofa to scene file in case of Error/Warning. ](https://github.com/sofa-framework/Sofa.Qt/pull/25)


---



# 19/02/2026
### News
- The [sofa-test-action](https://github.com/sofa-framework/sofa-test-action/tree/v1.0) is now ready to be used/tested on your plugin CI. It is a reusable action that launches unit tests, scene tests and regression tests directly on your plugin for master commits and every PRs. It works on Ubuntu, MacOS and Windows. Here is an example PR adding the test to BeamAdapter : https://github.com/sofa-framework/BeamAdapter/pull/216
→ Don't hesitate to try it out and give feedback ! 

### PR review
#### SOFA PR review
- [#5953 [HyperElastic] Enable the SelfAdjointEigenSolver in Ogden ](https://github.com/sofa-framework/sofa/pull/5953)
Let's update the regression tests
→ keep to review
- [#5952 [Mapping] Introduce SubsetTopologicalMultiMapping with multiple topology inputs and one output](https://github.com/sofa-framework/sofa/pull/5952)
Adding regression test is required + need a review from Alex
→ keep to review
- [#5948 [Topology.Mapping] Support MeshTopology as output in Tetra2TriangleTopologicalMapping](https://github.com/sofa-framework/sofa/pull/5948)
Let's wait from IT3D's reviews
→ keep to review
- [#5947 [Topology.Mapping] Refactor Hexa2TetraTopologicalMapping to support MeshTopology output](https://github.com/sofa-framework/sofa/pull/5947)
Let's wait from IT3D's reviews
→ keep to review
- [#5946 [Topology] Add support for adding prism and pyramid elements in MeshTopology](https://github.com/sofa-framework/sofa/pull/5946)
Let's wait from IT3D's reviews
→ keep t o review
- [#5944 [Nix] Update cachix/install-nix-action version to v31](https://github.com/sofa-framework/sofa/pull/5944)
Nix is failing. Maybe a rebase after the merge of #5885 might fix
→ wip
- [#5943 [Mapping] Fix rigid mapping init ](https://github.com/sofa-framework/sofa/pull/5943)
Let's wait for the CI 
→ then ready
- [#5942 [Collision] CompositeCollisionPipeline: add bwdInit for subcollision pipelines](https://github.com/sofa-framework/sofa/pull/5942)
Let's waut for the CI 
→ then ready
- [#5939 [Type] Initialize Mat and Vec with random values](https://github.com/sofa-framework/sofa/pull/5939)
→ closed
- [#5938 [Type] Default constructor zero-initialized](https://github.com/sofa-framework/sofa/pull/5938)
Let's wait for the regression tests.
→ then ready
- [#5937 [LinearSolver] Add unit test for SparseLDLLinearSolver](https://github.com/sofa-framework/sofa/pull/5937)
Take comment into acocunt
→ wip
- [#5936 [SpringForceField] Add stiffness matrix computation to JointSpringForceField](https://github.com/sofa-framework/sofa/pull/5936)
Need more review for next meeting
→ keep to review
- [#5935 [Constraint] Improve initialization and state validation in StopperLagrangianConstraint](https://github.com/sofa-framework/sofa/pull/5935)
Finish discussion
→ keep to review
- [#5934 [Core] Rename BaseObject to BaseComponent](https://github.com/sofa-framework/sofa/pull/5934)
→ ready
- [#5928 [Project] Start dev phase v26.06](https://github.com/sofa-framework/sofa/pull/5928)
→ ready
- [#5921 [Type] Mat: better cache locality for operator*(Mat)](https://github.com/sofa-framework/sofa/pull/5921)
→ ready
- [#5920 [Mass] Add unit test framework and tests for Mass components](https://github.com/sofa-framework/sofa/pull/5920)
Need to fix crash on Ubuntu
→ wip
- [#5918 [Testing] Modularize functions in ForceFieldTestCreation and add test of buildStiffnessMatrix](https://github.com/sofa-framework/sofa/pull/5918)
Wait for more reviews
→ keep to review
- [#5917 [Type] Fix type conversion in RGBAColor](https://github.com/sofa-framework/sofa/pull/5917)
Fixes compilaiton on Windows but crashes on unix. 
→ wip
- [#5915 [Config] Runs clang-tidy on specific targets during the build](https://github.com/sofa-framework/sofa/pull/5915)
Take comment into account
→ keep to review
- [#5914  [Config] Introduce CMake function to treat compilation warnings as errors](https://github.com/sofa-framework/sofa/pull/5914)
This has been broken by anopther PR.
→ wip
- [#5907 [Type] Array/Vec: small refresh for modern C++](https://github.com/sofa-framework/sofa/pull/5907)
→ ready
- [#5905 [Lifecycle] v26.06 : SOFA_HEADER_DEPRECATED](https://github.com/sofa-framework/sofa/pull/5905)
Need to fix Qt compilation
→ wip
- [#5899 [Lifecycle] v26.06 : SOFA_ATTRIBUTE_DEPRECATED ](https://github.com/sofa-framework/sofa/pull/5899)
A PR on at least SoftRobots.Inverse is needed (some other plugins might fail)
→ wip 
- [#5885 [GitHub] Update install-nix-action to version 31](https://github.com/sofa-framework/sofa/pull/5885)
It fixes NIX so let's merge this
→ ready
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882)
Take review into account
→ keep to review

#### SOFAPYTHON3 PR review
- [#581 [CMake] Multi-Config: Avoid creating configuration-related folders for the python packages when building](https://github.com/sofa-framework/SofaPython3/pull/581)
Let's wait for Alex to test this PR on Windows and see if it still fits him.
→ keep to review
- [#573 [Controller] POC: overall speedup](https://github.com/sofa-framework/SofaPython3/pull/573)
Wait for Damien's review
→ keep to review
- [#572 Update cachix/install-nix-action to version 31](https://github.com/sofa-framework/SofaPython3/pull/572)
Nix still failing. We might need to relaunch it after the PR on SOFA has been merged. 
→ keep to review
- [#570 [RPyC] Add new exposed methods to SOFA server](https://github.com/sofa-framework/SofaPython3/pull/570)
Wait for Damien's review
→ keep to review
- [#567 Add python modules that uses the CGAL binding ](https://github.com/sofa-framework/SofaPython3/pull/567)
→ ready
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Hugo need to double ckeck with Léo
→ keep to review

#### BEAMADAPTER PR review
- [#216 Use sofa-test-action ](https://github.com/sofa-framework/BeamAdapter/pull/216)
→ ready
- [#215 [All] Lifecycle for v26.06](https://github.com/sofa-framework/BeamAdapter/pull/215)
→ ready
- [#214 [ci] Fix Regression url zip for other releases, not on master](https://github.com/sofa-framework/BeamAdapter/pull/214)
→ close
- [#212 [mapping] BeamProjectionDifferenceMultiMapping: new feature and refactoring](https://github.com/sofa-framework/BeamAdapter/pull/212)
We should add either a description of the object in C++ or an example scene. 
→ ready

#### SOFAGLFW PR review
- [#273 [SofaGLFW] Add FPS in the title bar](https://github.com/sofa-framework/SofaGLFW/pull/273)
30% Overhead using imgui instead of GLFW for the default scene (more for some other), wait for the screenshot 
→ then ready
- [#272 [Dependency] NFD: use the alias for nfd only if it exists](https://github.com/sofa-framework/SofaGLFW/pull/272)
→ ready
- [#269 Fix crashes when changing Mouse operation](https://github.com/sofa-framework/SofaGLFW/pull/269)
Let's try it.
→ keep to review

#### REGRESSION PR review
- [#100 [scripts] Just add some color in the logs to highlight errors](https://github.com/sofa-framework/Regression/pull/100)
wait for comment to be taken into account
→ keep to review
- [#93 [scripts] Add option to load and compare old regression files](https://github.com/sofa-framework/Regression/pull/93)
→ ready
- [#92 [scripts] Update SofaRegressionProgram to support both JSON and CSV format](https://github.com/sofa-framework/Regression/pull/92)
→ ready




### PR merged within the week
#### SOFA PR merged
- [#5925 [Mass] Fix kinetic energy in MeshMatrixMass when lumped](https://github.com/sofa-framework/sofa/pull/5925)
- [#5913 [Config] Enable W4 option for MSVC](https://github.com/sofa-framework/sofa/pull/5913)
- [#5911 [Ordering] Remove deprecated 'ordering' datafield](https://github.com/sofa-framework/sofa/pull/5911)
- [#5910 [CI] Add action to trigger conda packages "nightly" builds](https://github.com/sofa-framework/sofa/pull/5910)
- [#5929 [Helper] FileSystem::createDirectory:  fix missing return warning](https://github.com/sofa-framework/sofa/pull/5929)
- [#5931 [Framework] BaseMatrix:: Remove warnings about overloaded-virtual about add()](https://github.com/sofa-framework/sofa/pull/5931)
- [#5888  [Lifecycle] v26.06 : SOFA_ATTRIBUTE_DISABLED](https://github.com/sofa-framework/sofa/pull/5888)

#### SOFAPYTHON3 PR merged
- [#579 fix wrong parameter order in addDForce and addKToMatrix](https://github.com/sofa-framework/SofaPython3/pull/579)
- [#578 Add bindings for prism and pyramid topology functions](https://github.com/sofa-framework/SofaPython3/pull/578)
- [#577 ordering field is deprecated, use NaturalOrderingMethod instead](https://github.com/sofa-framework/SofaPython3/pull/577)
- [#576 Redirect SOFA logs to Python's sys.stdout using a custom PythonMessageHandler](https://github.com/sofa-framework/SofaPython3/pull/576)
- [#561 Clean getRecords in Timer module](https://github.com/sofa-framework/SofaPython3/pull/561)

#### SOFA.QT PR merged
- [#30 include `sofa/core/fwd.h` instead of the forward declaration](https://github.com/sofa-framework/Sofa.Qt/pull/30)

---

# 12/02/2026

### News
- Update about TIRREX
    - sofa-core library is now officially on the conda forge
    - Another PR is pending on conda forge since :christmas_tree:
    - RigidBodyDynamics plugin with a robotic hand
    - Pixi CI
- Starting discussion about mapped mapped
- Presentation of Jupyter Notebook
    - powerful tool to lean/teach SOFA
    - work of an intern extended by Alex
    - tests are added to check the notebook
    - it would be nice to get an online version (using notebook.link from QwantStack or mybinder.org) avoiding installing SOFA. The solution using notebook.link requires a web-assembly compilation for this.


### PR review
#### SOFAPYTHON3 PR review
- [#579 fix wrong parameter order in addDForce and addKToMatrix](https://github.com/sofa-framework/SofaPython3/pull/579)
→ ready
- [#578 Add bindings for prism and pyramid topology functions](https://github.com/sofa-framework/SofaPython3/pull/578)
→ ready
- [#577 ordering field is deprecated, use NaturalOrderingMethod instead](https://github.com/sofa-framework/SofaPython3/pull/577)
Modify scene to follow depreciation
→ ready 
- [#576 Redirect SOFA logs to Python's sys.stdout using a custom PythonMessageHandler](https://github.com/sofa-framework/SofaPython3/pull/576)
This could have be implemented in the `__init__` of the module SofaRuntime for instance. Could be done in another PR.
→ ready
- [#573 [Controller] POC: overall speedup](https://github.com/sofa-framework/SofaPython3/pull/573)
New changes made by Fred. Pending Damien's review, then ready
→ keep to review
- [#572 Update cachix/install-nix-action to version 31](https://github.com/sofa-framework/SofaPython3/pull/572)
Changing version made the nix ci crash. 
→ wip
- [#567 Add python modules that uses the CGAL binding ](https://github.com/sofa-framework/SofaPython3/pull/567)
→ ready
- [#561 Clean getRecords in Timer module](https://github.com/sofa-framework/SofaPython3/pull/561)
→ ready
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
If working as expected, let's get this merged. Examples of ForceFields are not extensive enough, we should work on this. Alex is working on a 
→ keep to review

#### BEAMADAPTER PR review
- [#214 [ci] Fix Regression url zip for other releases, not on master](https://github.com/sofa-framework/BeamAdapter/pull/214)
CI is broken because of last commit
→ wip
- [#212 [mapping] BeamProjectionDifferenceMultiMapping: new feature and refactoring](https://github.com/sofa-framework/BeamAdapter/pull/212)
Need real review during next week
→ keep to review

#### SOFAGLFW PR review
- [#269 Fix crashes when changing Mouse operation](https://github.com/sofa-framework/SofaGLFW/pull/269)
Need to test if value entered are kept even without the static value
→ keep to review

#### REGRESSION PR review
- [#100 [scripts] Just add some color in the logs to highlight errors](https://github.com/sofa-framework/Regression/pull/100)
Need real review during next week
→ keep to review
- [#93 [scripts] Add option to load and compare old regression files](https://github.com/sofa-framework/Regression/pull/93)
Need real review during next week
→ keep to review
- [#92 [scripts] Update SofaRegressionProgram to support both JSON and CSV format](https://github.com/sofa-framework/Regression/pull/92)
Need real review during next week
→ keep to review

#### SOFA.QT PR review
- [#30 include `sofa/core/fwd.h` instead of the forward declaration](https://github.com/sofa-framework/Sofa.Qt/pull/30)
→ ready

#### SOFTROBOTS PR review
- [#344 [behavior] Rename epsilon by energyWeight](https://github.com/SofaDefrost/SoftRobots/pull/344)
Wait for [#77](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/77)
→ keep to review

#### SOFTROBOTS.INVERSE PR review
- [#77 [solver-constraint] Rename epsilon by energyWeight](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/77)
Should rather use an homogeneous way to manage the lifecycle in all codes. Avoid the boiler plate code in the init. Paul will test this PR soon with his new sofa-test-action.
Olivier will also take a look at the failing conda CI and update it with Pixi
→ keep to review

### PR merged within the week
#### SOFA PR merged
- [#5945 [Simulation.Core] use `getNodeObjects` for cleaner iteration over objects](https://github.com/sofa-framework/sofa/pull/5945)
- [#5877 [Type] Introduce function to compute the determinant of any square matrix](https://github.com/sofa-framework/sofa/pull/5877)
- [#5940 [Type] Add unit tests for matrix default constructors](https://github.com/sofa-framework/sofa/pull/5940)
- [#5932 [Framework] remove virtual keyword for final classes](https://github.com/sofa-framework/sofa/pull/5932)
- [#5909 [Type] Mat: add unit tests and fix isDiagonal()](https://github.com/sofa-framework/sofa/pull/5909)
- [#5903 [All] Security : nullptr checks](https://github.com/sofa-framework/sofa/pull/5903)
- [#5901 [all] Security: fix overflows](https://github.com/sofa-framework/sofa/pull/5901)
- [#5891 [Core] BaseObject: remove components from the slave list](https://github.com/sofa-framework/sofa/pull/5891)
- [#5889 [Config] CMake: Shallow clone when using the git-fetch mechanism](https://github.com/sofa-framework/sofa/pull/5889)
- [#5898  [all] Clean uncovered lifecycle codes](https://github.com/sofa-framework/sofa/pull/5898)
- [#5892 [Lifecycle] v26.06 : SOFA_HEADER_DISABLED](https://github.com/sofa-framework/sofa/pull/5892)
- [#5883 [script] replace bash script by Python](https://github.com/sofa-framework/sofa/pull/5883)
- [#5841 [Collision] Introduce multi-staged collision pipeline](https://github.com/sofa-framework/sofa/pull/5841)
- [#5916 CMake & Nix: add tight_inclusion](https://github.com/sofa-framework/sofa/pull/5916)

#### SOFAGLFW PR merged
- [#266 Show more information about SOFA](https://github.com/sofa-framework/SofaGLFW/pull/266)

#### REGRESSION PR merged
- [#99 [scripts] Fix recursive node parsing was forgetting root and add option to test if MechanicalObject is mapped ](https://github.com/sofa-framework/Regression/pull/99)
- [#98 [refs] rename all references files with new default name](https://github.com/sofa-framework/Regression/pull/98)
- [#96 [References] Add CompositeCollisionPipeline scenes](https://github.com/sofa-framework/Regression/pull/96)

#### SOFA.QT PR merged
- [#28 Follow lifecycle for isNegligible function](https://github.com/sofa-framework/Sofa.Qt/pull/28)
- [#29 Follow lifecycle #5905](https://github.com/sofa-framework/Sofa.Qt/pull/29)

#### SOFTROBOTS.INVERSE PR merged
- [#79 [extlibs] fixes qpOASES libs conflict](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/79)

#### SOFAVISCOELASTIC PR merged
- [#41 Update package name in binding macro](https://github.com/SofaDefrost/SofaViscoElastic/pull/41)


---
# 05/02/2026

### News
- Update of the release:
    - binary created
    - official publication will be done within the next 48h
- Presentation of Jupyter Notebook (postponed next week)

### Technical discussions
- [#5916 CMake & Nix: add tight_inclusion](https://github.com/sofa-framework/sofa/pull/5916)
    - process to add a rockies dependency (Tight Inclusion)
    - should be validated by STC
    - researchers coding, not finished
    - present in conda but cannot install properly : patch not in upstream
(divergence between packages)
    - symptomatic error : know what you miss
    - define our relationship with the authors
- An evolution of the process of adding a dependency in the core is needed. To make sure every time a dependency is added we need to make sure every consequences are though of. 
- target `SofaGTestMain` 
    - target to be linked against all targets for unit tests
    - allow to init() and cleanup() before and after all tests
    - install is not done usually since we do not distribute it
- libraries targets sorted in a folder `⁨libraries`⁩despite the command`set_target_properties(${PROJECT_NAME} PROPERTIES FOLDER Sofa.Framework)`
    - command `Sofa.Framework` is useless : two contradictory intentions sofa_add_* (module/library/plugin) will do the sort, Sofa.Component will overwrite to sort into a `Sofa.Component` folder
    - clarify this later 
- [#5891 [Core] BaseObject: remove components from the slave list](https://github.com/sofa-framework/sofa/pull/5891)
    -  if a component is overriding this function and not calling `super::cleanup()`
    -  the template method pattern would solve this
- [#573 [Controller] POC: overall speedup](https://github.com/sofa-framework/SofaPython3/pull/573)
    - We could have a review from Damien
    - Need to take a dynamic change of the method into account (see pr comment) 
- [#5938 [Type] Default constructor zero-initialized](https://github.com/sofa-framework/sofa/pull/5938)
    - we had a component if not initialized (with no_init). This has been changed since [#4396](https://github.com/sofa-framework/sofa/pull/4396)
    - this went un-noticed due to the compilers we use
    - we should initialize to zero by default, explicitly


### PR review
#### SOFA PR review
- [#5916 CMake & Nix: add tight_inclusion](https://github.com/sofa-framework/sofa/pull/5916)
→ ready
- [#5911 [Ordering] Remove deprecated 'ordering' datafield](https://github.com/sofa-framework/sofa/pull/5911)
Scene tests are falling
→ wip 
- [#5909 [Type] Mat: add unit tests and fix isDiagonal()](https://github.com/sofa-framework/sofa/pull/5909)
→ ready
- [#5908 [Collision.Geometry] Use StateAccessor and Topology accessor](https://github.com/sofa-framework/sofa/pull/5908)
Need time to fix it
→ keep to review
- [#5907 [Type] Array/Vec: small refresh for modern C++](https://github.com/sofa-framework/sofa/pull/5907)
Remove stl version of inner product and accumulate because of a slow down in debug debug + add a comment
→ keep to review
- [#5905 [Lifecycle] v26.06 : SOFA_HEADER_DEPRECATED](https://github.com/sofa-framework/sofa/pull/5905)
Need to fix compilation
→ wip
- [#5904 [All] Security : memory management, destructors and al](https://github.com/sofa-framework/sofa/pull/5904)
→ ready
- [#5903 [All] Security : nullptr checks](https://github.com/sofa-framework/sofa/pull/5903)
→ ready
- [#5902 [All] Security: unsafe string operations](https://github.com/sofa-framework/sofa/pull/5902)
→ ready
- [#5901 [All] Security: fix overflows](https://github.com/sofa-framework/sofa/pull/5901)
Remove wouldOverflowCompliance and use the hardening method
→ ready
- [#5899 [Lifecycle] v26.06 : SOFA_ATTRIBUTE_DEPRECATED ](https://github.com/sofa-framework/sofa/pull/5899)
SoftRobots.Inverse needs an update
→ keep to review
- [#5898  [all] Clean uncovered lifecycle codes](https://github.com/sofa-framework/sofa/pull/5898)
→ ready
- [#5895 [Spring] Add empty buildStiffnessMatrix in JointSpringForceField](https://github.com/sofa-framework/sofa/pull/5895)
Superseed by #5936
→ close
- [#5891 [Core] BaseObject: remove components from the slave list](https://github.com/sofa-framework/sofa/pull/5891)
see technical discussions 
→ ready
- [#5889 [Config] CMake: Shallow clone when using the git-fetch mechanism](https://github.com/sofa-framework/sofa/pull/5889)
→ ready
- [#5888  [Lifecycle] v26.06 : SOFA_ATTRIBUTE_DISABLED](https://github.com/sofa-framework/sofa/pull/5888)
Take remarks into account then ready 
→ keep to review
- [#5885 [GitHub] Update install-nix-action to version 31](https://github.com/sofa-framework/sofa/pull/5885)
Merge 5916 then this one if nix green
→ keep to review
- [#5883 [script] replace bash script by Python](https://github.com/sofa-framework/sofa/pull/5883)
→ ready
- [#5877 [Type] Introduce function to compute the determinant of any square matrix](https://github.com/sofa-framework/sofa/pull/5877)
→ keep to review
- [#5873 Quick test on current regression on the CI](https://github.com/sofa-framework/sofa/pull/5873)
Would be a real plus to detect / warn when a test reference is not found
→ closed
- [#5841 [Collision] Introduce multi-staged collision pipeline](https://github.com/sofa-framework/sofa/pull/5841)
→ ready
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
Waiting for a mesh to test
→ wip

#### SOFAPYTHON3 PR review
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Another try should be done
→ keep to review

#### SOFAGLFW PR review
- [#269 Fix crashes when changing Mouse operation](https://github.com/sofa-framework/SofaGLFW/pull/269)
Paul will test, then ready
→ keep to review
- [#266 Show more information about SOFA](https://github.com/sofa-framework/SofaGLFW/pull/266)
→ ready

#### REGRESSION PR review
- [#99 [scripts] Fix recursive node parsing was forgetting root and add option to test if mechanicalObject is mapped ](https://github.com/sofa-framework/Regression/pull/99)
Difference between current regression and new one with a error of 10^-7 with a threshold if 10^-8. Using json has been finally selected, versatile
→ keep to review
- [#98 [refs] rename all references files with new default name](https://github.com/sofa-framework/Regression/pull/98)
→ ready

#### SOFA.QT PR review
- [#29 Follow lifecycle #5905](https://github.com/sofa-framework/Sofa.Qt/pull/29)
→ ready
- [#28 Follow lifecycle for isNegligible function](https://github.com/sofa-framework/Sofa.Qt/pull/28)
→ ready

#### SOFTROBOTS.INVERSE PR review
- [#79 [extlibs] fixes qpOASES libs conflict](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/79)
Integration of changes from the original repository of qpOASES. The use of the same BLAS version could also be an option. The use of ProxSuite could be the next way to go. Could be discussed at the next STC.
→ ready

### PR merged within the week
#### SOFA PR merged
- [#5924 [Helper] Match ubuntu implementation of create dir for Windows](https://github.com/sofa-framework/sofa/pull/5924)
- [#5926 [Type] Deprecated determinant for non-square matrices](https://github.com/sofa-framework/sofa/pull/5926)
- [#5919 [Elastic] Load required plugin in test](https://github.com/sofa-framework/sofa/pull/5919)
- [#5906 [all] Fix some compilation warnings](https://github.com/sofa-framework/sofa/pull/5906)
- [#5900 [All] Security: malloc checks](https://github.com/sofa-framework/sofa/pull/5900)
- [#5880 [CMake] Fix cmake error on already defined metis target](https://github.com/sofa-framework/sofa/pull/5880)
- [#5879 [Tools] Fix windows postinstall](https://github.com/sofa-framework/sofa/pull/5879)
- [#5871 [Lagrangian.Solver] UnbuiltConstraintSolver: Fix resetForUnbuiltResolution (constraint re-ordering)](https://github.com/sofa-framework/sofa/pull/5871)
- [#5857 [helper/system] FileRepository: adds findAllFilesInRepository method](https://github.com/sofa-framework/sofa/pull/5857)
- [#5923 [SofaMatrix] Rollback to metis 5.1.0](https://github.com/sofa-framework/sofa/pull/5923)
- [#5927 [v25.12] Add changelog](https://github.com/sofa-framework/sofa/pull/5927)

#### SOFAPYTHON3 PR merged
- [#575 include `sofa/core/fwd.h` instead of the forward declaration](https://github.com/sofa-framework/SofaPython3/pull/575)
- [#574 [Example] MessageHandler: fix mixed-up quote/doublequote](https://github.com/sofa-framework/SofaPython3/pull/574)
- [#566 Generalize use of initRoot](https://github.com/sofa-framework/SofaPython3/pull/566)
- [#556 Remove the implementation of getPathName as it is now in Sofa.Core.BaseData](https://github.com/sofa-framework/SofaPython3/pull/556)
- [#569 Introduce an example of a custom message handler](https://github.com/sofa-framework/SofaPython3/pull/569)
- [#571 Follow lifecycle v26.06 deprecated header : task](https://github.com/sofa-framework/SofaPython3/pull/571)

#### BEAMADAPTER PR merged
- [#213 Add missing required plugin](https://github.com/sofa-framework/BeamAdapter/pull/213)

#### SOFAGLFW PR merged
- [#271 Remove some compilation warnings](https://github.com/sofa-framework/SofaGLFW/pull/271)
- [#270 Introduce widget for bounding box](https://github.com/sofa-framework/SofaGLFW/pull/270)
- [#267 Resize the plugins window the first use](https://github.com/sofa-framework/SofaGLFW/pull/267)
- [#265 Open documentation in context menu](https://github.com/sofa-framework/SofaGLFW/pull/265)
- [#264 move bool implementation in a dedicated file](https://github.com/sofa-framework/SofaGLFW/pull/264)

#### REGRESSION PR merged
- [#97 [scripts] Fix support of REGRESSION_DIR env variable](https://github.com/sofa-framework/Regression/pull/97)
- [#88 [scripts] Add option to display reference state along the simulation to visually compare them](https://github.com/sofa-framework/Regression/pull/88)
- [#91 [scripts] Add filter to select scenes for regression detection](https://github.com/sofa-framework/Regression/pull/91)

#### SOFA.METIS PR merged
- [#18 Rollback to metis 5.1.0](https://github.com/sofa-framework/Sofa.Metis/pull/18)

#### SOFTROBOTS PR merged
- [#340 feat(constraint): Improve SurfacePressureConstraint logic and fix bug](https://github.com/SofaDefrost/SoftRobots/pull/340)

#### SOFAVISCOELASTIC PR merged
- [#40 Fix a few example scenes](https://github.com/SofaDefrost/SofaViscoElastic/pull/40)

---

# 30/01/2026
### News
- Exceptionally the SOFA dev meeting took place on Friday afternoon
- v25.12 release should come before the end of January !


### Technical discussions
- Issue with Metis (see #[#5878](https://github.com/sofa-framework/sofa/pull/5878)), the binaries are crashing in the Eigen support code for Metis when version is 5.2.1. Full debut mode is not helping analyzing the bug.
The error stops when simulation speed decreases, thus possibly linked to multithreading. For the release, we suggest to roll-back to 5.1.0. Either the problem is in SOFA else we should signal the issue to mark the Conda package as broken. EigenSimplicialLDLT using Metis is crashing too. This would advocate that since SOFA + Eigen experience the issue, the problem origins in Metis.
- Blinking [LCPForceFeedback_test #4671](https://github.com/sofa-framework/sofa/issues/4671): rather than deactivating the test, we could investigate the number of iterations computed by the Gauss-Seidel in the LCPForceFeedback and decrease this number (+ update the reference values)
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882): this comes from the [Elasticity plugin](https://github.com/alxbilger/Elasticity). Linear elasticity is introduced in two different classes : pure linear elasticity and co-rotational elasticity. PR is not finished yet.
The component agnostic from the type of element is not yet added. Other features like test codes, benchmarks (in C++, in Python), the mass (not necessarily restricting to a tensor mass implementation, approximating non-simplex cases), plasticity are still present in the plugin. 



### PR review
#### SOFA PR review
- [#5889 [Config] CMake: Shallow clone when using the git-fetch mechanism](https://github.com/sofa-framework/sofa/pull/5889)
A ci-depends-on has been added in the PR description to test
→ keep to review
- [#5888  [Lifecycle] v26.06 : SOFA_ATTRIBUTE_DISABLED](https://github.com/sofa-framework/sofa/pull/5888)
Lifecycle has started, four PRs are open to remove and disable codes
→ keep to review
- [#5885 [GitHub] Update install-nix-action to version 31](https://github.com/sofa-framework/sofa/pull/5885)
New dependencies appeared in SOFA (nholmann_json, tight_inclusion) however tight_inclusion is not yet distributed with Nix.
→ keep to review
- [#5883 [script] replace bash script by Python](https://github.com/sofa-framework/sofa/pull/5883)
Compilation issue, due to "unexpected character"
→ wip
- [#5882 [FEM.Elastic] Introduce generic element-agnostic elastic FEM force field](https://github.com/sofa-framework/sofa/pull/5882)
Need a thorough review from as many people as possible
→ keep to review
- [#5880 [CMake] Fix CMake error on already defined Metis target](https://github.com/sofa-framework/sofa/pull/5880)
Problem faced when compiling with various versions of Metis
→ ready
- [#5879 [Tools] Fix windows postinstall](https://github.com/sofa-framework/sofa/pull/5879)
Under Windows, few people were using the install process outside from the release
→ ready
- [#5878 [tools] Remove autoload of Sofa.Metis for windows](https://github.com/sofa-framework/sofa/pull/5878)
A new PR will be done to change the Metis version
→ closed
- [#5877 [Type] Introduce function to compute the determinant of any square matrix](https://github.com/sofa-framework/sofa/pull/5877)
Pending Paul's implementation
→ keep to review
- [#5876 [Type] Remove non-square determinant](https://github.com/sofa-framework/sofa/pull/5876)
PR is not to merge because since the deprecation layer is not implemented. Later a generic implement would be proposed.
→ wip
- [#5875 [Lagrangian.Solver] UnbuiltConstraintSolver: implement hotstart](https://github.com/sofa-framework/sofa/pull/5875)
Pending reply to reviews
→ keep to review
- [#5873 Quick test on current regression on the CI](https://github.com/sofa-framework/sofa/pull/5873)
This PR is a draft, adding two changes to check if the regressions are well caught. Before this was not caught, [PR#98](https://github.com/sofa-framework/Regression/pull/98) has to be checked, reviewed and merged to fix regressions.
→ draft
- [#5857 [helper/system] FileRepository: adds findAllFilesInRepository method](https://github.com/sofa-framework/sofa/pull/5857)
→ ready
- [#5841 [Collision] Introduce multi-staged collision pipeline](https://github.com/sofa-framework/sofa/pull/5841)
Pending Paul's review
→ keep to review
- [#5822 [Spring] SpringForceField now handles configuration singularity](https://github.com/sofa-framework/sofa/pull/5822)
Create test case reproducing the singular configuration. Investigate the role of regParams. Remove magic numbers and make it as data
→ wip
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
PR updated but a mesh would needed to actually test the PR
→ keep to review
- [#5383 [MechanicalLoad] Factorize damping forcefields](https://github.com/sofa-framework/sofa/pull/5383)
Scene tests failing
→ wip

### PR merged within the week
#### SOFA PR merged
- [#5906 [all] Fix some compilation warnings](https://github.com/sofa-framework/sofa/pull/5906)
- [#5827 [SofaCUDA] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5827)
- [#5897 [StateContainer] Fix warning in MechanicalObjectVOp_test](https://github.com/sofa-framework/sofa/pull/5897)
- [#5896 [ODESolver] Minor fix warning in NewtonRaphsonSolver_test](https://github.com/sofa-framework/sofa/pull/5896)
- [#5894 [Core] Fix warning in CollisionModel](https://github.com/sofa-framework/sofa/pull/5894)
- [#5886 [Mass] Remove wrong URL from doxygen](https://github.com/sofa-framework/sofa/pull/5886)
- [#5884 [Core] Show closest matches only if any](https://github.com/sofa-framework/sofa/pull/5884)
- [#5874 [CMake] Bump SOFA version v25.12.00](https://github.com/sofa-framework/sofa/pull/5874)
- [#5869 [CMake] Remove CGALPlugin from supported plugins](https://github.com/sofa-framework/sofa/pull/5869)

#### SOFAPYTHON3 PR merged
- [#556 Remove the implementation of getPathName as it is now in Sofa.Core.BaseData](https://github.com/sofa-framework/SofaPython3/pull/556)
- [#569 Introduce an example of a custom message handler](https://github.com/sofa-framework/SofaPython3/pull/569)
- [#571 Follow lifecycle v26.06 deprecated header : task](https://github.com/sofa-framework/SofaPython3/pull/571)

#### SOFAGLFW PR merged
- [#270 Introduce widget for bounding box](https://github.com/sofa-framework/SofaGLFW/pull/270)
- [#267 Resize the plugins window the first use](https://github.com/sofa-framework/SofaGLFW/pull/267)
- [#265 Open documentation in context menu](https://github.com/sofa-framework/SofaGLFW/pull/265)
- [#264 move bool implementation in a dedicated file](https://github.com/sofa-framework/SofaGLFW/pull/264)
- [#261 Fix ImGui DPI scaling by using DPI-scaled fonts and removing inverse global scaling](https://github.com/sofa-framework/SofaGLFW/pull/261)

#### REGRESSION PR merged
- [#91 [scripts] Add filter to select scenes for regression detection](https://github.com/sofa-framework/Regression/pull/91)
- [#90 [scripts] Add description for the input argument](https://github.com/sofa-framework/Regression/pull/90)
- [#89 [scripts] error message if directory not exist](https://github.com/sofa-framework/Regression/pull/89)

#### SOFAVISCOELASTIC PR merged
- [#40 Fix a few example scenes](https://github.com/SofaDefrost/SofaViscoElastic/pull/40)


---

# 22/01/2026
### News
- v25.12 release should come before the end of January !
- The consortium will take part to a workshop on simulation @ICRA2026, thanks to Ziqiu Zeng at NUS!

### Technical discussions
- [#5878 [tools] Remove autoload of Sofa.Metis for windows](https://github.com/sofa-framework/sofa/pull/5878)
    - Couple of scenes are crashing due to metis, only occurring on Windows. It might take time to fix it, that's the reason why the suggestion is to remove it from autoload
    - The bug does not occur with Pixi
    - Ideas to investigate
        - Test binaries from Pixi and investigate the Pixi patch
        - Try the release without CGAL to see if it solves the issue
    - OrderingMethod for a direct solver is a property hidden to user, which is based on a plugin (Metis) by default if one is found. We could find an alternative Scotch
- [#5869 [CMake] Remove CGALPlugin from supported plugins](https://github.com/sofa-framework/sofa/pull/5869)
    - Half of Ubuntu compilations fails due to CGAL plugin memory issues
    - Only MeshGenerationFromImage is a valuable code from the plugin, the rest has equivalent in Python
- [#5875 [Lagrangian.Solver] UnbuiltConstraintSolver: implement hotstart](https://github.com/sofa-framework/sofa/pull/5875)
    - Hotstart for unbuilt constraint solver
    - Performance drop when using UnbuildConstraintSolver instead of LCPConstraintSolver
    - Let's make a deeper review on this pr now we know that it has been generated by AI
    - Part of this work was partially generated from an AI, how to manage such AI-generated codes: define a flag "pr: ai-generated" to notify reviewers
    - Jacobi could also undergo the same changes (see with Paul)
- [#94 Running SofaRegressionProgram on SOFA /examples directory](https://github.com/sofa-framework/Regression/issues/94)
    - 20 out of 67 regressions are actually tested (30 are not tested, and warning silently)
    - Name of the MechanicalObject is used to generate the state export. However. The default name was "MObject" and it has been updated to "MechanicalObject", the CompareState did not find the reference (without throwing a warning/error as stated in [#45](https://github.com/sofa-framework/Regression/issues/45))
    - We also need tom implement other metrics in the next python script for regression because the current way of doing it accumulated errors during the simulation. So very clone behavior might break the regression. 


### PR review

#### SOFAGLFW PR review
- [#261 Fix ImGui DPI scaling by using DPI-scaled fonts and removing inverse global scaling](https://github.com/sofa-framework/SofaGLFW/pull/261)
Review needed but conflicts to solve first
→ keep to review

#### REGRESSION PR review
- [#93 [scripts] Add option to load and compare old regression files](https://github.com/sofa-framework/Regression/pull/93)
Wip because a difference with old references (check on mapped MechanicalObject)
→ wip
- [#92 [scripts] Update SofaRegressionProgram to export in CSV format](https://github.com/sofa-framework/Regression/pull/92)
The version of the RegressionProgram could be added, regarding backward compatibility. Why not keeping both (csv and json) but then we might face issues of coherency, compatibility. Lucas is working on comparing serialized exports from SOFA. This could be extended to the regression.
→ keep to review
- [#91 [scripts] Add filter to select scenes for regression detection](https://github.com/sofa-framework/Regression/pull/91)
Add an example, then ready
→ keep to review
- [#90 [scripts] Add description for the input argument](https://github.com/sofa-framework/Regression/pull/90)
→ ready
- [#88 [scripts] Add option to display reference state along the simulation to visually compare them](https://github.com/sofa-framework/Regression/pull/88)
Using Python, a check could be added to export and compare framebuffers in order to test visual models. Some reviews
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#5872 [tools] Remove Sofa.Qt from autoload](https://github.com/sofa-framework/sofa/pull/5872)
- [#5851 [Helper::Utils] Add method to be able to manually set SOFAPathPrefix to override getExecutablePath if SOFA_ROOT is not set](https://github.com/sofa-framework/sofa/pull/5851)
- [#5865 [Helper] Add a quiet option for testing methods](https://github.com/sofa-framework/sofa/pull/5865)
- [#5862 [GL] Modify the FFMPeg recorder to be able to use it in SofaGLFW](https://github.com/sofa-framework/sofa/pull/5862)
- [#5870 [GL] Deal with non existing path for ffmprg in VideoRecorderFFMPEG](https://github.com/sofa-framework/sofa/pull/5870)
- [#5868 [CMake] Remove SofaViscoElastic from supported plugins](https://github.com/sofa-framework/sofa/pull/5868)
- [#5867 [Helper] FileSystem: (really) fix compilation on macOS](https://github.com/sofa-framework/sofa/pull/5867)
- [#5866 [Helper] Fix compilation](https://github.com/sofa-framework/sofa/pull/5866)
- [#5852 [Core] Support generic drawing of edges and quads](https://github.com/sofa-framework/sofa/pull/5852)
- [#5850 [Geomagic] Fix crash when drawDevice is set to true and add option to log haptic thread speed](https://github.com/sofa-framework/sofa/pull/5850)
- [#5861 [FEM] Less calls to getValue](https://github.com/sofa-framework/sofa/pull/5861)
- [#5798 [FileSystem] Add openFileWithDefaultApplication method](https://github.com/sofa-framework/sofa/pull/5798)

#### SOFAGLFW PR merged
- [#263 Patch install path for ini ](https://github.com/sofa-framework/SofaGLFW/pull/263)
- [#262 Use Sofa/GL VideoRecorderFFMPEG ](https://github.com/sofa-framework/SofaGLFW/pull/262)
- [#260 Fix saving of settings.ini](https://github.com/sofa-framework/SofaGLFW/pull/260)
- [#256 Hide non-public interface](https://github.com/sofa-framework/SofaGLFW/pull/256)
- [#255 Allow user to close the Selection window](https://github.com/sofa-framework/SofaGLFW/pull/255)
- [#259 First context menu in the scene graph](https://github.com/sofa-framework/SofaGLFW/pull/259)
- [#257 Improve UX of tables of Vec](https://github.com/sofa-framework/SofaGLFW/pull/257)
- [#258 Introduce SOFA clang-format file](https://github.com/sofa-framework/SofaGLFW/pull/258)

#### REGRESSION PR merged
- [#69 New regression in python](https://github.com/sofa-framework/Regression/pull/69)

#### SOFTROBOTS.INVERSE PR merged
- [#78 [CMake] Change python binding package name](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/78)


---

# 15/01/2026

## News
- Awards : discuss format
    - either two prizes for the two-best contributions
    - or one prize for the best contribution and one for the best SW26 presentation

Discussion concluded on the fact that we would need clear criteria also for the presentation but it is a good idea if it helps us to save time and if it helps people into making a presentation

### Technical discussions
- [#5862 [GL] Modify the FFMPeg recorder to be able to use it in SofaGLFW](https://github.com/sofa-framework/sofa/pull/5862)
→ The current binaries are not compatible with the latest LTS. We need to take the link to FFMPEG libs out of the linking. This PR uses the 'old way' used with Qt based using the executable. 
- Claude coding agent for SOFA is really powerful

### PR review
#### SOFA PR review
- [#5862 [GL] Modify the FFMPeg recorder to be able to use it in SofaGLFW](https://github.com/sofa-framework/sofa/pull/5862)
→ see technical discussion
- [#5861 [FEM] Less calls to getValue](https://github.com/sofa-framework/sofa/pull/5861)
→ ready
- [#5857 [helper/system] FileRepository: adds findAllFilesInRepository method](https://github.com/sofa-framework/sofa/pull/5857)
Some comments about code refactoring (lambda)
→ keep to review
- [#5850 [Geomagic] Fix crash when drawDevice is set to true and add option to log haptic thread speed](https://github.com/sofa-framework/sofa/pull/5850)
→ ready
- [#5841 [Collision] Introduce multi-staged collision pipeline](https://github.com/sofa-framework/sofa/pull/5841)
→ wip
- [#5837 [GitHub] Add write permissions to filter_build job](https://github.com/sofa-framework/sofa/pull/5837)
→ wip
- [#5827 [SofaCUDA] Apply new factory registration mechanism](https://github.com/sofa-framework/sofa/pull/5827)
Wait for a short review then ready.
→ keep to review
- [#5822 [Spring] SpringForceField now handles configuration singularity](https://github.com/sofa-framework/sofa/pull/5822)
→ consortium will take over the PRs
- [#5821 [IO] Update MeshVTKLoader so that it can read polydata description of meshes](https://github.com/sofa-framework/sofa/pull/5821)
→ consortium will take over the PRs
- [#5798 [FileSystem] Add openFileWithDefaultApplication method](https://github.com/sofa-framework/sofa/pull/5798)
This new API is not used (yet) in SOFA / SOFAGLFW (could be possibly added further to [SofaGLFW#259](https://github.com/sofa-framework/SofaGLFW/pull/259))
→ ready 

#### SOFAPYTHON3 PR review
- [#561 Clean getRecords in Timer module](https://github.com/sofa-framework/SofaPython3/pull/561)
PR cleans the code. Hugo will test it
→ keep to review
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Seems to work for Paul, to be tested by others
→ keep to review

#### SOFAGLFW PR review
- [#262 Use Sofa/GL VideoRecorderFFMPEG ](https://github.com/sofa-framework/SofaGLFW/pull/262)
→ see technical discussion
- [#261 Fix ImGui DPI scaling by using DPI-scaled fonts and removing inverse global scaling](https://github.com/sofa-framework/SofaGLFW/pull/261)
Fonts size was not updated properly depending on the screen resolution. This PR has to be tested
→ keep to review
- [#260 Fix saving of settings.ini](https://github.com/sofa-framework/SofaGLFW/pull/260)
Each time runSofa is launched, a folder imgui is created in the current dir which shouldn't be the case, it should use the config path. This PR fixes it.  
→ ready
- [#259 First context menu in the scene graph](https://github.com/sofa-framework/SofaGLFW/pull/259)
We could already add 'find in doc' of 'find in files' menu. 
→ ready
- [#258 introduce SOFA clang-format file](https://github.com/sofa-framework/SofaGLFW/pull/258)
Such clang format files do not apply on all repositories, but only SOFA. We should possibly add them on all repositories
→ ready
- [#257 Improve UX of tables of Vec](https://github.com/sofa-framework/SofaGLFW/pull/257)
Maybe change the magic number 8.5 and make it dynamic. Then ready
→ keep to review, then ready


#### REGRESSION PR review
- [#88 [scripts] Add option to display reference state along the simulation to visually compare them](https://github.com/sofa-framework/Regression/pull/88)
Based on [#69](https://github.com/sofa-framework/Regression/pull/69), allows to visualize the references for debug. 
→ keep to review
- [#69 New regression in python](https://github.com/sofa-framework/Regression/pull/69)
Put back the python version of regression test on the table. We need to switch from the executable to this version. Let's merge this along the existing regression code to test it. 
→ ready

#### COSSERAT PR review
- [#160 [forcefield] BeamHookeLawForceField: implements buildStiffnessMatrix](https://github.com/SofaDefrost/Cosserat/pull/160)
→ keep to review
- [#159 Rewrite the force transfer of applyJT functions in the DiscreteCosserat mapping](https://github.com/SofaDefrost/Cosserat/pull/159)
→ wip

### PR merged within the week
#### SOFA PR merged
- [#5814 [Type] Add optional support for mimalloc](https://github.com/sofa-framework/sofa/pull/5814)
- [#5860 [Core] DrawMesh: Fix assertion](https://github.com/sofa-framework/sofa/pull/5860)
- [#5825 [all] add namespace to all BaseObject relying on using declarations](https://github.com/sofa-framework/sofa/pull/5825)
- [#5855 [GUI] Invalidate static dangling pointer](https://github.com/sofa-framework/sofa/pull/5855)

#### SOFAPYTHON3 PR merged
- [#563 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaPython3/pull/563)

#### BEAMADAPTER PR merged
- [#210 Update regression test download URL in CI workflow](https://github.com/sofa-framework/BeamAdapter/pull/210)

#### DOC PR merged
- [#215 Minimal description of the SpringForceField component](https://github.com/sofa-framework/doc/pull/215)

#### SOFTROBOTS.INVERSE PR merged
- [#76 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/SoftRobots.Inverse/pull/76)


---

# 08/01/2026

### News
:tada: Happy new year 2026!

The SOFA core developers wish you a healthy and successful year :two: :zero: :two: :six: :sparkles: 

- Discover [all SOFA events for 2026](https://www.sofa-framework.org/sofa-events/agenda-2026/)
- [Awards 2026 competition](https://www.sofa-framework.org/sofa-events/sofa-week-2026/awards/) will be open thorough the year!
- Change of visio link (no more Webex)


### Technical discussions
- Release update
    - work on plugins
        - OOT compilation of plugins is tested (most PR are even merged)
        - SofaPython3 fails on MacOS for stub-generation
        - SoftRobots.Inverse fails for Conda CI : nightly due to tight-inclusion
    - ffmeg dependency must be distributed for Windows and fixed on other os
- Update on the project [Template Method design pattern](https://github.com/orgs/sofa-framework/projects/18/views/1)
    - many PRs opened
    - test of all PRs will be merged for test in one branch
    - remaining task : BaseObject
- Parallelism in Elasticity plugin
    - The code uses a std::for_each using a ExecutionPolicy
    - Provides a generic implementation for both parallel and sequential policies
    - std policies are really faster than our task scheduler
    - compiler support is still an issue : MacOS does not support the feature at all so far (installing tbb and possibly forcing the sequential execution on MacOS could be done)
    - comparison with TaskFlow would help to benchmark to evaluate if it makes sense to replace the TaskScheduler with TaskFlow
- Viser visualization: [viser.studio](https://viser.studio/main)
- OSQP has been reimplemented in ProxSuite
    - [ProxSuite](https://github.com/Simple-Robotics/proxsuite) reimplements it for comparison and benchmark purposes (dense system mostly)
    - [mim_solvers](https://github.com/machines-in-motion/mim_solvers)
- [#5841 [Collision] Introduce multi-staged collision pipeline](https://github.com/sofa-framework/sofa/pull/5841)
    - Presented at the STC
    - Allow to have different collision pipelines in a scene
    - Issue : all links are explicit, and linking possibly on a not-yet created object
    - Should implement an inheritance between multi and CollisionPipeline which is a special case of multi that have only one SubCollisionPipeline
    - Might be good to rename Multi into Composite
    - Remove the sorting of pipeline regarding the alarm distance
    - Problem of thread safetiness on response creation inside of the Barycentric mappers
- [#5814 [Type] Add optional support for mimalloc](https://github.com/sofa-framework/sofa/pull/5814)
    - so far the option is added, but OFF by default
    - if distributed through Pixi, the VM (Ubuntu + MacOS) could activate it later


### PR review
#### SOFA PR review
- [#5851 [Helper::Utils] Add method to be able to manually set SOFAPathPrefix to override getExecutablePath if SOFA_ROOT is not set](https://github.com/sofa-framework/sofa/pull/5851)
Needed to specify the location of `sites-packages` depending on `SOFA_ROOT` 
→ ready

#### SOFAPYTHON3 PR review
- [#557 Example of a ForceField implemented with JAX](https://github.com/sofa-framework/SofaPython3/pull/557)
Need local discussion with Leo
→ keep to review


#### BEAMADAPTER PR review
- [#210 Update regression test download URL in CI workflow](https://github.com/sofa-framework/BeamAdapter/pull/210)
→ ready

#### DOC PR review
- [#215 Minimal description of the SpringForceField component](https://github.com/sofa-framework/doc/pull/215)
Suggestion done
→ keep to review
- [#207 For Linux distribution since Ubuntu 21.04 a warning is displayed during installation](https://github.com/sofa-framework/doc/pull/207)
The issue should now be fixed, let's give a try on v25.12 release (upcoming!)
→ postponed

#### SOFAGLFW PR review
- [#256 Hide non-public interface](https://github.com/sofa-framework/SofaGLFW/pull/256)
Significant refactoring to hide non-public interfaces, which is required for conda. The question of having private and public header on the project and or on the plugins only has been discussed, no agreement has been reached. Symbol export should be investigated.
→ ready
- [#255 Allow user to close the Selection window](https://github.com/sofa-framework/SofaGLFW/pull/255)
Paul is tested then ready
→ keep to review

#### COSSERAT PR review
- [#160 [forcefield] BeamHookeLawForceField: implements buildStiffnessMatrix](https://github.com/SofaDefrost/Cosserat/pull/160)
Implementation looks fine and generic. It should maybe be tested instantiated in Vec6.
This PR made us notice that the entire class needs some cleaning for Vec6.
→ keep to review
- [#159 Rewrite the force transfer of applyJT functions in the DiscreteCosserat mapping](https://github.com/SofaDefrost/Cosserat/pull/159)
→ keep to review



### PR merged within the week
#### SOFA PR merged
- [#5853 [Helper] Add default constructor for iota_iterator](https://github.com/sofa-framework/sofa/pull/5853)
- [#5839 [SceneChecking] Collision: new checker on the presence of a pipeline and models](https://github.com/sofa-framework/sofa/pull/5839)
- [#5824 [Core] Introduction of TopologyAccessor](https://github.com/sofa-framework/sofa/pull/5824)
- [#5844 [Container.Grid] SparseGridTopology: Fix dangling reference ](https://github.com/sofa-framework/sofa/pull/5844)
- [#5847 [SolidMechanics.Spring] Cleaning in SpringForceField](https://github.com/sofa-framework/sofa/pull/5847)
- [#5842 [AnimationLoop] Deprecated ConstraintAnimationLoop](https://github.com/sofa-framework/sofa/pull/5842)
- [#5782 [Visual] Introduce generic visualization of mesh](https://github.com/sofa-framework/sofa/pull/5782)
- [#5843 [Lagrangian.Solver] Replace raw pointers by unique_ptr for GenericConstraintProblem](https://github.com/sofa-framework/sofa/pull/5843)
- [#5846 [applications] Change remote version for fetched plugins](https://github.com/sofa-framework/sofa/pull/5846)

#### SOFAPYTHON3 PR merged
- [#564 [Environment] Remove import of scipy.misc (deprecated)](https://github.com/sofa-framework/SofaPython3/pull/564)

#### BEAMADAPTER PR merged
- [#209 [CI] Update workflow to match branch name](https://github.com/sofa-framework/BeamAdapter/pull/209)

#### DOC PR merged
- [#214 replace &space; and &plus; by its corresponding character](https://github.com/sofa-framework/doc/pull/214)
- [#216 Update SOFA version for compilation instructions](https://github.com/sofa-framework/doc/pull/216)
- [#213 Revert "temporarily filter Sofa.Component.Constraint.Lagrangian.Solver from Sofa.Component"](https://github.com/sofa-framework/doc/pull/213)
- [#212 add plugin SofaViscoElastic](https://github.com/sofa-framework/doc/pull/212)
- [#211 Add help message for generate_doc.py](https://github.com/sofa-framework/doc/pull/211)

#### SOFAGLFW PR merged
- [#254 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaGLFW/pull/254)

#### SOFA.QT PR merged
- [#27 [CI] Update workflow to match branch name](https://github.com/sofa-framework/Sofa.Qt/pull/27)

#### SOFAMJEDFEM PR merged
- [#10 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaMJEDFEM/pull/10)

#### CGALPLUGIN PR merged
- [#41 [CI] Update workflow to match branch name](https://github.com/sofa-framework/CGALPlugin/pull/41)

#### REGISTRATION PR merged
- [#30 [CI] Update workflow to match branch name](https://github.com/sofa-framework/Registration/pull/30)

#### PLUGINEXAMPLE PR merged
- [#21 [CI] Update workflow to match branch name](https://github.com/sofa-framework/PluginExample/pull/21)

#### SOFASPHFLUID PR merged
- [#19 [CI] Update workflow to match branch name](https://github.com/sofa-framework/SofaSphFluid/pull/19)

#### CSPARSESOLVERS PR merged
- [#7 [CI] Update workflow to match branch name](https://github.com/sofa-framework/CSparseSolvers/pull/7)

#### SOFA.METIS PR merged
- [#17 [CI] Update workflow to match branch name](https://github.com/sofa-framework/Sofa.Metis/pull/17)

#### COSSERAT PR merged
- [#163 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/Cosserat/pull/163)

#### SOFTROBOTS PR merged
- [#343 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/SoftRobots/pull/343)

#### MODELORDERREDUCTION PR merged
- [#173 [CI] Update workflow to match branch name](https://github.com/SofaDefrost/ModelOrderReduction/pull/173)
