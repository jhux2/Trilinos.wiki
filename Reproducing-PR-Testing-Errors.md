Currently all of the Pull Request testing builds are Linux GCC builds that can be easily reproduced on any RHEL 6 machine that has access to the SEMS NFS.

Below are the necessary steps:

### 1. Load the SEMS modules

`source <Trilinos_home_dir>/cmake/std/sems/PullRequestGCC4.X.YTestingEnv.sh`  
or  
`source <Trilinos_home_dir>/cmake/std/sems/PullRequestIntel17.0.1TestingEnv.sh`

Replace <Trilinos_home_dir> with the path to the top level directory of your Trilinos clone.

Replace X.Y with the appropriate values to indicate the version of GCC that you want to use or load the Intel version, considering the test failures you are looking into.

### 2. Run CMake in the top-level of your build directory

`cd <your_build_dir>`

`cmake -C <Trilinos_home_dir>/cmake/std/PullRequestLinuxGCC4.8.4TestingSettings.cmake -DTrilinos_ENABLE_<all packages changed in pull request>=ON <Trilinos_home_dir>`

Replace <your_build_dir> with the path to and name of your Trilinos build directory.

Replace <Trilinos_home_dir> with the path to the top level directory of your Trilinos clone.

Create an option in the style of `-DTrilinos_ENABLE_<package_name>=ON` for every package modified by your commits (dependencies and upstream packages will be dealt with automatically).

Note: you can optionally add `-G Ninja` to use the ninja make system which is considerably faster. The PR builds use this now for this reason. You can then call `ninja -j X` instead of `make -j X` (or use `make NP=X` with Ninja or just `make` with Ninja).  See [Building (Ninja generator)](https://trilinos.org/docs/files/TrilinosBuildReference.html#building-ninja-generator).

### 3. Build/test/correct and re-push your code

### 4. Unload the modules used (optional)

`module purge`