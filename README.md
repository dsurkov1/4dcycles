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
- **Custom & C4D-Native Shader Nodes:**
  - **Maxon Noise:** Native Cinema 4D noise generator inside the Cycles node space with C4D-compatible parameters.
  - **Attribute & MoGraph Data:** Read mesh/point/MoGraph attributes (color, UVs, MoGraph cloner/effector data) directly in shaders.
  - **Color Correction:** Dedicated artist-friendly node for fast saturation, contrast, gamma, gain/lift, and hue adjustments without chaining multiple math nodes.
  - **Bump Blender, TriPlanar, Shader Switch & Incandescent:** Multi-layer bump blending, seamless tri-planar projection without UVs, fast shader A/B switching, and incandescent shading.
  - **Latest Cycles 5.3 Nodes:** Ray Portal BSDF, Metallic BSDF, Principled Hair BSDF, Gabor Texture, Radial Tiling, Raycast, Scene Time, OSL Script.
- **WinUI 3 Installer & Auto-Updater:** Self-extracting Windows installer with backup/restore rollback (up to 5 snapshots) and built-in update downloader.

### Supported Cinema 4D Integrations
- **Render Backends:** CPU, NVIDIA CUDA, NVIDIA OptiX (Windows x64); Apple Metal & CPU (macOS arm64, in active testing).
- **Cinema 4D Node Material Space (`Cycles`):**
  - *Surface & Hair:* Principled BSDF, Diffuse, Glossy, Metallic, Glass, Refraction, Translucent, Sheen, Toon, Ray Portal, Subsurface Scattering, Emission, Incandescent, Holdout, Hair BSDF, Principled Hair BSDF, Mix/Add Shader, Shader Switch.
  - *Volumes:* Principled Volume, Absorption Volume, Scatter Volume, Volume Coefficients.
  - *Textures & Utilities:* Maxon Noise, Color Correction, Attribute, User Data, MoGraph Data, TriPlanar, Bump Blender, Image Texture, Environment, Sky Texture, Noise, Voronoi, Wave, Brick, Checker, Magic, Gabor, White Noise, OSL Script, Ambient Occlusion, Bevel, Bump / Normal Map, Displacement & Vector Displacement, RGB/Float/Vector Curves, Ramp, Light Path, Object Info, Camera Info, AOV Output.
- **Lights & Environment:** Area, Spot, Point, Infinite/Sun, Dome Light (HDRI + orientation), Sky Object, IES Profiles, Mesh Lights, Light Groups, and Light Linking (Include/Exclude).
- **Cameras & Motion:** Native C4D Camera + Cycles Camera Tag (Depth of Field, Focus Picker, Motion Blur, custom projections), Transform & Deformation Motion Blur.
- **Geometry, MoGraph & Volumes:** Polygon meshes, Subdivision, Cloner / Matrix shared-geometry instancing, Hair & Curves, Point Clouds, OpenVDB Volumes & Fog Object, Insydium Particles.
- **AOVs, Color & Denoising:** Multi-pass AOVs, Cryptomatte, OpenColorIO (OCIO), EXR output, Adaptive Sampling, OptiX Denoiser & OpenImageDenoise.

### How to Export Support Logs (Bug Reports)
If you hit a crash, missing frame, or shader issue:
1. In Cinema 4D, open the Command Manager (`Shift + C`) and search for **`Collect Cycles Support Logs`**.
2. A diagnostic archive `Cycles-support-YYYYMMDD-HHMMSS-xxxxxxxx.zip` will be created on your **Desktop** (it collects logs, build info, and GPU/display telemetry — no `.c4d` scenes or textures are included).
3. Send the `.zip` archive along with your Cinema 4D version, GPU model, and reproduction steps to **[feedback@4dcycles.pro](mailto:feedback@4dcycles.pro)** or attach it to a new **[GitHub Issue](https://github.com/dsurkov1/4dcycles/issues)**.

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
- **Новые и нативные ноды Cinema 4D в Cycles:**
  - **Maxon Noise:** нативный генератор шумов Cinema 4D прямо в нодовом пространстве Cycles.
  - **Attribute и MoGraph Data:** чтение пользовательских атрибутов геометрии и данных MoGraph (клонеры, эффекторы, цвета) напрямую в шейдерах.
  - **Color Correction:** отдельная удобная нода цветокоррекции (насыщенность, контраст, гамма, оттенок и др.) без сборки цепочки из десятка математических нод.
  - **Bump Blender, TriPlanar, Shader Switch, Incandescent:** смешивание нескольких слоёв бампа, трипланарная проекция без UV, быстрое переключение шейдеров и нода накаливания.
  - **Актуальные ноды Cycles 5.3:** Ray Portal BSDF, Metallic BSDF, Principled Hair BSDF, Gabor Texture, Radial Tiling, Raycast, Scene Time, OSL Script.
- **Установщик WinUI 3 и автообновление:** Самораспаковывающийся установщик с бэкапом и откатом до 5 предыдущих версий и встроенным обновлением из плагина.

### Поддерживаемые интеграции Cinema 4D
- **Бэкенды рендера:** CPU, NVIDIA CUDA, NVIDIA OptiX (Windows x64); Apple Metal и CPU (macOS arm64, в тестировании).
- **Нодовое пространство материалов (`Cycles`):**
  - *Поверхности и волосы:* Principled BSDF, Diffuse, Glossy, Metallic, Glass, Refraction, Translucent, Sheen, Toon, Ray Portal, Subsurface Scattering, Emission, Incandescent, Holdout, Hair BSDF, Principled Hair BSDF, Mix/Add Shader, Shader Switch.
  - *Объёмы:* Principled Volume, Absorption Volume, Scatter Volume, Volume Coefficients.
  - *Текстуры и утилиты:* Maxon Noise, Color Correction, Attribute, User Data, MoGraph Data, TriPlanar, Bump Blender, Image Texture, Environment, Sky Texture, Noise, Voronoi, Wave, Brick, Checker, Magic, Gabor, White Noise, OSL Script, Ambient Occlusion, Bevel, Bump / Normal Map, Displacement & Vector Displacement, кривые (RGB/Float/Vector Curves), Ramp, Light Path, Object Info, Camera Info, AOV Output.
- **Свет и окружение:** Area, Spot, Point, Infinite/Sun, Dome Light (HDRI и ориентация), Sky Object, IES-профили, Mesh-источники света, Light Groups и Light Linking (включение/исключение объектов).
- **Камеры и Motion Blur:** Стандартная камера Cinema 4D + Cycles Camera Tag (глубина резкости, выбор фокуса, проекции), Transform и Deformation Motion Blur.
- **Геометрия, MoGraph и объёмы:** Полигональные меши, Subdivision, инстансинг MoGraph Cloner / Matrix, Hair и кривые, облака точек, OpenVDB-объёмы и Fog Object, частицы Insydium.
- **Пассы, цвет и денойз:** Многоканальные AOV-пассы, Cryptomatte, OpenColorIO (OCIO), сохранение EXR, Adaptive Sampling, денойзеры OptiX и OpenImageDenoise.

### Как выгрузить логи для баг-репорта
Если возник вылет, проблема с Live Viewer или шейдером:
1. В Cinema 4D откройте поиск команд (`Shift + C`) и найдите **`Collect Cycles Support Logs`**.
2. На **Рабочем столе** создастся архив `Cycles-support-YYYYMMDD-HHMMSS-xxxxxxxx.zip` (внутри только логи, версия сборки и телеметрия GPU/дисплея — сцены `.c4d` и текстуры в архив не попадают).
3. Пришлите этот `.zip` (вместе с версией Cinema 4D, моделью видеокарты и описанием шагов) на **[feedback@4dcycles.pro](mailto:feedback@4dcycles.pro)** или прикрепите к **[GitHub Issue](https://github.com/dsurkov1/4dcycles/issues)**.
