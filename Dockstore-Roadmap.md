Here's a tentative roadmap for mid 2016-mid 2017:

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
* star repos 
* testing framework for tools on Dockstore via Jenkins
* organization-based display of tools/workflows on Dockstore
    * longer term, full facet search