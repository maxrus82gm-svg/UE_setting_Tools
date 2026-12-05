# Конфигурация VR проекта

Проект: Archaeopark VR · UE 5.8 · Desktop Forward/XR  
Уровень: /Game/00_VRTemplate/Maps/VRTemplateMap  
Последняя сверка: 05.12.2026.

## Правила

Краткий паспорт текущих изменённых настроек. По запросу владельца актуализировать только параметры, которые действительно меняли в данном проекте; неизменённые значения, полный дамп CDO и исторические значения не включать. Одна строка на объект/компонент/параметр. При новом изменении заменить значение, при отмене записать фактически восстановленное значение или убрать строку, если решение исключено. Указывать единицы, при необходимости путь компонента, область (VR/UNIVERSAL) и короткую метку сохранения или проверки. Для CVar отличать временное значение от постоянной записи. Не подставлять примерные числа и не переносить значения из других проектов. Причины, применимость, результаты и отменённые решения — в Фактическом контексте; полный откат — в реестре. При запросе владельца сначала сверять действующие значения через MCP. Для других проектов создавать отдельные именованные профили, не смешивая значения.

## Archaeopark VR — текущие изменённые параметры

| Объект / компонент | Параметр | Значение | Статус |
|---|---|---|---|
| VRTemplateMap | CameraActor_1 / SceneCapture2D_1, количество | 0 / 0 | Сохранено, проверено |
| Level Blueprint | Старый Event Tick смены дня/ночи | отсутствует | Уровень без изменений, проверено |
| VolumetricCloud_0.VolumetricCloudComponent | bVisible | false | Проверено |
| Archaeopark_Sky_Dome | Центр, см | -6060; 11480; 0 | В редакторе, проверено |
| Archaeopark_Sky_Dome | Масштаб | 30; 30; 30 | В редакторе, проверено |
| Archaeopark_Sky_Dome | Mobility / Collision | Movable / NoCollision | В редакторе, проверено |
| Archaeopark_Sky_Dome | Cast Shadow / Generate Overlap Events / Can Ever Affect Navigation | false / false / false | В редакторе, проверено |
| M_Archaeopark_Sky | Shading Model / Two Sided / Is Sky / Blend Mode | Unlit / true / true / Opaque | Скомпилировано, проверено |
| M_Archaeopark_Sky | SkyTexture | /Game/00_HDRI/sunflowers_puresky_8k | Применено, дневной вид принят |
| M_Archaeopark_Sky | Multiply.constB | -1 | Применено |
| ExponentialHeightFog_1.HeightFogComponent0 | bVisible | true | Применено, проверено |
| ExponentialHeightFog_1.HeightFogComponent0 | fogDensity | 0,005 | Применено, проверено |
| ExponentialHeightFog_1.HeightFogComponent0 | fogMaxOpacity | 0,65 | Применено, проверено |
| ExponentialHeightFog_1.HeightFogComponent0 | fogInscatteringLuminance (линейный RGBA) | 0,200142; 0,372725; 0,40625; 1 | Принято владельцем, уточнено чтением |
| VRPawn → Camera | bOverride_ColorSaturation | true | Применено, проверено после Compile |
| VRPawn → Camera | colorSaturation (XYZW) | 1; 1; 1; 1,15 | Применено, ожидается оценка в шлеме |
| Project Settings → Maps & Modes | Editor Startup Map / Game Default Map | /Game/00_VRTemplate/Maps/VRTemplateMap | Сохранено, проверено |
| Project Settings → Maps & Modes | Global Default GameMode | /Game/00_VRTemplate/Blueprints/VRGameMode | Сохранено, проверено |
| Project Settings → Enhanced Input | Default Mapping Contexts | IMC_Default (0), IMC_Hands (0), IMC_Menu (2); Add Immediately=false; Register With User Settings=false | Сохранено; управление и телепортация приняты владельцем |
| Minimap_Mat → Texture Sample | Texture / Sampler Type | /Game/00_VRTemplate/Widget/SC2D_Minimap_Tex / Linear Color | Сохранено, проверено |
| SC2D_Minimap_Tex | Размер / sRGB / Compression Settings | 1920×1080 / false / TC_HDR | Сохранено, фон принят владельцем |
| Menu → Widget | Relative Scale XYZ | 0.04 / 0.04 / 0.04 | Compile/readback; не сохранено помощником, VR-проверка ожидается |

Свет, туман, остальные параметры облаков, постпроцесс, тени, AA, разрешение, производительность: после перезагрузки требуется актуальная сверка ранее изменённых параметров. Старые снимки не считать текущими. Числа интенсивности света в lux (Directional Light), множители и другие единицы брать из фактического режима UE. Заполнять краткими таблицами по мере запроса владельца. Объяснения не дублировать.
