<p align="center"><img src="meshvela.png" width="82" alt="Meshvela"></p>
<h1 align="center">Meshvela</h1>
<p align="center"><strong>Color thumbnails for 3D models in Windows Explorer</strong></p>
<p align="center">Windows x64 · 2.0.2 · Rust · Russian interface</p>
<p align="center"><strong><a href="https://github.com/avardgcz727-netizen/meshvela/releases/download/v2.0.2/Meshvela.exe">Download Meshvela.exe · 13.3 MiB</a></strong>　 · 　<a href="Meshvela-2.0.2.pptx">Slides and tests in Russian</a>　 · 　<a href="README.md">Русский</a></p>

<p align="center">
<img src="thumb-glb.png" width="15%" alt="GLB"> <img src="thumb-obj.png" width="15%" alt="OBJ"> <img src="thumb-stl.png" width="15%" alt="STL"> <img src="thumb-gltf.png" width="15%" alt="GLTF"> <img src="thumb-ply.png" width="15%" alt="PLY"> <img src="thumb-3mf.png" width="15%" alt="3MF">
</p>

Pick out a model by its shape in Windows Explorer. Double-click to inspect it, then use **←** and **→** to compare models in the same folder. Drag a directory into the app and turn on **Все подпапки** to browse the entire folder tree. Search by name, filter by format or sort by size.

**GLB · glTF · OBJ · STL · PLY · FBX · 3MF**

![Meshvela gallery with six example models and format filters](gallery.png)

## Quick start

1. Save **Meshvela.exe** in a permanent location and launch it. Six sample models are included.
2. For optional thumbnails, select **Проводник Windows → Подключить**. Enable thumbnails in Explorer and switch to large icons. This installs a per-user library and replaces the thumbnail handlers for the seven formats. **Вернуть прежние** restores the previous handlers.
3. To open a model by double-clicking, select **Выбрать форматы в Windows** and choose your extensions in Default Apps. Repeat if you move the EXE.

## Inspect a model

Use the left mouse button to rotate, the right to pan and the wheel to zoom. Press **1**, **2** or **3** for front, top or right views. **R** resets the view. Press **Tab** to toggle lighting controls or **Esc** to return to the gallery. **Delete** asks before moving a model to the Recycle Bin.

![Textured model with studio lighting controls](viewer.png)

## Performance and limits

Windows delivered all 16 thumbnails across two passes over eight models with version 2.0.2. A 634 MiB STL took 29.22 seconds and 0.11 seconds on successive forced rebuilds. The [slides](Meshvela-2.0.2.pptx) also cover a separate 33-model test of 2.0.1. Screenshots show the built-in examples in 2.0.0. Version 2.0.2 adds Explorer settings inside the gallery.

Windows x64 and OpenGL 3.3 are required. The file limit is 1,152 MiB. Complex meshes can lose fine detail or materials in previews. Keep textures and binary buffers alongside the model. Explorer may lack access to external files such as glTF buffers.

Meshvela runs locally without an account or activation. This unsigned, closed-source build is free to use, including for commercial work.

[License](LICENSE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
