# Открытые пространства PCVR в Unreal Engine — технический срез

Дата: 05.12.2026. Статус: RESEARCH COMPLETE (первичный обзор), LOCAL A/B NOT RUN. Универсальный справочник, применение к Archaeopark VR выделено отдельно. Источники: официальные руководства, интервью разработчиков, исследовательская статья, профессиональный технический блог и обсуждение сообщества. Не считать исследовательские кандидаты принятыми настройками проекта.

## 1. Что подтверждает практика реальных проектов

| Проект / источник | Что сообщают авторы | Урок и ограничения |
|---|---|---|
| Into the Radius 2 — [80 Level, интервью художника окружения, 2026](https://80.lv/articles/how-to-create-a-nostalgic-and-abandoned-environment-for-vr-survival-shooter), [обсуждение Epic Community](https://forums.unrealengine.com/t/abandoned-dacha-environment-vr-optimization-modular-workflow/2723307) | Запечённый свет, объединение фасадов и материалов, оптимизация модульных объектов и lightmaps. | Близкий кейс большого VR-мира. Художественная демонстрация Abandoned Dacha с Lumen — отдельный не-VR рендер, не конфигурация игры. |
| Balzi Rossi VR — [Applied Sciences 2024, 14(9), 3562](https://www.mdpi.com/2076-3417/14/9/3562) | Археологический комплекс и береговой ландшафт; Foliage, упрощённые LOD и билборды; Nanite для скал, World Partition, DLSS. Авторы сообщают до 72 FPS на Quest 2 через PCVR с DLSS Ultra Performance. | Особенно близкий предметный кейс. Не переносить FPS и числа полигонов на Archaeopark. Nanite/DLSS — иной рендер-путь; не основание мигрировать Forward. |
| Hubris — [интервью Cyborn, Epic, 2023](https://www.unrealengine.com/developer-interviews/hubris-is-a-graphically-gorgeous-vr-adventure?lang=en) | Lightmaps, volumetric light probes, Stationary Sun на улице, ограниченные динамические источники; заданная экспозиция по зонам вместо резких автоматических изменений. | Гибридное освещение и экспозиция особенно интересны для статического дневного парка. Отдельные методы теней разработчика не гарантированно работают в нашем Forward. |
| Metro Awakening — [интервью Vertigo, Epic, 2024](https://www.unrealengine.com/developer-interviews/ue5-powers-masterful-immersion-in-vr-game-metro-awakening) | GPU Lightmass, HLOD, динамические тени, ISM-декорации по платформам, Unreal Insights. PC/PS — Deferred, Quest — Forward. | Подтверждает гибридный подход и разделение профилей. Не открытый мир; другой PC-рендерер. |
| Gone Garden — [портфолио разработчика](https://modvisual.com/work/gone-garden-vr/) | Реконструкция исторического сада UE4: LOD, запекание, сокращение Draw Calls, простые шейдеры. | Близкий тип среды, но нет подробного воспроизводимого бенчмарка. |
| Landfall — [Epic tech blog, 2019](https://www.unrealengine.com/tech-blog/pushing-the-boundaries-of-mobile-vr-with-stunning-environments) | Дальние статические объекты объединены через HLOD. | Mobile VR, переносим принцип, не настройки. |
| RFVR — [Reddit, 2023](https://www.reddit.com/r/unrealengine/comments/14saq4m) | Автор комментария, представившийся разработчиком открытой VR-игры, выделяет Draw Calls, акторы, Tick, свет/тени и распределение дорогих операций по кадрам. | Доступен только поисковый фрагмент; не независимый benchmark, низкая уверенность. |

## 2. Совместимость и архитектура

Epic [XR Best Practices](https://dev.epicgames.com/documentation/en-us/unreal-engine/xr-best-practices-in-unreal-engine) рекомендует стартовый Forward, MSAA, Instanced Stereo. [Forward Shading](https://dev.epicgames.com/documentation/unreal-engine/forward-shading-renderer-in-unreal-engine) объясняет выборочное включение более дорогих возможностей материалов, предварительное освещение, reflection captures и ограничение перекрывающихся теневых источников. Приводит исторический пример Robo Recall (+22% на GTX 970 при Forward против Deferred) и тест MSAA вместо TAA (примерно +25% GPU frame time); не прогноз для нового проекта.

| Возможность | Для Desktop XR Forward | Решение |
|---|---|---|
| Instanced Stereo | Поддерживается | Проверить активность |
| MSAA | Рекомендуется специализированным XR/Forward руководством; общая таблица 5.9 противоречива | A/B 2x/4x, при необходимости TAA/FXAA; проверить реально используемый метод |
| Nanite/Lumen | Не в Forward | Не включать; отдельный Deferred/DX12 эксперимент только по отдельному согласованию |
| Virtual Shadow Maps | Не в Forward | Обычные Shadow Maps/CSM |
| Lightmass | Поддерживается при корректной конфигурации | Проверить Allow Static Lighting, Force No Precomputed Lighting, тип уровня/World Partition, lightmap UV, VRAM; GPU/CPU bake |
| Sky Atmosphere, Volumetric Clouds, Height/Volumetric Fog | В общей таблице 5.9 поддерживаются | Каждый эффект отдельно проверять в 5.8 и обоих глазах |
| Bloom Standard, Exposure | В общей таблице поддерживаются | Отдельный недорогой тест |
| SSR/SSAO/Contact Shadows | Forward guide указывает ограничения | Не строить профиль вокруг этих эффектов |
| LOD/HLOD, ISM/HISM, Cull Distance | Базовые механизмы | Приоритет |
| Foveated Rendering/VRS | Зависит от runtime, RHI, плагина и устройства | Проверять фактическую поддержку и периферическое качество |
| Motion Blur, DOF, Lens Flare | Не основной визуальный бюджет VR | Избегать/отдельно тестировать ради комфорта |

Источники: [матрица Desktop/XR](https://dev.epicgames.com/documentation/unreal-engine/supported-features-by-rendering-path-for-desktop-with-unreal-engine), [Nanite/Lumen for XR](https://dev.epicgames.com/documentation/ja-jp/unreal-engine/nanite-and-lumen-for-xr-in-unreal-engine) (найдена версия 5.8), [XR Performance Features](https://dev.epicgames.com/documentation/unreal-engine/xr-performance-features-in-unreal-engine). В общей матрице доступна версия 5.9, попытка открыть явно 5.8 не удалась. В ней MSAA для Desktop XR Forward обозначено N, хотя специализированные XR/Forward руководства рекомендуют MSAA; аналогично общее ограничение Nanite/XR не описывает экспериментальные DX12/Deferred режимы. Фактическая проверка в установленном 5.8 обязательна; никаких гарантий по спорным функциям.

## 3. Небо, солнце и атмосфера — кандидаты

A. Sky Atmosphere + дальний Unlit sky dome с Is Sky и текстурой облаков. Проверить корректные направление солнца и цвет, отсутствие двойного диска, швов, чёрного горизонта, отсутствие заметного параллакса/различия глаз. Не включать тени/коллизию купола. Is Sky исключает воздушную перспективу Sky Atmosphere для материала купола; отдельно проверять Height Fog. Альтернатива — полный HDR-панорамный купол плюс согласованный по направлению Directional Light и Sky Light cubemap. Не смешивать два независимых видимых неба без проверки композиции. Картинка облаков может быть статична или медленно анимирована недорогим материалом, без ложного обещания объёмности.

B. Sky Light: для фиксированного времени суток проверить captured scene/Specified Cubemap с отключённым постоянным Real Time Capture. Обновлять захват после изменения неба. Для физически правдоподобного цвета проверить HDR и экспозицию, не компенсировать ошибку отражения произвольным увеличением яркости.

C. Volumetric Cloud: контрольный A/B без облаков / купол / объёмные облака. В последнем варианте проверить простоту материала, число образцов трассировки, теневые карты вместо дополнительных трассировок, облачные тени и вклад Sky Light capture. Не применять кино-пресеты. Предлагаемый дополнительный GPU-бюджет купола/облаков около 1 мс только как стартовый ориентир, окончательно после baseline.

D. Туман: сначала дешёвый Exponential Height Fog, затем отдельно Volumetric Fog при достаточном бюджете. Проверять границы, дрожание, шлейфы, сетку и дальность. Локальные эффекты/геометрические лучи как альтернативный эксперимент, в обоих глазах, с учётом прозрачности/overdraw. Не обещать аналог физического объёмного рассеивания.

E. Bloom: отдельная диагностика PPV enabled/unbound/priority/blend weight, overrides, intensity/threshold, r.BloomQuality, scalability, exposure; Standard Bloom как первый тест. Light Shaft Bloom — отдельный эффект, не то же самое. Не изменять всё одновременно.

Источники: [Sky Atmosphere](https://dev.epicgames.com/documentation/unreal-engine/sky-atmosphere-component-in-unreal-engine), [Sky Lights 5.8](https://dev.epicgames.com/documentation/unreal-engine/sky-lights-in-unreal-engine), [Volumetric Cloud 5.8](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-cloud-component-in-unreal-engine), [Volumetric Fog](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine). Это гипотезы для теста, не применённые значения.

## 4. Освещение без постоянной смены времени

Варианты:
- A: текущий Movable Sun/Sky Light (если readback подтвердит) с оптимизированными CSM и reflection captures — контрольный профиль.
- B: Stationary Directional Light, предварительно рассчитанные непрямой свет/статические тени, ближние динамические CSM. Stationary Sky Light или фиксированный cubemap. Солнце не вращается в runtime; цвет/интенсивность допускают изменения с ограничениями запечённого вклада.
- C: преимущественно Static Light + Lightmaps; динамические персонажи/экспонаты используют Volumetric Lightmaps, отдельные тени по потребности. Сравнить качественные тени, стоимость lightmaps и загрузку. Не считать полное запекание автоматически бесплатным по VRAM.

Для B/C нужен отдельный небольшой пилотный участок леса и экспонатов, резерв и проверка поддерживаемого workflow Lightmass. Не переключать весь мир сразу. GPU Lightmass использует DXR для запекания, это не означает включение дорогой runtime ray tracing. Проверить требования установленного плагина/драйвера, UV и 8 ГиБ VRAM. Сравнить CPU Lightmass как альтернативу. Для фонарей не ломать текущую замену BeginPlay: создаваемые в runtime объекты не получают индивидуальные запечённые карты как статические размещённые акторы; при будущей оптимизации сохранить трансформации и проверить прямое размещение. Ограничить дальность и перекрытия теневых point/spot lights; emissive для видимой яркости, не считать его самостоятельным источником света. Не включать дорогостоящие тени у каждого фонаря без замеров.

Источники: [Light mobility 5.8](https://dev.epicgames.com/documentation/en-us/unreal-engine/light-types-and-their-mobility-in-unreal-engine), [Stationary Light](https://dev.epicgames.com/documentation/en-us/unreal-engine/stationary-light-mobility-in-unreal-engine), [GPU Lightmass 5.8](https://dev.epicgames.com/documentation/unreal-engine/gpu-lightmass-global-illumination-in-unreal-engine), [Volumetric Lightmaps](https://dev.epicgames.com/documentation/unreal-engine/volumetric-lightmaps-in-unreal-engine).

## 5. Лес и большие пространства

- Сначала определить узкое место: Draw/Render Thread, GPU BasePass, ShadowDepths, translucency/overdraw, VRAM или Game Thread. FPS без frametime недостаточен.
- Повторяющиеся статичные деревья/камни/декор: Foliage Static Mesh, ISM/HISM вместо отдельных Blueprint/Actor; группировать по мешу, материалам, пространственным кластерам. Сохранить коллизию, позиции, масштаб, данные взаимодействия и нужные тени. Не объединять весь парк в один меш, чтобы не потерять пространственный culling.
- LOD: качественный силуэт вблизи, упрощение геометрии и шейдера с дистанцией; дальний 3D impostor/billboard после VR-проверки стерео и переходов. Оптимизировать material slots, атласы, trim sheets, повторное использование текстур. Не заменять всё 2D-карточками: плотное перекрытие masked-листвы может стоить больше геометрии. Проверить Shader Complexity/Quad Overdraw.
- Тени: сначала ближняя важная зона и качество каскадов, дальние тени — baked/proxy по возможности. Дальность, число каскадов, распределение и исчезновение теней проверять раздельно. Не универсализировать исторические 250 м.
- Дальние группы: HLOD/proxy и culling, для большой карты при доказанной необходимости streaming/sublevels/World Partition. В открытом ландшафте окклюзия ограничена, полезны дистанция, размеры объекта и рельеф. Не мигрировать уровень без отдельной задачи. Учитывать текстурный пул и residency, ландшафтные слои, WPO-ветер на дальних LOD и тени.
- CPU: убрать ненужные Tick, захваты SceneCapture и GetAllActorsOfClass каждый кадр. Сохранить геймплей, события и взаимодействия. Профилировать отдельно стартовые спавны фонарей; ничего не менять до проверки.

Источники: [Foliage Mode](https://dev.epicgames.com/documentation/unreal-engine/foliage-mode-in-unreal-engine), [ISM/HISM](https://dev.epicgames.com/documentation/unreal-engine/instanced-static-mesh-component-in-unreal-engine), [WP HLOD](https://dev.epicgames.com/documentation/unreal-engine/world-partition-hierarchical-level-of-detail-in-unreal-engine), [Microsoft/Simplygon, февраль 2026](https://developer.microsoft.com/en-us/games/articles/2026/02/optimizing-virtual-reality-games-with-simplygon/) — методология LOD/proxy/удаления невидимой геометрии, коммерческий источник; плагин не обязателен. [Meta RenderDoc optimization, 2026](https://developers.meta.com/vr/documentation/unreal/po-renderdoc-optimizations-2/) — полезные методы диагностики материалов и удалённых объектов, не переносить мобильные числовые бюджеты на PCVR.

## 6. Практический порядок Archaeopark VR

Текущая архитектура по контексту: UE 5.8 Desktop XR Forward, i5-12400F/RTX 3070 Ti 8 ГиБ. Владелец видел 100–120 FPS в редакторе после удаления камер; VR NOT RUN. Не принимать это за нативную частоту шлема.

0. Завершить открытую очистку и приёмку уровня.
1. Baseline в шлеме: небо/лес/экспонаты, 20–30 с на точку, одинаковые частота и разрешение, после прогрева. Frame/Game/Draw/GPU, draws, VRAM, app/compositor FPS, репроекция/дропы. [Epic XR profiling](https://dev.epicgames.com/documentation/unreal-engine/xr-performance-and-profiling-in-unreal-engine), [Meta PCVR testing](https://developers.meta.com/vr/documentation/unreal/unreal-debug-pcvr/).
2. Небо: сравнить имеющийся профиль, Sky Atmosphere без облаков, дешёвый sky dome, объёмные облака. Контролировать экспозицию/цвет, сравнить небо и горизонт в шлеме.
3. Небольшой пилот Stationary/Static bake, не менять весь мир. Восстановить Bloom отдельным тестом. Уточнить фактические параметры солнечного света (lux), Sky Light, PPV; не использовать примерные значения.
4. Если Draw/Render Thread узкое место — инстансинг и количество материалов/акторов до дорогих визуальных добавок. Если GPU — ShadowDepths, BasePass, облака, туман и разрешение по профилю. Оценивать LOD в шлеме.
5. MSAA 2x/4x, стабильная экспозиция, качество тонких веток и specular aliasing, normal-to-roughness по необходимости; не снижать разрешение автоматически. Проверить возможности foveation и профиль runtime.
6. Сохранить лучшую принятую конфигурацию и повторить baseline. Универсализировать только подтверждённый принцип, не числа из одного проекта.

Статус: обзор проведён; ни один кандидат не применён к сцене, никаких локальных замеров в рамках исследования. Для дальнейшей работы использовать текущий План.md и Фактический контекст. Источники проверены по доступным страницам/поисковым выдержкам; полный доступ к Reddit и точной таблице 5.8 отсутствует. Не использовать публичные примеры как обещание прироста.

## 7. Day / Night: проверка совместимости с Archaeopark (05.12.2026)

[Precomputed Lighting Scenarios — Epic](https://dev.epicgames.com/documentation/unreal-engine/using-precomputed-lighting-scenarios-in-unreal-engine): две независимые схемы запечённого освещения общей сцены, обычный Blueprint streaming sublevels, только один сценарий видим одновременно. Источник отдельно отмечает VR. Lightmaps всех sublevels хранятся в BuiltData сценария, обычный streaming lightmaps по sublevels теряется; при повторной регистрации Reflection Capture без повторной загрузки его Lighting Scenario возможна ошибка. Плавное смешение двух наборов lightmaps штатно не предусмотрено. Поддержка precomputed GI в Desktop XR Forward указана в [матрице Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/supported-features-by-rendering-path-for-desktop-with-unreal-engine).

Локально проверены необходимые условия: UE 5.8, обычный WorldSettings_1 без World Partition (MCP worldPartition=None), bForceNoPrecomputedLighting=false; Config r.AllowStaticLighting=True, r.ForwardShading=True, DX12, r.RayTracing=False, r.VirtualTextures=False, r.VirtualTexturedLightmaps=False. Состав streaming sublevels не прочитан (свойства World недоступны через этот запрос); не считать это доказательством полного отсутствия sublevels. Никаких изменений не внесено.

CPU Lightmass — первый контрольный пилот по штатному Build Lighting Only. [GPU Lightmass](https://dev.epicgames.com/documentation/unreal-engine/gpu-lightmass-global-illumination-in-unreal-engine): в открытой актуальной таблице Lighting Scenarios=Y, Stationary Sky Light=N; WPO/PDO и некоторые свойства света ограничены. Требования DX12/DXR, аппаратный RT для расчёта, плагин; реальные RT-эффекты не нужны. Virtual Textures/VT Lightmaps необходимы для интерактивного preview, документация отдельно разрешает отказаться от них при обычном bake. На 8 ГиБ GPU возможны ограничения больших сцен. Совместимость именно Forward + GPU Lightmass и установленной версии с переключением сценариев требует отдельного теста, не обещана. [Форум Epic: Recommended Lightmass Version](https://forums.unrealengine.com/t/recommended-lightmass-version/2709756) содержит сообщения о проблемах нескольких сценариев, не доказательство отказа в нашем проекте. Поисковая индексация показывает документы 5.8, открытые полные страницы разрешились в 5.9, явный параметр версии 5.8 недоступен. Поэтому точную таблицу GPU 5.8 не считаем проверенной.

World Partition: экспериментальное запечённое освещение CPU Lightmass появилось в 5.5, согласно [World Building Guide](https://dev.epicgames.com/community/learning/knowledge-base/r6wl/unreal-engine-world-building-guidedev.epicgam); это не доказательство поддержки классических Lighting Scenarios в WP. В Archaeopark WP отсутствует — миграция не нужна.

План теста: отдельный малый уровень с двумя сценариями, общим мешем с UV lightmap, дневным и ночным небом/светом, reflection capture, динамическим объектом. Проверить независимый CPU bake, загрузку Day/Night/Day, BuiltData, отсутствие смешивания, повторный запуск, VR и packaged; сравнить GPU bake только после CPU baseline. Отдельные ночные цветные Static lights и emissive, динамические только по необходимости. Выбор режима через меню, безопасная смена с затемнением. Не менять основной уровень, не переносить прежнюю сломанную систему времени. При неуспехе — общая геометрия через отдельные карты или динамические профили. Статус PRECHECK PASS, BAKE / STREAMING / VR NOT RUN.
