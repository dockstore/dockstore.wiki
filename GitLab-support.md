
## Purpose of this document
This document is to be used to determine if it is possible to use GitLab as an alternative to Github and Bitbucket for git source hosting, as well as an alternative to Quay and Dockerhub for Docker image hosting.

## How popular is GitLab?
From the [wiki page](https://en.wikipedia.org/wiki/GitLab) it seems that GitLab has become popular. It is used by over 100,000 organizations, including big names like CERN, NASA and Alibaba.

I can't find any info on the number of active users, but will update here if I do.

## How extensive is the API for GitLab?
The API can be found here.
### As a Git repository
We need to be able to find all a users git repos, grab files from a git repo, and determine all tags/branches of a git repo (possibly more).
Find all of a user's git repos:  
- GET /projects/owned

Grab a specific file from a repo: 
- GET /projects/:id/repository/blobs/:sha

Determine all tags:  

- GET /projects/:id/repository/tags  
- GET /projects/:id/repository/branches

### As a Docker registry

## Does it support third party OAuth and scoped access (Read-only)
GitLab does support [OAUTH](https://docs.gitlab.com/ce/api/oauth2.html), which only has one level of scope (API). This means that if you grant an application access then it will be able to...
It seems fairly easy to set up (redirect URL).


## How easy is it to work with their API