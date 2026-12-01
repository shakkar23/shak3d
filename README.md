# shak3d

An SDL2/OpenGL 3D rendering experiment in C++20. It loads an OBJ model, uploads indexed geometry and normals, and renders it with GLSL shaders and a movable camera. The included demo loads `assets/horse.obj`.

## Build

Use a recent CMake release supporting C++20, a C++20 compiler, an OpenGL-capable graphics driver, and development packages for SDL2, SDL2_image, SDL2_ttf, and GLM. The [vcpkg manifest](vcpkg.json) lists these dependencies.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target shak3d
```

For a vcpkg installation, pass its toolchain file during configuration:

```sh
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build --config Release
```

The CMake files expect the packages to supply their SDL2 and GLM targets; on non-Windows systems OpenGL is also located through CMake.

## Run

With a single-configuration generator:

```sh
cd build/shak3d
./shak3d
```

CMake copies `assets/` and `shaders/` next to the executable when building. Run from that directory because model and shader paths are relative to the working directory. On Windows, use `shak3d.exe`; multi-configuration generators may add a `Release/` directory.

## Controls

| Input | Action |
| --- | --- |
| W / A / S / D | Move the camera |
| Arrow keys | Change camera orientation |
| Left Shift | Modify movement speed |

## Source

- `shak3d/Game.hpp` and `Game.cpp`: scene setup, camera updates, and drawing.
- `shak3d/Util/obj_loader.hpp`: OBJ loading.
- `shak3d/SDL2_GL/`: OpenGL helpers and shader compilation.
- `shaders/`: vertex and fragment shaders.
- `assets/`: demo models and image.

To try another model, change the OBJ path in `Game.hpp` and rebuild.

## License

See [LICENSE.txt](LICENSE.txt).
