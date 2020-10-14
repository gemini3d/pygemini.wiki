## Suggested HPC or shared-use system install

If it's desired to have a single "power user" or HPC IT support staff install Gemini3D / PyGemini, we suggest this be done via a group read/write/executable directory.
For example a group research share like /projects/iono/pygemini/

## Prerequisites

By far the most popular packaging suite for Python is 
[setuptools](https://setuptools.readthedocs.io/en/latest/),
which is a 
[PEP517 backend](https://www.python.org/dev/peps/pep-0517/) 
invoked from 
[pyproject.toml](https://www.python.org/dev/peps/pep-0518/) 
or setup.py upon user `python -m pip install`.
An essential aspect of PyGemini is the ability to install a complex, diverse open-source software stack spanning the C, Fortran and Python languages without further user intervention, assuming the user has:

1. Python &ge; 3.7
2. Fortran 2018 compiler and associated C compiler (e.g. GCC &ge; 7, [Intel oneAPI](https://software.intel.com/content/www/us/en/develop/documentation/get-started-with-intel-oneapi-hpc-linux/top.html))
3. Git &ge; 2.0

The other necessary libraries and packages will automatically download, compile and install upon first `python -m pygemini.gemini_run` command.
We call this "build on run" as it allows the user to reconfigure the compiled software as needed for particular simulation runs.
For example, a user may wish to only run Gemini3D on an HPC or powerful desktop, and may not want to compile the software stack on their tablet PC, even though Gemini does run on $300 Windows tablets or $35 Raspberry Pi with small simulations.
That user can load and plot Gemini3D data via PyGemini from large HPC simulations and isn't forced to build Gemini3D on their modest laptop or tablet.

## How does PyGemini install?

While it is possible for the user to install each library and package used by PyGemini, it is not necessary for most users to do so. The reason advanced users may install these components is to speed up rebuild time of Gemini3D. Since most users don't need to rebuild Gemini3D after the first build, most users don't need to go through the traditional install procedure.

By default, PyGemini will look for such preinstalled packages. If found, PyGemini tests each one to see if it's working (e.g. ABI compatible with the compiler and associated libraries). If not found or not compatible, PyGemini automatically downloads and builds one, some or all of the needed libraries and packages without further user intervention. In this latter "autobuild" or "build on run" scenario, the "install" location is actually a single directory hierarchy under `~/pygemini/src/pygemini/build/`. This hierarchy is managed by PyGemini via CMake. We examined alternative solutions such as Meson and scikit-build but found they did not cover our use cases, while CMake did without any additional bother.