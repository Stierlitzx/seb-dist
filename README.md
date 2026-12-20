# seb-dist

Приватные бинарные сборки форка **Safe Exam Browser** из
`Stierlitzx/seb-win-refactoring`. Здесь нет исходного кода — только упакованный
результат сборки для быстрого запуска без Visual Studio.

Репозиторий **приватный**: скачать может только владелец и приглашённые
коллабораторы.

## Что внутри `dist.zip`

Содержимое папки `bin/Release` после сборки решения — всё, что нужно для
запуска SEB:

- `SafeExamBrowser.exe` — основное приложение (Runtime), точка входа.
- `SafeExamBrowser.Client.exe` — клиент (окно браузера, kiosk-режим).
- `SafeExamBrowser.Service.exe` — Windows-служба SEB.
- `SEBConfigTool.exe` — редактор конфигурационных `.seb`-файлов.
- CefSharp / CEF (`libcef.dll`, `CefSharp.*`, `*.pak`, `locales/`) —
  встроенный браузерный движок Chromium.
- Прочие зависимости (BouncyCastle, Newtonsoft.Json и т.д.) и `*.pdb`/`*.xml`
  для отладки.

## Зачем это

Официальный SEB от ETH Zürich подписан и отказывается запускаться в
виртуальной машине и без доверенной подписи. Эта сборка собрана из форка, где
для **разработки и тестирования в VirtualBox** сняты соответствующие проверки
(подпись, детектор VM, часть мониторинга целостности). Готовый `dist.zip`
нужен, чтобы не собирать проект заново на каждой тестовой машине.

## Требования

- **Windows 10/11 x64.**
- **Microsoft Visual C++ 2015–2022 Redistributable (x64)** — обязателен для
  CEF/Chromium, иначе `SafeExamBrowser.Client.exe` падает при старте.
  Скачать: <https://aka.ms/vs/17/release/vc_redist.x64.exe>
- **.NET Framework 4.8** (входит в состав Windows 10/11).

## Скачивание

Через GitHub CLI:

```powershell
gh release download v1.0-vm --repo Stierlitzx/seb-dist
```

Или вручную со страницы
[Releases](https://github.com/Stierlitzx/seb-dist/releases).

## Запуск

1. Распаковать `dist.zip` в отдельную папку.
2. Установить VC++ Redistributable (ссылка выше), если ещё не стоит.
3. Запустить `SafeExamBrowser.exe`.
