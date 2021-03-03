# Build Notes #

To build FAnTom project you need CMake.

To run web service you need to build the following modules:
- FantomLibrary
- FantomWebServer



# Prerequisites #

To build FAnTom modules you need the following:

- GCC compiler version 9.2.1 or above.
- CMake version 3.10.2 or above.
- Libraries:
    - XRAD: XRADBasic, XRADSystem, XRADConsoleUI, XRADDicom (and dependencies).
    - Qt version 5.9.5 or above (5.x.x).

Current version of FAnTom has been tested in the following configuration:

- OS: Ubuntu 18.04
- GCC: version 9.2.1
- CMake: version 3.10.2
- Libraries:
    - XRAD: git revision 349812cf67af4f00fdcb5708bbe3d0ad760e0c78.
        - DCMTK: version 3.6.2 (with OpenSSL 1.1.0f, zlib 1.2.11).
    - OpenJPEG: version 2.2.0 - for DICOM modules



# CMake Build #

First, you should install or build required libraries:

- Qt
- DCMTK, zlib, OpenJPEG — for XRADDicom libraries
- XRAD

Then open the root directory of the project in CMake. Perform Configure.

On configure step of CMake you will need to specify FAnTom and XRAD variables.
XRAD variable names start with the "XRAD_" prefix.

- `XRAD_Root`. The directory where the XRAD sources are located.
    Possible value: `/home/user/XRAD`.

- `XRAD_ThirdParty`. The directory where some third party libraries (DCMTK, OpenJPEG, zlib)
    are installed.
    The XRADThirdParty environment variable can be set to specify initial value for this variable.
    Possible value: `/home/user/usr/lib`.

- `XRAD_Use_Common_BuildDir` (ON/OFF). The recommended value is OFF. You can save disk space if you
    use XRAD libraries in many projects by using one common directory for building XRAD libraries
    for all projects. Then, set this option to ON and specify `XRAD_BuildDir`.

- `XRAD_BuildDir`. Only if `XRAD_Use_Common_BuildDir=ON`. Specify a build directory for XRAD
    libraries shared with several projects that use XRAD.
    Note that the name of the directory should be different for different build configurations.
    Possible value: `/home/user/build/XRAD/release`.

- `XRAD_Build_<library name>` (ON/OFF). Set to ON. Whether to build the specified XRAD library.

- `XRAD_ReleaseStripSymbols` (ON/OFF). Current implementation of CMake project doesn't define
    the install step. To build production-release versions of the modules set this option to ON.

- `Build_FantomConsoleTest` (ON/OFF). Set to OFF to skip building test module.

- `Build_FantomLibrary` (ON/OFF). Set to ON. Whether to build FantomLibrary module (required).

- `Build_FantomWebServer` (ON/OFF). Set to ON. Whether to build FantomWebServer module (required).

- `Build_XRAD` (ON/OFF). Set to ON. Whether to build any of XRAD library.

You should also configure some other standard and third-party related CMake variables.

Then perform Generate and build the project.



# Output Binaries #

For docker image for web service you need the following binaries:
- libFantomLibrary.so
- FantomWebServer
