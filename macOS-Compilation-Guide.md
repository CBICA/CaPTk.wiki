# Compiling CaPTk for macOS

## OS Requirements

CaPTk can be built and packaged on macOS 10.12 (Sierra) equivalents and later, as required by Qt 5.11.

## Library/Compiler Dependencies

Run the following command to install required libraries and dependencies and link them:
```
brew install caskroom/cask/mactex cmake make git-lfs doxygen llvm
```

## Compiling

### Superbuild

If this is your first time building CaPTk, the Superbuild is the best option to pull in the external dependencies (OpenCV, VTK, ITK, Qt). It is assumed that you either downloaded the latest commit over git or extracted the zip file with the CaPTk source. 

1. Navigate to the root directory of CaPTk (typically the folder where the repository was cloned to)
2. Create a build directory and navigate to it: 
```
mkdir build && cd build
```
3. For cmake to be able to find LaTeX, run:
```
export CMAKE_PREFIX_PATH=/Library/TeX/texbin 
```
4. Run cmake. It will automatically detect that you need a Superbuild:
```cmake ..```
5. Before building the dependencies, link Qt:
```
rm -rf /usr/local/opt/qt
rm -rf /usr/local/Cellar/qt
cp -r qt /usr/local/Cellar/qt
brew link --force qt

export CMAKE_PREFIX_PATH="${TRAVIS_BUILD_DIR}/bin/qt/5.11.2/lib/cmake/Qt5:${TRAVIS_BUILD_DIR}/bin/qt/5.11.2/bin:$CMAKE_PREFIX_PATH"
```
5. Build OpenCV, ITK, and VTK: 
```
make
``` 
(Optionally, if your computer can handle it: `$ make -j n` will run with `n` threads. This is ideal for CaPTk.)
6. Once the Superbuild has completed building OpenCV, VTK, and ITK, run:
```
rm CMakeCache.txt

export CC=/usr/local/opt/llvm/bin/clang
export CXX=/usr/local/opt/llvm/bin/clang++
export LDFLAGS="-L/usr/local/opt/llvm/lib"
export CPPFLAGS="-L/usr/local/opt/llvm/include"

export CMAKE_PREFIX_PATH="{path to your root CaPTk directory}/bin/ITK-build:$CMAKE_PREFIX_PATH"

cmake -DCMAKE_C_COMPILER=/usr/local/opt/llvm/bin/clang -DCMAKE_CXX_COMPILER=/usr/local/opt/llvm/bin/clang++ ..
```
6. If you see an `OpenMP_C_LIBS not found` error, rerun the cmake command in step 5.
7. Run `make` or `make -j n` to build CaPTk

### Packaging

Once the make command has finished, run `$ make package` to package CaPTk using `macdeployqt` to generate a `.app` bundle