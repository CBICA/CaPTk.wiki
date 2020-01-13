The documentation for CaPTk is present in https://cbica.github.io/CaPTk/

This location is updated by GitHub automatically from the ```${CaPTk_Sources}/docs``` folder [[ref](https://pages.github.com/)].

All the documentation is in the *.txt files in the main repository. 

To ensure GitHub picks up your changes, ensure you have the option **CAPTK_UPDATE_DOCS** enabled from the CMake configuration.

After you update the contents of the desired file, invoke Doxygen (1.8.9+) on your build directory using the command ```cmake --build . --target Documentation``` on Windows or ```make Documentation``` on a GCC system.

Doxygen will generate the HTML and place it in under ```${CaPTk_Sources}/docs```.

Push all changes (including the HTML files in the ```${CaPTk_Sources}/docs``` folder) to your fork. Once it gets merged, the main documentation location referenced above, is updated.