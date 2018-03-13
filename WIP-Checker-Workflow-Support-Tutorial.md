NOTE: This page is under construction. None of this is guaranteed to be valid until this notice is removed.
# Checker Workflows
Checker workflows are additional workflows you can associate with a tool or workflow. The purpose of them is to ensure that a tool or workflow, given some inputs, produces the expected outputs. Below is a visual overview of how a checker workflow looks.

![Checker Workflow Layout](https://raw.githubusercontent.com/wiki/ga4gh/dockstore/checker-workflow.png)

The tool/workflow that a checker workflow is testing will for the rest of the tutorial be referred to as a original tool/workflow/entry.

For this tutorial we will be registering a checker workflow to test a original workflow that calculates the MD5sum of a file.
https://github.com/dockstore-testing/md5sum-checker

#### Quick overview of structure
WIP

#### Output of checker workflow
To ensure that a the output of a checker workflow can be automated, it is important that the checker workflow produce consistent exit codes. We recommend using an exit code of 0 for concordant results and an exit code of note 0 for non-concordant results.

We also recommend producing the following two output files containing the stdout and stderr respectively:
* log.stdout
* log.stderr

## Adding a checker workflow
Currently checker workflows can only be added to existing original entries. You cannot add one while manually registering a tool as of yet.

### From the UI
To add a checker workflow, find your original entry in either my tools or my workflows. In the info tab, there is an option to add a checker workflow.

Placeholder - Add a checker workflow from the info tab

When registering a checker workflow you need the following fields:
* Default checker workflow path (path to main descriptor of the checker workflow)
* Default test parameter file (if null will copy over from original entry)
* Descriptor type (cwl or wdl)

Placeholder - Register checker workflow

Once a checker workflow has been added, you can view it by going to the info tab of the original entry. Where there used to be an add button there is now view and delete buttons. View will take you to your checker workflow page, and delete will remove the associated checker workflow (will not delete it from the database).

### From the CLI
WIP

## Input Parameter Files
Currently by default if you register a checker workflow, it will use the same test parameter file paths as for the original entry. This is not always the case. Sometimes you might want a checker workflow to have a different input parameter file. If this is the case then when registering a checker workflow you can override the default test parameter path.

If you have already registered a checker workflow, then you can edit it like a normal workflow. This means that you can edit the default test parameter path from the info tab of the checker workflow. You can also individually edit each version of the checker workflow, just like with a normal workflow.
