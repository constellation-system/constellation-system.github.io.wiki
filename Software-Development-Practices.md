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