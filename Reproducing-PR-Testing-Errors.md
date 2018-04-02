Currently all of the Pull Request testing builds are Linux GCC builds that can be easily reproduced on any RHEL 6 machine that has access to the SEMS NFS.

Below are the necessary steps:

1. Load the necessary set of modules

`source PullRequestGCC4.X.YTestingEnv.sh`

2. Run CMake in the top-level of your build directory

`cmake -C <path>/PullRequestLinuxGCCTestingSettings.cmake –Dtrilinos_ENABLE_<all packages changed in pull request>`

3. Unload the modules used (optional)

`module purge`