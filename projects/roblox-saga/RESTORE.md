# Сага Северного Ветра — резервные копии и восстановление

## Где что лежит
- Рабочий файл: `Documents\Place3.rbxl` (локальный, в облако Roblox не опубликован, PlaceId = 0)
- Резервные копии: `Documents\Place3_backup_<дата>[_метка].rbxl`
- Бинарники в git **не хранятся** — здесь только журнал копий с хешами.

## Как сделать копию (перед любой правкой)
1. В Studio: File → Save (Ctrl+S), чтобы на диске было актуальное состояние.
2. PowerShell:
   ```powershell
   Copy-Item "$env:USERPROFILE\Documents\Place3.rbxl" "$env:USERPROFILE\Documents\Place3_backup_YYYY-MM-DD_<метка>.rbxl"
   Get-FileHash "$env:USERPROFILE\Documents\Place3_backup_YYYY-MM-DD_<метка>.rbxl" -Algorithm SHA256
   ```
3. Добавить строку в журнал ниже и закоммитить.

## Как восстановиться
1. Закрыть Place3.rbxl в Roblox Studio (без сохранения).
2. Отложить текущий файл, чтобы его не потерять:
   ```powershell
   Rename-Item "$env:USERPROFILE\Documents\Place3.rbxl" "Place3_broken_YYYY-MM-DD.rbxl"
   ```
3. Скопировать нужную копию на место рабочего файла:
   ```powershell
   Copy-Item "$env:USERPROFILE\Documents\Place3_backup_<нужная>.rbxl" "$env:USERPROFILE\Documents\Place3.rbxl"
   ```
4. Проверить хеш (`Get-FileHash`) — первые 16 символов должны совпасть с журналом.
5. Открыть Place3.rbxl в Studio, проверить, что Workspace содержит папки Saga* и HalstadV10.

## Журнал копий
| Файл | SHA256 (16) | Размер | Что это |
|---|---|---|---|
| Place3_backup_2026-11-22_baseline.rbxl | D48AFB2D7B08E36C | 2 990 165 | Базовая точка перед спецификацией roblox-saga-v11 (= V10P13) |
| Place3_backup_2026-11-21_V10P13.rbxl | D48AFB2D7B08E36C | 2 990 165 | Последнее сохранение 21.11, идентична baseline |
| Place3_backup_2026-11-21_preV10.rbxl | 5BE371F049E1CD1E | 2 946 473 | Перед ранней работой «V10» (Halstad) |
| Place3_backup_2026-11-21_preV9.rbxl | 033390130891EB4E | 2 818 215 | Перед V9 |

Более старые копии (19–21.11, ~20 файлов) лежат там же в `Documents`.
