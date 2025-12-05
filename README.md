# Publishing portable Python bindings for C, C++ and Fortran codes

[**Link to slides**](https://tttapa.github.io/RSE2025-Python-Packaging)

Thanks to its rapid scripting and prototyping capabilities, Python has become a
dominant language across research and industry. The powerful extension system
allows performance-oriented Python code to make use of native libraries written
in (a combination of) C, C++ and Fortran. This talk outlines the process of
exposing existing native code to Python, presenting a reusable workflow for
building, packaging and distributing Python bindings. Although writing or
generating the binding code itself is relatively straightforward (using e.g.
nanobind, pybind11 or SWIG), the process of turning such bindings into proper
Python packages that can be used by others can be rather daunting. We therefore
introduce the py-build-cmake package, an open-source build tool that simplifies
the creation of Python Wheel packages containing native code:
https://github.com/tttapa/py-build-cmake.
By means of a reusable example project, we cover dependency management
(including the installation of native dependencies through the Conan package
manager), (cross-)compilation of native code and the corresponding Python
bindings using CMake, continuous integration (CI) workflows for building
packages for a wide range of platforms, and distribution of the resulting
packages using the Python Package Index (PyPI). Finally, we use the alpaqa and
QPALM solvers for numerical optimization as case studies to highlight some
common patterns and best practices.
