- The documentation for CaPTk is present in https://cbica.github.io/CaPTk/

## Generic Notes

- This location is updated by GitHub automatically from the ```${CaPTk_Sources}/docs``` folder [[ref](https://pages.github.com/)].

- All the documentation is in the *.txt files in the main repository. 

## Steps to edit documentation

1. To ensure GitHub picks up your changes, ensure you have the option **CAPTK_UPDATE_DOCS** enabled from the CMake configuration [[ref](https://github.com/CBICA/CaPTk/blob/master/CMakeLists.txt#L158)]. This option is enabled if the option **BUILD_DOCUMENTATION_ONLY** is selected.

2. After you update the contents of the desired file, invoke Doxygen (1.8.9+) on your build directory using the command ```cmake --build . --target Documentation``` on Windows or ```make Documentation``` on a GCC system.

3. Doxygen will generate the HTML files and copy them in under ```${CaPTk_Sources}/docs```.

4. Push all changes (including the HTML files in the ```${CaPTk_Sources}/docs``` folder) to your fork. Once it gets merged, the main documentation location referenced above, is updated.