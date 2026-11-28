# MacFileFlow Releases

Официальные готовые сборки нативной утилиты **MacFileFlow** для `macOS 14+` (`Apple Silicon / arm64`).

- **Официальный сайт и загрузка:** https://macfileflow.pages.dev
- **Страница релизов:** https://github.com/razrabmamockin-ux/macfileflow-releases/releases

## Установка на macOS

1. Скачайте **`MacFileFlow-macos-arm64-*.dmg`** из [последнего релиза](https://github.com/razrabmamockin-ux/macfileflow-releases/releases/latest).
2. Откройте `.dmg` и перетащите **`MacFileFlow.app`** в папку **`Программы` (`Applications`)**.
3. Встроенный CLI `mff` уже находится внутри бандла (`MacFileFlow.app/Contents/MacOS/mff`) — симлинк `~/.local/bin/mff` и быстрые действия Finder можно установить в 1 клик через **Настройки… → Экосистема**.

### Первый запуск (ad-hoc подпись)
Сборка подписана локально (`codesign --sign -`). Если macOS запросит подтверждение при первом открытии:
- Нажмите **правой кнопкой мыши по `MacFileFlow.app` → Открыть**, или выполните в Терминале:

```bash
xattr -cr /Applications/MacFileFlow.app
```
