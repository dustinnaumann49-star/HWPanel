# hwpanel

**Sprachen:** [English](README.md) · Deutsch

[![Tests](https://github.com/dustinnaumann49-star/HWPanel/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/dustinnaumann49-star/HWPanel/actions/workflows/tests.yml)

> **Abwesenheitshinweis:** Ab dem 4. Januar 2027 bin ich etwa vier Wochen nicht da, voraussichtlich bis Anfang Februar. In dieser Zeit kann ich nicht auf Issues, Pull Requests oder Sicherheitsmeldungen antworten. Ich melde mich nach meiner Rückkehr.

Überwachung, Taktbegrenzung und Lüfterkurven für AMD-GPU (amdgpu) und CPU (cpufreq/intel_pstate) unter Linux. Kein Übertakten:
Alle Obergrenzen sind die Treiber-Standardwerte, die beim ersten Start des Daemons ermittelt werden.

- `hwpaneld.py`: Daemon (root, systemd). Schreibt nur auf eine feste Whitelist von sysfs-Pfaden.
- `hwpanelctl.py`: CLI-Client.
- `gui/`: Fenster und Tray-Icon (PySide6/QML), gleiche Socket-Schnittstelle wie die CLI.
- Socket: `/run/hwpanel/hwpanel.sock` (JSON pro Zeile), Daten: `/var/lib/hwpanel/`.

GUI, Kommandozeile, Installationsskript und die Meldungen des Daemons (Fehler, Ereignisse im Verlauf) gibt es auf Deutsch und Englisch, sie folgen der Systemsprache. Das Journal (`journalctl -u hwpanel`) ist immer Englisch.

## Screenshots

[![Übersicht](docs/screenshots/de/overview.png)](docs/screenshots/de/overview.png)

| | |
|---|---|
| [![Verlauf](docs/screenshots/de/history.png)](docs/screenshots/de/history.png) | [![Profile](docs/screenshots/de/profiles.png)](docs/screenshots/de/profiles.png) |
| Verlauf: Temperatur, Leistung, Last und Takt, Profilwechsel markiert | Profile |
| [![Manuell](docs/screenshots/de/manual.png)](docs/screenshots/de/manual.png) | [![Lüfterkurve](docs/screenshots/de/fan-curve.png)](docs/screenshots/de/fan-curve.png) |
| Manuelle Einstellung: Takt und CPU | Lüfterkurven-Editor mit dem Live-Marker der Temperatur |

Die Bilder zeigen simulierte Demo-Daten aus `tests/demo_client.py` (eine nachgebaute AMD-Karte und CPU), keinen echten Rechner. `KI` ist der Name des mitgelieferten Profils für KI-Anwendungen. `tests/render_gui.py` rendert solche Bilder.

## Status

Version 0.2.0. Entwickelt und getestet auf einem einzigen System (siehe [Getestet mit](#getestet-mit)). Das Socket-Protokoll und die Dateien in `/var/lib/hwpanel/` können sich noch ändern.

## Wichtig

Dieses Projekt pflege ich in meiner Freizeit. Ich antworte und behebe Fehler nach bestem Ermessen, ohne feste Zeiten oder Zusagen. Die Nutzung erfolgt auf eigene Verantwortung. Bitte teste vor dem Einsatz auf einem System, auf das es ankommt.

hwpanel ändert Hardware-Einstellungen (GPU- und CPU-Takt, Power-Limit, GPU-Leistungsstufe, Lüfterdrehzahl). Es lehnt Werte über den Treiber-Standardwerten ab, ändert nie die Spannung und sichert den Lüfter mit Schutzregeln und einem Rückfall auf die Treiber-Automatik ab (siehe [Lüftersteuerung](#lüftersteuerung) und [Grenzen und Verhalten](#grenzen-und-verhalten)). Es gibt eine automatische Testsuite auf nachgebauter Hardware, und es läuft auf meinem eigenen Rechner, aber auf anderer Hardware oder mit anderer Konfiguration kann es sich trotzdem unerwartet verhalten. Bitte melde Probleme mit Logs und Systeminformationen (siehe [Support und Mitarbeit](#support-und-mitarbeit)).

## Voraussetzungen

- Linux mit systemd (die mitgelieferte Unit nutzt nur Optionen ab systemd 245) und Python ≥ 3.8 für Daemon und CLI. Sie brauchen nur die Python-Standardbibliothek und sysfs.
- GPU: AMD mit dem Kernel-Treiber `amdgpu`. Überwachung, Power-Limit und Lüfter laufen über hwmon (`power1_cap`, `pwm1`, `pwm1_enable`). Die Takt-Obergrenzen brauchen die Overdrive-Schnittstelle (`pp_od_clk_voltage`). Auf manchen Systemen gibt es sie nur mit dem Kernel-Parameter `amdgpu.ppfeaturemask=0xffffffff`. Ohne sie fehlen die Takt-Obergrenzen, Überwachung, Power-Limit und Lüfter sollten weiter funktionieren (ungetestet).
- CPU: cpufreq (`scaling_max_freq`, `scaling_governor`). Energy Performance Preference (EPP) braucht `intel_pstate` oder `amd-pstate` im aktiven Modus, Turbo geht über `intel_pstate/no_turbo` oder `cpufreq/boost`.
- GUI (optional): PySide6 (Qt 6) mit QtQuick. Für das Tray-Icon muss die Desktopumgebung StatusNotifier unterstützen.
- Optional: `dmidecode` (zeigt die RAM-Module an).

## Getestet mit

Bisher nur auf einem System: CachyOS (Arch-basiert), Kernel 6.18 LTS, systemd 262, Python 3.14, PySide6 6.12, KDE Plasma 6 (Wayland), AMD Radeon RX 6750 XT (RDNA 2), Intel Core i7-6700K (`intel_pstate`).
Andere Grafikkarten (z. B. RDNA 3 und neuer), `amd-pstate`, ältere systemd-Versionen und andere Distributionen sind ungetestet. Berichte über andere Hardware sind willkommen.
Die automatischen Tests (auf nachgebauter Hardware) laufen in GitHub Actions auf Python 3.8 und mehreren neueren Versionen bis 3.14.
Das Arch-Paket (`packaging/arch`) wurde auf diesem System installiert, gestartet und benutzt, auch der Zugriff über die Gruppe `hwpanel`.
Auf diesem System wurde der Lüfter-Rückfall auf Automatik auch live ausprobiert, nach einem harten Kill des Daemons und nach dem Einfrieren (systemd-Watchdog); siehe [Diagnose](#diagnose).
Die GPU-Leistungsstufe wurde auf dieser Karte mit Kernel 7.3 ausprobiert: Profile haben sie zwischen `high` und `auto` umgeschaltet, und ein GPU-Taktlimit wurde zusammen mit `high` unter Last eingehalten, auch wenn es bei gesetztem `high` gesenkt wurde. Im Leerlauf zog die Karte mit `high` rund 38 W und mit `auto` rund 9 W. Dass `high` nach Suspend/Resume erneut gesetzt wird, ist bisher nur auf nachgebauter Hardware getestet.

## Installation (fish/bash)

```
sudo bash install.sh --disable-lact
```

`--disable-lact` deaktiviert `lactd`, weil beide Programme in dieselben sysfs-Dateien schreiben.
LACT bleibt installiert. Rückgängig: `sudo systemctl disable --now hwpanel` und `sudo systemctl enable --now lactd`.
Entfernen: `sudo bash install.sh --uninstall`.

Beim ersten Start setzt der Daemon die GPU einmal auf Treiberstandard zurück (`r` + `c`) und speichert
die Werte in `/var/lib/hwpanel/defaults.json`. Danach wirken diese Werte als Obergrenze.

### Arch Linux und CachyOS: als Paket

Im Repository liegt ein `PKGBUILD`, das das Release als Paket baut. Es installiert nach `/usr/lib/hwpanel` statt nach `/usr/local` und legt für den Socket die Gruppe `hwpanel` an:

```
git clone https://github.com/dustinnaumann49-star/HWPanel.git
cd HWPanel/packaging/arch
makepkg -si
sudo systemctl enable --now hwpanel
sudo usermod -aG hwpanel $USER       # danach neu anmelden; ohne sie brauchen hwpanelctl und die GUI sudo
```

Benutze entweder das Paket oder `install.sh`, nicht beides: Entferne vorher das jeweils andere (`sudo bash install.sh --uninstall` oder `sudo pacman -R hwpanel`). `lactd` muss weiterhin deaktiviert bleiben (siehe oben). Beim Paket gilt in der Diagnose unten `/usr/lib/hwpanel/hwpaneld.py` statt `/usr/local/lib/hwpanel/hwpaneld.py`. Das Paket baut das Release, das `pkgver` im `PKGBUILD` nennt.

## GUI

```
sudo pacman -S --needed pyside6       # einmalig (Arch/CachyOS; sonst das PySide6-Paket deiner Distribution)
hwpanel-gui                           # Fenster + Tray-Icon
hwpanel-gui --minimized               # nur Tray
```

- Seiten: Übersicht (GPU/CPU/RAM live, Temperatur- und Leistungsdiagramm), Verlauf (Temperatur, Leistung, Auslastung inkl. Lüfter-%, Takt über 1 Min bis 1 Std), Profile (anwenden, anlegen, bearbeiten, löschen, "Beim Systemstart anwenden"), Manuell (Reiter "Takt & CPU" und "Lüfter").
- Diagramme und Karten werden ohne Weichzeichner gezeichnet, versteckte Seiten zeichnen nicht mit. Das hält Start und Seitenwechsel flüssig.
- Verlauf: Der Daemon hält die letzte Stunde im Speicher, auch wenn die GUI geschlossen ist. Gestrichelte Linien markieren Profilwechsel und manuelle Änderungen. Mit der Maus über ein Diagramm fahren zeigt die Werte.
- Mit der Maus über eine Einstellung fahren (das "?" neben einer Beschriftung oder eine Option wie ein EPP-Wert) zeigt eine kurze Erklärung.
- Sprache: Ein deutsches System zeigt Deutsch, alles andere Englisch. Die Knöpfe *Auto / DE / EN* unten in der Seitenleiste schalten sofort um; die Wahl wird in `~/.config/hwpanel/gui.json` gespeichert. Kommandozeile und Installationsskript folgen ebenfalls der Systemsprache: `hwpanelctl --lang en …` oder die Umgebungsvariable `HWPANEL_LANG=de|en` überschreiben sie.
- Tray: Linksklick öffnet/versteckt das Fenster, das Menü wechselt das Profil. Fenster schließen versteckt es nur, Beenden im Menü oder in der Seitenleiste beendet die GUI.
- Autostart der GUI: Schalter "Beim Login starten" in der Seitenleiste (legt `~/.config/autostart/hwpanel-gui.desktop` an).
- Ohne Tray-Unterstützung der Desktopumgebung (z. B. GNOME ohne AppIndicator-Erweiterung) beendet das Schließen des Fensters die GUI.
- Der Daemon läuft unabhängig von der GUI. Profile und Einstellungen gelten auch bei geschlossener GUI.

## Benutzung

```
hwpanelctl status -w                  # Live-Anzeige
hwpanelctl info                       # Grenzen, Standardwerte, Profile
hwpanelctl gpu --sclk 2300            # GPU-Maximaltakt (MHz)
hwpanelctl gpu --mclk 1000 --power 180
hwpanelctl gpu --perf-level high      # GPU-Takte oben halten ('auto' gibt sie an den Treiber zurück)
hwpanelctl cpu --max-mhz 3500 --turbo off --epp power
hwpanelctl reset [gpu|cpu|fan|all]    # auf Standard
hwpanelctl fan curve 30:40,50:55,80:90        # eigene Lüfterkurve (°C:%), Sensor edge
hwpanelctl fan curve 40:35,70:70,90:100 --sensor junction
hwpanelctl fan auto                   # Treiberautomatik
hwpanelctl apply Gaming               # Profil anwenden
hwpanelctl apply KI
hwpanelctl autostart KI               # beim Start des Daemons anwenden ('none' = aus)
hwpanelctl save Leise --sclk 1800 --power 120
hwpanelctl save Gaming2 --fan-curve 30:40,50:55,65:70,80:90 --fan-sensor edge
hwpanelctl delete Leise
```

Hinweis zum VRAM-Takt: `--mclk` verwendet den sysfs-Wert (z. B. 1124). LACT zeigt das Doppelte (2248).

## Profile

Ein Profil legt den vollständigen Zustand fest: Alles, was nicht aufgeführt ist, wird auf Standard gesetzt.

- `Standard` (eingebaut; die englische GUI zeigt es als "Default"): alles zurück auf Standard.
- `Gaming`: GPU und CPU auf Standardtakt, CPU-EPP `performance`. Bei einer Neuinstallation mit einer AMD-Karte, die eine Leistungsstufe hat, außerdem GPU-Leistungsstufe `high`.
- `KI`: GPU-Maximaltakt 2300 MHz, Rest Standard.

Ein Profil kann die Leistungsstufe einer AMD-Karte auf `high` setzen (GUI: "Leistungsstufe" in der GPU-Spalte, Kommandozeile: `--perf-level high`). Wendest du `Standard` oder ein Profil ohne diese Einstellung an, geht sie zurück auf `auto`.

Hast du hwpanel installiert, bevor es diese Einstellung gab, werden deine Profile nicht verändert. Willst du sie in `Gaming` nutzen, bearbeite das Profil in der GUI, wähle "Hoch" und speichere; die übrigen Einstellungen bleiben erhalten. (`hwpanelctl save` ersetzt das ganze Profil durch nur die angegebenen Optionen.) Version 0.1.0 kennt die Einstellung nicht: Sie ignoriert Profile, die sie enthalten, und entfernt diese beim nächsten Speichern oder Löschen eines Profils aus der Datei. Sichere vor einem Zurückgehen eine Kopie von `profiles.json`.

Profile liegen in `/var/lib/hwpanel/profiles.json`. Nach Suspend/Resume werden die zuletzt gesetzten Werte erneut angewendet.
Die mitgelieferten Profile `Gaming` und `KI` enthalten keine Lüfterkurve (Automatik). Eigene Kurven legst du in der GUI an: Profil bearbeiten, Reiter "Lüfter".

## Lüftersteuerung

- Pro Profil entweder Treiberautomatik (Standard, im Leerlauf meist aus und leise) oder eine eigene Kurve. Ohne Kurve im Profil gilt Automatik. Ein Profil wie "Desktop" ohne Kurve hält die Lüfter im normalen Betrieb leise.
- Kurve: 2 bis 10 Punkte (°C, %), Temperaturen aufsteigend, Prozentwerte nicht fallend, dazwischen linear. Unter dem ersten und über dem letzten Punkt gilt der jeweilige Endwert. Sensor: `edge`, `junction` oder `mem`.
- Im Editor: Punkte ziehen, Doppelklick fügt einen hinzu, Entf löscht den gewählten Punkt, Pfeiltasten verschieben (Umschalt = 5er-Schritte). Die gestrichelte Linie zeigt die aktuelle Temperatur und den dazugehörigen Zielwert.
- Verhalten: Steigt das Ziel, wird sofort geschrieben. Sinkt es, dauert es 5 s und mindestens 2 % Unterschied (verhindert Pendeln).
- Schutz: Die Kurve muss bei 60 °C mindestens 30 % und bei 80 °C mindestens 50 % liefern, sonst wird sie abgelehnt. Ab 100 °C Junction läuft der Lüfter mit 100 % (Aufhebung unter 95 °C), unabhängig von der Kurve.
- Fehlerfall: Sensor nicht lesbar oder Schreibfehler: Automatik, mit Wiederholung. Daemon-Ende, Absturz oder Hänger (systemd-Watchdog, 20 s): Lüfter geht zurück auf Automatik (`ExecStopPost`). Wird `pwm1_enable` von außen zurückgesetzt (z. B. nach Standby), setzt der Daemon die Kurve erneut.
- Die Lüfterkonfiguration wird nicht über einen Daemon-Neustart gespeichert. Nach dem Boot gilt Automatik, bis ein Profil angewendet wird. Für einen festen Start: Schalter "Beim Systemstart anwenden" am Profil oder `hwpanelctl autostart NAME`.
- `lactd` muss deaktiviert bleiben, sonst schreiben beide in `pwm1_enable`/`pwm1`.
- Anpassbar in `/var/lib/hwpanel/config.json` (nach Änderung `sudo systemctl restart hwpanel`): `fan_safety_junction_c` (100), `fan_min_rules` (`[[60, 30], [80, 50]]`), `fan_spindown_s` (5), `fan_threshold_pct` (2).
- 0 % ist im kühlen Bereich erlaubt (Lüfter steht). Die Schutzregeln greifen erst ab 60 °C bzw. 80 °C.

## Grenzen und Verhalten

- Werte über dem Standard werden abgelehnt (GPU-Takt, VRAM-Takt, Power-Limit, CPU-Takt). Spannung wird nie verändert.
- Nach jedem Schreiben liest der Daemon zurück und meldet Abweichungen als Fehler.
- GPU-Leistungsstufe (`power_dpm_force_performance_level`): nur `auto` (der Treiber regelt, Standard) und `high` (die Takte werden auf die höchste Stufe gezwungen). `high` ist kein Übertakten und ändert keine Spannung, aber die Karte verbraucht mehr Strom und wird wärmer, auch wenn sie wenig zu tun hat. Die anderen Stufen des Treibers (`low`, `manual`, `profile_*`) werden nicht angeboten. `high` wird erst nach Takt- und Power-Limit geschrieben, und gar nicht, wenn diese nicht gesetzt werden konnten. Ändern sich Takt-Obergrenzen, während die Karte auf `high` steht, schaltet hwpanel für die Änderung auf `auto` und danach zurück.
- Mit `high` kann bei manchen Systemen Spulenfiepen hörbar werden (ein Surren oder Zirpen aus dem Rechner). Auf dem Testsystem hörte es mit `auto` auf, und auch mit `high` zusammen mit einem GPU-Taktlimit von 2000 MHz.
- Das aktive Profil wird aus dem tatsächlichen Zustand erkannt, eine von einem anderen Programm geänderte Stufe macht sich also dort bemerkbar. hwpanel schreibt sie nicht ständig zurück; nur nach Suspend/Resume werden die zuletzt gesetzten Werte erneut angewendet.
- Wird der Daemon beendet (`systemctl stop`, Herunterfahren, Update), setzt er ein selbst gesetztes `high` zurück auf `auto`; Takt- und Power-Limit bleiben stehen. Nach einem Absturz oder harten Kill bleibt die Stufe, bis du ein Profil anwendest oder neu startest. Nach einem Neustart des Rechners ist sie `auto`, sofern nicht das Profil sie setzt, das beim Systemstart angewendet wird.
- RAM: nur Anzeige.
- Lüfter: nur über Kurve mit Schutzregeln (siehe oben), nie `pwm1_enable=0` (Lüfter aus/Vollgas wird nicht geschrieben).
- Konflikte: `lactd`, `power-profiles-daemon` und GameMode können dieselben Werte ändern (GameMode kann die Leistungsstufe schreiben, wenn seine GPU-Optimierungen eingeschaltet sind).

## Bekannte Einschränkungen

- Nur auf einem System getestet (RDNA 2, `intel_pstate`). Neuere GPUs, `amd-pstate`, ältere systemd-Versionen und andere Distributionen sind ungetestet (siehe [Getestet mit](#getestet-mit)).
- Gesteuert wird nur die erste gefundene AMD-Grafikkarte. Systeme mit mehreren AMD-GPUs (zum Beispiel eine AMD-Grafikeinheit im Prozessor plus eine dedizierte Karte) sind ungetestet.
- Die Takt-Obergrenzen brauchen die Overdrive-Schnittstelle (`pp_od_clk_voltage`), auf manchen Systemen nur mit `amdgpu.ppfeaturemask=0xffffffff`. Ohne sie sollten Überwachung, Power-Limit und Lüfter weiter funktionieren, das ist aber ungetestet.
- Die Lüfterkonfiguration bleibt über einen Daemon-Neustart nicht erhalten: Der Lüfter steht auf Automatik, bis ein Profil angewendet wird (siehe [Lüftersteuerung](#lüftersteuerung)).
- RAM: nur Anzeige. Das Tray-Icon braucht eine Desktopumgebung mit StatusNotifier-Unterstützung.

## Sicherheit

- Der Daemon läuft als root, aber in einem systemd-Sandkasten (`hwpanel.service`): Dateisystem schreibgeschützt (außer `/sys` und `/var/lib/hwpanel`), kein Zugriff auf `/home`, kein Netzwerk (nur der Unix-Socket), nur die root-Rechte `CAP_CHOWN` und `CAP_DAC_OVERRIDE`, Syscall-Filter `@system-service`. `systemd-analyze security hwpanel.service` bewertet die Unit mit 1.9 (OK).
- Die Unit nutzt nur Optionen ab systemd 245. Macht eine Distribution oder ein Python-Build damit Probleme, lässt sich die Härtung per Drop-in lockern (`sudo systemctl edit hwpanel`, z. B. `SystemCallFilter=` leer setzen).
- `ProtectKernelTunables=yes` darf nicht gesetzt werden: `/sys` wäre dann schreibgeschützt, und der Daemon könnte nichts mehr setzen. `tests/test_service_unit.py` prüft das.
- Zugriff auf den Socket hat die Gruppe `socket_group` aus `config.json`. Wer darin ist, kann Takt, Lüfter und Profile ändern, aber nie über die oben genannten Grenzen hinaus.

## Diagnose

```
sudo python3 /usr/local/lib/hwpanel/hwpaneld.py --probe    # liest nur, schreibt nichts
journalctl -u hwpanel -e
```

Lüfter-Rückfall nach einem Absturz prüfen (erst eine Lüfterkurve setzen, dann den Hauptprozess killen; danach muss `pwm1_enable` 2 sein):

```
hwpanelctl fan curve 30:40,50:55,80:90
sudo systemctl kill --kill-whom=main -s KILL hwpanel
cat /sys/class/drm/card*/device/hwmon/hwmon*/pwm1_enable
```

Ohne `--kill-whom=main` tötet systemd auch den `ExecStopPost`-Prozess, der den Lüfter zurücksetzt. Der Test wäre dann wertlos.

Den Lüfter-Rückfall nach einem Hänger prüfst du, indem du den Hauptprozess einfrierst, statt ihn zu töten. Nach der Watchdog-Zeit (20 s) beendet ihn systemd, und `pwm1_enable` muss wieder 2 sein. Lass die GPU dabei im Leerlauf, denn der Lüfter bleibt bis dahin auf seiner letzten Drehzahl:

```
hwpanelctl fan curve 30:40,50:55,80:90
sudo systemctl kill --kill-whom=main -s STOP hwpanel
sleep 25; cat /sys/class/drm/card*/device/hwmon/hwmon*/pwm1_enable
```

Im Journal stehen danach `Watchdog timeout (limit 20s)!` und `code=dumped, status=6/ABRT`. So beendet systemd einen hängenden Prozess, das ist kein zweites Problem. Der Dienst startet nach 3 s von selbst neu.

## Tests

```
python3 -m unittest discover -s tests                 # alles (ohne PySide6 werden die GUI-Tests übersprungen)
QT_QPA_PLATFORM=offscreen python3 -m unittest tests.test_gui_backend tests.test_gui_qml
python3 tests/render_gui.py /tmp/shots                # GUI mit Demo-Daten als PNG rendern
python3 tests/bench_gui.py                            # Zeichenzeiten (Start, Seitenwechsel, Updates) messen
```

## Übersetzungen

Die Quelltexte sind Englisch. Jede Sprache ist eine einfache JSON-Datei `locales/<kürzel>.json`, die den englischen Text auf die Übersetzung abbildet; der Schlüssel `_name` ist der Name der Sprache in ihrer eigenen Sprache. Es gibt keinen Kompilierschritt: Datei anlegen, und die Sprache erscheint in der GUI. Fehlende Einträge fallen auf Englisch zurück. `tests/test_i18n.py` prüft, dass jeder Text im Quellcode übersetzt ist und Platzhalter und Markup übereinstimmen.

Der Daemon selbst hat keine Sprache. Jede Meldung, die er über den Socket sendet, besteht aus einem englischen Text (die Felder `error`, `errors`, `notes` und der `text` eines Ereignisses im Verlauf) und einer Vorlage mit Argumenten (`error_msg`, `errors_msg`, `notes_msg` und die `msg` eines Ereignisses), die GUI und CLI übersetzen. Skripte, die den Socket lesen, können einfach den englischen Text nutzen. Der Zustand der Lüfter-Hardware (`hw_mode`) ist `manual`, `automatic` oder `off`.

## Support und Mitarbeit

- Fehlerberichte und Funktionswünsche: der GitHub-Issue-Tracker dieses Repositorys. Für Fehlerberichte bitte die Vorlage benutzen: Sie fragt Version, Distribution, Kernel, Hardware und Logs ab und nennt die Befehle dafür.
- Pull Requests: siehe [CONTRIBUTING.de.md](CONTRIBUTING.de.md).
- Sicherheitsprobleme und andere vertrauliche Anliegen: bitte nicht über öffentliche Issues, siehe [SECURITY.de.md](SECURITY.de.md).
- Ich bemühe mich, innerhalb weniger Tage zu antworten, kann es aber nicht versprechen.

## KI-Unterstützung

Dieses Projekt wurde mit umfangreicher KI-Unterstützung entwickelt (Claude Code von Anthropic). Ich verstehe und pflege den gesamten Code, teste Änderungen selbst und behebe Fehler.

## Lizenz

Copyright (C) 2026 shadoweagle

hwpanel steht unter der [GNU General Public License, Version 3 oder (nach deiner Wahl) jeder späteren Version](LICENSE) (GPL-3.0-or-later).
Daemon und CLI brauchen nur die Python-Standardbibliothek. Die GUI nutzt PySide6 (LGPL) als Bibliothek, `dmidecode` wird als eigenes Programm aufgerufen.
