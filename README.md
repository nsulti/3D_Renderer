# 3D Software Render Engine (Pure C++ & OOP / MiniFB)

A high-performance, multi-threaded 3D Software Graphics Engine built from scratch in pure C++17, bypassing modern graphics APIs like OpenGL, Vulkan, or DirectX.

The project features dynamic 3D rotations, perspective projection, scanline rasterization, soft PCF shadow mapping, an integrated Dear ImGui scene editor, and real-time *Blinn-Phong lighting* (ambient, diffuse, and specular reflections).

---

### ✨ Features / Возможности

1. **Pure Software Rasterization**: Custom implementation of *Bresenham's line algorithm* for wireframes and polygon edge profiling.
2. **Advanced Blinn-Phong Shading**: Real-time computation of vertex and face normals to calculate realistic specular highlights (`shiny = 128.0f`) and diffuse light attenuation.
3. **Custom Linear Algebra Pipeline**: Built-in 3D vector maths (`Vector3D` cross products, normalization, dot products) and a 4x4 Matrix operations system (`Matrix_4x4`) for scalable PVM (Projection-View-Model) transformations.
4. **Interactive Scene Editor (Dear ImGui)**: Spawn primitives (`Box`, `Cube`, `Sphere`, `Cylinder`, `Pyramid`), load external `.obj` models via native OS file dialogs (`tinyfiledialogs`), adjust transforms/colors/FOV/sun angles, and toggle grid or outlines in real time.
5. **Lightweight Framebuffer**: Utilizes `MiniFB` only as a fast, cross-platform bridge to display the image.
6. **Clean PNG Export**: One-click timestamped PNG rendering ('stb_image_write') that captures the pure 3D viewport without UI clutter.

---

### 🛠️ Architecture & Math Engine / Техническое устройство

The rendering pipeline processes vectors mathematically in a strict linear sequence for every frame:
`[Local Space Setup] -> [Model-View Translation via Matrix] -> [Perspective Projection Correction] -> [Normal Mapping / Shading] -> [Polygon Edge Analysis & Fill] -> [Buffer Flush]`

✏️ **Polygon Filling Algorithm**: Uses structured multi-line edge tracking buffers (`left_x`, `right_x`, `left_light`, `right_light`) to scanline-fill triangles/quads while interpolating light gradients linearly.

🤔 **W-Clipping Mitigation**: Implements an implicit division block checking against zero/identity coordinates (`invW = 1 / w_out`) to guarantee seamless projection matrix calculation.

⚡ **Performance**: Highly optimized memory usage and cache locality. Runs on **multiple** cores (thanks, **OpenMP**!) to increase speed and general FPS of the program.

---

### ⌨️ Interactive Controls / Управление

> `HOLD M1 + MOVE MOUSE` — Orbit camera around the scene (Pitch & Yaw).
>
> `MWHEELUP / MWHEELDOWN` (or `+ / -`) — Zoom camera closer or further away.
>
> `▲ / ▼ / ◀ / ▶` — Fine-tune camera Pitch and Yaw via keyboard.
>
> `H` — Toggle **Scene Controls UI** menu (hide it for clean viewing).
>
> `UI Panel` — Spawn/duplicate/delete objects, load `.obj` files, tweak lighting/FOV, toggle Grid/Outlines, and export clean PNG screenshots.

---

### 🚀 Compilation & Launch / Компиляция и запуск

Ensure you have `CMake` (3.15+), OpenMP support, and a modern C++17 compiler (`GCC`/`Clang`/`MinGW`) installed.

#### Linux

```bash
rm -rf build # if present
cmake -S . -B build
cmake --build build
./3D_renderer
```

*(Note: On Linux, `tinyfiledialogs` uses `zenity` or `kdialog` at runtime for the native `.obj` file picker.)*

#### Windows (PowerShell / MinGW)

```powershell
Remove-Item -Recurse -Force build #if present
cmake -G "MinGW Makefiles" -B build
cmake --build build
.\3D_renderer.exe
```

---

### 🔧 Playing around

> Generally, `SceneObject::` factory methods are grouped together. To hard-code your own objects into the starting scene, add them in `main()`...But genuinely, why would you do that??

```cpp
scene.push_back(SceneObject::...)
```

> Available builders:

```cpp
CreateBox(name, width, height, length, color); // color is optional, passed as hex: 0x...
CreateCube(name, size, color);                 // box with equal edges
CreateSphere(name, radius, color);             // bol
CreateCylinder(name, radius, height, color);
CreatePyramid(name, baseSize, height, color);
ParseOBJ(name, filepath, scale, color);        // auto-centers and grounds the mesh at y = 0
```

> Chainable modifiers:

```cpp
SceneObject::CreateCube("My Cube", 2.0f, 0x00AEFF)
    .setPosition({2.0f, 0.0f, -1.0f})
    .setSize(1.0f, 1.0f, 1.0f) // alternatively, .setSize(1.0f)
    .setName("hey, a new name!");
```

> Engine constants you can tweak at the top of `src/3D_renderer.cpp`:

```cpp
// fps & resolution tweaks
mfb_set_target_fps(24);                // target frame rate cap. poor cpu 
const int WIDTH = 1280, HEIGHT = 960;  // internal framebuffer resolution. the renderer should scale with changes

// lighting
const float ambient = 0.3f;            // base brightness in shadows (0.0 = pitch black)
const float shiny = 128.0f;            // specular highlight sharpness

// quality vs speed
const int SHADOW_MAP_SIZE = 1024;      // shadow map resolution. oof cpu its gonna hurt

// colors
int dot_wireframe_color = 0x000000;    // edge outlines and floor grid lines
int floor_shadow_color = 0x505050;     // projected ground shadows
```

---

### 🌋 Future Roadmap

✅ Integration of a software **Z-Buffer** (Depth Buffer) for complex overlapping geometry.

✅ Native `.obj` file parsing with automatic normalization, grounding, and OS file picker.

✅ Multi-threaded rasterizer and UI compositing via **OpenMP**.

✅ Full **Dear ImGui** scene editor with live transforms, primitives, and PNG screenshot export.

### The roadmap has been completed! 🎆

---

### 📄 License

This project is licensed under the **GNU GPLv3** — free to fork, hack, break, and explore.

> *Note from the author:* Designed to be deeply analyzed by anyone wishing to build their own custom shapes or fall down the rabbit hole of 3D computer graphics algorithms. 📐✨

### ⚡ UI & Render Screenshots

<img width="1274" height="948" alt="image_37da6771dd49721c" src="https://github.com/user-attachments/assets/6b632f8e-8864-4e54-bb50-79031d08f640" />

#### Empty scene

<img width="1253" height="950" alt="image_afc705b481964dea" src="https://github.com/user-attachments/assets/d95b8fdd-7446-480a-a803-444add9fe564" />

#### Pusheen, outline, no render screenshot

<img width="1280" height="960" alt="render_20261211_221913" src="https://github.com/user-attachments/assets/972b8790-ccbc-45b2-b92b-d165bfd2c642" />

#### Pusheen, colored, render screenshot. (Removes UI & Outlines. Removing grid is up to user.)

**A small optimization: for big poly objects turn off outline mode. You won't regret it.**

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
