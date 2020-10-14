## Suggested HPC or shared-use system install

If it's desired to have a single "power user" or HPC IT support staff install, we suggest this be done via a group read/write/executable directory.
Example: a group research share directory like "/projects/iono/".

## Prerequisites

An essential aspect of Gemini3D is the ability to install a complex, diverse open-source software stack spanning the C, Fortran and Python languages with 
[minimum prerequisites](https://github.com/gemini3d/GEMINI-docs/wiki/minimum-requirements).

The other necessary libraries and packages will automatically download, compile and install upon first `python -m pygemini.gemini_run` command.

## Install details

While it is possible for the user to
[install each library and package](https://github.com/gemini3d/GEMINI-docs/wiki/Build-all-libraries), 
it is not necessary for most users to do so. The reason advanced users may install these components is to speed up rebuild time of Gemini3D. Since most users don't need to rebuild Gemini3D after the first build, most users don't need to go through the traditional install procedure.

By default, Gemini3D will look for such preinstalled packages. If found, Gemini3D tests each one to see if it's working (e.g. ABI compatible with the compiler and associated libraries). If not found or not compatible, Gemini3D automatically downloads and builds one, some or all of the needed libraries and packages without further user intervention. In this latter "autobuild" or "build on run" scenario, the "install" location is actually a single directory hierarchy under `~/pygemini/src/pygemini/build/`. This hierarchy is managed by PyGemini via CMake. We examined alternative solutions such as Meson and scikit-build but found they did not cover our use cases, while CMake did without any additional bother.