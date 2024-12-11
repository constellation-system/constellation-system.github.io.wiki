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

