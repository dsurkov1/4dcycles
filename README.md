# 4DCycles — Cycles Render Engine for Cinema 4D

[English](#english) | [Русский](#русский)

---

<a name="english"></a>
## English

**4DCycles** is a native **Cycles 5.3** render engine plugin for **Maxon Cinema 4D** (Open Beta), featuring an isolated out-of-process render worker, a GPU-accelerated Live Viewer, native Cinema 4D Node Material integration, and built-in Redshift material conversion.

- **Get an Open Beta Key:** [get.4dcycles.pro](https://get.4dcycles.pro)
- **Feedback & Bug Reports:** [feedback@4dcycles.pro](mailto:feedback@4dcycles.pro) · [GitHub Issues](https://github.com/dsurkov1/4dcycles/issues)

### Key Differences & Additions vs. Vanilla Cycles
- **Out-of-Process Render Worker (`cycles_c4d_worker`):** Rendering runs in a dedicated isolated process with binary shared-memory scene transfer, keeping Cinema 4D responsive and preventing render crashes from taking down your scene.
- **GPU-Accelerated Live Viewer:** Dockable interactive viewport with zero-copy GPU presentation (D3D11 shared surface on Windows, Metal on macOS), focus picker, and live scene/camera/material updates.
- **Redshift Material & Scene Conversion:** Built-in conversion tools to translate Redshift materials and shader graphs into native Cycles node graphs.
- **Native Maxon Noise & C4D Nodes:** Direct support for **Maxon Noise**, **MoGraph Data**, **TriPlanar**, **Color Correction**, **Bump Blender**, **Shader Switch**, and Cinema 4D curves/gradients inside the Cycles Node Space.
- **WinUI 3 Installer & Diagnostics:** Self-extracting Windows installer with backup/restore rollback (up to 5 snapshots), built-in auto-updater, and one-click `Collect Cycles Support Logs` diagnostic archive.

### Supported Cinema 4D Integrations
- **Render Backends:** CPU, NVIDIA CUDA, NVIDIA OptiX (Windows x64); Apple Metal & CPU (macOS arm64, in active testing).
- **Cinema 4D Node Material Space (`Cycles`):**
  - *Surface & Hair:* Principled BSDF, Diffuse, Glossy, Metallic, Glass, Refraction, Translucent, Sheen, Toon, Ray Portal, Subsurface Scattering, Emission, Incandescent, Holdout, Hair BSDF, Principled Hair BSDF, Mix/Add Shader.
  - *Volumes:* Principled Volume, Absorption Volume, Scatter Volume, Volume Coefficients.
  - *Textures & Utilities:* Image Texture, Environment, Sky Texture, Maxon Noise, Noise, Voronoi, Wave, Brick, Checker, Magic, Gabor, White Noise, OSL Script, TriPlanar, Ambient Occlusion, Bevel, Bump / Normal Map / Bump Blender, Displacement & Vector Displacement, Attribute, User Data, MoGraph Data, Light Path, Object Info, Camera Info, AOV Output.
- **Lights & Environment:** Area, Spot, Point, Infinite/Sun, Dome Light (HDRI + orientation), Sky Object, IES Profiles, Mesh Lights, Light Groups, and Light Linking (Include/Exclude).
- **Cameras & Motion:** Native C4D Camera + Cycles Camera Tag (Depth of Field, Focus Picker, Motion Blur, custom projections), Transform & Deformation Motion Blur.
- **Geometry, MoGraph & Volumes:** Polygon meshes, Subdivision, Cloner / Matrix shared-geometry instancing, Hair & Curves, Point Clouds, OpenVDB Volumes & Fog Object, Insydium Particles.
- **AOVs, Color & Denoising:** Multi-pass AOVs, Cryptomatte, OpenColorIO (OCIO), EXR output, Adaptive Sampling, OptiX Denoiser & OpenImageDenoise.

---

<a name="русский"></a>
## Русский

**4DCycles** — нативный рендер-движок **Cycles 5.3** для **Maxon Cinema 4D** (Open Beta) с изолированным рабочим процессом рендера, аппаратным Live Viewer, полной поддержкой нодовых материалов Cinema 4D и встроенной конвертацией материалов из Redshift.

- **Получить ключ Open Beta:** [get.4dcycles.pro](https://get.4dcycles.pro)
- **Обратная связь и баг-репорты:** [feedback@4dcycles.pro](mailto:feedback@4dcycles.pro) · [GitHub Issues](https://github.com/dsurkov1/4dcycles/issues)

### Отличия и фичи по сравнению с оригинальным Cycles
- **Изолированный процесс рендера (`cycles_c4d_worker`):** Рендер работает в отдельном процессе с передачей геометрии через shared memory — даже при ошибке драйвера или нехватке VRAM сама Cinema 4D не падает и сцена не теряется.
- **Быстрый Live Viewer:** Встраиваемое в интерфейс Cinema 4D окно интерактивного рендера с аппаратным выводом кадра (D3D11 shared surface на Windows, Metal на macOS), пипеткой фокуса и мгновенным откликом на правки камеры, света и материалов.
- **Конвертер материалов Redshift → Cycles:** Встроенные команды для переноса материалов и шейдерных графов Redshift в ноды Cycles.
- **Нативные ноды Cinema 4D внутри Cycles:** Поддержка **Maxon Noise**, **MoGraph Data**, **TriPlanar**, **Color Correction**, **Bump Blender**, **Shader Switch**, а также кривых и градиентов Cinema 4D.
- **Установщик WinUI 3 и диагностика:** Установщик с автоматическим бэкапом и откатом до 5 предыдущих версий, встроенное автообновление и команда `Collect Cycles Support Logs` для быстрой сборки логов в ZIP.

### Поддерживаемые интеграции Cinema 4D
- **Бэкенды рендера:** CPU, NVIDIA CUDA, NVIDIA OptiX (Windows x64); Apple Metal и CPU (macOS arm64, в тестировании).
- **Нодовое пространство материалов (`Cycles`):**
  - *Поверхности и волосы:* Principled BSDF, Diffuse, Glossy, Metallic, Glass, Refraction, Translucent, Sheen, Toon, Ray Portal, Subsurface Scattering, Emission, Incandescent, Holdout, Hair BSDF, Principled Hair BSDF, Mix/Add Shader.
  - *Объёмы:* Principled Volume, Absorption Volume, Scatter Volume, Volume Coefficients.
  - *Текстуры и утилиты:* Image Texture, Environment, Sky Texture, Maxon Noise, Noise, Voronoi, Wave, Brick, Checker, Magic, Gabor, White Noise, OSL Script, TriPlanar, Ambient Occlusion, Bevel, Bump / Normal Map / Bump Blender, Displacement & Vector Displacement, Attribute, User Data, MoGraph Data, Light Path, Object Info, Camera Info, AOV Output.
- **Свет и окружение:** Area, Spot, Point, Infinite/Sun, Dome Light (HDRI и ориентация), Sky Object, IES-профили, Mesh-источники света, Light Groups и Light Linking (включение/исключение объектов).
- **Камеры и Motion Blur:** Стандартная камера Cinema 4D + Cycles Camera Tag (глубина резкости, выбор фокуса, проекции), Transform и Deformation Motion Blur.
- **Геометрия, MoGraph и объёмы:** Полигональные меши, Subdivision, инстансинг MoGraph Cloner / Matrix, Hair и кривые, облака точек, OpenVDB-объёмы и Fog Object, частицы Insydium.
- **Пассы, цвет и денойз:** Многоканальные AOV-пассы, Cryptomatte, OpenColorIO (OCIO), сохранение EXR, Adaptive Sampling, денойзеры OptiX и OpenImageDenoise.
