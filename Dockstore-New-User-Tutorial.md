# Overview

This guide will walk you through a real example of adding a tool to the Dockstore and using it.
I will also point our tips and tricks along the way to help you avoid common issues that
make tools more difficult to use and less portable.
A future tutorial will show you how to register a workflow (in CWL or WDL).

# Prerequisites

You need both accounts to online services along with some software installed on your
development host.

## Gathering Accounts

The first step is to establish accounts with key services, if you haven't already:

* [GitHub](https://github.com)
* [Quay](https://quay.io)
* [Dockstore](https://dockstore.org): uses your Github account

You may alternatively (or additionally) sign up for accounts at the following:

* [Bitbucket](https://bitbucket.org/)
* [Dockerhub](https://hub.docker.com/)

These aren't required since GitHub and Quay provide these same services.

## Development Environment Setup

This tutorial assumes you are using a Linux host running Ubuntu 14.04 and have the following installed:

* [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Docker](https://docs.docker.com/engine/installation/)
* [Dockstore CLI](https://dockstore.org): you will be prompted to download this when you register  

To check to see if things are configured correctly open a terminal and execute
the following.  You should see very similar output.  If there are errors
make sure you follow the setup instructions carefully:

```
$> java -version
java version "1.8.0_91"
Java(TM) SE Runtime Environment (build 1.8.0_91-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)

$> docker --version
Docker version 1.11.1, build 5604cbe

$> dockstore --version
Dockstore version 0.4-beta.1
You are running the latest stable version...
...
```

In addition to the tools mentioned above you will probably want a editor capable
syntax highlighting Dockerfiles such as [Atom](http://atom.io).

# Development Overview

[Dockstore](https://dockstore.org) is a registry which means we don't actually
store your source files, build your Docker images, or host them for the community.
We are purely a place where you can register, and describe how to call, your Docker-based
tools.  For this reason we depend on GitHub (or Bitbucket) and Quay (or DockerHub)
to provide these services.

![Dockstore overview](dockstore_overview.png)

# Adding to Source Control

The first step is to establish the Git source repository you will work out of.
This will contain your `Dockerfile` which describes how to build your Docker images
that has all your tools, reference files, configs, etc installed in it.  Next
the source repository will contain a `Dockstore.cwl` (or `Dockstore.wdl`) that
describes the tool installed inside the Docker image and how to execute it.

For this tutorial I'm going to use my own personal git repository located at:

    https://github.com/briandoconnor/dockstore-tool-bamstats

This will be used to create a Docker-based version of the [bamstats](http://bamstats.sourceforge.net/) command,
a simple tool that provides statistics on [BAM](https://samtools.github.io/hts-specs/SAMv1.pdf) files.

The process of creating a git repository on github is beyond the scope of this
tutorial but details directions can be found on [GitHub's help page](https://help.github.com/).

You can follow along on this tutorial by "forking" my repository above into your own
GitHub account.  Or you can create your own git repository for another tool that you want
to share on Dockstore.

# Creating a Dockerfile

With a repository established in GitHub, the next step is to create the Docker image
with BAMStats correctly installed.  You need to create a `Dockerfile`, this contains
the instructions necessary for creating a Docker image that contains all the
dependencies of BAMStats along with the executable itself.

Here's my sample [Dockerfile](https://github.com/briandoconnor/dockstore-tool-bamstats/blob/develop/Dockerfile):

```Dockerfile
#############################################################
# Dockerfile to build a sample tool container for BAMStats
#############################################################

# Set the base image to Ubuntu
FROM ubuntu:14.04

# File Author / Maintainer
MAINTAINER Brian OConnor <briandoconnor@gmail.com>

# Setup packages
USER root
RUN apt-get -m update && apt-get install -y wget unzip openjdk-7-jre zip

# get the tool and install it in /usr/local/bin
RUN wget -q http://downloads.sourceforge.net/project/bamstats/BAMStats-1.25.zip
RUN unzip BAMStats-1.25.zip && \
    rm BAMStats-1.25.zip && \
    mv BAMStats-1.25 /opt/
COPY bin/bamstats /usr/local/bin/
RUN chmod a+x /usr/local/bin/bamstats

# switch back to the ubuntu user so this tool (and the files written) are not owned by root
USER ubuntu

# by default /bin/bash is executed
CMD ["/bin/bash"]
```

This Dockerfile has a lot going on in it.  There are good tutorials online
about the details of Dockerfile and its syntax.  An excellent resource is the
Docker website itself, including the [Best practices for writing Dockerfiles](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)
webpage.  I'll highlight some sections below:

```Dockerfile
FROM ubuntu:14.04
```

This uses the ubuntu 14.04 base distribution.

```Dockerfile
MAINTAINER Brian OConnor <briandoconnor@gmail.com>
```
You should include your name and contact information.

```Dockerfile
USER root
RUN apt-get -m update && apt-get install -y wget unzip openjdk-7-jre zip
RUN wget -q http://downloads.sourceforge.net/project/bamstats/BAMStats-1.25.zip
RUN unzip BAMStats-1.25.zip && \
    rm BAMStats-1.25.zip && \
    mv BAMStats-1.25 /opt/
COPY bin/bamstats /usr/local/bin/
RUN chmod a+x /usr/local/bin/bamstats
```
This switches to the `root` user to perform software installs. It downloads
BAMStats, unzips it, and installs it in the correct location, here it's
`/usr/local/bin`.  Finally, this is made runnable by all users.

```Dockerfile
USER ubuntu

# by default /bin/bash is executed
CMD ["/bin/bash"]
```
The user is switched back to ubuntu to make file ownership easier and the default
command for this Docker image is set to `/bin/bash` which is a typical default.  

# Building Docker Images

Now that you've created the `Dockerfile` the next step is to build the image.
The docker command line is used for this:

    docker build -t quay.io/briandoconnor/dockstore-tool-bamstats:1.25-3 .

The `.` is the path to the location of the Dockerfile, which is in the same directory here.
The `-t` parameter is the "tag" that this Docker image will be called locally
when it's cached on your host.  A few things to point out, the `quay.io` part
of the tag typically denotes that this was built on Quay.io (which we will see in
the next section).  I'm manually specifying this tag so it will match the quay.io
built version.  This allows me to build and test locally then, eventually,
switch over to the quay.io-built version.  The next part of the tag,
`briandoconnor/dockstore-tool-bamstats`, denotes the name of the tool which
is derived from the organization and repository name on GitHub.  Finally `1.25-3`
denotes a version string, typically you want to sync that with releases on GitHub.

![Release in Github](release.png)

Really, you could use whatever you want for the tag but, practically, you want
this to match what Quay will use so that's what I'm doing here.
The tool should build normally and should exit without errors.  Check that
the tool is now in your local Docker image cache:

    docker images | grep bamstats  

## Locally

## Quay.io

# Testing the Docker Image

# Tool Descriptor

# Testing Locally

# Registering on Dockstore

# Sharing the Tool

# Using Other Tools from Dockstore

# General Tips

* sudo and the docker command, make sure you set up Docker so you don't need sudo
* try to use the default user in the container e.g. `ubuntu` when using Ubuntu

# Advanced Tips

* Docker image with multiple tools
* repositories with multiple CWL files
* non-standard file paths
* WDL files
* workflows
