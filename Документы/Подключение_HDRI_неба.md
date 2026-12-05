# Подключение HDRI-неба в Unreal Engine

Дата: 05.12.2026. Применимость: обычные и VR-сцены, проверено чтением параметров в Archaeopark VR, UE 5.8, Desktop Forward/XR. Визуально облака отображаются; устранение чёрного горизонта и стоимость в VR ещё не подтверждены. Это инструкция воспроизводимого подключения видимого неба, а не HDRI Backdrop с дополнительным освещением.

## 1. Подготовка
- Скачать панораму HDRI в формате .hdr. Для дневного неба без чужого ландшафта выбрана [Sunflowers (Pure Sky), Poly Haven](https://polyhaven.com/a/sunflowers_puresky), CC0. Основной исходник 8K, запасной 4K для сравнения. 8K — размер исходной панорамы, не гарантированное разрешение каждой грани TextureCube в движке.
- Создать Content/00_HDRI и импортировать HDRI через Content Browser. В данном проекте путь /Game/00_HDRI/sunflowers_puresky_8k, тип TextureCube, Compression Settings=HDR Compressed (TC_HDR_Compressed), sRGB=false, Max Texture Size=0. Проверить тип, фактические размеры, мипы и память в Texture Editor.
- Сохранять исходное Sky Atmosphere, Directional Light, Sky Light; на первом этапе их не изменять. В Archaeopark объёмные облака уже были выключены. Не считать это обязательным для всех проектов.

## 2. Материал
Создать Material M_Archaeopark_Sky в /Game/00_HDRI:
- Material Domain=Surface, Blend Mode=Opaque, Shading Model=Unlit, Two Sided=true, Is Sky=true.
- CameraVectorWS → Multiply (B=-1) → UVs узла TextureSampleParameterCube.
- TextureSampleParameterCube: Parameter Name=SkyTexture, Texture=sunflowers_puresky_8k, Sampler Type=Linear Color. Выход RGB → Emissive Color.
- CameraVectorWS направлен от пикселя к камере, поэтому знак инвертирован для направления взгляда. Использование направления вместо обычных UV уменьшает параллакс неба при перемещении. Небо в обоих глазах проверить непосредственно в VR.
- Скомпилировать и проверить результат. Для последующего выбора текстур удобно создать Material Instance; в текущей реализации параметр пока меняли в самом материале. При необходимости добавить множитель яркости или поворот направления выборки вокруг вертикальной оси. В данном материале эти дополнительные узлы ещё не созданы.

## 3. Купол
- Разместить Static Mesh /Engine/EngineSky/SM_SkySphere; назначить материал на слот 0 только у нового компонента, не менять исходный ассет меша.
- Масштаб и положение выбрать по границам сцены. В Archaeopark: Archaeopark_Sky_Dome (StaticMeshActor_31), центр (-6060, 11480, 0) см, масштаб (30,30,30), радиус 122880 см. Эти числа не универсальны.
- Mobility=Movable; Cast Shadow=false; Collision Preset=NoCollision; Generate Overlap Events=false; Can Ever Affect Navigation=false; Affect Distance Field Lighting=false. Не добавлять Tick, анимацию или постоянный захват сцены.
- Проверить изображение со всех необходимых точек. Сфера не должна пересекать игровую зону. Солнце и отражения согласовать отдельно: HDRI как видимый фон не заменяет Directional Light. Если Sky Light использует Captured Scene, для отражения обновлённого неба может потребоваться разовый Recapture; постоянный захват не нужен по умолчанию.

## 4. Чёрный горизонт
Is Sky исключает воздушную перспективу Sky Atmosphere для материала неба, но Exponential Height Fog всё равно может влиять на него. Возможны несколько причин: собственная тёмная нижняя полусфера HDRI, цвет/плотность тумана, экспозиция, геометрия и граница ландшафта.
- Сначала выключить только видимость Height Fog и посмотреть тот же ракурс; не удалять актор.
- Если чернота исчезла, настроить подходящий цвет рассеивания и непрозрачность/плотность, при необходимости Fog Cutoff Distance (он исключает влияние тумана за указанной дистанцией); менять по одному параметру, сверять картинку. Не подставлять произвольные универсальные числа.
- Если осталась, проверить TextureCube в просмотрщике, направление выборки и нижнюю полусферу. Возможный вариант — заполнение горизонта подходящим цветом или плавное смешивание нижней полусферы в материале. Не считать эти варианты уже применёнными.
- В Archaeopark обнаружено: HeightFogComponent0 bVisible=true, fogDensity=0.02, fogHeightFalloff=0.2, fogMaxOpacity=1, fogInscatteringLuminance=(0,0,0,1), directionalInscatteringLuminance=(0,0,0,1), startDistance=0, fogCutoffDistance=0, bEnableVolumetricFog=false, inscatteringColorCubemap=None, skyLightCaptureAffectsHeightFogStrength=0. Временно изменён только bVisible=false; чтение подтвердило. Результат ещё оценивает владелец. Откат: bVisible=true.

## 5. Производительность и откат
Сравнивать один и тот же ракурс в редакторе или VR при одинаковом разрешении/экспозиции: купол виден / скрыт, затем 8K / 4K. Записывать Game, Draw, GPU Time, Draw Calls, VRAM, FPS. Не обещать бесплатное небо: текстура, заполнение экрана, шейдер и разрешение имеют цену.
Первый скриншот с Sunflowers 8K, другой ракурс, до отключения тумана: 71,16 FPS, Frame 13,96 мс, Game 14,04 мс, Draw 3,88 мс, RHI 2,27 мс, GPU 2,53 мс, VRAM 2,82/7,08 ГБ, Draws 837, Prims 167,0 тыс., RenderRes 100% (1785×858). Владелец наблюдает небольшое падение FPS; сравнение с прежними ракурсами не доказывает стоимость HDRI. В VR не проверено.
Откат купола: скрыть/удалить только Archaeopark_Sky_Dome, вернуть SkyTexture на Skies_2 при необходимости. Исходные световые акторы и текстуры сохранены. Уровень автоматически не сохранён помощником.
