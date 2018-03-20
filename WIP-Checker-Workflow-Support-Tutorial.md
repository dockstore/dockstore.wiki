NOTE: This page is under construction. None of this is guaranteed to be valid until this notice is removed.
# Checker Workflows
Checker workflows are additional workflows you can associate with a tool or workflow. The purpose of them is to ensure that a tool or workflow, given some inputs, produces the expected outputs. Below is a visual overview of how a checker workflow looks.

![Checker Workflow Layout](https://raw.githubusercontent.com/wiki/ga4gh/dockstore/checker-workflow.png)
The term entry will be used as a generic term to refer to both tools and workflows.

The entry that a checker workflow is testing will be referred to as a original tool/workflow/entry.

For this tutorial we will be registering a checker workflow to test an original tool that calculates the MD5sum of a file.
https://github.com/dockstore-testing/md5sum-checker

#### Quick overview of structure
One point of confusion is that a checker workflow contains a validation tool/workflow. The validation tool/workflow is what does the bulk of the validation. It is responsible for ensuring that the results of the original entry match expected results. The checker workflow refers to the workflow that connects the original entry with the validation tool/workflow, so that it can be run as one workflow.

Also like regular workflows a checker workflow can take input from an input parameter file. The checker workflow can either use the input parameter file for the original entry, or it can define its own. The second case is useful for when the validation tool/workflow has some extra parameters not required by the original entry.

#### Output of checker workflow
To ensure that checking of the output of a checker workflow can be automated, it is important that the checker workflow produce consistent exit codes. We recommend using an exit code of 0 for concordant results and an exit code of note 0 for non-concordant results.

We also recommend producing the following two output files containing the stdout and stderr respectively:
* log.stdout
* log.stderr

#### Note on CLI usage
For existing dockstore commands (tools and workflows), entry refers to the path of a specific tool or workflow. For checker workflows, entry refers to the path of the parent entry. It does not refer to the checker workflow path.

## Adding a checker workflow
Currently checker workflows can only be added to existing original entries. You cannot add one while manually registering a tool as of yet.

### From the UI
To add a checker workflow, find your original entry in either my tools or my workflows. In the info tab, there is an option to add a checker workflow.

![Checker Workflow Add](https://raw.githubusercontent.com/wiki/ga4gh/dockstore/checkerWorkflow/checker-workflow-add.png)

When registering a checker workflow you need the following fields:
* Default checker workflow path (path to main descriptor of the checker workflow)
* Default test parameter file (if null will copy over from original entry)
* Descriptor type (cwl or wdl)

![Checker Workflow Register](https://raw.githubusercontent.com/wiki/ga4gh/dockstore/checkerWorkflow/checker-workflow-register.png)

Once a checker workflow has been added, you can view it by going to the info tab of the original entry. Where there used to be an add button there is now view and delete buttons. View will take you to your checker workflow page, and delete will remove the associated checker workflow (will not delete it from the database).

### From the CLI
Run the command `dockstore checker --help` to see all available checker workflow commands.
For now we are interested in the add command.

An example of this would be

`dockstore checker add --entry quay.io/agduncan94/md5sum --descriptor-type cwl --descriptor-path /checker_workflow_wrapping_tool.cwl --input-parameter-path /md5sum-wrapper-tool.json`

This will add the checker workflow defined by `/checker_workflow_wrapping_tool.cwl` to the entry `quay.io/agduncan94/md5sum`.

Note that all parameters are required, except for the input-parameter-path.
The descriptor type will default to 'cwl' if none is provided.

## Updating a checker workflow

### From the UI
Updating a checker workflow and associated versions can be done the same way as with normal workflows. The only difference is that to get to the correct page in My Workflows you must go through the original tool or workflow, in My Tools and My Workflows respectively.

### From the CLI
Updating a checker workflow can be done the same way as updating a normal workflow, though there are fewer options. The only difference is the command prefix takes the form...

`dockstore checker update...`

You can update the default test parameter path and the default descriptor path. Run `dockstore checker update --help` for more information.

`dockstore checker update --entry quay.io/dockstore-testing/md5sum-checker --default-descriptor-path /checker_workflow_wrapping_tool.cwl`

This will update the default descriptor path for the checker workflow, though in this example this path is already properly set.

Updating versions of a checker workflow is also quite similar to updating versions of a workflow. Again, the difference is in the prefix of the command and what options are available. The command prefix takes the form...

`dockstore checker update_version...`

You can update the descriptor path for the version. Run `dockstore checker update_version --help` for more information.

`dockstore checker update_version --entry quay.io/dockstore-testing/md5sum-checker --version master --descriptor-path /checker_workflow_wrapping_tool.cwl`

## Adding/Removing test input parameter files for a version

### From the UI
Updating the test input parameter files associated with a checker workflow version can be done the same way as with normal workflows. The only difference is that to get to the correct page in My Workflows you must go through the original tool or workflow, in My Tools and My Workflows respectively.

### From the CLI
Like most commands, adding/removing test input parameter files to a checker workflow version can be done in a similar fashion as with normal workflows.

`dockstore checker test_parameter...`

No functionality is lost for this command. Run `dockstore checker update_version --help` for more information.

`dockstore checker test_parameter --entry quay.io/dockstore-testing/md5sum-checker --version master --add /md5sum-wrapper-tool.json`

This will add the test parameter file `/md5sum-wrapper-tool.json` to the master version of the checker workflow (Though it already exists on the workflow so nothing will happen).

## Launching a checker workflow

### From the CLI
Launching a checker workflow from the CLI should feel very familiar if you have launched tools or workflows on the CLI. You launch it the same as any other entry, however you use the checker mode.

Below is an example of launching a checker workflow for out md5sum example.

`dockstore checker launch --entry github.com/dockstore-testing/md5sum-checker --json test.json`

In this example, test.json is a local version of the following file.
https://github.com/dockstore-testing/md5sum-checker/blob/master/md5sum-wrapper-tool.json

We also need a local version of the file we are calculating the md5sum for.
https://github.com/dockstore-testing/md5sum-checker/blob/master/md5sum.input

## Downloading all relevant files for a checker workflow
It can be useful to have all relevant files for a checker workflow locally. This can be done with the download feature.

### From the CLI
The command for this is very simple. Again note that the entry is for the parent entry, and not the checker workflow.

`dockstore checker download --entry quay.io/dockstore-testing/md5sum-checker`

This will download the descriptor and any secondary descriptors, maintaining the correct directory structure.