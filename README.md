# 3D Software Render Engine (Pure C++ & OOP / MiniFB)

A high-performance, single-threaded 3D Software Graphics Engine built from scratch in pure C++17, bypassing modern graphics APIs like OpenGL, Vulkan, or DirectX.

The project features dynamic 3D rotations, perspective projection, poly-filling optimization, rasterization techniques, and real-time *Blinn-Phong lighting* (ambient, diffuse, and specular reflections).

---

### ✨ Features / Возможности

1. **Pure Software Rasterization**: Custom implementation of *Bresenham's line algorithm* for wireframes and polygon edge profiling.
2. **Advanced Blinn-Phong Shading**: Real-time computation of vertex and face normals to calculate realistic specular highlights (`shiny = 128.0f`) and diffuse light attenuation.
3. **Custom Linear Algebra Pipeline**: Built-in 3D vector maths (`Vector3D` cross products, normalization, dot products) and a 4x4 Matrix operations system (`Matrix_4x4`) for scalable PVM (Projection-View-Model) transformations.
4. **Dynamic Camera & Light Source**: Interactive viewport control. Move the camera orbitally, manipulate light power (`U`/`O` keys), and watch the dynamic shadow mapping scale across the custom grid horizon.
5. **Lightweight Framebuffer**: Utilizes `MiniFB` only as a fast, cross-platform bridge to display the image.

---

### 🛠️ Architecture & Math Engine / Техническое устройство

The rendering pipeline processes vectors mathematically in a strict linear sequence for every frame:
`[Local Space Setup] -> [Model-View Translation via Matrix] -> [Perspective Projection Correction] -> [Normal Mapping / Shading] -> [Polygon Edge Analysis & Fill] -> [Buffer Flush]`

✏️ **Polygon Filling Algorithm**: Uses structured multi-line edge tracking buffers (`left_x`, `right_x`, `left_light`, `right_light`) to scanline-fill triangles/quads while interpolating light gradients linearly.

🤔 **W-Clipping Mitigation**: Implements an implicit division block checking against zero/identity coordinates (`invW = 1 / w_out`) to guarantee seamless projection matrix calculation.

⚡ **Performance**: Highly optimized memory usage and cache locality. Runs on **multiple** cores to increase speed and general FPS of the program.

---

### ⌨️ Interactive Controls / Управление

> `▲ / ▼` — Rotate scene around the X-axis (Pitch).
>
> `◀ / ▶` — Rotate scene around the Y-axis (Yaw).
>
> `H` - Toggle **UI** help menu.
>
> `UI Panel` - Makes life much easier, trust me. No more hard-coding objects.
>
> `+ / -` — Zoom camera closer or further away from the object center.

---

### 🚀 Compilation & Launch / Компиляция и запуск

Ensure you have `CMake` and a modern C++ compiler (`GCC`/`Clang`/`MinGW`) installed.

#### Linux

```bash
rm -rf build # if present
cmake -S . -B build
cmake --build build
./3D_renderer
```

#### Windows (PowerShell / MinGW)

```powershell
Remove-Item -Recurse -Force build #if present
cmake -G "MinGW Makefiles" -B build
cmake --build build
.\3D_renderer.exe
```

---

### 🔧 Playing around

> Generally, SceneObject:: methods are close to each other. To create your own stuff on the scene, do as followed:

  ```cpp
  scene.push_back(SceneObject::...)
  ```

> Where ... can be:

  ```cpp
  CreateBox(name, width, height, length, color); // color anywhere is optional, passed as hex: 0x...
  CreateCube(name, size, color); // a particular case of box where all edges are equal
  CreateSphere(name, radius, color);
  ParseOBJ(name, filepath, scale, color); // scale here means how big the object will be, if it appears too
                                          // small or too big. a hack? perhaps.
  ```

> Finally:

  ```cpp
  SceneObject::(...).setPosition({x, y, z}); // to change positions in space if you wish to move them around
  // ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ and this big thingy goes into scene.push_back()
  ```

> Possible cool stuff.

```cpp

  // fps tweaks
  mfb_set_target_fps(...); // simply changes fps lol
  const int WIDTH = 1280, HEIGHT = 960; // literally just change the resolution for fps boost

  // lighting
  const float ambient = 0.3f; // base brightness in shadows (0.0 = pitch black shadows)
  const float shiny = 128.0f; // highlight sharpness (lower = matte plastic, higher = glossy metal)

  // quality vs speed
  const int SHADOW_MAP_SIZE = 1024; // the higher, the cooler the shadows are

  // some colors
  int dot_wireframe_color = 0x000000; // edge and gridline colors. why would you want to change that?
  int floor_shadow_color = 0x505050; // projected ground shadows

  // Also try OpenMP stuff!

```

---

### 🌋 Future Roadmap

✅ Integration of a software **Z-Buffer** (Depth Buffer) to handle complex overlapping geometry or multi-object interactions.

✅ Expanding geometry formats to read and parse external `.obj` files natively.

✅ Implementing an optimized multi-threaded rasterizer split via openMP threads.

✅ Implement a UI to add/scale/move objects.

#### The roadmap has been completed! 🎆

---

### 📄 License

This project is licensed under the **GNU GPLv3** — free to fork, hack, break, and explore.

> *Note from the author:* Suffer my genius code! Designed to be deeply analyzed by anyone wishing to build their own custom shapes or fall down the rabbit hole of 3D computer graphics algorithms. 📐✨

### ⚡ Video Demo

Arch Linux (i5-12450H)

<img width="960" height="540" alt="linux_output" src="https://github.com/user-attachments/assets/fadb4f02-bdb6-40c3-b0ce-30c2371c2698" />

Windows 11 (Ryzen 5 5000U)

GIF Here.

#### Addendum on why no performance tests: the tests vary due to amount of objects on the screen, zooming in, rotating and custom .obj files. Though, it does look pretty, yes?

<img width="956" height="720" alt="pusheen" src="https://github.com/user-attachments/assets/2c2254e0-5d3a-4369-8c64-ceea7502b1b5" />

<sub> phat pusheene </sub>

<details>
<summary> 👴 Old performance (for those who stayed)</summary>

Только 1 ядро! / One core only!

Arch Linux (i5-12450H)
<img width="1920" height="1080" alt="output" src="https://github.com/user-attachments/assets/edc7a0a6-331b-4a41-a447-a0a2033276f8" />
(Max: ~16% CPU)

Windows 11 (Ryzen 5 5000U) (GIF heavily compresses the quality; it's actually much smoother, trust.)
<img width="960" height="541" alt="win11_output" src="https://github.com/user-attachments/assets/0c481ad6-947d-43ba-a4db-1b9436607b53" />
(Max ~5% CPU)
</details>
