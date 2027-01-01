# MAESTRO COREDEVS MEETING - Notes



## 2026-12-14

### News

 - [name=John Doe] ...

### Technical discussions

 - [name=Joris] Mergify & bot
     - Policy requests that PR have to be rebased
     - PoC made by Jeanne but new rules when PR is created by a bot (has to be a real user)
     - We have to have a real-user account, although not belonging to anyone ([hrp2-14](https://github.com/hrp2-14))
     - Log it throught the Mergify dashboard
     - Make sure it announces itself as a robot and who manages it
     - Guilhem will work on it




#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2995 Make PINOCCHIO_MODEL_DIR a cache variable so unit tests can run on a cross-compilation target](https://github.com/stack-of-tasks/pinocchio/issues/2995) by @muhsin9999
       - Cross build using Pinocchio raising an issue. Triggering the tests `PINOCCHIO_MODEL_DIR` seems to be hard-coded. Suggestion: cashed variable
       - Should be checked if there is no other way to set this variable, but sounds fair
   - [#2994 [Bug]: Broadphase collision callback drops the GJK warm start (`cached_gjk_guess` written to a temporary copy)](https://github.com/stack-of-tasks/pinocchio/issues/2994) by @Mathieu-Geisert
       - See associated PR


### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 367 days ago, updated 33 days ago, no status
   - Nothing new
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 265 days ago, updated 5 days ago, no status
   - Author did not reply
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 214 days ago, updated 11 days ago, no status
   - Nothing new (lack of time)
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 144 days ago, updated 58 days ago, no status
   - Contributor not replying
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 110 days ago, updated 27 days ago, no status
   - Contributor not replying (not taking over)
- [#925 Benchmark refactoring](https://github.com/coal-library/coal/pull/925) by @jorisv
   - Created 31 days ago, updated 11 days ago, no status
   - Awaiting JRLv2
- [#931 Update pixi lockfile](https://github.com/coal-library/coal/pull/931) by @update-pixi-lockfile[bot]
   - Created 12 days ago, updated 6 days ago, no status
   - Wait mergify setup


#### STACK-OF-TASKS/EIGENPY


- [#678 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/678) by @update-pixi-lockfile[bot]
   - Created 12 days ago, updated 12 days ago, no status
   - Wait mergify setup
- [#679 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/stack-of-tasks/eigenpy/pull/679) by @dependabot[bot]
   - Created 12 days ago, updated 11 days ago, no status
   - Wait mergify setup
- [#680 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/stack-of-tasks/eigenpy/pull/680) by @dependabot[bot]
   - Created 12 days ago, updated 11 days ago, no status
   - Wait mergify setup
- [#681 Add Mergify merge queue config](https://github.com/stack-of-tasks/eigenpy/pull/681) by @j-matheron
   - Created 10 days ago, updated 10 days ago, no status
   - Wait mergify setup
   - To be merged by Jeanne
- [#682 Remove find_package version constraint](https://github.com/stack-of-tasks/eigenpy/pull/682) by @jorisv
   - Created 9 days ago, updated 9 days ago, no status
   - Blocked for a JRL-v2 patch
   - PR open to handle minimum version pending

#### STACK-OF-TASKS/PINOCCHIO


- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 817 days ago, updated 467 days ago, status to review
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 209 days ago, updated 15 days ago, no status
   - Review applied, Joris will take a look when available
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 157 days ago, updated 75 days ago, no status
   - Standby waiting for nanoeigenpy and coal
- [#2985 feat: mimicable spline joint](https://github.com/stack-of-tasks/pinocchio/pull/2985) by @Ipuch
   - Created 16 days ago, updated 2 days ago, no status
   - Review done, after discussion, final review to be applied
- [#2988 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2988) by @update-pixi-lockfile[bot]
   - Created 13 days ago, updated 5 days ago, no status
   - Wait mergify setup
- [#2998 fix(nix): share Boost.Serialization in full builds](https://github.com/stack-of-tasks/pinocchio/pull/2998) by @benjiiDELPECH
   - Created 3 days ago, updated 2 days ago, no status
   - Test on MacOS failing when de-activating default nix package configuration (Python bindings built subsequently), leading to duplicated boost files
   - This PR will be closed since the problem has to be fixed in nix-package
   - Process for contributors: firstly open discussions, being assigned on it (flag ready) the open a PR
- [#2999 Keep the GJK warm start in the broadphase collision callback](https://github.com/stack-of-tasks/pinocchio/pull/2999) by @Mathieu-Geisert
   - Created 2 days ago, updated 2 days ago, no status
   - User opened 4 issues
   - Should improve performances with this default warm start
- [#3000 Robustify Lie Group series and closed form](https://github.com/stack-of-tasks/pinocchio/pull/3000) by @ymontmarin
   - Created 2 days ago, updated 20 hours ago, no status
   - Based on the auto-diff in Lie group project by Yann
   - Find the proper cut for Taylor expansion, fix closed form evaluation, log SO3 rewritten
   - This was required to be used along with CASADI, plus some performance gains
   - Also solves two issues in Pinocchio
   - Added unit test (AI-generated)
   - Jeanne and Joris will review it
- [#3001 mjcf: add collision pairs from contype/conaffinity](https://github.com/stack-of-tasks/pinocchio/pull/3001) by @karimlaiti
   - Created 1 days ago, updated 1 days ago, no status
   - This PR is linked to a ready issue
   - To be reviewed
- [#3002 Make PINOCCHIO_MODEL_DIR a CMake CACHE PATH variable](https://github.com/stack-of-tasks/pinocchio/pull/3002) by @muhsin9999
   - Created 20 hours ago, updated 20 hours ago, no status
   - Ready, see discussion above


#### SIMPLE-ROBOTICS/PROXSUITE


- [#507 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/Simple-Robotics/proxsuite/pull/507) by @dependabot[bot]
   - Created 12 days ago, updated 5 days ago, no status
   - Wait mergify setup
- [#510  Remove find_package version constraint](https://github.com/Simple-Robotics/proxsuite/pull/510) by @jorisv
   - Created 9 days ago, updated 9 days ago, no status
   - JRL-cmake-module PR to be merged first (then a release possibly required)
- [#514 Fix dense PrimalLDLT elimination and dual back-substitution](https://github.com/Simple-Robotics/proxsuite/pull/514) by @TANG617
   - Created 5 days ago, updated 5 days ago, no status
   - Bug identified by an external user
   - A review led to the identification of other weaknesses, but this will be addressed in a later PR
- [#515 Fix dense primal-infeasibility lower-bound signs](https://github.com/Simple-Robotics/proxsuite/pull/515) by @TANG617
   - Created 5 days ago, updated 5 days ago, no status
   - A similar change could be applied in another code location
   - Once this is done, it would be ready


#### SIMPLE-ROBOTICS/NANOEIGENPY


- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 342 days ago, updated 8 days ago, no status
   - Guilhem is on it
- [#74 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/Simple-Robotics/nanoeigenpy/pull/74) by @dependabot[bot]
   - Created 13 days ago, updated 10 days ago, no status
   - Wait mergify setup
- [#76 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/76) by @update-pixi-lockfile[bot]
   - Created 12 days ago, updated 10 days ago, no status
   - Wait mergify setup


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#919 Add DistanceRequest::distance_upper_bound for mesh-shape distance](https://github.com/coal-library/coal/pull/919) by @jf---
   - Created 32 days ago, merged 6 days ago
   - Exit before distance evaluation when BVH are too far from another

#### STACK-OF-TASKS/PINOCCHIO


- [#2993 build(deps): bump cachix/cachix-action from 17 to 18](https://github.com/stack-of-tasks/pinocchio/pull/2993) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago
- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 80 days ago, merged 5 days ago
- [#2996 Compute LOCAL ABA joint accelerations without relying on cached world placements](https://github.com/stack-of-tasks/pinocchio/pull/2996) by @tandede
   - Created 3 days ago, merged 3 days ago
   - PR further to issue raised by @Mathieu-Geisert
   - OMI could be used even if not properly initialized
   - Work on documenting, reviewing ABA by Jeanne and Joris (incoming PRs)
- [#2997 Fix compilation with a joint collection without mimic joint](https://github.com/stack-of-tasks/pinocchio/pull/2997) by @j-matheron
   - Created 3 days ago, merged 2 days ago
   - PR further to issue raised by @Mathieu-Geisert
   - Custom joint collection without mimic joint: compilation failed due to boostvariant


#### SIMPLE-ROBOTICS/PROXSUITE


- [#512 Use specific rule for dependabot with update_bot_account option](https://github.com/Simple-Robotics/proxsuite/pull/512) by @j-matheron
   - Created 6 days ago, merged 6 days ago
- [#513 Add in place cheks to be compliant to devel branch protection](https://github.com/Simple-Robotics/proxsuite/pull/513) by @j-matheron
   - Created 6 days ago, merged 6 days ago
- [#508 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/Simple-Robotics/proxsuite/pull/508) by @dependabot[bot]
   - Created 12 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#56 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/56) by @update-pixi-lockfile[bot]
   - Created 12 days ago, merged 6 days ago

## 2026-12-07


### News

 - [name=Joris] Discussion following the visit of Grenoble SED / engineer on Siconos project. Simulation on GPU, GJK optimisation, ....
 - [name=Guilhem] HPP conda/pip/ros. Yann was maintaining the packaging for conda. Not needed anymore. Removed CORBA, Qt dependencies. HPP 10 expected in december. Yann and Joris to discuss offline with Guilhem later.

### Technical discussions

 - [name=Guilhem]: actions lock https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles
     - Guilhem to do one POC, Jeanne and Joris will look and add this to their repos.
 - [name=Joris]: CMake et MinVersion
     - Better to add to jrl-cmalke-modules, Joris to do
     - ubsan (undefined behavior sanitizer) plugin to detect such behavior. Joris to investigate.

#### stack-of-tasks/pinocchio

 - Items to discuss:

   - [#2992 Generated ABA and CRBA (CppADCodeGen) are 20–35% faster with `Convention::LOCAL`](https://github.com/stack-of-tasks/pinocchio/issues/2992) by @Mathieu-Geisert
       - Joris will take a look at this
   - [#2991 [Bug]: Custom JointCollection without a mimic joint no longer compiles (boost::get< JointModelMimicTpl> static assertion)](https://github.com/stack-of-tasks/pinocchio/issues/2991) by @Mathieu-Geisert
       - default collection was not testing this configuration. Joris to reproduce and check
   - [#2990 [Bug]: aba() with Convention::LOCAL computes data.a from a stale data.oMi](https://github.com/stack-of-tasks/pinocchio/issues/2990) by @Mathieu-Geisert
       - Old bug since Pinocchio 2. Fix to do. Compute OMi in LOCAL
   - [#2987 removeGeometryObject leaves collisionPairMapping stale](https://github.com/stack-of-tasks/pinocchio/issues/2987) by @MaximilienNaveau
       - Solved in devel. Either wait for the next release (hopefully Christmas) or use the temp fix for now. Answer to Max

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#511 [Bug]: PrimalLDLT linear solve does not satisfy the full KKT system](https://github.com/Simple-Robotics/proxsuite/issues/511) by @TANG617
       - PrimalLDLT (Schur complement) seems to include a bug raised by the author


### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 360 days ago, updated 26 days ago, no status

- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 258 days ago, updated 4 days ago, no status
   - Ask to finish the work on our side, no answear

- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 207 days ago, updated 4 days ago, no status
   - Attributed to jorisv

- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 137 days ago, updated 51 days ago, no status
   - Reviewed, no news

- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 103 days ago, updated 20 days ago, no status
   - Reviewed, no news

- [#919 Add DistanceRequest::distance_upper_bound for mesh-shape distance](https://github.com/coal-library/coal/pull/919) by @jf---
   - Created 25 days ago, updated 1 days ago, no status
   - Accepted, waiting for merge (issue with Github CI stopped randomly)

- [#925 Benchmark refactoring](https://github.com/coal-library/coal/pull/925) by @jorisv
   - Created 24 days ago, updated 4 days ago, no status
   - Waiting for jrl-cmake-modules v2

- [#931 Update pixi lockfile](https://github.com/coal-library/coal/pull/931) by @update-pixi-lockfile[bot]
   - Created 5 days ago, updated 4 days ago, no status
   - merged after #919

#### STACK-OF-TASKS/EIGENPY

- [#678 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/678) by @update-pixi-lockfile[bot]
   - Created 5 days ago, updated 5 days ago, no status

- [#679 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/stack-of-tasks/eigenpy/pull/679) by @dependabot[bot]
   - Created 5 days ago, updated 4 days ago, no status

- [#680 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/stack-of-tasks/eigenpy/pull/680) by @dependabot[bot]
   - Created 5 days ago, updated 4 days ago, no status

- [#681 Add Mergify merge queue config](https://github.com/stack-of-tasks/eigenpy/pull/681) by @j-matheron
   - Created 3 days ago, updated 3 days ago, no status
   - Issue wth rules rebase/uptodate - problems with configuration - seems overkill (merge queue) ?
   - Our need is auto rebase only
   - On SOFA side, noticed also lots of issues with GH CI. Testing other alternatives (authentication).

- [#682 Remove find_package version constraint](https://github.com/stack-of-tasks/eigenpy/pull/682) by @jorisv
   - Created 2 days ago, updated 2 days ago, no status
   - Waiting for MinVersion in jrl v2 before

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 810 days ago, updated 460 days ago, status to review

- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 202 days ago, updated 8 days ago, no status
   - Review applied. Joris to check later this month

- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 150 days ago, updated 68 days ago, no status
   - Waiting Coal merge before

- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 73 days ago, updated 1 days ago, no status
   - OK by Yann. Can be merged

- [#2985 feat: mimicable spline joint](https://github.com/stack-of-tasks/pinocchio/pull/2985) by @Ipuch
   - Created 9 days ago, updated 3 days ago, no status
   - Need to apply the review first

- [#2988 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2988) by @update-pixi-lockfile[bot]
   - Created 6 days ago, updated 5 days ago, no status
   - Can be merged

- [#2993 build(deps): bump cachix/cachix-action from 17 to 18](https://github.com/stack-of-tasks/pinocchio/pull/2993) by @dependabot[bot]
   - Created 6 hours ago, updated 6 hours ago, no status
   - CI ROS not reliable, Crash randomly (several weeks)
   - Restarted, can be merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#507 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/Simple-Robotics/proxsuite/pull/507) by @dependabot[bot]
   - Created 5 days ago, updated 3 days ago, no status
   - Paused for mergify

- [#508 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/Simple-Robotics/proxsuite/pull/508) by @dependabot[bot]
   - Created 5 days ago, updated 3 days ago, no status
   - Paused for mergify

- [#510  Remove find_package version constraint](https://github.com/Simple-Robotics/proxsuite/pull/510) by @jorisv
   - Created 2 days ago, updated 2 days ago, no status
   - waiting for MinVersion to be merged

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 335 days ago, updated 1 days ago, no status
   - Joris to apply the review ?
   - Remove version in find_nanobind (ABI, hard to debug)

- [#74 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/Simple-Robotics/nanoeigenpy/pull/74) by @dependabot[bot]
   - Created 6 days ago, updated 3 days ago, no status
   - Paused for mergify

- [#76 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/76) by @update-pixi-lockfile[bot]
   - Created 5 days ago, updated 3 days ago, no status
   - Paused for mergify

#### SIMPLE-ROBOTICS/LOIK

- [#56 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/56) by @update-pixi-lockfile[bot]
   - Created 5 days ago, updated 5 days ago, no status
   - Minor

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#920 Add per-thread leaf and box test counters for mesh-shape traversal](https://github.com/coal-library/coal/pull/920) by @jf---
   - Created 25 days ago, merged 6 days ago

- [#930 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/coal-library/coal/pull/930) by @dependabot[bot]
   - Created 5 days ago, merged 4 days ago

- [#929 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/coal-library/coal/pull/929) by @dependabot[bot]
   - Created 5 days ago, merged 4 days ago

- [#921 Add an optional bounding-volume test on leaf pairs](https://github.com/coal-library/coal/pull/921) by @jf---
   - Created 25 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2986 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/stack-of-tasks/pinocchio/pull/2986) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago

- [#2989 Fix link to Kamino simulator in README](https://github.com/stack-of-tasks/pinocchio/pull/2989) by @Ipuch
   - Created 3 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#425 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/425) by @update-pixi-lockfile[bot]
   - Created 5 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#509 Give each CI job a unique name and add Mergify config](https://github.com/Simple-Robotics/proxsuite/pull/509) by @j-matheron
   - Created 3 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#75 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/Simple-Robotics/nanoeigenpy/pull/75) by @dependabot[bot]
   - Created 6 days ago, merged 5 days ago

- [#77 Add Mergify merge queue config](https://github.com/Simple-Robotics/nanoeigenpy/pull/77) by @j-matheron
   - Created 3 days ago, merged 3 days ago


## 2026-11-30

### News

 - [name=Guilhem] : :mega: OPEN :tada: :champagne: 
 - [name=Joris] : Release de Proxsuite 0.8.4 :sweat_smile: 

### Technical discussions

 - [name=Guilhem] : je ne serai pas là, mais il faudra qu’on reparle un jour de comment on défini les contraintes sur les versions des dépendances en CMake. Utiliser l’argument de `find_package()` nous a plusieurs fois posé problème, eg. https://github.com/coal-library/coal/issues/928. Ça vient du fait que c’est l’export cmake qui est censé déclarer une politique de compatibilité, mais que personne ne le fait et que la version par défaut est trop conservatrice, et donc on a souvent des trucs qui explosent lors de montées en version majeure sans raisons valables. Une solution simple serait de faire un `find_package()` sans l’argument, et de rajouter des assert après si on en a besoin.
     - agree with that. this should be managed by the package manager to be consistent.
     - do this with jrl-v2

#### coal-library/coal

 - Items to discuss:

   - [#928 octomap v2 support](https://github.com/coal-library/coal/issues/928) by @nim65s
#### stack-of-tasks/pinocchio

 - Items to discuss:

   - [#2983 Numerical instability in Jexp6 and Jlog6 for small rotation angles](https://github.com/stack-of-tasks/pinocchio/issues/2983) by @sohailshk
       - Taylor expansion
       - Ongoing work by Yann, PR to do
       - Interest on SOFA side

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 353 days ago, updated 19 days ago, no status
   - Right after nanoeigenpy
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 251 days ago, updated 23 days ago, no status
   - Later
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 200 days ago, updated 24 days ago, no status
   - Joris to do later (backlog)
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 130 days ago, updated 44 days ago, no status
   - No feedback from the contributor
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 96 days ago, updated 13 days ago, no status
   - Contributor pinged. Waiting for feedback.
- [#919 Add DistanceRequest::distance_upper_bound for mesh-shape distance](https://github.com/coal-library/coal/pull/919) by @jf---
   - Created 18 days ago, updated 2 days ago, no status
   - Joris to check the answers
- [#920 Add per-thread leaf and box test counters for mesh-shape traversal](https://github.com/coal-library/coal/pull/920) by @jf---
   - Created 18 days ago, updated 2 days ago, no status
   - Accepted, stats in Coal per thread. FALSE by default.
   - Issue with CI (github image?)
   - Joris to fix and merge
- [#921 Add an optional bounding-volume test on leaf pairs](https://github.com/coal-library/coal/pull/921) by @jf---
   - Created 18 days ago, updated 2 days ago, no status
   - Improvment from book (leaf, bounding volumes). Deactivated by default (old PR). 
   - Added back, can be enabled/disabled.
   - Joris to check, CI, merge.
- [#925 Benchmark refactoring](https://github.com/coal-library/coal/pull/925) by @jorisv
   - Created 17 days ago, updated 10 days ago, no status
   - Based on jrl-v2. Wait for tits integration (few weeks)


#### STACK-OF-TASKS/PINOCCHIO


- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 803 days ago, updated 453 days ago, status to review
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 195 days ago, updated 1 days ago, no status
   - AI-generated response. Not within guidelines.
   -  Joris to check still. Merge if ok.
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 143 days ago, updated 61 days ago, no status
   - wait the merge of nano-eigenpy and coal
- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 66 days ago, updated 3 days ago, no status
   - Jeanne discussed with Pierre.
   - Yann need to check, maybe some issues. Need further investigation. Message to Pierre.
- [#2985 feat: mimicable spline joint](https://github.com/stack-of-tasks/pinocchio/pull/2985) by @Ipuch
   - Created 2 days ago, updated 1 days ago, no status
   - Small patch on mimic. 1DoF joint
   - Joris to check and discuss with PPuch.
- [#2986 build(deps): bump cachix/install-nix-action from 31 to 32](https://github.com/stack-of-tasks/pinocchio/pull/2986) by @dependabot[bot]
   - Created 5 hours ago, updated 5 hours ago, no status
   - to merge

#### SIMPLE-ROBOTICS/NANOEIGENPY


- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 328 days ago, updated 6 days ago, no status
   - Guilhem to review.

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#927 ci: Remove deprecated python version](https://github.com/coal-library/coal/pull/927) by @jorisv
   - Created 2 days ago, merged 2 days ago
   - Remove 3.8 and 3.9, still had CI error (Ubuntu only)
   - Merged early by error
   - Need to check/fix the CI error

#### STACK-OF-TASKS/EIGENPY


- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 353 days ago, merged 5 days ago
- [#677 Test dockgen workflow on PR](https://github.com/stack-of-tasks/eigenpy/pull/677) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Add the check also on PR, smae workflow on all projects

#### STACK-OF-TASKS/PINOCCHIO

- [#2981 Fix RobotWrapper.buildReducedRobot](https://github.com/stack-of-tasks/pinocchio/pull/2981) by @jorisv
   - Created 10 days ago, merged 6 days ago
   - Samll patch, merged
- [#2982 Add capsule geometry support to ViserVisualizer](https://github.com/stack-of-tasks/pinocchio/pull/2982) by @sea-bass
   - Created 6 days ago, merged 5 days ago
   - Capsule support in Viser. Similar to internal code.

- [#2984 mjcf: Fix weld constraint parsing](https://github.com/stack-of-tasks/pinocchio/pull/2984) by @j-matheron
   - Created 4 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/ALIGATOR


- [#422 autodiff: Initialize nu in finite_difference_impl](https://github.com/Simple-Robotics/aligator/pull/422) by @Takishima
   - Created 9 days ago, merged 6 days ago
   - Autodiff bug due to uninitialized variable
- [#424 CMake: compatibility with eigenpy 4](https://github.com/Simple-Robotics/aligator/pull/424) by @nim65s
   - Created 5 days ago, merged 5 days ago
   - Fix eigenpy 3 and 4 support - FindPython()
   - Added to migration guide

## 2026-11-23

### News

 - [name=Pierre-Guillaume] Premier STC MAESTRO vendredi dernier. 

### Technical discussions

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2980 RobotWrapper.buildReducedRobot fails when the robot has no visual/collision model](https://github.com/stack-of-tasks/pinocchio/issues/2980) by @sohailshk
       - Loaded models optionnals
   - computeGeneralizedGravityDerivatives give wrong values Universal, SphericalXYZ, Ellipsoid joints. #2967 https://github.com/stack-of-tasks/pinocchio/issues/2967

#### simple-robotics/aligator

 - Items to discuss:
   - [#423 [Bug]: uninitialised nu in FiniteDifferenceHelper](https://github.com/Simple-Robotics/aligator/issues/423) by @Takishima
       - side-effects in nix package when trying to use pinocchio without coal

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#505 [Bug]: Dense primal-infeasibility check uses the wrong sign for lower bounds](https://github.com/Simple-Robotics/proxsuite/issues/505) by @TANG617
       - Quick check by Lucas, infeasibility check bug due to sign error

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 346 days ago, updated 12 days ago, no status
   - Standby
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 244 days ago, updated 16 days ago, no status
   - No answer from contributor, Joris to take over when time allows
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 193 days ago, updated 17 days ago, no status
   - No update from Louis, Joris to take over when time allows
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 123 days ago, updated 37 days ago, no status
   - No answer from contributor, Joris to take over when time allows
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 89 days ago, updated 6 days ago, no status
   - Joris and Louis have checked, impact external lib, need more checks
- [#919 Add DistanceRequest::distance_upper_bound for mesh-shape distance](https://github.com/coal-library/coal/pull/919) by @jf---
   - Created 11 days ago, updated 10 days ago, no status
   - Pushing external changes in Coal
- [#920 Add per-thread leaf and box test counters for mesh-shape traversal](https://github.com/coal-library/coal/pull/920) by @jf---
   - Created 11 days ago, updated 10 days ago, no status
   - Adding timer for tracing - use Tracy instead
   - put aside due to STC, need more analysis to check if valid
- [#921 Add an optional bounding-volume test on leaf pairs](https://github.com/coal-library/coal/pull/921) by @jf---
   - Created 11 days ago, updated 10 days ago, no status
   - put aside due to STC, need more analysis to check if valid
- [#925 Benchmark refactoring](https://github.com/coal-library/coal/pull/925) by @jorisv
   - Created 10 days ago, updated 3 days ago, no status
   - Requires jrl-v2 first, not a priority

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 346 days ago, updated 2 days ago, no status
   - Complete the PR taday (v3.x du to Boost change) and then release of v4 later this week (v2)
   - Move to nanoeigenpy afterwards

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 796 days ago, updated 445 days ago, status to review
   - No change
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 187 days ago, updated 72 days ago, no status
   - No update, cannot work on the branch
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 136 days ago, updated 54 days ago, no status
   - Paused, waiting for coal and nanoeigenpy
- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 59 days ago, updated 2 days ago, no status
   - First review, positive, small refactoring required and unit test to check
   - Yann to check
- [#2981 Fix RobotWrapper.buildReducedRobot](https://github.com/stack-of-tasks/pinocchio/pull/2981) by @jorisv
   - Created 3 days ago, updated 2 days ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#422 autodiff: Initialize nu in finite_difference_impl](https://github.com/Simple-Robotics/aligator/pull/422) by @Takishima
   - Created 1 days ago, updated 1 days ago, no status
   - Joris to check

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 321 days ago, updated 18 days ago, no status
   - Guilhem to check
   - Check Python 3.15, python.cmake

### PR merged within the week

#### STACK-OF-TASKS/EIGENPY

- [#674 bump jrl cmake module to latest release](https://github.com/stack-of-tasks/eigenpy/pull/674) by @v4hn
   - Created 14 days ago, merged 6 days ago

- [#673 provide std::array:clear for container expose](https://github.com/stack-of-tasks/eigenpy/pull/673) by @v4hn
   - Created 14 days ago, merged 6 days ago

- [#675 Fix Boost.Python 1.92 issue with vector data_type that doesn't implement `operator==`](https://github.com/stack-of-tasks/eigenpy/pull/675) by @jorisv
   - Created 4 days ago, merged 3 days ago
   - Issue raised in Pinocchio, minimal change (not improving with newfeatures of 1.92 since Boost.Python will be dropped) 

- [#676 Remove pixi-build-cmake version constraint](https://github.com/stack-of-tasks/eigenpy/pull/676) by @jorisv
   - Created 3 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#499 Use paths-filter to skip CI for unrelated changes](https://github.com/Simple-Robotics/proxsuite/pull/499) by @j-matheron
   - Created 13 days ago, merged 6 days ago

- [#504 CMake: workaround ubuntu 22.04 cereal, fix #503](https://github.com/Simple-Robotics/proxsuite/pull/504) by @nim65s
   - Created 5 days ago, merged 2 days ago
   - Fix due to misplaced file location / cereal
   - Prepare a new release (waiting for other fixes by Lucas)
   - Bug in consummers - Not a priority to check beforehand

#### SIMPLE-ROBOTICS/LOIK

- [#54 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/54) by @update-pixi-lockfile[bot]
   - Created 21 days ago, merged 6 days ago

## 2026-11-16

### News

 - [name=Joris] Préparation Pre-STC
 - [name=Joris] Release de proxsuite v0.8.3 : ROS Release GO !

### Technical discussions

 - [name=Joris] Merge eigenpy et JRL-v2
     - CHOLMOD: Release majeur d'eigenpy avec activation du LANGUAGE C
         - side effect de cholmod qui demande OpenMP (qui a besoin de C et C++)
         - pas possible de corriger cela upstream (SOFA: plugin non obligatoire)
     - FindPython():
         - en JRL-v1, impossible de faire 2 fois, donc hack, corrigé en v2
         - Test fait par Guilhem
     - Nouvelle Majeur
     - Guide de portage : Joris

#### coal-library/coal

 - Items to discuss:
   - [#924 [Feature]: optional bounding-volume test on leaf pairs in the collision traversal](https://github.com/coal-library/coal/issues/924) by @jf---
   - [#923 [Feature]: per-thread leaf and box test counters for mesh-shape traversal](https://github.com/coal-library/coal/issues/923) by @jf---
       - profiling of production code check what's really needed
       - maybe use tracy instead => joris to point this to the contributor
   - [#922 [Feature]: DistanceRequest::distance_upper_bound for mesh-shape distance](https://github.com/coal-library/coal/issues/922) by @jf---

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2978 [Bug]: boost python 1.92 support](https://github.com/stack-of-tasks/pinocchio/issues/2978) by @nim65s
       - In eigenpy, == operator added/forbidden
       - Add in new release of eigenpy

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#502 ProxQP returns PROXQP_SOVLED for non KKT points](https://github.com/Simple-Robotics/proxsuite/issues/502) by @FranekStark
       - Lucas to check this week

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 339 days ago, updated 5 days ago, no status
   - Rebased
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 237 days ago, updated 9 days ago, no status
   - Joris to plan
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 186 days ago, updated 10 days ago, no status
   - No update from Louis
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 116 days ago, updated 30 days ago, no status
   - Joris has checked, minor fix to do, no update from contributor
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 82 days ago, updated 18 days ago, no status
   - Same as above
- [#919 Add DistanceRequest::distance_upper_bound for mesh-shape distance](https://github.com/coal-library/coal/pull/919) by @jf---
   - Created 4 days ago, updated 3 days ago, no status
   - PR -> Issue
- [#920 Add per-thread leaf and box test counters for mesh-shape traversal](https://github.com/coal-library/coal/pull/920) by @jf---
   - Created 4 days ago, updated 3 days ago, no status
   - PR -> Issue
- [#921 Add an optional bounding-volume test on leaf pairs](https://github.com/coal-library/coal/pull/921) by @jf---
   - Created 4 days ago, updated 3 days ago, no status
   - PR -> Issue
- [#925 Benchmark refactoring](https://github.com/coal-library/coal/pull/925) by @jorisv
   - Created 3 days ago, updated 2 days ago, no status
   - PR on top of JRL v2. No minimal diff (draft, not to merge)
   - Adding benchmark on distance, node traversal (different policies)
   - to merge after JRL-v2

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 339 days ago, updated 8 days ago, no status
   - work this week
- [#673 provide std::array:clear for container expose](https://github.com/stack-of-tasks/eigenpy/pull/673) by @v4hn
   - Created 7 days ago, updated 3 days ago, no status
   - Linked to Boost 1.92
   - Reviewed 2 weeks ago, Joris to finish the PR
- [#674 bump jrl cmake module to latest release](https://github.com/stack-of-tasks/eigenpy/pull/674) by @v4hn
   - Created 7 days ago, updated 7 days ago, no status
   - Update for JRL-v1 

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 789 days ago, updated 439 days ago, status to review

- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 181 days ago, updated 65 days ago, no status

- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 129 days ago, updated 47 days ago, no status

- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 52 days ago, updated 13 days ago, no status

- [#2979 Fix log6 returning NaN for near-identity rotations](https://github.com/stack-of-tasks/pinocchio/pull/2979) by @SIDDARTHAREDDY8
   - Created 3 days ago, updated 3 days ago, no status
   - AI PR on one issue "not ready", so not followingf the rules
   - Not applying any of the corrections discussed
   - To be rejected

#### SIMPLE-ROBOTICS/PROXSUITE

- [#499 Use paths-filter to skip CI for unrelated changes](https://github.com/Simple-Robotics/proxsuite/pull/499) by @j-matheron
   - Created 6 days ago, updated 2 days ago, no status
   - Using a whitelist for CI
   - CI workflow
       - using folders, who is able to do a force-merge

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 314 days ago, updated 11 days ago, no status

#### SIMPLE-ROBOTICS/LOIK

- [#54 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/54) by @update-pixi-lockfile[bot]
   - Created 14 days ago, updated 14 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#917 Update pixi lockfile](https://github.com/coal-library/coal/pull/917) by @update-pixi-lockfile[bot]
   - Created 14 days ago, merged 13 days ago
   - Maintenance
- [#916 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/coal-library/coal/pull/916) by @dependabot[bot]
   - Created 15 days ago, merged 12 days ago
   - Maintenance
- [#914 Reduce leafCollide() cost by eliminating virtual dispatch](https://github.com/coal-library/coal/pull/914) by @SeanCurtis-TRI
   - Created 24 days ago, merged 12 days ago
   - Broadphase improvement when no collision
- [#918 Fix CITATION.cff yaml formating](https://github.com/coal-library/coal/pull/918) by @jorisv
   - Created 11 days ago, merged 11 days ago
   - Not properly formatted
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 83 days ago, merged 11 days ago
   - 
- [#915 GJK never early-stops below the contact threshold (no placeholder contacts)](https://github.com/coal-library/coal/pull/915) by @quentinll
   - Created 16 days ago, merged 10 days ago

#### STACK-OF-TASKS/EIGENPY

- [#671 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/671) by @update-pixi-lockfile[bot]
   - Created 14 days ago, merged 13 days ago

- [#672 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/stack-of-tasks/eigenpy/pull/672) by @dependabot[bot]
   - Created 14 days ago, merged 13 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2972 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2972) by @update-pixi-lockfile[bot]
   - Created 15 days ago, merged 11 days ago

- [#2974 Fix CITATION.cff yaml formating](https://github.com/stack-of-tasks/pinocchio/pull/2974) by @jorisv
   - Created 11 days ago, merged 11 days ago

- [#2976 Forward model name, gravity and armature in appendModel](https://github.com/stack-of-tasks/pinocchio/pull/2976) by @jorisv
   - Created 10 days ago, merged 10 days ago

- [#2975 fix(spline-joint): check q from q index of the joint.](https://github.com/stack-of-tasks/pinocchio/pull/2975) by @Ipuch
   - Created 10 days ago, merged 9 days ago

- [#2977 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/stack-of-tasks/pinocchio/pull/2977) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago

- [#2961 Fix MJCF body-based connect anchor coordinates](https://github.com/stack-of-tasks/pinocchio/pull/2961) by @INo-xious
   - Created 48 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#420 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/420) by @update-pixi-lockfile[bot]
   - Created 14 days ago, merged 13 days ago

- [#421 Fix CITATION.cff yaml formating](https://github.com/Simple-Robotics/aligator/pull/421) by @jorisv
   - Created 11 days ago, merged 11 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#494 build(deps): bump actions/cache from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/494) by @dependabot[bot]
   - Created 14 days ago, merged 13 days ago

- [#495 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.11.2](https://github.com/Simple-Robotics/proxsuite/pull/495) by @dependabot[bot]
   - Created 14 days ago, merged 13 days ago

- [#496 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/496) by @dependabot[bot]
   - Created 14 days ago, merged 12 days ago

- [#497 Fix dual infeasibility detection with infinite bounds](https://github.com/Simple-Robotics/proxsuite/pull/497) by @Lucas-Haubert
   - Created 13 days ago, merged 12 days ago

- [#498 Fix CITATION.cff yaml formating](https://github.com/Simple-Robotics/proxsuite/pull/498) by @jorisv
   - Created 12 days ago, merged 11 days ago

- [#501 ROS: fix ROS_DISTRO detection on ROS buildfarm](https://github.com/Simple-Robotics/proxsuite/pull/501) by @nim65s
   - Created 6 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#55 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/Simple-Robotics/LoIK/pull/55) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago


## 2026-11-09

### News

 - [name=PG] Signature de l'accord cadre prévu avec ATOS
 - [name=PG] Rencontre sur le salon IMAgine

### Technical discussions

 - [name=JM] Better source filtering on CI

#### stack-of-tasks/pinocchio

 - Items to discuss:

   - [#2971 [Bug]: MJCF weld anchors ignore the body-to-joint placement](https://github.com/stack-of-tasks/pinocchio/issues/2971) by @j-matheron
        - Deja vu semaine derniere, PR en cours

### PR to review

#### COAL-LIBRARY/COAL


- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 332 days ago, updated 59 days ago, no status
   - To rebase, some PR has modified the CMake

- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 230 days ago, updated 2 days ago, no status
   - No news from contributor
   - Ask rjoomen if we finish the PR for him

- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 179 days ago, updated 3 days ago, no status
   - Ask Louis to apply last changes, no news

- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 109 days ago, updated 23 days ago, no status
   - No news from contributor

- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 75 days ago, updated 11 days ago, no status
   - No news from the contributor and Louis

#### STACK-OF-TASKS/EIGENPY


- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 332 days ago, updated 1 days ago, no status
   - Two big issues:
       - In V1, CXX language only is activated (not plain C)
           - Check if language C is mandatory
        - PYTHON_EXT_SUFFIX plus exporté
            - New eigenpy major on release

- [#673 provide std::array:clear for container expose](https://github.com/stack-of-tasks/eigenpy/pull/673) by @v4hn
   - Created 10 hours ago, updated 10 hours ago, no status
   - To review, check boost 1.92 changelog

- [#674 bump jrl cmake module to latest release](https://github.com/stack-of-tasks/eigenpy/pull/674) by @v4hn
   - Created 10 hours ago, updated 10 hours ago, no status
   - Need to ask some questions to the contributor

#### STACK-OF-TASKS/PINOCCHIO


- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 782 days ago, updated 432 days ago, status to review

- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 174 days ago, updated 58 days ago, no status
   - No news from the contributor

- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 122 days ago, updated 40 days ago, no status
   - Standby

- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 45 days ago, updated 6 days ago, no status
   - No review

- [#2959 Preserve frame types when resolving frames in buildReducedModel](https://github.com/stack-of-tasks/pinocchio/pull/2959) by @INo-xious
   - Created 40 days ago, updated 17 days ago, no status
   - No news from the contributor

- [#2961 Fix MJCF body-based connect anchor coordinates](https://github.com/stack-of-tasks/pinocchio/pull/2961) by @INo-xious
   - Created 40 days ago, updated 17 days ago, no status
   - No news from the contributor

- [#2977 build(deps): bump prefix-dev/setup-pixi from 0.11.2 to 0.11.3](https://github.com/stack-of-tasks/pinocchio/pull/2977) by @dependabot[bot]
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 307 days ago, updated 4 days ago, no status

#### SIMPLE-ROBOTICS/LOIK


- [#54 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/54) by @update-pixi-lockfile[bot]
   - Created 7 days ago, updated 7 days ago, no status


### PR merged within the week

#### COAL-LIBRARY/COAL


- [#910 fix(mesh_loader): offset triangle indices for nodes with multiple meshes](https://github.com/coal-library/coal/pull/910) by @Megaa177
   - Created 24 days ago, merged 13 days ago

- [#917 Update pixi lockfile](https://github.com/coal-library/coal/pull/917) by @update-pixi-lockfile[bot]
   - Created 7 days ago, merged 6 days ago

- [#916 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/coal-library/coal/pull/916) by @dependabot[bot]
   - Created 7 days ago, merged 5 days ago

- [#914 Reduce leafCollide() cost by eliminating virtual dispatch](https://github.com/coal-library/coal/pull/914) by @SeanCurtis-TRI
   - Created 17 days ago, merged 5 days ago

- [#918 Fix CITATION.cff yaml formating](https://github.com/coal-library/coal/pull/918) by @jorisv
   - Created 4 days ago, merged 4 days ago

- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 76 days ago, merged 4 days ago

- [#915 GJK never early-stops below the contact threshold (no placeholder contacts)](https://github.com/coal-library/coal/pull/915) by @quentinll
   - Created 9 days ago, merged 3 days ago

#### STACK-OF-TASKS/EIGENPY


- [#671 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/671) by @update-pixi-lockfile[bot]
   - Created 7 days ago, merged 6 days ago

- [#672 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/stack-of-tasks/eigenpy/pull/672) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago

#### STACK-OF-TASKS/PINOCCHIO


- [#2970 Fix doxygen generation](https://github.com/stack-of-tasks/pinocchio/pull/2970) by @jorisv
   - Created 11 days ago, merged 9 days ago

- [#2972 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2972) by @update-pixi-lockfile[bot]
   - Created 8 days ago, merged 4 days ago

- [#2974 Fix CITATION.cff yaml formating](https://github.com/stack-of-tasks/pinocchio/pull/2974) by @jorisv
   - Created 4 days ago, merged 4 days ago

- [#2976 Forward model name, gravity and armature in appendModel](https://github.com/stack-of-tasks/pinocchio/pull/2976) by @jorisv
   - Created 3 days ago, merged 3 days ago

- [#2975 fix(spline-joint): check q from q index of the joint.](https://github.com/stack-of-tasks/pinocchio/pull/2975) by @Ipuch
   - Created 3 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR


- [#420 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/420) by @update-pixi-lockfile[bot]
   - Created 7 days ago, merged 6 days ago

- [#421 Fix CITATION.cff yaml formating](https://github.com/Simple-Robotics/aligator/pull/421) by @jorisv
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE


- [#489 ROS: add nanobind-dev and drop python on humble, fix #472](https://github.com/Simple-Robotics/proxsuite/pull/489) by @nim65s
   - Created 19 days ago, merged 12 days ago

- [#491 Fix dockgen build ](https://github.com/Simple-Robotics/proxsuite/pull/491) by @jorisv
   - Created 18 days ago, merged 12 days ago

- [#492 Change libcereal-dev from build_depend to depend](https://github.com/Simple-Robotics/proxsuite/pull/492) by @sea-bass
   - Created 12 days ago, merged 11 days ago

- [#493 Fix documentation upload](https://github.com/Simple-Robotics/proxsuite/pull/493) by @jorisv
   - Created 11 days ago, merged 9 days ago

- [#494 build(deps): bump actions/cache from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/494) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago

- [#495 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.11.2](https://github.com/Simple-Robotics/proxsuite/pull/495) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago

- [#496 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/496) by @dependabot[bot]
   - Created 7 days ago, merged 5 days ago

- [#497 Fix dual infeasibility detection with infinite bounds](https://github.com/Simple-Robotics/proxsuite/pull/497) by @Lucas-Haubert
   - Created 6 days ago, merged 5 days ago

- [#498 Fix CITATION.cff yaml formating](https://github.com/Simple-Robotics/proxsuite/pull/498) by @jorisv
   - Created 5 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#73 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/73) by @update-pixi-lockfile[bot]
   - Created 7 days ago, merged 6 days ago
- [#72 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/Simple-Robotics/nanoeigenpy/pull/72) by @dependabot[bot]
   - Created 8 days ago, merged 6 days ago


## 2026-11-02

### News

 - [name=Pierre-Guillaume] Preparation premier STC (pas encore officiel).
 - [name=Joris] Release de Proxsuite 0.8.1 et 0.8.2 :tada: :fireworks: 

### Technical discussions

 - [name=Guilhem] config github: terraform/opentofu
     - ref [ros2-gbp-github-org](https://github.com/ros2-gbp/ros2-gbp-github-org)
     - thanks [NixCon 2026 - The State NixOS Won't Manage](https://www.youtube.com/watch?v=-pKTCe5vv08&list=PLXJbTNDiORME&index=19) 
     - alternative, tool from Github (presented by Joris earlier)
         - safe-settings
         - 2 ways to install/use
         - best requires a server online
         - [POC](https://github.com/test-safe-settings-jorisv/admin/blob/main/.github/settings.yml)
    - terraform: https://developer.hashicorp.com/terraform

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2971 [Bug]: MJCF weld anchors ignore the body-to-joint placement](https://github.com/stack-of-tasks/pinocchio/issues/2971) by @j-matheron


#### simple-robotics/proxsuite

 - Items to discuss:
   - [#490 [Bug]: Proxsuite build with MSVC and AVX512 support doesn't work](https://github.com/Simple-Robotics/proxsuite/issues/490) by @jorisv
       - additonal issue wrt code in windows (same as the one found by antoine)
   - [#488 Sparse ProxQP on QPLIB_8559, and a time limit in the settings](https://github.com/Simple-Robotics/proxsuite/issues/488) by @dmeoli
       - can be solve by pyqp. problem here
       - proposed idea to use a time lime (other solvers have this)
   - [#487 Dense ProxQP does not detect an unbounded QP and reaches max_iter](https://github.com/Simple-Robotics/proxsuite/issues/487) by @dmeoli
       - issue wrt bounds that were checked after scaling, should be checked before scaling

### PR to review

#### COAL-LIBRARY/COAL


- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 325 days ago, updated 52 days ago, no status
   - no update
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 223 days ago, updated 6 days ago, no status
   - rebasing, but no update
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 172 days ago, updated 30 days ago, no status
   - Joris has done the review, should ping Louis (do this week)
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 102 days ago, updated 16 days ago, no status
   - Review done by Joris, waiting for update by contributor
   - Would help to have better comments in the code (which transform/frame should be used)
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 69 days ago, updated 2 days ago, no status
   - consistency issue in the API, possibly causing a bug in the broadphase
   - changes applied, will be merged by next week
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 68 days ago, updated 4 days ago, no status
   - Joris has done the review, bug due to difference between 2 pointers that were not related
   - waiting from feedback by Louis wrt the proposed solution
- [#914 Reduce leafCollide() cost by eliminating virtual dispatch](https://github.com/coal-library/coal/pull/914) by @SeanCurtis-TRI
   - Created 10 days ago, updated 2 days ago, no status
   - Improves the broadphase when no collision, 2x performance in benchmarks (when scene is not too large - this benchmark would help find other bottlenecks)
- [#915 GJK never early-stops below the contact threshold (no placeholder contacts)](https://github.com/coal-library/coal/pull/915) by @quentinll
   - Created 2 days ago, updated 2 days ago, no status
   - Bug in GJK, inconsistency depending on how coal is called
- [#916 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/coal-library/coal/pull/916) by @dependabot[bot]
   - Created 23 hours ago, updated 23 hours ago, no status
   - maintenance
- [#917 Update pixi lockfile](https://github.com/coal-library/coal/pull/917) by @update-pixi-lockfile[bot]
   - Created 19 hours ago, updated 19 hours ago, no status
   - maintenance

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 325 days ago, updated 86 days ago, no status
   - is PR rebased ? would be better to do periodically
   - Jeanne to do the rebase with all the maintenance
- [#671 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/671) by @update-pixi-lockfile[bot]
   - Created 19 hours ago, updated 19 hours ago, no status
   - maintenance
- [#672 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/stack-of-tasks/eigenpy/pull/672) by @dependabot[bot]
   - Created 7 hours ago, updated 7 hours ago, no status
   - maintenance

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 775 days ago, updated 425 days ago, status to review
   - no update
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 167 days ago, updated 51 days ago, no status
   - no news from contributor, Joris to ping
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 115 days ago, updated 33 days ago, no status
   - waiting for the other v2 to be merged
- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 38 days ago, updated 38 days ago, no status
   - No update
- [#2959 Preserve frame types when resolving frames in buildReducedModel](https://github.com/stack-of-tasks/pinocchio/pull/2959) by @INo-xious
   - Created 33 days ago, updated 10 days ago, no status
   - Jeanne did the review, some comments, waiting for update by contributor
- [#2961 Fix MJCF body-based connect anchor coordinates](https://github.com/stack-of-tasks/pinocchio/pull/2961) by @INo-xious
   - Created 33 days ago, updated 10 days ago, no status
   - Jeanne did the review, some comments, waiting for update by contributor
- [#2972 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2972) by @update-pixi-lockfile[bot]
   - Created 1 days ago, updated 1 days ago, no status
   - maintenance

#### SIMPLE-ROBOTICS/ALIGATOR

- [#420 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/420) by @update-pixi-lockfile[bot]
   - Created 19 hours ago, updated 19 hours ago, no status
   - maintenance

#### SIMPLE-ROBOTICS/PROXSUITE

- [#494 build(deps): bump actions/cache from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/494) by @dependabot[bot]
   - Created 13 hours ago, updated 13 hours ago, no status
   - maintenance
   - old version of github actions (was not updated due to config)
- [#495 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.11.2](https://github.com/Simple-Robotics/proxsuite/pull/495) by @dependabot[bot]
   - Created 13 hours ago, updated 13 hours ago, no status
   - maintenance
- [#496 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/496) by @dependabot[bot]
   - Created 13 hours ago, updated 13 hours ago, no status
   - maintenance

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 300 days ago, updated 85 days ago, no status
   - no update
- [#72 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.2](https://github.com/Simple-Robotics/nanoeigenpy/pull/72) by @dependabot[bot]
   - Created 1 days ago, updated 1 days ago, no status
   - maintenance
- [#73 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/73) by @update-pixi-lockfile[bot]
   - Created 19 hours ago, updated 19 hours ago, no status
   - maintenance

#### SIMPLE-ROBOTICS/LOIK

- [#54 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/54) by @update-pixi-lockfile[bot]
   - Created 19 hours ago, updated 19 hours ago, no status
   - maintenance

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#911 Topic/nanobind copy](https://github.com/coal-library/coal/pull/911) by @lmontaut
   - Created 17 days ago, merged 13 days ago
   - Discussion about shallow/deep copy
   - Coal4 : removing shallow copies (not proper usage)
- [#905 Add a dedicated capsule-box distance routine](https://github.com/coal-library/coal/pull/905) by @quentinll
   - Created 20 days ago, merged 12 days ago
   - Added a specialization for capsule-box
- [#910 fix(mesh_loader): offset triangle indices for nodes with multiple meshes](https://github.com/coal-library/coal/pull/910) by @Megaa177
   - Created 17 days ago, merged 6 days ago
   - Issue by one contributor, fix by another

#### STACK-OF-TASKS/PINOCCHIO

- [#2969 build(deps): bump prefix-dev/setup-pixi from 0.11.0 to 0.11.2](https://github.com/stack-of-tasks/pinocchio/pull/2969) by @dependabot[bot]
   - Created 14 days ago, merged 13 days ago
- [#2960 Guard model reduction when a locked joint frame cannot be found](https://github.com/stack-of-tasks/pinocchio/pull/2960) by @INo-xious
   - Created 33 days ago, merged 11 days ago
- [#2970 Fix doxygen generation](https://github.com/stack-of-tasks/pinocchio/pull/2970) by @jorisv
   - Created 4 days ago, merged 2 days ago
   - Fix of hxx not being used for doxygen

#### SIMPLE-ROBOTICS/PROXSUITE

- [#486 Fix citation.cff linting](https://github.com/Simple-Robotics/proxsuite/pull/486) by @jorisv
   - Created 13 days ago, merged 13 days ago
   - Issue with jrl release, linting/formating issue
   - Extra spaces (create issue)
- [#485 Fix python bindings crash on Windows with AVX512 support](https://github.com/Simple-Robotics/proxsuite/pull/485) by @jorisv
   - Created 24 days ago, merged 11 days ago
- [#489 ROS: add nanobind-dev and drop python on humble, fix #472](https://github.com/Simple-Robotics/proxsuite/pull/489) by @nim65s
   - Created 12 days ago, merged 5 days ago
- [#491 Fix dockgen build ](https://github.com/Simple-Robotics/proxsuite/pull/491) by @jorisv
   - Created 11 days ago, merged 5 days ago
   - Fix docgen
- [#492 Change libcereal-dev from build_depend to depend](https://github.com/Simple-Robotics/proxsuite/pull/492) by @sea-bass
   - Created 5 days ago, merged 4 days ago
   - build-dep vs run-dep
- [#493 Fix documentation upload](https://github.com/Simple-Robotics/proxsuite/pull/493) by @jorisv
   - Created 4 days ago, merged 2 days ago
   - upload for doc, path was wrong

#### SIMPLE-ROBOTICS/LOIK

- [#53 build(deps): bump prefix-dev/setup-pixi from 0.11.0 to 0.11.2](https://github.com/Simple-Robotics/LoIK/pull/53) by @dependabot[bot]
   - Created 14 days ago, merged 13 days ago

## 2026-10-26

### News

 - [name=Joris] Release proxsuite v8.0.0
     - Release v8.0.1 bientôt

### Technical discussions

 - [name=Joris] Support Nanobind 1.9 as minimal version ?
     - FetchContent ne peut plus être utilisé sur ROS
     - Rester en Boost.Python par defaut en Ubuntu 24.04
     - Problème de compatibilité d'ABI :
         - Ajouter un tests dans les projets pour vérifier que l'ABI des dépendances est le même

#### coal-library/coal

 - Items to discuss:
   - [#912 Fixing `ConvexBaseTpl` copy constructor](https://github.com/coal-library/coal/issues/912) by @lmontaut

#### simple-robotics/proxsuite
 - Items to discuss:
   - [#490 [Bug]: Proxsuite build with MSVC and AVX512 support doesn't work](https://github.com/Simple-Robotics/proxsuite/issues/490) by @jorisv
       - Do an Eigen issue ?
       - Do a minimal reproductilbe example to test if the issue still exist with eigen devel
   - [#488 Sparse ProxQP on QPLIB_8559, and a time limit in the settings](https://github.com/Simple-Robotics/proxsuite/issues/488) by @dmeoli
       - Assign to Lucas
   - [#487 Dense ProxQP does not detect an unbounded QP and reaches max_iter](https://github.com/Simple-Robotics/proxsuite/issues/487) by @dmeoli
       - Assign to Lucas

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 318 days ago, updated 45 days ago, no status
   - Nothing
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 216 days ago, updated 2 days ago, no status
   - Wait review application
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 165 days ago, updated 23 days ago, no status
   - Wait review application
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 95 days ago, updated 9 days ago, no status
   - Review done
   - Wait review application
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 62 days ago, updated 5 days ago, no status
   - Wait review application
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 61 days ago, updated 8 days ago, no status
   - To review
- [#910 fix(mesh_loader): offset triangle indices for nodes with multiple meshes](https://github.com/coal-library/coal/pull/910) by @Megaa177
   - Created 10 days ago, updated 2 days ago, no status
   - Review done
   - Automerge setup
- [#914 Reduce leafCollide() cost by eliminating virtual dispatch](https://github.com/coal-library/coal/pull/914) by @SeanCurtis-TRI
   - Created 3 days ago, updated 3 days ago, no status
   - To review

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 318 days ago, updated 79 days ago, no status
   - Guilhem will have a look this week

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 768 days ago, updated 418 days ago, status to review
   - Nothing
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 160 days ago, updated 44 days ago, no status
   - Wait application
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 108 days ago, updated 26 days ago, no status
   - Wait merge of other jrl-v2 PR
- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 31 days ago, updated 31 days ago, no status
   - Jeanne will review it
- [#2959 Preserve frame types when resolving frames in buildReducedModel](https://github.com/stack-of-tasks/pinocchio/pull/2959) by @INo-xious
   - Created 26 days ago, updated 3 days ago, no status
   - Reviewed by Jeanne
   - Must simplify the unit test
- [#2961 Fix MJCF body-based connect anchor coordinates](https://github.com/stack-of-tasks/pinocchio/pull/2961) by @INo-xious
   - Created 26 days ago, updated 3 days ago, no status
   - Reviewed by Jeanne
   - Bad constraint frame parsing
   - Have to look if the issue is also on weld constraints

#### SIMPLE-ROBOTICS/PROXSUITE

- [#489 ROS: add nanobind-dev and drop python on humble, fix #472](https://github.com/Simple-Robotics/proxsuite/pull/489) by @nim65s
   - Created 5 days ago, updated 3 days ago, no status
- [#491 Fix dockgen build ](https://github.com/Simple-Robotics/proxsuite/pull/491) by @jorisv
   - Created 4 days ago, updated 3 days ago, no status
   - Have to wait 472

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 293 days ago, updated 78 days ago, no status
   - Wait review

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#908 contact-patch: fix segment-segment determinant formula](https://github.com/coal-library/coal/pull/908) by @JonasBreuling
   - Created 11 days ago, merged 9 days ago
- [#909 [shape] Closed-form RSS and OBBRSS bounding volumes for primitive shapes](https://github.com/coal-library/coal/pull/909) by @psardin001
   - Created 11 days ago, merged 9 days ago
- [#913 Fix various warnings](https://github.com/coal-library/coal/pull/913) by @lmontaut
   - Created 9 days ago, merged 8 days ago
- [#911 Topic/nanobind copy](https://github.com/coal-library/coal/pull/911) by @lmontaut
   - Created 10 days ago, merged 6 days ago
- [#905 Add a dedicated capsule-box distance routine](https://github.com/coal-library/coal/pull/905) by @quentinll
   - Created 13 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2968 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.0](https://github.com/stack-of-tasks/pinocchio/pull/2968) by @dependabot[bot]
   - Created 14 days ago, merged 12 days ago
- [#2969 build(deps): bump prefix-dev/setup-pixi from 0.11.0 to 0.11.2](https://github.com/stack-of-tasks/pinocchio/pull/2969) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago
- [#2960 Guard model reduction when a locked joint frame cannot be found](https://github.com/stack-of-tasks/pinocchio/pull/2960) by @INo-xious
   - Created 26 days ago, merged 4 days ago
   - Reviewed by jeanne, all OK

#### SIMPLE-ROBOTICS/PROXSUITE

- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 62 days ago, merged 11 days ago
- [#479 Fix `update()` API for box-constrained dense QPs](https://github.com/Simple-Robotics/proxsuite/pull/479) by @pierfabre
   - Created 53 days ago, merged 9 days ago
- [#486 Fix citation.cff linting](https://github.com/Simple-Robotics/proxsuite/pull/486) by @jorisv
   - Created 6 days ago, merged 6 days ago
- [#485 Fix python bindings crash on Windows with AVX512 support](https://github.com/Simple-Robotics/proxsuite/pull/485) by @jorisv
   - Created 17 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#52 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.0](https://github.com/Simple-Robotics/LoIK/pull/52) by @dependabot[bot]
   - Created 13 days ago, merged 11 days ago
- [#53 build(deps): bump prefix-dev/setup-pixi from 0.11.0 to 0.11.2](https://github.com/Simple-Robotics/LoIK/pull/53) by @dependabot[bot]
   - Created 6 days ago, merged 6 days ago

## 2026-10-19

### News

 - [name=John Doe] ...

### Technical discussions

 - [name=John Doe] ...

#### coal-library/coal

 - Items to discuss:

   - [#912 Fixing `ConvexBaseTpl` copy constructor](https://github.com/coal-library/coal/issues/912) by @lmontaut
       - To discuss
       - Have to be documented in the porting guide
   - [#903 [Bug]: MeshLoader gives wrong triangle indices when a node has more than one mesh](https://github.com/coal-library/coal/issues/903) by @MarqRazz
       - Bug marked ready and assigned to a contributor (PR in review)
   - [#902 Are you considering releasing a new version?](https://github.com/coal-library/coal/issues/902) by @foolishortalent
       - Answeared : Yep, by the mid 2027
#### stack-of-tasks/pinocchio

 - Items to discuss:

   - [#2967 [Bug]: `computeGeneralizedGravityDerivatives` give wrong values Universal, SphericalXYZ, Ellipsoid joints.](https://github.com/stack-of-tasks/pinocchio/issues/2967) by @Ipuch
       - Issue on computeGeneralizedGravityDerivatives, computeStaticTorqueDerivatives and computeRNEADerivatives with joint with non constant S
       - A contributor want to work on this PR
       - Ask Pierre before (@jorisv)

### PR to review

#### COAL-LIBRARY/COAL


- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 311 days ago, updated 38 days ago, no status
   - Nothing

- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 209 days ago, updated 5 days ago, no status
   - No activity since the review

- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 158 days ago, updated 16 days ago, no status
   - No new from @lmontaut : @jorisv ask him to move on

- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 88 days ago, updated 2 days ago, no status
   - Review done
   - Wait contributor feedback

- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 55 days ago, updated 2 days ago, no status
   - Review done
   - Wait contributor feedback

- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 54 days ago, updated 1 days ago, no status
   - To review

- [#905 Add a dedicated capsule-box distance routine](https://github.com/coal-library/coal/pull/905) by @quentinll
   - Created 6 days ago, updated 1 days ago, no status
   - To review

- [#910 fix(mesh_loader): offset triangle indices for nodes with multiple meshes](https://github.com/coal-library/coal/pull/910) by @Megaa177
   - Created 3 days ago, updated 2 days ago, no status
   - Review done by a contributor
   - Waiting feedback from the assigned contributor

- [#911 Topic/nanobind copy](https://github.com/coal-library/coal/pull/911) by @lmontaut
   - Created 3 days ago, updated 1 days ago, no status
   - Review in progress
   - Linked to issue #912

#### STACK-OF-TASKS/EIGENPY


- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 311 days ago, updated 72 days ago, no status
   - Nothing

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 761 days ago, updated 411 days ago, status to review
   - Nothing

- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 153 days ago, updated 37 days ago, no status
   - Review done
   - No feedback from the contributor

- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 101 days ago, updated 19 days ago, no status
   - Waiting JRL PR on Eigenpy, nanoeigenpy and coal merge

- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 24 days ago, updated 24 days ago, no status
   - To review

- [#2959 Preserve frame types when resolving frames in buildReducedModel](https://github.com/stack-of-tasks/pinocchio/pull/2959) by @INo-xious
   - Created 19 days ago, updated 17 days ago, no status
   - Review will be done by @jmatheron

- [#2960 Guard model reduction when a locked joint frame cannot be found](https://github.com/stack-of-tasks/pinocchio/pull/2960) by @INo-xious
   - Created 19 days ago, updated 17 days ago, no status
   - Review will be done by @jmatheron

- [#2961 Fix MJCF body-based connect anchor coordinates](https://github.com/stack-of-tasks/pinocchio/pull/2961) by @INo-xious
   - Created 19 days ago, updated 17 days ago, no status
   - Review will be done by @jmatheron

- [#2969 build(deps): bump prefix-dev/setup-pixi from 0.11.0 to 0.11.2](https://github.com/stack-of-tasks/pinocchio/pull/2969) by @dependabot[bot]
   - Created 6 hours ago, updated 6 hours ago, no status
   - Merged

#### SIMPLE-ROBOTICS/PROXSUITE


- [#485 Hunt Windows random segv](https://github.com/Simple-Robotics/proxsuite/pull/485) by @jorisv
   - Created 10 days ago, updated 2 days ago, no status
   - PR to reproduce a crash that only happen on github CI
   - No clue right now

#### SIMPLE-ROBOTICS/NANOEIGENPY


- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 286 days ago, updated 71 days ago, no status
   - Nothing


### PR merged within the week

#### COAL-LIBRARY/COAL


- [#900 pre-commit: Apply hooks](https://github.com/coal-library/coal/pull/900) by @j-matheron
   - Created 12 days ago, merged 11 days ago

- [#901 serialization: fix typo in patch serialization](https://github.com/coal-library/coal/pull/901) by @lmontaut
   - Created 10 days ago, merged 10 days ago
   - ContactPatch was not well serialized

- [#908 contact-patch: fix segment-segment determinant formula](https://github.com/coal-library/coal/pull/908) by @JonasBreuling
   - Created 4 days ago, merged 2 days ago
   - Contributor found bug about contact patch computation on two segment

- [#909 [shape] Closed-form RSS and OBBRSS bounding volumes for primitive shapes](https://github.com/coal-library/coal/pull/909) by @psardin001
   - Created 4 days ago, merged 2 days ago
   - Contributor found a way to accelerate RSS BV computation
   - This has been done for HPP

- [#913 Fix various warnings](https://github.com/coal-library/coal/pull/913) by @lmontaut
   - Created 2 days ago, merged 1 days ago
   - Merged by Justin on the weekend
   - It's not a good practice, review process is discarded
   - @jorisv has to tell @jcarpent to not merge on the weekend

#### STACK-OF-TASKS/EIGENPY

- [#670 pre-commit: fix errors from ruff 0.16 defautl rules](https://github.com/stack-of-tasks/eigenpy/pull/670) by @j-matheron
   - Created 12 days ago, merged 11 days ago
   - Openned by Jeanne because she doen't have the right to modify the bot PR

#### STACK-OF-TASKS/PINOCCHIO


- [#2964 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2964) by @update-pixi-lockfile[bot]
   - Created 18 days ago, merged 13 days ago
   - Maintenance (no issue)

- [#2966 Pre commit ci update config](https://github.com/stack-of-tasks/pinocchio/pull/2966) by @j-matheron
   - Created 12 days ago, merged 11 days ago
   - Openned by Jeanne because she doen't have the right to modify the bot PR

- [#2968 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.0](https://github.com/stack-of-tasks/pinocchio/pull/2968) by @dependabot[bot]
   - Created 7 days ago, merged 5 days ago
   - Maintenance

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 311 days ago, merged 10 days ago
   - :tada: Released soon

- [#484 Update pre-commit](https://github.com/Simple-Robotics/proxsuite/pull/484) by @jorisv
   - Created 10 days ago, merged 9 days ago
   - Openned by Joris because pre-commit update has to be done after jrl-v2 merge

- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 55 days ago, merged 4 days ago
   - Issue on box constraint management
   - Reviewed by Lucas

- [#479 Fix `update()` API for box-constrained dense QPs](https://github.com/Simple-Robotics/proxsuite/pull/479) by @pierfabre
   - Created 46 days ago, merged 2 days ago
   - Improve proxsuite box constraint API
   - Reviewed by Lucas and Joris

#### SIMPLE-ROBOTICS/LOIK


- [#51 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/LoIK/pull/51) by @pre-commit-ci[bot]
   - Created 13 days ago, merged 11 days ago
   - Maintenance
- [#52 build(deps): bump prefix-dev/setup-pixi from 0.10.2 to 0.11.0](https://github.com/Simple-Robotics/LoIK/pull/52) by @dependabot[bot]
   - Created 6 days ago, merged 4 days ago
   - Maintenance

## 2026-10-05

### News

 - [name=Pierre-Guillaume] Matrix space created for the consortium. working on a note that describes organization/rules for this space.
     - pour coredevs, annomce weekly par email
     - 1 room par logiciel ? quid des rooms publiques ailleurs
     - le space Maestro seulement pour le consortium, prive.
 - [name=Pierre-Guillaume] Ongoing discussions with CNRS on the consortium agreement, updated the voting rules in the STC to suit cnrs, waiting for feedback.

### Technical discussions

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2962 [Bug]: MJCF connect anchors ignore the body-to-joint placement](https://github.com/stack-of-tasks/pinocchio/issues/2962) by @INo-xious
       - AI contribs generated and connected to issues afterward, was not "ready", impacts the code that will be modified with other ongoing work
       - not responding for now, not following the spirit of the contributing md 
   - [#2958 Array isapprox treats epsilon as a relative tolerance](https://github.com/stack-of-tasks/pinocchio/issues/2958) by @SashaMIT
       - same thing, AI contribution with no real use
       - to think about automatic code to close issues or PRs so that bot closes such contribs after some time

### PR to review

#### COAL-LIBRARY/COAL


- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 297 days ago, updated 24 days ago, no status
   - not priority, to be done after other projects
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 195 days ago, updated 2 days ago, no status
   - PR is accepted, could be merged however, following discussions with Louis, a few things to add (missed)
   - also UT to be simplified
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 144 days ago, updated 2 days ago, no status
   - discussions joris and louis on that
   - discussion on performance (copy of bvh fields), will impact roadmap, future work
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 74 days ago, updated 20 days ago, no status
   - Need to study hfield first, todo
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 41 days ago, updated 20 days ago, no status
   - another very specific/narrow topic, to be investigated later
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 40 days ago, updated 20 days ago, no status
   - octree PR, cannot be reviewed quickly (need work to better understand), to be done later

#### STACK-OF-TASKS/EIGENPY


- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 297 days ago, updated 58 days ago, no status
   - Guilhem to check this week

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 747 days ago, updated 396 days ago, status to review
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 138 days ago, updated 23 days ago, no status
   - No response for a few weeks, waiting
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 87 days ago, updated 5 days ago, no status
   - Waiting for other integration to be done first
- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 10 days ago, updated 10 days ago, no status
   - Pending, not work on this yet
   - Meeting this week to discuss with lpuch
    
- [#2959 Preserve frame types when resolving frames in buildReducedModel](https://github.com/stack-of-tasks/pinocchio/pull/2959) by @INo-xious
   - Created 5 days ago, updated 3 days ago, no status
   - algo deprecated later, not a priority to do this
   - AI PR, issue later/not ready
- [#2960 Guard model reduction when a locked joint frame cannot be found](https://github.com/stack-of-tasks/pinocchio/pull/2960) by @INo-xious
   - Created 5 days ago, updated 3 days ago, no status
   - algo deprecated late, not a priority to do this
   - AI PR, issue later/not ready
- [#2961 Fix MJCF body-based connect anchor coordinates](https://github.com/stack-of-tasks/pinocchio/pull/2961) by @INo-xious
   - Created 5 days ago, updated 3 days ago, no status
   - model graphs later, not a priority to do this
   - AI PR, issue later/not ready
- [#2964 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2964) by @update-pixi-lockfile[bot]
   - Created 3 days ago, updated 2 days ago, no status
   - Merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 297 days ago, updated 3 days ago, no status
   - Can be merged this week, new release 
- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 41 days ago, updated 20 days ago, no status
   - Lucas on this, single line change
   - Need to follow new contributing.md (rebase, contributor, ...)
- [#479 Fix `update()` API for box-constrained dense QPs](https://github.com/Simple-Robotics/proxsuite/pull/479) by @pierfabre
   - Created 32 days ago, updated 16 days ago, no status
   - update() and init() ?
   - Lucas to check

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 272 days ago, updated 56 days ago, no status
   - Pending (waiting for other integration)

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#897 Fix compiler > 2 migration and move contributing.md](https://github.com/coal-library/coal/pull/897) by @jorisv
   - Created 4 days ago, merged 4 days ago
- [#898 Update pixi lockfile](https://github.com/coal-library/coal/pull/898) by @update-pixi-lockfile[bot]
   - Created 3 days ago, merged 2 days ago

#### STACK-OF-TASKS/EIGENPY

- [#667 Fix compiler > 2 migration and move contributing.md](https://github.com/stack-of-tasks/eigenpy/pull/667) by @jorisv
   - Created 4 days ago, merged 3 days ago
   - PR on all projects, contributing and other stuff (removed cpp flags not needed anymore)
- [#668 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/668) by @update-pixi-lockfile[bot]
   - Created 3 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 155 days ago, merged 4 days ago
   - Nix / autodiff option
   - Nixpackages change done but not merged (forgot)
- [#2963 Fix compiler > 2 migration and move contributing.md](https://github.com/stack-of-tasks/pinocchio/pull/2963) by @jorisv
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#418 Fix compiler > 2 migration and move contributing.md](https://github.com/Simple-Robotics/aligator/pull/418) by @jorisv
   - Created 4 days ago, merged 4 days ago
- [#419 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/419) by @update-pixi-lockfile[bot]
   - Created 3 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#481 Move contributing.md](https://github.com/Simple-Robotics/proxsuite/pull/481) by @jorisv
   - Created 4 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#70 Fix compiler > 2 migration and move contributing.md](https://github.com/Simple-Robotics/nanoeigenpy/pull/70) by @jorisv
   - Created 4 days ago, merged 4 days ago
- [#71 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/71) by @update-pixi-lockfile[bot]
   - Created 3 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#49 Fix compiler > 2 migration and move contributing.md](https://github.com/Simple-Robotics/LoIK/pull/49) by @jorisv
   - Created 4 days ago, merged 4 days ago
- [#50 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/50) by @update-pixi-lockfile[bot]
   - Created 3 days ago, merged 2 days ago

## 2026-09-28

### News

 - [name=GS] example-robot-data -> example-robot-descriptions
     - request by ros distro
     - should we change everywhere the name ? lots of work
     - almost the same name as the one of Stephane (robot-description) - loaded at runtime
     - why change for no gain - does not improve anything - keep the change only for ROS for now
     - future of the repo, may become too large at some point

### Technical discussions

 - [name=JV] canal matrix for coredevs, maestro support ?
     - open to industrial partners also
 - [name=GS] CONTRIBUTING.md not in the root of the project ?
     - also check the link in the template, add checkbox

#### coal-library/coal

 - Items to discuss:
   - [#894 [Bug]: Box support function uses an erroneous conditional function-local static variable](https://github.com/coal-library/coal/issues/894) by @SeanCurtis-TRI

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 287 days ago, updated 15 days ago, no status
       - no update
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 185 days ago, updated 6 days ago, no status
       - no update, no time to discuss with Louis
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 134 days ago, updated 3 days ago, no status
       - Joris started the review, need to discuss with Louis
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 64 days ago, updated 10 days ago, no status
   - Assigned to Louis, waiting
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 31 days ago, updated 10 days ago, no status
   - Joris to check if he or Louis do the review
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 31 days ago, updated 10 days ago, no status
   - Pending
- [#895 Fix misuse of `static` in the getShapeSupport(Box) method](https://github.com/coal-library/coal/pull/895) by @SeanCurtis-TRI
   - Created 2 days ago, updated 20 hours ago, no status
   - Merged now

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 287 days ago, updated 48 days ago, no status
   - No news

#### STACK-OF-TASKS/PINOCCHIO


- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 737 days ago, updated 387 days ago, status to review
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 146 days ago, updated 3 days ago, no status
   - Jeanne to check, redo the docker containers to check the different versions of the compilers used.
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 129 days ago, updated 13 days ago, no status
   - No news, cannot push on the repo/branch, stopped for now
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 77 days ago, updated 15 days ago, no status
   - Waiting for other jrl-v2 to be merged
- [#2953 Topic/data struct allocation](https://github.com/stack-of-tasks/pinocchio/pull/2953) by @j-matheron
   - Created 6 days ago, updated 8 minutes ago, no status
   - Merged. Structure to switch strategy for tensor allocation (to prevent large allocations)
- [#2956 Adding an ellipsoid constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2956) by @Ipuch
   - Created 21 hours ago, updated 21 hours ago, no status
   - Joris to review

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 287 days ago, updated 1 hours ago, no status
   - Antoine proposed to rewrite history
   - Mandatory if passwords or large data, but not blocking
   - Need to check if pixi lock file changeda lot ?
   - waiting for a week, merged if no update
- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 31 days ago, updated 10 days ago, no status
   - Lucas will check next week
- [#479 Fix `update()` API for box-constrained dense QPs](https://github.com/Simple-Robotics/proxsuite/pull/479) by @pierfabre
   - Created 22 days ago, updated 6 days ago, no status
   - Waiting feedback from Lucas. Also do this in init() ?

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 262 days ago, updated 47 days ago, no status
   - Nothing new


### PR merged within the week

#### STACK-OF-TASKS/PINOCCHIO

- [#2954 Add cancel-in-progress to CI workflows that are missing it](https://github.com/stack-of-tasks/pinocchio/pull/2954) by @sea-bass
   - Created 6 days ago, merged 3 days ago
   - Prevent CI jobs to accumulate, saves time
- [#2943 Adding a constant length constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2943) by @Ipuch
   - Created 27 days ago, merged 1 days ago
- [#2952 Add functions to load MJCF from XML content](https://github.com/stack-of-tasks/pinocchio/pull/2952) by @sea-bass
   - Created 6 days ago, merged 18 hours ago
   - Will need to change the APIs for loading models with builder pattern, not function ovrlaods
- [#2955 fix: sign error in beta_alt calculation](https://github.com/stack-of-tasks/pinocchio/pull/2955) by @BeichenZhuo
   - Created 1 days ago, merged 10 hours ago
   - sign in Taylor expansion
   - AI agent

## 2026-09-21

### News

 - [name=Hugo] Participation in RoboSim in London

### Technical discussions

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2951 [Bug]: MJCF `buildModelFromXML` and `buildGeomFromXML` should accept strings, not file paths](https://github.com/stack-of-tasks/pinocchio/issues/2951) by @sea-bass
       - already documented but not fixed
       - new method to be developped 

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 283 days ago, updated 10 days ago, no status
   - Guilhem working on Proxsuite first. Need to do eigenpy/nanoeigenpy before (dependency)
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 181 days ago, updated 2 days ago, no status
   - Joris deep dive into this PR, architecture document to understand internals. Some changes considered/to be discussed with Louis. 
   - NDo not go the plugin way (adds a lot of work to manage), focus on polymorphism
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 130 days ago, updated 10 days ago, no status
   - Leaner PR, replaces the PR generated by AI agent that was changing things all over the place. Joris to review.
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 60 days ago, updated 6 days ago, no status
   - Louis to review
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 27 days ago, updated 6 days ago, no status
   - Louis to review
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 26 days ago, updated 6 days ago, no status
   - Louis to review

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 283 days ago, updated 44 days ago, no status
   - Guilhem to look at it

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 733 days ago, updated 383 days ago, status to review
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 141 days ago, updated 2 days ago, no status
   - Jeanne testing a new fix wrt scalar and double.
   - Various fixes work either on condaforge and nix but not both
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 125 days ago, updated 9 days ago, no status
   - Joris did the review (dynamic allocation in the code), waiting for responses.
   - Joris wanted to add a unot test, need proper rights on the repo 
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 73 days ago, updated 10 days ago, no status
   - Waiting for other repos to move to v2 first
- [#2943 Adding a constant length constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2943) by @Ipuch
   - Created 23 days ago, updated 2 days ago, no status
   - Last checks, ok
- [#2952 Add functions to load MJCF from XML content](https://github.com/stack-of-tasks/pinocchio/pull/2952) by @sea-bass
   - Created 2 days ago, updated 2 days ago, no status
   - Jeanne asked for various modifications, done, need to check/verify and merge afterwards
- [#2953 Topic/data struct allocation](https://github.com/stack-of-tasks/pinocchio/pull/2953) by @j-matheron
   - Created 2 days ago, updated 2 days ago, no status
   - discussions about simplifying the data struct when tensors are not needed. Would solve an issue highlighted recently. Memory issues when doing 1000 dofs systems (cubic). dense/sparse
- [#2954 Add cancel-in-progress to CI workflows that are missing it](https://github.com/stack-of-tasks/pinocchio/pull/2954) by @sea-bass
   - Created 2 days ago, updated 2 days ago, no status
   - Allow to cancel ongoing CI if new commit pushed
   - Given current build time, will improve the situation

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 283 days ago, updated 6 days ago, no status
   - Not yet the separation of bindings, need additional PR
   - Compiling all the projects that consume Proxsuite
- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 27 days ago, updated 6 days ago, no status
   - Lucas to check
- [#479 Fix `update()` API for box-constrained dense QPs](https://github.com/Simple-Robotics/proxsuite/pull/479) by @pierfabre
   - Created 18 days ago, updated 2 days ago, no status
   - Joris discussed with Pierre. Just API checnges (exception in some corner case when things are not specified)
   - Lucas to check

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 258 days ago, updated 43 days ago, no status
   - pending


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#892 ci nix: limit concurrent builds](https://github.com/coal-library/coal/pull/892) by @nim65s
   - Created 6 days ago, merged 6 days ago
- [#884 Fix ContactPatchResult::swapObjects normal and point indexing](https://github.com/coal-library/coal/pull/884) by @rjoomen
   - Created 33 days ago, merged 6 days ago
- [#893 nanobind: Add fixes to allow pinocchio's binding portage](https://github.com/coal-library/coal/pull/893) by @j-matheron
   - Created 3 days ago, merged 3 days ago
   - Rebased a branch to prepare nanobind bindingd in coal, some issues between coal and pinocchio, preparatory work.

#### STACK-OF-TASKS/EIGENPY

- [#664 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.2](https://github.com/stack-of-tasks/eigenpy/pull/664) by @dependabot[bot]
   - Created 19 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#478 build(deps): bump JamesIves/github-pages-deploy-action from 4.8.0 to 4.9.0](https://github.com/Simple-Robotics/proxsuite/pull/478) by @dependabot[bot]
   - Created 19 days ago, merged 6 days ago

## 2026-09-14

### News

 - [name=Pierre-Guillaume] Finalizing the consortium contract is slow. Preparing a "pre-STC" in order to not let the industrial partners waiting. Planning for end of october (unlikely)  to mid-november(hopefully) 
 - [name=Pierre-Guillaume] Ongoing work on the MAESTRO roadmaps (technical, research, ...). Need to conssolidate for the pre-STC, present a v1 to the partners.
 - [name=JV] Mise en place d'un code_of_conduct et de règles de contributions communes sur tous les repos maestro

### Technical discussions

 - [name=Pierre-Guillaume] Need to discuss the technical roadmap priorities, how to identify what are the constraints of the people working on different parts of the stack, and how to synch the developments. Discussion on nanobind (can be a blueprint for other pending devs like integrating jrl-v2)
  
#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2949 Memory allocation issues for large number of DOFs (~1000)](https://github.com/stack-of-tasks/pinocchio/issues/2949) by @RubendeBruin
   - [#2948 [Bug] Possible sign error in beta_alt Taylor expansion for Quaternion overload of log6](https://github.com/stack-of-tasks/pinocchio/issues/2948) by @BeichenZhuo

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 276 days ago, updated 3 days ago, no status
   - Discussed, current priority
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 174 days ago, updated 4 days ago, no status
   - Joris looking into this. Need to investigate.
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 123 days ago, updated 3 days ago, no status
   - Louis to rebase, Joris to check, merge if ok
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 53 days ago, updated 48 days ago, no status
   - Louis to review
- [#884 Fix ContactPatchResult::swapObjects normal and point indexing](https://github.com/coal-library/coal/pull/884) by @rjoomen
   - Created 26 days ago, updated 4 days ago, no status
   - Louis to review, Guilhem update Nix CI
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 20 days ago, updated 13 days ago, no status
   - Louis to review when time allows
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 19 days ago, updated 4 days ago, no status
   - Architectural changes, need to investigate (when time allows)

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 276 days ago, updated 37 days ago, no status
- [#664 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.2](https://github.com/stack-of-tasks/eigenpy/pull/664) by @dependabot[bot]
   - Created 11 days ago, updated 11 days ago, no status
   - Joris to launch

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 726 days ago, updated 375 days ago, status to review
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 134 days ago, updated 132 days ago, no status
   - Jeanne checks it this week
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 117 days ago, updated 2 days ago, no status
   - Joris is investigating, need some checks on memory allocation
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 66 days ago, updated 3 days ago, no status
- [#2943 Adding a constant length constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2943) by @Ipuch
   - Created 16 days ago, updated 2 days ago, no status
   - Joris completed the review, few more checks and should be mergeable

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 276 days ago, updated 33 days ago, no status
- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 20 days ago, updated 20 days ago, no status
   - Lucas to review
- [#478 build(deps): bump JamesIves/github-pages-deploy-action from 4.8.0 to 4.9.0](https://github.com/Simple-Robotics/proxsuite/pull/478) by @dependabot[bot]
   - Created 12 days ago, updated 11 days ago, no status
   - Joris is merging
- [#479 Fix `update()` API for box-constrained dense QPs](https://github.com/Simple-Robotics/proxsuite/pull/479) by @pierfabre
   - Created 11 days ago, updated 11 days ago, no status
   - Lucas to review

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 251 days ago, updated 36 days ago, no status
   - Pending

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#889 Update pixi lockfile](https://github.com/coal-library/coal/pull/889) by @update-pixi-lockfile[bot]
   - Created 12 days ago, merged 5 days ago
- [#880 build(deps): bump actions/setup-python from 6 to 7](https://github.com/coal-library/coal/pull/880) by @dependabot[bot]
   - Created 43 days ago, merged 5 days ago
- [#891 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/coal-library/coal/pull/891) by @jorisv
   - Created 5 days ago, merged 4 days ago

#### STACK-OF-TASKS/EIGENPY

- [#666 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/stack-of-tasks/eigenpy/pull/666) by @j-matheron
   - Created 5 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2947 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/stack-of-tasks/pinocchio/pull/2947) by @jorisv
   - Created 10 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#417 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/Simple-Robotics/aligator/pull/417) by @jorisv
   - Created 5 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#480 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/Simple-Robotics/proxsuite/pull/480) by @j-matheron
   - Created 5 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#69 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/Simple-Robotics/nanoeigenpy/pull/69) by @j-matheron
   - Created 5 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#48 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/Simple-Robotics/LoIK/pull/48) by @jorisv
   - Created 5 days ago, merged 4 days ago



## 2026-09-07

### News

 - [name=PG] Avancées sur le consortium
 - [name=Guilhem] OPEN 1ère phase OK
     - mettre dans la roadmap technique maestro

### Technical discussions

 - [name=Joris] Merge PR jrl-v2 (eigenpy, nanoeigenpy, coal, proxsuite) ?
     - mettre dans la roadmap technique maestro
     - il y aura ensuite pinocchio
     - TODO Guilhem: valider tout ça dans nixpkgs
 - [name=Joris] New contributing.md discussion
 - [name=Joris] Nanobind bindings distribution
     - Pb: besoin de pouvoir diffuser les paquets binaires des bindings python soit avec boost (default) soit nanobind. 
         - besoin que ca soit exclusif (possible d'installer un des deux mais pas les deux)
         - c'est deja gere dans Nix, pas possible encore dans cmeel
     - Joris need to work on Coal 4 release
     - TODO Guilhem: nix + cmeel: paquets -bp / -nb, et le paquet non suffixé est un alias qu’on switchera plus tard
 - [name=Joris] Testing automation tools
     - github queues : no merge commit, no rebase
         - not considered
     - testing mergify

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 266 days ago, updated 27 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 164 days ago, updated 1 days ago, no status
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 113 days ago, updated 109 days ago, no status
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 43 days ago, updated 38 days ago, no status
- [#880 build(deps): bump actions/setup-python from 6 to 7](https://github.com/coal-library/coal/pull/880) by @dependabot[bot]
   - Created 34 days ago, updated 2 days ago, no status
- [#884 Fix ContactPatchResult::swapObjects normal and point indexing](https://github.com/coal-library/coal/pull/884) by @rjoomen
   - Created 16 days ago, updated 1 days ago, no status
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 10 days ago, updated 3 days ago, no status
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 10 days ago, updated 1 days ago, no status
- [#889 Update pixi lockfile](https://github.com/coal-library/coal/pull/889) by @update-pixi-lockfile[bot]
   - Created 2 days ago, updated 2 days ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 266 days ago, updated 27 days ago, no status
- [#664 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.2](https://github.com/stack-of-tasks/eigenpy/pull/664) by @dependabot[bot]
   - Created 2 days ago, updated 1 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 716 days ago, updated 366 days ago, status to review
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 125 days ago, updated 122 days ago, no status
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 108 days ago, updated 32 days ago, no status
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 56 days ago, updated 8 days ago, no status
- [#2943 Adding a constant length constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2943) by @Ipuch
   - Created 6 days ago, updated 6 days ago, no status
   - AI-generated, did follow the rules
   - Joris checking papers on contraints, ongoing review
- [#2947 Improve contributing guide, add an AI-assisted policy and a code of conduct](https://github.com/stack-of-tasks/pinocchio/pull/2947) by @jorisv
   - Created 18 hours ago, updated 20 minutes ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 266 days ago, updated 23 days ago, no status
- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 10 days ago, updated 10 days ago, no status
   - Waiting for Lucas to check this
- [#478 build(deps): bump JamesIves/github-pages-deploy-action from 4.8.0 to 4.9.0](https://github.com/Simple-Robotics/proxsuite/pull/478) by @dependabot[bot]
   - Created 2 days ago, updated 1 days ago, no status
- [#479 Fix `update()` API for box-constrained dense QPs](https://github.com/Simple-Robotics/proxsuite/pull/479) by @pierfabre
   - Created 1 days ago, updated 1 days ago, no status
   - Joris to check with Pierre today

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 241 days ago, updated 26 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#882 Update pixi lockfile](https://github.com/coal-library/coal/pull/882) by @update-pixi-lockfile[bot]
   - Created 34 days ago, merged 6 days ago
- [#881 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/coal-library/coal/pull/881) by @dependabot[bot]
   - Created 34 days ago, merged 6 days ago
- [#888 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.2](https://github.com/coal-library/coal/pull/888) by @dependabot[bot]
   - Created 3 days ago, merged 2 days ago
- [#890 Close the unbalanced diagnostic push in narrowphase.h](https://github.com/coal-library/coal/pull/890) by @rjoomen
   - Created 2 days ago, merged 2 days ago

#### STACK-OF-TASKS/EIGENPY

- [#660 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/660) by @update-pixi-lockfile[bot]
   - Created 34 days ago, merged 6 days ago
- [#661 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/661) by @dependabot[bot]
   - Created 33 days ago, merged 3 days ago
- [#663 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/663) by @update-pixi-lockfile[bot]
   - Created 2 days ago, merged 1 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2940 Fix aligned map comparison with GCC 10](https://github.com/stack-of-tasks/pinocchio/pull/2940) by @tandede
   - Created 10 days ago, merged 3 days ago
- [#2784 Adding a spline joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2784) by @MegMll
   - Created 328 days ago, merged 3 days ago
- [#2934 fix(mjcf): propagate fixed-base root body pos/quat and inertia](https://github.com/stack-of-tasks/pinocchio/pull/2934) by @isaka1022
   - Created 18 days ago, merged 2 days ago
- [#2945 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2945) by @update-pixi-lockfile[bot]
   - Created 3 days ago, merged 2 days ago
- [#2942 bindings/python: add float32 bindings](https://github.com/stack-of-tasks/pinocchio/pull/2942) by @Sergim96
   - Created 6 days ago, merged 1 days ago
- [#2937 Fix GeometryModel::collisionPairMapping not updated on removeGeometryObject](https://github.com/stack-of-tasks/pinocchio/pull/2937) by @benjiiDELPECH
   - Created 13 days ago, merged 17 hours ago
- [#2944 build(deps): bump prefix-dev/setup-pixi from 0.10.1 to 0.10.2](https://github.com/stack-of-tasks/pinocchio/pull/2944) by @dependabot[bot]
   - Created 4 days ago, merged 9 hours ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#415 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/415) by @update-pixi-lockfile[bot]
   - Created 34 days ago, merged 6 days ago
- [#416 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/416) by @update-pixi-lockfile[bot]
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#474 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/474) by @dependabot[bot]
   - Created 33 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#66 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/66) by @update-pixi-lockfile[bot]
   - Created 34 days ago, merged 6 days ago
- [#65 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/Simple-Robotics/nanoeigenpy/pull/65) by @dependabot[bot]
   - Created 34 days ago, merged 4 days ago
- [#67 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.2](https://github.com/Simple-Robotics/nanoeigenpy/pull/67) by @dependabot[bot]
   - Created 3 days ago, merged 3 days ago
- [#68 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/68) by @update-pixi-lockfile[bot]
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#44 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/44) by @update-pixi-lockfile[bot]
   - Created 34 days ago, merged 6 days ago
- [#45 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.1](https://github.com/Simple-Robotics/LoIK/pull/45) by @dependabot[bot]
   - Created 25 days ago, merged 6 days ago
- [#46 build(deps): bump prefix-dev/setup-pixi from 0.10.1 to 0.10.2](https://github.com/Simple-Robotics/LoIK/pull/46) by @dependabot[bot]
   - Created 4 days ago, merged 4 days ago
- [#47 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/47) by @update-pixi-lockfile[bot]
   - Created 2 days ago, merged 2 days ago

## 2026-08-31

### News

 - [name=Pierre-Guillaume] Ongoing discussions with CNRS on the consortium agreement. ATOS and Equans interrested in joining. 

### Technical discussions

 - [name=Pierre-Guillaume] check rights/access/membership for repos, mailing lists
     - github repos: do a reset/cleanup
         - use safesettings to synch for all repos

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2941 [Typo]: french spelling biais has spread instead of bias.](https://github.com/stack-of-tasks/pinocchio/issues/2941) by @Ipuch
       - part of the creation of the backlog
       - long-term issue, will not be solved soon
       - requires alias on new attributes, deprecated the old one, lots of warnings for just a typo

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 262 days ago, updated 23 days ago, no status
   - all is green, ok for Joris, waiting for Guilhem feedback
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 160 days ago, updated 2 days ago, no status
   - Joris will check this later
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 109 days ago, updated 105 days ago, no status
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 39 days ago, updated 34 days ago, no status
   - Joris will check with Louis when he is available
- [#880 build(deps): bump actions/setup-python from 6 to 7](https://github.com/coal-library/coal/pull/880) by @dependabot[bot]
   - Created 29 days ago, updated 2 days ago, no status
- [#884 Fix ContactPatchResult::swapObjects normal and point indexing](https://github.com/coal-library/coal/pull/884) by @rjoomen
   - Created 12 days ago, updated 2 days ago, no status
   - Joris will check with Louis when he is available
- [#885 Fix specialized shape to shape min distance update and enable_signed_distance flag ](https://github.com/coal-library/coal/pull/885) by @mjd3
   - Created 6 days ago, updated 2 days ago, no status
   - Joris will check with Louis when he is available
- [#886 Replace undefined pointer arithmetic in octree b1/b2 with a node handle](https://github.com/coal-library/coal/pull/886) by @rjoomen
   - Created 5 days ago, updated 2 days ago, no status
   - Joris will check with Louis when he is available (seems overkill - to discuss)

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 262 days ago, updated 23 days ago, no status
   - all is green, some comments from Guilhem, to check is mergeable
- [#661 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/661) by @dependabot[bot]
   - Created 29 days ago, updated 2 days ago, no status
   - merging

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 712 days ago, updated 362 days ago, status to review
- [#2784 Adding a spline joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2784) by @MegMll
   - Created 324 days ago, updated 3 days ago, status ready
   - Green, can be merged (but CI is overwhelmed currently because too many PRs0)
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 120 days ago, updated 118 days ago, no status
   - No update, no need ?
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 104 days ago, updated 27 days ago, no status
   - No update
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 52 days ago, updated 4 days ago, no status
   - Almost 90% complete, added benchmarking, examples, ...
   - Finder cmake modules added (mpfr, cppad, ..)
- [#2932 bindings/python: add float32 bindings](https://github.com/stack-of-tasks/pinocchio/pull/2932) by @Sergim96
   - Created 19 days ago, updated 6 days ago, no status
   - Can be closed (PR splitted in 2)
- [#2934 fix(mjcf): propagate fixed-base root body pos/quat and inertia](https://github.com/stack-of-tasks/pinocchio/pull/2934) by @isaka1022
   - Created 14 days ago, updated 2 days ago, no status
   - AI-generated PR / fix from an issue opened by Megane
   - Should be added in AI contributors ?
- [#2937 Fix GeometryModel::collisionPairMapping not updated on removeGeometryObject](https://github.com/stack-of-tasks/pinocchio/pull/2937) by @benjiiDELPECH
   - Created 9 days ago, updated 2 days ago, no status
   - 
- [#2940 Fix aligned map comparison with GCC 10](https://github.com/stack-of-tasks/pinocchio/pull/2940) by @tandede
   - Created 6 days ago, updated 2 days ago, no status
   - Another minimalistic AI agent PR
   - Need to create the section for AI contributors 
- [#2942 bindings/python: add float32 bindings](https://github.com/stack-of-tasks/pinocchio/pull/2942) by @Sergim96
   - Created 2 days ago, updated 2 days ago, no status
- [#2943 Adding a constant length constraint to the constraint collection](https://github.com/stack-of-tasks/pinocchio/pull/2943) by @Ipuch
   - Created 2 days ago, updated 2 days ago, no status
   - Another AI agent, this one with more content, impact constraints so need review also by Louis/Yann
- [#2944 build(deps): bump prefix-dev/setup-pixi from 0.10.1 to 0.10.2](https://github.com/stack-of-tasks/pinocchio/pull/2944) by @dependabot[bot]
   - Created 5 hours ago, updated 5 hours ago, no status
   - To be checked/merged later

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 262 days ago, updated 19 days ago, no status
   - Also green, check with Guilhem if can be merged
- [#477 Fix/dense box i scaled not reset on keep](https://github.com/Simple-Robotics/proxsuite/pull/477) by @FranekStark
   - Created 6 days ago, updated 6 days ago, no status
   - To br discussed with Lucas

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 237 days ago, updated 22 days ago, no status
   - Also green, check with Guilhem if can be merged
- [#65 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/Simple-Robotics/nanoeigenpy/pull/65) by @dependabot[bot]
   - Created 30 days ago, updated 2 days ago, no status
   - Process ongoing 


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#887 nix: update eigenpy cache](https://github.com/coal-library/coal/pull/887) by @nim65s
   - Created 4 days ago, merged 3 days ago
   - Nix maintenance
- [#882 Update pixi lockfile](https://github.com/coal-library/coal/pull/882) by @update-pixi-lockfile[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance
- [#881 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/coal-library/coal/pull/881) by @dependabot[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance

#### STACK-OF-TASKS/EIGENPY

- [#662 Revert "nix: sync submodule"](https://github.com/stack-of-tasks/eigenpy/pull/662) by @nim65s
   - Created 4 days ago, merged 4 days ago
   - maintenance
- [#660 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/660) by @update-pixi-lockfile[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance

#### STACK-OF-TASKS/PINOCCHIO

- [#2928 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2928) by @update-pixi-lockfile[bot]
   - Created 29 days ago, merged 6 days ago
   - maintenance
- [#2933 doc: update "How to install Pinocchio"](https://github.com/stack-of-tasks/pinocchio/pull/2933) by @nim65s
   - Created 17 days ago, merged 5 days ago
   - Doxygen documentation update
- [#2938 Introduced Scalar in Hlog3 to enable codegen](https://github.com/stack-of-tasks/pinocchio/pull/2938) by @cmastalli
   - Created 7 days ago, merged 5 days ago
   - Fix on bindings
- [#2935 example: fixing ellipsoid-joint python example](https://github.com/stack-of-tasks/pinocchio/pull/2935) by @Ipuch
   - Created 10 days ago, merged 4 days ago
   - Fixed an example (try/except in a test that hid the bug)
- [#2939 bindings/python: make bindings scalar-generic](https://github.com/stack-of-tasks/pinocchio/pull/2939) by @Sergim96
   - Created 6 days ago, merged 3 days ago
   - First part of the PR that was split in 2
- [#2936 typo: biais is bias in english](https://github.com/stack-of-tasks/pinocchio/pull/2936) by @Ipuch
   - Created 10 days ago, merged 2 days ago
   - Fixed the typo in doc/readme only 

#### SIMPLE-ROBOTICS/ALIGATOR

- [#415 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/415) by @update-pixi-lockfile[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance

#### SIMPLE-ROBOTICS/PROXSUITE

- [#476 Fix: initialize active_set_up/low in Workspace](https://github.com/Simple-Robotics/proxsuite/pull/476) by @Lucas-Haubert
   - Created 21 days ago, merged 6 days ago
   - Bug due to undefined on first run
- [#475 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/Simple-Robotics/proxsuite/pull/475) by @dependabot[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance
- [#474 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/474) by @dependabot[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#66 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/66) by @update-pixi-lockfile[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance

#### SIMPLE-ROBOTICS/LOIK

- [#44 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/44) by @update-pixi-lockfile[bot]
   - Created 29 days ago, merged 2 days ago
   - maintenance
- [#45 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.1](https://github.com/Simple-Robotics/LoIK/pull/45) by @dependabot[bot]
   - Created 20 days ago, merged 2 days ago
   - maintenance

### PR merged within the week 24-08-2026

nothing

### PR merged within the week 17-08-2026

#### STACK-OF-TASKS/PINOCCHIO

- [#2931 build(deps): bump prefix-dev/setup-pixi from 0.10.0 to 0.10.1](https://github.com/stack-of-tasks/pinocchio/pull/2931) by @dependabot[bot]
   - Created 7 days ago, merged 5 days ago
   - maintenance

### PR merged within the week 10-08-2026

#### STACK-OF-TASKS/PINOCCHIO

- [#2929 Attaching a massless link with a fixed joint changes the parent body's center of mass](https://github.com/stack-of-tasks/pinocchio/pull/2929) by @sugikazu75
   - Created 7 days ago, merged 3 days ago
   - Problem of precision


### PR merged within the week 3-08-2026

#### SIMPLE-ROBOTICS/ALIGATOR

- [#413 Don't test crocoddyl support in release environment](https://github.com/Simple-Robotics/aligator/pull/413) by @jorisv
   - Created 6 days ago, merged 6 days ago
   - Set of fixes so that same version of pinocchio when using both crocodyl and aligator
- [#414 Update crocoddyl version](https://github.com/Simple-Robotics/aligator/pull/414) by @jorisv
   - Created 5 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#473 pyproject: remove [build-system]](https://github.com/Simple-Robotics/proxsuite/pull/473) by @nim65s
   - Created 6 days ago, merged 6 days ago
   - pip release via Cmeel

## 2026-07-27

### News

 - [name=JV] Sortie de aligator 0.19.1
     - Fix avec pinocchio 4
     - Support de la dernière version de FMT
 - [name=PG] ATOS ready to join the consortium
 - [name=GS] candidature OPEN CNRS
     - cmeel windows
     - maestrOS

### Technical discussions

 - [name=GS] Releases
    - Signatures from an identified member should be required
        - Recommandation: explicit list all allowed public keys
        - Recommandation: git tag -s
        - Discussion: signed tarball
            - sign the GH tarball ? need to verify it anyway, so better to generate the tarball ourselves ?
            - is the GH tarball generation reproductible ? potentially could just do the tarball on our side and just publish the signature....to check
            - other tools just generate and publish both the tarball and the signature
        - Setup immutable release
            - https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases
            - prevent the release to be replaced
            - CLI GH to verify signature
        - Discussion: GPG vs SSH keys
            - GPG already configured, can keep this solution

    - Process:
        1. tests:
            - local ?
            - ci ?
            - extended ?
        2. commit chore(s): jrl-release
        3. tag: jrl-release
        4. github release:
            - manual ?
                - lot of work, error prone
            - local ?
                - potential. update script to add the cli, useful if need to upload the signature
            - github actions ? 
                - better, as long as we do not have to upload a signature
            - cost ?
                - GS is already doing many releases, so automating this would be useful/timesaving. JV, only this so automatization is not yet beneficial
            - attack surface, GH actions are increasing the attack surface.


### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 227 days ago, updated 31 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 125 days ago, updated 5 days ago, no status
   - Joris to check this week
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 74 days ago, updated 70 days ago, no status
- [#879 Fix hfield transform](https://github.com/coal-library/coal/pull/879) by @conlain-k
   - Created 4 days ago, updated 4 days ago, no status
   - Stand-by until Louis is back. Joris to reply, say it will be checked later 

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 227 days ago, updated 29 days ago, no status
   - not yet

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 677 days ago, updated 327 days ago, status to review
- [#2784 Adding a spline joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2784) by @MegMll
   - Created 289 days ago, updated 3 days ago, status ready
   - waiting for replies from Megane, Pierre. Just 2 questions remaining but could be merged quickly.
   - CI time for tests on Windows exploding.
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 85 days ago, updated 83 days ago, no status
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 69 days ago, updated 18 days ago, no status
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 17 days ago, updated 2 days ago, no status
   - Advancing quite well (Jeanne) 

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 227 days ago, updated 3 minutes ago, no status
   - Antoine working on it

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 202 days ago, updated 54 days ago, no status

### PR merged within the week

#### STACK-OF-TASKS/PINOCCHIO

- [#2925 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2925) by @dependabot[bot]
   - Created 7 days ago, merged 5 days ago
- [#2927 Improve v3 to v4 deprecation documation](https://github.com/stack-of-tasks/pinocchio/pull/2927) by @jorisv
   - Created 5 days ago, merged 4 days ago
   - Documentation about a member that was deprecated since v1 but never stated. 

#### SIMPLE-ROBOTICS/PROXSUITE

- [#470 dockgen: init](https://github.com/Simple-Robotics/proxsuite/pull/470) by @nim65s
   - Created 24 days ago, merged 6 days ago
- [#469 ROS: update](https://github.com/Simple-Robotics/proxsuite/pull/469) by @nim65s
   - Created 24 days ago, merged 6 days ago
   - Guilhem as the rights now to update proxsuite on ROS. Was not updated to more than a year.

#### SIMPLE-ROBOTICS/LOIK

- [#43 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/Simple-Robotics/LoIK/pull/43) by @dependabot[bot]
   - Created 6 days ago, merged 5 days ago

## 2026-07-20

### News

 - [name=JV] Pinocchio 4.1 release
     - URDF 1.2 support
     - Eigen5 support

### Technical discussions

 - [name=GS] script de release
     - no need to create tarballs anymore with jrl-v2


#### stack-of-tasks/pinocchio
    
 - Items to discuss:
    - #2922 [Feature]: parse collision information in the MJCF by @TheotimeLH

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#472 New ROS release?](https://github.com/Simple-Robotics/proxsuite/issues/472) by @sea-bass

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 220 days ago, updated 24 days ago, no status
   - waiting for AH to come back 
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 118 days ago, updated 20 days ago, no status
   - Joris to check later
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 67 days ago, updated 63 days ago, no status
   - Louis is still busy, Joris waitng for him to be available

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 220 days ago, updated 22 days ago, no status
   - waiting for AH to come back 

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 670 days ago, updated 320 days ago, status to review
- [#2784 Adding a spline joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2784) by @MegMll
   - Created 282 days ago, updated 2 days ago, status to review
   - Major rework on the PR, optimisation/refactoring
   - Scalar OK. Still working on the CASADI part
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 78 days ago, updated 76 days ago, no status
   - No work on it, for later
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 62 days ago, updated 11 days ago, no status
   - No work on it, for later
- [#2923 Port towards jrl-v2](https://github.com/stack-of-tasks/pinocchio/pull/2923) by @j-matheron
   - Created 10 days ago, updated 10 days ago, no status
   - Ongoing work by Jeanne. Remaining work on bindings, scalar options, cmake - another 2 weeks maybe
- [#2925 build(deps): bump tarides/changelog-check-action from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2925) by @dependabot[bot]
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 220 days ago, updated 39 days ago, no status
   - waiting for AH to come back 
- [#469 ROS: update](https://github.com/Simple-Robotics/proxsuite/pull/469) by @nim65s
   - Created 17 days ago, updated 17 days ago, no status
   - Joris to check today, should be short
- [#470 dockgen: init](https://github.com/Simple-Robotics/proxsuite/pull/470) by @nim65s
   - Created 17 days ago, updated 11 days ago, no status
   - Joris to check today, should be short

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 195 days ago, updated 47 days ago, no status
   - waiting for AH to come back 

### PR merged within the week

### PR merged previous week

#### COAL-LIBRARY/COAL

- [#878 [pre-commit.ci] pre-commit autoupdate](https://github.com/coal-library/coal/pull/878) by @pre-commit-ci[bot]
   - Created 6 days ago, merged 5 days ago

#### STACK-OF-TASKS/EIGENPY

- [#659 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/eigenpy/pull/659) by @pre-commit-ci[bot]
   - Created 6 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2919 build(deps): bump prefix-dev/setup-pixi from 0.9.6 to 0.10.0](https://github.com/stack-of-tasks/pinocchio/pull/2919) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago
- [#2915 CMake: dont require mathjax](https://github.com/stack-of-tasks/pinocchio/pull/2915) by @nim65s
   - Created 13 days ago, merged 6 days ago
   - Maybe check mathjax/doxygen offline
- [#2920 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/pinocchio/pull/2920) by @pre-commit-ci[bot]
   - Created 6 days ago, merged 5 days ago
- [#2921 Rewrite changelog before release](https://github.com/stack-of-tasks/pinocchio/pull/2921) by @jorisv
   - Created 5 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#412 Update lockfile to consume pinocchio 4.1](https://github.com/Simple-Robotics/aligator/pull/412) by @j-matheron
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#467 CMake: dont require mathjax](https://github.com/Simple-Robotics/proxsuite/pull/467) by @nim65s
   - Created 13 days ago, merged 6 days ago
   - Same as above
- [#471 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite/pull/471) by @pre-commit-ci[bot]
   - Created 6 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#41 build(deps): bump prefix-dev/setup-pixi from 0.9.6 to 0.10.0](https://github.com/Simple-Robotics/LoIK/pull/41) by @dependabot[bot]
   - Created 6 days ago, merged 6 days ago
- [#42 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/LoIK/pull/42) by @pre-commit-ci[bot]
   - Created 6 days ago, merged 5 days ago

## 2026-07-06

### News

 - [name=Pierre-Guillaume] Successful kick-off. Discussions with Atos, Safran, Cetim.
 - [name=Joris] Release de coal v3.0.4
 - [name=Joris] Release de jrl-cmakemodules 2.1.0

### Technical discussions

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2918 [Feature]: Support static library build](https://github.com/stack-of-tasks/pinocchio/issues/2918) by @j-matheron

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 206 days ago, updated 10 days ago, no status
   - Postponed for August
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 104 days ago, updated 6 days ago, no status
   - To be reviewed after the spline PR
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 53 days ago, updated 49 days ago, no status
   - To be discussed with Louis, later.

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 206 days ago, updated 8 days ago, no status
   - Same as above (check in August)

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 656 days ago, updated 306 days ago, status to review
- [#2784 Adding a spline joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2784) by @MegMll
   - Created 268 days ago, updated 3 days ago, status to review
   - ongoing review
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 64 days ago, updated 62 days ago, no status
   - to be done later
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 48 days ago, updated 2 days ago, no status
   - to be done later
- [#2915 CMake: dont require mathjax](https://github.com/stack-of-tasks/pinocchio/pull/2915) by @nim65s
   - Created 6 days ago, updated 3 days ago, no status
   - cannot reproduce locally
   - to be checked later (wait for JRLv2)
- [#2919 build(deps): bump prefix-dev/setup-pixi from 0.9.6 to 0.10.0](https://github.com/stack-of-tasks/pinocchio/pull/2919) by @dependabot[bot]
   - Created 5 hours ago, updated 5 hours ago, no status
   - merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 206 days ago, updated 25 days ago, no status
   - same as above
- [#467 CMake: dont require mathjax](https://github.com/Simple-Robotics/proxsuite/pull/467) by @nim65s
   - Created 6 days ago, updated 3 days ago, no status
   - same as above
- [#469 ROS: update](https://github.com/Simple-Robotics/proxsuite/pull/469) by @nim65s
   - Created 3 days ago, updated 3 days ago, no status
   - CI is red, to be checked
- [#470 dockgen: init](https://github.com/Simple-Robotics/proxsuite/pull/470) by @nim65s
   - Created 3 days ago, updated 2 days ago, no status
   - can be merged

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 181 days ago, updated 33 days ago, no status
   - same as above

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#871 Merge tag 'v3.0.4' into devel](https://github.com/coal-library/coal/pull/871) by @nim65s
   - Created 6 days ago, merged 5 days ago
- [#872 Improve pixi build version management](https://github.com/coal-library/coal/pull/872) by @jorisv
   - Created 5 days ago, merged 5 days ago
   - Simple does not depend of a version but directly from a commit on Pinocchio (dependency)
   - Issue in Pixy build : how to solve use Python * and not Python with lower/upper bound
- [#877 flake.lock: Update](https://github.com/coal-library/coal/pull/877) by @nim65s
   - Created 4 days ago, merged 4 days ago
- [#875 build(deps): bump prefix-dev/setup-pixi from 0.9.6 to 0.10.0](https://github.com/coal-library/coal/pull/875) by @dependabot[bot]
   - Created 4 days ago, merged 4 days ago
- [#873 build(deps): bump actions/checkout from 6 to 7](https://github.com/coal-library/coal/pull/873) by @dependabot[bot]
   - Created 4 days ago, merged 4 days ago
- [#874 build(deps): bump actions/cache from 5 to 6](https://github.com/coal-library/coal/pull/874) by @dependabot[bot]
   - Created 4 days ago, merged 3 days ago
- [#876 Update pixi lockfile](https://github.com/coal-library/coal/pull/876) by @update-pixi-lockfile[bot]
   - Created 4 days ago, merged 3 days ago

#### STACK-OF-TASKS/EIGENPY

- [#654 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/654) by @nim65s
   - Created 5 days ago, merged 4 days ago
- [#655 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/655) by @update-pixi-lockfile[bot]
   - Created 4 days ago, merged 4 days ago
- [#658 build(deps): bump actions/cache from 5 to 6](https://github.com/stack-of-tasks/eigenpy/pull/658) by @dependabot[bot]
   - Created 4 days ago, merged 3 days ago
- [#657 build(deps): bump prefix-dev/setup-pixi from 0.9.6 to 0.10.0](https://github.com/stack-of-tasks/eigenpy/pull/657) by @dependabot[bot]
   - Created 4 days ago, merged 3 days ago
- [#656 build(deps): bump actions/checkout from 6 to 7](https://github.com/stack-of-tasks/eigenpy/pull/656) by @dependabot[bot]
   - Created 4 days ago, merged 3 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2886 Eigen 5 support](https://github.com/stack-of-tasks/pinocchio/pull/2886) by @jorisv
   - Created 54 days ago, merged 5 days ago
   - On Windows, specific flag needed to be set for compilation. 
- [#2914 build(deps): bump actions/cache from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2914) by @dependabot[bot]
   - Created 7 days ago, merged 5 days ago
- [#2909 Topic/urdf 1.2](https://github.com/stack-of-tasks/pinocchio/pull/2909) by @j-matheron
   - Created 18 days ago, merged 4 days ago
   - Support both for 1.1 (capsules) and 1.2 (joint limits)
- [#2900 fix: use portable Windows detection macro for compilation on MSVC](https://github.com/stack-of-tasks/pinocchio/pull/2900) by @onurtuncer
   - Created 33 days ago, merged 2 days ago
   - Merged part of PR, another issue wrt static build

#### SIMPLE-ROBOTICS/ALIGATOR

- [#411 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/411) by @update-pixi-lockfile[bot]
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#468 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/468) by @dependabot[bot]
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#61 build(deps): bump actions/cache from 5 to 6](https://github.com/Simple-Robotics/nanoeigenpy/pull/61) by @dependabot[bot]
   - Created 5 days ago, merged 4 days ago
- [#63 build(deps): bump prefix-dev/setup-pixi from 0.9.6 to 0.10.0](https://github.com/Simple-Robotics/nanoeigenpy/pull/63) by @dependabot[bot]
   - Created 5 days ago, merged 4 days ago
- [#62 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/nanoeigenpy/pull/62) by @dependabot[bot]
   - Created 5 days ago, merged 3 days ago
- [#64 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/64) by @update-pixi-lockfile[bot]
   - Created 4 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#39 build(deps): bump actions/cache from 5 to 6](https://github.com/Simple-Robotics/LoIK/pull/39) by @dependabot[bot]
   - Created 6 days ago, merged 6 days ago
- [#40 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/40) by @update-pixi-lockfile[bot]
   - Created 4 days ago, merged 4 days ago


## 2026-06-29

### News

- Candlewick project not in simple robotics anymore -> transferred to Wilson
    
### Technical discussions

- SaveSettings : tools for synchronizing Github settings (developped by GH), discussions beween Hugo and Joris on that.

#### coal-library/coal

 - Items to discuss:
   - [#870 BVH_AABB not support multi-threading](https://github.com/coal-library/coal/issues/870) by @hazidh
       - message sent to Louis
   - [#868 C++17 :  Remove dependency to boost::filesystem](https://github.com/coal-library/coal/issues/868) by @nicolasWDC
       - to be considered for Coal v4 (current timeline : end of the year)
 
#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2913 [Feature]: Remove urdfdom < 6 capsule workaround](https://github.com/stack-of-tasks/pinocchio/issues/2913) by @jorisv
       - just a note wrt urdfdom v1.2 (xml)
           - hack v1 - cylinder + parameter => capsule
       - may take a few years for urdfdom v1.2 (xml) becomes minimal, libversion 6
       - end of life for Jazzy is 2029
       - set in issue

#### simple-robotics/aligator

 - Items to discuss:
   - [#410 [Bug]: mpc-cycle test is deactivated while eigen5 support is not merged in pinocchio](https://github.com/Simple-Robotics/aligator/issues/410) by @j-matheron
       - issue of last week, but in aligator 
       - need to wait for next release of pinocchio
   - [#409 [Bug]: test-mpc.py is deactivated until timeout is fixed](https://github.com/Simple-Robotics/aligator/issues/409) by @j-matheron
       - issue of last week, but in aligator 
       - issue created, test desactivated, need to track for later

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 199 days ago, updated 3 days ago, no status
   - Wait for release of conda package of jrl v2
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 97 days ago, updated 23 days ago, no status
   - Standby, Joris need to discuss with Louis
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 46 days ago, updated 42 days ago, no status
   - Standby, Joris need to discuss with Louis

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 199 days ago, updated 1 days ago, no status
   - same as above

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 649 days ago, updated 299 days ago, status to review
   - standby, Joris on other PRs
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 57 days ago, updated 55 days ago, no status
   - standby, Joris on other PRs
- [#2886 Eigen 5 support](https://github.com/stack-of-tasks/pinocchio/pull/2886) by @jorisv
   - Created 47 days ago, updated 5 days ago, no status
   - No PCH, CI on Windows too slow/long
   - Running on local VM, uncovered a problem. One file is very slow to compile. Crashes.
   - Need to investigate, checking compilation flags on this specific file. Compile in Debug mode is fine (10seconds), not in Release mode (23minutes).
   - Using Build Insights - failed
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 41 days ago, updated 16 days ago, no status
   - standby, Joris on other PRs
- [#2900 fix: use portable Windows detection macro for compilation on MSVC](https://github.com/stack-of-tasks/pinocchio/pull/2900) by @onurtuncer
   - Created 26 days ago, updated 19 days ago, no status
   - standby, Joris on other PRs => Jeanne to take care of it
- [#2909 Topic/urdf 1.2](https://github.com/stack-of-tasks/pinocchio/pull/2909) by @j-matheron
   - Created 11 days ago, updated 3 days ago, no status
   - Waiting for Eigen5 merge
   - urdfdom6 depends on eigen5 now ? to check 
- [#2914 build(deps): bump actions/cache from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2914) by @dependabot[bot]
   - Created 5 hours ago, updated 5 hours ago, no status
   - to check before merge

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 199 days ago, updated 18 days ago, no status
   - same as above

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 174 days ago, updated 26 days ago, no status
   - same as above

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#869 Declare boost needed components](https://github.com/coal-library/coal/pull/869) by @jorisv
   - Created 5 days ago, merged 5 days ago
   - Release patch of Coal - Guilhem to do when possible

#### STACK-OF-TASKS/PINOCCHIO

- [#2912 build(deps): bump actions/checkout from 6 to 7](https://github.com/stack-of-tasks/pinocchio/pull/2912) by @dependabot[bot]
   - Created 7 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#408 Topic/fix update pixi](https://github.com/Simple-Robotics/aligator/pull/408) by @j-matheron
   - Created 17 days ago, merged 5 days ago
   - Aligator moved fully to Pin4
   - Lib updates (fmt) 
   - Different environments between Pin4 and Pin3.9

#### SIMPLE-ROBOTICS/LOIK

- [#38 build(deps): bump actions/checkout from 6 to 7](https://github.com/Simple-Robotics/LoIK/pull/38) by @dependabot[bot]
   - Created 6 days ago, merged 5 days ago


## 2026-06-22

### News

 - [name=Pierre-Guillaume] presentation technique pour le kick-off ? (presentations ou table-ronde ?)
     - table ronde - courte presentation au debut sur differents sujets pour alncer la discussion
     - participants : Guilhem, Hugo, Antoine, Joris

### Technical discussions

 - [name=Joris] JRL CMake module v2
     - issue with pyproject.toml
         - relatives project to check
     - CMEEL workflow stays standard
     - Joris to merge
     - Order for the rest of the projects ?
         - no specific order
         - should be merged
     - Should the build system be in the project itself ?
         - need to check pros and cons 
         - need to manage dependencies between projects, version pinning



#### coal-library/coal

 - Items to discuss:
   - [#867 CMakeLists: Missing "COMPONENTS" in ADD_PROJECT_DEPENDENCY(Boost REQUIRED serializiation filesystem)](https://github.com/coal-library/coal/issues/867) by @michheusser
       - patch for next minor release ?
       - maintenance branch
       - Joris to do the PR

#### stack-of-tasks/pinocchio

 - Items to discuss:
- [#2911 [Bug]: test-mpc.py is deactivated until timeout is fixed](https://github.com/stack-of-tasks/pinocchio/issues/2911) by @j-matheron
    - assert wrongly defined - fixed in devel of pinocchio - need to wait for the next release
    - test disabled for now
- [#2910 [Bug]: mpc-cycle test is deactivated while eigen5 support is not merged in pinocchio](https://github.com/stack-of-tasks/pinocchio/issues/2910) by @j-matheron
- [#2908 [Feature]: Define Joint Spline behaviour outside of its bounds](https://github.com/stack-of-tasks/pinocchio/issues/2908) by @MegMll
    - issue with b-spline only defined in fixed interval, not everywhere

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 192 days ago, updated 11 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 90 days ago, updated 16 days ago, no status
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 39 days ago, updated 35 days ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 192 days ago, updated 19 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 642 days ago, updated 292 days ago, status to review
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 50 days ago, updated 48 days ago, no status
- [#2886 Eigen 5 support](https://github.com/stack-of-tasks/pinocchio/pull/2886) by @jorisv
   - Created 40 days ago, updated 2 days ago, no status
   - fixed issue with Mac Intel - related to option for smaller build
   - Sill issue with PCH on Windows - compile time on CI is exploding (over 6hours) - breaks
   - Need to investigate the error - maybe memory exhausted ?
   - Joris to check with Antoine
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 34 days ago, updated 9 days ago, no status
   - No update
- [#2900 fix: use portable Windows detection macro for compilation on MSVC](https://github.com/stack-of-tasks/pinocchio/pull/2900) by @onurtuncer
   - Created 19 days ago, updated 12 days ago, no status
   - Joris to work on this once eigen5 merged
- [#2909 Topic/urdf 1.2](https://github.com/stack-of-tasks/pinocchio/pull/2909) by @j-matheron
   - Created 4 days ago, updated 2 days ago, no status
   - Need to wait for eigen5 merge also.
- [#2912 build(deps): bump actions/checkout from 6 to 7](https://github.com/stack-of-tasks/pinocchio/pull/2912) by @dependabot[bot]
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#408 Topic/fix update pixi](https://github.com/Simple-Robotics/aligator/pull/408) by @j-matheron
   - Created 10 days ago, updated 4 days ago, no status
   - Some tests deactiveted
   - Can be merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 192 days ago, updated 11 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 167 days ago, updated 19 days ago, no status

### PR merged within the week

NONE

## 2026-06-15

### News

 - [name=Hugo] QuantStack: *[Compute!](https://compute.events/)* new formula of PyData
     - Possible event for new years
     - ROSConFR could be a good match for Pinocchio

### Technical discussions

 - [name=Hugo] Module for Lie algebra: Yann de Montmarin could be a good reviewer. Transformation, quaternions, special articulations are using it in Pinocchio. SOFA module used for Cosserat beam and soon shell models
- Saving GitHub settings
    - reset rights on all repos to few available core-devs
    - then, when needed and progressively/on-demand add other accesses
    - Joris will start working on it

#### coal-library/coal

 - Items to discuss:
   - [#866 Policy CMP0167 is not set](https://github.com/coal-library/coal/issues/866) by @christophfroehlich
       - Joris replied already that JRL v2 is going to solve this

#### stack-of-tasks/eigenpy

 - Items to discuss:
   - [#653 Policy CMP0167 is not set](https://github.com/stack-of-tasks/eigenpy/issues/653) by @christophfroehlich
       - See  [#866](https://github.com/coal-library/coal/issues/866)

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2906 Policy CMP0167 is not set](https://github.com/stack-of-tasks/pinocchio/issues/2906) by @christophfroehlich
       - See  [#866](https://github.com/coal-library/coal/issues/866)

#### simple-robotics/nanoeigenpy

 - Items to discuss:
   - [#60 Support for custom numeric types?](https://github.com/Simple-Robotics/nanoeigenpy/issues/60) by @ofloveandhate
       - Using custom eigen types, raised a bug in eigenpy. Joris replied that swithing towards nanobind and that she could open a PR to avoid reimplementing in nanoeigenpy

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 185 days ago, updated 4 days ago, no status
   - Antoine will be working on it
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 83 days ago, updated 9 days ago, no status
   - Joris is going to review it (review the architecture proposal)
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 32 days ago, updated 28 days ago, no status
   - Pending feedback from Louis (is there anything else to implement)


#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 185 days ago, updated 12 days ago, no status
- [#370 custom numeric type: Example and two bugfixes](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - See [#60](https://github.com/Simple-Robotics/nanoeigenpy/issues/60)
   

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 635 days ago, updated 285 days ago, status to review
   - In stack for review for Joris
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 43 days ago, updated 41 days ago, no status
   - In stack for review for Joris
- [#2886 Eigen 5 support](https://github.com/stack-of-tasks/pinocchio/pull/2886) by @jorisv
   - Created 33 days ago, updated 3 days ago, no status
   - PCH under Windows not working and CI slow running
   - MacOS-Intel case in debug show bindings disappearing
   - [name=Guilhem] possibly notify it as a know issue, to be fixed later (not spending too much time on it)
   - Joris proposes a CMake option to activate PCH, since we rather use ccache
- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 27 days ago, updated 1 days ago, no status
   - Same, in stack for review for Joris (check Eigen errors)
- [#2900 fix: use portable Windows detection macro for compilation on MSVC](https://github.com/stack-of-tasks/pinocchio/pull/2900) by @onurtuncer
   - Created 12 days ago, updated 5 days ago, no status
   - Fix an unreliable macro for MSVC, PR author accepted to let core-devs do the changes


#### SIMPLE-ROBOTICS/ALIGATOR

- [#406 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/406) by @update-pixi-lockfile[bot]
   - Created 13 days ago, updated 10 days ago, no status
   - Unit tests failing (random MPC test + another on constraints)
   - Under investigation by Jeanne
   - To be closed in favor of [#408](https://github.com/Simple-Robotics/aligator/pull/408)
- [#408 Topic/fix update pixi](https://github.com/Simple-Robotics/aligator/pull/408) by @j-matheron
   - Created 3 days ago, updated 3 days ago, no status
   - Same as previous (fork of the PR)


#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 185 days ago, updated 4 days ago, no status
   - Wait for the merge JRL v2 CMake


#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 160 days ago, updated 12 days ago, no status
   - Wait for the merge JRL v2 CMake





### PR merged within the week

#### COAL-LIBRARY/COAL

- [#865 Use VS2022 in CI](https://github.com/coal-library/coal/pull/865) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - For stability, it's better to use VS2022. All projects now have the specification for GitHub CI
   - Future PR upcoming to support VS2026 on all projects

#### STACK-OF-TASKS/EIGENPY

- [#652 Use VS2022 in CI](https://github.com/stack-of-tasks/eigenpy/pull/652) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Same as [#865](https://github.com/coal-library/coal/pull/865)

#### STACK-OF-TASKS/PINOCCHIO

- [#2904 build(deps): bump ros-industrial/industrial_ci from c553397753252d630e88e7e91aa69c6c8a478ee0 to 125164b9f1883cdf1858897a7146d1bebf2be5c6](https://github.com/stack-of-tasks/pinocchio/pull/2904) by @dependabot[bot]
   - Created 7 days ago, merged 6 days ago
   - Dependabot maintenance
- [#2905 Use VS2022 in CI](https://github.com/stack-of-tasks/pinocchio/pull/2905) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Same as [#865](https://github.com/coal-library/coal/pull/865)
- [#2907 Fix dangling-reference warning](https://github.com/stack-of-tasks/pinocchio/pull/2907) by @jorisv
   - Created 3 days ago, merged 2 days ago
   - Heavy model copy (dynamic allocation) fixed by Justin but generating a warning (unreference temp variable)

#### SIMPLE-ROBOTICS/ALIGATOR

- [#407 Update pixi.lock gitattributes](https://github.com/Simple-Robotics/aligator/pull/407) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Ref: [#865](https://github.com/coal-library/coal/pull/865)

#### SIMPLE-ROBOTICS/PROXSUITE

- [#466 Use VS2022 in CI](https://github.com/Simple-Robotics/proxsuite/pull/466) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Same as [#865](https://github.com/coal-library/coal/pull/865)

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#59 Use VS2022 in CI](https://github.com/Simple-Robotics/nanoeigenpy/pull/59) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Same as [#865](https://github.com/coal-library/coal/pull/865)

#### SIMPLE-ROBOTICS/LOIK

- [#37 Use VS2022 in CI](https://github.com/Simple-Robotics/LoIK/pull/37) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Same as [#865](https://github.com/coal-library/coal/pull/865)

#### SIMPLE-ROBOTICS/PYCPPAD

- [#44 Use VS2022 in CI](https://github.com/Simple-Robotics/pycppad/pull/44) by @jorisv
   - Created 4 days ago, merged 4 days ago
   - Same as [#865](https://github.com/coal-library/coal/pull/865)

## 2026-06-08

### News

 - [name=JV] Eigenpy 3.13.0 Release
 - [name=GS] example-robot-data 5.0.0

### Technical discussions

 - [name=JV] Présentation safe-settings
 - [name=JM] Kanban Presentation
 - [name=GS] URML https://github.com/stack-of-tasks/pinocchio/discussions/2902
     - Check with Justin
     - JV: Answear

#### stack-of-tasks/eigenpy

 - Items to discuss:
   - [#651 Conan recipe](https://github.com/stack-of-tasks/eigenpy/issues/651) by @nicolasWDC
        - ref https://github.com/coal-library/coal/issues/620
        
#### simple-robotics/proxsuite

 - Items to discuss:
   - [#465 Don't set KMP_DUPLICATE_LIB_OK environment variable in `__init__.py`](https://github.com/Simple-Robotics/proxsuite/issues/465) by @jorisv

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794) by @ahoarau
   - Created 178 days ago, updated 5 days ago, no status
   - Issue dos2unix: Use pre-commit to prevent this

- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822) by @rjoomen
   - Created 76 days ago, updated 2 days ago, no status

- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858) by @lmontaut
   - Created 25 days ago, updated 21 days ago, no status

#### STACK-OF-TASKS/EIGENPY


- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612) by @ahoarau
   - Created 178 days ago, updated 5 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421) by @Cfather
   - Created 628 days ago, updated 278 days ago, status to review

- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880) by @nim65s
   - Created 36 days ago, updated 34 days ago, no status

- [#2886 Eigen 5 support](https://github.com/stack-of-tasks/pinocchio/pull/2886) by @jorisv
   - Created 26 days ago, updated 2 days ago, no status

- [#2891 Topic/aba second order derivatives](https://github.com/stack-of-tasks/pinocchio/pull/2891) by @shubhamsingh91
   - Created 20 days ago, updated 15 days ago, no status

- [#2900 fix: use portable Windows detection macro for compilation on MSVC](https://github.com/stack-of-tasks/pinocchio/pull/2900) by @onurtuncer
   - Created 5 days ago, updated 5 days ago, no status
   - Add a guard in C++ to prevent build issues

- [#2904 build(deps): bump ros-industrial/industrial_ci from c553397753252d630e88e7e91aa69c6c8a478ee0 to 125164b9f1883cdf1858897a7146d1bebf2be5c6](https://github.com/stack-of-tasks/pinocchio/pull/2904) by @dependabot[bot]
   - Created 5 hours ago, updated 5 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR


- [#406 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/406) by @update-pixi-lockfile[bot]
   - Created 6 days ago, updated 3 days ago, no status
   - Declare example-robot-data-loaders coal-python dependency in nix

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437) by @ahoarau
   - Created 178 days ago, updated 5 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40) by @ahoarau
   - Created 153 days ago, updated 5 days ago, no status

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#111 feat: base-color texture support for DAE meshes](https://github.com/Simple-Robotics/candlewick/pull/111) by @vklemm
   - Created 69 days ago, updated 55 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#860 collision-data: fix disp in QueryRequest](https://github.com/coal-library/coal/pull/860) by @lmontaut
   - Created 19 days ago, merged 19 days ago
- [#862 Update pixi lockfile](https://github.com/coal-library/coal/pull/862) by @update-pixi-lockfile[bot]
   - Created 6 days ago, merged 6 days ago
- [#864 build(deps): bump prefix-dev/setup-pixi from 0.9.5 to 0.9.6](https://github.com/coal-library/coal/pull/864) by @dependabot[bot]
   - Created 6 days ago, merged 5 days ago
- [#863 build(deps): bump ros-industrial/industrial_ci from f3c2dc8b4a9e6215f9c00f83e86ca0692970f81d to 125164b9f1883cdf1858897a7146d1bebf2be5c6](https://github.com/coal-library/coal/pull/863) by @dependabot[bot]
   - Created 6 days ago, merged 5 days ago

#### STACK-OF-TASKS/EIGENPY

- [#645 Update jrl-cmake module](https://github.com/stack-of-tasks/eigenpy/pull/645) by @jorisv
   - Created 20 days ago, merged 20 days ago
- [#647 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/647) by @update-pixi-lockfile[bot]
   - Created 6 days ago, merged 6 days ago
- [#648 generate pypa metadata](https://github.com/stack-of-tasks/eigenpy/pull/648) by @nim65s
   - Created 6 days ago, merged 4 days ago
- [#650 build(deps): bump prefix-dev/setup-pixi from 0.9.5 to 0.9.6](https://github.com/stack-of-tasks/eigenpy/pull/650) by @dependabot[bot]
   - Created 4 days ago, merged 3 days ago
- [#649 build(deps): bump ros-industrial/industrial_ci from f3c2dc8b4a9e6215f9c00f83e86ca0692970f81d to 125164b9f1883cdf1858897a7146d1bebf2be5c6](https://github.com/stack-of-tasks/eigenpy/pull/649) by @dependabot[bot]
   - Created 4 days ago, merged 3 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2890 Fix build issue with g++ 12](https://github.com/stack-of-tasks/pinocchio/pull/2890) by @jorisv
   - Created 20 days ago, merged 19 days ago
- [#2894 build(deps): bump prefix-dev/setup-pixi from 0.9.5 to 0.9.6](https://github.com/stack-of-tasks/pinocchio/pull/2894) by @dependabot[bot]
   - Created 14 days ago, merged 12 days ago
- [#2895 Add ROS 2 Lyrical badge and update Rolling badge to point to Ubuntu Resolute](https://github.com/stack-of-tasks/pinocchio/pull/2895) by @sea-bass
   - Created 14 days ago, merged 10 days ago
- [#2897 Fix the useless copy of Model in Python checkers](https://github.com/stack-of-tasks/pinocchio/pull/2897) by @jcarpent
   - Created 7 days ago, merged 6 days ago
- [#2878 viser: apply < mesh scale> to vertices instead of translation](https://github.com/stack-of-tasks/pinocchio/pull/2878) by @tingfan
   - Created 42 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#56 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/56) by @update-pixi-lockfile[bot]
   - Created 6 days ago, merged 6 days ago
- [#57 build(deps): bump prefix-dev/setup-pixi from 0.9.5 to 0.9.6](https://github.com/Simple-Robotics/nanoeigenpy/pull/57) by @dependabot[bot]
    - Created 6 days ago, merged 5 days ago
- [#58 build(deps): bump ros-industrial/industrial_ci from c553397753252d630e88e7e91aa69c6c8a478ee0 to 125164b9f1883cdf1858897a7146d1bebf2be5c6](https://github.com/Simple-Robotics/nanoeigenpy/pull/58) by @dependabot[bot]
   - Created 6 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#35 build(deps): bump prefix-dev/setup-pixi from 0.9.5 to 0.9.6](https://github.com/Simple-Robotics/LoIK/pull/35) by @dependabot[bot]
   - Created 13 days ago, merged 12 days ago
- [#36 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/36) by @update-pixi-lockfile[bot]
   - Created 6 days ago, merged 6 days ago

## 2026-05-18

### News

 - [name=Joris Vaillant] Release de proxsuite 0.7.3

### Technical discussions

 - [name=Pierre-Guillaume] Again, discussions on AI tools. 
     - As an admin in Simple-Robotics, got a message telling me that the GitHub App Claude was requesting additional access to the organization. 
     - Turns out Claude had been enabled for Aligator and Candlewick 7 months ago, and disabled by Justin back in March.
     - An app may be installed at some point with specific permissions (that are ok at that time), but then after some time it may not be ok anymore or the app my ask for more invasive permissions that are not ok (I dont claim its the case here). 
     - So its a nice reminder about tools/apps that have been enabled, and our policy wrt managing them.
     - Also, how to be consistent across GitHub organizations ?
     - Discussion
         - Ask Wilson about the current need. Uninstall unless really needed
             - Policy is against AI generated PR, so Claude should not be installed
         - Need to revise admin rights on all the organizations
             - review who has rights to install app, find a common policy for Maestro, and also have some tools to verify this policy is fine.
             - do this summer, check if other orgs already have these policies/scripts
             - Joris to setup a meeting on this, in July after the KO.
 - [name=Pierre-Guillaume] Problemes de perfomance avec Viser ?
     - pb de lab dans viser avec des mesh complexes ?
     - est-ce que les pb de lags sont lies a la faocn de l'utiliser
         - pb dans des scenes complexes (ex. benchmark HPP avec une cuisine complexe, tiroirs, et HRP2 etc), pb egalement avec la facon d'updater l'affichage, mais il y a eu une PR pour ameliorer, mais voir si ca ameliore vraiment.
         - rerun est une boite privée donc pb qvec alignement des besoins/roadmap, viser est ok
         - widget pour rejouer. actuellement widget HPP. Comment factoriser ?
         - Stagiaire au LAAS sur viser sur GUI/widgets.
             - retours viser et utilisation en C++ ? pas encore
         - rerun
             - meme si boite privee, c'est open-source. est-ce qu'il manque des choses vraiment cruciaux - feature rosbag est vraiment bien. mais besoin d'avoir des interactions en temps-reel, interfacer (rerun plutot logger ?).
 - [name=Guilhem] boost 1.91 is fine
     - followup from previous week discussion (false alert)
 - [name=Guilhem] release eigenpy ?
     - we have many releases on the other software, should we do also one for eigenpy
     - yes, will be a minor one (3.13)
     - Joris to do later today

#### coal-library/coal

 - Items to discuss:
   - [#857 Triangle-mesh broadphase ~1.8× slower than FCL 0.6.1; precision and linkage ruled out`](https://github.com/coal-library/coal/issues/857)
   - Recap
       - coal has lots of features. Known issue that BVH (cloud points) are not optimized
       - many messages recently that this part of coal is slow
       - Indeed coal slower than fcl on this benchmark. 4 days of work to match the performance of FCL
       - issue that the specialization was in Coal (2-3 years ago). Was difficult to have both the specialized and generic algo. This specialization (for triangle-triangle) was removed. 
           - that was seen as a corner/specific case, but feedback from community 
       - Now its back. Need to check the performances on all the architectures.
           - Still it introduces complexity in the code
       - Linked to the AI generated PR from Davide Faconde.
           - only 2% of it really useful
       - Should the author of a AI/Claude generated PR be acknowledged ?
           - the problem was know, but it helped getting.
           - have a section about AI-assisted contributors ?
           - should not discourage contributors
           - put a thanks/ack in the changelog "thanks for the report" but not in the authors.

#### stack-of-tasks/pinocchio

- Items to discuss:
   - [#2887 [Bug]: Build fails on debian12](https://github.com/stack-of-tasks/pinocchio/issues/2887)
       - check static alert ?
       - Joris to check
   - [#2885 test cpp serialization fail in macos full, but pass in macos split](https://github.com/stack-of-tasks/pinocchio/issues/2885)
       - could be linked to compilation flags ?
       - happens also on Linux/Mandy (Louis). check Clang 

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 157 days ago, updated 4 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822)
   - Created 55 days ago, updated 9 days ago, no status
- [#858 Improve the performances of BVH-BVH collision detection](https://github.com/coal-library/coal/pull/858)
   - Created 4 days ago, updated 19 hours ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 157 days ago, updated 6 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 607 days ago, updated 257 days ago, status to review
- [#2878 viser: apply < mesh scale> to vertices instead of translation](https://github.com/stack-of-tasks/pinocchio/pull/2878)
   - Created 21 days ago, updated 5 days ago, no status
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880)
   - Created 15 days ago, updated 13 days ago, no status
- [#2886 Eigen 5 support](https://github.com/stack-of-tasks/pinocchio/pull/2886)
   - Created 5 days ago, updated 5 days ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 157 days ago, updated 6 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 132 days ago, updated 6 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#856 Collision data: fix equality operator](https://github.com/coal-library/coal/pull/856)
   - Created 8 days ago, merged 6 days ago
- [#859 Enhance equal operator](https://github.com/coal-library/coal/pull/859)
   - Created 4 days ago, merged 19 hours ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2882 nix: switch to flakoboros](https://github.com/stack-of-tasks/pinocchio/pull/2882)
   - Created 13 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#461 Fix invalid escape sequences in qplayer docstring](https://github.com/Simple-Robotics/proxsuite/pull/461)
   - Created 8 days ago, merged 6 days ago
- [#463 Don't release to PyPI anymore](https://github.com/Simple-Robotics/proxsuite/pull/463)
   - Created 6 days ago, merged 6 days ago

## 2026-05-11

### Technical discussions

 - [name=Guilhem] boost 1.91 breaks eigenpy
     - issue with finding boost python
     - a solution could be to merge jrl-cmake-module-v2
     - work on this in June
     - make a note somewhere so that users are aware
 - [name=Guilhem] cmake: generate pyproject.toml metadata
     - merged external PR with script: [LINK](https://github.com/conda-forge/pinocchio-feedstock/blob/main/recipe/install_pin_dist_info.py)
     - Reference Python: https://packaging.python.org/en/latest/specifications/recording-installed-packages/
     - Generalize
     - Just have the pyproject.toml with minimal info (to avoid building fron this info)
         - authors, name, ... but not dependencies/builders
         - need a small change in the CMake (need to update jrl-cmkae v1, then update v2)
- [name=Antoine] Proxsuite: Refactoring de Sarah
    - Discuter avec elle pour valider le contenu du refactoring

#### stack-of-tasks/eigenpy

 - Items to discuss:
   - [#644 Package does not build on RHEL 8 on ROS buildfarm](https://github.com/stack-of-tasks/eigenpy/issues/644)
       - Issue with eigen 3.3.4 while on our side v3.4 minimum set
       - RHEL 8 to be maintained longer, until may 27
       - Should the consortium maintain this ? Only if paying contributions (people pay for for RHEL 8, this should not incur maintenance work on our side by default)
       - We maintain Ubuntu LTS 


#### simple-robotics/proxsuite

 - Items to discuss:
   - [#459 Python 3.14 wheels](https://github.com/Simple-Robotics/proxsuite/issues/459)
       - Fabian worked on this, CI launched, but no upload
       - Conda/OSX issue
       - Need to wait for a minor release, using Guilhem release script
       - Joris to check/work on this issue 
   - [#458 Python import error due to docstring formatting issue](https://github.com/Simple-Robotics/proxsuite/issues/458)
       - PR by Fabian to fix the issue
   - [#456 `proxsuite 0.7.2` macOS wheel has unresolvable `@rpath/libc++.1.dylib` — RPATH points to the GH Actions runner that built it](https://github.com/Simple-Robotics/proxsuite/issues/456)
       - to be fixed in the new version (the bad packages will still be there)

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 150 days ago, updated 11 days ago, no status
   - Some new tests for jrl-cmake-v2
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822)
   - Created 48 days ago, updated 2 days ago, no status
   - oris need some time to investigate (wrt performance/api changes)
- [#839 build: enable native SIMD flags and no-interposition link for performance](https://github.com/coal-library/coal/pull/839)
   - Created 10 days ago, updated 10 days ago, no status
- [#840 perf: specialize RSS rectangle distance outputs](https://github.com/coal-library/coal/pull/840)
   - Created 10 days ago, updated 10 days ago, no status
- [#841 perf: devirtualize BVH traversal via templated collide/distance overloads](https://github.com/coal-library/coal/pull/841)
   - Created 10 days ago, updated 10 days ago, no status
- [#842 perf: optimize oriented BV traversal (precompute transform, early exits)](https://github.com/coal-library/coal/pull/842)
   - Created 10 days ago, updated 10 days ago, no status
- [#843 perf: hoist GJKSolver out of mesh leaf-collision path](https://github.com/coal-library/coal/pull/843)
   - Created 10 days ago, updated 10 days ago, no status
- [#845 feat: add SIMD convex support scanning with SoA cache](https://github.com/coal-library/coal/pull/845)
   - Created 10 days ago, updated 10 days ago, no status
- [#846 feat: add Möller 1997 boolean tri-tri fast path with test coverage](https://github.com/coal-library/coal/pull/846)
   - Created 10 days ago, updated 10 days ago, no status
- [#856 Collision data: fix equality operator](https://github.com/coal-library/coal/pull/856)
   - Created 1 days ago, updated 1 days ago, no status
   - If comparing pointers, checking inside

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 150 days ago, updated 25 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 600 days ago, updated 250 days ago, status to review
- [#2873 Upgrade Pinocchio Python bindings to nanobind](https://github.com/stack-of-tasks/pinocchio/pull/2873)
   - Created 27 days ago, updated 23 days ago, no status
   - back to wip
- [#2878 viser: apply < mesh scale> to vertices instead of translation](https://github.com/stack-of-tasks/pinocchio/pull/2878)
   - Created 14 days ago, updated 14 days ago, no status
   - Issue also found by Timothee, Jeanne to review
- [#2879 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2879)
   - Created 9 days ago, updated 6 days ago, no status
   - Upgrade support for Eigen5 
   - Contact maintainer cppad for new release 
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880)
   - Created 8 days ago, updated 6 days ago, no status
   - Build issue with cppad using Nix
   - Conda-forge, eigen 3.4.0 but no 3.4.1, directly eigen 5
   - so maybe a fix needed for 3.4.1
- [#2882 nix: switch to flakoboros](https://github.com/stack-of-tasks/pinocchio/pull/2882)
   - Created 6 days ago, updated 3 days ago, no status
   - Not merged due to CI (switched ot draft)
   - Test Cpp multi-body fails only on MacOS
   - Unblock PR (disable test) and make an issue ?

#### SIMPLE-ROBOTICS/ALIGATOR

- [#405 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/405)
   - Created 9 days ago, updated 9 days ago, no status
   - Downgrade of Eigen version ? Close the PR and wait for pinocchio to be available with Eigen5
   - No urgent need to be with latest lockfile

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 150 days ago, updated 23 days ago, no status
- [#461 Fix invalid escape sequences in qplayer docstring](https://github.com/Simple-Robotics/proxsuite/pull/461)
   - Created 1 days ago, updated 1 days ago, no status
- [#462 Release Python 3.14 wheels](https://github.com/Simple-Robotics/proxsuite/pull/462)
   - Created 1 days ago, updated 1 days ago, no status
   - Should be closed (wait for fix and do new release instead)
   - Joris to do this afternoon

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 125 days ago, updated 19 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#844 ci: disable industrial_ci PRERELEASE](https://github.com/coal-library/coal/pull/844)
   - Created 10 days ago, merged 6 days ago
- [#849 Update pixi lockfile](https://github.com/coal-library/coal/pull/849)
   - Created 9 days ago, merged 5 days ago
- [#852 nix: switch to flakoboros](https://github.com/coal-library/coal/pull/852)
   - Created 6 days ago, merged 2 days ago
- [#854 Print collision data](https://github.com/coal-library/coal/pull/854)
   - Created 2 days ago, merged 2 days ago
- [#855 collision-data: add remap method and use it in serialization test](https://github.com/coal-library/coal/pull/855)
   - Created 2 days ago, merged 1 days ago
   - Allow user to do manual remap after deserialization
   - Need to discuss architecture/API for a more general solution

#### STACK-OF-TASKS/EIGENPY

- [#639 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/639)
   - Created 9 days ago, merged 5 days ago
- [#643 nix: switch to flakoboros](https://github.com/stack-of-tasks/eigenpy/pull/643)
   - Created 6 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2881 build(deps): bump ros-industrial/industrial_ci from c3c2176f065be940a8c3738362f550639cb8d2d3 to c553397753252d630e88e7e91aa69c6c8a478ee0](https://github.com/stack-of-tasks/pinocchio/pull/2881)
   - Created 7 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#55 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/55)
   - Created 9 days ago, merged 6 days ago
- [#54 build(deps): bump ros-industrial/industrial_ci from 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d to c553397753252d630e88e7e91aa69c6c8a478ee0](https://github.com/Simple-Robotics/nanoeigenpy/pull/54)
   - Created 9 days ago, merged 6 days ago

## 2026-05-04

### News

 - [name=Pierre-Guillaume] Kick-off of Maestro on July 3rd

### Technical discussions

 - [name=Pierre-Guillaume] AI-generated PR and Vibe coding
     - See Coal PR : https://github.com/coal-library/coal/pull/838
         - Guidelines usage IA UnitaryHack : https://unitaryhack.dev/ai-guide/
         - Probabl: https://blog.probabl.ai/maintaining-open-source-age-of-gen-ai 
         - Scikit-learn: https://scikit-learn.org/dev/developers/contributing.html#automated-contributions-policy
         - matplotlib
         - godot
     - Open a note about it and discuss it next week
     - Ask contributor to declar what tools they are using and why
     - Ok for translation
     - Ok for help while developping ?
     - Message for human should be written by human
 - [name=Guilhem] flakoboros
     - PR open on some projects
     - Documentation writting ongoing
     - https://gepetto.github.io/flakoboros/
 - https://github.com/coal-library/coal/pull/848
#### coal-library/coal

 - Items to discuss:
   - [#837 30% speedup. What is the best way to contribute?](https://github.com/coal-library/coal/issues/837)
       - see above

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#456 `proxsuite 0.7.2` macOS wheel has unresolvable `@rpath/libc++.1.dylib` — RPATH points to the GH Actions runner that built it](https://github.com/Simple-Robotics/proxsuite/issues/456)
       - Joris to check, answer the issue
       - May need to delete current packages (wheels) and generate them again (Guilhem, maybe this week) or do a new release ?
           - split of c++/Python ?
           - new version of jrl-cmake-module
       - Potential PUMA topic ? Windows topic (to check). 

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 143 days ago, updated 4 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822)
   - Created 41 days ago, updated 3 days ago, no status
   - Louis is fine with it. Joris need to check but its a large PR.
- [#839 build: enable native SIMD flags and no-interposition link for performance](https://github.com/coal-library/coal/pull/839)
   - Created 3 days ago, updated 3 days ago, no status
   - to close ? Need a clear AI-based contribution policy first, also code-of-conduct
- [#840 perf: specialize RSS rectangle distance outputs](https://github.com/coal-library/coal/pull/840)
   - Created 3 days ago, updated 3 days ago, no status
   - see above
- [#841 perf: devirtualize BVH traversal via templated collide/distance overloads](https://github.com/coal-library/coal/pull/841)
   - Created 3 days ago, updated 3 days ago, no status
   - see above
- [#842 perf: optimize oriented BV traversal (precompute transform, early exits)](https://github.com/coal-library/coal/pull/842)
   - Created 3 days ago, updated 3 days ago, no status
   - see above
- [#843 perf: hoist GJKSolver out of mesh leaf-collision path](https://github.com/coal-library/coal/pull/843)
   - Created 3 days ago, updated 3 days ago, no status
   - see above
- [#844 ci: disable industrial_ci PRERELEASE](https://github.com/coal-library/coal/pull/844)
   - Created 3 days ago, updated 10 hours ago, no status
   - rebased, to merge
- [#845 feat: add SIMD convex support scanning with SoA cache](https://github.com/coal-library/coal/pull/845)
   - Created 3 days ago, updated 3 days ago, no status
   - see above
- [#846 feat: add Möller 1997 boolean tri-tri fast path with test coverage](https://github.com/coal-library/coal/pull/846)
   - Created 3 days ago, updated 3 days ago, no status
   - see above
- [#849 Update pixi lockfile](https://github.com/coal-library/coal/pull/849)
   - Created 2 days ago, updated 2 days ago, no status
   - ROS ci red but not mandatory
   - can be rebased/merged
- [#850 build(deps): bump ros-industrial/industrial_ci from 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d to c553397753252d630e88e7e91aa69c6c8a478ee0](https://github.com/coal-library/coal/pull/850)
   - Created 2 days ago, updated 1 days ago, no status
   - to investigate

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 143 days ago, updated 18 days ago, no status
- [#639 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/639)
   - Created 2 days ago, updated 10 hours ago, no status
- [#642 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/642)
   - Created 15 hours ago, updated 15 hours ago, no status
   - to check (Guilhem)

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 593 days ago, updated 243 days ago, status to review
- [#2873 Upgrade Pinocchio Python bindings to nanobind](https://github.com/stack-of-tasks/pinocchio/pull/2873)
   - Created 20 days ago, updated 16 days ago, no status
   - Big PR, cannot be done yet but should not delay otherwise bindings will not be synchronized....
- [#2878 viser: apply mesh scale> to vertices instead of translation](https://github.com/stack-of-tasks/pinocchio/pull/2878)
   - Created 7 days ago, updated 7 days ago, no status
   - Joris : to review
- [#2879 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2879)
   - Created 3 days ago, updated 3 days ago, no status
- [#2880 test cppad: fix scalar type](https://github.com/stack-of-tasks/pinocchio/pull/2880)
   - Created 1 days ago, updated 1 days ago, no status
   - Issue with cppad + nix
- [#2881 build(deps): bump ros-industrial/industrial_ci from c3c2176f065be940a8c3738362f550639cb8d2d3 to c553397753252d630e88e7e91aa69c6c8a478ee0](https://github.com/stack-of-tasks/pinocchio/pull/2881)
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#405 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/405)
   - Created 2 days ago, updated 2 days ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 143 days ago, updated 16 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 118 days ago, updated 12 days ago, no status
- [#54 build(deps): bump ros-industrial/industrial_ci from 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d to f3c2dc8b4a9e6215f9c00f83e86ca0692970f81d](https://github.com/Simple-Robotics/nanoeigenpy/pull/54)
   - Created 3 days ago, updated 3 days ago, no status
- [#55 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/55)
   - Created 2 days ago, updated 2 days ago, no status

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#111 feat: base-color texture support for DAE meshes](https://github.com/Simple-Robotics/candlewick/pull/111)
   - Created 34 days ago, updated 20 days ago, no status
   - Discuss with Louis about the projet usefulness

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#851 build(deps): bump docker/build-push-action from 6 to 7](https://github.com/coal-library/coal/pull/851)
   - Created 2 days ago, merged 1 days ago

#### STACK-OF-TASKS/EIGENPY

- [#641 build(deps): bump ros-industrial/industrial_ci from 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d to f3c2dc8b4a9e6215f9c00f83e86ca0692970f81d](https://github.com/stack-of-tasks/eigenpy/pull/641)
   - Created 2 days ago, merged 1 days ago
- [#640 build(deps): bump cachix/cachix-action from 16 to 17](https://github.com/stack-of-tasks/eigenpy/pull/640)
   - Created 2 days ago, merged 1 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#457 build(deps): bump conda-incubator/setup-miniconda from 3 to 4](https://github.com/Simple-Robotics/proxsuite/pull/457)
   - Created 2 days ago, merged 10 hours ago

#### SIMPLE-ROBOTICS/LOIK

- [#34 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/34)
   - Created 2 days ago, merged 10 hours ago

## 2026-04-27

### Technical discussions

#### coal-library/coal

 - Items to discuss:
   - [#835 coal-octree test crash with clangxx >= 22.1 on Windows](https://github.com/coal-library/coal/issues/835)

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 136 days ago, updated 3 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822)
   - Created 34 days ago, updated 25 days ago, no status
- [#834 flake.lock: Update](https://github.com/coal-library/coal/pull/834)
   - Created 14 days ago, updated 14 days ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 136 days ago, updated 11 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 586 days ago, updated 236 days ago, status to review
- [#2873 Upgrade Pinocchio Python bindings to nanobind](https://github.com/stack-of-tasks/pinocchio/pull/2873)
   - Created 13 days ago, updated 9 days ago, no status
- [#2878 viser: apply mesh scale to vertices instead of translation](https://github.com/stack-of-tasks/pinocchio/pull/2878)
   - Created 22 hours ago, updated 22 hours ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 136 days ago, updated 9 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 111 days ago, updated 5 days ago, no status

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#111 feat: base-color texture support for DAE meshes](https://github.com/Simple-Robotics/candlewick/pull/111)
   - Created 27 days ago, updated 13 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#824 Update pixi lockfile](https://github.com/coal-library/coal/pull/824)
   - Created 26 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2877 build(deps): bump ros-industrial/industrial_ci from 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d to c3c2176f065be940a8c3738362f550639cb8d2d3](https://github.com/stack-of-tasks/pinocchio/pull/2877)
   - Created 7 days ago, merged 6 days ago

## 2026-04-20

### News

 - [name=Joris] Pinocchio 4 :tada:
 - [name=Pierre-Guillaume] Kick-Off Maestro (juillet)

### Technical discussions

#### coal-library/coal

 - Items to discuss:
   - [#832 DynamicAABBTreeArrayCollisionManager leaks memory after destruction](https://github.com/coal-library/coal/issues/832)
       - ongoing discussions with person (use case, there is an alternative for this)
       - inventory of what is useful (in the old HPP-FCL methods)


#### stack-of-tasks/eigenpy

 - Items to discuss:
   - [#638 `Ref<const MatrixXd>` silently reads garbage for `(1, N)` numpy arrays due to false F-contiguous detection](https://github.com/stack-of-tasks/eigenpy/issues/638)
        - eigenpy does more things than Numpy
        - this means complex mapping code
        - nanoeigenpy more strict
        - will need some work to fix

#### simple-robotics/aligator

 - Items to discuss:
   - [#402 pin4: Fix test for `aligator.underactuatedConstrainedInverseDynamics()`](https://github.com/Simple-Robotics/aligator/issues/402)
       - last Pinocchio 4 issue potentially related to constraint API changes
       - to investigate (next maintainer for Aligator)
       - also issue with timeout with Ubuntu CI

#### simple-robotics/pycppad

 - Items to discuss:
   - [#35 Update pre-commit with Pinocchio's settings](https://github.com/Simple-Robotics/pycppad/issues/35)

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 129 days ago, updated 58 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822)
   - Created 27 days ago, updated 18 days ago, no status
   - Joris to check this thoroughly - to be done in May - same with functions to deprecate
- [#824 Update pixi lockfile](https://github.com/coal-library/coal/pull/824)
   - Created 19 days ago, updated 19 days ago, no status
   - Potential issue with eigen5, to investigate
- [#834 flake.lock: Update](https://github.com/coal-library/coal/pull/834)
   - Created 7 days ago, updated 7 days ago, no status
   - Ongoing heavy update of the Nix CI by Guilhem - so all is red - waiting for this update to complete

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 129 days ago, updated 4 days ago, no status
   - To be done/finalized in May

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 579 days ago, updated 229 days ago, status to review
   - To plan with Justin now that Pinocchio 4 released
- [#2873 Upgrade Pinocchio Python bindings to nanobind](https://github.com/stack-of-tasks/pinocchio/pull/2873)
   - Created 6 days ago, updated 2 days ago, no status
   - To be reviewed later - checklist
   - functional review (waiting for custom scalar - will need to help community from Boost Python to nanobind)
- [#2877 build(deps): bump ros-industrial/industrial_ci from 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d to c3c2176f065be940a8c3738362f550639cb8d2d3](https://github.com/stack-of-tasks/pinocchio/pull/2877)
   - Created 6 hours ago, updated 6 hours ago, no status
   - Can be merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 129 days ago, updated 2 days ago, no status
   - Waiting for the official merge in JRL

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 104 days ago, updated 32 days ago, no status
   - Waiting for the official merge in JRL

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#111 feat: base-color texture support for DAE meshes](https://github.com/Simple-Robotics/candlewick/pull/111)
   - Created 20 days ago, updated 6 days ago, no status
   - Need to reevaluate about roadmap for this project, use within Maestro

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#833 Nanobind bindings : fix `shared_ptr<>` for BVH classes](https://github.com/coal-library/coal/pull/833)
   - Created 10 days ago, merged 6 days ago
   - Fix missing header

#### STACK-OF-TASKS/PINOCCHIO

- [#2872 build(deps): bump actions/github-script from 8 to 9](https://github.com/stack-of-tasks/pinocchio/pull/2872)
   - Created 7 days ago, merged 6 days ago
- [#2874 Update sdformat to version 16](https://github.com/stack-of-tasks/pinocchio/pull/2874)
   - Created 6 days ago, merged 5 days ago
- [#2875 Fix typo in README](https://github.com/stack-of-tasks/pinocchio/pull/2875)
   - Created 5 days ago, merged 5 days ago
- [#2876 update doc links](https://github.com/stack-of-tasks/pinocchio/pull/2876)
   - Created 5 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Add support for Pinocchio version 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 75 days ago, merged 4 days ago
   - Merged but still some tests that fail
- [#403 modelling/spaces : add getter for underlying `pin::LieGroup` object](https://github.com/Simple-Robotics/aligator/pull/403)
   - Created 2 days ago, merged 2 days ago
- [#404 nix: switch to flakoboros](https://github.com/Simple-Robotics/aligator/pull/404)
   - Created 2 days ago, merged 1 days ago
   - New system for CI on Nix

#### SIMPLE-ROBOTICS/LOIK

- [#32 build(deps): bump prefix-dev/setup-pixi from 0.9.4 to 0.9.5](https://github.com/Simple-Robotics/LoIK/pull/32)
   - Created 13 days ago, merged 6 days ago

## 2026-04-13

### News

 - [name=Joris] Pinocchio v4.
     - last minor issue on nix. seems a problem on Ghuilem side.
     - PR closed, can be done after the release
     - Release this afternoon

### Technical discussions

 - [name=Wilson] Suites migration `nanobind` de la stack 
   - https://github.com/wjakob/nanobind/pull/1320 - support pour les types `Eigen::Tensor` dans nanobind (nécessaire pour nos usages)
   - migration de Pinocchio (branche Simple-Robotics/pin4) quasi terminée
   - reste travail sur la serialisation (certains types dont le binding est réalisé par coal ont leur bindings modifiés ex-post dans Pinocchio), model graph, ajouts eventuels à pin4 apres le 10/04
   - Eigen via nanobind est plus rigoureux/restrictif qu'eigenpy (conversion matrices (n,1) de numpy)
   - **À faire après** benchmark (compilation/runtime) entre anciens et nouveaux bindings, envoyer résultats à wjakob

#### coal-library/coal

 - Items to discuss:
   - [#832 DynamicAABBTreeArrayCollisionManager leaks memory after destruction](https://github.com/coal-library/coal/issues/832)
       - Joris did tests with Valgrind. Indeed, lots of memory freed at the end.
       - To check with Louis (either fix or discard this manager)
   - [#831 "Scale" parameter in Transform3s](https://github.com/coal-library/coal/issues/831)
       - Find alternative. No by default. Ask use-case to be sure.
       - To check with Louis. more like a messh feature, not rigid-body.

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2868 [Feature]: Add OcTree Visualization For Viser](https://github.com/stack-of-tasks/pinocchio/issues/2868)
       - waiting for Pinocchio4
       - Joris to check later
       - LAAS works on viser now. Viser nice for simple examples, packaging and performance issues when doing complex scenes (multiple robots).
           - maybe not discard gepetto_viewer
       - tree-js issue. what about rerun ?
           - rerun more about plotting ? not rendering
       - vuer : new renderer also in tree-js
           - https://github.com/vuer-ai/vuer
           - maybe same issue for scaling ?

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 122 days ago, updated 51 days ago, no status
- [#822 Add GEOM_CUSTOM node type for user-defined shapes](https://github.com/coal-library/coal/pull/822)
   - Created 20 days ago, updated 11 days ago, no status
- [#824 Update pixi lockfile](https://github.com/coal-library/coal/pull/824)
   - Created 11 days ago, updated 11 days ago, no status
   - Pb with eigen 5, not working on it for now
- [#833 Nanobind bindings : fix `shared_ptr<>` for BVH classes](https://github.com/coal-library/coal/pull/833)
   - Created 3 days ago, updated 3 days ago, no status
   - can be merged
- [#834 flake.lock: Update](https://github.com/coal-library/coal/pull/834)
   - Created 18 hours ago, updated 18 hours ago, no status
   - put in draft, Ghuilem is refactoring things

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 122 days ago, updated 19 days ago, no status
   - rebase

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 572 days ago, updated 222 days ago, status to review
   - Waiting for Pinocchio4
- [#2872 build(deps): bump actions/github-script from 8 to 9](https://github.com/stack-of-tasks/pinocchio/pull/2872)
   - Created 6 hours ago, updated 6 hours ago, no status
   - merged

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Fix building with upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 68 days ago, updated 8 days ago, no status
   - To check now (Wilson) - need to rewrite constraints

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 122 days ago, updated 11 days ago, no status
   - rebase

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 97 days ago, updated 25 days ago, no status
   - rebase

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#111 feat: base-color texture support for DAE meshes](https://github.com/Simple-Robotics/candlewick/pull/111)
   - Created 13 days ago, updated 13 days ago, no status
   - external contributor
   - Adding support for textures
   - Waiting for some sample images in the PR
    
#### SIMPLE-ROBOTICS/LOIK

- [#32 build(deps): bump prefix-dev/setup-pixi from 0.9.4 to 0.9.5](https://github.com/Simple-Robotics/LoIK/pull/32)
   - Created 6 days ago, updated 6 days ago, no status
   - to rebase and check (Joris)

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#830 [pre-commit.ci] pre-commit autoupdate](https://github.com/coal-library/coal/pull/830)
   - Created 6 days ago, merged 5 days ago

#### STACK-OF-TASKS/EIGENPY

- [#637 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/eigenpy/pull/637)
   - Created 6 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2869 build(deps): bump prefix-dev/setup-pixi from 0.9.4 to 0.9.5](https://github.com/stack-of-tasks/pinocchio/pull/2869)
   - Created 7 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#455 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite/pull/455)
   - Created 6 days ago, merged 5 days ago
- [#454 build(deps): bump cachix/cachix-action from 16 to 17](https://github.com/Simple-Robotics/proxsuite/pull/454)
   - Created 11 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#33 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/LoIK/pull/33)
   - Created 6 days ago, merged 5 days ago

## 2026-03-23

### News

 - [name=Pierre-Guillaume] Meeting Inria. Go de la direction pour ca creation du consortium Maestro.
 - https://gepetto.github.io/doc/

### Technical discussions

 - [name=Pierre-Guillaume] Un article sur la securite de dependabot. https://blog.stephane-robert.info/post/dependabot-renovate-risques-securite/ remonté par Kim (SED). Quid des configs des logiciels ici ? 
     - pas d'auto merge de notre cote. voir le point 3.
     - important de toujours maitriser 
     - reflechir sur issue sur le deploiement nix 
     - passer en push vs pull
     - Action: lancer poutine et zizmor en local pour check
         - PG voir avec Kim pour lancer les scripts et faire un retour.
 - [name=Antoine] release.py: garder le script d'aide à la release dans les jrl ou le sortir pour en faire un répo indépendant ?
     - Discussion Ghuilem/Antoine sur jrl v2
     - Quels arguments pour le garder (target, eviter de faire un nouveau repo)
         - nvx repo : trouver un nom ;-)
     - Decision
         - le garder dans le repo
         - changer le nom du script
 - [name=Antoine] Automatisation des changelog via nouvelle API github (petit travail sur chaque PR, versus gros travail sur la release). https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes
     - Discussion Ghuilem/Antoine
     - MAJ du changelog automatique.
     - New, nouvelles regles pour faciliter l'automatisation de la creation du changelog (labels)
     - Pas vraiment un pb pour l'instant. Cout faible pour generer le changelog a la main, bonne qualite. Generation auto de changelog etait pourrie.
     - release note et changelog: ne pas decoreller
     - en mode auto
         - conflit de changelog. trivial a gerer mais pb downstream sur les patchs. 
         - solution: fragments de changelog
             - trop complique a mettre en oeuvre pour ce que l'on a.
         - autre solution
             - git strategy ? possible par fichier ?
             - mais ne passera pas a l'echelle du patch non plus

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2862 [Bug]: Changing Root Joint doesn't do anything](https://github.com/stack-of-tasks/pinocchio/issues/2862)
        - pas d'option pour l'instant pour faire ca
        - solution proposee par Joris. Attente du retour.

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 101 days ago, updated 30 days ago, no status
- [#820 Add missing override specifiers](https://github.com/coal-library/coal/pull/820)
   - Created 5 days ago, updated 5 days ago, no status
   - Error on BVH. Louis to review.
   - Some benchmark
       - https://github.com/tesseract-robotics/tesseract_collision_benchmarks/pull/5

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 101 days ago, updated 4 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 551 days ago, updated 201 days ago, status to review
- [#2864 build(deps): bump cachix/cachix-action from 16 to 17](https://github.com/stack-of-tasks/pinocchio/pull/2864)
   - Created 6 hours ago, updated 6 hours ago, no status
       - merged

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Fix building with upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 47 days ago, updated 26 days ago, no status
   - ongoing. many breaking changes. 
   - need to address since some problems cannot be solved now.
       - e.g., bilateral constraints (eg locomotion) not working,
       - Joris/Wilson to discuss with Louis/Yann
       - Making a back-compatibility layer ? 
           - similar to MJCF, ...

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 101 days ago, updated 4 days ago, no status
- [#453 doc: fix latex](https://github.com/Simple-Robotics/proxsuite/pull/453)
    - Created 6 days ago, updated 6 days ago, no status
    - checking math in latex early vs waiting for Mathjax

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 76 days ago, updated 4 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#815 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/coal-library/coal/pull/815)
   - Created 21 days ago, merged 6 days ago
- [#819 Add missing calls to computeLocalAABB for internal objects](https://github.com/coal-library/coal/pull/819)
   - Created 5 days ago, merged 5 days ago
- [#821 Deactivate pixi build ci#629](https://github.com/coal-library/coal/pull/821)
   - Created 3 days ago, merged 3 days ago

#### STACK-OF-TASKS/EIGENPY

- [#627 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/627)
   - Created 21 days ago, merged 6 days ago
- [#629 Deactivate pixi build ci](https://github.com/stack-of-tasks/eigenpy/pull/629)
   - Created 3 days ago, merged 3 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2861 build(deps): bump actions/create-github-app-token from 2 to 3](https://github.com/stack-of-tasks/pinocchio/pull/2861)
   - Created 7 days ago, merged 6 days ago
- [#2856 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2856)
   - Created 18 days ago, merged 6 days ago
- [#2859 build(deps): bump docker/build-push-action from 6 to 7](https://github.com/stack-of-tasks/pinocchio/pull/2859)
   - Created 14 days ago, merged 5 days ago
- [#2863 Deactivate pixi build ci](https://github.com/stack-of-tasks/pinocchio/pull/2863)
   - Created 3 days ago, merged 3 days ago
- [#2858 build(deps): bump docker/metadata-action from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2858)
   - Created 14 days ago, merged 3 days ago
- [#2853 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2853)
   - Created 21 days ago, merged 3 days ago
- [#2857 build(deps): bump docker/login-action from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2857)
   - Created 14 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#400 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/400)
   - Created 22 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#452 build(deps): bump actions/upload-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/452)
   - Created 21 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#49 pixi : Add Eigen 3 & 5 features/environments](https://github.com/Simple-Robotics/nanoeigenpy/pull/49)
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#29 build(deps): bump actions/create-github-app-token from 2 to 3](https://github.com/Simple-Robotics/LoIK/pull/29)
   - Created 6 days ago, merged 6 days ago
- [#30 Deactivate pixi build CI](https://github.com/Simple-Robotics/LoIK/pull/30)
   - Created 3 days ago, merged 3 days ago

## 2026-03-16

### News

 - [name=Pierre-Guillaume] Soumission d'un dossier a l'appel Pionniers de l'IA (https://www.bpifrance.fr/nos-appels-a-projets-concours/appel-a-projets-des-pionniers-de-lintelligence-artificielle)

### Technical discussions

 - [name=Guilhem] doxygen
     - Refaire site de documentation doxygen (avec tagfile)
     - Comment gérer les tagfiles ?
     - Développer un mécanisme pour trouver les tagfiles des dépendences
         1. packager le tagfile
         2. mécanisme pour trouver le tagfile depuis un packet -doc
    - Avoid to install mathjax
    - To implement in JRLv2

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 94 days ago, updated 23 days ago, no status
- [#815 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/coal-library/coal/pull/815)
   - Created 15 days ago, updated 15 days ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 94 days ago, updated 23 days ago, no status
- [#627 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/627)
   - Created 14 days ago, updated 14 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 544 days ago, updated 194 days ago, status to review
- [#2853 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2853)
   - Created 14 days ago, updated 14 days ago, no status
- [#2856 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2856)
   - Created 11 days ago, updated 1 days ago, no status
- [#2857 build(deps): bump docker/login-action from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2857)
   - Created 7 days ago, updated 7 days ago, no status
- [#2858 build(deps): bump docker/metadata-action from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2858)
   - Created 7 days ago, updated 7 days ago, no status
- [#2859 build(deps): bump docker/build-push-action from 6 to 7](https://github.com/stack-of-tasks/pinocchio/pull/2859)
   - Created 7 days ago, updated 7 days ago, no status
- [#2861 build(deps): bump actions/create-github-app-token from 2 to 3](https://github.com/stack-of-tasks/pinocchio/pull/2861)
   - Created 7 hours ago, updated 7 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Fix building with upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 40 days ago, updated 19 days ago, no status
- [#400 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/400)
   - Created 15 days ago, updated 3 days ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 94 days ago, updated 23 days ago, no status
- [#452 build(deps): bump actions/upload-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/452)
   - Created 14 days ago, updated 14 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 69 days ago, updated 23 days ago, no status

#### SIMPLE-ROBOTICS/LOIK

- [#29 build(deps): bump actions/create-github-app-token from 2 to 3](https://github.com/Simple-Robotics/LoIK/pull/29)
   - Created 51 minutes ago, updated 51 minutes ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#814 Update pixi lockfile](https://github.com/coal-library/coal/pull/814)
   - Created 15 days ago, merged 6 days ago
- [#816 Fix condition for negative bounding volume check](https://github.com/coal-library/coal/pull/816)
   - Created 9 days ago, merged 6 days ago

#### STACK-OF-TASKS/EIGENPY

- [#626 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/626)
   - Created 15 days ago, merged 6 days ago
- [#628 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/628)
   - Created 12 days ago, merged 4 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2852 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2852)
   - Created 15 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 111 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#48 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/48)
   - Created 15 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/LOIK

- [#28 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/28)
   - Created 15 days ago, merged 5 days ago

## 2026-03-09

### Technical discussions

 - [name=WJ] https://github.com/conda-forge/pinocchio-feedstock/pull/157 pinocchio conda sous rattler-build
     - Rattler build (nvx paquets sur conda forge) des personnes de Pixi
     - Nouvelles recettes conda (bcp plus rapide)
     - nouveau format standart de recettes (migrer les autres projets de la stack)

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2854 [Bug]: contact models are not returned in fixed-base models when using the python bindings](https://github.com/stack-of-tasks/pinocchio/issues/2854)
       - Cannot have a fixed base in some case
       - Already adressed in Pinocchio4
           - MJCF parsing API has changed. 
               - Not noted in changelog as a breaking change
               - Should we handle this ? (compatibility layer)
       - Should we do a fix in Pinocchio3 ?
           - No. Not enough resources to manage both

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 87 days ago, updated 16 days ago, no status
   - No change this week, on standby until Pinocchio4 released
- [#814 Update pixi lockfile](https://github.com/coal-library/coal/pull/814)
   - Created 8 days ago, updated 8 days ago, no status
   - Pb in pixi build (symbolic link in JRL deleted)
   - Major eigen update, need to upgrade (need to add eigen-abi-devel lib dependency)
- [#815 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/coal-library/coal/pull/815)
   - Created 7 days ago, updated 7 days ago, no status
   - monthly update dependabot
- [#816 Fix condition for negative bounding volume check](https://github.com/coal-library/coal/pull/816)
   - Created 2 days ago, updated 2 days ago, no status
   - Discussion with Louis (BVH)

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 87 days ago, updated 16 days ago, no status
   - No work (pending)
- [#626 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/626)
   - Created 8 days ago, updated 8 days ago, no status
   - same as above
- [#627 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/627)
   - Created 7 days ago, updated 7 days ago, no status
   - monthly update dependabot
- [#628 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/628)
   - Created 5 days ago, updated 2 days ago, no status
   - Pixi CI fails but Nix passes

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 537 days ago, updated 187 days ago, status to review
- [#2852 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2852)
   - Created 8 days ago, updated 8 days ago, no status
- [#2853 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2853)
   - Created 7 days ago, updated 7 days ago, no status
- [#2855 MJCF constraint loading path with fixed bases](https://github.com/stack-of-tasks/pinocchio/pull/2855)
   - Created 5 days ago, updated 2 days ago, no status
   - See above (technical discussion), Joris to answer
- [#2856 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2856)
   - Created 4 days ago, updated 2 days ago, no status
   - Issues on pixi part, check if lock file not up to date.
- [#2857 build(deps): bump docker/login-action from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2857)
   - Created 6 hours ago, updated 6 hours ago, no status
- [#2858 build(deps): bump docker/metadata-action from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2858)
   - Created 6 hours ago, updated 6 hours ago, no status
- [#2859 build(deps): bump docker/build-push-action from 6 to 7](https://github.com/stack-of-tasks/pinocchio/pull/2859)
   - Created 6 hours ago, updated 5 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Fix building with upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 33 days ago, updated 12 days ago, no status
   - Stand-by
- [#400 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/400)
   - Created 8 days ago, updated 8 days ago, no status
   - To be ignored, Joris will take a look

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 104 days ago, updated 13 days ago, no status
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 87 days ago, updated 16 days ago, no status
- [#452 build(deps): bump actions/upload-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/452)
   - Created 7 days ago, updated 7 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 62 days ago, updated 16 days ago, no status
- [#48 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/48)
   - Created 8 days ago, updated 8 days ago, no status

#### SIMPLE-ROBOTICS/LOIK

- [#28 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/28)
   - Created 8 days ago, updated 8 days ago, no status

### PR merged within the week

#### SIMPLE-ROBOTICS/PROXSUITE

- [#451 build(deps): bump actions/download-artifact from 7 to 8](https://github.com/Simple-Robotics/proxsuite/pull/451)
   - Created 7 days ago, merged 6 days ago

## 2026-03-02

### News

 - [name=Pierre-Guillaume] Proposal submitted to EIC call https://eic.ec.europa.eu/eic-funding-opportunities/advanced-innovation-challenges-pilot_en

### Technical discussions

- [name=Wilson] Eigen ABI / Traversario
    - Now tags on eigen with version of package and ABI (so microarchitecture version / AVX)
    - Eigen 5.0.1 soon merged on condaforge
    - But Ubuntu 26 will still be on Eigen 3.4.0

#### simple-robotics/aligator

 - Items to discuss:
   - [#399 aligator-test-py-mpc randomly hang on Ubuntu 22.04](https://github.com/Simple-Robotics/aligator/issues/399)
       - issue with apt, very old dependencies
       - strategy, either rolling release (issues happen constantly) or do a synchronize every 2 years
       - in industry, 5 years lag is fine. need a machine to work for 10 years

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 80 days ago, updated 9 days ago, no status
- [#814 Update pixi lockfile](https://github.com/coal-library/coal/pull/814)
   - Created 1 days ago, updated 1 days ago, no status
- [#815 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/coal-library/coal/pull/815)
   - Created 23 hours ago, updated 23 hours ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 80 days ago, updated 9 days ago, no status
- [#626 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/626)
   - Created 1 days ago, updated 1 days ago, no status
- [#627 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/627)
   - Created 7 hours ago, updated 7 hours ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 530 days ago, updated 180 days ago, status to review
- [#2852 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2852)
   - Created 1 days ago, updated 1 days ago, no status
- [#2853 build(deps): bump actions/attest-build-provenance from 3 to 4](https://github.com/stack-of-tasks/pinocchio/pull/2853)
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Fix building with upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 26 days ago, updated 5 days ago, no status
   - Stop rebasing for now (too many small problems each time)
- [#400 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/400)
   - Created 1 days ago, updated 1 days ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 97 days ago, updated 6 days ago, no status
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 80 days ago, updated 9 days ago, no status
- [#451 build(deps): bump actions/download-artifact from 7 to 8](https://github.com/Simple-Robotics/proxsuite/pull/451)
   - Created 13 hours ago, updated 13 hours ago, no status
- [#452 build(deps): bump actions/upload-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/452)
   - Created 13 hours ago, updated 13 hours ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 55 days ago, updated 9 days ago, no status
- [#48 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/48)
   - Created 1 days ago, updated 1 days ago, no status

#### SIMPLE-ROBOTICS/LOIK

- [#28 Update pixi lockfile](https://github.com/Simple-Robotics/LoIK/pull/28)
   - Created 1 days ago, updated 1 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#813 Enhance patch simplifier](https://github.com/coal-library/coal/pull/813)
   - Created 5 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#47 python extension : expose `__eigen_max_align_bytes__`](https://github.com/Simple-Robotics/nanoeigenpy/pull/47)
   - Created 6 days ago, merged 6 days ago
   - Exposes a flag to detect if compiles with AVX optimisations

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#103 Move cpp examples to their own directory](https://github.com/Simple-Robotics/candlewick/pull/103)
   - Created 5 days ago, merged 5 days ago
- [#104 utils : Fix use after free](https://github.com/Simple-Robotics/candlewick/pull/104)
   - Created 5 days ago, merged 5 days ago
- [#105 Fix SSAO visual artifacts when MSAA is enabled. Increase performance of SSAO, allow passing effect kernel size](https://github.com/Simple-Robotics/candlewick/pull/105)
   - Created 5 days ago, merged 5 days ago
- [#106 Enhancement to `Visualizer` constructors, use `fmt::format` instead of std version](https://github.com/Simple-Robotics/candlewick/pull/106)
   - Created 5 days ago, merged 5 days ago
- [#108 pixi: update lockfile](https://github.com/Simple-Robotics/candlewick/pull/108)
   - Created 3 days ago, merged 3 days ago
- [#107 Rework shader pipeline, use Slang instead of GLSL](https://github.com/Simple-Robotics/candlewick/pull/107)
   - Created 4 days ago, merged 4 days ago
- [#109 Shader enhancements](https://github.com/Simple-Robotics/candlewick/pull/109)
   - Created 3 days ago, merged 3 days ago
- [#110 Fix computation of alpha channel for transparent objects](https://github.com/Simple-Robotics/candlewick/pull/110)
   - Created 3 days ago, merged 3 days ago

## 2026-02-23

### Technical discussions

 - [name=Guilhem] nix lib
     - circular packaging with release/packages (internal dependencies)
     - maestro impact : for nix packages, flake will have a new dependency (new imput)
         - new recipes, boilerplate code, avoids copy/paste
 - [name=Wilson] eigen 5 ABI
     - no time for this (Joris)
     - look at feedstock for eigenpy/nanoeigenpy. 
         - Wilson to look

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2851 [Feature]: Batch Computation](https://github.com/stack-of-tasks/pinocchio/issues/2851)
        - see also discussion https://github.com/stack-of-tasks/pinocchio/discussions/2849
    - Another discussion : https://github.com/stack-of-tasks/pinocchio/discussions/2850
        - Joris to check with Justin, Ajay ? (maybe Yann also)

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#449 operator== for Settings, Info, and Results has duplicate comparisons and missing fields](https://github.com/Simple-Robotics/proxsuite/issues/449)
       - Bug in operator, PR provided by contributor. The person used GAI to find issues in proxsuite.
       - How to respond to that. Many projects refuse automatic PR generated by AI automatically.
       - How to have meaningful PRs ? (what's the problem behind)
       - Not the bandwidth to handle if project flooded by automatic PRs
       - improve Code of Conduct (human in the loop)
   - [#448 sparse maros meszaros using the API fail on eigen 5 on macos arm with nix](https://github.com/Simple-Robotics/proxsuite/issues/448)
       - Lucas to check (not an issue on Ubuntu, problem only on ARM MacOS)
       - change threshold ?

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 73 days ago, updated 2 days ago, no status
   - Need to change minor version in Coal/Eigenpy ?
   - For Coal, breaking changes so will be released after Pinocchio 4
   - Not for now

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 73 days ago, updated 2 days ago, no status
   - Not for now

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 523 days ago, updated 173 days ago, status to review

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Fix building with upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 19 days ago, updated 11 days ago, no status
   - deprecated API - check if possible to have a compatibility layer or is really deprecated
   - to chwck later with Yann/Louis/Justin
- [#398 workflows/ubuntu : change build type to rel with deb info](https://github.com/Simple-Robotics/aligator/pull/398)
   - Created 3 days ago, updated 3 days ago, no status
   - Issue with a unit test which latest randomly indefinitely
   - Issue reproduced locally
   - This PR can be closed (not fixing the issue) but the problem should be investigated further in a dedicated issue (to be created by Joris)

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 90 days ago, updated 12 days ago, no status
       - Lucas to create a side PR ? or change directly ?
       - Guilhem to work on this 
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 73 days ago, updated 2 days ago, no status
   - Also waiting for review (same as others above)

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 48 days ago, updated 2 days ago, no status
   - Also waiting for review (same as others above)

#### SIMPLE-ROBOTICS/LOIK

- [#8 Added extended testing, separated tests and benchmarks](https://github.com/Simple-Robotics/LoIK/pull/8)
   - Created 561 days ago, updated 549 days ago, no status
   - internal work
   - Joris to add WIP label

### PR merged within the week

#### SIMPLE-ROBOTICS/ALIGATOR

- [#397 fix: use nu_max for du_tmp buffer allocation in tryLinearStep (#396)](https://github.com/Simple-Robotics/aligator/pull/397)
   - Created 3 days ago, merged 3 days ago
   - Bug found, fix provided.

#### SIMPLE-ROBOTICS/PROXSUITE

- [#450 Issue 449: fix various equality comparisons](https://github.com/Simple-Robotics/proxsuite/pull/450)
   - Created 5 days ago, merged 2 days ago
   - AI disclaimer
   - Is the operator actually used ? Not sure.


## 2026-02-16

### Technical discussions

 - [name=Guilhem] Options for CMake. 
     - in version, complete version, in soversion just the major version
     - if only one is set, the other use the same value, so this is an issue, anything done currently
         - property version (linked to this)
         - may brake compilation
         - ABI may break
         - pip is not able to manage this properly (on conda, can set a build number, on pip need to gnerate a new version)
         - if ABI breaks, need to change the major version ? (release policy/process)
 - [name=Antoine] Build des wheels. 
     - Pixi job to build wheels (build, test to install the package). Allow to test locally before launching the CI.
     - example: https://github.com/cmake-wheel/pinocchio/blob/cmeel/.github/workflows/release.yml
     - current ci to build wheels and publish on pypi is outside the repositories of the project as they require specific builds (see previous discussion)

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2848 Pinocchio 3.9.0 not available on PyPi](https://github.com/stack-of-tasks/pinocchio/issues/2848)
       - done but not published, launching test, should be done shortly
   - [#2846 [Bug]: collisionPairMapping of a GeometryModel is not updated when removeGeometryObject is called](https://github.com/stack-of-tasks/pinocchio/issues/2846)
       - to fix after Pinocchio4 release. Issue with data structure, may need to change it. Joris to work on it.

#### simple-robotics/aligator

 - Items to discuss:
   - [#391 bug: DynamicsFiniteDifferenceHelper lacks support for ExplicitDynamicsModel](https://github.com/Simple-Robotics/aligator/issues/391)
       - contributor did the requested changes, merged

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 66 days ago, updated 17 minutes ago, no status
   - Requires JRL v2 to be merged (Guilhem, Joris to check this first)

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 66 days ago, updated 17 minutes ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 516 days ago, updated 166 days ago, status to review

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Fix building with upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 12 days ago, updated 4 days ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 83 days ago, updated 5 days ago, no status
   - Could not merge due to issue on UT (eigen5)
   - tolerance issue on MacOS ARM (was not tested)
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 66 days ago, updated 17 minutes ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 41 days ago, updated 17 minutes ago, no status

#### SIMPLE-ROBOTICS/LOIK

- [#8 Added extended testing, separated tests and benchmarks](https://github.com/Simple-Robotics/LoIK/pull/8)
   - Created 554 days ago, updated 542 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#810 Update pixi lockfile](https://github.com/coal-library/coal/pull/810)
   - Created 5 days ago, merged 4 days ago
   - manual update, issue with ci
- [#811 Fix octree against octree collision check](https://github.com/coal-library/coal/pull/811)
   - Created 3 days ago, merged 3 days ago
   - fix on conditions for collision
   - no UT added however, need to discuss to make sure always added
- [#795 flake.lock: Update](https://github.com/coal-library/coal/pull/795)
   - Created 65 days ago, merged 1 days ago

#### STACK-OF-TASKS/EIGENPY

- [#625 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/625)
   - Created 12 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 73 days ago, merged 1 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#393 Update pixi lockfile (manual)](https://github.com/Simple-Robotics/aligator/pull/393)
   - Created 5 days ago, merged 5 days ago
- [#392 fix: update finite difference helper to support explicit dynamics (#391)](https://github.com/Simple-Robotics/aligator/pull/392)
   - Created 6 days ago, merged 4 days ago
- [#394 python/modelling/expose-autodiff.cpp: Use ""_a literal](https://github.com/Simple-Robotics/aligator/pull/394)
   - Created 4 days ago, merged 4 days ago
- [#395 workflows : turn off cache for pixi build](https://github.com/Simple-Robotics/aligator/pull/395)
   - Created 4 days ago, merged 4 days ago
   - issue with ci for pixi build. in theory frozen dependencies. but installed in pixi environment and in the ci, the build cache used by default (so versions where not correct). 
   - Deactivated the build cache for now. Not the main bottleneck.

#### SIMPLE-ROBOTICS/PROXSUITE

- [#447 Update nanobind version to allow updating numpy](https://github.com/Simple-Robotics/proxsuite/pull/447)
   - Created 4 days ago, merged 3 days ago
   - Fix on nanobind.
   - Needed fix (require python-gil)
   - Potential issue with Ubuntu 22 ?
   - Bug on miniforge install also (hardcoded miniforge version)
   - Had to set Python_VERSION (copy of Python3_VERSION)

## 2026-02-09

### Technical discussions

#### coal-library/coal

 - Items to discuss:
   - [#809 The calculation of collision points between the small box and BVH_OBB is incorrect](https://github.com/coal-library/coal/issues/809)
       - Joris to check with Louis, ask for a script to reproduce the issue

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2844 Kinematics  Frame Hessian](https://github.com/stack-of-tasks/pinocchio/issues/2844)
       - Justin did answer, algorithm immplemented in Pinocchio4 (issue to be closed when released)


#### simple-robotics/aligator

 - Items to discuss:
   - [#391 bug: DynamicsFiniteDifferenceHelper lacks support for ExplicitDynamicsModel](https://github.com/Simple-Robotics/aligator/issues/391)
       - change in hierarchy 
       - contribution
       - Wilson to check

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#445 Solver returns PROXQP_PRIMAL_INFEASIBLE with small primal residual (8e-6) on sparse QP](https://github.com/Simple-Robotics/proxsuite/issues/445)
       - Lucas provided some guidance to help address the issue

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 59 days ago, updated 2 days ago, no status
   - Question regarding some older parts of the coal library (fcl/hpp-fcl), however this code is not used in Coal. Should we remove this code/modernize it ?
   - Not a priority. No need to modernize (put in a TODO).
   - There will be a new release of Coal (Coal v4) because breaking changes in API due to Pinocchio4).
- [#795 flake.lock: Update](https://github.com/coal-library/coal/pull/795)
   - Created 58 days ago, updated 27 days ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 59 days ago, updated 2 days ago, no status
- [#625 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/625)
   - Created 5 days ago, updated 5 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 509 days ago, updated 159 days ago, status to review
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 66 days ago, updated 4 days ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#390 Topic/pin4 fixes 2](https://github.com/Simple-Robotics/aligator/pull/390)
   - Created 5 days ago, updated 5 days ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 76 days ago, updated 51 days ago, no status
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 59 days ago, updated 2 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 34 days ago, updated 2 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#807 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4](https://github.com/coal-library/coal/pull/807)
   - Created 8 days ago, merged 6 days ago

#### STACK-OF-TASKS/EIGENPY

- [#624 build(deps): bump ros-industrial/industrial_ci from ba2a3d0f830f8051b356711a8df2fedfc5d256cf to 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d](https://github.com/stack-of-tasks/eigenpy/pull/624)
   - Created 7 days ago, merged 6 days ago
- [#623 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4](https://github.com/stack-of-tasks/eigenpy/pull/623)
   - Created 7 days ago, merged 6 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2843 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4](https://github.com/stack-of-tasks/pinocchio/pull/2843)
   - Created 7 days ago, merged 6 days ago
- [#2840 build(deps): bump ros-industrial/industrial_ci from ba2a3d0f830f8051b356711a8df2fedfc5d256cf to 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d](https://github.com/stack-of-tasks/pinocchio/pull/2840)
   - Created 14 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#446 build(deps): bump JamesIves/github-pages-deploy-action from 4.7.6 to 4.8.0](https://github.com/Simple-Robotics/proxsuite/pull/446)
   - Created 7 days ago, merged 6 days ago

## 2026-02-02

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2839 Switch CMake formatting from cmake-format to gersemi](https://github.com/stack-of-tasks/pinocchio/issues/2839)
       - Will be done in pinocchio 4

#### simple-robotics/proxsuite

 - Items to discuss:
   - [#445 Solver returns PROXQP_PRIMAL_INFEASIBLE with small primal residual (8e-6) on sparse QP](https://github.com/Simple-Robotics/proxsuite/issues/445)
       - A first check has been done, nothing seems incoherent
       - Reply in the issue (changing tolerance), check logs

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 52 days ago, updated 12 days ago, no status
- [#795 flake.lock: Update](https://github.com/coal-library/coal/pull/795)
   - Created 51 days ago, updated 20 days ago, no status
   - No time to work on it
- [#807 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4](https://github.com/coal-library/coal/pull/807)
   - Created 23 hours ago, updated 7 hours ago, no status
   - merged

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 52 days ago, updated 15 days ago, no status
- [#623 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4](https://github.com/stack-of-tasks/eigenpy/pull/623)
   - Created 7 hours ago, updated 7 hours ago, no status
- [#624 build(deps): bump ros-industrial/industrial_ci from ba2a3d0f830f8051b356711a8df2fedfc5d256cf to 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d](https://github.com/stack-of-tasks/eigenpy/pull/624)
   - Created 7 hours ago, updated 7 hours ago, no status
   - merged

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 502 days ago, updated 152 days ago, status to review
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 59 days ago, updated 28 days ago, no status
   - No time to work on it
- [#2840 build(deps): bump ros-industrial/industrial_ci from ba2a3d0f830f8051b356711a8df2fedfc5d256cf to 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d](https://github.com/stack-of-tasks/pinocchio/pull/2840)
   - Created 7 days ago, updated 7 days ago, no status
- [#2843 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4](https://github.com/stack-of-tasks/pinocchio/pull/2843)
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 69 days ago, updated 44 days ago, no status
   - Issue with SciPy test on ARM
   - Have to look if issue already exists on scipy
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 52 days ago, updated 5 days ago, no status
- [#446 build(deps): bump JamesIves/github-pages-deploy-action from 4.7.6 to 4.8.0](https://github.com/Simple-Robotics/proxsuite/pull/446)
   - Created 13 hours ago, updated 10 hours ago, no status
   - merged

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 27 days ago, updated 15 days ago, no status


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#805 Topic/patch modifs](https://github.com/coal-library/coal/pull/805)
   - Created 2 days ago, merged 2 days ago
- [#806 Update pixi lockfile](https://github.com/coal-library/coal/pull/806)
   - Created 1 days ago, merged 10 hours ago
- [#808 build(deps): bump ros-industrial/industrial_ci from ba2a3d0f830f8051b356711a8df2fedfc5d256cf to 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d](https://github.com/coal-library/coal/pull/808)
   - Created 23 hours ago, merged 7 hours ago

#### STACK-OF-TASKS/EIGENPY

- [#622 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/622)
   - Created 1 days ago, merged 9 hours ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2842 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2842)
   - Created 1 days ago, merged 10 hours ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#389 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/389)
   - Created 1 days ago, merged 9 hours ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#46 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/46)
   - Created 1 days ago, merged 10 hours ago
- [#44 build(deps): bump ros-industrial/industrial_ci from ba2a3d0f830f8051b356711a8df2fedfc5d256cf to 0f4bd2d1b926eac95fd6bc5bd1fcb3051a6e927d](https://github.com/Simple-Robotics/nanoeigenpy/pull/44)
   - Created 1 days ago, merged 10 hours ago
- [#45 build(deps): bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4](https://github.com/Simple-Robotics/nanoeigenpy/pull/45)
   - Created 1 days ago, merged 9 hours ago

## 2026-01-26

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 42 days ago, updated 2 days ago, no status
   - Wait review
- [#795 flake.lock: Update](https://github.com/coal-library/coal/pull/795)
   - Created 41 days ago, updated 10 days ago, no status
   - Red CI and PR not uptodate

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 42 days ago, updated 5 days ago, no status
   - Wait review

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 492 days ago, updated 142 days ago, status to review
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 49 days ago, updated 18 days ago, no status
   - Red CI and PR not uptodate

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 59 days ago, updated 34 days ago, no status
   - Red CI and PR not uptodate

- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 42 days ago, updated 10 hours ago, no status
   - Test bindings build from source with UV
       - Nice feedback
   - Wait review

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 17 days ago, updated 5 days ago, no status
   - Wait review
       - Joris must do his first review


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#803 Update lockfile because of pixi 0.63](https://github.com/coal-library/coal/pull/803)
   - Created 6 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#388 Update jrl-cmakemodules](https://github.com/Simple-Robotics/aligator/pull/388)
   - Created 6 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#444 Put an upper bound on numpy version (<2.4)](https://github.com/Simple-Robotics/proxsuite/pull/444)
   - Created 3 days ago, merged 3 days ago
- [#442 build(deps): bump actions/upload-artifact from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/442)
   - Created 21 days ago, merged 2 days ago
- [#441 build(deps): bump actions/download-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/441)
   - Created 21 days ago, merged 2 days ago
- [#440 build(deps): bump JamesIves/github-pages-deploy-action from 4.7.4 to 4.7.6](https://github.com/Simple-Robotics/proxsuite/pull/440)
   - Created 21 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#43 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/43)
   - Created 5 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#100 Update imgui submodule](https://github.com/Simple-Robotics/candlewick/pull/100)
   - Created 3 days ago, merged 3 days ago
- [#101 Update pixi lockfile + cli11 dep version](https://github.com/Simple-Robotics/candlewick/pull/101)
   - Created 3 days ago, merged 3 days ago
- [#102 Expose `Visualizer.toggleGui(value=None)`](https://github.com/Simple-Robotics/candlewick/pull/102)
   - Created 3 days ago, merged 3 days ago

## 2026-01-19

### Technical discussions

 - [name=Joris Vaillant] Politique de support Windows/OSX de la stack maestro
     - For the release on Pinocchio4, cleanup with deprecated versions (e.g., minimum version with Ubuntu 22 - LTS)
     - What about OSX (Apple Clang) or Windows ?
     - Apple clang not tested in current CI (no brew, just Conda)
     - Windows : recommendation not to use older MSVC compiler (19)
         - Visual Studio 2019 has extended support until April 2029
     - As part of the consortium, need to get information wrt build chains
 - [name=Pierre-Guillaume] Documentation et numero de version
     - Maestro vs chaque logiciel
         - distribution Maestro
         - stable vs devel (e.g., pinocchio 4 vs pinocchio 4.2)
     - Pointeurs entre logiciels
     - What the stability that we provide over long term (e.g, ubuntu-style)
     - ref https://calver.org/
 - [name=Joris Vaillant] Nanobind, custom scalar, casadi, cppad


#### coal-library/coal

 - Items to discuss:
   - [#804 GPU Support](https://github.com/coal-library/coal/issues/804)
       - Joris replied, closed
   - [#792 New primitive implementation](https://github.com/coal-library/coal/issues/792): no response since Dec 5 2025. The guy wants to open a PR. Just needs maintainer approval. 
       - Louis to answer

#### stack-of-tasks/eigenpy

 - Items to discuss:
   - [#621 Add runtime flag/constant to follow pybind/nanobind for runtime row vectors](https://github.com/stack-of-tasks/eigenpy/issues/621)
   - Vectors using line or column format, depending on the API. Must fix, conventions (eigenpy vs nanobind)
   - Wilson to link/better document the issue
   - New PR needed

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2837 Handle deprecation of top-level comma expression in array subscripts `-Wdeprecated-comma-subscript`](https://github.com/stack-of-tasks/pinocchio/issues/2837)

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 38 days ago, updated 1 days ago, no status
   - Antoine to squash commits, Joris to work on it
- [#795 flake.lock: Update](https://github.com/coal-library/coal/pull/795)
   - Created 37 days ago, updated 6 days ago, no status
   - Some issues, Ghuilem to check
- [#802 Enable specifying extra margins for objects in DynamicAABBTreeArray broadphase manager.](https://github.com/coal-library/coal/pull/802)
   - Created 4 days ago, updated 2 days ago, no status
   - Security margin in broadphase ? Not natively in coal because depends on the contraints of the application using Coal.
   - Broadphase wrapper specific to the application, general wrappers in Coal ?

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 38 days ago, updated 1 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 488 days ago, updated 138 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 107 days ago, updated 6 days ago, no status
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 45 days ago, updated 14 days ago, no status
   - Same problem as in Coal, Guilhem to check/fix

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 55 days ago, updated 30 days ago, no status
   - Same problem as in Coal, Guilhem to check/fix
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 38 days ago, updated 1 days ago, no status
- [#440 build(deps): bump JamesIves/github-pages-deploy-action from 4.7.4 to 4.7.6](https://github.com/Simple-Robotics/proxsuite/pull/440)
   - Created 17 days ago, updated 17 days ago, no status
   - Linked to nanobind issue, enforce numpy < 2.4 and merge
   - Joris to handle
- [#441 build(deps): bump actions/download-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/441)
   - Created 17 days ago, updated 17 days ago, no status
- [#442 build(deps): bump actions/upload-artifact from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/442)
   - Created 17 days ago, updated 17 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 13 days ago, updated 1 days ago, no status
   - Tested in Coal, using Fetch
   - Waiting for the merge in jrl-cmake-modules to incorporate v2

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#803 Update lockfile because of pixi 0.63](https://github.com/coal-library/coal/pull/803)
   - Created 2 days ago, merged 2 days ago
   - Update of pixi wrt not stable pixi lockfile related to pixi-build
   - Stable ABI ? starting in Python 3.12, cannot be activated everywhere. Maybe not usefull in our use case ?

#### STACK-OF-TASKS/PINOCCHIO

- [#2835 [ROS-O] Remove unused ROS_VERSION condition in package.xml](https://github.com/stack-of-tasks/pinocchio/pull/2835)
   - Created 5 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#383 Fix compatibility with ubuntu22.04 for real-time usage](https://github.com/Simple-Robotics/aligator/pull/383)
   - Created 45 days ago, merged 4 days ago
- [#387 Fix ubuntu CI](https://github.com/Simple-Robotics/aligator/pull/387)
   - Created 4 days ago, merged 3 days ago
- [#388 Update jrl-cmakemodules](https://github.com/Simple-Robotics/aligator/pull/388)
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#42 [fix] test_iterative_solvers.py: Increase MAX_ITER to 80000 for tests](https://github.com/Simple-Robotics/nanoeigenpy/pull/42)
   - Created 3 days ago, merged 3 days ago
- [#43 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/43)
   - Created 1 days ago, merged 1 days ago

## 2026-01-12

### News

 - [name=Joris] [Pinocchio 3.9 Release](https://github.com/stack-of-tasks/pinocchio/releases/tag/v3.9.0)
     - Last release before Pinocchio 4
     - Mostly about adding the elipsoid joint

### Technical discussions

 - [name=Joris] Branch/Tag protection rule to avoid bad push
     - Use mergify, or block push for other branches than devel, tags other then release
         - mergify : new service to learn
         - blocking rules (rulesets) : need to have exceptions for bots
     - what about forks ?
         - rules only on the main repository, not on the (personal) forks
     - Joris to implement rulesets first, investigate mergify
 - [name=Joris] Who should generate Proxsuite CMake Wheel package ?
     - Periodic updates required (Python, ...), bug reports (macos), ...
     - so need to decide who's in charge for this
         - Guilhem to take over, add the cereal package
         - will remote our pipeline when done
         

#### coal-library/coal

 - Items to discuss:
   - [#801 Delete the old `master` branch?](https://github.com/coal-library/coal/issues/801)
       - only release tags on devel
       - master never used, can be deleted
       - (already deleted on aligator, do the same on other repos)

#### simple-robotics/nanoeigenpy

 - Items to discuss:
   - [#41 Random fail in iterative_solvers test](https://github.com/Simple-Robotics/nanoeigenpy/issues/41)
       - Antoine and Lucas to check

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 31 days ago, updated 2 days ago, no status
   - all green
- [#795 nix: update for buildStandalone + eigen 5](https://github.com/coal-library/coal/pull/795)
   - Created 30 days ago, updated 4 days ago, no status
   - Pending for needed nano-eigenpy, now solved, work will restart

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 31 days ago, updated 16 hours ago, no status
   - all green (except nix)

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 481 days ago, updated 131 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 100 days ago, updated 82 days ago, no status
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 38 days ago, updated 7 days ago, no status
- [#2832 Ignore non-source files in Nix CI job](https://github.com/stack-of-tasks/pinocchio/pull/2832)
   - Created 11 days ago, updated 6 days ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#383 Fix compatibility with ubuntu22.04 for real-time usage](https://github.com/Simple-Robotics/aligator/pull/383)
   - Created 38 days ago, updated 2 days ago, no status
   - CI setup, still need to work on it (ubuntu 22 and 24)

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 48 days ago, updated 23 days ago, no status
   - eigen5 issue on arm, possibly a precision issue
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 31 days ago, updated 2 days ago, no status
   - Header added on uint128
- [#440 build(deps): bump JamesIves/github-pages-deploy-action from 4.7.4 to 4.7.6](https://github.com/Simple-Robotics/proxsuite/pull/440)
   - Created 10 days ago, updated 10 days ago, no status
   - Check issue https://github.com/wjakob/nanobind/issues/1259
- [#441 build(deps): bump actions/download-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/441)
   - Created 10 days ago, updated 10 days ago, no status
- [#442 build(deps): bump actions/upload-artifact from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/442)
   - Created 10 days ago, updated 10 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#40 Refactor CMake with JRL CMake Modules v2 (v2)](https://github.com/Simple-Robotics/nanoeigenpy/pull/40)
   - Created 6 days ago, updated 10 minutes ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#800 [pre-commit.ci] pre-commit autoupdate](https://github.com/coal-library/coal/pull/800)
   - Created 6 days ago, merged 5 days ago
   - 4 times a year, pre-commit updte on all projects
   - on some repos, check if merged can be done and if not, other jobs are not laucnhed, while on some other repos, the others jobs are laucnhed 

#### STACK-OF-TASKS/EIGENPY

- [#614 flake: use eigen 5.0.1 from nixpkgs](https://github.com/stack-of-tasks/eigenpy/pull/614)
   - Created 23 days ago, merged 6 days ago
- [#620 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/eigenpy/pull/620)
   - Created 6 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#386 Change uses of future-deprecated macro `PINOCCHIO_STD_VECTOR_WITH_EIGEN_ALLOCATOR` to `PINOCCHIO_ALIGNED_STD_VECTOR`](https://github.com/Simple-Robotics/aligator/pull/386)
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#443 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite/pull/443)
   - Created 6 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#39 Redefine typedefs for mapped sparse matrix for Eigen 5.x](https://github.com/Simple-Robotics/nanoeigenpy/pull/39)
   - Created 6 days ago, merged 6 days ago
- [#35 Nix: Eigen 5](https://github.com/Simple-Robotics/nanoeigenpy/pull/35)
   - Created 23 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#99 cmake: sync submodule](https://github.com/Simple-Robotics/candlewick/pull/99)
   - Created 5 days ago, merged 5 days ago

## 2026-01-05

### News

 - [name=Pierre-Guillaume] Last time with WebEx visio link (Inria changes provider).

### Technical discussions

 - [name=Joris] Closed issue relater to viser https://github.com/stack-of-tasks/pinocchio/issues/2829
     - issue with rendering, indeed there is a regression
     - previous PR of Alexis (LAAS intern), on Talos with STL vs DAE ?
     - To check with Florent
 - [name=Joris] Last release this week if Pinocchio 3.9
     - preparing for Pinocchio v4 stabilization and release
 - [name=Hugo] Using OSQP ?
     - new implementation in ProxSuite (ongoing)
     - another implementation by NYU https://github.com/machines-in-motion/mim_solvers



#### simple-robotics/candlewick

 - Items to discuss:
   - [#97 Crash of candlewick-visualizer and Metal assertion on macOS (Apple M4)](https://github.com/Simple-Robotics/candlewick/issues/97)

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 24 days ago, updated 18 days ago, no status
   - Review done, to be taken into account
   - Some tasks listed to be performed before merge
- [#795 flake.lock: Update](https://github.com/coal-library/coal/pull/795)
   - Created 23 days ago, updated 23 days ago, no status
   - Guilhem to check

#### STACK-OF-TASKS/EIGENPY

- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 24 days ago, updated 5 days ago, no status
   - First review by Joris
- [#614 flake: use eigen 5.0.1 from nixpkgs](https://github.com/stack-of-tasks/eigenpy/pull/614)
   - Created 16 days ago, updated 16 days ago, no status
   - Eigen 5 now available in Nix
   - Rebase and then merge
- [#619 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/619)
   - Created 1 days ago, updated 1 days ago, no status
   - May conflict with [#614](https://github.com/stack-of-tasks/eigenpy/pull/614)

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 474 days ago, updated 124 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 93 days ago, updated 75 days ago, no status
   - Possibly standby due to similar work in Pinocchio 4
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 31 days ago, updated 5 hours ago, no status
   - Guilhem will work on it
- [#2832 Ignore non-source files in Nix CI job](https://github.com/stack-of-tasks/pinocchio/pull/2832)
   - Created 4 days ago, updated 4 days ago, no status
   - Cache was possibly full (not Github cache, external S# service)

#### SIMPLE-ROBOTICS/ALIGATOR

- [#383 Fix compatibility with ubuntu22.04 for real-time usage](https://github.com/Simple-Robotics/aligator/pull/383)
   - Created 32 days ago, updated 30 days ago, no status
   - Nothing done here, to be done after Pinocchio 4 release

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 41 days ago, updated 16 days ago, no status
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 24 days ago, updated 5 days ago, no status
   - From this PR, it shows CI Conda could be fully replaced with Pixi
- [#440 build(deps): bump JamesIves/github-pages-deploy-action from 4.7.4 to 4.7.6](https://github.com/Simple-Robotics/proxsuite/pull/440)
   - Created 3 days ago, updated 3 days ago, no status
   - CI conda is failing due to assert in Nanobind binding
   - Joris investigates
- [#441 build(deps): bump actions/download-artifact from 6 to 7](https://github.com/Simple-Robotics/proxsuite/pull/441)
   - Created 3 days ago, updated 3 days ago, no status
   - Same than 440
- [#442 build(deps): bump actions/upload-artifact from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/442)
   - Created 3 days ago, updated 3 days ago, no status
   - Same than 440

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#35 Nix: Eigen 5](https://github.com/Simple-Robotics/nanoeigenpy/pull/35)
   - Created 16 days ago, updated 16 days ago, no status
- PR on JRLCmakeModule2 should be re-opened

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#796 Update pixi lockfile](https://github.com/coal-library/coal/pull/796)
   - Created 4 days ago, merged 2 days ago
- [#799 build(deps): bump peter-evans/create-pull-request from 7 to 8](https://github.com/coal-library/coal/pull/799)
   - Created 4 days ago, merged 2 days ago
- [#798 build(deps): bump actions/cache from 4 to 5](https://github.com/coal-library/coal/pull/798)
   - Created 4 days ago, merged 2 days ago
- [#797 build(deps): bump ros-industrial/industrial_ci from eb3ea328ff056aa2435d5b3493e7e2929c310f8e to ba2a3d0f830f8051b356711a8df2fedfc5d256cf](https://github.com/coal-library/coal/pull/797)
   - Created 4 days ago, merged 2 days ago

#### STACK-OF-TASKS/EIGENPY

- [#615 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/615)
   - Created 4 days ago, merged 2 days ago
- [#616 build(deps): bump peter-evans/create-pull-request from 7 to 8](https://github.com/stack-of-tasks/eigenpy/pull/616)
   - Created 3 days ago, merged 2 days ago
- [#618 build(deps): bump actions/cache from 4 to 5](https://github.com/stack-of-tasks/eigenpy/pull/618)
   - Created 3 days ago, merged 2 days ago
- [#617 build(deps): bump ros-industrial/industrial_ci from eb3ea328ff056aa2435d5b3493e7e2929c310f8e to ba2a3d0f830f8051b356711a8df2fedfc5d256cf](https://github.com/stack-of-tasks/eigenpy/pull/617)
   - Created 3 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2833 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2833)
   - Created 4 days ago, merged 2 days ago
- [#2830 Simplify and fix DAE loading in Viser visualizer](https://github.com/stack-of-tasks/pinocchio/pull/2830)
   - Created 4 days ago, merged 2 days ago
- [#2831 Add RoboPlan, PlaCo, and CRISP controllers to open source projects](https://github.com/stack-of-tasks/pinocchio/pull/2831)
   - Created 4 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#385 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/385)
   - Created 4 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#36 Revert "Refactor CMake with JRL CMake Modules v2"](https://github.com/Simple-Robotics/nanoeigenpy/pull/36)
   - Created 15 days ago, merged 5 days ago
- [#37 Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/37)
   - Created 4 days ago, merged 2 days ago
- [#38 build(deps): bump actions/cache from 4 to 5](https://github.com/Simple-Robotics/nanoeigenpy/pull/38)
   - Created 4 days ago, merged 2 days ago

## 2025-12-15

### News

 - [name=Joris Vaillant] Ellispoid joint merged into Pinocchio
     - new joint, important for biomechanics (elbow, knee)
     - upcomming will be spline joint (january-february)
     - each new joint is breaking hpp project (missing an example)
     - hpp, only parse URDF, so limited joint collection, but each new joint breaks hpp
     - in upcoming Pinocchio4, new API to copy joint collection
     - having multiple collections in Pinocchio would greatly increase the build time (CI)
     - joint collection URDF
         - for python bindings, provide the lib with everything
         - hpp vs default collection
             - cannot cast currently
             - no difference in terms of classes

### Technical discussions

 - [name=Antoine] PR for jrl-cmakemodule-v2: merge in the repository, then in side repository using jrl-cmakemodule
     - PR also for updates for the projects coal, proxsuite, eigenpy, nanoeigenpy
     - Wait for Pinocchio4 release
     - simple, pycppad, aligator : see how to update (check that people can use the v2)

#### coal-library/coal

 - Items to discuss:
   - [#793 [feature request] Make assimp optional](https://github.com/coal-library/coal/issues/793)
       - huge dependency
       - assimp not the fastest / best
       - use loaders per file type

### PR to review

#### COAL-LIBRARY/COAL

- [#794 Refactor CMake with JRL CMake Modules v2](https://github.com/coal-library/coal/pull/794)
   - Created 3 days ago, updated 2 days ago, no status
   - Joris will start with eigenpy, nanoeigenpy (easier, start of the dependencies)
- [#795 flake.lock: Update](https://github.com/coal-library/coal/pull/795)
   - Created 2 days ago, updated 2 days ago, no status
   - Guilhem to check
   - Keeo the CI tests for split of the binding  (but only in Pixi, not required for Nix ?)

#### STACK-OF-TASKS/EIGENPY

- [#611 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/611)
   - Created 11 days ago, updated 11 days ago, no status
- [#612 Refactor CMake with JRL CMake Modules v2](https://github.com/stack-of-tasks/eigenpy/pull/612)
   - Created 3 days ago, updated 2 days ago, no status
   - CI started

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 453 days ago, updated 103 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 72 days ago, updated 54 days ago, no status
   - Scipy does not compile with Eigen5
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 10 days ago, updated 10 days ago, no status
- [#2826 build(deps): bump ros-industrial/industrial_ci from eb3ea328ff056aa2435d5b3493e7e2929c310f8e to ba2a3d0f830f8051b356711a8df2fedfc5d256cf](https://github.com/stack-of-tasks/pinocchio/pull/2826)
   - Created 6 hours ago, updated 6 hours ago, no status
   - Can the ROS CI be launched locally ?
   - Yes, but not exactly the same
- [#2827 build(deps): bump peter-evans/create-pull-request from 7 to 8](https://github.com/stack-of-tasks/pinocchio/pull/2827)
   - Created 6 hours ago, updated 6 hours ago, no status
- [#2828 build(deps): bump actions/cache from 4 to 5](https://github.com/stack-of-tasks/pinocchio/pull/2828)
   - Created 6 hours ago, updated 4 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#383 Fix compatibility with ubuntu22.04 for real-time usage](https://github.com/Simple-Robotics/aligator/pull/383)
   - Created 10 days ago, updated 9 days ago, no status
   - PR to be taken over by Joris, but not priority (for jan 2026)
   - Already some formatter, so compatible with fmt 8 and 12
       - between 8 and 10, specialization with osstreamformatter operator vs another class
       - should change code in aligator to ditch operator and use fmt formater instead
       - use alias to implement println in fmt8 (check namespace also)

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 20 days ago, updated 20 days ago, no status
   - blocked by scipy - update of nix package (not a proxsuite issue)
- [#437 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/proxsuite/pull/437)
   - Created 3 days ago, updated 2 days ago, no status
   - Launch CI, Joris to check
- [#438 Patch solver settings issue in API docs](https://github.com/Simple-Robotics/proxsuite/pull/438)
   - Created 2 days ago, updated 2 days ago, no status
   - To check (Joris): primal infinesity solving

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#28 Refactor CMake with JRL CMake Modules v2](https://github.com/Simple-Robotics/nanoeigenpy/pull/28)
   - Created 3 days ago, updated 1 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#789 Remove windows.h and fixes some warnings](https://github.com/coal-library/coal/pull/789)
   - Created 13 days ago, merged 5 days ago
   - Code simplification, problematic include

#### STACK-OF-TASKS/PINOCCHIO

- [#2824 build(deps): bump actions/checkout from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2824)
   - Created 7 days ago, merged 6 days ago
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 52 days ago, merged 3 days ago
   - See news/discussion

#### SIMPLE-ROBOTICS/ALIGATOR

- [#384 Fix build without pinocchio](https://github.com/Simple-Robotics/aligator/pull/384)
   - Created 3 days ago, merged 3 days ago
   - Bug fix

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#27 ci: setup dependabot for github-actions](https://github.com/Simple-Robotics/nanoeigenpy/pull/27)
   - Created 3 days ago, merged 3 days ago
- [#29 build(deps): bump actions/checkout from 4 to 6](https://github.com/Simple-Robotics/nanoeigenpy/pull/29)
   - Created 3 days ago, merged 3 days ago
- [#32 build(deps): bump prefix-dev/setup-pixi from 0.8.10 to 0.9.3](https://github.com/Simple-Robotics/nanoeigenpy/pull/32)
   - Created 3 days ago, merged 3 days ago
- [#33 pixi: Update pixi lockfile](https://github.com/Simple-Robotics/nanoeigenpy/pull/33)
   - Created 2 days ago, merged 2 days ago
   - Manual update
   - Check CI/cron since job not launched
- [#31 build(deps): bump peter-evans/create-pull-request from 7 to 8](https://github.com/Simple-Robotics/nanoeigenpy/pull/31)
   - Created 3 days ago, merged 2 days ago
- [#30 build(deps): bump ros-industrial/industrial_ci from e3d16c224caf4832cf68e74093eb70f3a979b4cc to eb3ea328ff056aa2435d5b3493e7e2929c310f8e](https://github.com/Simple-Robotics/nanoeigenpy/pull/30)
   - Created 3 days ago, merged 2 days ago

## 2025-12-08

### News

 - [name=PG&Friends] Agimus meeting: LAAS and PAL Robotics engineers joined the event

### Technical discussions

 - [name=Joris] Aligator and Ubuntu 22.04
     - linked to PR https://github.com/Simple-Robotics/aligator/pull/383
         - PR following the Agimus meeting
     - fmt API changes between 8 and 12
     - mimalloc
     - Boost (v1.74 on u 22.04, v1.83 on ubuntu 24.04)
     - migrate from fmt to spdlog (https://github.com/gabime/spdlog) ?
         - fmt string 
     - once completed, put back CI with Ubuntu 22.04

#### coal-library/coal

 - Items to discuss:
   - [#792 New primitive implementation](https://github.com/coal-library/coal/issues/792)
       - Need for primitive design, Louis has been notified
   - [#790 Improve performance of the clipping algorithm](https://github.com/coal-library/coal/issues/790)
       - Louis will be looking at the method implementation
   - [#785 Build warnings on Windows](https://github.com/coal-library/coal/issues/785)
       - Boost test vs catch2 vs google bench


#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2820 [Feature]: Add compatibility with libsdformat >= 15](https://github.com/stack-of-tasks/pinocchio/issues/2820)
       - task for later, Joris will investigate later
   - [#2819 [Feature]: Replace `boost::variant` by `boost::variant::variant2`](https://github.com/stack-of-tasks/pinocchio/issues/2819)
       - avoid hacks
       - improving build timing (slightly at the project scale)
       - not for now (breaking change)

#### simple-robotics/aligator

 - Items to discuss:
   - [#381 ArenaMatrix not exposed to Python](https://github.com/Simple-Robotics/aligator/issues/381)
       - Fixed in nanoeigenpy (but switch from eigenpy to nanoeigenpy is not for now)

### PR to review

#### COAL-LIBRARY/COAL

- [#789 Remove windows.h and fixes some warnings](https://github.com/coal-library/coal/pull/789)
   - Created 6 days ago, updated 6 days ago, no status
   - Joris to check this week

#### STACK-OF-TASKS/EIGENPY

- [#611 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/611)
   - Created 4 days ago, updated 4 days ago, no status
   - Nix update

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 446 days ago, updated 96 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 65 days ago, updated 47 days ago, no status
   - No progress
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 45 days ago, updated 2 days ago, no status
   - Some tests failing, to be investigated
- [#2823 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2823)
   - Created 3 days ago, updated 3 days ago, no status
- [#2824 build(deps): bump actions/checkout from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2824)
   - Created 6 hours ago, updated 6 hours ago, no status
   - Pixi build has been broken further to a pixi update, to be investigated

#### SIMPLE-ROBOTICS/ALIGATOR

- [#383 Fix compatibility with ubuntu22.04 for real-time usage](https://github.com/Simple-Robotics/aligator/pull/383)
   - Created 3 days ago, updated 2 days ago, no status
   - Breaks the build for other platforms
   - can not be accepted as is

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 13 days ago, updated 13 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#786 Update pixi lockfile](https://github.com/coal-library/coal/pull/786)
   - Created 7 days ago, merged 6 days ago
- [#787 build(deps): bump actions/checkout from 5 to 6](https://github.com/coal-library/coal/pull/787)
   - Created 6 days ago, merged 6 days ago
- [#788 build(deps): bump prefix-dev/setup-pixi from 0.9.2 to 0.9.3](https://github.com/coal-library/coal/pull/788)
   - Created 6 days ago, merged 6 days ago

#### STACK-OF-TASKS/EIGENPY

- [#608 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/608)
   - Created 7 days ago, merged 6 days ago
- [#609 build(deps): bump actions/checkout from 5 to 6](https://github.com/stack-of-tasks/eigenpy/pull/609)
   - Created 6 days ago, merged 5 days ago
- [#610 build(deps): bump prefix-dev/setup-pixi from 0.9.2 to 0.9.3](https://github.com/stack-of-tasks/eigenpy/pull/610)
   - Created 6 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2809 Add Realtime Sanitizer (RTsan) support](https://github.com/stack-of-tasks/pinocchio/pull/2809)
   - Created 17 days ago, merged 6 days ago
- [#2817 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2817)
   - Created 7 days ago, merged 5 days ago
- [#2821 Fix RTSan test integration (fix #2809)](https://github.com/stack-of-tasks/pinocchio/pull/2821)
   - Created 4 days ago, merged 2 days ago
   - Desactivate CI on ARM architecture due to bug in mutex
   - Since we are checking for dynamic allocation, ok to just check on linux since they are the same on intel and arm

#### SIMPLE-ROBOTICS/ALIGATOR

- [#379 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/379)
   - Created 7 days ago, merged 6 days ago
- [#380 Update jrl-cmakemodule submodule](https://github.com/Simple-Robotics/aligator/pull/380)
   - Created 6 days ago, merged 6 days ago
- [#382 Fix for LogResidualCost](https://github.com/Simple-Robotics/aligator/pull/382)
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#436 build(deps): bump actions/checkout from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/436)
   - Created 6 days ago, merged 5 days ago
- [#435 build(deps): bump JamesIves/github-pages-deploy-action from 4.7.3 to 4.7.4](https://github.com/Simple-Robotics/proxsuite/pull/435)
   - Created 6 days ago, merged 5 days ago


## 2025-12-01

### News

### Technical discussions

 - [name=Joris Vaillant] JRL-CMakeModules 2 sur le repo jrl-cmakemodules
     - Licence : 
         - BSD-3 clause for v2 (with also dependencies with Mit, Boost)
         - v1 has a bunch of licences (GPL, BSD, MIT ....)
     - At some point, v1 code will be removed
     - Some willow people will be maintainers for the project
 - [name=Wilson Jallet] C++17 in Pinocchio
     - specialisation de template / constexpr
     - lister et mettra a jour quand Pinocchio 4 pret a etre releaser
     - Boost -> std optional
     - Boost::variant : faire une release majeure de maintenance ?

#### coal-library/coal

 - Items to discuss:
   - [#785 Build warnings on Windows](https://github.com/coal-library/coal/issues/785): investigation ongoing

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2816 [Bug]: Constraint_models are not updated when building a reduced model](https://github.com/stack-of-tasks/pinocchio/issues/2816)
       - API to be deprecated in Pinocchio v4, the change will not be done in this version
       - Possibly add the feature in v4
       - Joris to answer
   - [#2815 [Feature]: Remove Eigen memory alignment management](https://github.com/stack-of-tasks/pinocchio/issues/2815)

### PR to review

#### COAL-LIBRARY/COAL

- [#786 Update pixi lockfile](https://github.com/coal-library/coal/pull/786)
   - Created 2 hours ago, updated 2 hours ago, no status
   - Merged

#### STACK-OF-TASKS/EIGENPY

- [#608 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/608)
   - Created 2 hours ago, updated 2 hours ago, no status
   - Merged

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 439 days ago, updated 89 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 58 days ago, updated 40 days ago, no status
   - No change so far
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 38 days ago, updated 3 days ago, no status
   - Documentation added, need to rework motion subspace, almost finished
- [#2809 Add Realtime Sanitizer (RTsan) support](https://github.com/stack-of-tasks/pinocchio/pull/2809)
   - Created 10 days ago, updated 2 days ago, no status
   - Merged
   - helped isolate algorithms in Pinocchio that do dynamic allocations
- [#2817 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2817)
   - Created 2 hours ago, updated 2 hours ago, no status
   - CI says no, to be investigated by Joris

#### SIMPLE-ROBOTICS/ALIGATOR

- [#379 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/379)
   - Created 2 hours ago, updated 2 hours ago, no status
   - Merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#434 flake.lock: Update](https://github.com/Simple-Robotics/proxsuite/pull/434)
   - Created 6 days ago, updated 6 days ago, no status

### PR merged within the week

#### STACK-OF-TASKS/PINOCCHIO

- [#2811 Fix doxygen document hierarchy](https://github.com/stack-of-tasks/pinocchio/pull/2811)
   - Created 9 days ago, merged 6 days ago
- [#2807 Fix appendModel issue when a frame have non null transformation](https://github.com/stack-of-tasks/pinocchio/pull/2807)
   - Created 10 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#432 Correction of update status PROXQP_SOLVED_CLOSEST_FEASIBLE in dense backend](https://github.com/Simple-Robotics/proxsuite/pull/432)
   - Created 8 days ago, merged 6 days ago
- [#433 Unit tests, Maros Meszaros: Redefine function load_qp](https://github.com/Simple-Robotics/proxsuite/pull/433)
   - Created 8 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#26 Fix typo _MSVC_LAG -> _MSVC_LANG](https://github.com/Simple-Robotics/nanoeigenpy/pull/26)
   - Created 5 days ago, merged 5 days ago
   - Check for the same typo in Aligator, other projects
 
## 2025-11-24

### News

 - [name=Guilhem] Repology https://repology.org/
     - monitoring

### Technical discussions

 - [name=Joris] Upcomming discussion for where to host the new version of jrl-cmakemodule

#### coal-library/coal

 - Items to discuss:
   - [#784 DynamicAABBTreeCollisionManager result error detected](https://github.com/coal-library/coal/issues/784)
       - Joris a demande un script pour pouvopir reproduire, en attente

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2810 [Bug]: Sensor frames are reordered after buildModel() instead of preserving insertion order](https://github.com/stack-of-tasks/pinocchio/issues/2810)
       - nouvelle API de model graph, frames pas dans le meme ordre
       - de quel cote faire le mapping
   - [#2808 [Feature]: How to add limit constraints automatically when solve ik](https://github.com/stack-of-tasks/pinocchio/issues/2808)
       - not pinocchio, maybe refer to LoIK, PINK, TSID
       - can be closed

### PR to review

#### STACK-OF-TASKS/PINOCCHIO


- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 432 days ago, updated 82 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 51 days ago, updated 33 days ago, no status
   - Guilhem working on it 
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 31 days ago, updated 2 days ago, no status
   - ellisoid cannot be reversed currently
   - should plan for a reverse joint in pinocchio (low priority)
   - potentially same problem for joint spline (to check)
- [#2807 Fix appendModel issue when a frame have non null transformation](https://github.com/stack-of-tasks/pinocchio/pull/2807)
   - Created 3 days ago, updated 2 days ago, no status
   - bug when 3 frames attached to a joint with inertia, other corner cases
   - fixed, TU added, last comment to check
   - will be merged soon
- [#2809 Add Realtime Sanitizer (RTsan) support](https://github.com/stack-of-tasks/pinocchio/pull/2809)
   - Created 3 days ago, updated 1 days ago, no status
   - RTSan
   - adds pixi task (debug build)
   - checks if non deterministic event (compile and/or run time)
       - malloc, mutex lock, ....
- [#2811 Fix doxygen document hierarchy](https://github.com/stack-of-tasks/pinocchio/pull/2811)
   - Created 2 days ago, updated 2 days ago, no status
   - Can be merged (Joris will do it)
- [#2812 build(deps): bump actions/checkout from 5 to 6](https://github.com/stack-of-tasks/pinocchio/pull/2812)
   - Created 6 hours ago, updated 6 hours ago, no status
    - merged

#### SIMPLE-ROBOTICS/PROXSUITE


- [#432 Correction of update status PROXQP_SOLVED_CLOSEST_FEASIBLE in dense backend](https://github.com/Simple-Robotics/proxsuite/pull/432)
   - Created 1 days ago, updated 1 days ago, no status
   - Fix issue (infeasible problem, solving the closest one)
   - can be merged
- [#433 Unit tests, Maros Meszaros: Redefine function load_qp](https://github.com/Simple-Robotics/proxsuite/pull/433)
   - Created 1 days ago, updated 20 hours ago, no status
   - Fixed, with the other orthogonal PR above 
   - Still need to investigate the initialization issue with eigen5 (forn 20 to 700 seconds)

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#781 Fix module name in nanobind_add_stub](https://github.com/coal-library/coal/pull/781)
   - Created 13 days ago, merged 6 days ago
   - Fix naming

#### STACK-OF-TASKS/PINOCCHIO

- [#2793 Add color support for robot meshes in Viser](https://github.com/stack-of-tasks/pinocchio/pull/2793)
   - Created 38 days ago, merged 4 days ago
   - Fixed, but no TU on viser for now
- [#2806 Add more cache and temporary files to gitignore](https://github.com/stack-of-tasks/pinocchio/pull/2806)
   - Created 3 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#378 Add two frame equality residual](https://github.com/Simple-Robotics/aligator/pull/378)
   - Created 5 days ago, merged 4 days ago
   - Related to Agimus project, follow a spline

#### SIMPLE-ROBOTICS/PROXSUITE

- [#427 nix: add build with eigen 5, ref #426](https://github.com/Simple-Robotics/proxsuite/pull/427)
   - Created 27 days ago, merged 6 days ago
- [#431 Fix compilation error using Apple Clang (version 17.0.0).](https://github.com/Simple-Robotics/proxsuite/pull/431)
   - Created 2 days ago, merged 2 days ago


## 2025-11-17

### Technical discussions

- [name={Pierre-Guillaume}] Previous weeks
    - Antoine to discuss with Joris wrt [#371 Windows support](https://github.com/Simple-Robotics/aligator/issues/371) (template instanciation)
    - Attente refactoring Aligator ?
        - Pas prioritaire, le support Windows peut etre lance
- [name={Joris}] Presentations on memory allocators ? (PMR-C++17)
- [name={Wilson}] Eigen 5.0.1 released
    - Nix should be ok
    - Waiting on [this PR for conda](https://github.com/conda-forge/eigen-feedstock/pull/49) before the recipe is updated for 3.4.1 & 5.x

#### coal-library/coal

 - Items to discuss:
   - [#784 DynamicAABBTreeCollisionManager result error detected](https://github.com/coal-library/coal/issues/784)
       - Joris to check this week

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2805 modelAppend with URDF-Submodel with fixed Joints](https://github.com/stack-of-tasks/pinocchio/issues/2805)
       - Joris to check this week

#### simple-robotics/aligator

 - Items to discuss:
   - [#374 Adding the possibility to activate and deactivate constraints at will](https://github.com/Simple-Robotics/aligator/issues/374)
       - Would need changes in both backend/frontend, to investigate

### PR to review

#### COAL-LIBRARY/COAL

- [#781 Fix module name in nanobind_add_stub](https://github.com/coal-library/coal/pull/781)
   - Created 6 days ago, updated 4 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 425 days ago, updated 75 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 44 days ago, updated 26 days ago, no status
   - Last week: 
       - Dependency issue (Pin3 -> CaSadi -> ProxSuite)
       - Still pending
- [#2793 Add color support for robot meshes in Viser](https://github.com/stack-of-tasks/pinocchio/pull/2793)
   - Created 31 days ago, updated 2 days ago, no status
   - Local test is not failing, need to fix try/catch blocks
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 24 days ago, updated 3 days ago, no status
   - Ongoing discussions with Pierre Puchaud, Joris to work on the PR
- [#2799 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2799)
   - Created 16 days ago, updated 16 days ago, no status
   - Already another PR modifying the lockfile, modif will come in December
   - Closed

#### SIMPLE-ROBOTICS/PROXSUITE

- [#423 Add initial pixi support](https://github.com/Simple-Robotics/proxsuite/pull/423)
   - Created 41 days ago, updated 34 days ago, status to review
   - Last week : Waiting for Joris - May potentially be closed as another branch for jrl-cmake-module2 adds more support
   - Closed: done in next PR
- [#427 nix: add build with eigen 5, ref #426](https://github.com/Simple-Robotics/proxsuite/pull/427)
   - Created 20 days ago, updated 6 days ago, no status
   - Last week : Ongoing work (should be done soon)
   - TU was ok on Eigen3, fails on Eigen5
   - Numerical precision issue in Eigen
       - Lucas to have a quick look ?
   - In parallel, Joris to discuss with Guilhem if ok to merge

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#783 Contact patch simplifier](https://github.com/coal-library/coal/pull/783)
   - Created 4 days ago, merged 4 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2803 build(deps): bump prefix-dev/setup-pixi from 0.9.2 to 0.9.3](https://github.com/stack-of-tasks/pinocchio/pull/2803)
   - Created 7 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#373 Fixes around parallelisation](https://github.com/Simple-Robotics/aligator/pull/373)
   - Created 4 days ago, merged 3 days ago
   - missing parameter (default 1 for openmp) 
- [#376 core: have `TrajOptProblem::replaceStageCircular()` return ejected first stage](https://github.com/Simple-Robotics/aligator/pull/376)
   - Created 3 days ago, merged 3 days ago
- [#375 Small fixes for pixi run build and tracy integrations](https://github.com/Simple-Robotics/aligator/pull/375)
   - Created 3 days ago, merged 3 days ago
- [#377 Adding aligator parallel + openMP documentation](https://github.com/Simple-Robotics/aligator/pull/377)
   - Created 3 days ago, merged 2 days ago
   - Added advanced documentation

## 2025-11-10

### Technical discussions

 - [name=Guilhem] Nouvelles release jrl-cmake-modules pour ROS (pb lie a la ci de ros qui a besoin du .deb, uniquement possible via une release).
     - https://github.com/jrl-umi3218/jrl-cmakemodules/pull/790
     - Issue with install location share vs lib (and Unix vs Windows - check ref in issue - butmostly convention)
     - Architecture independant projects (python, cmake, header only, ...) in share.
- [name=Hugo] What about CMake 4 ? 
    - SOFA core/python work with CMake4. Lots of work wrt dependencies.
    - CMake4 is now tested and compatible with the Maestro software stack
    - See the [work done on Nix](https://github.com/NixOS/nixpkgs/issues/445447)

#### simple-robotics/aligator

 - Items to discuss:
   - [#371 Windows Support](https://github.com/Simple-Robotics/aligator/issues/371)
       - Croccodyl is a dependency, and does not work on Windows.
       - Croccodyl is not required. Can remove for Windows
       - Antoine to discuss with Joris on that (tmeplate instanciation)

### PR to review

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 418 days ago, updated 68 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 37 days ago, updated 19 days ago, no status
   - Dependency issue (Pin3 -> CaSadi -> ProxSuite)
   - Still pending
   - SOFA : How to handle blocked PR waiting for another ?
       - PR in title of PR : Based on #xx + [GitHub label](https://github.com/sofa-framework/sofa/issues?q=state%3Aopen%20label%3A%22pr%3A%20based%20on%20previous%20PR%22)
- [#2793 Add color support for robot meshes in Viser](https://github.com/stack-of-tasks/pinocchio/pull/2793)
   - Created 24 days ago, updated 2 days ago, no status
- [#2794 Update renamed dependency](https://github.com/stack-of-tasks/pinocchio/pull/2794)
   - Created 23 days ago, updated 18 days ago, no status
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 17 days ago, updated 2 days ago, no status
- [#2799 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2799)
   - Created 9 days ago, updated 9 days ago, no status
- [#2803 build(deps): bump prefix-dev/setup-pixi from 0.9.2 to 0.9.3](https://github.com/stack-of-tasks/pinocchio/pull/2803)
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#423 Add initial pixi support](https://github.com/Simple-Robotics/proxsuite/pull/423)
   - Created 34 days ago, updated 27 days ago, status to review
   - Waiting for Joris - May potentially be closed as another branch for jrl-cmake-module2 adds more support
- [#427 nix: add build with eigen 5, ref #426](https://github.com/Simple-Robotics/proxsuite/pull/427)
   - Created 13 days ago, updated 4 days ago, no status
   - Ongoing work (should be done soon)

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#774 Update pixi.toml](https://github.com/coal-library/coal/pull/774)
   - Created 17 days ago, merged 5 days ago
   - Minimal Python, ccache, clang/gcc ... (smae PR on other projects)
- [#780 Activate pixi build on Windows](https://github.com/coal-library/coal/pull/780)
   - Created 4 days ago, merged 4 days ago

#### STACK-OF-TASKS/EIGENPY

- [#607 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/607)
   - Created 6 days ago, merged 6 days ago
- [#603 Update pixi.toml](https://github.com/stack-of-tasks/eigenpy/pull/603)
   - Created 19 days ago, merged 4 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2800 Update SDF support include path in CMakeLists](https://github.com/stack-of-tasks/pinocchio/pull/2800)
   - Created 6 days ago, merged 5 days ago
- [#2802 Update pixi.toml](https://github.com/stack-of-tasks/pinocchio/pull/2802)
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#372 add missing link against Eigen3::Eigen](https://github.com/Simple-Robotics/aligator/pull/372)
   - Created 4 days ago, merged 4 days ago
- [#369 Update pixi.toml for pixi 0.58.0](https://github.com/Simple-Robotics/aligator/pull/369)
   - Created 12 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#25 Update pixi.toml](https://github.com/Simple-Robotics/nanoeigenpy/pull/25)
   - Created 4 days ago, merged 3 days ago


## 2025-11-03

### News

 - [name=Joris] Départ de Mégane et arrivée de Jeanne

### Technical discussions

 - [name=Joris] Check organisation rules in Github
 - 
#### simple-robotics/proxsuite

 - Items to discuss:
   - [#426 eigen 5 support](https://github.com/Simple-Robotics/proxsuite/issues/426)
       - must activate all dependencies (casadi depends on proxsuite)
       - hard to track, no time yet to investigate
       - ignore these 3 tests temporarily ?

### PR to review

#### COAL-LIBRARY/COAL

- [#774 Update pixi.toml](https://github.com/coal-library/coal/pull/774)
   - Created 10 days ago, updated 3 days ago, no status
       - Issue with install path when using pixi build on Windows
       - pixi build will allow to have source dependencies
       - Wilson to check

#### STACK-OF-TASKS/EIGENPY

- [#603 Update pixi.toml](https://github.com/stack-of-tasks/eigenpy/pull/603)
   - Created 12 days ago, updated 3 days ago, no status
       - same as above
       - Wilson to check

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 411 days ago, updated 61 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 30 days ago, updated 12 days ago, no status
   - waiting for proxsuite on eigen5
- [#2793 Add color support for robot meshes in Viser](https://github.com/stack-of-tasks/pinocchio/pull/2793)
   - Created 17 days ago, updated 12 days ago, no status
   - no time yet, low priority
- [#2794 Update renamed dependency](https://github.com/stack-of-tasks/pinocchio/pull/2794)
   - Created 16 days ago, updated 11 days ago, no status
   - (can be closed - see previous week - fixed in pinocchio4)
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 10 days ago, updated 1 days ago, no status
   - Joris to review in the following weeks
- [#2799 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2799)
   - Created 2 days ago, updated 2 days ago, no status
   - Maintenance PR. all read because split in example-data-robot (split in 2 with loaders in separate project)
   - Need to explain to many people
   - will need to update all the projects that depend on thsi

#### SIMPLE-ROBOTICS/ALIGATOR

- [#369 Update pixi.toml for pixi 0.58.0](https://github.com/Simple-Robotics/aligator/pull/369)
   - Created 5 days ago, updated 4 days ago, no status
   - Joris to check
- [#370 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/370)
   - Created 2 days ago, updated 2 days ago, no status
   - Close (and do the manual fix in #369)

#### SIMPLE-ROBOTICS/PROXSUITE

- [#423 Add initial pixi support](https://github.com/Simple-Robotics/proxsuite/pull/423)
   - Created 27 days ago, updated 20 days ago, status to review
   - Need for the same PR (coal, eigenpy) to be merged to do the same here
- [#427 nix: add build with eigen 5, ref #426](https://github.com/Simple-Robotics/proxsuite/pull/427)
   - Created 6 days ago, updated 6 days ago, no status
   - Same error wrt eigen5 changes in random test (takes more time to converge)
   - Valgrind does not report anything
   - Lucas to check (later)
   - Ignore the tests for now so that Nix CI is green, so that can be merged (nix is mandatory)

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#776 Update pixi lockfile](https://github.com/coal-library/coal/pull/776)
   - Created 2 days ago, merged 1 days ago
- [#777 build(deps): bump prefix-dev/setup-pixi from 0.9.1 to 0.9.2](https://github.com/coal-library/coal/pull/777)
   - Created 1 days ago, merged 9 hours ago
- [#778 build(deps): bump astral-sh/setup-uv from 6 to 7](https://github.com/coal-library/coal/pull/778)
   - Created 1 days ago, merged 6 hours ago

#### STACK-OF-TASKS/EIGENPY

- [#604 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/604)
   - Created 2 days ago, merged 1 days ago
- [#605 build(deps): bump astral-sh/setup-uv from 6 to 7](https://github.com/stack-of-tasks/eigenpy/pull/605)
   - Created 1 days ago, merged 9 hours ago
- [#606 build(deps): bump prefix-dev/setup-pixi from 0.9.1 to 0.9.2](https://github.com/stack-of-tasks/eigenpy/pull/606)
   - Created 1 days ago, merged 8 hours ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#366 Introduce `mimalloc`-based memory resource](https://github.com/Simple-Robotics/aligator/pull/366)
   - Created 6 days ago, merged 6 days ago
- [#367 Integrate `mimalloc` memory resource as default resource for `SolverProxDDP`, move `blk-matrix.hpp` header to `aligator/core`](https://github.com/Simple-Robotics/aligator/pull/367)
   - Created 6 days ago, merged 5 days ago
- [#368 (Finally) remove deprecated `StageConstraint` template class](https://github.com/Simple-Robotics/aligator/pull/368)
   - Created 5 days ago, merged 5 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#428 build(deps): bump actions/download-artifact from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/428)
   - Created 1 days ago, merged 1 days ago
- [#429 build(deps): bump actions/upload-artifact from 4 to 5](https://github.com/Simple-Robotics/proxsuite/pull/429)
   - Created 1 days ago, merged 8 hours ago


## 2025-10-27

### News

No news this week

### Technical discussions

- [name=Wilson] No news yet on the Eigen5 feedstock PR (https://github.com/conda-forge/eigen-feedstock/pulls/49)
     - to be able to tag the ABI versions
 - [name=Joris Vaillant] Do we add new joint (spline, ellipsoid) to the default joint collection ?
     - what's the goal of the collection ? Only the joints in robotics or all ?
     - impact on HPP ?
         - some thongs are hardcoded - check if using a custom list of joints or the one in Pinocchio
     - check with Justin 
 - [name=Guilhem Saurel] pycppad
     - pycppad had automatic PR not merged
     - should we had the project in the meeting's agenda
         - not a major project advertized as Maestro stack
         - Joris to check now this project also
         - project in maintenance mode, not much dev anymore
 - [name=Guilhem Saurel] coal: boost serialization
     - should we change to optional ?
     - some people that use Coal outside of robotics domain (e.g., gaming, cross-compilation)
         - if required then its a nogo
     - could be also useful wrt the refactoring of the jrl-cmake-module
     - in the current refactoring of proxsuite (for the new jrl-cmake-module) then we have components and dependency will be automatically set/notset - so if not required boos serialization not included
         - 2 targets proxsuite and proxsuite-serialization
         - what about Python binding ? (not yet) 
         - not a priority (fringe use, lots of things on the table already)

- [name=Wilson Jallet] new project pushed in September: [pymetabind](https://github.com/hudson-trading/pymetabind) - enables interop between C++/Python binding frameworks
        - open PRs on corresponding frameworks: [pybind11](https://github.com/pybind/pybind11/pull/5800), [nanobind](https://github.com/wjakob/nanobind/pull/1140). No Boost.Python PR open yet it seems
- [name=Wilson Jallet] Using mimalloc (https://github.com/microsoft/mimalloc) in Aligator
- No new issue on GH for the projects (Pinocchio, Simple, ...)


### PR to review

#### COAL-LIBRARY/COAL

- [#774 Update pixi.toml](https://github.com/coal-library/coal/pull/774)
   - Created 3 days ago, updated 3 days ago, no status
   - more than a simple update of the toml
   - minimal versions Python, ...
   - pixi build (fixed options - not as good as Conan but helps)
   - fix about testing the binding boost pyton on Windows
   - similar PRs are open on other repositories
   - remaining issue wrt clang version on windows

#### STACK-OF-TASKS/EIGENPY

- [#603 Update pixi.toml](https://github.com/stack-of-tasks/eigenpy/pull/603)
   - Created 5 days ago, updated 3 days ago, no status
   - same as above

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 404 days ago, updated 54 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 23 days ago, updated 5 days ago, no status
   - New problems when activating casadi - fixed
   - can be merged even if not everything
   - add Python and eigen5 support on Nix
- [#2793 Add color support for robot meshes in Viser](https://github.com/stack-of-tasks/pinocchio/pull/2793)
   - Created 10 days ago, updated 5 days ago, no status
   - Joris to check (but low priority, maybe next week)
   - Alexy should resolve points which are indeed solved
- [#2794 Update renamed dependency](https://github.com/stack-of-tasks/pinocchio/pull/2794)
   - Created 9 days ago, updated 4 days ago, no status
   - Will be corrected in Pinocchio4
   - Can be closed
- [#2797 Adding an ellipsoid joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2797)
   - Created 3 days ago, updated 15 hours ago, no status
   - Missing test on translation and FD test
   - Check dimensions given to data


#### SIMPLE-ROBOTICS/ALIGATOR

- [#365 Lie Group and Lie algebra redesign](https://github.com/Simple-Robotics/aligator/pull/365)
   - Created 3 days ago, updated 3 days ago, no status
   - Drafted work along with Yann
- [#366 Introduce mimalloc-based memory resource](https://github.com/Simple-Robotics/aligator/pull/366)
    - Drafted PR
    - Use [mimalloc](https://github.com/microsoft/mimalloc) from Microsoft


#### SIMPLE-ROBOTICS/PROXSUITE

- [#423 Add initial pixi support](https://github.com/Simple-Robotics/proxsuite/pull/423)
   - Created 20 days ago, updated 13 days ago, status to review
   - On pause (modernize pixi files first, then work on pixi support in ProxSuite)

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#772 Fix contact patches](https://github.com/coal-library/coal/pull/772)
   - Created 6 days ago, merged 6 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2786 Add names for joints inside a composite joint](https://github.com/stack-of-tasks/pinocchio/pull/2786)
   - Created 13 days ago, merged 6 days ago
- [#2795 build(deps): bump prefix-dev/setup-pixi from 0.9.1 to 0.9.2](https://github.com/stack-of-tasks/pinocchio/pull/2795)
   - Created 7 days ago, merged 5 days ago
- [#2796 bindings/python/visualizers : add overload for `BaseVisualizer::play()` in `VisualizerPythonVisitor`](https://github.com/stack-of-tasks/pinocchio/pull/2796)
   - Created 6 days ago, merged 5 days ago
   - For C++ visualizers

#### SIMPLE-ROBOTICS/ALIGATOR

- [#360 modelling : Fixes for upcoming changes to Pinocchio's API](https://github.com/Simple-Robotics/aligator/pull/360)
   - Created 6 days ago, merged 6 days ago
- [#362 [core] Move allocator/ArenaMatrix headers from `aligator/memory` to core](https://github.com/Simple-Robotics/aligator/pull/362)
   - Created 6 days ago, merged 6 days ago
- [#361 Introduce support for upcoming Pinocchio 4](https://github.com/Simple-Robotics/aligator/pull/361)
   - Created 6 days ago, merged 5 days ago
   - Forward support for Pinocchio4
- [#364 Extend support for `std::string_view` (C++ and Python)](https://github.com/Simple-Robotics/aligator/pull/364)
   - Created 3 days ago, merged 3 days ago
   - C++17 wrapper for `const char*`
   - use case : avoids string allocation when doing a lookup in a map

## 2025-10-20

### News

 - [name=Joris Vaillant] Aligator v0.16 release :tada:
     - removes old backend, heavy refactoring of main backend. Improves performances significantly (x3 on a Ricatti benchmark).
         - Some features have been removed (implicit integrator) but not used - need some work to reformulate.
         - Next steps : 0.17 with the new implicit integrator or directly 1.0 with computation graphs

### Technical discussions

 - [name=Joris Vaillant] Global migration to macos-15-intel
     - That will be the last Mac-Intel image supported on Github (only Mac-Arm later).
     - Also, Python 3.9 is discontinued (3.14 to add)
 - [name=Guilhem Saurel] pinocchio-minimal
     - Project in SoT. Minimal example to use CMake. Used extensively in the CI.
     - 2 news issues on this project (one wrt naming, one on using this as a template)
         - template: improve the doc instead ("Getting Started")

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2792 [Feature]: Colors of robots are not fully applied in Viser](https://github.com/stack-of-tasks/pinocchio/issues/2792)
       - Joris to check this week
       - Rerun not good enough for robotics (more a player than an interactive viewer). Rerun has evaolved this summer. Checl again ?
       - Ongoing work with Viser in LAAS
       - What about Candlewick ? more a renderer than a viewer

#### simple-robotics/nanoeigenpy

 - Items to discuss:
   - [#23 CMake: use of `Python_SITELIB`](https://github.com/Simple-Robotics/nanoeigenpy/issues/23)
       - Currently in nix, patch to address this, but many messages wrt this issue on ROS CI
       - Disable ROS CI for now until refactoring of v2 CMake tools
           - add macro to get relative path of sitelib
       - Allow overide for Windows (relative solution does not work)

### PR to review

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 397 days ago, updated 47 days ago, status to review
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 16 days ago, updated 3 days ago, no status
       - CI test fails, Joris to check
- [#2786 Add names for joints inside a composite joint](https://github.com/stack-of-tasks/pinocchio/pull/2786)
   - Created 6 days ago, updated 2 days ago, no status
- [#2793 Add color support for robot meshes in Viser](https://github.com/stack-of-tasks/pinocchio/pull/2793)
   - Created 3 days ago, updated 2 days ago, no status
       - checks by Guilhem already, Joris to check and merge
- [#2794 Update renamed dependency](https://github.com/stack-of-tasks/pinocchio/pull/2794)
   - Created 2 days ago, updated 2 days ago, no status
   - waiting for Pinocchio4
   - Need collision option on by default ?
       - yes, for pinocchio4
- [#2795 build(deps): bump prefix-dev/setup-pixi from 0.9.1 to 0.9.2](https://github.com/stack-of-tasks/pinocchio/pull/2795)
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#415 [WIP]: Implementation of OSQP algorithm in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 58 days ago, updated 17 days ago, no status
   - Move as WIP, ongoing work
- [#423 Add initial pixi support](https://github.com/Simple-Robotics/proxsuite/pull/423)
   - Created 13 days ago, updated 6 days ago, status to review
   - Joris to review this week

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#768 Migrate to macos-15-intel](https://github.com/coal-library/coal/pull/768)
   - Created 4 days ago, merged 4 days ago
- [#769 ROS: update](https://github.com/coal-library/coal/pull/769)
   - Created 4 days ago, merged 4 days ago
- [#770 CMake: lib version/soversion](https://github.com/coal-library/coal/pull/770)
   - Created 4 days ago, merged 3 days ago
   - Only major version now.

#### STACK-OF-TASKS/EIGENPY

- [#601 Migrate to macos-intel-15](https://github.com/stack-of-tasks/eigenpy/pull/601)
   - Created 6 days ago, merged 4 days ago
- [#602 ROS: update](https://github.com/stack-of-tasks/eigenpy/pull/602)
   - Created 4 days ago, merged 4 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2785 build(deps): bump astral-sh/setup-uv from 6 to 7](https://github.com/stack-of-tasks/pinocchio/pull/2785)
   - Created 7 days ago, merged 6 days ago
- [#2788 Migrate to macos-15-intel](https://github.com/stack-of-tasks/pinocchio/pull/2788)
   - Created 4 days ago, merged 4 days ago
- [#2791 CMake: no need for boost system](https://github.com/stack-of-tasks/pinocchio/pull/2791)
   - Created 4 days ago, merged 3 days ago
- [#2789 ROS: update](https://github.com/stack-of-tasks/pinocchio/pull/2789)
   - Created 4 days ago, merged 3 days ago
- [#2777 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2777)
   - Created 19 days ago, merged 2 days ago
   - On Windows, CI fails when building with all options (takes too long). Disabled for now. To investigate.
- [#2790 CMake: updates for CMake >= 3.22](https://github.com/stack-of-tasks/pinocchio/pull/2790)
   - Created 4 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#351 flake.nix : add catch2 dep](https://github.com/Simple-Robotics/aligator/pull/351)
   - Created 6 days ago, merged 6 days ago
- [#352 Update CHANGELOG.md following changes merged in #348](https://github.com/Simple-Robotics/aligator/pull/352)
   - Created 6 days ago, merged 6 days ago
- [#353 gh-pages workflow : use pixi](https://github.com/Simple-Robotics/aligator/pull/353)
   - Created 6 days ago, merged 6 days ago
- [#354 pixi : add doc feature and task, use in gh-pages workflow](https://github.com/Simple-Robotics/aligator/pull/354)
   - Created 6 days ago, merged 6 days ago
- [#355 Remove fmt dependency max version spec](https://github.com/Simple-Robotics/aligator/pull/355)
   - Created 5 days ago, merged 5 days ago
- [#357 Migrate to macos-15-intel](https://github.com/Simple-Robotics/aligator/pull/357)
   - Created 4 days ago, merged 4 days ago
- [#358 Add new-version environment](https://github.com/Simple-Robotics/aligator/pull/358)
   - Created 4 days ago, merged 4 days ago
- [#359 `CostStack` - add weight getter and setters (and increase minimum eigenpy version)](https://github.com/Simple-Robotics/aligator/pull/359)
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#425 Migrate to macos-15-intel](https://github.com/Simple-Robotics/proxsuite/pull/425)
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#24 Migrate to macos-15-intel](https://github.com/Simple-Robotics/nanoeigenpy/pull/24)
   - Created 4 days ago, merged 4 days ago

## 2025-10-13

### News

 - [name=Pierre-Guillaume] Preparation prestation pour documentation (infra et utilisateur)
     - nouvelle procedure TIRREX : vise à présenter à l'ensemble des responsables d'axes

### Technical discussions

 - [name=Ghuilem] Add the new jrl-cmake-module project in the agenda

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2782 [Bug]: Fixed joint in mujoco as first joint does not take body position into account](https://github.com/stack-of-tasks/pinocchio/issues/2782)
       - check if bug still there in Pinocchio4
       - either fix in Pinocchio3 or use model graphs (Pinocchio4 only)
   - [#2778 Support for Arch Linux (eigen 5)?](https://github.com/stack-of-tasks/pinocchio/issues/2778]
       - Guilhem answered, one last thing to be done but issue is solved


### PR to review

#### COAL-LIBRARY/COAL

- [#767 flake.lock: Update](https://github.com/coal-library/coal/pull/767)
   - Created 19 hours ago, updated 19 hours ago, no status
   - CI Nix disapproves, to be closed: Guilhem is currently working on it

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 390 days ago, updated 40 days ago, status to review
- [#2777 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2777)
   - Created 12 days ago, updated 4 days ago, no status
   - issues with pixi build (max size reached)
   - fix to remove unused files in the github action
       - scripts to remove unused features like docker, ...
       - run_with_debinfo -> no assert messages
   - also remaining bug wrt missing scipy on arm (use ssh on runner to investigate - slow to build on qemu)
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 9 days ago, updated 9 days ago, no status
   - Guilhem will take a look
- [#2784 Adding a spline joint to the joint collection](https://github.com/stack-of-tasks/pinocchio/pull/2784)
   - Created 2 days ago, updated 2 days ago, no status
   - drafted PR, therefore marked as wip
- [#2785 build(deps): bump astral-sh/setup-uv from 6 to 7](https://github.com/stack-of-tasks/pinocchio/pull/2785)
   - Created 6 hours ago, updated 6 hours ago, no status
   - merged


#### SIMPLE-ROBOTICS/PROXSUITE

- [#415 [WIP]: Implementation of OSQP algorithm in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 51 days ago, updated 10 days ago, no status
   - drafted PR: profiling to come
- [#423 Add initial pixi support](https://github.com/Simple-Robotics/proxsuite/pull/423)
   - Created 6 days ago, updated 6 days ago, no status
   - lockfile missing


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#766 [pre-commit.ci] pre-commit autoupdate](https://github.com/coal-library/coal/pull/766)
   - Created 6 days ago, merged 5 days ago
   - Update of clang-format, changes the stylr (massive changes wrt space)
   - Issues wrt merge conflicts

#### STACK-OF-TASKS/EIGENPY

- [#600 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/eigenpy/pull/600)
   - Created 6 days ago, merged 6 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2781 build(deps): bump actions/attest-build-provenance from 2 to 3](https://github.com/stack-of-tasks/pinocchio/pull/2781)
   - Created 7 days ago, merged 6 days ago
- [#2780 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2780)
   - Created 8 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#347 CMake: BUILD_STANDALONE_PYTHON_INTERFACE](https://github.com/Simple-Robotics/aligator/pull/347)
   - Created 6 days ago, merged 6 days ago
   - Split the binding of the main lib and the python bindingd
- [#349 Refactor/algo changes: reorient around explicit dynamics](https://github.com/Simple-Robotics/aligator/pull/349)
   - Created 6 days ago, merged 5 days ago
- [#348 Revamp ProxDDP solver : remove proximal iteration over co-state, temporarily remove implicit dynamics](https://github.com/Simple-Robotics/aligator/pull/348)
   - Created 6 days ago, merged 2 days ago
   - #349 merged into this PR
   - performance improvments (reduce complexity)
        - fix memory pull
        - computation graph

#### SIMPLE-ROBOTICS/PROXSUITE

- [#422 build(deps): bump actions/setup-python from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/422)
   - Created 11 days ago, merged 6 days ago
- [#424 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite/pull/424)
   - Created 6 days ago, merged 5 days ago

## 2025-10-06

### News

 - [name=Guilhem Saurel] release COAL 3.0.2 JRL CMake module, TSID Croccodyl. To come: Aligator
     - source, nix a venir ainsi que ROS
     - reste pipy et robotpkg
     - support des nouvelles versions de CMake, split du packaging entre c++ et bindings python
 - [name=Joris Vaillant] release de Eigen 5.0
     - faut-il garder les CI qui n'ont pas de lockfile ? (archlinux)
         - garder la CI mais ne pas la rendre obligatoire ? (canari)
         - les faire plutot offiline 1 fois par mois (et pas sur les PR)
             - ok

### Technical discussions

 - [name=Joris Vaillant] jrl-cmake-modules 2 on a dedicated repository or on a new branch ?
     - pas/peu de point communs entre les deux projets a priori
     - plus d'implication des JRL egalement
     - par contre rester dans le meme repo evite de refaire le packaging
     - attendre d'avoir une premiere version pour voir ce que ca donne
     - repartir sur une base saine - POC deja bien avancée, comparer avec jrl-cmake-module v1 pour voir ce qui est a garder ou pas. Evaluer ce qui est utile pour les projets dependants de jrl-cmake-modules
     - licence des fichiers jrl-cmake-modules à revérifier (éviter les GPL-3 ou autres licences problématiques)
         - verifier les auteurs, l'utilite des finders avec d'autres licences que BSD

 
#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2778 Support for Arch Linux (eigen 5)?](https://github.com/stack-of-tasks/pinocchio/issues/2778)
       - ne pas ajouter de CI Arch Linux
       - job eigen 5 pour rebuild l pinocchio sans dépendances
       - pour l'instant garder eigen 3 et eigen 5
   - [#2775 Push Pinocchio 3.8.0 to all active ROS releases?](https://github.com/stack-of-tasks/pinocchio/issues/2775)
       - no gain of time and an issue of security in the ROS distribution
       - suggest to contribute on similar topics
       - contact for official consortium relationship

### PR to review

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 383 days ago, updated 33 days ago, status to review
- [#2777 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2777)
   - Created 5 days ago, updated 4 days ago, no status
   - issue with GH runners - since a few weeks - error messages are too short
- [#2779 Fix Eigen5 support on Pinocchio 3](https://github.com/stack-of-tasks/pinocchio/pull/2779)
   - Created 2 days ago, updated 2 days ago, no status
   - Removed `EIGEN_CONSTEXPR` (already done in Pinocchio 4)
   - Guilhem to add support for Eigen5 (not urgent)
- [#2780 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2780)
   - Created 1 days ago, updated 1 days ago, no status
- [#2781 build(deps): bump actions/attest-build-provenance from 2 to 3](https://github.com/stack-of-tasks/pinocchio/pull/2781)
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#415 [WIP]: Implementation of OSQP algorithm in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 44 days ago, updated 3 days ago, no status
   - Some profiling to do.
- [#422 build(deps): bump actions/setup-python from 5 to 6](https://github.com/Simple-Robotics/proxsuite/pull/422)
   - Created 4 days ago, updated 4 days ago, no status
   - ArchLinux fails, but not relevant. Merged.

#### SIMPLE-ROBOTICS/ALIGATOR

- [#347 CMake: BUILD_STANDALONE_PYTHON_INTERFACE](https://github.com/Simple-Robotics/aligator/pull/347)
    - Joris to check access for Guilhem wrt this repository 

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#757 Release/3.0.2](https://github.com/coal-library/coal/pull/757)
   - Created 11 days ago, merged 6 days ago
   - Split of python bindings, update docker generation
- [#759 Update pixi lockfile](https://github.com/coal-library/coal/pull/759)
   - Created 5 days ago, merged 4 days ago
- [#765 Fix compilation warning for DistanceRequest](https://github.com/coal-library/coal/pull/765)
   - Created 4 days ago, merged 3 days ago
   - Removed warnings deprecated
- [#764 build(deps): bump actions/attest-build-provenance from 2 to 3](https://github.com/coal-library/coal/pull/764)
   - Created 4 days ago, merged 3 days ago
- [#763 build(deps): bump actions/checkout from 4 to 5](https://github.com/coal-library/coal/pull/763)
   - Created 4 days ago, merged 2 days ago
- [#762 build(deps): bump actions/setup-python from 5 to 6](https://github.com/coal-library/coal/pull/762)
   - Created 4 days ago, merged 2 days ago
- [#761 build(deps): bump prefix-dev/setup-pixi from 0.9.0 to 0.9.1](https://github.com/coal-library/coal/pull/761)
   - Created 4 days ago, merged 2 days ago
- [#760 build(deps): bump ros-industrial/industrial_ci from e3d16c224caf4832cf68e74093eb70f3a979b4cc to eb3ea328ff056aa2435d5b3493e7e2929c310f8e](https://github.com/coal-library/coal/pull/760)
   - Created 4 days ago, merged 1 days ago

#### STACK-OF-TASKS/EIGENPY

- [#594 Refactorize recent code change](https://github.com/stack-of-tasks/eigenpy/pull/594)
   - Created 7 days ago, merged 5 days ago
- [#597 build(deps): bump ros-industrial/industrial_ci from e3d16c224caf4832cf68e74093eb70f3a979b4cc to eb3ea328ff056aa2435d5b3493e7e2929c310f8e](https://github.com/stack-of-tasks/eigenpy/pull/597)
   - Created 4 days ago, merged 3 days ago
- [#595 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/595)
   - Created 5 days ago, merged 3 days ago
- [#598 build(deps): bump prefix-dev/setup-pixi from 0.9.0 to 0.9.1](https://github.com/stack-of-tasks/eigenpy/pull/598)
   - Created 4 days ago, merged 2 days ago
- [#596 Fix compilation issues related to Eigen 5](https://github.com/stack-of-tasks/eigenpy/pull/596)
   - Created 4 days ago, merged 2 days ago
- [#599 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/599)
   - Created 2 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2774 build(deps): bump prefix-dev/setup-pixi from 0.9.0 to 0.9.1](https://github.com/stack-of-tasks/pinocchio/pull/2774)
   - Created 7 days ago, merged 6 days ago
- [#2776 setup dockgen](https://github.com/stack-of-tasks/pinocchio/pull/2776)
   - Created 6 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#342 Nix CI: updates](https://github.com/Simple-Robotics/aligator/pull/342)
   - Created 7 days ago, merged 6 days ago
- [#345 Simplify solver backend: remove CHOLMOD](https://github.com/Simple-Robotics/aligator/pull/345)
   - Created 6 days ago, merged 6 days ago
- [#346 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/346)
   - Created 5 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#22 Nix: init](https://github.com/Simple-Robotics/nanoeigenpy/pull/22)
   - Created 62 days ago, merged 6 days ago

## 2025-09-29

### News

 - [name=Antoine Hoarau] Rewrite of proxsuite's CMake in progress.
 - Sarah shortly presented the [Faer project](https://faer.veganb.tw/), a linear algebra library in Rust
 - [name=Wilson Jallet] Eigen 5 should be out tomorrow a 9am. Issue with force-push of tags.
     - issues with 5.0.0 - TU that work on linux but not mac. 

### Technical discussions

- [name=justin] preparing for Pinocchio 4 - ongoing discussion on minimal roadmap

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2768 Bug Report: `pinocchio::log6` fails with NaN](https://github.com/stack-of-tasks/pinocchio/issues/2768)
       - issue with pathological cas wrt acos. Proposed fix not working for autodiff.
       - Assigned to Yann

### PR to review

#### COAL-LIBRARY/COAL

- [#757 Release/3.0.2](https://github.com/coal-library/coal/pull/757)
   - Created 4 days ago, updated 4 days ago, no status
   - PR with packaging related commits
   - Remain todo : apply to Aligator
- [#758 Optimize the linear and log convex shape support function](https://github.com/coal-library/coal/pull/758)
   - Created 3 days ago, updated 2 days ago, no status
   - back to wip since remaining todo

#### STACK-OF-TASKS/EIGENPY

- [#594 Refactorize recent code change](https://github.com/stack-of-tasks/eigenpy/pull/594)
   - Created 22 hours ago, updated 15 hours ago, no status
   - Joris to review

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 376 days ago, updated 26 days ago, status to review
- [#2774 build(deps): bump prefix-dev/setup-pixi from 0.9.0 to 0.9.1](https://github.com/stack-of-tasks/pinocchio/pull/2774)
   - Created 6 hours ago, updated 6 hours ago, no status

#### SIMPLE-ROBOTICS/ALIGATOR

- [#342 Nix CI: updates](https://github.com/Simple-Robotics/aligator/pull/342)
   - Created 14 hours ago, updated 13 hours ago, no status
   - Missing CI, added by Guilhem

#### SIMPLE-ROBOTICS/PROXSUITE

- [#415 [WIP]: Implementation of OSQP algorithm in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 37 days ago, updated 4 days ago, no status
   - Some TU fail, need to check API break

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#22 Nix: init](https://github.com/Simple-Robotics/nanoeigenpy/pull/22)
   - Created 55 days ago, updated 31 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#737 dockgen: init](https://github.com/coal-library/coal/pull/737)
   - Created 62 days ago, merged 6 days ago

#### STACK-OF-TASKS/EIGENPY

- [#590 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/590)
   - Created 25 days ago, merged 6 days ago
- [#593 Remove `accelerate.hpp`](https://github.com/stack-of-tasks/eigenpy/pull/593)
   - Created 4 days ago, merged 4 days ago
- [#592 Add support for Python slice objects for `std::vector`](https://github.com/stack-of-tasks/eigenpy/pull/592)
   - Created 5 days ago, merged 3 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2767 build(deps): bump actions/checkout from 4 to 5](https://github.com/stack-of-tasks/pinocchio/pull/2767)
   - Created 7 days ago, merged 6 days ago
- [#2755 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2755)
   - Created 24 days ago, merged 6 days ago
- [#2771 example-viser-viewer: fix erd path](https://github.com/stack-of-tasks/pinocchio/pull/2771)
   - Created 1 days ago, merged 1 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#339 cmake : sync submodule](https://github.com/Simple-Robotics/aligator/pull/339)
   - Created 4 days ago, merged 4 days ago
- [#340 [gar] Add CTAD for parallel and sequential solvers](https://github.com/Simple-Robotics/aligator/pull/340)
   - Created 2 days ago, merged 2 days ago
- [#343 README: fix names in bibtex](https://github.com/Simple-Robotics/aligator/pull/343)
   - Created 13 hours ago, merged 13 hours ago
- [#344 fix compat with crocoddyl v3.1.0](https://github.com/Simple-Robotics/aligator/pull/344)
   - Created 13 hours ago, merged 13 hours ago

## 2025-09-22

### News
 - [name=Pierre-Guillaume] Technical work on the PUMA will start soon. Upcoming meeting to discuss planning jrl-cmake-module
 - [name=Joris Vaillant] Pinocchio 3.8 release
     - split of c++/pythAdd pinocchio::graph::ModelGraph class on bindings
     - still need Boost (primarily for variants) - boost variant 2 for pinocchio 4
     - model graphs (helps in code factorisation)
     - bug fixes

### Technical discussions

- [name=Guilhem Saurel] release process
    - should discuss on release process - check that the whole stack still works before doing a release.
        - document on release (pinocchio)
        - can we automatize (check existing script)
        - parts of the release process in jrl-cmake-module that could be pushed in the CI?
- [name=Guilhem Saurel] git bisect
    - to use git bisect, should ensure all commits are ok. regression tests vs bisect.
        - squashing? maybe since not possible to ensure that all commits are fine.
        - possible to have bisect only consider merge commits? (alternative to squash)
            - hard to track the commits where ci works
            - hard to enforce all commits are fine wrt CI
- [name=Guilhem Saurel] split packaging for Coal ?
    - current state of Coal is not suitable for release with split packaging C++/Python
    - do this with the previous release ? (not the preferred behavior as maintenance fix on previous release should stay on release branch, current state prevents release soon, 1 or 2 months ? ok with this approach then)

#### stack-of-tasks/tsid

- [name=Etienne Arlaud] Small release (PR solved a segfault)
    - After the split libtsid and python binding will be made and merged

#### coal-library/coal

 - Items to discuss:
   - [#755 BVHModel security_margin check error](https://github.com/coal-library/coal/issues/755)

### PR to review

#### STACK-OF-TASKS/EIGENPY

- [#590 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/590)
   - Created 15 days ago, updated 15 days ago, no status
       - Guilhem to check

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 366 days ago, updated 16 days ago, status to review
- [#2755 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2755)
   - Created 14 days ago, updated 13 days ago, no status
       - Guilhem to check

#### SIMPLE-ROBOTICS/PROXSUITE

- [#414 Issues with pytorch bindings in the case where structural_feasibility=False.](https://github.com/Simple-Robotics/proxsuite/pull/414)
   - Created 41 days ago, updated 24 days ago, no status
       - Waiting for extra work from Mathis, moved to WIP status
- [#415 [WIP]: Add OSQP solver in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 27 days ago, updated 3 days ago, no status
       - Need to do some profiling
       - General issue with missing initialisation (introduced at some point in ProxSuite - reported by valgrind).
       - Difference comparing algo and implementaiton (2 different things)
           - ProxQP vs OSQP
       - Potential breaking changes

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#22 Nix: init](https://github.com/Simple-Robotics/nanoeigenpy/pull/22)
   - Created 45 days ago, updated 21 days ago, no status
       - Guilhem to rebase/merge

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#754 flake.lock: Update](https://github.com/coal-library/coal/pull/754)
   - Created 6 days ago, merged 6 days ago
- [#756 Don't trigger CI on push and pull_request event](https://github.com/coal-library/coal/pull/756)
   - Created 1 days ago, merged 1 days ago

#### STACK-OF-TASKS/EIGENPY

- [#591 Don't trigger CI on push and pull_request event](https://github.com/stack-of-tasks/eigenpy/pull/591)
   - Created 8 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2762 build(deps): bump ros-industrial/industrial_ci from e3d16c224caf4832cf68e74093eb70f3a979b4cc to eb3ea328ff056aa2435d5b3493e7e2929c310f8e](https://github.com/stack-of-tasks/pinocchio/pull/2762)
   - Created 4 days ago, merged 3 days ago
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 86 days ago, merged 2 days ago
- [#2763 Fix axis of unaligned mimic joint](https://github.com/stack-of-tasks/pinocchio/pull/2763)
   - Created 2 days ago, merged 1 days ago
- [#2765 Don't trigger CI on push and pull_request event #756](https://github.com/stack-of-tasks/pinocchio/pull/2765)
   - Created 1 days ago, merged 1 days ago
- [#2743 Fix/cannot found casadi](https://github.com/stack-of-tasks/pinocchio/pull/2743)
   - Created 39 days ago, merged 1 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#338 Fix C++20 support](https://github.com/Simple-Robotics/aligator/pull/338)
   - Created 14 hours ago, merged 13 hours ago

### PR merged within PREVIOUS WEEK (no meeting)

#### COAL-LIBRARY/COAL

- [#753 Fix sqrDistLowerBound in octree traversal with height field](https://github.com/coal-library/coal/pull/753)
   - Created 7 days ago, merged 5 days ago
- [#754 flake.lock: Update](https://github.com/coal-library/coal/pull/754)
   - Created 2 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2756 Add continuous joint as mimic in urdf parser](https://github.com/stack-of-tasks/pinocchio/pull/2756)
   - Created 9 days ago, merged 6 days ago
- [#2758 build(deps): bump actions/github-script from 7 to 8](https://github.com/stack-of-tasks/pinocchio/pull/2758)
   - Created 7 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#331 Add a Python test for MPC-like iteration](https://github.com/Simple-Robotics/aligator/pull/331)
   - Created 93 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#418 Upgrade nanobind to v2.9.2](https://github.com/Simple-Robotics/proxsuite/pull/418)
   - Created 6 days ago, merged 6 days ago
- [#419 Use nanobind's new recursive stub generation, fix dynamic module handling](https://github.com/Simple-Robotics/proxsuite/pull/419)
   - Created 6 days ago, merged 5 days ago
- [#421 ci : only trigger workflows on push when on devel](https://github.com/Simple-Robotics/proxsuite/pull/421)
   - Created 5 days ago, merged 5 days ago
- [#420 [veg] Fix `-Wdeprecated-literal-operator` warning](https://github.com/Simple-Robotics/proxsuite/pull/420)
   - Created 5 days ago, merged 4 days ago
- [#417 build(deps): bump actions/download-artifact from 4 to 5](https://github.com/Simple-Robotics/proxsuite/pull/417)
   - Created 12 days ago, merged 4 days ago
- [#416 build(deps): bump actions/checkout from 4 to 5](https://github.com/Simple-Robotics/proxsuite/pull/416)
   - Created 12 days ago, merged 4 days ago


# 2025-09-08

### News

 - [name=Pierre-Guillaume] Soumission projet "Concerto" pour AMI Robotique (industrialisation des logiciels, pilotes industriels, documentation)

### Technical discussions

 - [name=Wilson] Eigen 5.0 not really next door (nothing has been decided so far, no communication from maintainers). Need new people on eigen side that have time.

#### coal-library/coal

 - Items to discuss:
   - [#751 Whether using Security_margin increases performance](https://github.com/coal-library/coal/issues/751)
       - Putting 1 as security margin in the API increase the margin for detecting the collision, so normal 
       - Willson to answer, maybe with Louis

#### stack-of-tasks/eigenpy

 - Items to discuss:
   - [#586 Eigen 5.0 release next door](https://github.com/stack-of-tasks/eigenpy/issues/586)

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2757 After loading the MJCF, q0 is inconsistent with the base_link position computed by forward kinematics](https://github.com/stack-of-tasks/pinocchio/issues/2757)
       - Megan is handling the issue.
   - [#2753 [Bug]: Potential issue parsing mimic joints if they are continuous joints?](https://github.com/stack-of-tasks/pinocchio/issues/2753)
       - Ongoing PR will fix the issue

### PR to review

#### COAL-LIBRARY/COAL

- [#753 Fix sqrDistLowerBound in octree traversal with height field](https://github.com/coal-library/coal/pull/753)
   - Created 3 hours ago, updated 3 hours ago, no status
   - Puts a lowerbound on a computation but no description in the PR
   - Louis to check

#### STACK-OF-TASKS/EIGENPY

- [#590 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/590)
   - Created 4 days ago, updated 4 days ago, no status
   - Errors in the CI, Guilhem to check

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 355 days ago, updated 5 days ago, status to review
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 75 days ago, updated 12 days ago, no status
   - Waiting for Guilhem to merge.
- [#2743 Fix/cannot found casadi](https://github.com/stack-of-tasks/pinocchio/pull/2743)
   - Created 28 days ago, updated 12 days ago, no status
   - No response from contributor (issue with fix on the wrong branch). Joris to handle/fix this week and merge.
- [#2755 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2755)
   - Created 3 days ago, updated 2 days ago, no status
   - Waiting for Guilhem to merge.
- [#2756 Add continuous joint as mimic in urdf parser](https://github.com/stack-of-tasks/pinocchio/pull/2756)
   - Created 2 days ago, updated 2 days ago, no status
   - Potential issue with URDF parsing wrt Pinocchio4, to monitor. Cannot wait for Pinocchio4
- [#2758 build(deps): bump actions/github-script from 7 to 8](https://github.com/stack-of-tasks/pinocchio/pull/2758)
   - Created 6 hours ago, updated 6 hours ago, no status
   - Wait for previous PR to be merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#414 Issues with pytorch bindings in the case where structural_feasibility=False.](https://github.com/Simple-Robotics/proxsuite/pull/414)
   - Created 30 days ago, updated 13 days ago, no status
   - Waiting for Lucas
- [#415 [WIP]: Add OSQP solver in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 16 days ago, updated 2 days ago, no status
   - Waiting for Lucas
- [#416 build(deps): bump actions/checkout from 4 to 5](https://github.com/Simple-Robotics/proxsuite/pull/416)
   - Created 5 days ago, updated 5 days ago, no status
   - Issue on jrl-cmakemodules (version of cmake). 
- [#417 build(deps): bump actions/download-artifact from 4 to 5](https://github.com/Simple-Robotics/proxsuite/pull/417)
   - Created 5 days ago, updated 5 days ago, no status
   - Issue on jrl-cmakemodules (version of cmake). 

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#22 Nix: init](https://github.com/Simple-Robotics/nanoeigenpy/pull/22)
   - Created 34 days ago, updated 10 days ago, no status
 
### PR merged within the week

#### COAL-LIBRARY/COAL

- [#747 Update pixi lockfile](https://github.com/coal-library/coal/pull/747)
   - Created 7 days ago, merged 6 days ago
- [#748 build(deps): bump actions/checkout from 4 to 5](https://github.com/coal-library/coal/pull/748)
   - Created 6 days ago, merged 6 days ago
- [#749 build(deps): bump prefix-dev/setup-pixi from 0.8.14 to 0.9.0](https://github.com/coal-library/coal/pull/749)
   - Created 6 days ago, merged 5 days ago
- [#750 Fix broadphase node collide bug](https://github.com/coal-library/coal/pull/750)
   - Created 5 days ago, merged 4 days ago
- [#746 Fix contact counting in octree collision detection with ShapeShapeCollide](https://github.com/coal-library/coal/pull/746)
   - Created 19 days ago, merged 3 days ago

#### STACK-OF-TASKS/EIGENPY

- [#585 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/585)
   - Created 7 days ago, merged 6 days ago
- [#587 build(deps): bump prefix-dev/setup-pixi from 0.8.14 to 0.9.0](https://github.com/stack-of-tasks/eigenpy/pull/587)
   - Created 5 days ago, merged 5 days ago
- [#588 build(deps): bump actions/checkout from 4 to 5](https://github.com/stack-of-tasks/eigenpy/pull/588)
   - Created 5 days ago, merged 4 days ago
- [#589 build(deps): bump actions/attest-build-provenance from 2 to 3](https://github.com/stack-of-tasks/eigenpy/pull/589)
   - Created 5 days ago, merged 4 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2750 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2750)
   - Created 7 days ago, merged 6 days ago
- [#2754 Add site attached to a fixed body in MJCF parser](https://github.com/stack-of-tasks/pinocchio/pull/2754)
   - Created 3 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#337 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/337)
   - Created 7 days ago, merged 6 days ago

## 2025-09-01

### News

 - [name=Pierre-Guillaume] Inria internal workshop on Software in Robotics (from an engineering point of view). About 25-30 engineers from the different campus will be in Paris Sept 15-17. Presentations from the team are expected.
 - [name=Joris] New release of eigenpy (3.12)
 - [name=Wilson] New releases of Candlewick (multiples)


### Technical discussions

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2747 [Bug]: sites not parsed as frames when attached to a fixed joint](https://github.com/stack-of-tasks/pinocchio/issues/2747)
       - problem with MJCF parser. 
       - Should test with Pinocchio4 as the parser has been heavily reworked. Should evaluate if fix for Pinocchio3 is necessary. 

### PR to review

#### COAL-LIBRARY/COAL

- [#742 Fix ContactPatchResult falling back to native exception for excessive…](https://github.com/coal-library/coal/pull/742)
   - Created 23 days ago, updated 18 days ago, no status
   - Fix for memory allocation error (better error message when asking for memory alloc beyond available memory). Check with Louis if better approach possible.
- [#746 Fix contact counting in octree collision detection with ShapeShapeCollide](https://github.com/coal-library/coal/pull/746)
   - Created 12 days ago, updated 48 minutes ago, no status
   - Louis to check.
- [#747 Update pixi lockfile](https://github.com/coal-library/coal/pull/747)
   - Created 56 minutes ago, updated 51 minutes ago, no status

#### STACK-OF-TASKS/EIGENPY

- [#585 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/585)
   - Created 1 hours ago, updated 1 hours ago, no status
   - Error on TU Windows. Also on other projects (to check).

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 348 days ago, updated 146 days ago, status to review
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 68 days ago, updated 5 days ago, no status
   - Waiting for consensus on the naming. To discuss with Justin.
- [#2743 Fix/cannot found casadi](https://github.com/stack-of-tasks/pinocchio/pull/2743)
   - Created 21 days ago, updated 5 days ago, no status
   - Fix in separate branch (git workflow issue). Wait for contributor's correction.
- [#2750 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2750)
   - Created 1 hours ago, updated 1 hours ago, no status
   - Issue with CI on Windows (same as other projects)

#### SIMPLE-ROBOTICS/ALIGATOR

- [#337 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/337)
   - Created 53 minutes ago, updated 53 minutes ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#414 Issues with pytorch bindings in the case where structural_feasibility=False.](https://github.com/Simple-Robotics/proxsuite/pull/414)
   - Created 23 days ago, updated 6 days ago, no status
   - Waiting for Mathis feedback
- [#415 [WIP]: Add OSQP solver in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 9 days ago, updated 9 days ago, no status
   - Joris to review and fix the problem

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#22 Nix: init](https://github.com/Simple-Robotics/nanoeigenpy/pull/22)
   - Created 27 days ago, updated 3 days ago, no status
   - Waiting for Guilhem / Nix

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#744 Remove useless boost components direct dependency](https://github.com/coal-library/coal/pull/744)
   - Created 19 days ago, merged 6 days ago
   - Problem with Boost target (on 189), but not used directly

#### STACK-OF-TASKS/PINOCCHIO

- [#2749 Fix copy of armature field in buildReducedModel](https://github.com/stack-of-tasks/pinocchio/pull/2749)
   - Created 9 days ago, merged 5 days ago
   - Added some TU
 
## 2025-08-25

### News

 - Creation of the Maestro consortium ongoing (administrative Inria process)

### Technical discussions

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2747 [Bug]: sites not parsed as frames when attached to a fixed joint](https://github.com/stack-of-tasks/pinocchio/issues/2747)
       - To be fixed as part of Pinocchio 4, as the Mujoco parser has evolved. Potential quickfix in the meantime to evuluate
   - [#2746 [Bug]: armature not carried over when using buildReducedModel](https://github.com/stack-of-tasks/pinocchio/issues/2746)
       - fixed, waiting for PR review

#### simple-robotics/aligator

 - Items to discuss:
   - [#336 Segmentation fault at runtime: Boost 1.86 incompatibility causes crash](https://github.com/Simple-Robotics/aligator/issues/336)
       - user possibly struggling in the compilation step (guess: both paths in LD_LIBRARYPATH). Ask confirmation that eigenpy coal also compiled with 1.86.

#### simple-robotics/simple

 - Items to discuss:
   - [#6 Regarding computation of dynamics and its derivaties for infeasible states](https://github.com/Simple-Robotics/Simple/issues/6)
       - question requiring detailed reply (definition of "*infeasible states*")

#### simple-robotics/candlewick

 - Items to discuss:
   - [#95 Investigate weird translucent effect on transparent objects](https://github.com/Simple-Robotics/candlewick/issues/95)
       - Await Wilson to get back

### PR to review

#### COAL-LIBRARY/COAL

- [#742 Fix ContactPatchResult falling back to native exception for excessive…](https://github.com/coal-library/coal/pull/742)
   - Created 16 days ago, updated 11 days ago, no status
   - check with Louis
- [#744 Remove useless boost components direct dependency](https://github.com/coal-library/coal/pull/744)
   - Created 12 days ago, updated 10 days ago, no status
   - can be merged
- [#746 Fix contact counting in octree collision detection with ShapeShapeCollide](https://github.com/coal-library/coal/pull/746)
   - Created 5 days ago, updated 4 days ago, no status
   - Justin to check

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 341 days ago, updated 139 days ago, status to review
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 61 days ago, updated 3 days ago, no status
   - Changing naming logic ? Avoid "duplicate" name ? No invert the name. Problem, already merged in jrl-cmakemodules and coal.
   - To discuss with Joris next week ? (technical discussion)
- [#2743 Fix/cannot found casadi](https://github.com/stack-of-tasks/pinocchio/pull/2743)
   - Created 14 days ago, updated 10 days ago, no status
   - wait for Joris
- [#2749 Fix copy of armature field in buildReducedModel](https://github.com/stack-of-tasks/pinocchio/pull/2749)
   - Created 2 days ago, updated 2 days ago, no status
   - Added Joris as reviewer

#### SIMPLE-ROBOTICS/PROXSUITE

- [#414 Issues with pytorch bindings in the case where structural_feasibility=False.](https://github.com/Simple-Robotics/proxsuite/pull/414)
   - Created 16 days ago, updated 16 days ago, no status
   - Fabian will check
   - Converted as draft for now
- [#415 [WIP]: Add OSQP solver in Proxsuite](https://github.com/Simple-Robotics/proxsuite/pull/415)
   - Created 2 days ago, updated 2 days ago, no status
       - drafted: Lucas is working on it

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#22 Nix: init](https://github.com/Simple-Robotics/nanoeigenpy/pull/22)
   - Created 20 days ago, updated 10 days ago, no status
       - drafted: Nix CI is passing but wait for the commit to be merged in upstream branch

### PR merged within the week

#### STACK-OF-TASKS/PINOCCHIO

- [#2745 build(deps): bump actions/checkout from 4 to 5](https://github.com/stack-of-tasks/pinocchio/pull/2745)
   - Created 7 days ago, merged 4 days ago
- [#2744 build(deps): bump prefix-dev/setup-pixi from 0.8.14 to 0.9.0](https://github.com/stack-of-tasks/pinocchio/pull/2744)
   - Created 7 days ago, merged 4 days ago
- [#2748 Fix Viser visualizer loading DAE files as trimesh.Scene](https://github.com/stack-of-tasks/pinocchio/pull/2748)
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#94 Add support for multisample anti-aliasing (MSAA), working HiDPI support](https://github.com/Simple-Robotics/candlewick/pull/94)
   - Created 5 days ago, merged 4 days ago
- [#96 core : Switch to `spdlog` for logging](https://github.com/Simple-Robotics/candlewick/pull/96)
   - Created 4 days ago, merged 4 days ago

## 2025-08-11

### Technical discussions

#### coal-library/coal

 - Items to discuss:
   - [#743 Build fails with upcoming Boost 1.89.0](https://github.com/coal-library/coal/issues/743)

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2740 Transforming of Jacobian / Jacobian Time Derivative Functionality](https://github.com/stack-of-tasks/pinocchio/issues/2740)

#### simple-robotics/simple

 - Items to discuss:
   - [#6 Regarding computation of dynamics and its derivaties for infeasible states](https://github.com/Simple-Robotics/Simple/issues/6)

#### simple-robotics/candlewick

 - Items to discuss:
   - [#91 Crash when saving video with missing or invalid file extension](https://github.com/Simple-Robotics/candlewick/issues/91)

### PR to review

#### COAL-LIBRARY/COAL

- [#741 Correctly calculate AABB for pruned octrees](https://github.com/coal-library/coal/pull/741)
   - Created 6 days ago, updated 3 days ago, no status
- [#742 Fix ContactPatchResult falling back to native exception for excessive…](https://github.com/coal-library/coal/pull/742)
   - Created 2 days ago, updated 2 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 327 days ago, updated 125 days ago, status to review
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 47 days ago, updated 4 days ago, no status
- [#2743 Fix/cannot found casadi](https://github.com/stack-of-tasks/pinocchio/pull/2743)
   - Created 1 hours ago, updated 1 hours ago, no status

#### SIMPLE-ROBOTICS/PROXSUITE

- [#414 Issues with pytorch bindings in the case where structural_feasibility=False.](https://github.com/Simple-Robotics/proxsuite/pull/414)
   - Created 2 days ago, updated 2 days ago, no status

#### SIMPLE-ROBOTICS/NANOEIGENPY


- [#22 Nix: init](https://github.com/Simple-Robotics/nanoeigenpy/pull/22)
   - Created 6 days ago, updated 4 days ago, no status

### PR merged within the week

#### STACK-OF-TASKS/EIGENPY

- [#571 Linear algebra: Expose the remaining classes listed in Eigen documentation (decompositions and solvers)](https://github.com/stack-of-tasks/eigenpy/pull/571)
   - Created 37 days ago, merged 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2664 Introducing model graph](https://github.com/stack-of-tasks/pinocchio/pull/2664)
   - Created 107 days ago, merged 6 days ago
- [#2739 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2739)
   - Created 6 days ago, merged 4 days ago
- [#2741 Fix ViserVisualizer import without hppfcl](https://github.com/stack-of-tasks/pinocchio/pull/2741)
   - Created 4 days ago, merged 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#334 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/334)
   - Created 10 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#413 replace `std::numeric_limits<T>::infinity()` by `max()`](https://github.com/Simple-Robotics/proxsuite/pull/413)
   - Created 12 days ago, merged 6 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#21 ROS: fix nanobind](https://github.com/Simple-Robotics/nanoeigenpy/pull/21)
   - Created 6 days ago, merged 4 days ago

## 2025-08-04

### News

### Technical discussions

 - [name=Guilhem] package names after split - Using similar convention for conda-forge ?(libcoal, coal-python)
     - proposal https://md.laas.fr/vlO8o5oMTI-SdXXpADNe0Q

#### simple-robotics/simple

 - Items to discuss:
   - [#5 No build/install instructions](https://github.com/Simple-Robotics/Simple/issues/5)
       - link to pin4 issue on the same topic
       - can be closed. pin it so that people can find it easily

#### simple-robotics/candlewick

 - Items to discuss:
   - [#91 Crash when saving video with missing or invalid file extension](https://github.com/Simple-Robotics/candlewick/issues/91)
       - internal issue. Wilson to check

### PR to review

#### COAL-LIBRARY/COAL

- [#737 dockgen: init](https://github.com/coal-library/coal/pull/737)
   - Created 6 days ago, updated 6 days ago, no status
   - similar to Proxsuite PR #408

#### STACK-OF-TASKS/EIGENPY

- [#571 Linear algebra: Expose the remaining classes listed in Eigen documentation (decompositions and solvers)](https://github.com/stack-of-tasks/eigenpy/pull/571)
   - Created 30 days ago, updated 9 days ago, no status
   - Some solvers are not returning a matrix. Possible to use a method in the binding to convert a view to a matrix to an actual matrix (if not possible in Eigen, then do nothing more)
   - wait for this PR to be merged before making a new release

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 320 days ago, updated 118 days ago, status to review
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 40 days ago, updated 26 days ago, no status
   - Joris to review this week
- [#2723 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/pinocchio/pull/2723)
   - Created 27 days ago, updated 26 days ago, no status
   - Still blocked due to reformeting of code

#### SIMPLE-ROBOTICS/ALIGATOR

- [#334 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/334)
   - Created 3 days ago, updated 3 days ago, no status
   - merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#413 replace `std::numeric_limits<T>::infinity()` by `max()`](https://github.com/Simple-Robotics/proxsuite/pull/413)
   - Created 5 days ago, updated 5 days ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#738 Update pixi lockfile](https://github.com/coal-library/coal/pull/738)
   - Created 3 days ago, merged 2 days ago
- [#739 build(deps): bump cachix/cachix-action from 15 to 16](https://github.com/coal-library/coal/pull/739)
   - Created 2 days ago, merged 2 days ago
- [#740 build(deps): bump prefix-dev/setup-pixi from 0.8.10 to 0.8.14](https://github.com/coal-library/coal/pull/740)
   - Created 2 days ago, merged 2 days ago

#### STACK-OF-TASKS/EIGENPY

- [#583 build(deps): bump prefix-dev/setup-pixi from 0.8.10 to 0.8.14](https://github.com/stack-of-tasks/eigenpy/pull/583)
   - Created 2 days ago, merged 1 days ago
- [#581 README: Update my affiliation](https://github.com/stack-of-tasks/eigenpy/pull/581)
   - Created 9 days ago, merged 14 hours ago
- [#584 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/584)
   - Created 15 hours ago, merged 14 hours ago
- [#582 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/582)
   - Created 3 days ago, merged 11 hours ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2735 build(deps): bump prefix-dev/setup-pixi from 0.8.12 to 0.8.14](https://github.com/stack-of-tasks/pinocchio/pull/2735)
   - Created 7 days ago, merged 6 days ago
- [#2736 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2736)
   - Created 3 days ago, merged 2 days ago

## 2025-07-28

### News

 - [name=Pierre-Guillaume] PUMA under review

### Technical discussions


### PR to review

#### STACK-OF-TASKS/EIGENPY

- [#571 Linear algebra: Expose the remaining classes listed in Eigen documentation (decompositions and solvers)](https://github.com/stack-of-tasks/eigenpy/pull/571)
   - Created 23 days ago, updated 2 days ago, no status
   - Waiting for Joris to merge
- [#581 README: Update my affiliation](https://github.com/stack-of-tasks/eigenpy/pull/581)
   - Created 2 days ago, updated 2 days ago, no status
   - Waiting for Joris to merge

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 313 days ago, updated 111 days ago, status to review
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 33 days ago, updated 19 days ago, no status
   - a bit more work needed
- [#2723 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/pinocchio/pull/2723)
   - Created 20 days ago, updated 19 days ago, no status
- [#2735 build(deps): bump prefix-dev/setup-pixi from 0.8.12 to 0.8.14](https://github.com/stack-of-tasks/pinocchio/pull/2735)
   - Created 5 hours ago, updated 5 hours ago, no status

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#658 CMake: add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - Created 164 days ago, merged 3 days ago

#### STACK-OF-TASKS/EIGENPY

- [#575 dockgen: init](https://github.com/stack-of-tasks/eigenpy/pull/575)
   - Created 11 days ago, merged 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2734 Improve issue template and add PR template](https://github.com/stack-of-tasks/pinocchio/pull/2734)
   - Created 4 days ago, merged 4 days ago
- [#2728 CMake: allow use of system example-robot-data](https://github.com/stack-of-tasks/pinocchio/pull/2728)
   - Created 12 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#13 Expose additional classes from Eigen (decompositions, solvers, geometry)](https://github.com/Simple-Robotics/nanoeigenpy/pull/13)
   - Created 19 days ago, merged 2 days ago
- [#20 Add list of contributors](https://github.com/Simple-Robotics/nanoeigenpy/pull/20)
   - Created 2 days ago, merged 2 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#37 Add Candlewick runtime (executable and client)](https://github.com/Simple-Robotics/candlewick/pull/37)
   - Created 108 days ago, merged 6 days ago
- [#90 multibody : allow reloading geometry models in `RobotScene` and `Visualizer`](https://github.com/Simple-Robotics/candlewick/pull/90)
   - Created 5 days ago, merged 5 days ago


## 2025-07-21

### News

 - [name=Pierre-Guillaume] CNRS PUMA submissions under review. Official announcement expected end of August (vacations)

### Technical discussions

 - [name=Joris] Remove codacy ?
     - ok for Python, but problematic for C++. Ruff would be better for Python? (potentially https://mypy-lang.org/ but pb with old code related/visualizer/meshcat/hpp-fcl, lack of typing)
     - Clang-tidy ? Lots of false positive in the pinocchio code base. Lot of work to setup the rules, and very slow (do only for diffs). Would certainly fail for metaprog/templates.
     - side subject: wrt visualizatio, check in Simple since newer code (Work in PUMA).
 - [name=Guilhem] docker
     - PR last week. Working on "official" docker image
         - https://github.com/stack-of-tasks/eigenpy/pull/575
         - dockgen : https://github.com/nim65s/dockgen
     - Will need to be merged, so that available for next release

#### stack-of-tasks/pinocchio

 - Items to discuss:
   - [#2729 Inverse/Forward Dynamics of a closed kinematic chain robot](https://github.com/stack-of-tasks/pinocchio/issues/2729)
       - Willson and Joris to discuss and answer
   - [#2726 how to get second derivative of the Jacobian with respect to the time.](https://github.com/stack-of-tasks/pinocchio/issues/2726)
       - Justin to answer
   - [#2725 End-effector wrench computed via inverse dynamics differs from BaseFeedback wrench？](https://github.com/stack-of-tasks/pinocchio/issues/2725)
       - Closed by user

### PR to review

#### STACK-OF-TASKS/EIGENPY

- [#571 Linear algebra: Expose the remaining classes listed in Eigen documentation (decompositions and solvers)](https://github.com/stack-of-tasks/eigenpy/pull/571)
   - Created 16 days ago, updated 7 hours ago, no status
   - Decomposition added
   - Some methods remain to be added
- [#575 dockgen: init](https://github.com/stack-of-tasks/eigenpy/pull/575)
   - Created 4 days ago, updated 3 days ago, no status

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 306 days ago, updated 104 days ago, status to review
   - waiting for pinocchio4
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 26 days ago, updated 12 days ago, no status
   - Tested by Guilhem. Joris and Guilhem to work this week to merge for Coal+Pinocchio ?
- [#2723 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/pinocchio/pull/2723)
   - Created 13 days ago, updated 12 days ago, no status
   - Blocked until Pinocchio4 due to code reformat
- [#2728 CMake: allow use of system example-robot-data](https://github.com/stack-of-tasks/pinocchio/pull/2728)
   - Created 5 days ago, updated 3 days ago, no status
   - Do a build all to test everything, can be reviewed then
   - In example robot data, PR to split packages is still in draft (need to agree on naming)
       - example-robot-data-scripts, example-robot-data-resources ?
       - breaking change wrt headers ? (e.g., for Croccodyl)

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#13 Expose additional classes from Eigen (decompositions, solvers, geometry)](https://github.com/Simple-Robotics/nanoeigenpy/pull/13)
   - Created 12 days ago, updated 7 hours ago, no status


#### SIMPLE-ROBOTICS/CANDLEWICK

- [#37 Add Candlewick runtime (executable and client)](https://github.com/Simple-Robotics/candlewick/pull/37)
   - Created 101 days ago, updated 5 days ago, status ready

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#733 sync submodule](https://github.com/coal-library/coal/pull/733)
   - Created 11 days ago, merged 3 days ago
- [#731 [pre-commit.ci] pre-commit autoupdate](https://github.com/coal-library/coal/pull/731)
   - Created 10 days ago, merged 9 days ago
- [#732 ROS: silent ci errors about nanoeigenpy for now](https://github.com/coal-library/coal/pull/732)
   - Created 9 days ago, merged 8 days ago

#### STACK-OF-TASKS/EIGENPY

- [#574 ROS: drop ROS1 & Python2 details](https://github.com/stack-of-tasks/eigenpy/pull/574)
   - Created 5 days ago, merged 4 days ago
- [#573 sync submodule](https://github.com/stack-of-tasks/eigenpy/pull/573)
   - Created 11 days ago, merged 3 days ago
- [#572 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/eigenpy/pull/572)
   - Created 10 days ago, merged 9 days ago

#### STACK-OF-TASKS/PINOCCHIO


- [#2727 build(deps): bump prefix-dev/setup-pixi from 0.8.10 to 0.8.11](https://github.com/stack-of-tasks/pinocchio/pull/2727)
   - Created 7 days ago, merged 5 days ago
- [#2716 Fix mimic patch for CRBA](https://github.com/stack-of-tasks/pinocchio/pull/2716)
   - Created 26 days ago, merged 5 days ago
- [#2730 Fixed explicit conversions to Scalar type in `log.hxx`](https://github.com/stack-of-tasks/pinocchio/pull/2730)
   - Created 4 days ago, merged 3 days ago
   - Potentially add a new TU ? to check
- [#2718 Beta version of Viser visualizer](https://github.com/stack-of-tasks/pinocchio/pull/2718)
   - Created 21 days ago, merged 3 days ago
   - As a general discussion, check the template for PRs
- [#2731 Fix missing argument in exposeDelassus() pybind definition](https://github.com/stack-of-tasks/pinocchio/pull/2731)
   - Created 3 days ago, merged 1 days ago
- [#2732 build(deps): bump prefix-dev/setup-pixi from 0.8.11 to 0.8.12](https://github.com/stack-of-tasks/pinocchio/pull/2732)
   - Created 5 hours ago, merged 1 hours ago
- [#2724 sync submodule](https://github.com/stack-of-tasks/pinocchio/pull/2724)
   - Created 8 days ago, merged 8 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#407 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite/pull/407)
   - Created 10 days ago, merged 9 days ago
- [#408 Fix fetchcontent packaging](https://github.com/Simple-Robotics/proxsuite/pull/408)
   - Created 9 days ago, merged 8 days ago
- [#410 ci: Configure dependabot](https://github.com/Simple-Robotics/proxsuite/pull/410)
   - Created 8 days ago, merged 8 days ago
- [#409 sync submodule](https://github.com/Simple-Robotics/proxsuite/pull/409)
   - Created 8 days ago, merged 7 days ago
- [#412 build(deps): bump tarides/changelog-check-action from 2 to 3](https://github.com/Simple-Robotics/proxsuite/pull/412)
   - Created 8 days ago, merged 7 days ago
- [#411 build(deps): bump JamesIves/github-pages-deploy-action from 3.7.1 to 4.7.3](https://github.com/Simple-Robotics/proxsuite/pull/411)
   - Created 8 days ago, merged 7 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#333 sync submodule](https://github.com/Simple-Robotics/aligator/pull/333)
   - Created 11 days ago, merged 3 days ago


## 2025-07-07

### News

- [name=Pierre-Guillaume] "Depots APP" for early 2024 versions of Pinocchio (v2.7.1) and Aligator (v0.5) being finalized. More to be done in the coming weeks in preparation for kickstarting the Maestro consortium
- [name=Joris] Merged of nanobin du bindings nanobind de Coal
- [name=Justin] Deepmind/Nvidia/Disney co-developpent nvx simulateur (Warp and not Jax, backend detection collision based on Coal/GJK), Python framework, reimplements Mujoco. 
    - Response to genesis  (https://genesis-embodied-ai.github.io/) ?
    - implies that existing simulators from them will be dropped

### Technical discussions

- [name=Guilhem] standalone python
    - All tests completed. jrl-cmakemodules ok. PR to be merged soon.
    - Some tests last week by Joris for Coal, ok so fr but need more tests
    - Joris to look at PR for jrl, coal, pinocchio
        - priority for the jrl PR, blocking for ROS, Docker
- [name=Wilson] 1 month ago, PR on eigen
  - some work by reviewers, comments, still waiting
  - Deadline freeze for Ubuntu 26.04 ?
      - important/crucial to get Eigen 3.5 in it
  
### PR to review

#### STACK-OF-TASKS/EIGENPY

- [#571 Linear algebra: Expose the remaining Eigen classes (decompositions and solvers)](https://github.com/stack-of-tasks/eigenpy/pull/571)
   - Created 2 days ago, updated 2 days ago, no status
   - Some TU to finish, should be ready soon

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 292 days ago, updated 90 days ago, status to review
- [#2714 CMake:  add BUILD_STANDALONE_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 12 days ago, updated 6 days ago, no status
   - check above
- [#2718 Beta version of Viser visualizer](https://github.com/stack-of-tasks/pinocchio/pull/2718)
   - Created 7 days ago, updated 2 days ago, no status
   - Nice PR, interresting
   - Comments
       - Works with master branch of Viser, not the latest. 
       - Fix for Talos when same mesh for left/write
       - dependency cycle (includes Pinocchio), due to examples certainly.
       - Wilson th check the PR, then Joris/Guilhem to see how to progress on this

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#729 Update pixi lockfile](https://github.com/coal-library/coal/pull/729)
   - Created 6 days ago, merged 5 days ago
   - Montlhy dependency PR
- [#730 build(deps): bump cachix/cachix-action from 15 to 16](https://github.com/coal-library/coal/pull/730)
   - Created 5 days ago, merged 5 days ago
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - Created 139 days ago, merged 3 days ago
   - Merged of nanobind bindings

#### STACK-OF-TASKS/EIGENPY

- [#567 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/567)
   - Created 6 days ago, merged 5 days ago
   - Montlhy dependency PR
- [#569 build(deps): bump tarides/changelog-check-action from 2 to 3](https://github.com/stack-of-tasks/eigenpy/pull/569)
   - Created 5 days ago, merged 4 days ago
- [#568 build(deps): bump actions/cache from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/568)
   - Created 5 days ago, merged 4 days ago
- [#570 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/570)
   - Created 3 days ago, merged 3 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2713 Add arm running in pixi workflow](https://github.com/stack-of-tasks/pinocchio/pull/2713)
   - Created 12 days ago, merged 6 days ago
   - New arm workflow, works fine except one problem related to per-label options (on arm, cppad codegen does not install, had to disable flag)
   - qemu - how to do an ARM Linux VM 
- [#2719 Add ROS 2 Kilted to CI jobs](https://github.com/stack-of-tasks/pinocchio/pull/2719)
   - Created 7 days ago, merged 6 days ago
   - New ROS distribution supported
- [#2715 Fix hasConfigurationLimit() for mimic joints to return empty vector](https://github.com/stack-of-tasks/pinocchio/pull/2715)
   - Created 12 days ago, merged 6 days ago
   - Problem with configuration joint limits (propagation of the parent to the child)
   - fixed
- [#2720 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2720)
   - Created 6 days ago, merged 4 days ago
   - Montlhy dependency PR
- [#2721 Update ROS section and CI badges in README](https://github.com/stack-of-tasks/pinocchio/pull/2721)
   - Created 4 days ago, merged 3 days ago
   - External contribution to add badge

#### SIMPLE-ROBOTICS/ALIGATOR

- [#332 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/332)
   - Created 6 days ago, merged 5 days ago
   - Montlhy dependency PR

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#89 Improvements to GUI reporting and interactivity for debug elements](https://github.com/Simple-Robotics/candlewick/pull/89)
   - Created 3 days ago, merged 3 days ago
   - Improves interactivity, quality of life


## 2025-06-30

### News

 - [name=Pierre-Guillaume] PUMA published for software development services around the Maestro robotics software stack https://puma.cnrs.fr/entreprise/consultation/512057?orgAcronyme=t5y
 - [name=Pierre-Guillaume] Discussions started between CNRS and Inria (transfer/valorisation services) about the consortium creation.

### Technical discussions

 - [name=Pierre-Guillaume] Recent open issues listed for all projects. Need a tag to filter the ones for the CoreDevs meeting otherwise too many listed.
     - issues with label "to_discuss"
     - new issues within the week
- [name=Justin] CppAD Problem https://github.com/stack-of-tasks/pinocchio/issues/2702
    - answered in the issue, will be in Pinocchio 4
- [name=Guilhem] Split python packaging https://github.com/jrl-umi3218/jrl-cmakemodules/pull/745
    - many PR in different repos related to separating C++ and Python packages, maybe multiple Python packages for different interpreters
    - Another approach by Joris, but a bit too intrusive
    - Some tests with Nix (conclusive), ongoing test with pypi 
    - issue with option name 
        - in example_robot_data : name is install_python_interface
        - in this PR : build_only_python_only vs build_only_python_interface
    - possible to build python interface while reusing the current C++ build
    - use "build_python_interface" and "build_standalone_python_interface"
        - using "bindings" instead of "interface" would be better, but too much impact
        - potentially change to "bindings" with jrl-cmakemodules v2
- [name=Joris] CI ARM Github
    - ARM CI put in place on Proxsuite (release) and Pinocchio, 
    - one test was failing, corrected
    - add this proc architecture on all the repos ?
        - yes


#### stack-of-tasks/pinocchio

 - Items to discuss:

   - [#2712 Release Pinocchio 3.5.0+ to ROS 2 Kilted?](https://github.com/stack-of-tasks/pinocchio/issues/2712)


#### simple-robotics/proxsuite

 - Items to discuss:

   - [#405 CMake regex failure due to special characters in path](https://github.com/Simple-Robotics/proxsuite/issues/405)
   - [#404 Using ProxSuite as a CMake subproject config failure](https://github.com/Simple-Robotics/proxsuite/issues/404)


#### simple-robotics/candlewick

 - Items to discuss:
   - [#4 Add standalone `Visualizer` runtime and IPC communication](https://github.com/Simple-Robotics/candlewick/issues/4)

### PR to review

#### COAL-LIBRARY/COAL


- [#728 merge #658 + #659](https://github.com/coal-library/coal/pull/728)
   - Created 18 hours ago, updated 12 hours ago, no status
   - PR so that both 658 and 659 can be merged independantly
   - Just for checking, will not be merged

#### STACK-OF-TASKS/PINOCCHIO


- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - Created 282 days ago, updated 80 days ago, status to review
- [#2713 Add arm running in pixi workflow](https://github.com/stack-of-tasks/pinocchio/pull/2713)
   - Created 3 days ago, updated 22 hours ago, status to review
   - completed, can be merged
- [#2714 CMake:  add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/stack-of-tasks/pinocchio/pull/2714)
   - Created 3 days ago, updated 20 hours ago, no status
   - see Technical Discussion
- [#2715 Fix hasConfigurationLimit() for mimic joints to return empty vector](https://github.com/stack-of-tasks/pinocchio/pull/2715)
   - Created 2 days ago, updated 1 days ago, no status
   - Forgotten function, brought back, but still to review since the same tangent function is used a bit further in the code
   - Make deadline explicit before Joris handle this
- [#2717 CMakeLists.txt: remove a duplicate option()](https://github.com/stack-of-tasks/pinocchio/pull/2717)
   - Created 7 minutes ago, updated 7 minutes ago, no status
   - Merged
   - How to automatically detect duplicates ?


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#726 CI: nix alls-green](https://github.com/coal-library/coal/pull/726)
   - Created 3 days ago, merged 3 days ago
- [#727 require octomap >= 1.8](https://github.com/coal-library/coal/pull/727)
   - Created 3 days ago, merged 2 days ago
- [#724 broadphase : add a functional API for collision and distance callbacks](https://github.com/coal-library/coal/pull/724)
   - Created 8 days ago, merged 3 days ago
   - Need to be exposed in the nanobind binding

#### STACK-OF-TASKS/EIGENPY

- [#559 ci: setup dependabot](https://github.com/stack-of-tasks/eigenpy/pull/559)
   - Created 3 days ago, merged 3 days ago
   - Activated, had trigerred many PRs, monthly basis
- [#558 CI: nix alls-green](https://github.com/stack-of-tasks/eigenpy/pull/558)
   - Created 3 days ago, merged 3 days ago
- [#566 ci: bump ROS](https://github.com/stack-of-tasks/eigenpy/pull/566)
   - Created 3 days ago, merged 3 days ago
   - Not trigered by dependabot, done manually, to check
- [#564 build(deps): bump cachix/cachix-action from 15 to 16](https://github.com/stack-of-tasks/eigenpy/pull/564)
   - Created 3 days ago, merged 3 days ago
- [#563 build(deps): bump actions/checkout from 3 to 4](https://github.com/stack-of-tasks/eigenpy/pull/563)
   - Created 3 days ago, merged 3 days ago
- [#562 build(deps): bump actions/create-github-app-token from 1 to 2](https://github.com/stack-of-tasks/eigenpy/pull/562)
   - Created 3 days ago, merged 3 days ago
- [#561 build(deps): bump prefix-dev/setup-pixi from 0.8.1 to 0.8.10](https://github.com/stack-of-tasks/eigenpy/pull/561)
   - Created 3 days ago, merged 3 days ago
- [#565 build(deps): bump cachix/install-nix-action from 27 to 31](https://github.com/stack-of-tasks/eigenpy/pull/565)
   - Created 3 days ago, merged 3 days ago

#### STACK-OF-TASKS/PINOCCHIO


- [#2706 Sync submodule cmake](https://github.com/stack-of-tasks/pinocchio/pull/2706)
   - Created 10 days ago, merged 3 days ago

#### SIMPLE-ROBOTICS/PROXSUITE


- [#403 aarch64 numerical precision issue in sparse_maros_meszaros](https://github.com/Simple-Robotics/proxsuite/pull/403)
   - Created 9 days ago, merged 17 hours ago
   - Numerical precision issue ? Stability issue ?
   - Potential deeper issue

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#12 CMake: sync submodule, bump min version to 3.22 & add pixi update workflow](https://github.com/Simple-Robotics/nanoeigenpy/pull/12)
   - Created 22 hours ago, merged 21 hours ago


## 2025-06-23

### News

 - [name=Hugo] SOFA community eager to collaborate more (further STC discussions)

### Technical discussions

- [name=Joris] Breaking API changes anticipated for Coal (v4)
    - Some classes were hardcoded scalar type -> changed for templated design
        - created issues bc people were doing forward declarations
        - also pb with SIMD operations for point vector eigen, memory alignment
        - creating an intermediate structure
        - hpp affordnce : class to find mesh locations for putting a feet, grasping
            - but no work anymore in this lib, so breaking change not a problem
        - Putting a guide online for migrating to the new API
    - Several object can use the same convex stored as shared pointer, which could be removed
    - Object BVH (Bounding Volume Hierarchy)
        - stores point cloud, can be set as convex shape
        - if so, create a convex and puth a shared pointer
        - hides that underneath is a convex (stores a shard pointer that points to itself)
        - put method as deprecated
        - add a new method to explicittely convert a bvh to convex (bvh object can be dropped after)
        - putting a constructor in convex (both for move and copy)
    - Check for additional breaking changes that would be desired (with a solid migration guide)
        - Study the broadphase (callback massively called)
    - google highway (https://github.com/google/highway)
        - use to create multiple optimzed libs depending on the cpu architecture
        - runtime dispatch (generate multiple .so and uses the most appropriate at runtime)
- [name=Justin] CppAD Problem https://github.com/stack-of-tasks/pinocchio/issues/2702
    - postponed for next week
- [name=Joris] How to handle forward declaration / typdefs [#716 convex: add missing typedefs for backward compatibility](https://github.com/coal-library/coal/pull/716)
    - linked to first point in Coal
    - add a fwd.h in Coal 
- [name=Wilson] Added aligator to [DeepWiki](https://deepwiki.com/Simple-Robotics/aligator) (wiki automatically generated by parsing the repo), perhaps interesting tool?
    - generates a readme automatically and proper wiki (with interresting things like graph of classes)
        - need to check how accurate
        - business model, availability long-term ?
- [name=Fabian] ProxSuite CMake issues: [404](https://github.com/Simple-Robotics/proxsuite/issues/404) and [405](https://github.com/Simple-Robotics/proxsuite/issues/405)
    - External contribution from Adobe dev
    - Joris to check and fix (minimal)
- [name=Guilhem] jrl-cmakemodules license [763](https://github.com/jrl-umi3218/jrl-cmakemodules/issues/763)
        - updated the list of licenses in headers, many GPL ! but used just for generating files
        - need to double check, clean
        - wait for v2 of jrl-cmakemodules
        - remove submodules in tarball
- [name=Wilson] Nanobind : PR will be merged this week
    - documentation to be done later (current solution is not satisfying and will have to be changed anyway)


### PR to review

#### COAL-LIBRARY/COAL

- [#724 broadphase : add a functional API for collision and distance callbacks](https://github.com/coal-library/coal/pull/724)
   - created 5 days ago, updated 4 days ago
   - can be merged
   - create an example afterward (python lambda)

#### STACK-OF-TASKS/EIGENPY

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 279 days ago, updated 77 days ago
- [#2706 Sync submodule cmake](https://github.com/stack-of-tasks/pinocchio/pull/2706)
   - created 6 days ago, updated 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR


#### SIMPLE-ROBOTICS/PROXSUITE

- [#403 Nix](https://github.com/Simple-Robotics/proxsuite/pull/403)
   - created 6 days ago, updated 6 days ago
   - Problem appears only on Linux ARM (thanks to Nix)

#### SIMPLE-ROBOTICS/CANDLEWICK


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#715 flake.lock: Update](https://github.com/coal-library/coal/pull/715)
   - created 11 days ago
- [#717 Try to use more recent ros-industrial version](https://github.com/coal-library/coal/pull/717)
   - created 7 days ago
- [#718 Configure dependabot](https://github.com/coal-library/coal/pull/718)
   - created 6 days ago
- [#722 build(deps): bump prefix-dev/setup-pixi from 0.8.1 to 0.8.10](https://github.com/coal-library/coal/pull/722)
   - created 6 days ago
- [#723 build(deps): bump tarides/changelog-check-action from 2 to 3](https://github.com/coal-library/coal/pull/723)
   - created 6 days ago
- [#721 build(deps): bump actions/setup-python from 4 to 5](https://github.com/coal-library/coal/pull/721)
   - created 6 days ago
- [#719 build(deps): bump cachix/install-nix-action from 27 to 31](https://github.com/coal-library/coal/pull/719)
   - created 6 days ago
- [#720 build(deps): bump actions/create-github-app-token from 1 to 2](https://github.com/coal-library/coal/pull/720)
   - created 6 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2704 build(deps): bump prefix-dev/setup-pixi from 0.8.8 to 0.8.10](https://github.com/stack-of-tasks/pinocchio/pull/2704)
   - created 7 days ago
- [#2705 Fix issue #2703](https://github.com/stack-of-tasks/pinocchio/pull/2705)
   - created 7 days ago
- [#2707 Fix : make nvSubtree consistent with mimic joint in all configuration](https://github.com/stack-of-tasks/pinocchio/pull/2707)
   - created 6 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#86 Fix shadow pass using camera frustum, remove using-decl for `coal::OBB`](https://github.com/Simple-Robotics/candlewick/pull/86)
   - created 5 days ago


## 2025-06-16

### News

 - [name=Pierre-Guillaume] 
     - Presentation of the Maestro initiative during a  during a panel discussion at VivaTech
     - New software engineer recruted to oversee the development of the Simple simulator (should arrive in october)

### Technical discussions

 - [name=Joris]
    - Breaking API change of Coal antiipated for Coal (v4) - to discuss next week
    - Still waiting for Eigen PR to be merged by Google
        -  https://gitlab.com/libeigen/eigen/-/merge_requests/1897
 - [name=Joris] Add issues to discuss in the agenda of the meeting (need to support tags, update the scripts).

### Issues to discuss

 - [name=Justin] CppAD Problem https://github.com/stack-of-tasks/pinocchio/issues/2702

### PR to review

#### COAL-LIBRARY/COAL

- [#715 flake.lock: Update](https://github.com/coal-library/coal/pull/715)
   - created 4 days ago, updated 4 days ago
   - Change for required flag in the PR like in Pinocchio so that no marge if CI fails (should be default behavior).
   - Here CI fails for ROS. Can indeed merge is CI ok for Nix.

#### STACK-OF-TASKS/EIGENPY


#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 272 days ago, updated 70 days ago
- [#2704 build(deps): bump prefix-dev/setup-pixi from 0.8.8 to 0.8.10](https://github.com/stack-of-tasks/pinocchio/pull/2704)
   - created 0 days ago, updated 0 days ago
   - Already merged

#### SIMPLE-ROBOTICS/ALIGATOR

- [#331 Add a Python test for MPC-like iteration](https://github.com/Simple-Robotics/aligator/pull/331)
   - created 3 days ago, updated 3 days ago
   - Random NaN after some iterations. Initialisation issue. Need to check with valgrind
 

#### SIMPLE-ROBOTICS/PROXSUITE

#### SIMPLE-ROBOTICS/SIMPLE

#### SIMPLE-ROBOTICS/CANDLEWICK


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#716 convex: add missing typedefs for backward compatibility](https://github.com/coal-library/coal/pull/716)
   - created 4 days ago
   - Putting in place typedef (e.g., Triangle) - problem with projects that do forward declaration of these types.
       - one solution. Header of forward declarations with typedefs
       - to discuss next week

#### STACK-OF-TASKS/PINOCCHIO

- [#2699 build(deps): bump ros-industrial/industrial_ci from 7083afac1ddf852a2923757a7ef588adaba841a9 to e3d16c224caf4832cf68e74093eb70f3a979b4cc](https://github.com/stack-of-tasks/pinocchio/pull/2699)
   - created 7 days ag

#### SIMPLE-ROBOTICS/PROXSUITE

- [#402 update readme](https://github.com/Simple-Robotics/proxsuite/pull/402)
   - created 10 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#79 next](https://github.com/Simple-Robotics/candlewick/pull/79)
   - created 6 days ago
   - many internal changes
- [#81 Fix building with the next version of Coal (devel)](https://github.com/Simple-Robotics/candlewick/pull/81)
   - created 4 days ago
   - solves various issues to use with Coal (devel)
- [#83 Fix FFmpeg not being actually optional when building, add warnings when calling `Visualizer` recording settings in this case](https://github.com/Simple-Robotics/candlewick/pull/83)
   - created 4 days ago
- [#84 Fix display issues with capsules, missing colour for primitives](https://github.com/Simple-Robotics/candlewick/pull/84)
   - created 4 days ago

## 2025-06-02

### News

- [name=Pierre-Guillaume Raverdy] Code for Simple is online
    - Not yet a release
    - Requires upcoming Pinocchio4 (on Simple repo - some compilation issues, monitoring)
    - When to discuss as part of Maestro ? Wait for first release or no ?
        - Start now, will help the first release (recurring topic in the technical discussion)

### Technical discussions

- [name=Joris Vaillant] Breaking changes in Coal (devel branch).
    - ConvexBase are templated now
    - Need to minimize breaking changes in upcomming release (check with Louis)
- [name=Pierre-Guillaume Raverdy] What about recuring PR (Pixi, Ros ) in the agenda ?
    - Only keep in the agenda if the CI fails, can be an important topic
- [name=Guilhem Saurel] Script to generate different cron start date for different projects (avoid starting everything at the same time) https://github.com/nim65s/scripts/blob/hm/md5cron.py (monthly only for now)


### PR to review

#### COAL-LIBRARY/COAL

- [#709 CMake: add COAL_DISABLE_HPP_FCL_WARNINGS option](https://github.com/coal-library/coal/pull/709)
   - created 7 days ago, updated 6 days ago
   - ready for review
- [#711 Update pixi lockfile](https://github.com/coal-library/coal/pull/711)
   - created 1 days ago, updated 1 days ago
   - CI fails, just ROS, minimal

#### STACK-OF-TASKS/EIGENPY

- [#554 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/554)
   - created 1 days ago, updated 1 days ago
   - need to check CI (JRL), just a rebase ?

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 258 days ago, updated 56 days ago
- [#2686 CMake: add COAL_DISABLE_HPP_FCL_WARNINGS](https://github.com/stack-of-tasks/pinocchio/pull/2686)
   - created 7 days ago, updated 6 days ago
   - to review, ongoing discussions
- [#2692 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2692)
   - created 1 days ago, updated 1 days ago
   - CI fails (APT) need to check
- [#2693 build(deps): bump ros-industrial/industrial_ci from 16472786c1ffc53596007da4318db98d1f677933 to 7083afac1ddf852a2923757a7ef588adaba841a9](https://github.com/stack-of-tasks/pinocchio/pull/2693)
   - created 0 days ago, updated 0 days ago
   - network issue during the CI, just need to restart it

#### SIMPLE-ROBOTICS/ALIGATOR

- [#327 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/327)
   - created 1 days ago, updated 1 days ago
   - CI fails, need to add tag for changelog

#### SIMPLE-ROBOTICS/PROXSUITE


#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#131 Update pixi lockfile](https://github.com/Simple-Robotics/proxsuite-nlp/pull/131)
   - created 1 days ago, updated 1 days ago
   - closed
   - archiving the repo now (remove from meeting agenda)

#### SIMPLE-ROBOTICS/CANDLEWICK


### PR merged within the week

#### STACK-OF-TASKS/EIGENPY

- [#553 readme: update apt key usage, fix #552](https://github.com/stack-of-tasks/eigenpy/pull/553)
   - created 13 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2684 Add further check of input arguments for kinematics Jacobians](https://github.com/stack-of-tasks/pinocchio/pull/2684)
   - created 9 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#322 solvers : make proxddp algo's `Results` class copyable again (in C++ and Python)](https://github.com/Simple-Robotics/aligator/pull/322)
   - created 6 days ago
- [#324 solvers : use move workspace and results assignment operators in `SolverProxDDP::setup()`](https://github.com/Simple-Robotics/aligator/pull/324)
   - created 6 days ago
- [#325 Update minimum eigenpy in readme and cmake](https://github.com/Simple-Robotics/aligator/pull/325)
   - created 6 days ago
- [#326 Added wheeled inverted pendulum dynamics](https://github.com/Simple-Robotics/aligator/pull/326)
   - created 6 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#71 Better shadows: soft shadows using percentage-closer filtering (PCF), tighter shadow frustum (from scene AABBs)](https://github.com/Simple-Robotics/candlewick/pull/71)
   - created 7 days ago
- [#74 Fix hangs when `Renderer` or `Visualizer` are destroyed](https://github.com/Simple-Robotics/candlewick/pull/74)
   - created 3 days ago
- [#75 pixi: update lockfile](https://github.com/Simple-Robotics/candlewick/pull/75)
   - created 2 days ago

## 2025-05-26

### News

 - [name=Joris Vaillant] Release pinocchio 3.7
     - Stable version which will be merged in Pinocchio 4
     - Some minor remaining PR to come for Pinocchio 3
     - [Panda3d](https://www.panda3d.org/) for offscreen rendering
 - [name=Pierre-Guillaume Raverdy] Code for Simple is almost online
     - Not yet a release

### Technical discussions

 - [name=Joris Vaillant] License JRL-CMakeModules
     - ROS comment that license is not clear
     - Different licenses used in the module, need to conform with ROS package process/licensing
         - mostly GPLv3, but package not distributed, helps to generate code
         - some distributed files (file external) are in GPL
     - need to sort for v2 version of jrl-cmakemodules
 - [name=Joris Vaillant] Pinocchio 4 CI Debug on Simple-Robotics/pinocchio
     - Created to sort/complete the Github CI, avoid exposing the branch to the general public
     - helps to experiment without too much visibility
     - CTA: Change the description in Github
 - [name=Guilhem Saurel] warning hpp-fcl: flag to opt-out
    - add a flag for pinocchio v3
    - for pinocchio v4, change hpp-fcl to coal
    - prepare a new release for COAL (v4)
        - new PRs from Louis and Nanobind (breaking changes)

### PR to review

#### COAL-LIBRARY/COAL


#### STACK-OF-TASKS/EIGENPY

- [#553 readme: update apt key usage, fix #552](https://github.com/stack-of-tasks/eigenpy/pull/553)
   - created 3 days ago, updated 1 days ago
   - can be merged directly (no source file impacted)

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 248 days ago, updated 46 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#399 topic/osqp: Add the OSQP solver in ProxSuite](https://github.com/Simple-Robotics/proxsuite/pull/399)
   - created 4 days ago, updated 3 days ago
   - Set to WIP

#### SIMPLE-ROBOTICS/CANDLEWICK


### PR merged within the past 2 weeks

#### COAL-LIBRARY/COAL

- [#661 subscribe to ROS buildfarm mails](https://github.com/coal-library/coal/pull/661)
   - created 4 days ago
- [#704 CMake: qhull system or nothing](https://github.com/coal-library/coal/pull/704)
   - created 10 days ago
- [#705 ci: fix nix](https://github.com/coal-library/coal/pull/705)
   - created 10 days ago


#### STACK-OF-TASKS/EIGENPY

- [#534 subscribe to ROS buildfarm mails](https://github.com/stack-of-tasks/eigenpy/pull/534)
   - created 4 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2589 subscribe to ROS buildfarm mails](https://github.com/stack-of-tasks/pinocchio/pull/2589)
   - created 4 days ago
- [#2593 build(deps): bump prefix-dev/setup-pixi from 0.8.2 to 0.8.3](https://github.com/stack-of-tasks/pinocchio/pull/2593)
   - created 0 days ago
- [#2684 Add further check of input arguments for kinematics Jacobians](https://github.com/stack-of-tasks/pinocchio/pull/2684)
   - created 2 days ago, updated 2 days ago
- [#2680 Remove support of 20.04 in linux CI](https://github.com/stack-of-tasks/pinocchio/pull/2680)
   - created 6 days ago
   - To discuss with potential industrial members
   - Python 3.9 still supported. 
       - APT: min 3.10
       - Python foundation supports from 3.9 to 3.13 (5 versions)

#### SIMPLE-ROBOTICS/ALIGATOR

- [#317 Exposing vs in ProxDDP result](https://github.com/Simple-Robotics/aligator/pull/317)
   - created 11 days ago
- [#320 CMakeLists.txt : Update minimum required version of CMake to 3.22](https://github.com/Simple-Robotics/aligator/pull/320)
   - created 3 days ago

#### SIMPLE-ROBOTICS/PROXSUITE


#### SIMPLE-ROBOTICS/CANDLEWICK

- [#58 RobotScene : Add order-independent transparency](https://github.com/Simple-Robotics/candlewick/pull/58)
   - created 7 days ago
- [#59 Implement and use type-safe command buffer uniform push wrappers](https://github.com/Simple-Robotics/candlewick/pull/59)
   - created 6 days ago
- [#60 [core] Revamp SSAO, depth and shadow map pass classes - add move constructors, assignment op, and destructors](https://github.com/Simple-Robotics/candlewick/pull/60)
   - created 6 days ago
- [#61 Rework texture downloader, screenshot capture and video recording, fix `CommandBuffer::submitAndAcquireFence()` not setting the internal pointer to null, fix velocity arrow direction in `RobotDebugScene`](https://github.com/Simple-Robotics/candlewick/pull/61)
   - created 7 days ago
- [#62 Video and screenshot recording: follow-up](https://github.com/Simple-Robotics/candlewick/pull/62)
   - created 6 days ago
- [#63 Video and screenshot recording : part 3](https://github.com/Simple-Robotics/candlewick/pull/63)
   - created 5 days ago
- [#64 [utils | third-party] switch from `stb_image_write.h` to `fpng` for writing PNG files](https://github.com/Simple-Robotics/candlewick/pull/64)
   - created 5 days ago
- [#65 multibody/Visualizer : add `startRecording()`, `stopRecording()` functions, expose to Python](https://github.com/Simple-Robotics/candlewick/pull/65)
   - created 5 days ago
- [#69 Add support for multiple directional lights - with shadow mapping !](https://github.com/Simple-Robotics/candlewick/pull/69)
   - created 3 days ago
- [#70 multibody/Visualizer : use `H` key to toggle GUI](https://github.com/Simple-Robotics/candlewick/pull/70)
   - created 1 days ago


## 2025-05-12

### News

 - [name=Fabian Schramm] Removed CLA (Contributor License Agreement) for proxsuite
 - [name=Joris] New release of Aligator (v0.14) with no dependency on proxsuite-nlp

### Technical discussions

 - [name=Pierre-Guillaume] Preparation of technical roadmaps for some of the software this week.

### PR to review

#### COAL-LIBRARY/COAL

#### STACK-OF-TASKS/EIGENPY

#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 234 days ago, updated 32 days ago, **pr status to review**

#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 51 days ago, updated 4 days ago, **pr status to review**
   - to be closed, improved implementaton on another branch

#### SIMPLE-ROBOTICS/CANDLEWICK


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#701 Update pixi lockfile](https://github.com/coal-library/coal/pull/701)
   - created 8 days ago

#### STACK-OF-TASKS/EIGENPY

- [#551 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/551)
   - created 6 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2672 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2672)
   - created 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#310 Move constraint sets from `proxsuite-nlp`](https://github.com/Simple-Robotics/aligator/pull/310)
   - created 3 days ago
- [#312 Add polymorphic value wrapper, remove dependence on `proxsuite-nlp` headers](https://github.com/Simple-Robotics/aligator/pull/312)
   - created 3 days ago
- [#309 Merge parts of `proxsuite-nlp` (manifolds and constraints) into aligator](https://github.com/Simple-Robotics/aligator/pull/309)
   - created 4 days ago
- [#313 Managed matrix](https://github.com/Simple-Robotics/aligator/pull/313)
   - created 2 days ago
   - allows to have Eigen matrix 
- [#314 topic/next : aligator 0.14](https://github.com/Simple-Robotics/aligator/pull/314)
   - created 2 days ago
 
## 2025-05-05

### News

 - [name=Pierre-Guillaume] Inria's workshop on software for robotics moved to September (to avoid conflict with 2rm workshop)

### Technical discussions

 - [name=Pierre-Guillaume] As a reminder, the agenda has no more "wip" PRs
 - [name=Pierre-Guillaume] Discuss on preparing roadmaps for the different software (identifying new features planned, defining a release process)
     - should we have a roadmap written somewhere, so that users know what will happen, updated twice a year ?
         - Do this for 3 projects first (pinocchio, coal, aligator) to see if it works
         - research projects may be difficult? 
             - nobody full-time 
             - research opportunities change priorities and hard to predict the outcome
         - We try and see
     - Can we have monthly release ?
         - Is it desirable? 
         - what about hard deadline ? 
             - try more like a prediction/objective but no guarantees (especially manpower)
         - timing of pinocchio3
             - took a long time, was announced way before but postponned
     - How is SOFA doing?
         - example of [bi-annual roadmap](https://www.sofa-framework.org/consortium/roadmap/)
         - feedback: content/how to do has changed overtime since it was done periodically 
         - overall, it eases the technical governance
 - [name=Joris] Remove CLA in proxsuite ?
     - Why a CLA (Contributor License Agreements) needed in ProxSuite
     - Confirm to whom the rights are assigned (unclear). Valid CLA? 
     - it seems we have added it because osqp had a similar cla: https://gist.github.com/jcarpent/67dfb0cbcc4a1a4ed0d8dea190af9d08 (written on top "adapted from osqp")

### PR to review

#### COAL-LIBRARY/COAL

- [#702 [cmake] Remove superfluous call to `FINDPYTHON`](https://github.com/coal-library/coal/pull/702)
   - created 3 days ago, updated 3 days ago
   - ref. https://github.com/coal-library/coal/commit/041ac9f3ad90a0fe564774233e665831e9ce8a84
   - better to avoid transitive dependency ?
   - ref. https://cmake.org/cmake/help/latest/module/FindPythonInterp.html :`PYTHON_EXECUTABLE`
   - CAPS for variables
   - Related to: https://github.com/jrl-umi3218/jrl-cmakemodules/pull/761

#### STACK-OF-TASKS/EIGENPY


#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 227 days ago, updated 25 days ago
- [#2672 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2672)
   - created 0 days ago, updated 0 days ago
   - merged

#### SIMPLE-ROBOTICS/ALIGATOR


#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 47 days ago, updated 34 days ago
- [#397 Allow users-defined `THROW_PRETTY` and `CHECK_ARGUMENT_SIZE` macros](https://github.com/Simple-Robotics/proxsuite/pull/397)
   - created 5 days ago, updated 5 days ago
   - to close since author does not respond, may be reopened later (may be related to CLA taking a lot of time to validate)

#### SIMPLE-ROBOTICS/CANDLEWICK


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#699 Fix autodoc inner class](https://github.com/coal-library/coal/pull/699)
   - created 7 days ago
   - issue with generating the inner class prototype from the xml.
   - Alternative: 
       - https://robotpy.github.io/cxxheaderparser/
       - https://pypi.org/project/doxmlparser/ (in-tree doxygen)
- [#700 Dont update master](https://github.com/coal-library/coal/pull/700)
   - created 6 days ago
- [#701 Update pixi lockfile](https://github.com/coal-library/coal/pull/701)
   - created 4 days ago

#### STACK-OF-TASKS/EIGENPY

- [#547 Use devel as default branch](https://github.com/stack-of-tasks/eigenpy/pull/547)
   - created 6 days ago
- [#549 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/549)
   - created 4 days ago
- [#551 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/551)
   - created 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2665 build(deps): bump ros-industrial/industrial_ci from cfe5c929f7dbb0374c01bc26821ec8eb72f6d4e8 to 16472786c1ffc53596007da4318db98d1f677933](https://github.com/stack-of-tasks/pinocchio/pull/2665)
   - created 7 days ago
- [#2666 Change default branch](https://github.com/stack-of-tasks/pinocchio/pull/2666)
   - created 6 days ago
- [#2668 Implement `captureImage` for Panda3D visualizer](https://github.com/stack-of-tasks/pinocchio/pull/2668)
   - created 5 days ago
- [#2671 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2671)
   - created 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#297 Change work in progress branch](https://github.com/Simple-Robotics/aligator/pull/297)
   - created 6 days ago
- [#298 Add CMake macro `aligator_create_python_extension()` to export](https://github.com/Simple-Robotics/aligator/pull/298)
   - created 6 days ago
- [#299 Merge expose-stage-data.cpp into expose-stage.cpp](https://github.com/Simple-Robotics/aligator/pull/299)
   - created 5 days ago
- [#300 [gar] Add `LqrProblemTpl::isApprox()` and helper `lqrKnotsSameDim`, check dimensions in `LqrKnotTpl::isApprox()`](https://github.com/Simple-Robotics/aligator/pull/300)
   - created 5 days ago
- [#301 [gar] Add fwd header, rename `{ riccati-impl.hpp => riccati-kernel.hpp }`](https://github.com/Simple-Robotics/aligator/pull/301)
   - created 5 days ago
- [#304 [python] make BlkMatrixPythonVisitor an incomplete type when template argument is wrong](https://github.com/Simple-Robotics/aligator/pull/304)
   - created 5 days ago
- [#305 .gersemirc : add bench dir](https://github.com/Simple-Robotics/aligator/pull/305)
   - created 5 days ago
- [#306 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/306)
   - created 4 days ago
- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 185 days ago
- [#307 Officially remove support for Pinocchio 2, require Pinocchio >= 3.4](https://github.com/Simple-Robotics/aligator/pull/307)
   - created 3 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#395 Use devel as default branch](https://github.com/Simple-Robotics/proxsuite/pull/395)
   - created 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#130 Update pixi lockfile](https://github.com/Simple-Robotics/proxsuite-nlp/pull/130)
   - created 4 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#10 Add equivalent to eigenpy::register_symbolic_link_to_registered_type](https://github.com/Simple-Robotics/nanoeigenpy/pull/10)
   - created 20 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#39 determine Python API's default shader path at runtime using relative path](https://github.com/Simple-Robotics/candlewick/pull/39)
   - created 8 days ago
- [#40 Remove std::optional for `Visualizer::debugScene`, initialize in ctor](https://github.com/Simple-Robotics/candlewick/pull/40)
   - created 7 days ago
- [#41 Remove print statement in `__init__.py`](https://github.com/Simple-Robotics/candlewick/pull/41)
   - created 7 days ago
- [#42 Add pixi lockfile update workflow](https://github.com/Simple-Robotics/candlewick/pull/42)
   - created 7 days ago
- [#43 [python] Fix `Visualizer` getters for Pinocchio 3.5.0](https://github.com/Simple-Robotics/candlewick/pull/43)
   - created 7 days ago
- [#44 Fix shader paths again](https://github.com/Simple-Robotics/candlewick/pull/44)
   - created 6 days ago

## 2025-04-28

### News

 - [name=Joris Vaillant] Inria TechDays on Robotics on June 18th/19th ? Conflict with CNRS 2rm TechDays. Ask to postpone

### Technical discussions

 - [name=Joris Vaillant] Ubuntu 20.04 no more available in Github Actions
 - [name=Pierre-Guillaume] CoreDevs meeting organisation. Stop showing WIP PRs from now on


### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 445 days ago, updated 46 days ago, **pr status wip**
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 71 days ago, updated 49 days ago, **pr status wip**
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 67 days ago, updated 6 days ago, **pr status wip**
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 65 days ago, updated 30 days ago, **pr status wip**

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 708 days ago, updated 49 days ago, **pr status wip**

#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 228 days ago, updated 39 days ago, **pr status wip**
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 220 days ago, updated 18 days ago, **pr status to review**
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 106 days ago, updated 49 days ago, **pr status wip**
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 73 days ago, updated 49 days ago, **pr status wip**
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 72 days ago, updated 49 days ago, **pr status wip**
- [#2652 Update mjcf parser](https://github.com/stack-of-tasks/pinocchio/pull/2652)
   - created 9 days ago, updated 9 days ago
   - this will soon get merged in devel, this PR should be closed once explanations are given to the contributor
   - To be closed
- [#2654 [WIP] Introduce the next-generation of Python bindings using nanobind](https://github.com/stack-of-tasks/pinocchio/pull/2654)
   - created 8 days ago, updated 6 days ago
   - Will be closed soon (rather introduced on topic-simulation)
- [#2664 Introducing model graph](https://github.com/stack-of-tasks/pinocchio/pull/2664)
   - created 3 days ago, updated 3 days ago
   - define the model as intermediate graph structures
   - back to wip
- [#2665 build(deps): bump ros-industrial/industrial_ci from cfe5c929f7dbb0374c01bc26821ec8eb72f6d4e8 to 16472786c1ffc53596007da4318db98d1f677933](https://github.com/stack-of-tasks/pinocchio/pull/2665)
   - created 0 days ago, updated 0 days ago
   - merged

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 175 days ago, updated 1 days ago, **pr status wip**

#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 37 days ago, updated 24 days ago, **pr status to review**
   - Lucas will discuss with Justin
- [#393 Allow users to provide their own THROW_PRETTY and CHECK_ARGUMENT_SIZE macros](https://github.com/Simple-Robotics/proxsuite/pull/393)
   - created 5 days ago, updated 3 days ago
   - Ping the contributor (use max instead of infinity)

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#10 Add equivalent to eigenpy::register_symbolic_link_to_registered_type](https://github.com/Simple-Robotics/nanoeigenpy/pull/10)
   - created 10 days ago, updated 10 days ago
   - reviews taken into account
   - introduce a deprecation with a date
   - possibly introduce the deprecated C++17 tag 

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#37 Add Candlewick runtime (executable)](https://github.com/Simple-Robotics/candlewick/pull/37)
   - created 15 days ago, updated 11 days ago, **pr status wip**
- [#39 determine Python API's default shader path at runtime using relative path](https://github.com/Simple-Robotics/candlewick/pull/39)
   - created 1 days ago, updated 1 days ago
   - merged

### PR merged within the past 2 weeks



#### COAL-LIBRARY/COAL

- [#693 flake.lock: Update](https://github.com/coal-library/coal/pull/693)
   - created 6 days ago
- [#682 Add support for Convex16 and Convex32](https://github.com/coal-library/coal/pull/682)
   - created 18 days ago
- [#697 Fix autodoc generation on Windows](https://github.com/coal-library/coal/pull/697)
   - created 3 days ago


#### STACK-OF-TASKS/EIGENPY

- [#546 Update C++ standard for clang-format to 11, apply updated formatting rules](https://github.com/stack-of-tasks/eigenpy/pull/546)
   - created 3 days ago
- [#545 Add user-defined literal `""_a` for `bp::arg`](https://github.com/stack-of-tasks/eigenpy/pull/545)
   - created 3 days ago


#### STACK-OF-TASKS/PINOCCHIO

- [#2646 build(deps): bump prefix-dev/setup-pixi from 0.8.4 to 0.8.5](https://github.com/stack-of-tasks/pinocchio/pull/2646)
   - created 4 days ago
- [#2648 unittest/python : add visualizer bindings visitor test, add CMake util to create C++ Python modules for tests](https://github.com/stack-of-tasks/pinocchio/pull/2648)
   - created 2 days ago
- [#2647 [python] Fix for getters in VisualizerPythonVisitor](https://github.com/stack-of-tasks/pinocchio/pull/2647)
   - created 3 days ago
- [#2658 build(deps): bump prefix-dev/setup-pixi from 0.8.5 to 0.8.8](https://github.com/stack-of-tasks/pinocchio/pull/2658)
   - created 7 days ago
- [#2657 build(deps): bump ros-industrial/industrial_ci from 3e67ec54d63496e076267392148a26229740befc to cfe5c929f7dbb0374c01bc26821ec8eb72f6d4e8](https://github.com/stack-of-tasks/pinocchio/pull/2657)
   - created 7 days ago
- [#2659 Fix custom scalar support](https://github.com/stack-of-tasks/pinocchio/pull/2659)
   - created 6 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#286 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/aligator/pull/286)
   - created 11 days ago
- [#291 Update CITATIONS.bib and CITATION.cff](https://github.com/Simple-Robotics/aligator/pull/291)
   - created 4 days ago
- [#292 Reverse sign of StateErrorResidual](https://github.com/Simple-Robotics/aligator/pull/292)
   - created 2 days ago
- [#293 macos-linux-pixi workflow: change branch rules](https://github.com/Simple-Robotics/aligator/pull/293)
   - created 2 days ago
- [#294 Fix segfault in `FrameCollisionResidual`, add corresponding test in `test_frames.py`](https://github.com/Simple-Robotics/aligator/pull/294)
   - created 2 days ago

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#129 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite-nlp/pull/129)
   - created 11 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#38 Add second constructor to `RobotScene`, streamline `Visualizer`](https://github.com/Simple-Robotics/candlewick/pull/38)
   - created 7 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#11 Fix Windows installation issue](https://github.com/Simple-Robotics/nanoeigenpy/pull/11)
   - created 3 days ago


## 2025-04-14

### News

- [name=Pierre-Guillaume] In the context of TIRREX, completing a PUMA proposal for software development tasks (jrl-cmakemodules v2, integrating with gazebo/blender/..., POC for ProxSuite, POC for RTSan checks, QPBenchmarks)

### Technical discussions

- [name=Joris] disussion wrt managing PR for fork of fork (check Github documentation)

- [name=Wilson] nanoeigenpy as a host dependency of Coal. We use headers from nanoeigenpy. When we will use Pixi build, need to handle more properly host, build and runtime dependencies. 
  - Candlewick will have a new runtime (executable target `candlewick_visualizer`, WIP name). Exists because async renderer without IPC isn't possible with just threads (at least not on macOS which requires `SDL_Window` be launched/interacted with on main thread)

### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 434 days ago, updated 35 days ago, **pr status wip**
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 60 days ago, updated 38 days ago, **pr status wip**
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 56 days ago, updated 6 days ago, **pr status wip**
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 54 days ago, updated 19 days ago, **pr status wip**
- [#682 Add support for Convex16 and Convex32](https://github.com/coal-library/coal/pull/682)
   - created 14 days ago, updated 5 days ago, **pr status wip**

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 697 days ago, updated 38 days ago, **pr status wip**

#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 217 days ago, updated 28 days ago, **pr status wip**
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 209 days ago, updated 7 days ago, **pr status to review**
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 95 days ago, updated 38 days ago, **pr status wip**
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 62 days ago, updated 38 days ago, **pr status wip**
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 61 days ago, updated 38 days ago, **pr status wip**
- [#2646 build(deps): bump prefix-dev/setup-pixi from 0.8.4 to 0.8.5](https://github.com/stack-of-tasks/pinocchio/pull/2646)
   - created 0 days ago, updated 0 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 164 days ago, updated 11 days ago, **pr status wip**
- [#286 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/aligator/pull/286)
   - created 7 days ago, updated 7 days ago
   - check with valgrind wrt Ubuntu/Python 3.9

#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 26 days ago, updated 13 days ago, **pr status to review**

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#129 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite-nlp/pull/129)
   - created 7 days ago, updated 7 days ago
   - check for putting automatically labels on PRv(wrt changelog)?

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#37 Add Candlewick runtime (executable)](https://github.com/Simple-Robotics/candlewick/pull/37)
   - created 4 days ago, updated 3 days ago

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#688 Remove useless #ifdef COAL_WITH_CXX11_SUPPORT](https://github.com/coal-library/coal/pull/688)
   - created 8 days ago
- [#690 [pre-commit.ci] pre-commit autoupdate](https://github.com/coal-library/coal/pull/690)
   - created 7 days ago
- [#689 Sync submodule CMake](https://github.com/coal-library/coal/pull/689)
   - created 7 days ago
- [#693 flake.lock: Update](https://github.com/coal-library/coal/pull/693)
   - created 2 days ago

#### STACK-OF-TASKS/EIGENPY

- [#542 Fix issue on Eigen 3.4.90 + sync submodule CMake](https://github.com/stack-of-tasks/eigenpy/pull/542)
   - created 10 days ago
- [#543 [pre-commit.ci] pre-commit autoupdate](https://github.com/stack-of-tasks/eigenpy/pull/543)
   - created 7 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2640 build(deps): bump actions/create-github-app-token from 1 to 2](https://github.com/stack-of-tasks/pinocchio/pull/2640)
   - created 7 days ago
- [#2644 [Model] Improve error message](https://github.com/stack-of-tasks/pinocchio/pull/2644)
   - created 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#391 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite/pull/391)
   - created 7 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#31 Fix Coal primitive loader for `GEOM_BOX`](https://github.com/Simple-Robotics/candlewick/pull/31)
   - created 10 days ago
   - fix issue wrt length box de Coal  (size was 2x)
- [#34 Move python bindings dir](https://github.com/Simple-Robotics/candlewick/pull/34)
   - created 6 days ago
- [#35 Change main render passes' transparency blend state](https://github.com/Simple-Robotics/candlewick/pull/35)
   - created 5 days ago
   - pb with transparency of body of Upkie
- [#36 GUI updates: fix HUD toggles, add "about" window, add robot info table, add `GeometryObject` and plane toggles](https://github.com/Simple-Robotics/candlewick/pull/36)
   - created 5 days ago
   - Added UI panel to manipulate meshes in realtime
   - How to save/reuse the changes? Not handled for now
- [#38 Add second constructor to `RobotScene`, streamline `Visualizer`](https://github.com/Simple-Robotics/candlewick/pull/38)
   - created 3 days ago

## 2025-04-07

### News

 - [name=Pierre-Guillaume] Adding CANDLEWICK as a project tracked by Maestro. 

### Technical discussions

 - [name=Wilson] Waiting for nanoeigenpy and candlewick to be added to condaforge
     - https://github.com/conda-forge/staged-recipes/pull/29606 (nanoeigenpy)
     - https://github.com/conda-forge/staged-recipes/pull/29627 (candlewick)

### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 427 days ago, updated 28 days ago, **pr status wip**
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 53 days ago, updated 31 days ago, **pr status wip**
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 49 days ago, updated 7 days ago, **pr status wip**
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 47 days ago, updated 12 days ago, **pr status wip**
- [#682 Add support for Convex16 and Convex32](https://github.com/coal-library/coal/pull/682)
   - created 7 days ago, updated 4 days ago **pr status wip**
   - reduce memory footprint of meshes in Coal 
   - Windows documentation is failing (related to parser)
- [#688 Remove useless #ifdef COAL_WITH_CXX11_SUPPORT](https://github.com/coal-library/coal/pull/688)
   - created 1 days ago, updated 1 days ago
   - merged

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 690 days ago, updated 31 days ago, **pr status wip**
- [#542 Fix issue on Eigen 3.4.90 + sync submodule CMake](https://github.com/stack-of-tasks/eigenpy/pull/542)
   - created 3 days ago, updated 2 days ago, **pr status wip**


#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 210 days ago, updated 21 days ago, **pr status wip**
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 202 days ago, updated 31 days ago, **pr status to review**
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 88 days ago, updated 31 days ago, **pr status wip**
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 55 days ago, updated 31 days ago, **pr status wip**
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 54 days ago, updated 31 days ago, **pr status wip**
- [#2617 Fix hpp-fcl dependency](https://github.com/stack-of-tasks/pinocchio/pull/2617)
   - created 24 days ago, updated 14 days ago, **pr status wip**
- [#2640 build(deps): bump actions/create-github-app-token from 1 to 2](https://github.com/stack-of-tasks/pinocchio/pull/2640)
   - created 0 days ago, updated 0 days ago
   - merged

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 157 days ago, updated 4 days ago, **pr status wip**
   - still ongoing work

#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 19 days ago, updated 6 days ago, **pr status to review**
   - under review

#### SIMPLE-ROBOTICS/CANDLEWICK
- [#31 https://github.com/Simple-Robotics/candlewick/pull/31](https://github.com/Simple-Robotics/candlewick/pull/31)
    - created 4 days ago

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#681 Remove doxygen version constraint](https://github.com/coal-library/coal/pull/681)
   - created 7 days ago
- [#684 Update pixi lockfile](https://github.com/coal-library/coal/pull/684)
   - created 6 days ago
- [#687 Macros: fix coal assert](https://github.com/coal-library/coal/pull/687)
   - created 5 days ago
- [#686 Specify submodule branches](https://github.com/coal-library/coal/pull/686)
   - created 5 days ago

#### STACK-OF-TASKS/EIGENPY

- [#540 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/540)
   - created 6 days ago
- [#541 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/541)
   - created 4 days ago
- [#538 Fix issue for sparse matrix conversions](https://github.com/stack-of-tasks/eigenpy/pull/538)
   - created 12 days ago
   - fixed issue with order of internal indices of sparse matrices (discrepencies between scipy and eigen)

#### STACK-OF-TASKS/PINOCCHIO

- [#2630 Update README.md for new minimal C++ version](https://github.com/stack-of-tasks/pinocchio/pull/2630)
   - created 7 days ago
- [#2631 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2631)
   - created 6 days ago
- [#2633 Update readme](https://github.com/stack-of-tasks/pinocchio/pull/2633)
   - created 5 days ago
   - add core-dev team
- [#2636 Sync submodule CMake](https://github.com/stack-of-tasks/pinocchio/pull/2636)
   - created 3 days ago
- [#2637 Add CRBA CasADi example](https://github.com/stack-of-tasks/pinocchio/pull/2637)
   - created 3 days ago
   - Add example after comment from user
- [#2638 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2638)
   - created 2 days ago
- [#2639 build(deps): bump prefix-dev/setup-pixi from 0.8.3 to 0.8.4](https://github.com/stack-of-tasks/pinocchio/pull/2639)
   - created 0 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#282 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/282)
   - created 6 days ago
- [#283 [gar] Rename {LQRKnot,LQRProblem} to {LqrKnot, LqrProblem}](https://github.com/Simple-Robotics/aligator/pull/283)
   - created 6 days ago
   - split of PR still open
- [#284 Correct references to equations.](https://github.com/Simple-Robotics/aligator/pull/284)
   - created 4 days ago

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#128 Update pixi lockfile](https://github.com/Simple-Robotics/proxsuite-nlp/pull/128)
   - created 6 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#6 Add BSD-3 Clause license](https://github.com/Simple-Robotics/nanoeigenpy/pull/6)
   - created 10 days ago
- [#7 Add package.xml](https://github.com/Simple-Robotics/nanoeigenpy/pull/7)
   - created 7 days ago
- [#8 Add Accelerate support to pixi](https://github.com/Simple-Robotics/nanoeigenpy/pull/8)
   - created 5 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#28 [cmake] slight refactor of examples listfile, update README](https://github.com/Simple-Robotics/candlewick/pull/28)
    - merged 3 days ago
- [#29 [examples] rename Python examples, check for in go2 example](https://github.com/Simple-Robotics/candlewick/pull/29)
    - merged 3 days ago
- [#30 Add Python example to load robot descriptions](https://github.com/Simple-Robotics/candlewick/pull/30)
    - merged 3 days ago
    - nice PR from Stéphane :)
- [#32 README : add pre-commit ci badge](https://github.com/Simple-Robotics/candlewick/pull/32)
    - merged 3 days ago
- [#33 [core] use C++20 <source_location> to replace error macros](https://github.com/Simple-Robotics/candlewick/pull/33)
    - merged 3 days ago

## 2025-03-31

### News

- [name=Joris] [Release d'aligator 0.12.0](https://github.com/Simple-Robotics/aligator/releases/tag/v0.12.0)
    - Minor release for compatibility with crocodyl v3.0.1
    - Possibly one of the last release ensuring this compatibility

### Technical discussions

- [name=Joris] Archivage de proxsuite-nlp et fusion avec aligator
    - proxsuite-nlp contained the manifold, non-linear strategy of aligator. Constraint in proxsuite-nlp defined by a function + operators
    - keeping proxsuite-nlp makes less sense due to interoperability
    - fuse proxsuite-nlp with aligator (not as subproject to avoid adding complexity). Message in README, archive repository and fuse
- [name=Guilhem] [keep-sorted](https://github.com/google/keep-sorted)
    - ordering lines and block of codes
    - could be used to handle large list of sources in CMake files
    - not yet tested
    - simplify the GH table of content in README
- [name=Joris] Génération de TOC sur github
    - Voir plutôt [mdBook](https://rust-lang.github.io/mdBook/)
    - Sphinx ?


### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 420 days ago, updated 21 days ago, **pr status wip**
   - no progress yet
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 46 days ago, updated 24 days ago, **pr status wip**
   - no progress yet
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 42 days ago, updated 7 days ago, **pr status wip**
   - work on nanoeigenpy has been addressed first
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 40 days ago, updated 5 days ago, **pr status wip**
   - compile separately code / binding
   - required plenty of small changes with regards to BUILD_ONLY_PYTHON_INTERFACE
   - TODO : apply same structure on tests

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 683 days ago, updated 24 days ago, **pr status wip**
- [#538 Fix issue for sparse matrix conversions](https://github.com/stack-of-tasks/eigenpy/pull/538)
   - created 5 days ago, updated 5 days ago
   - Wilson noticed sparse matrices are not ordered
   - Fixed since eigen-3.4.90 (fix indices)
   - Status of the Eigen project maintenance raises questions
   - Copy the scipy.sparse_matrix and sort the indicies

#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 203 days ago, updated 14 days ago, **pr status wip**
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 195 days ago, updated 24 days ago, **pr status to review**
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 81 days ago, updated 24 days ago, **pr status wip**
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 48 days ago, updated 24 days ago, **pr status wip**
   - Required for pinocchio-v4
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 47 days ago, updated 24 days ago, **pr status wip**
- [#2617 Fix hpp-fcl dependency](https://github.com/stack-of-tasks/pinocchio/pull/2617)
   - created 17 days ago, updated 7 days ago, **pr status wip**
   - check who leads on this one (Joris when he gets back)

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, rename `LQRKnot` and `LQRProblem`, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 150 days ago, updated 4 days ago, **pr status wip**
   - PR just rebased

#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 12 days ago, updated 7 days ago, **pr status to review**
   - Tests were failing, review would be needed now


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#675 PyPI: coal-library -> coal](https://github.com/coal-library/coal/pull/675)
   - created 7 days ago
- [#676 README/CHANGELOG: updates for hpp-fcl -> coal](https://github.com/coal-library/coal/pull/676)
   - created 7 days ago
- [#678 Fix doc parsing via doxygen scripts](https://github.com/coal-library/coal/pull/678)
   - created 5 days ago
   - versions doxygen was supposed to be < 1.13
   - this PR should allow to remove the guard

#### STACK-OF-TASKS/EIGENPY

- [#537 Update ROS CI](https://github.com/stack-of-tasks/eigenpy/pull/537)
   - created 14 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2624 Fix ModelTpl::check() link](https://github.com/stack-of-tasks/pinocchio/pull/2624)
   - created 11 days ago
- [#2627 Fix PCH and ccache build](https://github.com/stack-of-tasks/pinocchio/pull/2627)
   - created 10 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#278 croco v3: boost -> std pointers](https://github.com/Simple-Robotics/aligator/pull/278)
   - created 10 days ago



## 2025-03-24

### News

 - [name=Guilhem] crocoddyl v3
     - breaking change (remove dependency to boost shared pointers, now using stl ones)
 - [name=Guilhem] PyPI: coal-library -> coal

### Technical discussions

 - [name=Joris] Branches workflow: How to apply it to pinocchio
     - daily build only run only on default branch (master). Another argument to use devel as the default branch
     - cache is taken from default branch. Again another argument!
     - switch from master(default)/devel to master(stable)/devel(default)
         - no renaming of master to main 
     - announcement to do on all channels, do right away
- [name=Joris] [With pixi, tests link to pinocchio in .pixi/envs folder #2615](https://github.com/stack-of-tasks/pinocchio/issues/2615)
    - tests shoud remain linked to built libraries and not install (use CMake build rpath)


### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 413 days ago, updated 14 days ago, **pr status wip**
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 39 days ago, updated 17 days ago, **pr status wip**
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 35 days ago, updated 14 days ago, **pr status wip**
   - choose how to generate bindings (boostpython vs nanobind)
   - difficulty to generate documentation too
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 33 days ago, updated 3 days ago, **pr status wip**
   - remaining issue related to some cache variables in jrl_cmakemodules that do not prefix with project name
   - issue with generation of documentation

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 676 days ago, updated 17 days ago, **pr status wip**
- [#537 Update ROS CI](https://github.com/stack-of-tasks/eigenpy/pull/537)
   - created 7 days ago, updated 7 days ago
   - done and ready for review and merge

#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 196 days ago, updated 7 days ago, **pr status wip**
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 188 days ago, updated 17 days ago, **pr status to review**
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 74 days ago, updated 17 days ago, **pr status wip**
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 41 days ago, updated 17 days ago, **pr status wip**
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 40 days ago, updated 17 days ago, **pr status wip**
- [#2590 CI: update ROS](https://github.com/stack-of-tasks/pinocchio/pull/2590)
   - created 32 days ago, updated 17 days ago, **pr status wip**
   - CI is failing
- [#2617 Fix hpp-fcl dependency](https://github.com/stack-of-tasks/pinocchio/pull/2617)
   - created 10 days ago, updated 6 days ago, **pr status wip**
   - target pinocchio-default (interface library), which can or no link on a shared library (generated or not with the template instantiation)
- [#2624 Fix ModelTpl::check() link](https://github.com/stack-of-tasks/pinocchio/pull/2624)
   - created 4 days ago, updated 4 days ago
   - CI fails due to pch, can be merged anyway
- [#2627 Fix ccache cache key](https://github.com/stack-of-tasks/pinocchio/pull/2627)
   - created 3 days ago, updated 3 days ago
   - more to be fixed : cache GitHub Actions wrongly named, issue with pch

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, rename `LQRKnot` and `LQRProblem`, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 143 days ago, updated 5 days ago, **pr status wip**
- [#278 croco v3: boost -> std pointers](https://github.com/Simple-Robotics/aligator/pull/278)
   - created 3 days ago, updated 3 days ago
   - see technical discussions
   - upgrade of dependencies + release v0.12


#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 5 days ago, updated 3 days ago, **pr status wip**

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#674 Use double precision for GJK/EPA when coal is compiled in float](https://github.com/coal-library/coal/pull/674)
   - created 6 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2623 Update ROS CI](https://github.com/stack-of-tasks/pinocchio/pull/2623)
   - created 7 days ago
- [#2476 Try to use pre compiled header to accelerate the build](https://github.com/stack-of-tasks/pinocchio/pull/2476)
   - created 132 days ago
- [#2607 Use google benchmark instead of our legacy benchmark system](https://github.com/stack-of-tasks/pinocchio/pull/2607)
   - created 19 days ago
- [#2626 Set back PINOCCHIO_DEFAULT_QUATERNION_NORM_TOLERANCE_VALUE definition](https://github.com/stack-of-tasks/pinocchio/pull/2626)
   - created 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#277 Fix `HistoryCallback` initialization in examples](https://github.com/Simple-Robotics/aligator/pull/277)
   - created 7 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#386 [do not merge] Sync devel and master](https://github.com/Simple-Robotics/proxsuite/pull/386)
   - created 12 days ago
- [#388 Fix pip wheels for windows](https://github.com/Simple-Robotics/proxsuite/pull/388)
   - created 4 days ago




## 2025-03-17

### News
 - [name=Joris] [Proxsuite v0.7.2 released](https://github.com/Simple-Robotics/proxsuite/releases/tag/v0.7.2)

### Technical discussions

- [name=Joris] [Generating pip INSTALLER and METADADA file when installing a Python bindings with CMake](https://github.com/conda-forge/pinocchio-feedstock/issues/139)
    - check with ongoing PR that allows to rely on system dependencies and not pip dependencies
    - Guilhem will get in touch with Silvio
- [name=Guilhem] Branches workflow
    - Past issue with default clone policy (devel branch, often broken) - old way
    - Currently better dev practices.
    - Tools often use main/master by default, need additional config to change
    - Current way, master/main for development, then people use eithers tags or package manager if they want stable version.
    - Ease all our scripts (referring to master)
    - Proposal
        - go for a workflow main ? (instead of master/devel)
        - using a staging branch to perform CI/build all, then automate merging in main ? (GitHub tools or Mergify)
        - prepare a common announcement for all repos ?
            - integrate in the RELEASE thru an issue
            - setup channels for dev announcement?
        - finalize discussions this week

### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 406 days ago, updated 7 days ago, **pr status wip**
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 32 days ago, updated 10 days ago, **pr status wip**
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 28 days ago, updated 7 days ago, **pr status wip**
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 26 days ago, updated 10 days ago, **pr status wip**

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 669 days ago, updated 10 days ago, **pr status wip**

#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 189 days ago, updated 10 days ago, **pr status to review**
   - await for Pinocchio-4 : back to wip, need to notify them about this
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 181 days ago, updated 10 days ago, **pr status wip**
- [#2476 Try to use pre compiled header to accelerate the build](https://github.com/stack-of-tasks/pinocchio/pull/2476)
   - created 125 days ago, updated 10 days ago, **pr status wip**
   - close PR, negligible gains while increased complexity, no merge
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 67 days ago, updated 10 days ago, **pr status wip**
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 34 days ago, updated 10 days ago, **pr status wip**
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 33 days ago, updated 10 days ago, **pr status wip**
- [#2590 CI: update ROS](https://github.com/stack-of-tasks/pinocchio/pull/2590)
   - created 25 days ago, updated 10 days ago, **pr status wip**
- [#2607 Use google benchmark instead of our legacy benchmark system](https://github.com/stack-of-tasks/pinocchio/pull/2607)
   - created 12 days ago, updated 3 days ago, **pr status wip**
- [#2617 Fix hpp-fcl dependency](https://github.com/stack-of-tasks/pinocchio/pull/2617)
   - created 3 days ago, updated 3 days ago
- [#2620 build(deps): bump ros-industrial/industrial_ci from 8d0620b3c43fc3bb2599b6ede6e0a261a2eced02 to 3e67ec54d63496e076267392148a26229740befc](https://github.com/stack-of-tasks/pinocchio/pull/2620)
   - created 0 days ago, updated 0 days ago
   - await for Guilhem's work (back to wip)
- [#2621 build(deps): bump cachix/install-nix-action from 30 to 31](https://github.com/stack-of-tasks/pinocchio/pull/2621)
   - created 0 days ago, updated 0 days ago
   - merged
- [#2622 build(deps): bump cachix/cachix-action from 15 to 16](https://github.com/stack-of-tasks/pinocchio/pull/2622)
   - created 0 days ago, updated 0 days ago
   - merged

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, rename `LQRKnot` and `LQRProblem`, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 136 days ago, updated 3 days ago, **pr status wip**

#### SIMPLE-ROBOTICS/PROXSUITE

- [#386 [do not merge] Sync devel and master](https://github.com/Simple-Robotics/proxsuite/pull/386)
   - created 5 days ago, updated 3 days ago, **pr status wip**


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#665 Float precision](https://github.com/coal-library/coal/pull/665)
   - created 5 days ago
   - Memory gain and possibly performance gain using float precision, while using some algorithms in double to preserve precision where needed
- [#666 flake.lock: Update](https://github.com/coal-library/coal/pull/666)
   - created 5 days ago
- [#668 Add tracy profiling](https://github.com/coal-library/coal/pull/668)
   - created 5 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2528 Add missing Python example for testing](https://github.com/stack-of-tasks/pinocchio/pull/2528)
   - created 84 days ago
- [#2608 Enhacing casting support for multiple floating-point scalars and Casadi and CppAD types](https://github.com/stack-of-tasks/pinocchio/pull/2608)
   - created 10 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#272 Add MPC test/example.](https://github.com/Simple-Robotics/aligator/pull/272)
   - created 20 days ago
- [#274 Allow customization of the initial solution.](https://github.com/Simple-Robotics/aligator/pull/274)
   - created 12 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#384 Fix Visual Studio 17.13 build](https://github.com/Simple-Robotics/proxsuite/pull/384)
   - created 6 days ago
- [#376 black -> ruff](https://github.com/Simple-Robotics/proxsuite/pull/376)
   - created 34 days ago

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#125 Remove absolute path for boost library](https://github.com/Simple-Robotics/proxsuite-nlp/pull/125)
   - created 7 days ago

## 2025-03-10

### News

- [name=Pierre-Guillaume] Maestro to be presented at Agimus exploitation plan workshop (internal EU project presentation)
- [name=Joris] Expected release for eigenpy, pinocchio

### Technical discussions

- [name=Etienne] While TSID not in the scope of Maestro but is used, should we handle release ? No pending changes currently (devel/master) but need to check conda packaging (synchronization with pinocchio) - redo for 3.13 (Joris)
- [name=Wilson] What to do with the 2 Python bindings (boost and nanobind). What if both are loaded? Having both is not good practice. Split pyton bindings. Distribute separately. Legacy is Boost. Boost/nano 2 namespace differents. v2 -> coal-nanobind. Continue to distribute both (boost and nano) for some time to help other projects migrate. No new features on boost binding (all new dev on nano binding). Keep both for 1 year. Need to update find_python2/find_python3 (unified [FindPython](https://cmake.org/cmake/help/latest/module/FindPython.html) module in cmake since 3.12). Need to update jrl_cmakemodules. Release 1.0 by may. then 2.0 that does not supports ubuntu 20.04 (end-of-life)
- [name=Wilson] dicsuss next week about eigen release

### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 399 days ago, updated 3 days ago - **pr status to review**
   - wait for end of life ubuntu 20.04 in may, then PR can be updated -> change to wip
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 25 days ago, updated 3 days ago - **pr status wip**
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 21 days ago, updated 3 days ago - **pr status wip**
   - identify binding upstream (eigen), integration with automatic documentation, issue with some versions of doxygen that fail when parsing functions
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 19 days ago, updated 3 days ago - **pr status wip**

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 662 days ago, updated 3 days ago - **pr status wip**

#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 182 days ago, updated 3 days ago - **pr status to review**
   - wait for topic_simulation
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 174 days ago, updated 3 days ago - **pr status to review**
   - wait for topic_simulation
- [#2476 Try to use pre compiled header to accelerate the build](https://github.com/stack-of-tasks/pinocchio/pull/2476)
   - created 118 days ago, updated 3 days ago - **pr status wip**
   - work on pause
- [#2528 Add missing Python example for testing](https://github.com/stack-of-tasks/pinocchio/pull/2528)
   - created 77 days ago, updated 3 days ago - **pr status to review**
   - Justin to rebase, process
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 60 days ago, updated 3 days ago - **pr status wip**
   - wait for topic_simulation
- [#2555 build(deps): bump ros-industrial/industrial_ci from 8d0620b3c43fc3bb2599b6ede6e0a261a2eced02 to 8c9b2a6657124a2abf96ef0137f354b0b02d1330](https://github.com/stack-of-tasks/pinocchio/pull/2555)
   - created 49 days ago, updated 3 days ago - **pr status to review**
   - to close, other PR include sha1
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 27 days ago, updated 3 days ago - **pr status wip**
   - wait for topic_simulation
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 26 days ago, updated 3 days ago - **pr status wip**
   - wait for topic_simulation
- [#2590 CI: update ROS](https://github.com/stack-of-tasks/pinocchio/pull/2590)
   - created 18 days ago, updated 3 days ago - **pr status wip**
   - wait for buildfarm ROS (crash due to RAM limit) - splitting the bindings will help
- [#2607 Use google benchmark instead of our legacy benchmark system](https://github.com/stack-of-tasks/pinocchio/pull/2607)
   - created 5 days ago, updated 3 days ago - **pr status wip**
- [#2608 Enhacing casting support for multiple floating-point scalars and Casadi and CppAD types](https://github.com/stack-of-tasks/pinocchio/pull/2608)
   - created 3 days ago, updated 3 days ago - **pr status to review**
   - Issue with cast double to float (pinocchio prevents loss of precision) - need to update PR

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, rename `LQRKnot` and `LQRProblem`, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 129 days ago, updated 3 days ago - **pr status to review**
   - need to rebase, work on internal memory alloc, parallelisation, change to wip
- [#272 Add MPC test/example.](https://github.com/Simple-Robotics/aligator/pull/272)
   - created 13 days ago, updated 3 days ago - **pr status to review**
   - ongoing review by Wilson
- [#274 Allow customization of the initial solution.](https://github.com/Simple-Robotics/aligator/pull/274)
   - created 5 days ago, updated 3 days ago - **pr status to review**
   - ongoing review by Wilson

#### SIMPLE-ROBOTICS/PROXSUITE

- [#376 black -> ruff](https://github.com/Simple-Robotics/proxsuite/pull/376)
   - created 27 days ago, updated 3 days ago - **pr status to review**
   - Joris to check CI issues - can be merged


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#662 CI: update ros distros](https://github.com/coal-library/coal/pull/662)
   - created 18 days ago - **no pr tag**
- [#664 Fix typo in Readme section title](https://github.com/coal-library/coal/pull/664)
   - created 6 days ago - **no pr tag**

#### STACK-OF-TASKS/EIGENPY

- [#536 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/536)
   - created 7 days ago - **no pr tag**

#### STACK-OF-TASKS/PINOCCHIO

- [#2606 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2606)
   - created 5 days ago - **no pr tag**
- [#2591 CMake: fix for hpp-fcl/coal v3](https://github.com/stack-of-tasks/pinocchio/pull/2591)
   - created 16 days ago - **no pr tag**

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#124 Update pixi lockfile](https://github.com/Simple-Robotics/proxsuite-nlp/pull/124)
   - created 9 days ago - **no pr tag**
    
## 2025-03-03

### News

 - [name=Pierre-Guillaume] Maestro will attend [Automatica](https://automatica-munich.com/en/trade-fair/) (Munich, 24-27 June) along Inria teams with a dedicated booth
 - [name=Joris] Mimic joint support Release: articulation following the motion of another one with an affine transformation

### Technical discussions

- [name=Pierre-Guillaume] Comments on PR labels and CONTRIBUTING.md file, schedule deployement with the coming days
     - see the [associated note](https://notes.inria.fr/PXecdWGFRG2Y7oMIarZICQ#)
     - "draft" vs "pr wip". What's the difference ?
     - human-supervision vs automatization (up to 30 PR a week ok?)
     - labels only managed by maintainers, mergify (external service)
- [name=Joris] Re: How to split main library/bindings build (coal [PR #658](https://github.com/coal-library/coal/pull/658)) 


### PR to review

#### COAL-LIBRARY/COAL

- [#320 Benchmark for Nesterov-accelerated GJK vs. GJK timings [WIP]](https://github.com/coal-library/coal/pull/320)
   - created 962 days ago, updated 743 days 
   - old PR to close (no more work - Louis)
- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 392 days ago, updated 392 days ago
   - lib expose static and shared - currently link to static, link to shared instead ?
   - reentrant on static only ? linked to old ubuntu ? check with JosephM 
   - still need to hide symbols on Mac (gcc flag)
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 18 days ago, updated 10 days ago
   - see technical discussion
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 14 days ago, updated 13 days ago
   - nanobind allows to benefit from the cross-versioning on Python 3.8-3.13
   - maintenance cost of eigenpy long-term
   - possible issues with users using it through pinocchio: need of a double support on both eigenpy and nanobind
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 12 days ago, updated 12 days ago
   - see technical discussion
- [#662 CI: update ros distros](https://github.com/coal-library/coal/pull/662)
   - created 11 days ago, updated 7 days ago
   - PR ready for merge
   - ref https://github.com/jrl-umi3218/jrl-cmakemodules/pull/735

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 655 days ago, updated 75 days ago
   - As discussed last week, low priority: Justin will work on it when available

#### STACK-OF-TASKS/PINOCCHIO

- [#2204 Introduced inertia/symmetric3 minus operators](https://github.com/stack-of-tasks/pinocchio/pull/2204)
   - created 333 days ago, updated 258 days ago
   - Joris to send: inquire about the log cholesky
- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 175 days ago, updated 98 days ago
   - wait for pinocchio 4
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 167 days ago, updated 13 days ago
   - wait for pinocchio 4
- [#2476 Try to use pre compiled header to accelerate the build](https://github.com/stack-of-tasks/pinocchio/pull/2476)
   - created 111 days ago, updated 110 days ago
   - back to wip/draft, wait for contributor
- [#2528 Add missing Python example for testing](https://github.com/stack-of-tasks/pinocchio/pull/2528)
   - created 70 days ago, updated 14 days ago
   - rebase and merge (mergify can add rebase button - different fron github one which is merge in fact)
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 53 days ago, updated 47 days ago
   - wait for pinocchio 4
- [#2555 build(deps): bump ros-industrial/industrial_ci from 8d0620b3c43fc3bb2599b6ede6e0a261a2eced02 to 8c9b2a6657124a2abf96ef0137f354b0b02d1330](https://github.com/stack-of-tasks/pinocchio/pull/2555)
   - created 42 days ago, updated 7 days ago
- [#2557 Add <include\> tag support in MJCF parser](https://github.com/stack-of-tasks/pinocchio/pull/2557)
   - created 38 days ago, updated 16 days ago
   - send email (Megane) - use git coauthor?
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 20 days ago, updated 3 days ago
   - wait for pinocchio 4
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 19 days ago, updated 17 days ago
   - wait for pinocchio 4
- [#2590 CI: update ROS](https://github.com/stack-of-tasks/pinocchio/pull/2590)
   - created 11 days ago, updated 11 days ago
   - not yet ready: build-farm ros suffers from lack of RAM
   - ongoing work by Guilhem
- [#2591 CMake: fix for hpp-fcl/coal v3](https://github.com/stack-of-tasks/pinocchio/pull/2591)
   - created 9 days ago, updated 9 days ago
   - condition was breaking
   - ready: already active on the ros farm

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, rename `LQRKnot` and `LQRProblem`, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 122 days ago, updated 3 days ago
- [#272 Add MPC test/example.](https://github.com/Simple-Robotics/aligator/pull/272)
   - created 6 days ago, updated 6 days ago
- [#273 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/273)
   - created 2 days ago, updated 2 days ago
   - ready to be merged

#### SIMPLE-ROBOTICS/PROXSUITE

- [#376 black -> ruff](https://github.com/Simple-Robotics/proxsuite/pull/376)
   - created 20 days ago, updated 20 days ago
   - following Stéphane's work, Guilhem is working on it

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#124 Update pixi lockfile](https://github.com/Simple-Robotics/proxsuite-nlp/pull/124)
   - created 2 days ago, updated 2 days ago
   - merged

### PR merged within the week

#### COAL-LIBRARY/COAL

- [#663 Update pixi lockfile](https://github.com/coal-library/coal/pull/663)
   - created 2 days ago

#### STACK-OF-TASKS/EIGENPY

- [#535 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/535)
   - created 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2593 build(deps): bump prefix-dev/setup-pixi from 0.8.2 to 0.8.3](https://github.com/stack-of-tasks/pinocchio/pull/2593)
   - created 7 days ago
- [#2441 Extend Support for Mimic Joint](https://github.com/stack-of-tasks/pinocchio/pull/2441)
   - created 154 days ago
- [#2599 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2599)
   - created 2 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#375 Replace `!= None` with `is not None` in Python bindings](https://github.com/Simple-Robotics/proxsuite/pull/375)
   - created 20 days ago

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#92 Add BFGS ](https://github.com/Simple-Robotics/proxsuite-nlp/pull/92)
   - created 276 days ago
    
## 2025-02-24

### News

- First CoreDevs meeting

### Technical discussions

- [name=Joris] How to split main library/bindings build (coal PR #658)
    - how to ease the build of projects and Python bindings
    - 3 approaches
        - "if" in cmakefiles
        - in the same repo, split cmakelist with with project/sub-project which can be activated or compiled separately (slight more complex). Issue with jrl-cmakemodules.
        - have 2 repositories (involves a lot of work)
    - 2 POCs currently (approaches 1 & 2), ongoing
    - example SOFA: https://sofa-framework.github.io/doc/programming-with-sofa/create-your-plugin/#plugin-architecture

### PR to review

#### COAL-LIBRARY/COAL

- [#320 Benchmark for Nesterov-accelerated GJK vs. GJK timings [WIP]](https://github.com/coal-library/coal/pull/320)
   - created 952 days ago, updated 733 days ago
   - Louis assigned on it (not a priority so far) - standby
- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 382 days ago, updated 382 days ago
   - still meaningful
   - define private linking (hiding all qhullsymbols) - check mac vs linux
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 8 days ago, updated 2 days ago
   - see technical discussion (1st POC)
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 4 days ago, updated 3 days ago
   - main effort eigenpy move to nano (Lucas and Wilson assigned)
   - change to label WIP
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 2 days ago, updated 2 days ago
   - see technical discussion (2nd POC)
- [#661 subscribe to ROS buildfarm mails](https://github.com/coal-library/coal/pull/661)
   - created 1 days ago, updated 1 days ago
   - merged
- [#662 CI: update ros distros](https://github.com/coal-library/coal/pull/662)
   - created 1 days ago, updated 1 days ago
   - Guilhem assigned. Need to filter old ros distros

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 645 days ago, updated 65 days ago
   - PR needs to be cleaned (packaging) - Justin assigned, low priority
- [#534 subscribe to ROS buildfarm mails](https://github.com/stack-of-tasks/eigenpy/pull/534)
   - created 1 days ago, updated 1 days ago
   - merged


#### STACK-OF-TASKS/PINOCCHIO

- [#2591 CMake: fix for hpp-fcl/coal v3](https://github.com/stack-of-tasks/pinocchio/pull/2591)
    - Prefer to wait for topic-simulation to be merged (Pinocchio v4)
- [#2590 CI: update ROS](https://github.com/stack-of-tasks/pinocchio/pull/2590)
    - Reformatting CMake
    - Prefer to wait for topic-simulation to be merged (Pinocchio v4)
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
    - Just a PoC 
    - Manage header includes in Pinocchio. Applied to all codebase when approved
- [#2557 Add \<include\> tag support in MJCF parser](https://github.com/stack-of-tasks/pinocchio/pull/2557)
    - Going to be included in Pinocchio v4, minor PR
    - Need to contact the contributor
- [#2555 build(deps): bump ros-industrial/industrial_ci](https://github.com/stack-of-tasks/pinocchio/pull/2555)
    - PR dependabot
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
    - PR attempting to improve performances on Eigen expression
    - Waiting for topic-simulation (Pinocchio v4)
- [#2528 Add missing Python example for testing](https://github.com/stack-of-tasks/pinocchio/pull/2528)
    - Rebase and merge to improve test coverage
- [#2476 Try to use pre compiled header to accelerate the build](https://github.com/stack-of-tasks/pinocchio/pull/2476)
    - Wilson conducted additional experiments in Aligator. To be rediscussed with him
- [#2441 Extend Support for Mimic Joint](https://github.com/stack-of-tasks/pinocchio/pull/2441)
    - Almost ready. Small discussion wrt integrate
    - Python binding issue (warning to deal with models with mimic joints and algos that do not support mimics).
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
    - Need to check in details
- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
    - Need to check in details
- [#2204 Introduced inertia/symmetric3 minus operators](https://github.com/stack-of-tasks/pinocchio/pull/2204)
    - Need check on matrices

    
#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, rename `LQRKnot` and `LQRProblem`, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 112 days ago, updated 11 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#376  black -> ruff](https://github.com/Simple-Robotics/proxsuite/pull/376)
   - created 15 days agom, updated 14 days ago
   - conflicts to be solved

### PR merged within the week
