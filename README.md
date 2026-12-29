# ✦ HyperUnlocked Pad — Tablet Edition

<p align="center">
  <img src="https://img.shields.io/badge/HyperOS-Enhancement%20Engine-7C4DFF?style=for-the-badge&logo=android&logoColor=white" alt="HyperOS Enhancement Engine">
  <img src="https://img.shields.io/badge/Version-5.9-00A884?style=for-the-badge" alt="Version 5.9">
  <img src="https://img.shields.io/badge/Root-Magisk-3DDC84?style=for-the-badge&logo=magisk&logoColor=white" alt="Magisk">
  <img src="https://img.shields.io/badge/Author-Vanich-5865F2?style=for-the-badge" alt="Author Vanich">
</p>

<p align="center">
  <b>Community tablet-focused fork / adaptation of HyperUnlocked.</b><br>
  <sub>Bringing the HyperUnlocked feature concept to Xiaomi, Redmi and POCO tablets.</sub><br>
  Launcher controls · System blur · RAM indicator · Refresh-rate handling · Themes tools · Diagnostics
</p>

---

## Overview

**HyperUnlocked Pad** is an independent, tablet-focused community adaptation of [HyperUnlocked by ukriu](https://github.com/ukriu/HyperUnlocked). It follows the same overall goal — unlocking additional Xiaomi HyperOS features — while focusing its implementation, controls and compatibility work on Xiaomi, Redmi and POCO tablets. It combines boot-time configuration, version-aware application patching and an interactive Magisk action menu.

The project is built around a modular approach: supported options can be enabled or disabled independently, while patches are applied only when the corresponding application build is recognized. Unknown APK builds are generally left untouched rather than blindly patched.

> **Project relationship:** This is a community-maintained tablet edition, not the original upstream repository and not an officially endorsed release by ukriu. It has its own code, patches, release cycle and device-specific implementation. Upstream project: [ukriu/HyperUnlocked](https://github.com/ukriu/HyperUnlocked). See the upstream license and notices before redistributing derived components.
>
> **Important:** HyperOS devices differ by model, region, firmware and installed app versions. HyperOS 1+ is the intended platform range, not a guarantee that every feature works on every Xiaomi/Redmi/POCO tablet. Some launcher controls are available only for a specifically recognized launcher build; other patches depend on matching APK hashes.

## Feature set

| Area | What it does |
|---|---|
| **Launcher animations** | Adds launcher animation controls and supported transition behavior. |
| **Launcher blur** | Provides a separate launcher-blur option where the installed launcher build is supported. |
| **Recent-apps RAM indicator** | Exposes the memory-usage indicator in Recents on compatible launcher builds. |
| **System blur** | Enables the supported system background-blur setting and reapplies it during startup. |
| **Volume-panel blur** | Enables the supported blur effect in the volume panel. |
| **Enhanced textures** | Applies the module's supported graphics/texture configuration. |
| **Display refresh rate** | Detects the panel's reported refresh capability and reapplies the highest supported mode; it does not create a higher-Hz panel. |
| **Performance options** | Applies supported device-feature flags and exposes available performance controls. |
| **Themes tools** | Includes Themes-related patching, profile/region controls and a diagnostic/repair action. |
| **Screen recorder** | Offers a supported recorder patch for frame-rate and bitrate options. |
| **Diagnostics & recovery** | Generates a report and keeps backup/restore logic for managed settings. |

Feature availability depends on the device, firmware, launcher version and APK build. A menu option does not mean that the underlying firmware supports that feature.

## Compatibility

- **Target platform:** Xiaomi / Redmi / POCO tablets running HyperOS 1+ on Android 13+.
- **Root environments:** Magisk, KernelSU, APatch and compatible root solutions (actual installation/mount behavior may vary by manager and configuration).
- **Zygisk / LSPosed:** not required by the module's documented design.
- **Launcher-specific options:** limited to recognized launcher builds. In v5.9, the launcher blur, animation and Recents RAM controls are explicitly tied to a known launcher build fingerprint.
- **APK patching:** ready-made patches are version/hash-specific. Unknown application versions are kept stock where the patcher cannot safely identify a matching build.
- **Refresh rate:** only the maximum refresh rate actually reported/supported by the display can be selected.

Compatibility with a particular tablet/firmware should be confirmed by testing. Please include your exact device model, codename, HyperOS build and diagnostic report when reporting a problem.

## Installation

1. Download the **v5.9 module ZIP** from the project's Releases page (when the release package is attached).
2. Open Magisk → **Modules** → **Install from storage**.
3. Select the module ZIP and follow the installer's prompts.
4. Reboot when installation completes.
5. Open the module's **Action** menu in Magisk to access available controls.

Do not install alongside an older/conflicting HyperUnlocked or HyperOS Flagship Engine module. Remove the conflicting module and reboot before installing this one.

## Controls

The Magisk Action menu provides the module's interactive controls. Depending on the device and installed app versions, these include system blur, enhanced textures, Themes/recorder patch switches, Themes checks and diagnostic report generation.

Launcher-only switches are exposed through the compatible launcher settings interface. Their availability is build-dependent.

## Diagnostics and recovery

The module can generate a diagnostic report at:

`/sdcard/Download/forceanim_report.txt`

The report collects relevant system properties, display information, app/mount state, feature flags and blur-related settings. Review it before sharing; remove any personal information you do not want to disclose.

If a patch causes unexpected behavior:
1. Open Magisk and disable or remove the module.
2. Reboot.
3. If Android cannot boot normally, use Magisk's supported safe-mode/recovery procedure for your device.
4. Attach the diagnostic report and relevant logs to a GitHub issue.

## Version 5.9

- Faster installation: unchanged applications are not rebuilt.
- Themes is no longer reinstalled unnecessarily.
- Screen-recorder patching is deferred until after system startup.
- Added/retained a switch for the screen-recorder patch in the Action menu.
- Performance patching supports additional Security app versions.

See [CHANGELOG.md](CHANGELOG.md) for the version history.

## Project structure

- `module.prop` — Magisk module metadata.
- `customize.sh` — installation checks and setup.
- `service.sh` / `post-fs-data.sh` — startup-time configuration.
- `action.sh` / `toggle.sh` — interactive controls.
- `apps.sh` — application patch orchestration.
- `props/` — property configuration profiles.
- `prebuilt/` — version-specific patch assets.
- `src/` — Java patching and build utilities.

## Reporting issues

Please open a GitHub Issue and provide:
- Tablet model and device codename.
- HyperOS version and full build number.
- Magisk version.
- The exact feature that does not work.
- `forceanim_report.txt` and relevant logs, after checking them for private information.

## Credits

- **Vanich** — project development and integration.
- **ukriu / [HyperUnlocked](https://github.com/ukriu/HyperUnlocked)** — upstream project and inspiration for the tablet-focused adaptation.
- **HyperCeiler** — upstream research and feature-method references.

Respect the GPL-3.0 license and notices of the upstream project and all bundled components where applicable. HyperUnlocked Pad is independently maintained by Vanich; it is not the official upstream project, and no third-party ownership is claimed.

---

<p align="center">
  <b>HyperUnlocked Pad · Community Tablet Edition of HyperUnlocked</b><br>
  <sub>Built by Vanich</sub>
</p>

---

## Русский

**HyperUnlocked Pad** — независимая планшетная community-адаптация [оригинального HyperUnlocked от ukriu](https://github.com/ukriu/HyperUnlocked). Проект сохраняет общую идею HyperUnlocked — открывать дополнительные возможности HyperOS — но ориентирован на планшеты Xiaomi, Redmi и POCO и имеет собственную реализацию, патчи и цикл обновлений. Он объединяет настройки системного и лаунчерного размытия, анимаций, отображения ОЗУ в недавних приложениях, частоты обновления, производительности, приложения «Темы» и записи экрана.

### Основные возможности

- **Анимации лаунчера** — дополнительные настройки переходов и анимаций.
- **Размытие лаунчера** — отдельный переключатель для совместимых сборок лаунчера.
- **ОЗУ в недавних приложениях** — отображение информации о памяти на поддерживаемых версиях лаунчера.
- **Системное размытие** — включение поддерживаемого системного эффекта с повторным применением при загрузке.
- **Размытие панели громкости** — включение поддерживаемого визуального эффекта.
- **Улучшенные текстуры** — применение предусмотренных модулем графических настроек.
- **Частота обновления** — повторное применение максимального режима, который реально поддерживает дисплей.
- **Производительность** — поддерживаемые device-feature флаги и системные параметры.
- **«Темы»** — патчи, профили/регионы каталога и диагностика.
- **Запись экрана** — патч совместимых версий для дополнительных параметров FPS и битрейта.
- **Диагностика и восстановление** — отчёт и резервное восстановление управляемых настроек.

### Совместимость и важные ограничения

Целевая платформа — планшеты Xiaomi / Redmi / POCO с HyperOS 1+ и Android 13+. Поддерживаются совместимые root-среды Magisk, KernelSU, APatch и другие решения; особенности установки и монтирования зависят от конкретного менеджера. Это не означает гарантированную работу каждой функции на каждом устройстве. Размытие лаунчера и строка ОЗУ зависят от распознанной версии лаунчера; готовые патчи приложений привязаны к конкретным версиям APK. Неизвестные сборки не следует патчить наугад.

Модуль не может добавить физическую поддержку 90/120 Гц дисплею, который её не имеет. Zygisk и LSPosed для штатной схемы работы не требуются.

### Установка

1. Скачайте ZIP v5.9 из раздела **Releases**, когда файл релиза будет опубликован.
2. Откройте Magisk → **Модули** → **Установить из хранилища**.
3. Выберите ZIP и дождитесь завершения установки.
4. Перезагрузите устройство.
5. Для переключателей откройте меню **Действие** модуля в Magisk.

Перед установкой удалите конфликтующую старую версию HyperUnlocked / HyperOS Flagship Engine и перезагрузите устройство.

### Диагностика

Отчёт: `/sdcard/Download/forceanim_report.txt`.

При проблемах приложите к Issue модель планшета, codename, полный номер сборки HyperOS, версию Magisk и диагностический отчёт. Перед публикацией проверьте отчёт на наличие личных данных.
