# Versions-Historie

- 3.0.1 @ 23.12.2026 15:23
  - Änderung: Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ im neuen Panel „Protokollierung und Debug“ statt im Experten-Bereich
  - Fix: fehlende Übersetzungen im Formular
  - interne Änderungen
    - Übersetzungsdateien: eindeutige Gliederungs-Marker (gültiges JSON)
  - update submodule CommonStubs
    - Panel „Protokollierung und Debug“ mit Modul-Informationen/Ressourcenverbrauch, verdeckte Felder mit _einblenden_, Zuordnung des WebHooks prüfbar, Datenfluss-Helfer, Listen im Formular (Referenzen, Ressourcenverbrauch) 5 bis 20 Zeilen hoch

- 3.0 @ 19.12.2026 14:17
  - Änderung: Umstellung auf die Basisklasse `IPSModuleStrict`
    - die Statusvariablen sind schreibgeschützt, `SetValue()` aus eigenen Skripten ist nicht mehr möglich
  - Änderung: `Syslog_Message()` liefert jetzt _true_ bzw. _false_ (bisher _-1_ bei einem Fehler)
  - Änderung: Mindestversion Symcon 8.2
  - interne Änderungen
  - update submodule CommonStubs
    - Unterstützung von `IPSModuleStrict`

- 2.22 @ 18.12.2026 15:11
  - Neu: optional Darstellungen statt Variablenprofilen für die Variablen mit Standardprofilen (ab Symcon 9.0; Voreinstellung bei neuen Instanzen)
  - Änderung: Konfigurationsformular: Modul-Informationen und Ressourcenverbrauch im Experten-Bereich, Version in der Kopfzeile
  - Änderung: Mindestversion Symcon 8.0
  - update submodule CommonStubs
    - Neu: MaskSecrets() und Geheimnisse im Debug, GetOAuthState()
    - Darstellungen statt Variablenprofilen
    - Formular: Panel „Protokollierung und Debug“, Modul-Informationen als Dialog und auch im Debug
    - bestehende Instanzen behalten beim Update die Variablenprofile (über `Migrate()`)

- 2.21 @ 01.12.2026 17:21
  - Fix: Timer wurde nach Systemstart auch bei deaktivierter bzw. ungültig konfigurierter Instanz gestartet
  - Fix: bei "memory_limit" ohne Begrenzung (-1) oder in GB wurde jeder Snapshot als zu groß verworfen
  - Fix: Fehlermeldungen von _Message()_ nennen den übergebenen statt des Default-Wertes von Severity/Facility
  - Fix: Socket wurde bei einem Sendefehler nicht geschlossen
  - Fix: Fehler bei der Debug-Ausgabe von nicht dekodierbaren Snapshot-Daten
  - Fix: Syslog-Format BSD erzeugt nun eine Nachricht gemäß RFC3164 ("<pri>Mmm dd hh:mm:ss host program: msg"); bisher wurde ein IETF-Header gesendet
  - interne Änderungen
    - Versions-Historie aus README.md nach CHANGELOG.md verlagert
    - GitHub-Action (Style-Check) entfernt
  - update submodule CommonStubs
    - Fix: _GetArrayElem()_ liefert den Default, wenn die Daten kein Array sind
    - Neu: _GetOAuthState()_, _CheckOAuthState()_, _ClearOAuthState()_
    - GitHub-Action und Submodul .style entfernt

- 2.20 @ 11.05.2026 15:02
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 2.19 @ 03.01.2025 14:17
  - Verbesserung: Unterstützung von BSD und IETF-Syslog-Format
  - interne Änderung
  - update submodule CommonStubs

- 2.18 @ 06.02.2024 09:46
  - Verbesserung: Angleichung interner Bibliotheken anlässlich IPS 7
  - update submodule CommonStubs

- 2.17 @ 03.11.2023 11:06
  - Neu: Ermittlung von Speicherbedarf und Laufzeit (aktuell und für 31 Tage) und Anzeige im Panel "Information"
  - update submodule CommonStubs

- 2.16  @ 06.07.2023 09:41
  - Neu: Ergänzung der Nachricht um die Angabe, das diese UTF8-kodiert ist (mittels UTF8-BOM (Byte Order Mark))
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 2.15 @ 09.01.2023 17:17
  - Neu: Instanz-Funktionen stehen nun auch als Aktion zur Verfügung
  - update submodule CommonStubs

- 2.14.1 @ 07.10.2022 13:59
  - update submodule CommonStubs
    Fix: Update-Prüfung wieder funktionsfähig

- 2.14 @ 19.08.2022 10:49
  - Absicherung gegen Fehler bei zu großem Memory-Bedarf bei extrem großem Snapshot
    Es gibt dann keine Fehler mehr, jedoch werden Nachrichten aus diesen Snapshot nicht mehr weitergeleitet
  - update submodule CommonStubs

- 2.13 @ 07.07.2022 12:04
  - einige Funktionen (GetFormElements, GetFormActions) waren fehlerhafterweise "protected" und nicht "private"
  - interne Funktionen sind nun private und ggfs nur noch via IPS_RequestAction() erreichbar
  - Fix: Angabe der Kompatibilität auf 6.2 korrigiert
  - Verbesserung: IPS-Status wird nur noch gesetzt, wenn er sich ändert
  - Verbesserung: Feld 'MSGID' der Syslog-Nachricht bleibt nun leer
  - update submodule CommonStubs

- 2.12.2 @ 17.05.2022 15:38
  - update submodule CommonStubs
    Fix: Absicherung gegen fehlende Objekte

- 2.12.1 @ 10.05.2022 15:06
  - update submodule CommonStubs

- 2.12 @ 06.05.2022 10:03
  - IPS-Version ist nun minimal 6.0
  - Anzeige der Modul/Bibliotheks-Informationen, Referenzen und Timer
  - Implememtierung einer Update-Logik
  - Überlagerung von Translate und Aufteilung von locale.json in 3 translation.json (Modul, libs und CommonStubs)
  - diverse interne Änderungen

- 2.11 @ 01.02.2021 16:40
  - PHP_CS_FIXER_IGNORE_ENV=1 in github/workflows/style.yml eingefügt
  - Bugfix zu 2.10 (statische Konstante)

- 2.10 @ 23.07.2020 15:56
  - LICENSE.md hinzugefügt
  - interne Funktionen sind nun "private"
  - define's durch statische Klassen-Variablen ersetzt
  - lokale Funktionen aus common.php in locale.php verlagert

- 2.9 @ 30.12.2019 10:56
  - Anpassungen an IPS 5.3
    - Formular-Elemente: 'label' in 'caption' geändert

- 2.8 @ 06.12.2019 07:35
  - 'Zeitstempel der letzten Nachricht' wird nicht mehr gelöscht, wenn keine Nachricht zu übertragen war

- 2.7 @ 30.10.2019 17:59
  - Umlaut-Problem bei der Übertragung von IPS-Messages gefixed

- 2.6 @ 10.10.2019 17:27
  - Anpassungen an IPS 5.2
    - IPS_SetVariableProfileValues(), IPS_SetVariableProfileDigits() nur bei INTEGER, FLOAT
    - Dokumentation-URL in module.json
  - Umstellung auf strict_types=1
  - Umstellung von StyleCI auf php-cs-fixer

- 2.5 @ 09.08.2019 14:32
  - Schreibfehler korrigiert

- 2.4 @ 02.05.2019 19:31
  - fehlende Übersetzungen (für IS_DELETING, IS_DELETING)

- 2.3 @ 29.03.2019 16:19
  - SetValue() abgesichert

- 2.2 @ 20.03.2019 20:27
  - Konfigurations-Element IntervalBox -> NumberSpinner
  - Anpassungen IPS 5

- 2.1 @ 02.03.2019 09:24
  - Anpassungen IPS 5, Abspaltung Branch _ips_4.4_
  - Protokollierung aller IPS-Protokoll-Messages ...

- 1.1 @ 17.09.2018 17:47
  - Versionshistorie dazu,
  - define's der Variablentypen,
  - Schaltfläche mit Link zu README.md im Konfigurationsdialog

- 1.0 @ 25.03.2018 10:07
  - Initiale Version
