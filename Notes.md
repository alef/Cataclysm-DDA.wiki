# Standard Build -Windows Tiles Sounds x64 MSVC
```
            arch: x64
            os: windows-2019
            mxe: none
            ext: zip
            content: application/zip
            sound: 1
cat >VERSION.txt <<EOL
build type: windows-tiles-sounds-x64-msvc
build number: 2022-08-27-0708
commit sha: aa80ff7838c77ecbaae42d18a74bc207e3bd90cd
commit url: https://github.com/CleverRaven/Cataclysm-DDA/commit/aa80ff7838c77ecbaae42d18a74bc207e3bd90cd
EOL
vcpkg integrate install
c:
cd \Program Files\Microsoft Visual Studio\2022\Community\Msbuild\Current\Bin\amd64
c:msbuild.exe -m -p:Configuration=Release -p:Platform=x64 "-target:Cataclysm-vcpkg-static;JsonFormatter-vcpkg-static" msvc-full-features\Cataclysm-vcpkg-static.sln
```

# Linux Ubuntu 20.04
```
sudo apt-get update
sudo apt-get install ninja-build curl zip unzip tar mingw-w64 doxygen
sudo apt install cmake ninja-build mingw-w64 gettext curl zip unzip tar g++ pkg-config
cd build
cmake -DBACKTRACE=ON -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_BUILD_TYPE=MinSizeRel -DTILES=1 -DSOUND=1 ..
make
cd ..
cmake --preset windows-tiles-sounds-x64
```

