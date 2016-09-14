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
  * just worked
* https://dockstore.org/containers/quay.io/pancancer/pcawg-bwa-mem-workflow
  * also listed as https://dockstore.org/containers/quay.io/collaboratory/seqware-bwa-workflow
  * runs as part of cwl1, but has issue with merged\_output\_bai
  * now fixed with https://github.com/ICGC-TCGA-PanCancer/Seqware-BWA-Workflow/commit/92c79b204ca4c46a723196c7118155e00874936c 
* https://dockstore.org/containers/quay.io/pancancer/pcawg-sanger-cgp-workflow
  * Completed execution with one provided test case (test1.json+test2.json and cwl 1.0).


## Remainder (To Test)

### SAB Tools

* Completed first round
* need to resolve issue 364
* On release of Dockstore 1.0, merge and then tag all repos with draft-3 and cwl 1.0 releases

### Third-Party

* https://dockstore.org/containers/quay.io/ljdursi/pcawg-merge-annotate
  * upgraded to CWL1, passed tests locally at https://github.com/denis-yuen/sga-annotate-docker/tree/feature/cwl1
  * just need to give a pull request when we're ready
* https://github.com/jeremiahsavage/awscli_docker
  * not sure how to run
* https://dockstore.org/containers/quay.io/mr_c/khmer
  * cannot find cwl files

### Invalid
* https://dockstore.org/containers/quay.io/briandoconnor/dockstore-tool-bamstats (needs to be unpublished)

## Procedure to prepare tools for final launch with Dockstore 1.0


1. Pre-emptively modify docker pull instruction in cwl file to match version number that you wish to release with (for example, if the last valid release was 2.0.0 you may wish to use 2.0.0_cwl1.0 to indicate that this is the same release but validated for CWL 1.0). 
2. If the Dockstore.cwl contains obsolete "launch-with" information, remove it and rely on generated Dockstore UI. Some of these will also have out-of-date Dockstore commands
3. Create a github release (not a tag) and describe in the release notes and significant changes since the last version 
4. Wait for quay.io to build and complete. Afterwards refresh and publish on Dockstore
6. Pin the new version as the default version for the tool 
7. Run the tool using the instructions from the "Launch With" functionality and content from the test.json in the tool repo 
8. On success, document the tool below and update the README.md that the tool was tested with Dockstore 1.0
9. If you see a branch for draft-3, go ahead and do the same for that branch. 
10. Pull request and merge the branches into develop (or master, if only master exists) 

## Tools that have been released on Dockstore 1.0

### SAB Tools
* https://github.com/CancerCollaboratory/dockstore-tool-linux-sort
* https://github.com/CancerCollaboratory/dockstore-tool-samtools-index

* https://github.com/CancerCollaboratory/dockstore-tool-bwa-mem/tree/develop
* https://github.com/CancerCollaboratory/dockstore-tool-bedtools-genomecov
* https://github.com/CancerCollaboratory/dockstore-tool-bamstats
* https://github.com/CancerCollaboratory/dockstore-tool-liftover

### PCAWG (Pan-Cancer) Core Workflows

* https://dockstore.org/containers/quay.io/pancancer/pcawg-dkfz-workflow
  * difficult to test, requires confidential data from gnos
  * victory! (note that test data does not work, this requires real data)