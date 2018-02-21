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

In both cases, the workflows can then be accessed via the TRS endpoints. For example
```
$ curl -X GET "https://dockstore.org:8443/api/ga4gh/v1/tools/%23workflow%2Fdockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fcwl_checker/versions/develop/plain-CWL/descriptor" -H "accept: application/json"
cwlVersion: v1.0
class: Workflow

dct:creator:
  '@id': http://orcid.org/0000-0002-7681-6415
  foaf:name: Brian O'Connor
  foaf:mbox: mailto:briandoconnor@gmail.com

dct:contributor:
  foaf:name: Denis Yuen
  foaf:mbox: mailto:denis.yuen@oicr.on.ca

requirements:
  - class: SubworkflowFeatureRequirement

inputs:
  input_file: File

outputs:
  workflow_output_file:
    type: File
    outputSource: checker/results_file

steps:
  md5sum:
    run: md5sum/md5sum.cwl
    in:
      input_file: input_file
    out: [output_file]
  checker:
    run: checker/md5sum_checker.cwl
    in: 
      input_file: md5sum/output_file
    out: [results_file]

doc: | 
  This demonstrates how to wrap a "real" workflow with a checker workflow that runs both the tool and a tool that performs verification of results
$ curl -X GET "https://dockstore.org:8443/api/ga4gh/v1/tools/%23workflow%2Fdockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fcwl_checker/versions/develop/plain-CWL/descriptor/checker%2Fmd5sum_checker.cwl" -H "accept: application/json"
#!/usr/bin/env cwl-runner

class: CommandLineTool
id: Md5sumWorkflowChecker
label: A tool that checks the md5sum workflow
cwlVersion: v1.0

doc: |
  [![Docker Repository on Quay.io](https://quay.io/repository/briandoconnor/dockstore-tool-md5sum/status "Docker Repository on Quay.io")](https://quay.io/repository/briandoconnor/dockstore-tool-md5sum)
  [![Build Status](https://travis-ci.org/briandoconnor/dockstore-tool-md5sum.svg)](https://travis-ci.org/briandoconnor/dockstore-tool-md5sum)
  A very, very simple Docker container that checks the output of the https://github.com/briandoconnor/dockstore-workflow-md5sum workflow. This was used in the GA4GH/DREAM Infrastructure Challenge Phase 2.  See the [README](https://github.com/briandoconnor/dockstore-workflow-md5sum-tester/blob/master/README.md) for more information.


requirements:
- class: DockerRequirement
  dockerPull: quay.io/briandoconnor/dockstore-workflow-md5sum-tester:1.0.0
- class: InlineJavascriptRequirement

hints:
- class: ResourceRequirement
  # The command really requires very little resources.
  coresMin: 1
  ramMin: 1024
  outdirMin: 512000

inputs:
  input_file:
    type: File
    inputBinding:
      position: 1
      prefix: --input-file
    doc: The file that contains an md5sum.


outputs:
  results_file:
    type: File
    outputBinding:
      glob: results.json
    doc: A json file that contains the result of the test.

  log_file:
    type: File
    outputBinding:
      glob: log.txt
    doc: A text log file that contains more details.

baseCommand: [/bin/check_md5sum]
$ curl -X GET "https://dockstore.org:8443/api/ga4gh/v1/tools/%23workflow%2Fdockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fwdl_checker/versions/develop/plain-WDL/descriptor" -H "accept: application/json"
import "md5sum/md5sum.wdl" as f1
import "checker/md5sum_checker.wdl" as f2

workflow ga4ghChecker {
 File inputFile
 call f1.md5 { 
   input: inputFile=inputFile
 }
 call f2.checkmd5 { 
   input: inputFile=md5.value
 }
}
$ curl -X GET "https://dockstore.org:8443/api/ga4gh/v1/tools/%23workflow%2Fdockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fwdl_checker/versions/develop/plain-WDL/descriptor/md5sum%2Fmd5sum.wdl" -H "accept: application/json"
task md5 {
  File inputFile

  command {
    /bin/my_md5sum ${inputFile}
  }

 output {
    File value = "md5sum.txt"
 }

 runtime {
   docker: "quay.io/briandoconnor/dockstore-tool-md5sum:1.0.4"
   cpu: 1
   memory: "512 MB"
   disks: "local-disk 10 HDD"
 }
}

workflow ga4ghMd5 {
 File inputFile
 call md5 { input: inputFile=inputFile }
}
$ curl -X GET "https://dockstore.org:8443/api/ga4gh/v1/tools/%23workflow%2Fdockstore-testing%2Fdockstore-workflow-md5sum-unified%2Fwdl_checker/versions/develop/plain-WDL/descriptor/checker%2Fmd5sum_checker.wdl" -H "accept: application/json"
task checkmd5 {
  File inputFile

  command {
    /bin/check_md5sum --input-file ${inputFile}
  }

 output {
    File value = "results.json"
 }

 runtime {
   docker: "quay.io/briandoconnor/dockstore-workflow-md5sum-tester:1.0.0"
   cpu: 1
   memory: "512 MB"
   disks: "local-disk 10 HDD"
 }
}

workflow ga4ghCheckMd5 {
 File inputFile
 call checkmd5 { input: inputFile=inputFile }
}
```
Note that these are v1 endpoints which will shortly be replaced with similar v2 endpoints. v2 will also provide and endpoint for listing the additional descriptors reachable via imports. Experiment with these commands and more at https://dockstore.org:8443/static/swagger-ui/index.html