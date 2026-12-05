# Цвет и резкость VR-камеры

Применимость: Archaeopark VR, UE 5.8, Desktop Forward/XR. Настройка относится к игровой камере, включая VR Preview; обычный вид редактора не меняется, если он не использует эту камеру. Другой игровой режим с той же камерой также получит её настройки.

## Где найти
Content Browser → Content проекта → VRTemplate__ (два подчёркивания в конце) → Blueprints → VRPawn → открыть Blueprint → Components → Camera → Details → Post Process. Не путать с VRTemplate без подчёркиваний или Engine Content. Если папка кажется пустой, выбрать корень Content проекта, убрать фильтры и искать VRPawn по имени. MCP подтвердил наличие /Game/VRTemplate__/Blueprints/VRPawn, а /Game/VRTemplate/Blueprints не содержит VRPawn. Дисковый файл Content/VRTemplate__/Blueprints/VRPawn.uasset существует. Для поиска параметров использовать Search в Details: Saturation, Sharpen, Post Process Blend Weight. Путь MCP компонента: /Game/VRTemplate__/Blueprints/VRPawn.VRPawn_C:Camera_GEN_VARIABLE.

## Насыщенность
Post Process → Color Grading → Global → Saturation. Включить флажок переопределения, общий множитель W=1.15, X/Y/Z=1. Post Process Blend Weight=1 (не изменялся). Нажать Compile, оценить в шлеме, сохранить Blueprint после принятия.
Изменены только bOverride_ColorSaturation: false → true; colorSaturation: (1,1,1,1) → (1,1,1,1.15). MCP подтвердил после компиляции. Оценка в шлеме ожидается; помощник Blueprint не сохранял. Откат: W=1 и снять флажок.

## Резкость и сглаживание
В Details той же камеры найти Sharpen. Сейчас bOverride_Sharpen=false, sharpen=0; не менялись. После оценки цвета включить переопределение и постепенно увеличить Sharpen, проверяя мелкие ветки, контуры, мерцание и ореолы. Не менять одновременно разрешение. В DefaultEngine.ini прочитаны r.AntiAliasingMethod=0, vr.InstancedStereo=True; действующие значения в шлеме ещё не проверены. Общий PostProcessVolume_0 выключен. При необходимости проверить разрешение на глаз и отдельно MSAA в Forward.

## Откат
Резерв S:\GitVerse\Arheopark_v10.1\arhiv\VRColor-20261205-202233: VRPawn.uasset (хэш совпадает с дисковым исходником), CameraPostProcess.before.json (структура до изменения). Возвращать только изменённые поля. Штатные ресурсы Engine и /Engine только для чтения; редактировать только собственные ресурсы проекта /Game.
