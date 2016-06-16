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

These aren't required since GitHub and Quay provide these same services. This tutorial will
focus on GitHub and Quay.

## Development Environment Setup

This tutorial assumes you are using a Linux host running Ubuntu 14.04 and have the following installed:

* [Java 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Docker](https://docs.docker.com/engine/installation/)
* [cwltool](https://github.com/ga4gh/dockstore/blob/develop/README.md): this README has information on how to pip install cwltool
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

$> cwltool --version
/usr/local/bin/cwltool 1.0.20160316150250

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
RUN groupadd -r -g 1000 ubuntu && useradd -r -g ubuntu -u 1000 ubuntu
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
```
This switches to the `root` user to perform software installs. It downloads
BAMStats, unzips it, and installs it in the correct location, here it's
`/opt`.

```Dockerfile
COPY bin/bamstats /usr/local/bin/
RUN chmod a+x /usr/local/bin/bamstats
```
This copies the local helper script `bamstats` from the git checkout directory
to `/usr/local/bin`.  This is an important example, it shows how to use `COPY`
to copy files in the git directory structure to inside the Docker image.
After copying to `/usr/local/bin` the script is made runnable by all users.

```Dockerfile
RUN groupadd -r -g 1000 ubuntu && useradd -r -g ubuntu -u 1000 ubuntu
USER ubuntu

# by default /bin/bash is executed
CMD ["/bin/bash"]
```
The user `ubuntu` is created and switchedt to in order to make file ownership easier and the default
command for this Docker image is set to `/bin/bash` which is a typical default.  

# Building Docker Images

Now that you've created the `Dockerfile` the next step is to build the image.
The docker command line is used for this:

    $> docker build -t quay.io/briandoconnor/dockstore-tool-bamstats:1.25-3 .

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
In this case I'm working on release `1.25-3` so this is on a release branch.  However
the most recent release via GitHub is the previous version `1.25-2`.  The
ramifications of this will come up in the Quay section below.

![Release in Github](release.png)

Really, you could use whatever you want for the tag but, practically, you want
this to match what Quay will use so that's what I'm doing here.
The tool should build normally and should exit without errors.  You should see
something like:

    Successfully built 01a7ccf55063

Check that the tool is now in your local Docker image cache:

    $> docker images | grep bamstats  
    quay.io/briandoconnor/dockstore-tool-bamstats   1.25-3  01a7ccf55063   2 minutes ago   538.3 MB

Great! This looks fine!

# Testing the Docker Image Locally

OK, so you've built the image.  Now what?!  

The next step will be to test the tool directly via Docker to ensure that
your `Dockerfile` is valid and correctly installed the tool.  If you were developing
a new tool there might be multiple rounds of `docker build`, followed by tesing with
`docker run` before you get your Dockerfile right.  Here I'm executing
the Docker image, launching it as a container (make sure you launch on a host with
at least 8GB of RAM and dozens of GB of disk space!):

    $> docker run -it -v `pwd`:/home/ubuntu quay.io/briandoconnor/dockstore-tool-bamstats:1.25-3 /bin/bash

You'll be dropped into a bash shell which works just like the Linux environments
you normally work in.  I'll come back to what `-v` is doing in a bit.
The goal now is to exercise the tool and make sure it works
as you expect.  BAMStats is a very simple tool and generates some reports and
statistics for a BAM file.  Let's run it on some test data from the 1000 Genomes
project:

    # this is inside the running Docker container
    $> cd /home/ubuntu
    $> wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase3/data/NA12878/alignment/NA12878.chrom20.ILLUMINA.bwa.CEU.low_coverage.20121211.bam
    $> /usr/local/bin/bamstats 4 NA12878.chrom20.ILLUMINA.bwa.CEU.low_coverage.20121211.bam

What's really going on here?  The `bamstats` command above is a simple script I wrote
to make it easier to call BAMStats.  This is what I used the `COPY` command to move
into the Docker image via the Dockerfile.  Here's the script's contents:

```
#!/bin/bash
set -euf -o pipefail

java -Xmx$1g -jar /opt/BAMStats-1.25/BAMStats-1.25.jar -i $2 -o bamstats_report.html -v html
zip -r bamstats_report.zip bamstats_report.html bamstats_report.html.data
rm -rf bamstats_report.html bamstats_report.html.data
```

You can see it just executes the BAMStats jar, passing in the GB of memory and the BAM
file while collecting the output HTML report as a zip file followed by cleanup.

An important thing to note, notice how the output is written to whatever the current directory is.
This is the correct directory to put your output in since the CWL tool described later assumes
that outputs are all located in the current working directory that it executes your command in.

The `-v` parameter used earlier is mounting the current working directory into
`/home/ubuntu` which was the directory we worked in when running `/usr/local/bin/bamstats`
above. The net effect is when you exit the Docker container you're left with a
`bamstats_report.zip` file in the current directory.  This is a key point,
it shows you how files are retrieved from inside a Docker container.

You can now unzip and examine the `bamstats_report.zip` file on your computer
to see what type of reports are created by this tool. For example, here's a snippet:

![Sample report](report.png)

# CWL Tool Descriptor

At this point we have validated that the Docker image is good and the BAMStats tool
works as expected.  The next step is to describe how to call the BAMStats tool using the
[Common Workflow Language](http://www.commonwl.org/).  This is a human- and machine-readible
format that describes how tools can be called inside a Docker image.

Here's the `Dockstore.cwl` for BAMStats tool:

```
#!/usr/bin/env cwl-runner

class: CommandLineTool
id: "BAMStats"
label: "BAMStats tool"
description: |
    A Docker container for the BAMStats command. See the [BAMStats](http://bamstats.sourceforge.net/) website for more information.
    ```
    Usage:
    # fetch CWL
    $> dockstore cwl --entry quay.io/briandoconnor/dockstore-tool-bamstats:1.25-3 > Dockstore.cwl
    # make a runtime JSON template and edit it (or use the content of sample_configs.json in this git repo)
    $> dockstore convert cwl2json --cwl Dockstore.cwl > Dockstore.json
    # run it locally with the Dockstore CLI
    $> dockstore launch --entry quay.io/briandoconnor/dockstore-tool-bamstats:1.25-3 \
        --json Dockstore.json
    ```

dct:creator:
  "@id": "http://orcid.org/0000-0002-7681-6415"
  foaf:name: Brian O'Connor
  foaf:mbox: "mailto:briandoconnor@gmail.com"

requirements:
  - class: DockerRequirement
    dockerPull: "quay.io/briandoconnor/dockstore-tool-bamstats:1.25-2"
  - { import: node-engine.cwl }

hints:
  - class: ResourceRequirement
    coresMin: 1
    ramMin: 4092
    outdirMin: 512000
    description: "the process requires at least 4G of RAM"

inputs:
  - id: "#mem_gb"
    type: int
    default: 4
    description: "The memory, in GB, for the reporting tool"
    inputBinding:
      position: 1

  - id: "#bam_input"
    type: File
    description: "The BAM file used as input, it must be sorted."
    inputBinding:
      position: 2

outputs:
  - id: "#bamstats_report"
    type: File
    outputBinding:
      glob: bamstats_report.zip
    description: "A zip file that contains the HTML report and various graphics."

baseCommand: ["bash", "/usr/local/bin/bamstats"]
```  

There's a lot going on here.  Let's break it down.  The CWL is actually recognized and parsed by Dockstore (when we register this later). By
default it recognizes `Dockstore.cwl` but you can customize this if you need to.

```
class: CommandLineTool
id: "BAMStats"
label: "BAMStats tool"
description: "A Docker container for the BAMStats command. See the BAMStats website for more information."
```
These items are recommended and the description is actually parsed and displayed in the Dockstore page. Here's an example:

![Entry](entry.png)

In the code above you can see how to have an extended description which is quite useful.

```
dct:creator:
  "@id": "http://orcid.org/0000-0002-7681-6415"
  foaf:name: Brian O'Connor
  foaf:mbox: "mailto:briandoconnor@gmail.com"
```

This section includes the tool author referenced by Dockstore. It's open to your interpretation whether that is the personal
that registers the tool, the person who made the Docker image, or the developer of the original tool.  I'm biased towards the
person that registers the tool since that is likely to be the primary contact when asking questions about how the tool was setup.

```
requirements:
  - class: DockerRequirement
    dockerPull: "quay.io/briandoconnor/dockstore-tool-bamstats:1.25-2"
```

This section links the Docker image used to this CWL.  Notice it's exactly the same as the `-t` you used when building your image.

```
hints:
  - class: ResourceRequirement
    coresMin: 1
    ramMin: 4092
    outdirMin: 512000
    description: "the process requires at least 4G of RAM"
```

This may or may not be honoured by the tool calling this CWL but at least it gives you a place to declare computational requirements.

```
inputs:
  - id: "#mem_gb"
    type: int
    default: 4
    description: "The memory, in GB, for the reporting tool"
    inputBinding:
      position: 1

  - id: "#bam_input"
    type: File
    description: "The BAM file used as input, it must be sorted."
    inputBinding:
      position: 2
```

This is one of the items from the inputs section.  Notice a few things, first, the `#bam_input` matches with `bam_input` in the sample parameterization JSON.
Also, you can control the position of the variable, it can have a type (int or File here), and, for tools that require a prefix (`--prefix`) before a
parameter you can use the `prefix` key:value in the inputBindings section.

```
outputs:
  - id: "#bamstats_report"
    type: File
    outputBinding:
      glob: bamstats_report.zip
    description: "A zip file that contains the HTML report and various graphics."
```
Finally, the outputs section defines the output files.  In this case it says in the current working directory there will
be a file called `bamstats_report.zip`.  When running this tool with CWL tools the file will be copied out of the container to a
location you specify in your parameter JSON file.  We'll walk though an example in the next section.

# Testing Locally

So at this point you've created a Docker-based tool and have described how to call that tool using CWL.  Let's test running the BAMStats
using the CWL tool and descriptor rather than just directly calling it via Docker.



# Releasing on GitHub

Releasing will tag your GitHub repository with a version tag so you always can get back to
this particular release.  I'm going to use the tag `1.25-3` which you can see

# Building on Quay.io

Now that you've perfected the `Dockerfile`, have built the image on your local host,
and have tested running the Docker container and tool packaged inside and have
released this version on GitHub, it's time to
push the image to a place where others can use it.  For this you can use DockerHub but
we prefer [Quay.io](http://quay.io) since it integrates really nicely with Dockstore.

You can manually `docker push` the image you have already built but the most reliable
and transparent thing you can do is link your GitHub repository (and the Dockerfile contained
within) to Quay.io.  This will cause Quay to automatically build the Docker image every
time there is a change.



# Registering on Dockstore

# Sharing the Tool

# Using Other Tools from Dockstore

# General Tips

* sudo and the docker command, make sure you set up Docker so you don't need sudo
* try to use the default user in the container e.g. `ubuntu` when using Ubuntu
* cwd and the Dockstore CLI, it uses it for datastore so if you're processing large files make sure this partition is large. Also cwd where the script runs is here as well.

# Advanced Tips

* Docker image with multiple tools
* repositories with multiple CWL files
* non-standard file paths
* WDL files
* workflows
