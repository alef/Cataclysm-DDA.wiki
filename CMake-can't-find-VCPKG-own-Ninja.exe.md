Using this [cmake.yaml](https://github.com/alef/Cataclysm-DDA/blob/0f67c764a5a9e5aa24159a80b2100abf35a5519b/.github/workflows/cmake.yml) .

Got this [error](https://github.com/alef/Cataclysm-DDA/runs/6139566989?check_suite_focus=true#step:4:695) : `CMake Error: CMake was unable to find a build program corresponding to "Ninja".  CMAKE_MAKE_PROGRAM is not set.  You probably need to select a different build tool.`

VCPKG uses some internal [Ninja](https://github.com/alef/Cataclysm-DDA/runs/6139566989?check_suite_focus=true#step:4:57) : `-- Found external ninja('1.10.2').`

How can I expose that Ninja.exe so that CMake can use it ?

My guess is that it is inside `C:/vcpkg/downloads/tools`. Should be exposed with [artifacts](https://devblogs.microsoft.com/cppblog/vcpkg-artifacts/) ?