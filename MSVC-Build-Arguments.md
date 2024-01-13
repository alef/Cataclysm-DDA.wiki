[CMakeLists.txt](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/CMakeLists.txt) vs. [Cataclysm-vcpkg-static.sln](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/msvc-full-features/Cataclysm-vcpkg-static.sln)

- `/wd`s and `/D`s in SLN are double-quoted while are not in CMake.

Debug build:
- CMake defaults `/D`: `SDL_SOUND`, `USE_HOME_DIR`, `WIN32`
  - CMake: `GIT_VERSION`
  - SLN: `_DEBUG`
- `/errorReport:`, CMake = `queue`, SLN = `prompt`
- CMake `cmake_pch.hxx` vs. SLN `stdafx.h`
- CMake `/external:I` for vcpkg includes and `third-party`
- [ ] CMake `/external:W0` ?
- [ ] CMake `/GF` ?
- [ ] CMake `/Gy` ?
- SLN `/IZ` on `third-party`
- [ ] CMake `/MT` instead of SLN `/MTd` ?
- [ ] CMake `/Ob0` ?
- [ ] CMake `/TP` ?
- [ ] SLN not using `/utf-8` ?
- [ ] SLN only `/wd4661`
