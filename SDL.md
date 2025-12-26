# SDL Versions

## CMake
`SDL2* >= 2.0.0`

## `android/build_deps.sh`
```
SDL2 katemonster33/SDL.git/cdda_android (2.30.1)
SDL2_image 2.8.2
SDL2_mixer 2.8.0
SDL2_ttf 2.22.0
```

## `msvc-full-features\vcpkg.json`
```
sdl2 => 2.26.4#0
sdl2-image (found 2.8.8#2) w/ libjpeg-turbo (found 3.1.2)
sdl2-mixer (found 2.8.1#2) w/ libflac (found 1.5.0) mpg123 (found 1.32.9#1) wavpack (found 5.8.1#2)
libvorbis (found 1.3.7#4)
sdl2-ttf (found 2.24.0)
```

SDL Packages Naming in VCPKG: `SDL_* || SDL-*`