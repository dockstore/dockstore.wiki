## Introduction

For this tutorial, we will be working with https://github.com/dockstore-testing/dockstore-workflow-md5sum-unified which is an instance of a checker workflow. A checker workflow (or a testing workflow) is a workflow that wraps the original workflow and a validation tool to be run together, feeding the results of the original workflow to the validation tool which will exit with a zero exit code when the results are validated correctly. Ideally, the checker workflow should use the same parameters as the original workflow. 

[[images/testing_workflow.png]]

(image copied from https://docs.google.com/document/d/1PTge27WBOKCiR2MkVSOvWKUwnFk0kx-bjq39aKRQxcY/edit?usp=sharing )

After registering and publishing a workflow constructed in this way on Dockstore, the workflow will be visible to other users of Dockstore and will also be available in via our implementation of the [GA4GH Tool Registry Service API](https://github.com/ga4gh/tool-registry-service-schemas). It is this API that will be accessed by the [GA4GH Workflow Testbed](https://docs.google.com/document/d/1y--yeRGsmV2zGiytFgattddFh9e763UIvWTiQDDj7zQ/edit?usp=sharing). 

We will be implementing a more streamlined method for checker workflow registration, but for now we provide a mini-tutorial for how to register a checker workflow in Dockstore.

## Procedure

For this exercise, you should work and use https://github.com/dockstore-testing/dockstore-workflow-md5sum-unified
Additionally, you may find it useful to work with https://staging.dockstore.org/ which is an emphemeral testing environment where you can freely experiment.

In brief, in the example provided, both a checker workflow and a "real" workflow are workflows. You will currently register both as independent workflows in Dockstore until we provide a more streamlined procedure for it. In the simplest case, you will follow http://docs.dockstore.org/docs/publisher-tutorials/workflows/#quick-registration-via-the-web-ui to add the "real" workflow and then follow http://docs.dockstore.org/docs/publisher-tutorials/workflows/#manual-registration-of-workflows to add the checker workflow as a workflow from the same repository. 

### CWL

First, you will want to determine whether your workflow is going to follow the ["workflow wrapped in a checker workflow"](https://github.com/dockstore-testing/dockstore-workflow-md5sum-unified/blob/develop/checker_workflow_wrapping_workflow.cwl) model or the ["command line tool wrapped in a checker workflow"](https://github.com/dockstore-testing/dockstore-workflow-md5sum-unified/blob/develop/checker_workflow_wrapping_tool.cwl) model. 

In the first model, you will register the [underlying workflow](https://dockstore.org/workflows/dockstore-testing%2Fdockstore-workflow-md5sum-unified) and then the [checker workflow](https://dockstore.org/workflows/dockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fcwl_checker).

[[images/image1.png]]
[[images/image3.png]]

In the second model, you will register the underlying tool by first building the Docker image on quay.io, and then [quick registering](http://docs.dockstore.org/docs/publisher-tutorials/getting-started-with-dockstore/#register-your-tool-in-dockstore) the tool. Then you will register the checker workflow as above. 

### WDL

For WDL, we only provide an example of a [checker](https://dockstore.org/workflows/dockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fwdl_checker) wrapping a ["real" workflow](https://dockstore.org/workflows/dockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fwdl). 

[[images/image4.png]]
[[images/image5.png]]

### Finishing up

For now, you will want to mark the checker workflow using a label. Go to the Labels tab for the checker workflow, hit "Edit", enter `checker-workflow`, then hit "Save".