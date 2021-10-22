This is a general guide for Dockstore Developers to follow to ensure consistent style across the webservice, UI, and CLI. It is a living document, and will be continue being updated as time goes on.

# General

## Descriptor Types
'cwl', 'wdl', and 'nfl' should be avoided as a language type as none them are mentioned in the respective official sites.  'CWL', 'WDL, and 'NFL' are the short names of the descriptor types.  'Common Workflow Language', 'Workflow Description Language', and 'Nextflow' are the long version of the descriptor types.

# Webservice Conventions
A collection of conventions and guides for the [Dockstore webservice](https://github.com/ga4gh/dockstore).

* return 404 errors for private entries that a user does not have access to instead of a 401 (similar to what GitHub does)
* [Checkstyle](https://github.com/ga4gh/dockstore/blob/develop/checkstyle.xml) is used for checking Java style
* [Codestyle](https://github.com/ga4gh/dockstore/blob/develop/codestyle.xml) is used by IntelliJ
# CLI Conventions
A collection of conventions and guides for the [Dockstore CLI](https://github.com/ga4gh/dockstore).
