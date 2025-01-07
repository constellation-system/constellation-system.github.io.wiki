This page documents the software development practices used in the Constellation project.  _This document is evolving, and will likely continue to do so for some time_.

# Maturity Levels

Constellation is meant to support a range of activities from research and advanced development to core infrastructure.  Therefore, it defines a telescoping series of maturity levels for different branches.  The following table shows requirements at each level:

|    Level     | Merge Target Tracking | Clean Lint  | Unit Tests  | Stress Test | All Tests Pass | Coverage Targets | Documentation |
|--------------|-----------------------|-------------|-------------|-------------|----------------|------------------|---------------|
| Experimental |                       |             |             |             |                |                  |               |
| Pre-Merge    | Recommended           | Recommended |             |             | Recommended    |                  |               |
| Development  | N/A                   | Required    | Recommended |             | Required       | Recommended      | Recommended   |
| Pre-Release  | Required              | Required    | Required    | Required    | Required       | Required         | Required      |
| Production   | Required              | Required    | Required    | Required    | Required       | Required         | Required      |

## Experimental

The experimental maturity level is meant to support exploratory work not currently targeted for integration back into anything.  This is meant for research projects, or for investigation of major architectural changes.  It imposes minimal limitations on development, but also requires the most work to merge changes back in.  Generally, experimental branches will be converted to one or more feature branches in order to merge the changes back into `devel`.

## Pre-Merge

Pre-merge branches represent the dedicated development of a specific feature or set of changes with a common theme.  These branches may persist for some time, and may end up spawning multiple sub-feature branches that are merged back into `devel`.  The exact quality practices followed on a feature branch may vary depending on the nature of the branch and its longevity.  For short-lived pre-merge branches intended to be merged on a relatively short timeline, the all tests pass and clean lint requirements will generally be upheld, but there is little need to track the `devel` branch and merge in new changes.  Longer-lived pre-merge branches will need to maintain coherence with `devel`, but may develop changes that break the existing test suites for long periods of time.

## Development

Development branches should represent relatively stable states in the development process.  They should maintain a state where all tests pass, so as to assure monotonically-increasing quality and stability.  At no point should there be any kind of "known failure" list, including removal or disabling of tests.  Development branches should also maintain style and code quality standards.  The `cargo clippy` lining tool should always pass cleanly, as should `cargo fmt`, and any additional static analysis tools should report clean results.  However, as development branches represent ongoing development, it is not necessarily wise to maintain coverage targets and documentation rigorously, as APIs and code structure are not considered completely stable.

## Pre-Release

Pre-release branches represent work in the process of preparation for a release.  These branches should represent release candidates that are actively undergoing release testing and certification.  Development branches will undergo a stabilization period involving test expansion and stabilization, instituting system- and stress-testing, and documentation prior to transitioning to this state.  Additionally, the level of documentation and test coverage may start off relatively low, and be steadily increased as the branch progresses towards release.

## Production

Production branches are intended for use by general audiences.  They must meet strict quality guidelines, test coverage and stability, and must be thoroughly documented so as to be usable by third parties.

# Revision Control

Constellation uses a git workflow inspired by [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).  This maintains the following branches:
* `devel`: the primary development branch.  This branch is the target of all merges, and represents the "current state" of development.  Each individual commit in `devel` should represent a complete, non-breaking change, an it should be possible to rewind `devel` to any commit and have the basic quality requirements met.  This branch is maintained at the development maturity level.
* `release/X` branches: branches tracking releases, with `X` being replaced by the version number of the release.  These are treated similarly to the `devel` branch, but specifically track changes made against supported releases.  These branches are maintained at the production maturity level.
* `project/*` branches: branches from `devel`, which accumulate changes from a significant ongoing effort that will be merged in bulk in one ore more steps.  This convention exists to allow projects to maintain different maturity levels and avoid excessive "churn" on `devel`.
* Feature branches: branches from either `devel` or a release branch, representing development of a specific feature.  Feature branches do not need to meet the same maturity requirements as `devel` and release branches, and can have any maturity level.  As they progress towards integration into `devel`, they will necessarily adopt pre-merge and ultimately development maturity levels.
Release candidate branches: branches from `devel` leading up to a release, on which all pre-release work for a particular release takes place.  These branches should be maintained at the pre-release maturity level.

## Feature Branch Management

All development should take place on feature branches.  Changes should never be committed directly to `devel` or a `release/X` branch in most cases.  The only exceptions to this are to fix specific issues, such a botched merge.  Feature branches are created off of a target (usually `devel` or a `release/X` branch) in order to work on a specific feature or set of features.  For large or complex features worked on by many people, a feature branch may itself act as a mini-`devel`, and may institute its own maturity practices and quality gates.  This will generally be done with the approval of the project.

Feature branches will always be squashed before being committed back to their target; thus, they may be squashed and/or rebased as convenience dictates.

### Merging Procedures

When work on a feature branch reaches its conclusion, it is prepared and merged back into its target branch (usually devel).  The steps for doing this are as follows:
1. Update the feature branch from its merge target.
1. Ensure that the feature branch is up to the quality standards of the target.  This usually means ensuring all tests pass, clean linting, etc.  With release target branches, this will involve updating documentation, examples and other artifacts.
1. Conduct any code review and fix all issues.
1. Verify CI/CD builds and tests are successful, that any coverage targets have been met, and that any other automated commit-gates are satisfied.
1. Verify that all commits have been properly signed.
1. Squash all commits, have authors and code reviewers sign the single commit.
1. Merge the feature branch.

# Release Planning and Process

Releases should have a planned set of features, and should consist of two phases.  The first phase is principal development, wherein the planned features are developed.  The second is release engineering, which focuses on improving stability, maturity, and ultimately preparing for release.

## Principal Development

The release plan should identify three major milestones, with criteria for each:

* **Minimum Operating Capacity (MOC)**: This should represent the point at which the planned features or expansions can be assembled into a bare minimum operational system, which can then be subjected to basic system tests.  Past MOC, development should generally build onto the initial system structure, as opposed to building components or features in isolation, though this is not a hard and fast rule.
* **Initial Operating Capacity (IOC)**: This should represent the point at which a basic "skeleton" of the planned features or expansions are in place, and the whole system can be demonstrated.  Substantial portions of the planned features may be missing, and performance may not be up to the desired level.  This is the point where the system can be subjected to basic end-to-end testing.  This roughly corresponds to "alpha".
* **Full Operating Capacity (FOC)**: This should represent the point at which all targeted features are complete, and the system has reached a level of stability and maturity that it can be subjected to stress-testing, field-testing, and use by external users.  This roughly corresponds to "beta".

## Release Engineering

The following are the milestones for release engineering:

* **Feature Freeze**: Work on and changes to features ceases, and the current state of features represents what is expected to be released.  Further work focuses on stabilization.
* **Satisfactory Coverage**: Unit test coverage has reached the point where it is considered satisfactory, as have system and end-to-end tests.  Stress-tests are considered to be sufficient.  User testing has expanded to the point where it provides suitable input.
* **Zero-Bug Backlog**: This refers to a point where there are no outstanding issues targeted at the current release older than 24 hours.  This alone does not ensure stability, but rather than the backlog of issues has been cleared.
* **Code Freeze**: Development ceases, and only approved changes are committed past this point.  Pre-release code review and documentation begins.  All changes must correspond to critical issues identified in code review, or bugs identified in testing.
* **Release Candidate**: Release candidates are tagged and subsequently put through pre-release testing.
* **Quiet Period**: The release candidate is subjected to release testing (including stress-, user-, and field-testing for a specific length of time.  It must undergo testing for this period without any critical issues being identified.  Once it passes this period, it is considered certified for release.
* **Release**: Branches are updated and merged as necessary, language-specific packages are created and uploaded, OS-specific installation packages are generated and distributed, and any release announcements are made.
