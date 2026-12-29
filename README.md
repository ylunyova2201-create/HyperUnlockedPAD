# ✦ HyperUnlocked Pad — Tablet Edition

<p align="center">
  <img src="https://img.shields.io/badge/HyperOS-Enhancement%20Engine-7C4DFF?style=for-the-badge&logo=android&logoColor=white" alt="HyperOS Enhancement Engine">
  <img src="https://img.shields.io/badge/Version-5.9-00A884?style=for-the-badge" alt="Version 5.9">
  <img src="https://img.shields.io/badge/Root-Magisk-3DDC84?style=for-the-badge&logo=magisk&logoColor=white" alt="Magisk">
  <img src="https://img.shields.io/badge/Author-Vanich-5865F2?style=for-the-badge" alt="Author Vanich">
</p>

<p align="center">
  <b>Community-maintained tablet fork of HyperUnlocked.</b><br>
  <sub>Bringing the HyperUnlocked feature concept to Xiaomi, Redmi and POCO tablets.</sub><br>
  Launcher controls · System blur · RAM indicator · Refresh-rate handling · Themes tools · Diagnostics
</p>

---

## Overview

**HyperUnlocked Pad** is a tablet-focused community fork of [HyperUnlocked by ukriu](https://github.com/ukriu/HyperUnlocked), adapted and extended for Xiaomi, Redmi and POCO tablets. It brings the HyperUnlocked experience to tablet devices with tablet-oriented features, compatibility handling, boot-time configuration, version-aware application patching and an interactive root-manager action menu.

The project is built around a modular approach: supported options can be enabled or disabled independently, while patches are applied only when the corresponding application build is recognized. Unknown APK builds are generally left untouched rather than blindly patched.

> **Project relationship:** HyperUnlocked Pad is a community-maintained tablet fork of the original [ukriu/HyperUnlocked](https://github.com/ukriu/HyperUnlocked). It is adapted for Xiaomi, Redmi and POCO tablets and maintained as a separate project with its own releases. It is not an official release of the upstream project. Please respect the upstream license and notices.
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

## Xiaomi Themes restoration and integration

HyperUnlocked Pad includes a dedicated Xiaomi Themes restoration and integration layer for supported Xiaomi, Redmi and POCO tablet firmware. Its goal is to restore the expected Themes app experience when tablet firmware or regional/system configuration hides, restricts or fails to expose parts of the Themes interface.

Depending on the supported system and Themes app build, the integration is designed to:

- **Restore the Themes app entry point** so the app can appear in the launcher/app list when the firmware configuration supports it.
- **Restore access to the main Themes interface**, including the home/discovery view and available navigation sections.
- **Make Themes pages load correctly** instead of remaining blank, missing or inaccessible when the issue is caused by a supported configuration restriction.
- **Bring back theme browsing** so users can explore available themes and supported catalog content.
- **Restore theme details pages**, including previews, descriptions and available apply/download actions.
- **Enable supported downloads and applying themes**, subject to the device region, account, network and Xiaomi server availability.
- **Expose supported personalization categories**, such as themes, icons, wallpapers, fonts and other components offered by that app build and region.
- **Improve the visibility of Themes-related options** where the tablet firmware hides or omits the corresponding entry points.
- **Provide Themes profile/region controls and diagnostic/repair actions** through the module's supported integration.
- **Avoid unnecessary reinstalling of Themes** during module updates when the installed application does not need to be rebuilt.

The intended result is a restored, usable Themes experience on compatible tablets: the app entry/icon is available, supported pages and catalog sections open, theme information is displayed, and supported personalization actions can be used. Actual catalog availability and individual actions still depend on Xiaomi's online services, account/region, installed Themes version and firmware. The module cannot guarantee server-side content or bypass Xiaomi account and service restrictions.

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
- **ukriu / [HyperUnlocked](https://github.com/ukriu/HyperUnlocked)** — original HyperUnlocked project; upstream source of this community fork.
- **HyperCeiler** — upstream research and feature-method references.

Respect the GPL-3.0 license and notices of the upstream project and all bundled components where applicable. HyperUnlocked Pad is maintained by Vanich as a tablet-focused community fork; it is not an official upstream release, and no third-party ownership is claimed.

---

<p align="center">
  <b>HyperUnlocked Pad · Community Tablet Edition of HyperUnlocked</b><br>
  <sub>Built by Vanich</sub>
</p>

---

## Русский

**HyperUnlocked Pad** — community-форк [оригинального HyperUnlocked от ukriu](https://github.com/ukriu/HyperUnlocked), адаптированный и расширенный для планшетов Xiaomi, Redmi и POCO. Проект переносит возможности HyperUnlocked на планшетные устройства и развивается отдельно, со своими обновлениями и настройками совместимости. Он объединяет настройки системного и лаунчерного размытия, анимаций, отображения ОЗУ в недавних приложениях, частоты обновления, производительности, приложения «Темы» и записи экрана.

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

### Восстановление и интеграция приложения «Темы» Xiaomi

В HyperUnlocked Pad предусмотрен отдельный механизм восстановления и интеграции Xiaomi Themes для совместимых прошивок планшетов Xiaomi, Redmi и POCO. Его задача — вернуть привычную работу приложения «Темы», если прошивка планшета или системные/региональные настройки скрывают отдельные элементы интерфейса либо ограничивают доступ к ним.

В зависимости от совместимости прошивки и версии приложения механизм предназначен для следующего:

- **Возвращение приложения «Темы» в систему** — восстановление точки входа и отображения иконки в списке приложений/лаунчере, если это поддерживается конкретной сборкой.
- **Восстановление главной страницы** приложения и доступных разделов навигации.
- **Исправление загрузки страниц** — чтобы поддерживаемые разделы не оставались пустыми, скрытыми или недоступными из-за системных ограничений.
- **Возвращение каталога тем** и возможности просматривать доступное оформление.
- **Восстановление страниц отдельных тем** с их описаниями, предварительным просмотром и доступными действиями.
- **Поддержка скачивания и применения тем**, если эти функции доступны для устройства, региона и учётной записи.
- **Доступ к компонентам персонализации** — иконкам, обоям, шрифтам и другим элементам, которые предоставляет установленная версия Themes.
- **Восстановление видимости разделов и настроек Themes**, скрытых или не включённых в планшетной конфигурации.
- **Управление профилями/регионами и диагностика/восстановление** через предусмотренные модулем инструменты.
- **Более аккуратное обновление** — приложение «Темы» не переустанавливается без необходимости, если его не требуется пересобирать или патчить.

Цель — вернуть полноценный и удобный интерфейс Xiaomi Themes на совместимых планшетах: доступную иконку приложения, загрузку поддерживаемых страниц и разделов каталога, просмотр информации о темах и работу доступных функций персонализации. При этом содержимое онлайн-каталога и отдельные действия зависят от серверов Xiaomi, региона, аккаунта, версии Themes и прошивки. Модуль не может гарантировать доступность серверного контента или отменить ограничения учётной записи и сервисов Xiaomi.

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
