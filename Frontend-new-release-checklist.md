This document explains what should be done on the start of a new release (on develop right after a major/minor release to prod).

- update node (which updates npm) to the latest LTS version (https://nodejs.org/en/) by changing https://github.com/dockstore/dockstore-ui2/blob/develop/.nvmrc
- update Angular by following https://update.angular.io/ . `--force` may be required due to technical debt.
- update minor/patch versions of all dependencies using `npm update`. `--legacy-peer-deps` may be required due to technical debt.
- manually update latest versions of certain dependencies of note (Akita, Cytoscape, Cypress, etc)

Not frontend:
- update WDL version
- update Nextflow version
- update cwltool version