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

# Creating a Dockerfile

# Building Docker Images

## Locally

## Quay.io

# Tool Descriptor

# Testing Locally

# Registering on Dockstore

# Using Other Tools from Dockstore

# Advanced Tips

* Docker image with multiple tools
* repositories with multiple CWL files
* non-standard file paths
* WDL files
* workflows
