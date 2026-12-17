# 4DCycles — Cycles Render Engine for Cinema 4D

[English](#english) | [Русский](#русский)

---

<a name="english"></a>
## English

**4DCycles** is a native **Cycles 5.3** render engine plugin for **Maxon Cinema 4D** (Windows x64 Open Beta), featuring a GPU-accelerated Live Viewer, native Cinema 4D Node Material integration, and built-in Redshift material conversion.

- **Get an Open Beta Key:** [get.4dcycles.pro](https://get.4dcycles.pro)
- **Feedback & Bug Reports:** [feedback@4dcycles.pro](mailto:feedback@4dcycles.pro) · [GitHub Issues](https://github.com/dsurkov1/4dcycles/issues)

### Key Differences & Additions vs. Vanilla Cycles
- **GPU-Accelerated Live Viewer:** Dockable interactive viewport with focus picker and instant updates when editing cameras, lights, and materials.
- **Redshift Material & Scene Conversion:** Built-in conversion tools to translate Redshift materials and shader graphs into native Cycles node graphs.
- **Custom & C4D-Native Shader Nodes:**
  - **Maxon Noise:** Native Cinema 4D noise generator inside the Cycles node space with C4D-compatible parameters.
  - **Attribute & MoGraph Data:** Read mesh/point/MoGraph attributes (color, UVs, MoGraph cloner/effector data, Vertex Maps, Cinema User Data, Particles) directly in shaders.
  - **Color Correction:** Dedicated artist-friendly node for fast saturation, contrast, gamma, gain/lift, and hue adjustments without chaining multiple math nodes.
  - **Bump Blender, TriPlanar, Shader Switch & Incandescent:** Multi-layer bump blending, seamless tri-planar projection without UVs, fast shader A/B switching, and incandescent shading.
  - **Latest Cycles 5.3 Nodes:** Ray Portal BSDF, Metallic BSDF, Principled Hair BSDF, Gabor Texture, Radial Tiling, Raycast, Scene Time, OSL Script.
- **WinUI 3 Installer & Auto-Updater:** Self-extracting Windows installer with backup/restore rollback (up to 5 snapshots) and built-in update downloader.

### Supported Cinema 4D Integrations
- **Render Backends (Windows x64):** CPU, NVIDIA CUDA, NVIDIA OptiX.
- **Cinema 4D Node Material Space (`Cycles`):**
  - *Surface & Hair:* Principled BSDF, Diffuse, Glossy, Metallic, Glass, Refraction, Translucent, Sheen, Toon, Ray Portal, Subsurface Scattering, Emission, Incandescent, Holdout, Hair BSDF, Principled Hair BSDF, Mix/Add Shader, Shader Switch.
  - *Volumes:* Principled Volume, Absorption Volume, Scatter Volume, Volume Coefficients.
  - *Textures & Utilities:* Maxon Noise, Color Correction, Attribute, User Data, MoGraph Data, TriPlanar, Bump Blender, Image Texture, Environment, Sky Texture, Noise, Voronoi, Wave, Brick, Checker, Magic, Gabor, White Noise, OSL Script, Ambient Occlusion, Bevel, Bump / Normal Map, Displacement & Vector Displacement, RGB/Float/Vector Curves, Ramp, Light Path, Object Info, Camera Info, AOV Output.
- **Lights & Environment:** Area, Spot, Point, Infinite/Sun, Dome Light (HDRI + orientation), Sky Object, IES Profiles, Mesh Lights, Light Groups, and Light Linking (Include/Exclude).
- **Cameras & Motion:** Native C4D Camera + Cycles Camera Tag (Depth of Field, Focus Picker, Motion Blur, custom projections), Transform & Deformation Motion Blur.
- **Geometry, MoGraph & Volumes:** Polygon meshes, Subdivision, Cloner / Matrix / Fracture / Voronoi Fracture / MoText / PolyFX / MoExtrude / Multi-Instance, Hair & Curves, Point Clouds, OpenVDB Volumes & Fog Object, Insydium Particles.
- **AOVs, Color & Denoising:** Multi-pass AOVs, Cryptomatte, OpenColorIO (OCIO), EXR output, Adaptive Sampling, OptiX Denoiser & OpenImageDenoise.

### Reading MoGraph & Cinema 4D Attributes (`Attribute` Node)
You can drive any shader parameter from MoGraph, Vertex Maps, Cinema 4D User Data, or Particles using the **`Attribute`** node (or the dedicated **`MoGraph Data`** / **`User Data`** nodes):

1. **MoGraph Generators** *(Cloner, Matrix, Fracture, Voronoi Fracture, MoText, PolyFX, MoExtrude, Multi-Instance)*:
   - Add an **`Attribute`** node, set **Type** to `Object` (or `Instancer`), and pick a preset from the **MoGraph Preset** dropdown or type the exact name into **Name**:
     - `MoGraph Color` → *Color* output (clone / effector color)
     - `MoGraph Weight` → *Fac* (effector weight)
     - `MoGraph Index` → *Fac* (integer clone index)
     - `MoGraph Index Ratio` → *Fac* (`0..1` normalized index)
     - `MoGraph Random` → *Fac* (per-clone random value)
     - `MoGraph Falloff` → *Fac* (effector falloff)
     - `MoGraph Time` → *Fac* (time offset)
     - `MoGraph Clone` → *Fac*
     - `MoGraph Alt Index` → *Fac*
     - `MoGraph UVW` → *Vector*
     - `MoGraph Size` → *Vector*
2. **MoGraph Selection & MoGraph Weightmap Tags:**
   - Set **Type** to `Object` and enter the **exact tag name** from the Object Manager into **Name**.
3. **Vertex Maps & Vertex Color Tags:**
   - Set **Type** to `Geometry` and enter the **exact Vertex Map / Vertex Color tag name** into **Name**.
4. **Cinema 4D User Data:**
   - Set **Type** to `Object` and enter the **exact User Data field name** into **Name**.
5. **Particles (Insydium / X-Particles & C4D Particles):**
   - Set **Type** to `Geometry` and use: `XP Particle Color` (`color`, `Cd`), `XP Particle Age` (`age`), `XP Particle Age Ratio` (`age_ratio`), `XP Particle Velocity` (`velocity`), `XP Particle Radius` (`radius`), `XP Particle Spin` (`spin`).

### How to Export Support Logs (Bug Reports)
If you hit a crash, missing frame, or shader issue:
1. In Cinema 4D, open the Command Manager (`Shift + C`) and search for **`Collect Cycles Support Logs`**.
2. A diagnostic archive `Cycles-support-YYYYMMDD-HHMMSS-xxxxxxxx.zip` will be created on your **Desktop** (it collects logs, build info, and GPU telemetry — no `.c4d` scenes or textures are included).
3. Send the `.zip` archive along with your Cinema 4D version, GPU model, and reproduction steps to **[feedback@4dcycles.pro](mailto:feedback@4dcycles.pro)** or attach it to a new **[GitHub Issue](https://github.com/dsurkov1/4dcycles/issues)**.

---

<a name="русский"></a>
## Русский

**4DCycles** — нативный рендер-движок **Cycles 5.3** для **Maxon Cinema 4D** (Windows x64 Open Beta) с аппаратным Live Viewer, полной поддержкой нодовых материалов Cinema 4D и встроенной конвертацией материалов из Redshift.

- **Получить ключ Open Beta:** [get.4dcycles.pro](https://get.4dcycles.pro)
- **Обратная связь и баг-репорты:** [feedback@4dcycles.pro](mailto:feedback@4dcycles.pro) · [GitHub Issues](https://github.com/dsurkov1/4dcycles/issues)

### Отличия и фичи по сравнению с оригинальным Cycles
- **Быстрый Live Viewer:** Встраиваемое в интерфейс Cinema 4D окно интерактивного рендера с пипеткой фокуса и мгновенным откликом на правки камеры, света и материалов.
- **Конвертер материалов Redshift → Cycles:** Встроенные команды для переноса материалов и шейдерных графов Redshift в ноды Cycles.
- **Новые и нативные ноды Cinema 4D в Cycles:**
  - **Maxon Noise:** нативный генератор шумов Cinema 4D прямо в нодовом пространстве Cycles.
  - **Attribute и MoGraph Data:** чтение атрибутов MoGraph, Vertex Map, User Data и частиц напрямую в шейдерах.
  - **Color Correction:** отдельная удобная нода цветокоррекции (насыщенность, контраст, гамма, оттенок и др.) без сборки цепочки из десятка математических нод.
  - **Bump Blender, TriPlanar, Shader Switch, Incandescent:** смешивание нескольких слоёв бампа, трипланарная проекция без UV, быстрое переключение шейдеров и нода накаливания.
  - **Актуальные ноды Cycles 5.3:** Ray Portal BSDF, Metallic BSDF, Principled Hair BSDF, Gabor Texture, Radial Tiling, Raycast, Scene Time, OSL Script.
- **Установщик WinUI 3 и автообновление:** Самораспаковывающийся установщик с бэкапом и откатом до 5 предыдущих версий и встроенным обновлением из плагина.

### Поддерживаемые интеграции Cinema 4D
- **Бэкенды рендера (Windows x64):** CPU, NVIDIA CUDA, NVIDIA OptiX.
- **Нодовое пространство материалов (`Cycles`):**
  - *Поверхности и волосы:* Principled BSDF, Diffuse, Glossy, Metallic, Glass, Refraction, Translucent, Sheen, Toon, Ray Portal, Subsurface Scattering, Emission, Incandescent, Holdout, Hair BSDF, Principled Hair BSDF, Mix/Add Shader, Shader Switch.
  - *Объёмы:* Principled Volume, Absorption Volume, Scatter Volume, Volume Coefficients.
  - *Текстуры и утилиты:* Maxon Noise, Color Correction, Attribute, User Data, MoGraph Data, TriPlanar, Bump Blender, Image Texture, Environment, Sky Texture, Noise, Voronoi, Wave, Brick, Checker, Magic, Gabor, White Noise, OSL Script, Ambient Occlusion, Bevel, Bump / Normal Map, Displacement & Vector Displacement, кривые (RGB/Float/Vector Curves), Ramp, Light Path, Object Info, Camera Info, AOV Output.
- **Свет и окружение:** Area, Spot, Point, Infinite/Sun, Dome Light (HDRI и ориентация), Sky Object, IES-профили, Mesh-источники света, Light Groups и Light Linking (включение/исключение объектов).
- **Камеры и Motion Blur:** Стандартная камера Cinema 4D + Cycles Camera Tag (глубина резкости, выбор фокуса, проекции), Transform и Deformation Motion Blur.
- **Геометрия, MoGraph и объёмы:** Полигональные меши, Subdivision, Cloner / Matrix / Fracture / Voronoi Fracture / MoText / PolyFX / MoExtrude / Multi-Instance, Hair и кривые, облака точек, OpenVDB-объёмы и Fog Object, частицы Insydium.
- **Пассы, цвет и денойз:** Многоканальные AOV-пассы, Cryptomatte, OpenColorIO (OCIO), сохранение EXR, Adaptive Sampling, денойзеры OptiX и OpenImageDenoise.

### Как получать атрибуты MoGraph и Cinema 4D через ноду `Attribute`
Любой параметр шейдера можно привязать к данным MoGraph, Vertex Map, User Data или частиц через ноду **`Attribute`** (либо через отдельные ноды **`MoGraph Data`** и **`User Data`**):

1. **MoGraph-генераторы** *(Cloner, Matrix, Fracture, Voronoi Fracture, MoText, PolyFX, MoExtrude, Multi-Instance)*:
   - Добавьте ноду **`Attribute`**, выберите **Type** = `Object` (или `Instancer`) и выберите готовый вариант в списке **MoGraph Preset** либо впишите имя вручную в поле **Name**:
     - `MoGraph Color` → выход *Color* (цвет клона / эффектора)
     - `MoGraph Weight` → выход *Fac* (вес эффектора)
     - `MoGraph Index` → выход *Fac* (индекс клона)
     - `MoGraph Index Ratio` → выход *Fac* (нормализованный индекс `0..1`)
     - `MoGraph Random` → выход *Fac* (случайное значение на клон)
     - `MoGraph Falloff` → выход *Fac* (спад эффектора)
     - `MoGraph Time` → выход *Fac* (сдвиг по времени)
     - `MoGraph Clone` → выход *Fac*
     - `MoGraph Alt Index` → выход *Fac*
     - `MoGraph UVW` → выход *Vector*
     - `MoGraph Size` → выход *Vector*
2. **Теги MoGraph Selection и MoGraph Weightmap:**
   - Поставьте **Type** = `Object` и впишите в **Name** **точное имя тега** из Object Manager.
3. **Vertex Map и Vertex Color:**
   - Поставьте **Type** = `Geometry` и впишите в **Name** **точное имя тега** Vertex Map / Vertex Color.
4. **Cinema 4D User Data:**
   - Поставьте **Type** = `Object` и впишите в **Name** **точное название поля User Data** на объекте.
5. **Частицы (Insydium / X-Particles и C4D Particles):**
   - Поставьте **Type** = `Geometry` и используйте имена: `XP Particle Color` (`color`, `Cd`), `XP Particle Age` (`age`), `XP Particle Age Ratio` (`age_ratio`), `XP Particle Velocity` (`velocity`), `XP Particle Radius` (`radius`), `XP Particle Spin` (`spin`).

### Как выгрузить логи для баг-репорта
Если возник вылет, проблема с Live Viewer или шейдером:
1. В Cinema 4D откройте поиск команд (`Shift + C`) и найдите **`Collect Cycles Support Logs`**.
2. На **Рабочем столе** создастся архив `Cycles-support-YYYYMMDD-HHMMSS-xxxxxxxx.zip` (внутри только логи, версия сборки и телеметрия GPU — сцены `.c4d` и текстуры в архив не попадают).
3. Пришлите этот `.zip` (вместе с версией Cinema 4D, моделью видеокарты и описанием шагов) на **[feedback@4dcycles.pro](mailto:feedback@4dcycles.pro)** или прикрепите к **[GitHub Issue](https://github.com/dsurkov1/4dcycles/issues)**.
