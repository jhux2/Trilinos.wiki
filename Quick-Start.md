# Quick Start

#### Assumptions

* You are sitting on a machine with a container engine installed
* You have a local clone of Trilinos located at ${HOME}/Trilinos
* You have run `cd ${HOME}/Trilinos/package/framework && ./get_dependencies.sh`
  * This step is only necessary if you will be using GenConfig

#### Commands

```plaintext
# Pull image from registry
docker pull registry-ex.sandia.gov/trilinos-project/trilinos-containers/dev_ubi8_intel2023_intelmpi2021:latest

# Start a container from the image, with your code project mounted
docker run --rm -it --mount type=bind,src=${HOME}/Trilinos,dst=/root/Trilinos dev_ubi8_intel2023_intelmpi2021:latest

# Build and test Trilinos however you'd like.  Below are instructions if you wish to use GenConfig
cd ~
mkdir build
cd build
source ../Trilinos/packages/framework/GenConfig/gen_config.sh --force rhel8_oneapi-intelmpi_release-debug_shared_no-kokkos-arch_no-asan_no-complex_fpic_mpi_no-pt_no-rdc_no-uvm_deprecated-on_all  /root/Trilinos
ninja
ctest
```