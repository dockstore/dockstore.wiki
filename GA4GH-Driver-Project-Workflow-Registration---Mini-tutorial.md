For this tutorial, we will be working with https://github.com/dockstore-testing/dockstore-workflow-md5sum-unified which is an instance of a checker workflow. A checker workflow (or a testing workflow) is a workflow that wraps the original workflow and a validation tool to be run together, feeding the results of the original workflow to the validation tool which will exit with a zero exit code when the results are validated correctly. Ideally, the checker workflow should use the same parameters as the original workflow. 

![diagram of a testing workflow](images/testing\ workflow.png)

After registering and publishing a workflow constructed in this way on Dockstore, the workflow will be visible to other users of Dockstore and will also be available in via our implementation of the GA4GH Tool Registry Service API (link here). It is this API that will be accessed by the Workflow Testbed (link here). 

We will be implementing a more streamlined method for checker workflow registration, but for now we provide a sketch for how to register a checker workflow in Dockstore.
