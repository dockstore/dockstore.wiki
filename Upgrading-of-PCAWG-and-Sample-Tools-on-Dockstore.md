This guide summarizes observations on upgrading our example tools as listed on Dockstore to CWL 1.0. 

## Draft-3 Compatibility

The tool needs to be validated for draft-3 compatibility before updating to CWL 1.0. This way, we both have a valid checkpoint at draft-3 for backwards compatibility and can cleanly upgrade to CWL 1.0. 

1. Create a branch called `feature/draft-3` to test that the tool is a valid draft-3 tool. A number of our tools are either unmarked with a version (in this case add a line `cwlVersion: draft-3`) or are marked with draft-3 but were written before that version was finalized and thus are really draft-2 tools.   
2. Modify the tool's .travis.yml in order to fix the version of cwltool that we are testing with. If there is no .travis.yml, add one based on [.travis.yml](https://github.com/CancerCollaboratory/dockstore-tool-linux-sort/blob/feature/draft-3/.travis.yml).
3. Test the tool with the test.json (hopefully checked into the repo, if there is none, try the dockstore tool to generate one (`dockstore tool convert cwl2json  --cwl Dockstore.cwl`) and then fill it in with sample data). The command to test with is `cwltool --non-strict Dockstore.cwl test.json` which should also be in your Travis file. Note that this implies that valid test data is either checked into the repo so that it is available to test.json. If there is no test data, you may need to be creative in order to find small test data.
4. After success, check that the tool can be launched with dockstore. Run `dockstore tool launch --entry Dockstore.cwl --local-entry --json test.json`.

Additional tips: 
* draft-2 tools will refer to files such as node-engine or ExpressionEngine, this is not necessary in a proper draft-3 tool. See [this](https://github.com/CancerCollaboratory/dockstore-tool-bwa-mem/commit/0fd8977d2bd8a78d2148d9aa840086ecd51271eb) for an example
* The previous example also demonstrates that secondaryFiles and stdout binding changed
* Some tools are based on the [examples](https://github.com/common-workflow-language/workflows/tree/master/tools). You may be able to find inspiration on bringing tools up to draft-3 in this repo 

This completes validation with draft-3. Commit your work.

## v1.0 Compatibility

Next, we will be updating the tool to the CWL 1.0 standard. 

1. Create a branch called `feature/cwl1` to test the upgrade
2. Give the [CWL upgrader tool](https://github.com/common-workflow-language/cwl-upgrader) a shot
3. Test as above, run the tool with `cwltool` and then `dockstore tool launch`

## Finishing up

1. After a successful build and test on both branches, mark the tool's README.md with the following information. Note the badges that conveniently link to quay.io and you can get versions of python tools with `pip list | grep 'setuptools\|schema\|cwl\|avro'` 

```
This tool has been validated as a CWL draft-3 and v1.0 CommandLineTool. 
  
Versions that we tested with are the following 

avro (1.8.1)
cwl-runner (1.0)
cwl-upgrader (0.1.1)
cwltool (1.0.20160712154127)
schema-salad (1.14.20160708181155)
setuptools (25.1.6)
```

2. After the release of Dockstore 1.0, merge the draft-3 and 1.0 feature branches in that order, and then tag them. 

See this tool for an example [dockstore-tool-bwa-mem](https://github.com/CancerCollaboratory/dockstore-tool-bwa-mem/tree/develop) of all of these steps except for the final merge and tagging. 

## Tools that have been validated with CWL draft-3, CWL 1.0, and Dockstore. 

### SAB Tools

* https://github.com/CancerCollaboratory/dockstore-tool-bwa-mem/tree/develop
* https://github.com/CancerCollaboratory/dockstore-tool-linux-sort
* https://github.com/CancerCollaboratory/dockstore-tool-bedtools-genomecov
* https://github.com/CancerCollaboratory/dockstore-tool-bamstats
* https://github.com/CancerCollaboratory/dockstore-tool-liftover
* https://github.com/CancerCollaboratory/dockstore-tool-bedgraph-bigwig
* https://github.com/CancerCollaboratory/dockstore-tool-bwa-aln
* https://github.com/CancerCollaboratory/dockstore-tool-bwa-samse
* https://github.com/CancerCollaboratory/dockstore-tool-samtools-index
* https://github.com/CancerCollaboratory/dockstore-tool-samtools-view
* https://github.com/CancerCollaboratory/dockstore-tool-samtools-sort
* https://github.com/CancerCollaboratory/dockstore-tool-samtools-rmdup
* https://github.com/CancerCollaboratory/dockstore-tool-rnaseqc 
* https://github.com/CancerCollaboratory/dockstore-tool-kallisto 
* https://github.com/CancerCollaboratory/dockstore-tool-snpeff

### PCAWG (Pan-Cancer) Core Workflows
* https://dockstore.org/containers/quay.io/pancancer/pcawg_delly_workflow

## Remainder (To Test)

### SAB Tools

* Completed first round
* need to resolve issue 364
* On release of Dockstore 1.0, merge and then tag all repos with draft-3 and cwl 1.0 releases

### PCAWG (Pan-Cancer) Core Workflows

* https://dockstore.org/containers/quay.io/pancancer/pcawg-dkfz-workflow
  * difficult to test, requires confidential data from gnos
  * no current .travis.yml
  * CWL file indicates that this is not compatible with Dockstore CLI anyway due to custom needed docker parameters
* https://dockstore.org/containers/quay.io/pancancer/pcawg-sanger-cgp-workflow
  * able to start running https://github.com/ICGC-TCGA-PanCancer/CGP-Somatic-Docker/tree/feature/cwl1 , did not finish with test data
* https://dockstore.org/containers/quay.io/pancancer/pcawg-bwa-mem-workflow
  * also listed as https://dockstore.org/containers/quay.io/collaboratory/seqware-bwa-workflow
  * runs as part of cwl1, but has issue with merged\_output\_bai

```
Seqware-BWA-Workflow$ git status
On branch feature/cwl1
Your branch is up-to-date with 'origin/feature/cwl1'.
...
Seqware-BWA-Workflow$ dockstore tool launch --entry Dockstore.cwl --local-entry --json Dockstore_cwl.json 
Creating directories for run of Dockstore launcher at: ./datastore//launcher-61ecff82-5d33-46f6-a147-79a1e78f5142
Provisioning your input files to your local machine
Downloading: #reads from https://s3.amazonaws.com/oicr.workflow.bundles/released-bundles/synthetic_bam_for_GNOS_upload/hg19.chr22.5x.normal.bam into directory: /home/dyuen/dockstore_tools/Seqware-BWA-Workf
low/./datastore/launcher-61ecff82-5d33-46f6-a147-79a1e78f5142/inputs/94d19553-c0e0-4989-aff7-1d5e85e85208
...
[2016/08/16 14:58:02] | Row #7 , Attempt #1 out of 6 : s50_upload2_14
[2016/08/16 14:58:02] |         Submitting 8192M batch with: s50_upload2_14
[2016/08/16 14:58:02] |         Running command: bash /datastore/oozie-cb45001b-36a0-4009-8e0f-0e45b3896928/generated-scripts/s50_upload2_14-runner.sh
[2016/08/16 14:58:02] |         Workflow step succeeded: s50_upload2_14
[2016/08/16 14:58:02] | Setting workflow-run status to completed for: 50
[--plugin, io.seqware.pipeline.plugins.WorkflowWatcher, --, --workflow-run-accession, 50]
Workflow run 50 is currently completed
...
/datastore/oozie-cb45001b-36a0-4009-8e0f-0e45b3896928/data/merged_output.unmapped.bam hg19.chr22.5x.normal.unmapped.bam
RUNNING...
 mv /datastore/oozie-cb45001b-36a0-4009-8e0f-0e45b3896928/data/merged_output.unmapped.bam /datastore/hg19.chr22.5x.normal.unmapped.bam 

Error while running job: Error collecting output for parameter 'merged_output_bai': glob patterns must not start with '/'
[job Dockstore.cwl] completed permanentFail
Final process status is permanentFail
Workflow error, try again with --debug for more information:
  Process status is ['permanentFail']

stdout : 
java.lang.RuntimeException: problems running command: cwltool --enable-dev --non-strict --enable-net --outdir /home/dyuen/dockstore_tools/Seqware-BWA-Workflow/./datastore/launcher-61ecff82-5d33-46f6-a147-7
9a1e78f5142/outputs/ --tmpdir-prefix /home/dyuen/dockstore_tools/Seqware-BWA-Workflow/./datastore/launcher-61ecff82-5d33-46f6-a147-79a1e78f5142/working/ /home/dyuen/dockstore_tools/Seqware-BWA-Workflow/Doc
kstore.cwl /home/dyuen/dockstore_tools/Seqware-BWA-Workflow/./datastore/launcher-61ecff82-5d33-46f6-a147-79a1e78f5142/workflow_params.json
```


### Third-Party

* https://dockstore.org/containers/quay.io/ljdursi/pcawg-merge-annotate
  * upgraded to CWL1, passed tests locally at https://github.com/denis-yuen/sga-annotate-docker/tree/feature/cwl1
* https://github.com/jeremiahsavage/awscli_docker
  * not sure how to run
* https://dockstore.org/containers/quay.io/mr_c/khmer
  * cannot find cwl files


### Invalid
* https://dockstore.org/containers/quay.io/briandoconnor/dockstore-tool-bamstats (needs to be unpublished)