Getting help
=================
> mk -h

```
  -h, --help            show this help message and exit
  -v, --verbose         run with verbose
  -d, --debug           build debug version
  -c, --clean           clean
  -b, --clean_build     always go along with -c: -cb means clean followed by
                        build
  -l, --list            list all packages
  -e, --exclusive       packages not specified for build
  -t TARGET_ARCH, --target_arch TARGET_ARCH
                        specify target arch. Use -l for details
  -r BUILD_VARIANT, --build_variant BUILD_VARIANT
                        specify a group to build. Use -l for details
  -a, --dep             build with dependency
  -j JOBS, --jobs JOBS  Number of jobs for make
  -g CMAKE_GENERATOR, --cmake_generator CMAKE_GENERATOR
                        specify a generator for cmake. Use -i for details
  -D EXTRA_MAKE_VAR, --extra_make_var EXTRA_MAKE_VAR
                        specify extra (c)make variables separated by ","
  -i, --info            show information
  -p, --plot            plot graphic diagram

```

Getting list of packages
===========================
> mk -l

Building the whole project
=============================
> mk

Building specific package(s)
==============================
> mk package1[,package2,package3,…]

- It only builds the specified packages and doesn’t build the upstream(depended) packages

Building specific package(s) with dependence (upstream packages)
=================================================================
> mk -a[ package1[,package2,package3…]]

- Upstream packages: packages that are depended by current package. If upstream packages are not built, building of current package will fail.
- It is recommended to build packages with ‘-a’ option after ‘repo sync’ because depended packages might have been updated. Then for subsequent build ‘-a’ is not needed.

Check upstream packages of specific package(s)
==================================================
> mk –la[ package1[,package2,package3…]]

Clearing build outputs of specified packages
==============================================
> mk -c[ package1[,package2,package3…]]

Clearing build outputs of specified packages followed by building then
=======================================================================
> mk -bc[ package1[,package2,package3…]]

Specifying a target architecture for build
===========================================
mk –t target_arch[ package1[,package2,package3…]]

- ``target_arch`` can be:
  - windows – build for Windows
  - arm-qnx – build for QNX OS running on ARM processor
  - win-lin – build for linario toolchain at windows
  - linux – build for Linux desktop like Ubuntu, Redhat…
  - arm-linux - build for Linux OS running on ARM processor
  - host - A special architecture and stands for architecture of the host PC. If you are running at Windows, ‘host’ means ‘windows’; if running at Ubuntu, ‘host’ means ‘linux’.

Specifying number of jobs for build
=====================================
> mk -j job_count[ package1[,package2,package3…]]

- if not specified, the job count equals to number of processors

Build debug version
=======================
> mk -d[ package1[,package2,package3…]]

Output with verbose (more details)
===================================
> mk -v[ package1[,package2,package3…]]

Combination of Options
=========================
Options can be combined like:

> mk -abcdv[ package1[,package2,package3…]] specifies ‘-a –b –c –d –v’ options

