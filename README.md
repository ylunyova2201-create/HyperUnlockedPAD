# ✦ HyperUnlocked Pad

<p align="center">
  <strong>Bring the full HyperOS experience to Redmi Pad SE 8.7.</strong><br>
  Launcher animations · System blur · Themes shortcut · Enhanced recorder & performance options
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-3.2-7C4DFF?style=for-the-badge">
  <img alt="Platform" src="https://img.shields.io/badge/platform-HyperOS-FF6900?style=for-the-badge">
  <img alt="Root" src="https://img.shields.io/badge/root-Magisk-00A86B?style=for-the-badge">
  <img alt="Device" src="https://img.shields.io/badge/device-flare-2196F3?style=for-the-badge">
</p>

HyperUnlocked Pad is a Magisk module that restores and enables additional HyperOS-style launcher and system features on the **Redmi Pad SE 8.7 (codename: `flare`)**. It detects the HyperOS generation and applies the matching launcher patch at boot.

> **Compatibility notice:** this package is currently device-specific. The installer explicitly checks for `flare`; it is **not** a universal module for every Xiaomi/Redmi device. The included generation detection targets HyperOS 1, 2 and 3 on the supported tablet. Compatibility with other devices or future HyperOS releases is not claimed.

## ✨ Features

- **Enhanced launcher animations** — enables additional desktop and recent-app transition effects.
- **System blur** — enables supported background and launcher blur properties.
- **Themes shortcut** — adds a Themes app icon to the home screen when the package is not already present.
- **Performance and Game Turbo flags** — exposes supported device-feature options in Security / Game Turbo.
- **Screen recorder options** — patches supported recorder options for frame rate and bitrate.
- **Refresh-rate handling** — reapplies supported refresh-rate settings; 90 Hz is forced only when the device reports support.
- **Launcher compatibility logic** — detects HyperOS generation and patches the installed launcher at boot, including after app updates.
- **Safety fallback** — if the patched launcher fails to start, the module attempts to restore the original launcher and disables itself.

## 📦 Download

**HyperUnlocked Pad v3.2**

[Download HyperUnlocked_Pad_v3.2.zip](./HyperUnlocked_Pad_v3.2.zip)

Install the ZIP from the Magisk app: **Modules → Install from storage → select the ZIP → reboot**.

## ⚙️ Installation

1. Confirm that your device is a **Redmi Pad SE 8.7 (`flare`)**.
2. Make sure Magisk is installed and working.
3. Remove any older/conflicting HyperUnlocked Engine module if the installer asks you to.
4. In Magisk, install `HyperUnlocked_Pad_v3.2.zip`.
5. During installation, choose a mode with the volume keys:
   - **Volume +** — Performance mode with standard enhanced animations.
   - **Volume −** — Maximum animation mode with stronger blur and smoother transitions.
   - If no key is pressed within 15 seconds, the standard mode is selected.
6. Reboot and allow a few minutes for the first boot-time patching process.

**Zygisk and LSPosed are not required.**

## 🧰 Diagnostics & recovery

- In the Magisk module action, generate a report at `/sdcard/Download/forceanim_report.txt`.
- Main log: `/data/adb/miuihome_forceanim/engine.log`.
- If the launcher does not start, the module includes a fallback that attempts to restore the original launcher and disable the module.
- If Android cannot boot normally, use Magisk safe mode / disable the module from recovery where supported.

To uninstall, remove **HyperUnlocked Pad** from Magisk and reboot.

## 📝 Version 3.2

- Adds performance mode and Game Turbo-related device feature flags.
- Retains automatic HyperOS generation detection and boot-time app patching.
- Includes the Themes home-screen shortcut and selectable animation modes.

See [README in Russian](#-русский) below for a short overview.

---

## 🇷🇺 Русский

**HyperUnlocked Pad** — Magisk-модуль для Redmi Pad SE 8.7 (`flare`), который включает дополнительные возможности интерфейса HyperOS:

- расширенные анимации рабочего стола и переходов;
- поддерживаемые системные и launcher-blur эффекты;
- ярлык приложения «Темы» на рабочем столе;
- дополнительные флаги режима производительности и Game Turbo;
- расширенные параметры приложения записи экрана;
- повторное применение настроек после загрузки и обновления приложений.

Модуль автоматически определяет поколение **HyperOS 1 / 2 / 3** и выбирает соответствующий набор патчей. Для работы не нужны Zygisk и LSPosed.

**Важно:** текущий ZIP предназначен только для **Redmi Pad SE 8.7 (`flare`)** — это прямо проверяется установщиком. Поддержка всех устройств Xiaomi/Redmi не заявляется. Функции зависят от версии прошивки и наличия соответствующих компонентов.

### Установка

Magisk → Модули → Установить из хранилища → выбрать ZIP → перезагрузить устройство.

Во время установки:
- **Громкость +** — производительный режим;
- **Громкость −** — максимальные анимации и размытие.

Если ничего не нажимать 15 секунд, выберется стандартный режим.

### Диагностика

Отчёт: `/sdcard/Download/forceanim_report.txt`  
Лог: `/data/adb/miuihome_forceanim/engine.log`

Удаление: удалить модуль в Magisk и перезагрузить планшет.

## 🙏 Credits

- **HyperUnlocked** by ukriu — referenced device-feature property approach (GPL-3).
- **HyperCeiler** — referenced method research / feature inspiration.

Please retain upstream notices and licenses when redistributing components.