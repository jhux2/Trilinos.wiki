## AutoTester1 (Legacy) vs. AutoTester2 (GitHub Actions)
If the failure you are seeing shows up in the "checks" section of your Pull Request under AT2 (e.g. check name is `AT2/gcc10-openmpi4`), you are on the correct page.

If the failure shows up in a comment on the Pull Request, you will need to see [this page](https://github.com/trilinos/Trilinos/wiki/Reproducing-Pull-Request-Testing-Errors-%E2%80%90%E2%80%90-AutoTester1-(Legacy)) instead, as that build runs through the legacy testing system (AutoTester1).

<br>

### Gathering information
Information about the job runs is located in the artifacts for a given action:

![Screenshot 2025-03-27 at 3 34 40 PM](https://github.com/user-attachments/assets/175ab58f-994a-4339-8558-8b0b7a07299a)

<br>

![Screenshot 2025-03-27 at 3 35 06 PM](https://github.com/user-attachments/assets/00b11158-6a77-4c46-8822-75094033fc67)

<br>
<br>

### Setting up the environment
Build environments are managed using container images. You can see the image ID used for a check in the summary page of that check, and in the console output of that check.

![Screenshot 2025-03-27 at 3 51 50 PM](https://github.com/user-attachments/assets/c69e60cf-e1dd-4a56-8156-6576ec1d43bb)

<br>

You can either download and use that image directly or build it yourself using the following instructions.

#### Container Recipes
The container recipes are stored inside each image at `/home/runner/artifacts/Dockerfile`.
Dockerfiles for each AT2 job are extracted and saved along with various other files useful for debug/test/eval purposes.
For example, the `gcc10-openmpi4-artifacts.zip` will contain the Dockerfile used to construct the AT2 gcc10-openmpi4 image.
These Dockerfiles should be complete and are ready to build as-is i.e., all Docker-related build variables have already been assigned.
Building should be as simple as running `docker build .` from within the directory containing the Dockerfile.
It may take some time to download the spack packages and build the image.
Upon completion, you should be able to start the container:

```
podman run --rm -it <image ID>
```

Once the container is running, the `GenConfig` tool and its associated subcomponents are used to finalize any last environment settings.  `GenConfig` requires a key to know what values to load, which is stored in a file in the job artifacts called `genconfig_build_name.txt`. It is also visible in the job console output, as well as the job summary.

#### Quick Start
```
# This assumes that you have a clone of Trilinos at ~/Trilinos and that it is checked out to the correct git revision
# NOTE: for GPU, you may need to add a --device argument. CUDA, for example: --device nvidia.com/gpu=all 
podman run --rm -it --mount type=bind,src=~/Trilinos,dst=/root/Trilinos <registry-image>
cd /root/Trilinos
./packages/framework/get_dependencies.sh
mkdir build
cd build
source ../packages/framework/GenConfig/gen-config.sh --force --cmake-fragment pr.cmake <genconfig-build-id> ..
```

### Configuring, building, and testing
The `GenConfig` tool populates an initial CMake cache file that contains most of the settings used for a build of Trilinos. It uses an input file `packages/framework/ini-files/config-specs.ini`, where you can see the input directives that correspond to all settings (e.g. which tests are disabled for which builds). The cache file (`pr.cmake` here) can also be viewed to see all of the settings that will be ingested by CMake, and can be easier to read because it is "flat" (no inheritance as there would be in `configs-specs.ini`).

The other piece of information needed is the Trilinos packages to enable, which is automatically determined based off of which files in the repository have changed. That information is available in a file located in the job artifacts, entitled `packageEnables.cmake`.

There are sometimes other settings that are specific to the user's machine (e.g. the number of GPUs to use on a given machine (default 1), or the number of tests to run per GPU (default 8)). These options can be seen in the `configure_command.txt` file in the job artifacts, and can be passed on the command line via the standard CMake syntax depending on your machine configuration.

#### Quick Start
```
cd /root/Trilinos/build
cmake -C pr.cmake -C packageEnables.cmake ..
ninja
ctest
```
