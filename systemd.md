---
title: systemd auf Debian 13 / systemd on Debian 13
permalink: /systemd.html
---

[← Startseite / Home](./)

# systemd auf Debian 13 / systemd on Debian 13

systemd startet und verwaltet Dienste, Timer und weitere Systemressourcen. Debian 13 verwendet systemd standardmäßig als Init-System. In Containern oder abweichenden Installationen kann ein anderes Init-System laufen.

systemd starts and manages services, timers and other system resources. Debian 13 uses systemd as its default init system. Containers or custom installations may use a different init system.

## Inhalt / Contents

- [Grundlagen / Basics](#basics)
- [Dienste / Services](#services)
- [Logs / Journal](#journal)
- [Konfiguration / Configuration](#configuration)
- [Timer / Timers](#timers)
- [Systemstart / Boot](#boot)
- [Benutzerdienste / User services](#user-services)
- [Neustart und Herunterfahren / Reboot and shutdown](#power)
- [Fehlersuche / Troubleshooting](#troubleshooting)
- [Dokumentation / Documentation](#documentation)

<a id="basics"></a>
## Grundlagen / Basics

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `ps -p 1 -o comm=` | Init-Prozess anzeigen; bei systemd steht hier `systemd`. | Show the init process; displays `systemd` when in use. |
| `systemctl --version` | Installierte systemd-Version anzeigen. | Show the installed systemd version. |
| `systemctl status` | Übersicht des Systemzustands anzeigen. | Show overall system status. |
| `systemctl is-system-running` | Zustand wie `running` oder `degraded` ausgeben. | Print a state such as `running` or `degraded`. |
| `systemctl list-units --type=service` | Geladene, standardmäßig aktive Dienste anzeigen. | List loaded services, active ones by default. |
| `systemctl list-units --type=service --all` | Auch inaktive geladene Dienste anzeigen. | Include inactive loaded services. |
| `systemctl list-unit-files --type=service` | Installierte Service-Unit-Dateien und Aktivierungszustand anzeigen. | List installed service unit files and their enablement state. |
| `systemctl --failed` | Fehlgeschlagene Units anzeigen. | List failed units. |

Eine **Unit** ist eine von systemd verwaltete Ressource: `.service` für Dienste, `.timer` für Zeitsteuerung, `.socket` für Socket-Aktivierung und `.target` für Gruppen von Units. Bei Dienstbefehlen kann `.service` meist entfallen.

A **unit** is a resource managed by systemd: `.service` for services, `.timer` for scheduling, `.socket` for socket activation and `.target` for groups of units. Most service commands allow omitting `.service`.

<a id="services"></a>
## Dienste / Services

Die Beispiele verwenden `ssh.service`, den OpenSSH-Serverdienst unter Debian. Er ist nur vorhanden, wenn `openssh-server` installiert ist. Den Namen für andere Dienste entsprechend ersetzen.

Examples use `ssh.service`, Debian's OpenSSH server service. It exists only if `openssh-server` is installed. Substitute the appropriate name for other services.

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `systemctl status ssh.service` | Status und letzte Logmeldungen anzeigen; mit `q` beenden. | Show status and recent log messages; press `q` to exit. |
| `systemctl is-active ssh.service` | Prüfen, ob der Dienst aktiv ist. | Check whether the service is active. |
| `systemctl is-enabled ssh.service` | Aktivierungszustand für den Systemstart prüfen. | Check the service's boot enablement state. |
| `sudo systemctl start ssh.service` | Dienst jetzt starten. | Start the service now. |
| `sudo systemctl stop ssh.service` | Dienst jetzt stoppen. | Stop the service now. |
| `sudo systemctl restart ssh.service` | Dienst stoppen und wieder starten; startet auch einen inaktiven Dienst. | Stop and start the service; also starts an inactive service. |
| `sudo systemctl reload ssh.service` | Dienstkonfiguration ohne vollständigen Neustart laden, sofern unterstützt. | Reload service configuration without a full restart, if supported. |
| `sudo systemctl reload-or-restart ssh.service` | Konfiguration neu laden; falls nicht unterstützt, Dienst neu starten. | Reload configuration; restart the service if reloading is unsupported. |
| `sudo systemctl enable ssh.service` | Start über die in der Unit definierten Installationsverknüpfungen aktivieren. | Enable startup through the unit's installation links. |
| `sudo systemctl disable ssh.service` | Diese Startverknüpfungen entfernen; laufenden Dienst nicht stoppen. | Remove those startup links; does not stop a running service. |
| `sudo systemctl enable --now ssh.service` | Aktivieren und sofort starten. | Enable and start immediately. |
| `sudo systemctl disable --now ssh.service` | Deaktivieren und sofort stoppen. | Disable and stop immediately. |
| `sudo systemctl mask ssh.service` | Unit sperren, auch gegen Start durch Abhängigkeiten. | Block the unit, including starts through dependencies. |
| `sudo systemctl unmask ssh.service` | Sperre entfernen; startet oder aktiviert den Dienst nicht. | Remove the block; does not start or enable the service. |

**DE:** `start` wirkt jetzt, `enable` auf künftige Aktivierung. `disable` verhindert nicht jede Aktivierung, etwa durch Abhängigkeiten oder Sockets. `mask` stoppt einen laufenden Dienst ohne `--now` nicht. `static` ist bei `is-enabled` ein regulärer Zustand: Die Unit hat keine eigenen Aktivierungsanweisungen. Änderungen am SSH-Dienst können den Fernzugriff beeinträchtigen; vorher Konfiguration mit `sudo sshd -t` prüfen und einen alternativen Zugang bereithalten.

**EN:** `start` acts now; `enable` affects future activation. `disable` does not prevent all activation, for example through dependencies or sockets. Without `--now`, `mask` does not stop a running service. `static` is a normal `is-enabled` state: the unit has no installation instructions of its own. Changes to SSH may affect remote access; validate configuration with `sudo sshd -t` first and keep alternative access available.

<a id="journal"></a>
## Logs / Journal

`sudo` ermöglicht Zugriff auf das vollständige Systemjournal. Ohne entsprechende Gruppenrechte sieht ein Benutzer gegebenenfalls nur eigene Meldungen.

`sudo` grants access to the full system journal. Without appropriate group membership, users may see only their own messages.

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `sudo journalctl -b` | Logs des aktuellen Systemstarts anzeigen. | Show logs from the current boot. |
| `sudo journalctl -b -1` | Logs des vorherigen Systemstarts anzeigen, sofern gespeichert. | Show logs from the previous boot, if retained. |
| `sudo journalctl --list-boots` | Verfügbare Systemstarts auflisten. | List retained boots. |
| `sudo journalctl -u ssh.service -b` | Dienstlogs seit dem aktuellen Systemstart anzeigen. | Show service logs from the current boot. |
| `sudo journalctl -u ssh.service -n 50 --no-pager` | Letzte 50 Meldungen ohne Pager anzeigen. | Show the last 50 messages without a pager. |
| `sudo journalctl -u ssh.service -f` | Neue Dienstmeldungen live verfolgen; `Ctrl+C` beendet die Anzeige. | Follow new service messages; exit with `Ctrl+C`. |
| `sudo journalctl -p err -b` | Fehler und schwerwiegendere Meldungen dieses Systemstarts anzeigen. | Show errors and more severe messages from this boot. |
| `sudo journalctl --since "1 hour ago"` | Meldungen der letzten Stunde anzeigen. | Show messages from the last hour. |
| `sudo journalctl -k -b` | Kernelmeldungen dieses Systemstarts anzeigen. | Show kernel messages from this boot. |
| `sudo journalctl --disk-usage` | Speicherbelegung der Journaldateien anzeigen. | Show journal disk usage. |

**Alte Logs löschen / Delete old logs:**

```bash
sudo journalctl --rotate --vacuum-time=14d
```

**DE:** Rotiert aktive Journaldateien und entfernt archivierte Journaldateien, die älter als 14 Tage sind. Das löscht Diagnoseinformationen unwiderruflich. Dies ist eine einmalige Bereinigung, keine dauerhafte Aufbewahrungsregel. Frühere Boots sind nur verfügbar, wenn die Logs erhalten bleiben; persistente Speicherung wird über `journald.conf` beziehungsweise dessen Drop-ins konfiguriert.

**EN:** Rotates active journal files and removes archived journal files older than 14 days. This permanently deletes diagnostic information. It is a one-time cleanup, not a persistent retention policy. Earlier boots are available only if logs are retained; persistent storage is configured through `journald.conf` or its drop-ins.

<a id="configuration"></a>
## Konfiguration / Configuration

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `systemctl cat ssh.service` | Unit-Datei und Drop-ins anzeigen. | Show the unit file and drop-ins. |
| `systemctl show ssh.service -p FragmentPath -p DropInPaths` | Pfade zur Unit-Datei und zu Ergänzungen anzeigen. | Show paths to the unit file and drop-ins. |
| `systemctl show ssh.service -p ActiveState -p SubState` | Maschinenlesbare Zustandswerte anzeigen. | Show machine-readable state properties. |
| `sudo systemctl edit ssh.service` | Lokale Ergänzung als Drop-in im Editor bearbeiten. | Edit a local override as a drop-in. |
| `sudo systemctl daemon-reload` | Geänderte Unit-Dateien einlesen; Dienste nicht neu starten. | Reload changed unit files; does not restart services. |
| `systemctl list-dependencies ssh.service` | Abhängigkeiten anzeigen. | Show dependencies. |
| `systemctl list-dependencies --reverse ssh.service` | Rückwärtige Abhängigkeiten geladener Units anzeigen. | Show reverse dependencies of loaded units. |

**DE:** Unter Debian 13 liegen Paket-Units üblicherweise in `/usr/lib/systemd/system/`; `/lib/systemd/system/` kann auf denselben Ort verweisen. Paketdateien nicht direkt bearbeiten. Lokale System-Units und Drop-ins gehören nach `/etc/systemd/system/`. `systemctl edit` lädt die Unit-Konfiguration nach dem Speichern automatisch neu. Nach manuellen Dateiänderungen `daemon-reload` ausführen. Geänderte Diensteinstellungen benötigen anschließend je nach Änderung einen Reload oder Neustart des Dienstes.

**EN:** On Debian 13, package units usually reside in `/usr/lib/systemd/system/`; `/lib/systemd/system/` may point to the same location. Do not edit package files directly. Local system units and drop-ins belong in `/etc/systemd/system/`. `systemctl edit` automatically reloads unit configuration after saving. Run `daemon-reload` after manual file changes. Applying changed service settings then requires a service reload or restart, depending on the change.

<a id="timers"></a>
## Timer / Timers

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `systemctl list-timers --all` | Geladene Timer mit letzten und nächsten Ausführungen anzeigen. | List loaded timers with previous and next execution times. |
| `systemctl list-unit-files --type=timer` | Installierte Timer-Dateien anzeigen. | List installed timer unit files. |
| `systemctl status apt-daily.timer` | Zeitplanung des APT-Download-Timers prüfen, sofern installiert. | Inspect the APT download timer schedule, if installed. |
| `systemctl cat apt-daily.timer` | Timerdefinition und mögliche zufällige Verzögerung ansehen. | Inspect the timer definition and possible randomized delay. |
| `sudo journalctl -u apt-daily.service -b` | Logs des zugehörigen Dienstes anzeigen. | Show logs from the associated service. |
| `systemd-analyze calendar 'Mon..Fri 08:00'` | Kalenderausdruck prüfen und nächste Ausführung berechnen. | Validate a calendar expression and calculate the next occurrence. |

**DE:** Ein Timer aktiviert typischerweise eine gleichnamige Service-Unit. Einen Timer startet man mit `sudo systemctl start NAME.timer`; dauerhaft aktivieren und sofort starten lässt er sich mit `sudo systemctl enable --now NAME.timer`. `NAME` vorher ersetzen. Kalenderzeiten verwenden ohne explizite Zeitzone die lokale Systemzeit.

**EN:** A timer typically activates a service unit of the same name. Start a timer with `sudo systemctl start NAME.timer`; use `sudo systemctl enable --now NAME.timer` to enable and start it. Replace `NAME` first. Calendar times use the system's local time zone unless a time zone is specified.

<a id="boot"></a>
## Systemstart / Boot

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `systemd-analyze time` | Gemessene Dauer des Systemstarts anzeigen. | Show measured boot duration. |
| `systemd-analyze blame` | Units nach gemessener Aktivierungsdauer sortieren. | Sort units by measured activation duration. |
| `systemd-analyze critical-chain` | Zeitkritische Aktivierungskette anzeigen. | Show the time-critical activation chain. |
| `systemctl get-default` | Standard-Target für den Systemstart anzeigen. | Show the default boot target. |
| `sudo systemctl set-default multi-user.target` | Künftigen Systemstart ohne grafisches Standard-Target konfigurieren. | Configure future boots to use the non-graphical multi-user target. |
| `sudo systemctl set-default graphical.target` | Grafisches Standard-Target setzen; benötigt eine installierte grafische Umgebung. | Set the graphical default target; requires an installed graphical environment. |

**DE:** `set-default` wechselt den laufenden Betriebszustand nicht. `blame` erklärt nicht allein die gesamte Startdauer: Units starten parallel und manche Wartezeiten werden nicht erfasst.

**EN:** `set-default` does not change the current operating state. `blame` alone does not explain total boot duration: units start in parallel and some waiting times are not captured.

<a id="user-services"></a>
## Benutzerdienste / User services

Diese Befehle als betroffener Benutzer ohne `sudo` ausführen. `NAME` durch einen vorhandenen Benutzerdienst ersetzen.

Run these commands as the relevant user without `sudo`. Replace `NAME` with an existing user service.

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `systemctl --user list-units --type=service` | Dienste des eigenen Benutzermanagers anzeigen. | List services in your user manager. |
| `systemctl --user status NAME.service` | Status eines Benutzerdienstes anzeigen. | Show a user service's status. |
| `systemctl --user enable --now NAME.service` | Benutzerdienst aktivieren und starten. | Enable and start a user service. |
| `systemctl --user daemon-reload` | Geänderte Benutzer-Units einlesen. | Reload changed user unit files. |
| `journalctl --user -u NAME.service` | Journal eines Benutzerdienstes anzeigen. | Show a user service's journal. |
| `loginctl user-status` | Eigene Sitzungen und Benutzerprozesse anzeigen. | Show your sessions and user processes. |

**DE:** Eigene Unit-Dateien liegen üblicherweise in `~/.config/systemd/user/`. Mit `sudo loginctl enable-linger BENUTZER` darf dessen Benutzermanager bereits beim Booten starten und nach der Abmeldung weiterlaufen; `BENUTZER` ersetzen. Rückgängig: `sudo loginctl disable-linger BENUTZER`.

**EN:** Personal unit files usually reside in `~/.config/systemd/user/`. `sudo loginctl enable-linger USER` allows that user's manager to start at boot and remain running after logout; replace `USER`. Undo with `sudo loginctl disable-linger USER`.

<a id="power"></a>
## Neustart und Herunterfahren / Reboot and shutdown

**DE:** Die folgenden Befehle unterbrechen die Arbeit auf dem gesamten Rechner. Offene Dateien vorher speichern und andere Benutzer berücksichtigen.

**EN:** The following commands interrupt work across the entire machine. Save open files and consider other users first.

| Befehl / Command | Deutsch | English |
| --- | --- | --- |
| `sudo systemctl reboot` | System neu starten. | Reboot the system. |
| `sudo systemctl poweroff` | System herunterfahren und ausschalten. | Shut down and power off the system. |
| `systemd-inhibit --list` | Aktuelle Sperren gegen Herunterfahren oder Schlafzustände anzeigen. | List current shutdown or sleep inhibitors. |

<a id="troubleshooting"></a>
## Fehlersuche / Troubleshooting

Empfohlene Reihenfolge für einen fehlerhaften Dienst / Suggested sequence for a failing service:

```bash
systemctl --failed
systemctl status ssh.service --no-pager -l
sudo journalctl -u ssh.service -b -n 100 --no-pager
systemctl cat ssh.service
```

**DE:** Zuerst Logs und Konfiguration prüfen und die Ursache beheben. Bei SSH lässt sich die Konfiguration mit `sudo sshd -t` prüfen. Danach den Dienst bei Bedarf neu starten. Der folgende Befehl löscht den Fehlerstatus und setzt auch die Startlimit-Zähler zurück; er repariert und startet den Dienst nicht:

**EN:** Inspect logs and configuration first and fix the cause. For SSH, validate configuration with `sudo sshd -t`. Then restart the service if needed. The following command clears the failed state and resets start-rate counters; it does not repair or start the service:

```bash
sudo systemctl reset-failed ssh.service
```

**DE:** `is-active`, `is-enabled` und `status` können bei inaktiven oder fehlgeschlagenen Units einen von null verschiedenen Exit-Code liefern. Das ist bei Skripten zu berücksichtigen.

**EN:** `is-active`, `is-enabled` and `status` can return a nonzero exit code for inactive or failed units. Account for this in scripts.

<a id="documentation"></a>
## Dokumentation / Documentation

Die lokal installierten Handbuchseiten passen zur installierten Version / Locally installed manual pages match the installed version:

```bash
man systemctl
man journalctl
man systemd.unit
man systemd.service
man systemd.timer
man systemd.time
man journald.conf
```

- [Debian 13: systemctl(1)](https://manpages.debian.org/trixie/systemctl)
- [Debian 13: journalctl(1)](https://manpages.debian.org/trixie/journalctl)
- [Debian 13: systemd.timer(5)](https://manpages.debian.org/trixie/systemd.timer)
- [Debian Wiki: systemd](https://wiki.debian.org/systemd)

[← Startseite / Home](./)
