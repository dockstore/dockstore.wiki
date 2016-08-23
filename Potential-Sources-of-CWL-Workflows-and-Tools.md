## Overview

There are actually quite a few caches of CWL workflows and tools available that we should look at for bulk import and synchronization.

## SOP

So we need to think about how these repos work with Dockstore.  Ideally, these repos contain Dockerfiles and CWL workflows/tools and the authors build with Quay.io and register on Dockstore.  The reality is most sites don't do this, the Dockerfile and CWL is often not in the same repo and this kinda breaks the process for Dockstore.  I think a general idea could be:

1) best case, the repo authors adapt to build on Quay.io and register on Dockstore
1) or, probably the reality, most authors won't structure their repos and use Quay.io the way we like.  So we could fork the repos to the OpenGenomics organization, make changes to support auto-builds on Quay.io and registration on Dockstore, and pull request back to the original project.  That would allow us to move forward with registering on the Dockstore without having to wait for upstream repos/projects to adopt our way of working.  The downside is this makes it possible that tools in Dockstore are not kept up to date.

## CWL Workflows and Tools

* the official CWL workflow/tools repo: https://github.com/common-workflow-language/workflows
* workflows and tools from Duke: 
    * https://github.com/Duke-GCB/MMAP-cwl
    * https://github.com/Duke-GCB/GGR-cwl
* Kyle's repo which includes many tools in the MC3 repo: https://github.com/OpenGenomics

## Dockerfiles

* UCSC repo of Dockerfiles: https://github.com/BD2KGenomics/cgl-docker-lib
    * corresponding build Docker images: https://quay.io/organization/ucsc_cgl
* https://hub.docker.com/u/scidap/

## Other Repositories

These could possibly support the GA4GH Tool Registry API standard.

* BioShadock
* BioBoxes
* Galaxy Toolshed