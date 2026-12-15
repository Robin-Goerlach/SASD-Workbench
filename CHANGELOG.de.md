# Änderungsprotokoll

Alle wesentlichen Änderungen an SASD Workbench werden in dieser Datei dokumentiert.

Solange das Projekt unter Version 1.0 liegt, folgt es einer pragmatischen Form der semantischen Versionierung.

## [Noch nicht veröffentlicht]

### Hinzugefügt

- Nur Dokumentation: geplante Kurzstudien/Schnellerfassung, Forschungsabzweigungen, Wort-/Begriffsstudien und freiwillige persönliche Entwicklung (QS/ST/WC/PT), zweisprachige Spezifikation, Core-/Profilgrenzen, Datenschutzregeln, Roadmap und künftige Abnahmefälle. Keine Implementierung, Schema-Migration oder Änderung des V1-Abnahmestatus.

- Gemeinsame .NET-10-Projektkonfiguration und festgelegtes SDK.
- Neutrale Domain-Entitäten `Project` und `Entry`.
- Application-Dienste und Repository-Verträge für Projekte und Einträge.
- SQLite-Verbindungsfabrik und eingebetteter Migrationsmechanismus.
- Initiales V0.1-Schema für Einstellungen, Projekte und Einträge.
- SQLite-Repositories für Projekte und Einträge mit optimistischen Versionsprüfungen.
- Abstraktion der lokalen Workbench-Datenpfade.
- Minimaler WinForms-Desktop-Host zur Bearbeitung von Projekten und Einträgen.
- End-to-End-Core-Smoke-Test mit wenigen Paketabhängigkeiten.
- CI-Workflow für GitHub Actions.
- Entwicklungsrichtlinien für Agenten in `AGENTS.md`.
- V0.5 Core Content: Unterstützung für Vorlagen, Tags, Eintrag-Tag-Zuordnungen und kontrollierte Anhänge.
- SHA-256-Hashing und kontrollierte lokale Speicherung von Anhangsdateien.
- Vorlagenbasierte Erstellung von Einträgen.
- Hierarchische V1-Collections mit n:m-Zuordnungen von Einträgen.
- Typisierte V1-Eintragsbeziehungen und leichtgewichtige Aktivitätsprotokollierung.
- V1-Eintragssuche und Filter nach Projekt, Typ, Status, Collection und Tag.
- Portabler Markdown-Projektexport einschließlich Anhangskopien und Hashwerten.
- Vollständige lokale Datensicherung und Wiederherstellung mit SQLite-Snapshots, Archivvalidierung, Schutz vor Path Traversal und Sicherheitsbackups vor der Wiederherstellung.
- Gemeinsame Dependency-Injection-Registrierung `AddSasdWorkbenchCore(...)` für wiederverwendbare Workbench-Hosts.
- Profilneutraler V1-Eintragstypenkatalog für Notizen, Forschungsfragen, Quellen, Beobachtungen, Hypothesen, Erkenntnisse und Schlussfolgerungen.
- Profilneutraler Core-Vorlagenkatalog für den gemeinsamen V1-Forschungs- und Wissensworkflow.
- Zentrales offenes Beziehungsvokabular mit stabilen integrierten Schlüsseln und Validierung profildefinierter Beziehungsschlüssel.
- Spezialisierte WinForms-Dialoge für projektbezogene Suche, Collection-Zuordnungen, typisierte Beziehungen und Aktivitätshistorie.
- Desktop-Befehle für portablen Markdown-Projektexport sowie validierte vollständige Datensicherung und Wiederherstellung.
- Stabile `CoreActivityTypes`-Schlüssel für automatische Core-Historieneinträge.
- Transaktionale automatische Aktivitätsaufzeichnung für SQLite-gestützte Änderungen an Projekten, Einträgen, Vorlagen, Tags, Collections, Beziehungen und Anhangsmetadaten.
- Entwicklerleitfaden zu Erweiterungsregeln des gemeinsamen Core, Migrations- und Speichergrenzen sowie Host-Komposition.
- Teststrategie zum Ausbau von Unit- und Integrationstests, zum echten SQLite-Smoke-Test, zu Wiederherstellungsprüfstufen und zu Erwartungen an Fehlerpfade.
- Checkliste für die interne V1-Abnahme zur wiederholbaren Validierung von Desktop, Wiederherstellung und Bedienbarkeit.
- ADR-003 zur Dokumentation der Garantien und ausdrücklichen Nichtziele der leichtgewichtigen Aktivitätshistorie.
- Spezialisierte WinForms-Inhaltsdialoge für wiederverwendbare Vorlagen, Tag-Zuordnungen und kontrollierte Anhänge.
- Desktop-Workflow zur Erstellung von Einträgen aus Vorlagen und zum Speichern des aktuellen Eintrags als projekt- oder profilbezogene Vorlage.
- Bearbeitung von Anhangskommentaren auf dem Desktop über den gemeinsamen Application-Dienst.
- Geschichtete xUnit-v3-Testprojekte für Domain-Regeln, Application-Anwendungsfälle und echte Infrastructure-Integration mit SQLite und Dateisystem.
- Gezielte Regressionstests für die gegenüber Platzhaltern sichere Eintragssuche, die Ablehnung projektübergreifender Beziehungen und die transaktionale Kompensation bei Anhängen nach einem erzwungenen Fehler der Aktivitätsaufzeichnung.
- Regressionstests auf Application- und SQLite-Ebene für veraltete Project-/Entry-Schreibvorgänge und zur Verhinderung verlorener Aktualisierungen.
- WinForms-Startoption `--data-root` für isolierte Abnahme-, Experiment- und Support-Datenbestände ohne Änderungen der Core-Pfadabstraktionen.
- Nichtvisuelle WinForms-Host-Tests für die strenge Verarbeitung von Startoptionen und die Auflösung isolierter Datenstammverzeichnisse.
- Spezielle Desktop-Darstellung von Nebenläufigkeitskonflikten und Host-Regressionstests, die abgewiesene Speichervorgänge aus veralteten Editorständen erklären, ohne ungespeicherten Editortext zu verwerfen.
- `docs/085_V1_Concurrency_Conflict_UX.md` zur Dokumentation des V1-Vertrags für die Wiederherstellung nach Konflikten mit veralteten Editorständen und des bewussten Verzichts auf automatisches Zusammenführen bzw. Wiederholen.

### Geändert

- Die Implementierungsbasis wurde für die neue gemeinsame Codebasis von der ursprünglichen Planungsannahme .NET 8 auf .NET 10 LTS umgestellt.
- Der WinForms-Start verwendet nun dieselbe kanonische Core-Registrierung, die zukünftige spezialisierte Workbench-Hosts wiederverwenden können.
- Der V1-Core-Smoke-Test validiert nun zusätzlich zu echter Persistenz, Migrationen, Suche, Export sowie Backup- und Wiederherstellungs-Roundtrips auch den produktiven Composition Root.
- Eintragsbeziehungen normalisieren stabile maschinenlesbare Schlüssel nun auf snake_case in Kleinbuchstaben, erlauben jedoch weiterhin zukünftige profilspezifische Beziehungstypen.
- Die Desktop-Shell delegiert V1-Core-Werkzeuge nun an spezialisierte Dialoge, statt Persistenz- oder Funktionslogik direkt in `MainForm` einzubauen.
- SQLite-Repositories schreiben automatische Aktivitätseinträge nun in derselben Datenbanktransaktion wie die primäre Datenänderung; idempotente Zuordnungen ohne tatsächliche Änderung erzeugen keine doppelte Historie.
- Der V1-Smoke-Test erzwingt nun einen Fehler beim Schreiben eines Aktivitätseintrags, um das Rollback zu prüfen, und verifiziert, dass Backup und Wiederherstellung die Aktivitätshistorie auf denselben Zeitpunkt wie die wiederhergestellten Daten zurücksetzen.
- Profilspezifische Vorlagenabfragen enthalten nun auch gemeinsame `general`-Vorlagen, entsprechend den bestehenden Regeln zur Vorlagennutzung durch spezialisierte Workbench-Hosts.
- Die V1-Abnahmecheckliste umfasst nun Vorlagen, Tags, Anhänge, isolierte Testdaten, Nebenläufigkeitskonflikte mit veralteten Editorständen und Wiederherstellungsverhalten, bevor die V2-Arbeit beginnt.
- CI führt nun gezielte Domain-, Application-, Infrastructure- und nichtvisuelle WinForms-Host-Tests vor dem umfassenden V1-Core-Smoke-Test aus, damit Fehler der kleinstmöglichen sinnvollen Schicht zugeordnet werden können.
- Anwendungsfälle für Project- und Entry-Datenänderungen erfordern nun die ursprünglich vom Aufrufer beobachtete Version; SQLite wiederholt die Versionsbedingung, um das Zeitfenster für konkurrierende Änderungen zwischen Application-Validierung und Persistenz abzusichern.
- Konflikte der optimistischen Nebenläufigkeitskontrolle werden nun unabhängig davon, ob die Application-Logik oder der SQLite-Adapter sie erkennt, als profilneutrale `OptimisticConcurrencyException` gemeldet.
- Der Desktop-Start validiert Host-Optionen nun vor Verzeichniserstellung, Migration oder DI-Einrichtung; fehlerhafte Optionen führen zum Abbruch, statt stillschweigend das normale benutzerspezifische Datenverzeichnis auszuwählen.
- Der WinForms-Eintragseditor behandelt Konflikte der optimistischen Nebenläufigkeitskontrolle nun getrennt von gewöhnlichen Fehlern: Er lässt ungespeicherte Felder unverändert, zeigt eine Warnung anstelle einer allgemeinen Fehlermeldung und weist darauf hin, Inhalte vor einem bewussten Neuladen und erneuten Speicherversuch zu sichern, zu vergleichen und zusammenzuführen.

### Behoben

- Zusammensetzung der SQL-Klauseln bei der SQLite-Eintragssuche korrigiert, die zuvor `FROM entries eWHERE ...` erzeugen konnte.
- Verbindungspooling für temporäre Backup-Snapshot- und Validierungsdatenbanken deaktiviert, damit Windows-Dateihandles die Archiverstellung oder das Verschieben von Dateien während der Wiederherstellung nicht blockieren.
- Vorlagenauflistung an die Regeln zur Vorlagenerstellung angeglichen, damit ein Fachprofil die gemeinsamen allgemeinen Vorlagen finden kann, die es verwenden darf.
- Verhindert, dass ein veralteter Project-/Entry-Editor eine neuere persistierte Version überschreibt, nur weil der Application-Dienst diese neuere Version unmittelbar vor dem Speichern neu geladen hat.
- Verhindert, dass ein ungültiger Befehl für das Abnahme-/Testdatenstammverzeichnis stillschweigend auf den normalen Workbench-Datenspeicherort zurückfällt.
- Verhindert, dass ein abgewiesener Speichervorgang aus einem veralteten Eintragseditor als undifferenzierter Desktop-Fehler ohne Hinweise zur sicheren Wiederherstellung dargestellt wird.

## [0.0.0] - 2026-05-12

### Hinzugefügt

- Initiale Repository-Dokumentation: Lastenheft, Pflichtenheft, Architekturdokument, Datenbankdesign, Lizenz, README und früher UI-Entwurf.
