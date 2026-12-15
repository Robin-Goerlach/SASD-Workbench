# SASD Workbench – Test Strategy

> **Status:** Working Strategy  
> **Stand:** 2026-09-13  
> **Scope:** gemeinsamer Workbench Core, Infrastructure und erster WinForms-Host

## 1. Ziel

Die Teststrategie soll verhindern, dass die gemeinsame Workbench-Codebasis zwar kompiliert, aber bei Domain-Regeln, Use Cases, Migration, Persistenz, Host-Konfiguration, Recovery oder Wiederverwendung auseinanderläuft.

Für den Core und den ersten Desktop-Host sind insbesondere wichtig:

- schnelle Domain-/Application-Regeltests,
- reale SQLite-Roundtrips,
- Migrationen,
- Concurrency,
- kontrollierter File Storage,
- Backup/Restore,
- transaktionale Activity History,
- profile-neutrale Domain-/Application-Regeln,
- sichere Host-Konfiguration vor Migration/DI,
- identische Dependency-Injection-Konfiguration in Host und Integrationstests.

## 2. Aktueller Teststand

Die Testlandschaft ist in fünf ausführbare Projekte aufgeteilt:

```text
tests/
  SASD.Workbench.Domain.Tests/
  SASD.Workbench.Application.Tests/
  SASD.Workbench.Infrastructure.Tests/
  SASD.Workbench.WinForms.Tests/
  SASD.Workbench.SmokeTests/
```

### Domain Tests

Schnelle xUnit-v3-Tests ohne Datenbank oder Dateisystem. Sie sichern Validierung, Lifecycle, Versionierung und offene Core-Vokabulare ab.

### Application Tests

Schnelle xUnit-v3-Tests mit kleinen In-Memory-Fakes. Sie prüfen Use-Case-Regeln unabhängig vom konkreten Persistence Adapter, insbesondere Profil-/Projektgrenzen, normale Content-Management-Regeln und den caller-seitigen Optimistic-Concurrency-Vertrag.

### Infrastructure Tests

xUnit-v3-Integrationstests gegen echte temporäre SQLite-Datenbanken und echtes temporäres File-I/O. Sie verwenden die produktive `AddSasdWorkbenchCore(...)` Registrierung und konzentrieren sich auf technische Verträge und Fehlerpfade.

### WinForms Host Tests

Nichtvisuelle xUnit-v3-Tests für Host-Konfiguration. Sie starten **keine** Form und sind keine UI-Automation.

Aktuell sichern sie die Startup-Argumente ab:

- normaler Start ohne Override,
- beide `--data-root`-Schreibweisen,
- Pfade mit Leerzeichen,
- fehlende/doppelte Werte,
- unbekannte Optionen als Fail-Closed-Fehler,
- Help-Switches,
- Pfadnormalisierung ohne vorzeitige Datenbankanlage.

Diese Schicht verhindert insbesondere, dass ein fehlerhafter Acceptance-/Testbefehl still auf den normalen Benutzer-Datenpfad zurückfällt.

### Smoke Test

Der bestehende ausführbare End-to-End-Smoke-Test bleibt das breite Abschlussgate. Er verwendet:

- die produktive `AddSasdWorkbenchCore(...)` Registrierung,
- eine temporäre reale SQLite-Datenbank,
- einen temporären kontrollierten Datenordner,
- einen deterministischen Test-`IClock`,
- echte File-I/O für Attachments, Export und Backup/Restore.

Der Smoke-Test ist bewusst kein Mock-Test.

## 3. Testpyramide

### Ebene A – schnelle Domain Tests

Für reine fachneutrale Objektregeln ohne Application, SQLite oder Dateisystem.

Aktuelle Beispiele:

- Project-/Entry-Normalisierung,
- Version startet bei 1,
- logisches Update erhöht Version genau einmal,
- Archive/Unarchive,
- idempotentes Soft Delete,
- gelöschte Objekte blockieren normale Mutation,
- Relation-Key-Normalisierung,
- Built-in-Vokabulare sind eindeutig,
- profildefinierte Entry-/Relation-Keys bleiben möglich,
- Self-Links werden abgelehnt.

Ziel: sehr schnell, viele Randfälle.

### Ebene B – schnelle Application Tests

Für Use-Case-Regeln mit In-Memory-Fakes.

Aktuelle Beispiele:

- `general` Template ist in einem Spezialprofil nutzbar,
- profilspezifisches Template ist nicht in einem fremden Profil nutzbar,
- projektlokales Template bleibt im Projekt,
- System-Templates können nicht über normalen User-Delete entfernt werden,
- erstellte Entries bleiben unabhängig von später gelöschten Benutzertemplates,
- Relations dürfen in V1 nicht projektübergreifend angelegt werden,
- gelöschte/missing Entries können nicht als Relation-Endpunkt verwendet werden,
- Relation-Delete ist idempotent,
- Project-/Entry-Mutationen akzeptieren nur die Version, die der Caller ursprünglich geladen hat,
- ein stale Caller wird vor der Domain-Mutation mit `OptimisticConcurrencyException` abgewiesen,
- ein gültiger Save erhöht die Version genau einmal.

Ziel: Use-Case-Regeln ohne technische Adapter präzise lokalisieren.

### Ebene C – Infrastructure Integration Tests

Für SQLite, Migrationen und File Storage.

Aktuelle Beispiele:

- Migration von leerer DB bis aktuelle Version,
- idempotenter zweiter Migration-Lauf,
- LIKE-Suche escaped `%` und `_` als Benutzertext,
- zwei getrennt geladene Project-/Entry-Kopien aus derselben Version: erster Writer gewinnt, zweiter Writer wird atomar abgewiesen,
- Repository-Konflikte liefern dieselbe profile-neutrale `OptimisticConcurrencyException` wie die Application-Schicht,
- Activity + Primärmutation rollen gemeinsam zurück,
- Attachment-Datei + SQLite-Metadaten bleiben auch bei Activity-Fehler konsistent: DB-Rollback plus kompensierende Dateilöschung.

Weitere Zieltests:

- Foreign Keys,
- Upgrade-Fixtures veröffentlichter Schemastände,
- Backup-Archivvalidierung,
- Restore und Safety Backup,
- Schutz gegen Path Traversal als gezielter Regressionstest.

### Ebene D – Host-Konfigurationstests

Für nichtvisuelle Entscheidungen des konkreten Desktop-Hosts, die weder Domain noch Core-Infrastructure sind.

Aktuelle Beispiele:

- strikte Kommandozeilen-Auswertung,
- expliziter isolierter Daten-Root,
- kein stiller Fallback bei fehlerhaftem Switch.

Ziel: Host-Sicherheits- und Startverhalten testen, ohne WinForms-Steuerelemente oder Layoutdetails zu automatisieren.

### Ebene E – End-to-End Smoke Test

Wenige breite Kernabläufe durch echte Core-Komposition.

Ziel: beweisen, dass die Anwendungsschichten gemeinsam funktionieren und Recovery nicht durch lokale Änderungen gebrochen wurde.

## 4. Was der V1-Core-Smoke-Test mindestens abdecken muss

### Composition

- `AddSasdWorkbenchCore(...)` kann mit `ValidateOnBuild` aufgebaut werden.
- alle V1-Core-Services sind auflösbar.

### Migration

- neue temporäre DB startet leer,
- alle Migrationen werden angewendet,
- zweiter Migrationslauf verändert die Anzahl nicht,
- erwartete Migration Count stimmt.

### Project / Entry

- Create/Read/Update,
- Version startet bei 1,
- logisches Update erhöht Version genau einmal,
- mutierende Use Cases erhalten die vom Caller beobachtete Version,
- Soft Delete / Restore-Roundtrip.

### Templates

- persistentes Template,
- Entry-Erzeugung aus Template,
- allgemeines Template bleibt in Spezialprofilen sichtbar/nutzbar,
- Benutzertemplate kann soft-deleted werden,
- Core-Template-Katalog bleibt konsistent.

### Tags / Collections

- normalisierte Tag-Wiederverwendung,
- idempotente Tag-Zuordnung,
- Mehrfachzuordnung zu Collections,
- hierarchische Collections.

### Relations

- Built-in Relation,
- zusätzlicher valider profildefinierter Relation Key,
- Normalisierung vor Persistenz.

### Activity History

- automatische Activities für persistierte Core-Mutationen,
- explizite Activity über `ActivityLogService`,
- idempotente No-op-Mutation erzeugt keinen doppelten Logeintrag,
- künstlich erzwungener Activity-Insert-Fehler rollt die Primärmutation zurück,
- Restore stellt Activity History auf denselben Backup-Zeitpunkt zurück.

### Attachments

- kontrollierte Dateikopie,
- SHA-256 stimmt,
- Metadaten persistieren,
- Kommentar-Update persistiert und erzeugt Activity,
- Backup enthält Datei und Metadaten,
- Restore stellt Metadaten, Kommentar und Datei wieder her.

### Search

- Textsuche in Inhalt,
- Tag Filter,
- Collection Filter.

### Export

- README/Projektmetadaten,
- Entry-Markdown-Dateien,
- Attachment-Kopien.

### Backup / Restore

- Backup-Datei wird erzeugt,
- Live-State wird nach Backup absichtlich verändert,
- Restore stellt alten Zustand wieder her,
- vor Restore wird ein Safety Backup erzeugt.

## 5. Transaktions- und Fehlerpfadtests

Happy-Path-Tests reichen für den Core nicht aus.

Besonders wichtig sind Fehler, bei denen ein Teil einer Operation bereits erfolgreich war.

Beispiele:

- Activity Insert schlägt nach Primärmutation fehl,
- Attachment-Datei wurde kopiert, Metadateninsert bzw. nachfolgender Activity-Insert schlägt fehl,
- Restore-Archiv enthält unerwartete Pfade,
- Caller-Version ist bereits stale,
- Datensatz ändert sich zwischen Application-Read und SQLite-UPDATE,
- referenziertes Entry/Project existiert nicht,
- Acceptance-Startoption ist falsch geschrieben oder unvollständig.

Erwartung: Der resultierende Zustand muss dokumentiert und kontrolliert sein; keine stillen Teil-Erfolge, keine Lost Updates und kein stiller Wechsel auf einen anderen Datenbestand.

Der gezielte Attachment-Integrationstest erzwingt deshalb einen Fehler **nach** der Dateikopie und nach dem Metadata-INSERT beim Activity-Write. Erwartet werden SQLite-Rollback und kompensierende Löschung der bereits kopierten Datei.

Optimistic Concurrency wird bewusst auf zwei Ebenen getestet:

1. Application Tests beweisen, dass eine bereits beim Use-Case-Start stale Caller-Version die aktuelle Entity nicht verändert.
2. Infrastructure Tests beweisen mit zwei getrennt geladenen Version-1-Kopien, dass ein zweiter Writer auch dann atomar scheitert, wenn der Konflikt erst beim bedingten SQLite-UPDATE sichtbar wird.

Host-Konfiguration folgt demselben Fail-Closed-Prinzip: Ein ungültiger `--data-root`-Aufruf muss fehlschlagen, bevor der normale Datenpfad initialisiert, migriert oder benutzt wird.

## 6. Deterministische Zeit

Tests verwenden einen ersetzbaren `IClock` statt direkten Zugriff auf `DateTime.UtcNow` in Core-Abläufen.

Vorteile:

- stabile Erwartungen,
- reproduzierbare Reihenfolge,
- kontrollierte Backup-/Activity-Zeitpunkte,
- keine flakey Zeitvergleiche.

Neue Core-Komponenten sollen bestehendes `IClock` wiederverwenden.

## 7. Temporäre Testdaten

Integration-/Smoke-Tests verwenden pro Lauf einen eindeutigen temporären Root-Ordner.

Regeln:

- keine produktiven Benutzerpfade verwenden,
- keine vorhandene Workbench-Datenbank verändern,
- Cleanup in `Dispose`/`finally`,
- SQLite Connection Pools vor Windows-Datei-Cleanup leeren,
- Test darf bei parallelem Lauf keinen festen gemeinsamen DB-Dateinamen außerhalb seines Root verwenden.

Der manuelle V1-Acceptance-Test verwendet analog einen expliziten `--data-root` in einem eindeutig benannten Testordner. Siehe `080_V1_Internal_Acceptance_Test.md`.

## 8. Migrationstests

Bei jeder neuen Migration muss mindestens geprüft werden:

1. leere DB → aktuelle Version,
2. zweiter Lauf → keine Doppelanwendung,
3. neue Tabellen/Indizes/Constraints nutzbar,
4. bestehende Core-Roundtrips weiterhin grün,
5. Backup/Restore mit aktuellem Schema funktioniert.

Für spätere reale Upgrade-Pfade sollen zusätzlich Fixture-Datenbanken älterer veröffentlichter Versionen eingeführt werden.

## 9. Backup-/Restore-Tests als Pflichtgate

Jede neue persistente Datenquelle muss in die Recovery-Betrachtung aufgenommen werden.

Fragen:

- Liegt sie in SQLite und ist damit im Snapshot?
- Liegt sie im kontrollierten Dateispeicher?
- Muss das Backupformat erweitert werden?
- Erkennt Restore unerwartete Dateien?
- Ist Path Traversal weiterhin ausgeschlossen?

Eine Funktion, deren persistenter Zustand nicht vollständig recoverbar ist, gilt nicht als Core-fertig.

## 10. UI-Tests und Host-Tests

V1 verlässt sich für die **visuelle WinForms-Oberfläche** weiterhin auf Build plus strukturierte manuelle Desktop-Prüfung; es gibt noch keine automatisierte WinForms-UI-Test-Suite.

`SASD.Workbench.WinForms.Tests` ändert diese Aussage nicht. Dieses Projekt testet nur nichtvisuelle Host-Logik wie Startup-Argumente und Datenpfad-Auswahl. Es klickt keine Controls und prüft kein Layout.

Die aktuelle Abnahmecheckliste liegt in:

```text
docs/080_V1_Internal_Acceptance_Test.md
```

Sie umfasst insbesondere:

- isolierten Test-Datenpfad,
- Project/Entry,
- stale Editor / Concurrency,
- Templates,
- Tags,
- Attachments,
- Search,
- Collection Membership,
- Relations,
- Activity,
- Markdown Export,
- Backup/Restore,
- Fehlerdialoge und Bedienbarkeit.

Automatisierte UI-Tests werden erst eingeführt, wenn die UI-Struktur stabil genug ist, damit die Tests nicht hauptsächlich Layoutdetails testen.

## 11. CI-Gate

GitHub Actions führt auf Windows mindestens aus:

```powershell
dotnet restore SASD-Workbench.slnx
dotnet build SASD-Workbench.slnx --configuration Release --no-restore

dotnet run --project tests/SASD.Workbench.Domain.Tests/SASD.Workbench.Domain.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.Application.Tests/SASD.Workbench.Application.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.Infrastructure.Tests/SASD.Workbench.Infrastructure.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.WinForms.Tests/SASD.Workbench.WinForms.Tests.csproj --configuration Release --no-build
dotnet run --project tests/SASD.Workbench.SmokeTests/SASD.Workbench.SmokeTests.csproj --configuration Release --no-build
```

Ein PR mit fehlgeschlagenem Release-Build, Layer-/Host-Test oder Smoke-Test wird nicht gemergt.

## 12. Regression-Regel

Jeder gefundene reproduzierbare Defekt soll nach Möglichkeit den **kleinsten passenden** Test erhalten, der vor dem Fix fehlschlägt und danach grün ist.

Beispiele aus dem bisherigen Projekt:

- fehlender Separator beim zusammengesetzten Entry-Search-SQL → Infrastructure-Regressionsbereich,
- LIKE-Wildcards aus Benutzereingaben → Infrastructure Search Test,
- SQLite Connection Pooling blockiert temporäre Backup-Datei unter Windows → Infrastructure/Recovery,
- Attachment-Datei wurde kopiert und späterer DB-/Activity-Schritt schlägt fehl → Infrastructure Compensation Test,
- Cross-Project-Relation → Application Test,
- stale Editor-/Caller-Version → Application Optimistic-Concurrency Test,
- konkurrierende SQLite-Writer aus derselben Version → Infrastructure Optimistic-Concurrency Test,
- fehlerhafte `--data-root`-Startoption → WinForms Host Test,
- Entry-Versionierung → Domain Test.

Der breite Smoke-Test bleibt wichtig, soll aber nicht zur einzigen Stelle werden, an der jede kleine Regel getestet wird.

## 13. Definition of Done aus Testsicht

Eine persistente Core- oder Host-Funktion gilt als testseitig fertig, wenn:

- die reine Regel auf der schnellsten passenden Ebene abgesichert ist,
- mindestens der relevante reale Roundtrip geprüft ist,
- Fehler-/Teilfehlerpfad betrachtet wurde,
- Migrationen berücksichtigt wurden,
- Activity History konsistent bleibt,
- Backup/Restore konsistent bleibt,
- host-spezifische Datenpfad-/Startlogik nicht auf normalen Datenbestand zurückfallen kann,
- Release-Build ohne Warnungen erfolgreich ist,
- CI grün ist.

## 14. Zukünftige Abnahme – Studienabläufe und Training (2026-12-15)

Die Szenarien A-Q1–A-X1 im [Anforderungssupplement](046_Study_Workflows_and_Personal_Development.de.md) sind die Traceability-Basis für QS/ST/WC/PT. Domain: unabhängige Facetten, stabile ID, Richtungen, Zyklus-/Duplikatregeln; Application: Capture ohne Pflichtfelder, Rückkehr/Entwurf, Wiederverwendung, erweiterbare Pläne, Privatheit/opt-in, fehlende Quelle und Fehlerpfade; Infrastructure: atomare Speicherung, Optimistic Concurrency, Migration, Neustart, Export/Restore, stabile Links und keine private Textausgabe. Host: Offline-Schnellerfassung, tiefe Abzweigung, fehlender Anker, Gegenüberstellung von Quellen, pausieren/überspringen und diskrete Erinnerung; manuelle Abnahme, soweit UI nicht automatisiert. Keine moralischen Scores oder erzwungene Schlussfolgerung. Fiktive Fixtures; Test-Scope/Version angeben, keine Ergebnisse erfinden. V1-Checkliste 080, Findings 086 und bestehende CI-Gates bleiben unverändert; die neuen Szenarien erst mit ihrem jeweiligen Implementierungsslice aktivieren.
