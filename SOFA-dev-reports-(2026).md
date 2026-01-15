Join us every Thursday **9:30 am CET** online: [www.sofa-framework.org/sofa-dev-meeting](https://www.sofa-framework.org/sofa-dev-meeting)

----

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
