# SASD Workbench

[English version](README.md)

**SASD Workbench** ist eine lokale, modulare Desktop-Anwendung und gemeinsame Codebasis für die strukturierte Projekt-, Forschungs- und Engineering-Dokumentation.

Die aktuelle Entwicklung konzentriert sich auf einen robusten Offline-Core: Projekte, Einträge, Vorlagen, Anhänge, Tags, Collections, typisierte Beziehungen, Suche, Export und Backups. Spätere Versionen ergänzen Querschnittsfunktionen wie Zeitachsen, wiederverwendbare Ressourcen, Annotationen, strukturierte Daten und Kontext-Snapshots. Spezialisierte SASD-Workbench-Anwendungen können anschließend auf demselben Core aufbauen, etwa für Laborarbeit, Softwareentwicklung, Linux-Administration, Prompt-Experimente, Bibelforschung, Rezepte und gesundheitsbezogene Dokumentation.

> Status: aktive frühe Entwicklung / wiederverwendbare V1-Core-Grundlage  
> Aktuelle technische Basis: C# / .NET 10 / Windows Forms / SQLite

---

## Bildschirmfoto

![Früher Entwurf der SASD Workbench](docs/screenshots/screenshot-sasd-workbench-v1-mockup.png)

*Früher UI-Entwurf. Die aktuelle Implementierung ist weiter fortgeschritten als dieser Entwurf; die endgültige Anwendung kann davon abweichen.*

---

## Projektziel

Ziel der SASD Workbench ist es, ein praktisches lokales Werkzeug und eine wiederverwendbare Plattform für die fortlaufende Dokumentation strukturierter Arbeit bereitzustellen.

Typische Anwendungsfälle sind:

- Projektjournale
- Experimente und Beobachtungen
- Forschungsfragen und Hypothesen
- Quellen- und Literaturnotizen
- Softwaretests und Fehleranalysen
- Architekturentscheidungen
- Notizen zur Linux-Administration
- Experimente im Prompt Engineering
- Forschungsnotizen
- Rezept- und Lebensmittelexperimente
- langfristige Themenuntersuchungen
- Zeitachsen und ereignisbezogene Dokumentation

Die Anwendung wird bewusst zunächst als **gemeinsame Kernplattform** entwickelt. Spezialisierte Produkte oder Arbeitsabläufe sollen später über Profile, Vorlagen, Module oder eigene Hosts realisiert werden, statt voneinander unabhängige Codebasen aufzubauen.

Eine zentrale Regel lautet:

> Fachprofile dürfen den Core fordern, aber nicht verformen.

Funktionen, die in spezialisierten Projekten wie Health Research oder Biblical Research identifiziert werden, werden nur dann in den gemeinsamen Core übernommen, wenn sie sich als neutrale, wiederverwendbare Fähigkeit ausdrücken lassen.

---

## Aktueller V1 Core

Die aktuelle Codebasis enthält das gemeinsame lokale V1-Backend und die Desktop-Integration für:

- lokale, SQLite-basierte Projekt- und Eintragsverwaltung
- durchgängige optimistische Nebenläufigkeitskontrolle auf Grundlage der vom Aufrufer beobachteten Project-/Entry-Versionen
- Grundlagen für logisches Löschen (Soft Delete) und Archivierung
- generische Eintragstypen und Statusfelder
- wiederverwendbare Vorlagen einschließlich projektlokaler und profilweiter Benutzervorlagen
- gemeinsame `general`-Vorlagen, die auch aus zukünftigen Fachprofilen sichtbar und nutzbar bleiben
- wiederverwendbare Tags und n:m-Zuordnungen zwischen Einträgen und Tags
- kontrollierte Anhangsablage mit SHA-256 und bearbeitbaren Kommentaren
- hierarchische Collections mit Mehrfachzuordnung eines Eintrags
- typisierte semantische Beziehungen zwischen Einträgen
- Suche in Titel und Inhalt sowie Filter nach Projekt, Typ, Status, Collection und Tag in der Application-Schicht
- portablen Markdown-Projektexport mit kopierten Anhängen
- vollständige, validierte Datensicherung und Wiederherstellung mit SQLite-Snapshots und Sicherheitsbackups vor der Wiederherstellung
- automatische leichtgewichtige Aktivitätshistorie für persistierte Core-Datenänderungen
- spezialisierte WinForms-Dialoge für Vorlagen, Tags, Anhänge, Suche, Collections, Beziehungen und Aktivitäten
- Desktop-Befehle für Export, Backup und Wiederherstellung
- explizit isolierte Desktop-Datenstammverzeichnisse für Abnahmetests und Experimente
- gezielte Hinweise bei veralteten Editorständen, die ungespeicherten Eintragstext erhalten, bis der Benutzer bewusst neu lädt bzw. zusammenführt

Bei SQLite-gestützten Datenänderungen befinden sich die primäre Datenänderung und der zugehörige automatische Aktivitätseintrag in derselben Datenbanktransaktion. Idempotente Zuordnungen ohne tatsächliche Änderung erzeugen keine doppelten Historieneinträge. Es handelt sich weiterhin um eine leichtgewichtige chronologische Historie, **nicht** um einen regulatorischen Audit-Trail, der Manipulationen erkennbar macht. Die Dateiinhalte von Anhängen bleiben außerhalb der SQLite-Transaktion; ihre Metadaten und der Aktivitätseintrag werden transaktional geschrieben. Der Application-Dienst führt eine kompensierende Bereinigung durch, wenn eine neue Datei nicht erfolgreich persistiert werden kann.

Das Speichern von Projekten und Einträgen verwendet eine zweistufige optimistische Nebenläufigkeitskontrolle. Der Application-Dienst vergleicht die vom Aufrufer beobachtete Version mit der aktuell persistierten Entität. Anschließend wiederholt SQLite die Versionsbedingung während der Aktualisierung atomar, um das verbleibende Zeitfenster für konkurrierende Änderungen zu schließen. Ein Speichervorgang aus einem veralteten Desktop-Editor wird abgewiesen, anstatt eine neuere Speicherung stillschweigend zu überschreiben. Der WinForms-Host lässt die ungespeicherten Editorfelder bei einem solchen Konflikt bewusst unverändert und erklärt, wie diese gesichert, neu geladen und sicher zusammengeführt werden können, statt veraltete Daten automatisch erneut zu speichern.

Der Desktop-Workflow für Anhänge öffnet gespeicherte Dateien bewusst noch nicht direkt. Dadurch bleibt die Auflösung kontrollierter Dateipfade außerhalb von WinForms, bis an der gemeinsamen Application-/Infrastructure-Grenze eine wiederverwendbare und sicherheitsgeprüfte Funktion zum Öffnen bzw. Anzeigen des Speicherorts vorhanden ist.

Der Core enthält außerdem stabile neutrale Schlüssel und wiederverwendbare Vorlagendefinitionen für `research_question`, `research_source`, `observation`, `hypothesis`, `finding` und `conclusion`. Dies sind generische Bausteine und keine spezialisierten Fachmodelle. Kanonische Core-Vorlagendefinitionen sind weiterhin Definitionen und keine automatisch initialisierten Datenbankzeilen. Benutzervorlagen können bereits über den Desktop-Workflow aus vorhandenen Einträgen erstellt werden.

GitHub Actions baut die vollständige Solution mit als Fehler behandelten Warnungen und führt geschichtete Domain-, Application-, Infrastructure- und nichtvisuelle WinForms-Host-Tests aus. Danach folgt der End-to-End-Core-Smoke-Test mit echter SQLite-Persistenz, Migrationen, kontrollierten Anhängen, profilübergreifender Vorlagenkompatibilität, transaktionaler Aktivitätshistorie, Beziehungen, Suche, Export sowie Backup und Wiederherstellung.

---

## Desktop-Anwendung starten

Normaler Start aus dem Repository-Stammverzeichnis:

```powershell
dotnet run --project src/SASD.Workbench.WinForms/SASD.Workbench.WinForms.csproj
```

Ohne zusätzliche Optionen verwendet der WinForms-Host das normale benutzerspezifische Workbench-Datenverzeichnis unter Windows LocalAppData.

### Isoliertes Datenstammverzeichnis

Für Abnahmetests, Experimente oder entbehrliche Testdaten kann dieselbe Anwendung mit einem expliziten Datenstammverzeichnis gestartet werden:

```powershell
dotnet run --project src/SASD.Workbench.WinForms/SASD.Workbench.WinForms.csproj -- --data-root "C:\Temp\SASD-Workbench-Acceptance"
```

Die gleichwertige kompakte Schreibweise lautet:

```powershell
dotnet run --project src/SASD.Workbench.WinForms/SASD.Workbench.WinForms.csproj -- --data-root="C:\Temp\SASD-Workbench-Acceptance"
```

Die Statuszeile der Desktop-Anwendung zeigt den tatsächlichen Datenbankpfad an. Vor der Durchführung eines destruktiven Abnahmeszenarios wie einer Wiederherstellung ist zu prüfen, ob dieser auf das beabsichtigte isolierte Verzeichnis verweist.

Die Verarbeitung der Startoptionen ist bewusst streng. Unbekannte Optionen, mehrfach angegebene `--data-root`-Schalter oder ein fehlender Pfad führen zum Abbruch des Starts, statt stillschweigend auf das normale Benutzerdatenverzeichnis zurückzufallen. So wird verhindert, dass ein Tippfehler in einem Abnahmebefehl versehentlich echte Workbench-Daten betrifft.

Unterstützte Hilfeschalter:

```text
--help
-h
/?
```

Das isolierte Stammverzeichnis enthält den **separaten Zustand einer Workbench-Instanz** und ist kein Backup. Backup- und Wiederherstellungstests sollen weiterhin den normalen vollständigen Backup-Workflow der Anwendung innerhalb dieses isolierten Testdatenbestands verwenden.

---

## Querschnittsfunktionen

Die gemeinsame Workbench-Roadmap umfasst wiederverwendbare Fähigkeiten, die aus mehreren spezialisierten Notebooks abgeleitet wurden:

- Forschungsfragen
- Beobachtungen und Hypothesen
- typisierte semantische Beziehungen zwischen Einträgen
- Forschungsquellen und Referenzen
- Zeitachsen und Ereignisse
- Kontext-Snapshots
- Ressourcen- und Medienbibliothek mit nichtdestruktiven Annotationen
- strukturierte Datenblöcke, Messwerte und Tabellen

Für Forschungsfragen, Quelleneinträge, Beobachtungen, Hypothesen und typisierte Beziehungen existieren bereits neutrale V1-Bausteine. Zeitachsen, verallgemeinerte Ressourcen, Annotationen, Kontext-Snapshots und strukturierte Messwerte bleiben Aufgaben für spätere Roadmap-Phasen.

Geplant sind Schnellerfassung von Fragen, Forschungsabzweigungen mit Rückkehr, wiederverwendbare Wort-/Begriffsstudien sowie freiwillige Übung und Reflexion. Dies sind Anforderungen, keine bereits implementierten Funktionen; siehe [046](docs/046_Study_Workflows_and_Personal_Development.de.md). Bibelstellen, Sprach-/Theologieinhalte und geistige Entwicklung bleiben Fachprofil-Verantwortung. Der gemeinsame Core enthält keine medizinische, biblische, Linux-spezifische oder anderweitig profilspezifische Interpretation.

---

## Architektur

Geschäfts- und Domainlogik sind von der Windows-Forms-Oberfläche getrennt.

Aktuelle Solution-Struktur:

```text
sasd-workbench/
  docs/
  src/
    SASD.Workbench.Domain/
    SASD.Workbench.Application/
    SASD.Workbench.Infrastructure/
    SASD.Workbench.WinForms/
  tests/
    SASD.Workbench.Domain.Tests/
    SASD.Workbench.Application.Tests/
    SASD.Workbench.Infrastructure.Tests/
    SASD.Workbench.WinForms.Tests/
    SASD.Workbench.SmokeTests/
```

Architekturprinzip:

```text
UI / Host
   ↓
Application
   ↓
Domain

Infrastructure implementiert die Application-Abstraktionen für SQLite,
Dateispeicher, Export und Backup/Restore und wird durch den Composition
Root des Hosts eingebunden.
```

`AddSasdWorkbenchCore(...)` ist die kanonische profilneutrale Dependency-Injection-Registrierung für aktuelle und zukünftige Workbench-Hosts. Ein Fach-Host wählt sein Datenstammverzeichnis, führt Migrationen aus, verwendet die gemeinsame Core-Registrierung wieder und ergänzt ausschließlich seine eigenen Profil- bzw. UI-Module.

Die Verarbeitung der Desktop-Kommandozeile verbleibt bewusst im WinForms-Host. `WorkbenchDataPaths` und der gemeinsame Core hängen nicht von der Kommandozeilensemantik ab. Spätere Hosts können daher eine für ihre Umgebung geeignete Konfiguration wählen.

Die Domain- und Application-Schichten bleiben unabhängig von Windows Forms und profilspezifischen UI-Entscheidungen. `MainForm` dient bewusst der Koordination: Umfangreichere Core-Werkzeuge befinden sich in spezialisierten Dialogen, statt Persistenz- oder Funktionsregeln in einem einzigen Formular anzusammeln.

---

## Geplante Profile und Produkte

Der gemeinsame Core kann später unterschiedliche Profile oder eigene Workbench-Hosts unterstützen, zum Beispiel:

| Profil / Produkt | Zweck |
|---|---|
| General | Allgemeine Projekt- und Arbeitsdokumentation |
| Lab / Research | Experimente, Protokolle, Messungen, Quellen |
| Software / Engineering | ADRs, Tests, Fehleranalysen, Releases |
| Linux Admin | Server, Änderungen, Störungen, Wartung |
| Prompt Research | Prompts, Modelltests, Ergebnisvergleiche |
| Biblical Research | Themen, Quellen, Personen, Ereignisse, Argumente, offene Fragen |
| Food & Health | Tagebuch, Messwerte, Beobachtungen, Ernährung und Kontextdokumentation |

Der aktuelle Core beginnt bewusst mit generischen Grundbausteinen wie Entry, Template, Tag, Collection, Attachment und Relation. Weitere generische Grundbausteine wie Timeline Event, Resource und Measurement werden erst in späteren Roadmap-Phasen eingeführt, wenn ihre konkreten profilübergreifenden Anforderungen verstanden sind.

---

## Dokumentation

Zentrale Projektdokumentation:

- [010 – Lastenheft](docs/010_Lastenheft.md)
- [020 – Pflichtenheft MVP](docs/020_Pflichtenheft_MVP.md)
- [030 – Architektur](docs/030_Architektur_Dokument.md)
- [040 – Datenbankdesign](docs/040_Database_Design.md)
- [045 – Querschnittsfunktionen](docs/045_Cross_Cutting_Features.md)
- [046 – Studienabläufe und persönliche Entwicklung](docs/046_Study_Workflows_and_Personal_Development.de.md) ([English](docs/046_Study_Workflows_and_Personal_Development.md))
- [050 – Entwicklungsroadmap](docs/050_Development_Roadmap.md)
- [060 – Entwicklerleitfaden](docs/060_Developer_Guide.md)
- [070 – Teststrategie](docs/070_Test_Strategy.md)
- [080 – Interner V1-Abnahmetest](docs/080_V1_Internal_Acceptance_Test.md)
- [085 – V1-Benutzerführung bei Nebenläufigkeitskonflikten](docs/085_V1_Concurrency_Conflict_UX.md)
- [086 – Ergebnisse der manuellen V1-Abnahme](docs/086_V1_Manual_Acceptance_Findings.md)
- [ADR-001 – Gemeinsame Core-Komposition](docs/adr/ADR-001-shared-core-composition.md)
- [ADR-002 – Offenes Core-Vokabular](docs/adr/ADR-002-open-core-vocabulary.md)
- [ADR-003 – Transaktionale, leichtgewichtige Aktivitätshistorie](docs/adr/ADR-003-transactional-lightweight-activity-history.de.md)
- [Änderungsprotokoll](CHANGELOG.de.md)
- [Agenten- und Repository-Richtlinien](AGENTS.de.md)

`045_Cross_Cutting_Features.md` erfasst wiederverwendbare Fähigkeiten, die in späteren Diskussionen zu Fachprojekten identifiziert wurden. ADRs dokumentieren Architekturentscheidungen, die über zukünftige SASD-Workbench-Produkte hinweg stabil bleiben sollen.

Die interne V1-Abnahmecheckliste ist vorbereitet, muss aber noch auf einem realen Windows-Desktop ausgeführt werden. CI erhebt nicht den Anspruch, die menschliche Validierung der Bedienbarkeit und Wiederherstellung zu ersetzen. Beobachtungen aus diesem tatsächlichen Testlauf gehören in `086_V1_Manual_Acceptance_Findings.md`. Die Datei enthält bewusst keine erfundenen Testergebnisse, solange der Testlauf nicht tatsächlich durchgeführt wurde.

---

## Nichtziele für Version 1

Version 1 bleibt bewusst lokal und begrenzt.

Nicht für V1 vorgesehen:

- Cloud-Synchronisation
- mobile Anwendung
- Mehrbenutzer- bzw. Teambetrieb
- regulatorische elektronische Signaturen
- medizinische Diagnosen oder Therapieempfehlungen
- verpflichtende KI-Integration
- vollständiges Plugin-System
- Graphdatenbank
- vollständiger Ersatz einer Literaturverwaltung
- komplexe fachspezifische Labor- oder Gesundheitsanalysen

---

## Entwicklungsprinzip

Bevor eine neue spezialisierte Funktion dem gemeinsamen Core hinzugefügt wird, sollte das Projekt folgende Fragen stellen:

1. Profitieren plausibel mindestens zwei unterschiedliche Profile davon?
2. Kann sie ohne fachspezifische Terminologie benannt und modelliert werden?
3. Kann der Core sie speichern und verarbeiten, ohne fachliche Interpretationen vorzunehmen?
4. Können Export, Backup, Migrationen und Tests vollständig bleiben?

Falls nicht, gehört die Funktion in das Fachprofil und nicht in den gemeinsamen Core.

---

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz. Siehe [LICENSE](LICENSE).

---

## Über die SASD-GmbH

SASD-GmbH steht für **Scientific and Software Development**.

Das Projekt ist Teil einer umfassenderen SASD-Strategie zur Entwicklung praktischer, gut dokumentierter und wartbarer Werkzeuge für wissenschaftliche, technische und softwareorientierte Arbeitsabläufe.
