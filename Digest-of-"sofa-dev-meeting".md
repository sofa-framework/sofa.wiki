# 06/07/2022
## News

- [Summer school "Deformation in robotics"](https://defrobotics2022.sciencesconf.org/) was a success with more than [40 participants](https://twitter.com/Defrost_Lille/status/1543891977439166468%20) presenting their work in soft-robotics!
- Next week
  - [SOFA at EMBC 2022](https://www.sofa-framework.org/about/news/workshop-accepted-at-embc-2022/) in Glasgow July 11th
  - SOFA v22.06 should be released


## Technical discussions

- Issue of rendering in QtViewer brought on GitHub [discussions #3100](https://github.com/sofa-framework/sofa/discussions/3100%20), branch being tested and seems to work

##SOFA PR review

- [#3101 [GUI.Qt] Redirect Qt messages to the SOFA output stream](https://github.com/sofa-framework/sofa/pull/3101)
Ready but not 7 day old
→ keep to review
-[#3093 [SofaLinearSolver] Parallelize the assembly of compliance matrix](https://github.com/sofa-framework/sofa/pull/3093)
Cleaning of the code, solve the threadsafetyness of getValue() and work on SparseLDLSolver. Temporary vector used in a loop also not  threadsafe.
→ wip
- [#3090 [All] Lifecycle update before v22.06](https://github.com/sofa-framework/sofa/pull/3090)
66 regressions failing on Ubuntu, rebuild ongoing
→ keep to review
- [#3084 [IO.Mesh] Fix binary loading in case of degenerated triangles](https://github.com/sofa-framework/sofa/pull/3084)
Ready but on last change needed on #2999
→ ready
- [#3080 [Core] Dynamic control of the computation of the bounding box](https://github.com/sofa-framework/sofa/pull/3080)
Doc must be updated
→ ready
- [#3077 [SofaCUDA] Fix CMake to compile plugin without legacy headers option](https://github.com/sofa-framework/sofa/pull/3077)
The CUDA version of BoxStiffSpringForceField will be removed and add warning when trying to instantiate removed component
→ wip
- [#3063 [metis] Upgrade metis and GKlib](https://github.com/sofa-framework/sofa/pull/3063)
Ready but we keep it to review on purpose to postpone its merge after stable release v22.06
→ keep to review
- [#3059 [Sofa.Core] Linear time getRoot() method in BaseNode and Node](https://github.com/sofa-framework/sofa/pull/3059)
Ready only one pointer could be set as unique instead
→ keep temporarily to review
- [#3055 [Constraint.Lagrangian.Correction] Searching for Direct Linear Solver](https://github.com/sofa-framework/sofa/pull/3055)
→ keep to review
- [#3026 [runSofa] Add a button and a mechanism to activate the scenegraph updates](https://github.com/sofa-framework/sofa/pull/3026)
→ ready


## SofaPython3 PR review

- [#268 Compilation without Compatibility Layer from SOFA](https://github.com/sofa-framework/SofaPython3/pull/268)
Seems perfect! (poked guparan)
→ ready
- [#265 [SofaPython3] Add a LinkPath object in both the binding and plugin](https://github.com/sofa-framework/SofaPython3/pull/265)
PR has some conflicts, issue created [#282](https://github.com/sofa-framework/SofaPython3/issues/282)
→ back to wip

## BeamAdapter PR

- Issue of rendering in QtViewer brought on GitHub [discussions #3100](https://github.com/sofa-framework/sofa/discussions/3100%20), branch being tested and seems to work


## PR merged within the week

- [#3098 [Sofa.GL] Fix cmake config file for out-of-tree when trying to find glew on Windows](https://github.com/sofa-framework/sofa/pull/3098)
- [#3095 Fixed draw method of ArticulatedSystemMapping](https://github.com/sofa-framework/sofa/pull/3095)
- [#3091 [SofaPhysicsAPI] Clean CMake file and compile without compat](https://github.com/sofa-framework/sofa/pull/3091)
- [#3087 [SofaCUDA] Fail gracefully if no cuda device found](https://github.com/sofa-framework/sofa/pull/3087)
- [#3083 [Collision.Response.Mapper] Missing override keyword](https://github.com/sofa-framework/sofa/pull/3083)
- [#3081 [SofaCUDA] fix HexahedronFEMForceField double compilation](https://github.com/sofa-framework/sofa/pull/3081)
- [#3072 [GKlib] Portable random number generation](https://github.com/sofa-framework/sofa/pull/3072)
- [#3070 [Sofa.GL] Fix draw function from *SetGeometryAlgorithms](https://github.com/sofa-framework/sofa/pull/3070)
- [#3067 [SensableEmulation][CMake] Clean Boost dep](https://github.com/sofa-framework/sofa/pull/3067)
- [#3050 [LinearSolver.Direct] Unit tests around SparseLDLSolver](https://github.com/sofa-framework/sofa/pull/3050)
- [#3037 [SolidMechanics] TopologySubsetIndices for RestShapeSpringsForceField](https://github.com/sofa-framework/sofa/pull/3037)