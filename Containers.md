# Quick Start

#### Assumptions

* You are sitting on a machine with a container engine installed (usually Docker or Podman)
* You have a local clone of Trilinos located at ${HOME}/Trilinos

#### Repo Containing Dockerfiles

https://github.com/trilinos/containers

Our various containers are built from `Dockerfile`s located in this repository.
The resulting images continue to reside at registry-ex.sandia.gov.

#### Commands

```plaintext
# Pull image from registry
docker pull registry-ex.sandia.gov/trilinos-project/trilinos-containers/production/ubi8-gcc-10.3.0-openmpi-4.1.6:latest

# Start a container from the image, with your code project mounted
docker run --rm -it --mount type=bind,src=${HOME}/Trilinos,dst=/root/Trilinos registry-ex.sandia.gov/trilinos-project/trilinos-containers/ubi8-gcc-10.3.0-openmpi-4.1.6:latest

# Build and test Trilinos however you'd like.  The environment is already active with all dependencies.

# Below are instructions if you wish to use GenConfig

cd ~
Trilinos/packages/framework/get_dependencies.sh
mkdir build
cd build
source ../Trilinos/packages/framework/GenConfig/gen-config.sh --force rhel8_gcc-openmpi_debug_shared_no-kokkos-arch_no-asan_complex_no-fpic_mpi_no-pt_no-rdc_no-uvm_deprecated-on_all /root/Trilinos
ninja
ctest
```

> For more information about developing with persistent data in containers, [read here](./Development-within-Containers).
# Getting Started
[Docker Getting Started guide](https://docs.docker.com/get-started/)

tldr it helps to think of a Docker _image_ as a program on your disk e.g., `/bin/ls`.
Following that analogy, you can think of a Docker _container_ as a running process e.g., when you type `ls ~`.

Building an image is typically done by passing a `Dockerfile` to Docker as illustrated [here](https://docs.docker.com/get-started/02_our_app/#build-the-apps-image).
The Dockerfile is text file containing commands that Docker understands.
See the example shown below:

```
FROM debian:buster

RUN apt-get update
RUN apt-get -y install build-essential
```

The `FROM` command indicates a base image to use, in this case `debian:buster`.
Next we use a series of `RUN` commands to run commands as if we were at the terminal.
In this case we run `apt-get update` to update our packages in Debian.
Finally we install the `build-essential` package which includes `make`, `gcc`, etc.

We can run `docker build .` from the directory containing the Dockerfile.
This will create an image based on the contents of our Dockerfile and output the hash of the resulting image.
We can view the various images with the `docker images` command:

```
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
<none>       <none>    8c470891703a   10 minutes ago   354MB
```

Now we can run that image and poke around in a `bash` shell.
To do this we need to pass certain flags to the `run` command: `i` for interactive and `t` to allocate a tty.
Putting it all together, we get: `docker run -it 8c470891703a`.
```
root@06292e5e2a27:/#
```
Wow, we're the root user in our new host.
Let's check the version of `g++`:
```
root@06292e5e2a27:/# g++ --version
g++ (Debian 8.3.0-6) 8.3.0
Copyright (C) 2018 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

root@06292e5e2a27:/# exit
```

Please see the link at the top of this section for more information.
