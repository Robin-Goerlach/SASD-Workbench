# AGENTS.md – Deutsche Fassung

Dieses Repository enthält den gemeinsamen Kern (Core) der SASD-Workbench-Produktfamilie.

## Vor Änderungen am Code lesen

Bei Änderungen an Architektur oder Datenmodell sind folgende Dokumente zu lesen:

- `docs/010_Lastenheft.md`
- `docs/020_Pflichtenheft_MVP.md`
- `docs/030_Architektur_Dokument.md`
- `docs/040_Database_Design.md`
- `docs/045_Cross_Cutting_Features.md`
- `docs/046_Study_Workflows_and_Personal_Development.de.md` (QS/ST/WC/PT und Abnahmefälle)
- `docs/050_Development_Roadmap.md`
- `docs/060_Developer_Guide.md`
- `docs/070_Test_Strategy.md`

## Zentrale Architekturregel

Der gemeinsame Core muss profilneutral bleiben. Füge keine bibel-, Linux-, labor-, rezept-, prompt-, gesundheits- oder anderweitig profilspezifischen Regeln zu `SASD.Workbench.Domain` hinzu, sofern die Anforderung nicht tatsächlich allen Workbench-Produkten gemeinsam ist.

Abhängigkeitsrichtung:

```text
WinForms -> Application -> Domain
Infrastructure -> Application + Domain
```

Das Domain-Projekt darf keine Referenzen auf SQLite, Windows Forms, das Dateisystem, die Verarbeitung von Kommandozeilenargumenten oder profilspezifische Hosts enthalten.

## Gemeinsame Host-Komposition

Hosts müssen `AddSasdWorkbenchCore(...)` aus `SASD.Workbench.Infrastructure.DependencyInjection` als kanonische Registrierung des gemeinsamen lokalen Core verwenden.

Ein spezialisierter Workbench-Host darf nach der gemeinsamen Core-Registrierung eigene UI-, Profil- und Moduldienste hinzufügen. Kopiere die Verdrahtung der SQLite-Repositories und -Dienste nicht in jeden zukünftigen Biblical-, Health-, Admin-, Research- oder Engineering-Host. Wird ein neuer profilneutraler Core-Dienst hinzugefügt, registriere ihn zentral und erweitere den Smoke-Test für die Komposition.

Der Host bleibt dafür verantwortlich, das Workbench-Datenstammverzeichnis auszuwählen und Datenbankmigrationen vor dem Start der UI auszuführen. Hostspezifische Konfigurationsmechanismen wie WinForms-Kommandozeilenoptionen müssen im Host verbleiben. Übergib die daraus resultierenden `WorkbenchDataPaths` an den gemeinsamen Core, anstatt dem Core beizubringen, wie ein bestimmter Host konfiguriert wurde.

Beim Start für Abnahme- oder Testzwecke muss eine fehlerhafte Konfiguration des Datenstammverzeichnisses den Start sicher abbrechen (Fail Closed). Es darf niemals stillschweigend auf das normale Benutzerdatenverzeichnis zurückgefallen werden, nachdem der Aufrufer ausdrücklich versucht hat, ein isoliertes Stammverzeichnis auszuwählen.

## Build und Verifikation

Verwende das in `global.json` festgelegte SDK.

```text
dotnet restore SASD-Workbench.slnx
dotnet build SASD-Workbench.slnx --configuration Release --no-restore
dotnet run --project tests/SASD.Workbench.Domain.Tests/SASD.Workbench.Domain.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.Application.Tests/SASD.Workbench.Application.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.Infrastructure.Tests/SASD.Workbench.Infrastructure.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.WinForms.Tests/SASD.Workbench.WinForms.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.SmokeTests/SASD.Workbench.SmokeTests.csproj --configuration Release --no-build
```

Der V1-Core-Smoke-Test muss mit wenigen Paketabhängigkeiten auskommen und einen echten SQLite-Persistenz-Roundtrip prüfen. Er löst außerdem die produktive Core-Registrierung auf, damit Abweichungen im Composition Root durch CI erkannt werden. Gezielte Domain-/Application-/Infrastructure-/Host-Tests sollen kleinere Regressionen bereits vor der Smoke-Test-Prüfstufe erkennen.

## Datenbankänderungen

- Ändere niemals eine bereits veröffentlichte Migration, um ein installiertes Schema zu verändern.
- Füge stattdessen eine neue nummerierte Migration hinzu.
- Halte `PRAGMA foreign_keys = ON` bei jeder Verbindung aktiviert.
- SQL gehört in die Repositories; UI-Ereignishandler dürfen niemals SQL direkt ausführen.
- Speichere GUIDs als kanonischen Text und Zeitstempel als UTC-Text im ISO-8601-Format, sofern kein akzeptiertes ADR dies ändert.
- Erhalte die optimistischen Versionsprüfungen auf Grundlage der vom Aufrufer beobachteten Version über die Application-Schicht hinweg und wiederhole sie beim Aktualisieren veränderlicher Project-/Entry-Datensätze atomar in den SQLite-Repositories.

## UI-Regeln

Das WinForms-Projekt ist ein Host und keine Schicht für Geschäftslogik.

Ereignishandler dürfen Eingaben erfassen, Application-Dienste aufrufen und Ergebnisse darstellen. Sie dürfen keine Persistenz-, Export-, Backup- oder profilspezifischen Geschäftsregeln enthalten.

Bevorzuge beim Ausbau von V1 spezialisierte Steuerelemente und Dialoge, anstatt `MainForm` fortlaufend zu vergrößern. Gemeinsame Anwendungsfälle gehören unterhalb der UI-Schicht, damit spätere Workbench-Hosts sie wiederverwenden können.

Nichtvisuelle Host-Belange wie die Verarbeitung von Startoptionen dürfen in `SASD.Workbench.WinForms.Tests` getestet werden; diese Tests sind nicht mit vollständiger UI-Automatisierung gleichzusetzen.

## Definition of Done für Core-/Host-Änderungen

Eine Änderung ist erst abgeschlossen, wenn:

1. sie mit als Fehler behandelten Warnungen kompiliert;
2. die relevanten gezielten Domain-/Application-/Infrastructure-/Host-Tests erfolgreich sind;
3. der V1-Core-Smoke-Test erfolgreich ist;
4. Datenbankänderungen erforderliche Migrationen enthalten;
5. öffentliche Core-Klassen und -Methoden eine nützliche XML-Dokumentation besitzen;
6. die Änderung keine vermeidbare profil- oder hostspezifische Kopplung in den Core einführt;
7. die relevante Dokumentation bei Änderungen an Architektur oder Anforderungen aktualisiert wurde.

## Vorgaben für Studien- und Übungsabläufe

Für QS/ST/WC/PT 046 lesen und Anforderungs-IDs in Umsetzung und PR referenzieren. Entry/Vorlagen/typisierte Beziehungen vor neuer Speicherung wiederverwenden. Studienart, Umfang, Arbeitsstatus, Erkenntnisstand und Herkunft sind unabhängig; ID bei Erweiterung und Verselbstständigung erhalten. Kein isolierter QuickStudy-Speicher und keine Duplikate nur wegen eines Side Tracks. Persistierte Links vom Navigationszustand trennen; Entwürfe sichern, Rückkehr ermöglichen, Hierarchiezyklen verhindern. Bibelstellen, Urtextinterpretation und geistige Inhalte im Fachprofil halten; zugeordnete Belege und Auslegungen ohne Lehrzwang vergleichen. Übungen freiwillig, keine moralischen/geistigen Punkte, Ranglisten, Schuldzuweisungen oder erzwungene Teilnahme. Private Reflexionen nicht über Logs, Suchvorschauen, gewöhnliche geteilte Exporte, Benachrichtigungen, Telemetrie, KI oder Sync offenlegen; tatsächliche Datenschutzgrenze vor Bewerbung implementieren und testen. Nur fiktive Testdaten. Verschlüsselung, Mobil/Sync, dedizierte Studienoberfläche und andere Funktionen nicht vor Umsetzung/Abnahme behaupten. V1-Abnahmeergebnisse müssen Tatsachen bleiben. Verknüpfte Anforderungen, Architektur, Persistenz, Roadmap, Tests und vorhandene Sprachfassungen aktualisieren.
