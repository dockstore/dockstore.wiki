This document explains what should be done on the start of a new release (on develop right after a major/minor release to prod).

1. update node (which updates npm) to the latest LTS version (https://nodejs.org/en/) by changing https://github.com/dockstore/dockstore-ui2/blob/develop/.nvmrc . May need to update Angular below first.
1. update Angular by following https://update.angular.io/ . `--force` may be required due to technical debt.
1. run `npx ng version` to double check that everything Angular is updated to the correct version
1. update minor/patch versions of all dependencies using `npm update`. `--legacy-peer-deps` may be required due to technical debt.
1. manually update latest versions of certain dependencies of note (Akita, Cytoscape, Cypress, Karma, etc)
1. Create a new Angular project using the new CLI and check that the following hasn't greatly changed. If it has, consider switching to the new one:
   - check that .browserslistrc
   - check that the src/polyfills.ts 

Not frontend:
- update WDL version
- update Nextflow version
- update cwltool version