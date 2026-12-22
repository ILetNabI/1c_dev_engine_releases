# 1C Dev Engine — Corporate Releases

Публичный репозиторий релизов офлайн-поставки **1C Dev Engine Corporate FULL-OFFLINE**.
Исходный код разработки находится в отдельном приватном репозитории.

## Последний релиз

- Актуальная сборка доступна на вкладке [Releases](https://github.com/ILetNabI/1c_dev_engine_releases/releases/latest).
- Состав каждого релиза:
  - `1C-Dev-Engine-Corporate-FULL-OFFLINE-<version>.zip` — полный офлайн-архив поставки;
  - `1C-Dev-Engine-Corporate-FULL-OFFLINE-<version>.zip.sha256` — контрольная сумма SHA-256;
  - `Update-1CDevCorporate.cmd` — скрипт проверки контрольной суммы и установки/обновления.

## Проверка контрольной суммы (PowerShell)

```powershell
$zip = '.\1C-Dev-Engine-Corporate-FULL-OFFLINE-20261222-post17.zip'
$sha = '.\1C-Dev-Engine-Corporate-FULL-OFFLINE-20261222-post17.zip.sha256'
$expected = ((Get-Content -LiteralPath $sha -Raw).Trim() -split '\s+')[0].ToLowerInvariant()
$actual = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash.ToLowerInvariant()
if ($actual -eq $expected) { 'SHA-256 OK' } else { throw "SHA-256 MISMATCH: $actual != $expected" }
```

## Установка и обновление

1. Скачайте все три файла релиза в одну папку.
2. Запустите `Update-1CDevCorporate.cmd` (по умолчанию целевой каталог `C:\1C-Dev-Corporate`).
   При необходимости укажите путь явно:
   ```cmd
   Update-1CDevCorporate.cmd "D:\1C-Dev-Corporate"
   ```

Скрипт снимает пометку `Mark-of-the-Web` (`Unblock-File`), проверяет `.sha256`, распаковывает архив во временный каталог и выполняет установку или обновление через `Install-CorporateOffline.ps1`.

## Условия использования

См. [DISTRIBUTION-NOTICE.md](DISTRIBUTION-NOTICE.md).
