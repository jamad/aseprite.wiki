# status
* build has not succeeded yet

# Note on what I did
* (Github Desktop) cloned the repository
* (Github Desktop) view > opened cmd
* (cmd) `git clone --depth=1 https://github.com/aseprite/skia.git`
* (cmd) `cd skia`

### at this stage, I could not build skia
* downloaded `cmake-4.0.0-rc3-windows-x86_64.msi` from `https://cmake.org/download/`
* installed cmake with `add cmake to the path env variable`
* but env variable was not added >> found the reason. Github Desktop should be relaunched for cmd to recognize the update of env variable
* `cmake.exe --version` returned `cmake version 4.0.0-rc3` as expected 
* then tried the build but 

```
E:\jamad_files\aseprite\build>"C:\Program Files\CMake\bin\cmake.exe" -G Ninja -DSKIA_DIR=E:\jamad_files\aseprite\skia -DSKIA_LIBRARY=E:\jamad_files\aseprite\skia\libskia.a ..
CMake Error: CMake was unable to find a build program corresponding to "Ninja".  CMAKE_MAKE_PROGRAM is not set.  You probably need to select a different build tool.
CMake Error: CMAKE_C_COMPILER not set, after EnableLanguage
CMake Error: CMAKE_CXX_COMPILER not set, after EnableLanguage
-- Configuring incomplete, errors occurred!

E:\jamad_files\aseprite\build>
```

### ninja installation
* downloaded `ninja-win.zip` from `https://github.com/ninja-build/ninja/releases`

### build try again
* the command 

```
E:\jamad_files\aseprite\build>cmake -G Ninja -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DSKIA_DIR=E:\jamad_files\aseprite\skia -DSKIA_LIBRARY=E:\jamad_files\aseprite\skia\libskia.a ..
```

* but 
```
E:\jamad_files\aseprite\build>cmake --build .
ninja: error: 'E:/jamad_files/aseprite/skia/libskia.a', needed by 'bin/allevents.exe', missing and no known rule to make it

E:\jamad_files\aseprite\build>

```
