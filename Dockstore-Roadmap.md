## Current

### 2023

In the past year, we ended up wrapping up our initial phase of working to improve our security and compliance, both deployment and process. The majority of the UI/UX redesign has been finished except for a new user dashboard and multi-cloud launch ended up being used by the Galaxy community. 

In the upcoming year, we plan on focusing on several themes. 

#### Measures of workflow quality 

We're continuing to work on describing and recording measures of quality for workflows, both in terms of their runtime characteristics, but also providing better transparency on the software engineering practices that have gone into particular workflows. We would like to provide better transparency to our users on performance and validity of workflows. 

#### Notebook Integration

We will be working on several flavors of notebooks as we attempt to bring a Dockstore-flavour to the world of sharing reproducible and portable notebooks in the sciences. 

#### Improving Search

Building on measures of workflow quality, but not completely described by it we also want to give options to curate and/or filter workflows based on measures of quality. This would improve user ability to find relevant or helpful workflows while providing users with more knobs and dials to improve the ability to find workflows both as a user and as a workflow developer. 

If you are interested in these topics or have additional suggestions, please go to our [issue tracker](https://github.com/dockstore/dockstore/issues) and vote for existing issues or create new ones. Thanks! 


## Historical

### 2021

#### Security and compliance

Our team is hard at work on ensuring that workflows are not tampered with after making it into Dockstore. New processes and infrastructure are being created to both document and enforce current practices and improve them while aiming for compliance with regulatory standards. 

#### UI/UX redesign

The Dockstore site has grown organically over the last few years as new features have been added. In phases, the site will be redesigned and made more consistent, visually appealing, and easier to use.

#### ORCID workflow export and multiple authors

As a follow-up on end-users being able to export workflows to Zenodo for citation and posterity, we are planning on making it possible to export workflows to users' ORCID profiles for a more complete story around software citation. Additionally, we are exploring how to represent and track multiple authors and roles for workflows. 

#### Multi-cloud launch with

As the number of launch with partners in Dockstore increases, we find that some partners have multiple locations for their cloud platforms. We are working on making this easy and intuitive. 

#### Measures of workflow quality 

To round out what we are working on, we're also interested in describing and recording measures of quality for workflows, both in terms of their runtime characteristics, but also providing better transparency on the software engineering practices that have gone into particular workflows. 

If you are interested in these topics or have additional suggestions, please go to our [issue tracker](https://github.com/dockstore/dockstore/issues) and vote for existing issues or create new ones. Thanks! 

### 2020

#### TRS V2 implementation and Docker checksum harvesting

As part of our commitment to implementing the final version of the GA4GH TRS standard, Dockstore will be gathering more information on the descriptors and Docker images used by workflows registered. This is a stepping stone on the route to ensuring that workflows run from Dockstore are more repeatable/reproducible. 

#### Additional workflows and plugin architecture

We will be refactoring parts of the Dockstore codebase to make it easier to add new workflow languages to Dockstore and accept code contributions improving our support for them. Our work in this area will first focus on implementing Galaxy workflow support as a plugin for Dockstore. 

#### Expanded GitHub Apps support

Implemented first for our prototype services support, we will be expanding GitHub Apps support for workflows and then tools. This will mean that Dockstore should more efficiently get up-to-date content from GitHub directly as workflows are checked in as opposed to when users login to Dockstore and manually refresh their content. 

#### Lifecycle improvements

As the amount of content on Dockstore increases, we find that users have more questions about how to organize older content. We plan on introducing two new states, archival and deletion to better allow workflow authors to manage their data but also to give a visual indication to users what state older content is in. 

#### Behind-the-scenes process improvements

The details might not be too exciting for workflow developers, but we have a number of changes going on in our infrastructure with the upshot being that we hope to move to a more frequent and automated release process for new versions of Dockstore while also making the site more robust. 

### 2019

#### Organizations
As the amount of content on Dockstore increases, users increasingly want ways to share curated lists of content whether that consists of workflows that they or their organization created, specific collections of workflows created by grants or working groups, or thematic groups of vetted workflows. For this feature, users will be able to apply to create and display organizations which can contain playlists/collections of workflows that they can describe in the ways that they wish.    

#### Services 
One category of Docker image that is not well captured currently by Dockstore would be the service. This would be permanent services that can run beside multiple workflows or may, potentially, not be integrated with workflows at all. This feature would allow users register these services with the use of a Docker compose file. 

This will also be a test bed for an improved, automatic, and more intuitive registration process that can eventually be re-used for older tools and workflows.

#### Integration with popular developer tools and cloud services
As the CWL, WDL, and Nextflow communities evolve, we anticipate the creation of innovative tools for developers like the Rabix composer, helpful visualizations, and the continuing evolution of robust cloud platforms like FireCloud and Arvados. We seek to collaborate with those communities to make it easier for these tools and services to integrate with, work with, pull, and launch content from Dockstore. For example, we look forward to working with the FireCloud team in order to create a more robust integration between the two services.

#### WES CLI Proof of Concept
Last, but not least, as the GA4GH community moves forward, the Dockstore CLI should continue being a useful toolbox. One useful feature would be to simply launch workflows not just locally but in a variety of cloud platforms by taking advantage of the GA4GH WES standard to launch workflows in compatible environments. 


### 2018

#### New Homepage
The home page will be redesigned to better handle the needs of both new users that have just reached Dockstore and users that have logged into Dockstore before. New Featured Tool and Featured Organization pages will highlight groups of tools that can act as models for the community while new features will be provided to allow members of organizations to describe their organizations and the tools/workflows therein. 

New landing pages will be created to facilitate the sharing of new specific tool versions while a the beginnings of a report card feature (created asynchronously or triggerable on demand) will be provided gently encouraging users to add content such as file formats or authorship to their tools.

#### Launch With expansion
Dockstore is looking at making it easier to launch-with more platforms. In particular, we’re looking at supporting a variety of platforms by supporting the Workflow Execution Service API (via the GA4GH Cloud Workstream) which abstracts the process of submitting workflows. In particular, this may be a way of submitting jobs to Consonance at UCSC, JTracker on Cancer Collaboratory, and Funnel in a generic fashion.


#### More content
Dockstore is looking at ways to collaborate in order to encourage the creation of more content. In particular, at the creation of curation tools to make it easier for privileged users to modify content, forkable content/CLI tooling to encourage using existing tools and workflows as templates, and potential partnerships for the bulk import of content. 

#### More content types
In the latter half of 2018 we want to look at supporting Jupyter and possibly other notebook formats in Dockstore.  In addition, we will explore how we might leverage services that allow users to run notebooks online.  Finally there have been requests for supporting Galaxy tools, Conda-based tools, and possibly other entities.  I think for 2018 we need to at least explore the technical challenges with doing this.


#### Other Priorities

We also want to have a second Dockstore or a TRS deployment to demonstrate interoperability with other sites over TRS.
Collaboration with the establishment of a Workflow CI is a high priority supported by a checker tool registration process in TRS+Dockstore. Private repo and group improvements allowing for support of the development process as opposed to publishing after a tool is created. Integration with academic publishers is also on our radar. 

### Mid-2016 -- Mid-2017:

* Validate PCAWG and third party tools with Dockstore CLI and CWL draft-3 + v1.0
    * https://github.com/ga4gh/dockstore/issues/357
    * https://github.com/ga4gh/dockstore/issues/355
    * https://github.com/ga4gh/dockstore/issues/354
* expand content
    * look at auto-population for content from a variety of sources
* Cross-site indexing (Shizhou’s project, I think there will be work to do on this)
* Easy launch-with (display a set of commands to naively launch tool on local desktop)
    * https://github.com/ga4gh/dockstore/issues/345
* Testing JSON integrated into Dockstore UI 
    * Show example test JSON that a tool has been validated to run successfully with
    * This could imply a second independent service that queries the GA4GH API for un-tested tools with test JSONs, tests them, and then sets them to “tested.” Will need to think about security with this kind of model, but could be valuable
    * https://github.com/ga4gh/dockstore/issues/73
* Signed docker support (using off-the-shelf docker tech)
    * Could hook into/expand “validated” property in existing GA4GH API
    * Is this the same as an author “validating” a tool (e.g. a credible bioinformatician going into our interface and “signing-off” on a particular tool+tag?)? Food for thought
    * https://github.com/ga4gh/dockstore/issues/26

* Dockstore CLI
    * Plugin interface for upload/download 
        * Synapse support 
        * metadata summary file support
        * GDC support 
        * Third-parties could even program a wide variety of plugins for in-house systems like 
            * Hadoop HDFS
            * Fuse
            * Quirky systems like OICR’s Isilon system which in theory is a simple file copy, but in practice would need something more robust 
        * Additional benefit, the commons-vfs2 library we are using is fairly old and is not maintained very well. For example, they’ve left this vulnerability undressed for about five years https://www.versioneye.com/java/commons-httpclient:commons-httpclient/3.1  
    * Switch to “bunny” Java-based CWL tool from Seven Bridges
* Launch with…
    * Seven Bridges
    * DNAStack
    * Consonance (AWS, OpenStack)
    * Maybe Galaxy?
* Backend-hosting 
    * Dockstore itself could be hosted in three Docker containers (at least DB, webservice, and front-end) both to allow developers to easily spin up environments for testing but also to facilitate a more controlled release to staging/production
* User requests from GitHub
    * GitLab (source control)  support
    * Private repo support
* read/write GA4GH API support 
* reference implementation (conformance testing)
* simple registration wizard for tools on the Dockstore web site
    * potential write API implementation
    * we would probably automatically take care of setting up git/quay repos on the backend in a common account rather than a user acccount
    * we could look at providing a UI in addition to or in place of an field for CWL/WDL
* other supported services beyond Github/Quay
  * singularity / singularity hub support?
* star repos 
* testing framework for tools on Dockstore via Jenkins
* organization-based display of tools/workflows on Dockstore
    * longer term, full facet search

### Mid-2017 -- Mid-2018

We have not yet ordered or prioritized these:

Notes on one year plan for Dockstore

* providing description templates in the workflow/tool on-boarding UI (overridden if provided in CWL) that encourage good descriptions i.e. version of tool, original author, packager, etc
* commercial integrations:
    * Seven Bridges: 1) Rabix Compose UI, 2) execute partner
    * DNAnexus
    * DNAstack
    * Galaxy maybe via John C. and CWL support
    * Docker Inc, Airflow, other systems
* other types of workflows? Toil, Nextflow, etc
* cloud integrations
    * TES/WES... integrate support with Dockstore CLI
    * AWS Batch or Azure Batch or Google Pipeline alternatively/in addition
* other projects
    * biocontainers
    * bio.tools
    * Bioshadock
    * Biothings?
    * Agora with FireCloud, funded to support TRS
    * cwl example workflows and tools
* feedback for cwltool and spec for CWL... compliance with Rabix etc.
* cross site indexing of Dockstore content
    * reach out to Singularity
    * Galaxy Toolshed
* installable Dockstore... both public/private, see Docker compose from Denis
    * docker backends
    * signed images
* easier to use Dockstore
    * GUI for "simple registration"
    * registration... search repos... maybe something like a travis.yml
    * searching for Dockstore
    * file formats... the report card idea
    * better support for "overriding" things like email
    * maybe a "wizard" for registering new tools... hand holding for making docker etc.
    * providing a script to authors of tools/workflows that can be run and periodically freshens their Dockstore registered tools/workflows (pulling in the latest releases).  See if this can somehow be triggered automatically upon release in Github/Bitbucket/Gitlab.
* automation of better testing
    * automation of testing our user guides
    * "TravisCI" for Dockstore?  Have to use something like with a curate
* curation 
    * approving things for testing
    * cleaning out dead stuff, improving existing content, working with the community to onboard important workflows
    * "feature" workflows and tools that are important
* users: 1) workflows/tool makers, 2) users or tools/workflows, 3) curators
* Consonance... look at shifting development to Funnel
* what are the draws for Dockstore that we should focus on?
    * author side
        * testing, stats of usage, publication citations, tool is usable in more platforms, findable by more people (make Google integration better), help and docs for best practices with CWL/WDL, making it super simple for Toil, Nextflow publish to dockstore, possibly having an author tool for verifying output
    * user side
        * linking from publications to tools, ability to run in a lot of places and scale out, finding things in Dockstore easily, known good test data and previous pass runs (CI), possibly having an author tool for verifying output.
    * publishers... working with them to suggest use of Dockstore?



