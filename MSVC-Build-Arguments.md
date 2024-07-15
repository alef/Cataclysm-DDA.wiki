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


---

# Cataclysm-lib-vcpkg-static / Release x64 / Configuration Properties / C/C++ / Command Line

````
/permissive-
/Yu"Z:\alef\msvc-full-features\..\pch\main-pch.hpp"
/MP
/ifcOutput "Z:\alef\msvc-full-features\..\objwin\Release\x64\Cataclysm-lib-vcpkg-static\"
/GS-
/W1
/wd"4661"
/wd"4819"
/wd"4146"
/wd"26495"
/wd"26444"
/wd"26451"
/wd"4068"
/wd"6319"
/wd"6237"
/Gy
/Zc:wchar_t
/I"Z:\alef\msvc-full-features\..\pch"
/I"Z:\alef\msvc-full-features\..\src"
/I"Z:\alef\msvc-full-features\..\src\third-party"
/Zi
/Gm-
/O2
/sdl-
/Fd"Z:\alef\msvc-full-features\..\objwin\Release\x64\Cataclysm-lib-vcpkg-static\Cataclysm-lib-vcpkg-static-Release-x64.pdb"
/FI"Z:\alef\msvc-full-features\..\pch\main-pch.hpp"
/Zc:inline
/fp:precise
/D "_CONSOLE"
/D "SDL_SOUND"
/D "TILES"
/D "RELEASE"
/D "_SCL_SECURE_NO_WARNINGS"
/D "_CRT_SECURE_NO_WARNINGS"
/D "WIN32_LEAN_AND_MEAN"
/D "LOCALIZE"
/D "USE_VCPKG"
/D "_MBCS"
/errorReport:prompt
/WX-
/Zc:forScope
/Gd
/Oi
/MT
/std:c++17
/FC
/Fa"Z:\alef\msvc-full-features\..\objwin\Release\x64\Cataclysm-lib-vcpkg-static\"
/EHsc
/nologo
/Fo"Z:\alef\msvc-full-features\..\objwin\Release\x64\Cataclysm-lib-vcpkg-static\"
/Fp"Z:\alef\msvc-full-features\..\objwin\Release\x64\Cataclysm-lib-vcpkg-static\Cataclysm-lib-vcpkg-static-Release-x64.pch"
/diagnostics:column 
```