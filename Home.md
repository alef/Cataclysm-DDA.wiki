```mermaid
classDiagram
base <|-- x64_windows_static
windows <|-- MSVC
MSVC <|-- x64_windows_static
x64_windows_static <|-- windows_tiles_sounds_x64_msvc

class base
base : +String description="Base Build Configuration"
base : +Path binaryDir="${sourceDir}/out/build/${presetName}"
base : +Path installDir="${sourceDir}/out/install/${presetName}"

class windows
windows : +String description="Windows Build Configuration"
windows : +Condition unset env MSYSTEM
windows : +Condition ${hostSystemName}=Windows
windows : +Cache VCPKG_OVERLAY_TRIPLETS="${sourceDir}/build-scripts"

class MSVC
MSVC : +String description="Visual C++ Configuration"
MSVC : +toolchainFile "${sourceDir}/build-scripts/MSVC.cmake"
MSVC : +Cache VCPKG_ROOT="C/vcpkg"

class  x64_windows_static
x64_windows_static : +String description="Link Statically"
x64_windows_static : +Cache VCPKG_TARGET_TRIPLET="x64_windows_static"
x64_windows_static : +Cache DYNAMIC_LINKING="False"

class windows_tiles_sounds_x64_msvc
windows_tiles_sounds_x64_msvc : +String description="Target 64-bit Windows using VS in RelWithDebInfo"
windows_tiles_sounds_x64_msvc : +Cache CMAKE_PROJECT_INCLUDE_BEFORE="${sourceDir}/build-scripts/windows-tiles-sounds-x64-msvc.cmake"
windows_tiles_sounds_x64_msvc : +Cache CMAKE_BUILD_TYPE="RelWithDebInfo"
windows_tiles_sounds_x64_msvc : +Cache RELEASE="True"
windows_tiles_sounds_x64_msvc : +Cache CURSES="True"
windows_tiles_sounds_x64_msvc : +Cache LOCALIZE="True"
windows_tiles_sounds_x64_msvc : +Cache TILES="True"
windows_tiles_sounds_x64_msvc : +Cache TESTS="True"
```
