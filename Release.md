## Overview

After successful deployment, update relevant systems and notify users.

## Process

### Deployment to Test

**Email**: notify affected users of deployment to test, and scheduled deployment to production of the same version.

### Deployment to Production

**Email**: notify affected users of deployment to production.

**Jira**: ensure issues have correct fix version, and transition them to *Done*.

**Git**: merge **release** into **master**.

**Git**: delete feature branches for deployed issues.

**Jira**: release and add a release date to the version.