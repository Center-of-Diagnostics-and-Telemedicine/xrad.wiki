# Build Notes #

To build and use the XRAD libraries you need CMake.

The XRAD libraries are configured as static libraries (archives).

Currently they are not configured for build-install-and-use workflow. They are to be added in the
CMake build chain of the application project and to be built together with the application.



# Prerequisites #

To build and use XRAD libraries you need the following:

- GCC compiler version 9.2.1 or above.
- CMake version 3.10.2 or above.
- Third party libraries:
    - Qt version 5.9.5 or above (5.x.x).
    - Qwt version 6.1.2.
    - DCMTK version 3.6.2.
    - zlib version 1.2.11 or above (required by DCMTK).
    - OpenJPEG version 2.2.0.

Current version of XRAD has been tested in the following configuration:

- OS: Ubuntu 18.04
- GCC: version 9.2.1
- CMake: version 3.10.2
- Third party libraries:
    - Qt: version 5.9.5 (OpenSource) - for GUI modules
    - Qwt: version 6.1.2 - for GUI modules
    - DCMTK: version 3.6.2 (with OpenSSL 1.1.0f, zlib 1.2.11) - for DICOM modules
    - OpenJPEG: version 2.2.0 - for DICOM modules



# CMake Project #

To use XRAD library include XRAD CMake project in the application CMake project like in the
following example.

Let we have a base "project group" directory with a project ("MyProject") in a subdirectory of it.

Base directory ("project group") CMakeLists.txt will look like this:

~~~~
cmake_minimum_required (VERSION 3.8)

... MyProjectGroup options if required

# Setup XRAD base directory.
set(XRAD_Root $ENV{XRADRoot} CACHE PATH "XRAD library sources directory.")
if("${XRAD_Root}" STREQUAL "")
        message(FATAL_ERROR "Please, specify XRAD library sources directory (XRAD_Root).")
endif()

# Setup XRAD project options.
include("${XRAD_Root}/CMake/Project.cmake")

# Add my project group projects.
add_subdirectory("MyProject")
# More directories may be added.

# Finalize XRAD setup - after adding group projects.
xrad_add_xrad_project()
~~~~

MyProject CMakeLists.txt (from the "MyProject" subdirectory) will look as follows:

~~~~
cmake_minimum_required(VERSION 3.8)

# Let's introduce the Project variable to simplify references to MyProject.
set(Project "MyProject")
project(${Project} LANGUAGES CXX)

# Setup XRAD base directory.
# This variable would be inherited from the parent CMakeLists.txt.
# But let's duplicate its setup here because it's important.
set(XRAD_Root $ENV{XRADRoot} CACHE PATH "XRAD library sources directory.")
if("${XRAD_Root}" STREQUAL "")
        message(FATAL_ERROR "Please, specify XRAD library sources directory (XRAD_Root).")
endif()

# Include required XRAD libraries. Here we use XRADGUI, XRADDicomGUI.
# Other options: XRADConsoleUI, XRADDicom (if no GUI is required).
# The dependencies of these libraries (like XRADBasic for XRADGUI) are added automatically.
include(${XRAD_Root}/XRADGUI/CMake/Package.cmake)
include(${XRAD_Root}/XRADDicomGUI/CMake/Package.cmake)

... MyProject build rules

# For XRADGUI you should add ${XRADGUI_ExecutableOptions} to the executable.
# For console appliations you don't need to add special options.
add_executable(${Project} ${XRADGUI_ExecutableOptions} ...MyProjectSources...)

# Add include directories of XRAD to your project.
target_include_directories(${Project} PRIVATE ${XRAD_IncludeDir})

# Add library dependencies. They are collected in <XRAD module name>_Libraries variables.
# They contain transitive dependencies as well (like XRADBasic for XRADGUI), you don't need to
# specify them.
target_link_libraries(${Project}
        ${XRADDicomGUI_Libraries}
        ${XRADGUI_Libraries}
        )
# And add target dependencies for correct build order. Target names for XRAD libraries correspond
# library names.
xrad_add_dependencies(${Project} "XRADDicomGUI;XRADGUI")
~~~~

The name `XRAD_Root` used in the example may be changed to whatever you want but this name is
recommended.

Using `XRADRoot` environment variable is not required but it is convenient if you work with XRAD in
many projects.



# CMake Build #

First, you should install or build required third party libraries:

- Qt, Qwt — for XRADGUI, XRADDicomGUI libraries
- DCMTK, zlib, OpenJPEG — for XRADDicom, XRADDicomGUI libraries

You aren't required to install third party libraries if you don't use the listed XRAD libraries in
your project.

On configure step of CMake you will need to specify XRAD variables. XRAD variable names start with
the "XRAD_" prefix.

- `XRAD_Root`. The directory where the XRAD sources are located. Note that this name is not
    specified by XRAD but is chosen by application project author and may be different,
    see the example above. If it is setup as in the example, the XRADRoot environment variable
    can be set to specify initial value for this variable.
    Possible value: `/home/user/XRAD`.

- `XRAD_ThirdParty`. The directory where some third party libraries (DCMTK, OpenJPEG, zlib, Qwt)
    are installed (if they are required).
    The XRADThirdParty environment variable can be set to specify initial value for this variable.
    Possible value: `/home/user/usr/lib`.

- `XRAD_Use_Common_BuildDir` (ON/OFF). The recommended value is OFF. You can save disk space if you
    use XRAD libraries in many projects by using one common directory for building XRAD libraries
    for all projects. Then, set this option to ON and specify `XRAD_BuildDir`.

- `XRAD_BuildDir`. Only if `XRAD_Use_Common_BuildDir=ON`. Specify a build directory for XRAD
    libraries shared with several projects that use XRAD.
    Note that the name of the directory should be different for different build configurations.
    Possible value: `/home/user/build/XRAD/release`.

- `XRAD_Build_<library name>` (ON/OFF). Whether to build the specified XRAD library. The recommended
    value is ON. Specify OFF to skip building the library.

- `XRAD_ReleaseStripSymbols` (ON/OFF). This is an experimental option. If set to ON, it instructs
    linker to strip all symbols from executables in release configurations. This option affects
    global CMake flags, use with care.
