# Compiling CaPTk for macOS

## OS Requirements

CaPTk can be built and packaged on macOS 10.12 (Sierra) equivalents and later, as required by Qt 5.11.

## Library/Compiler Dependencies

Run the following command to install required libraries and dependencies:
```
$ brew install caskroom/cask/mactex make git-lfs doxygen llvm
```

## Compiling

### Superbuild

If this is your first time building CaPTk, the Superbuild is the best option to pull in the external dependencies (OpenCV, VTK, ITK, Qt). It is assumed that you either downloaded the latest commit over git or extracted the zip file with the CaPTk source. 

1. Navigate to the root directory of CaPTk (typically the folder where the repository was cloned to)
2. Create a build directory and navigate to it: `$ mkdir build && cd build`
3. Run cmake. It will automatically detect that you need a superbuild. This command will also make sure you don't build the docs (Read more about this below): `$ cmake ..`
4. Build OpenCV, ITK, and VTK: `$ make` (Optionally, if your computer can handle it: `$ make -j n` will run with `n` threads. This is ideal for CaPTk.)
5. Once the Superbuild has completed building OpenCV, VTK, and ITK, run `$ cmake -DCMAKE_C_COMPILER=/usr/local/opt/llvm/bin/clang -DCMAKE_CXX_COMPILER=/usr/local/opt/llvm/bin/clang++ ..`
6. If you see an 'OpenMP_C not found' error, rerun the cmake command in step 5.
7. Run `$ make` or ` $ make -j n`

### Packaging

Once the make command has finished, run `$ make package` to package CaPTk using `macdeployqt` to generate a `.app` bundle