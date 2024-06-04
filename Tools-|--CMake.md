# Tools - CMake

### Minimum supported CMake version: 2.23

The Trilinos build system is based on CMake. CTest, used for Trilinos testing, is included in the CMake distribution.

### Trilinos CMake Links

+ [CMake homepage](https://cmake.org/)
+ [Building, Testing, and Installing Trilinos](http://trilinos.org/docs/files/TrilinosBuildReference.html)
+ [TriBITS Developers Guide](https://tribits.org/doc/TribitsDevelopersGuide.html)
  + See "Howtos" section for performing common tasks like adding a new package dependency or adding a new TPL
  + For working and tested examplars of how to use TriBITS, browse the [TriBITS Example Project](https://github.com/TriBITSPub/TriBITS/tree/master/tribits/examples/TribitsExampleProject) (which you can search locally in your cloned Trilinos repo under [Trilinos/cmake/tribits/examples/TribitsExampleProject](https://github.com/trilinos/Trilinos/tree/master/cmake/tribits/examples/TribitsExampleProject)).
    + NOTE: Much of the usage of TriBITS in Trilinos is deprecated or non-examplar so Trilinos packages don't always provide good examples of how to use TriBITS.
  + If any of that documentation is lacking, has typos, or has other problems, please create a new issue on the [TriBITS GitHub Site](https://github.com/tribitspub/tribits/issues).
  + If the TriBITS documentation for Trilinos is lacking and now addressing your, please contact the Trilinos Framework team (trilinos-framework@software.sandia.gov) for guidance.
+ [Linking CMake-aware software against Trilinos libraries](http://trilinos.org/docs/files/Finding_Trilinos.txt)

### Installing CMake

An easy way to build and install various versions of CMake from source on many machines is to use the script:

   Trilinos/cmake/tribits/devtools_install/install-cmake.py

For example:

```
$ cd Trilinos/
$ cmake/tribits/devtools_install/install-cmake.py --cmake-version=3.23.5 \
  --install-dir=~/cmake-3.23.5 --parallel=<num-procs> --do-all
$ export PATH=$HOME/cmake-3.23.5/bin:$PATH
```

See `install-cmake.py --help` for more details.  This script will apply patches to certain versions of CMake to address bugs or performance issues.

Another way to install binary versions of CMake from source is to use [Spack](https://github.com/spack/spack).

Another installation option is to use a pre-built binary from the [CMake download page](https://cmake.org/download/). The source code can be found on the same page.

Download the latest released installer for your system and install it anywhere you like. For the *.tar.gz files, you can untar them into any directory. Under that path, you'll find cmake, ctest and cpack in the "bin" directory. You may add this location to your PATH environment value for easy command line use if you wish.

You should uninstall your existing installation of CMake first, or put the new version in a different directory than the old version.
