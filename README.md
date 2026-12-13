# Template

# I. Description:
Template for projects and packages.

# II. Assumptions:
The code stored here is a generic code, which means:
- The code should be dependent only on C/C++ language libraries,
- The code should work in various environments (Linux, Windows, Embedded) and be independent of them,
- The code can use only generic external libraries,
- The conan scripts were adopted to Linux.

# III. Structure:
The solution project has been divided into three parts:
- Project,
- Project library,
- Tests which uses:
    - project library,
    - packages libraries dependencies,
    - GTest and/or GMock librarie(s) for testing

# IV. Configuration:
Contained in docker image:
- Conan 2.34.0,
- CMake 3.28.3,
- Python 3.12.3,
- Protoc 3.21.12,
- Ubuntu 24.04.5 LTS,
- ESP-IDF Branch_v6.1,
- Visual Studio Code. Version: 1.148.0,
- Conanfile.py should be updated according to the example below:
  - name        = "Template"                            -> Display
  - packages    = ["packageName/version", next package] -> ["Logger/1.0", "Utils/1.0"]
  - description = "Template for projects and packages"  -> "General class for display"

# V. Builidng:
- Go to 'Conan' folder and open git bash console,
- Type 'conan install . --build=gtest/cci.20210126',
- Type 'conan source .',
- Type 'conan build .'

# VI. Tips:
- When making new changes to the package, delete the copy of the local repository (in .conan/download) and download new one
- When using with VCode:
  - Complete all steps form point V,
  - Open VCode and when he ask select the conan-debug configuration,
  - If VCode does not ask you about conan configuration after running "conan install ." go to View->Command Palette...->Developer:Reload Window.
