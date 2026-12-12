# Changelog

## 0.2.1

- The **Panda Breath host** setting now says to type the Panda Breath's IP address when the printer
  cannot reach the name. The Snapmaker U1 cannot find `PandaBreath.local`, so there the IP is needed.
- Docs: a new **Stock firmware: what to watch for** section. It explains that the stock Panda
  Breath firmware keeps heating if Klipper dies or the network drops, and what to do about it.

## 0.2.0

- New: `M141` and `M191` set the chamber temperature from your slicer's start G-code. `M191` waits
  until the chamber is warm.
- New: when the slicer asks for a chamber hotter than the Panda Breath allows (60 C), the print no
  longer stops. The console shows a ⚠️ warning, the chamber is set to 60 C and the print goes on.
- New: the **Also use the U1 cavity thermometer** setting (Snapmaker U1 only, off by default). When
  on, `M191` goes on as soon as the Panda Breath or the U1 cavity thermometer reaches the target.
- New: a broken sensor or heating element on the Panda Breath now stops the heat and shows a plain
  Klipper error. The error stays until you run `PANDA_BREATH_CLEAR_FAULT`.
- New: if Klipper hangs, or the Panda Breath goes silent while heating, the plugin switches the heat
  off.
- New: after the Panda Breath restarts, it gets back the temperature Klipper wants. When Klipper
  starts, the Panda Breath is switched off first.
- Every plugin command now shows in Klipper's `HELP` list.
- The plugin is now stable: it is in daily use on a real Panda Breath.
- Fix: a print no longer stops with "Heater panda_breath not heating at expected rate" when the
  slicer's chamber fan slows the warm up.
- Fix: Auto mode now sends its target temperature to the Panda Breath.
- Fix: filament drying now uses your temperature and hours. The stock firmware allows 40 to 60 C,
  so other values are refused.
- New: the **If M191 waits too long** setting (off by default) and **M191 wait limit, minutes** (30
  by default). Choose `warn` to get a warning and keep printing while the chamber keeps heating, or
  `stop` to switch the heat off and stop the print.

## 0.1.1

- Licensing only, nothing about how the plugin works has changed. The files it installs that came
  from other projects now carry those projects' own licence notices, plus a line recording what
  Bespok3d changed in them and when.

## 0.1.0

- First release. Vendors the GPL-3.0 `panda_breath.py` Klipper extra (pinned upstream commit) and a
  `[heater_generic]` config so a BIQU Panda Breath works as a standard Klipper heater. Experimental,
  unproven on a real Panda Breath, which we do not have.
