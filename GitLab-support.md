
## Purpose of this document
This document is to be used to determine if GitLab can be used as an alternative to:
* Bitbucket and Github (Source code repo)
* Quay.io and DockerHub (Docker Registry)

## How popular is GitLab?
From the [wiki page](https://en.wikipedia.org/wiki/GitLab) it seems that GitLab has become popular. It is used by over 100,000 organizations, including big names like CERN, NASA and Alibaba.

There are around 200,000 public projects.

## How extensive is the API for GitLab?
The API can be found [here](https://docs.gitlab.com/ce/api/).
### As a Git repository
We need to be able to 
* find all repositories for a user
    * GET /projects/owned
* grab a specific file from a repository
    * GET /projects/:id/repository/blobs/:sha
* determine tags and branches for a given repository
    * GET /projects/:id/repository/tags  
    * GET /projects/:id/repository/branches

### As a Docker registry
We need to be able to determine all entries for a user, source code repo for a given docker entry, and grab all build information. 

Unfortunately builds are a lot more confusing in GitLab. (Will update after more research)

## Does it support third party OAuth and scoped access (Read-only)
GitLab does support [OAUTH](https://docs.gitlab.com/ce/api/oauth2.html), which only has one level of scope (API). This means that if you grant an application access then it will be able to...
It seems fairly easy to set up (redirect URL).


## How easy is it to work with their API
Easy to work with, similar to Bitbucket.

## Conclusion
It seems that it would be fairly easy (and useful) to add GitLab as an alternate source code repo. Unfortunately it seems to be a lot harder to use it as an alternate Docker registry. I recommend that we implement it at least as a source code repo.