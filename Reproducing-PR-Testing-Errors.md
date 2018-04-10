Currently all of the Pull Request testing builds are Linux GCC builds that can be easily reproduced on any RHEL 6 machine that has access to the SEMS NFS.

Below are the necessary steps:

1. Load the SEMS modules

`source <Trilinos_home_dir>/cmake/std/sems/PullRequestGCC4.X.YTestingEnv.sh`

Replace <Trilinos_home_dir> with the path to the top level directory of your Trilinos clone.

Replace X.Y with the appropriate values to indicate the version of GCC that you want to use, considering the versions that have corresponding shell scripts.

2. Run CMake in the top-level of your build directory

`cd <your_build_dir>`

`cmake -C <Trilinos_home_dir>/cmake/std/PullRequestLinuxGCCTestingSettings.cmake -DTrilinos_ENABLE_<all packages changed in pull request>=ON <Trilinos_home_dir>`

Replace <your_build_dir> with the path to and name of your Trilinos build directory.

Replace <Trilinos_home_dir> with the path to the top level directory of your Trilinos clone.

Create an option in the style of `-DTrilinos_ENABLE_<package_name>=ON` for every package modified by your commits (dependencies and upstream packages will be dealt with automatically).

3. Unload the modules used (optional)

`module purge`