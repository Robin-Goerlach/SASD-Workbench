# ADR-003 – Transaktionale, leichtgewichtige Aktivitätshistorie

**Status:** Akzeptiert  
**Datum:** 2026-09-13  
**Entscheidungsebene:** SASD Workbench Core V1

## Kontext

Der V1 Core enthält bereits eine Tabelle `activity_log` und einen `ActivityLogService`. Ursprünglich erzeugten gewöhnliche Core-Datenänderungen jedoch nicht automatisch Aktivitätseinträge. Ein Desktop-Host hätte dies lösen können, indem er nach jeder Schaltflächenaktion den Aktivitätsdienst aufruft. Für eine einzelne UI wäre dieser Ansatz einfach, er würde aber genau die Doppelentwicklung verursachen, die durch die gemeinsame Workbench-Codebasis vermieden werden soll:

- Jeder zukünftige Host müsste an dieselben Protokollierungsaufrufe denken.
- Die direkte Nutzung von Application-Diensten könnte die Historie umgehen.
- Auf eine erfolgreiche Datenänderung könnte ein fehlgeschlagenes Einfügen des Aktivitätseintrags folgen und einen irreführenden Teilzustand hinterlassen.
- UI-Code wäre für einen querschnittlichen Persistenzbelang verantwortlich.

Das V1-Aktivitätsprotokoll ist ausdrücklich eine leichtgewichtige chronologische Historie. Es ist **kein** Audit-Trail, der Manipulationen erkennbar macht, und erfüllt keine regulatorischen Audit-Anforderungen.

## Entscheidung

Die automatische Aufzeichnung von Core-Aktivitäten wird an der Persistenzgrenze der SQLite-Repositories implementiert.

Für SQLite-gestützte Datenänderungen gilt:

1. Das Repository öffnet eine SQLite-Verbindung.
2. Es startet eine Transaktion.
3. Es führt die primäre Datenänderung aus.
4. Es schreibt den automatischen Aktivitätseintrag über `SqliteActivityWriter`.
5. Es bestätigt die Transaktion erst, nachdem beide Schreibvorgänge erfolgreich waren.

Schlägt das Einfügen des Aktivitätseintrags fehl, wird beim Freigeben der nicht bestätigten Transaktion auch die primäre Datenänderung zurückgerollt.

Stabile Core-Aktivitätsschlüssel sind in `CoreActivityTypes` definiert. Hosts und Profile dürfen tatsächlich profilspezifische Aktionsschlüssel hinzufügen, sollen jedoch für Core-Operationen die Core-Schlüssel wiederverwenden.

## Warum die Repository-Grenze?

Das Repository ist die unterste gemeinsame Schicht, die noch weiß, ob eine Datenänderung tatsächlich persistiert wurde. Dies ist bei idempotenten Operationen wie Zuordnungen von Tags oder Collections mittels `INSERT OR IGNORE` wichtig: Nur eine tatsächliche Datenbankänderung soll einen Historieneintrag erzeugen.

Die Aufzeichnung in WinForms würde das Verhalten in mehreren Hosts duplizieren. Eine Aufzeichnung ausschließlich in Application-Diensten würde eine schichtübergreifende Transaktionsabstraktion zwischen Application und Infrastructure erfordern oder das Risiko bergen, dass auf einen erfolgreichen primären Schreibvorgang ein fehlgeschlagener Historieneintrag folgt. V1 benötigt diese zusätzliche Unit-of-Work-Abstraktion nicht, weil der aktuelle Core bewusst lokal und SQLite-basiert ist.

## Atomaritätsgarantien

### Garantiert

Bei Datenänderungen, die vollständig innerhalb der Workbench-SQLite-Datenbank erfolgen, befinden sich die primäre Zeilenänderung und ihr automatischer Aktivitätseintrag in derselben SQLite-Transaktion.

Beispiele:

- Projekte erstellen, aktualisieren, archivieren und löschen;
- Einträge erstellen, aktualisieren, archivieren und löschen;
- Änderungen an Vorlagenmetadaten;
- Tag-Metadaten und Zuordnungen zwischen Einträgen und Tags;
- Collection-Metadaten und Zuordnungen zwischen Einträgen und Collections;
- Beziehungen zwischen Einträgen erstellen und löschen;
- Anhangs**metadaten** erstellen, aktualisieren und löschen.

### Nicht über SQLite und Dateisystem hinweg garantiert

Die Dateiinhalte von Anhängen werden im kontrollierten Dateispeicher abgelegt, nicht innerhalb von SQLite. Eine Datenbanktransaktion kann gewöhnliche Schreibvorgänge im Dateisystem nicht atomar einschließen.

Der bestehende `AttachmentService` kompensiert ein fehlgeschlagenes Einfügen von Metadaten, indem er die neu kopierte Datei löscht. Beim Löschen eines Anhangs werden die Metadaten weiterhin nur logisch gelöscht (Soft Delete); die physische Bereinigung bleibt bewusst getrennt. Dies ist ein praktisches Local-first-Zuverlässigkeitsmodell und keine verteilte Transaktion.

## Inhalt der Aktivitätseinträge

Automatische V1-Aktivitäten bleiben bewusst kompakt. Sie erfassen:

- einen stabilen Aktionstyp;
- eine menschenlesbare Beschreibung;
- den Projekt- und/oder Eintragskontext, sofern verfügbar;
- ausgewählte alte und neue Bezeichner oder Statuswerte;
- den Zeitstempel der gemeinsamen `IClock`.

Sie speichern **keine** vollständigen Vorher-/Nachher-Snapshots von Objekten. Eine vollständige Historie und Versionierung bleiben späteren Erweiterungen vorbehalten.

## Explizite Aktivitäten

`ActivityLogService.RecordAsync(...)` bleibt für sinnvolle explizite Ereignisse verfügbar, die sich nicht unmittelbar aus einer Repository-Datenänderung ergeben, beispielsweise einen Workflow-Meilenstein oder eine vom Benutzer verfasste chronologische Notiz.

Automatische Repository-Aktivitäten und explizite Aktivitäten ergänzen sich somit, anstatt einander zu ersetzen.

## Backup und Wiederherstellung

Die Aktivitätstabelle ist Teil des SQLite-Datenbank-Snapshots. Eine Wiederherstellung versetzt daher auch die Historie auf denselben Zeitpunkt wie den übrigen Workbench-Zustand zurück. Aktivitäten, die nach einem Backup erstellt wurden, verschwinden bei der Wiederherstellung dieses älteren Backups, entsprechend den von ihnen beschriebenen Datenänderungen.

Der End-to-End-Smoke-Test prüft dieses Verhalten.

## Auswirkungen

### Positiv

- Zukünftige Workbench-Hosts erhalten die automatische Aufzeichnung von Core-Aktivitäten ohne zusätzliche Implementierung.
- UI-Code ist nicht für die Persistenzhistorie verantwortlich.
- SQLite-Datenänderungen und Historie können nicht aufgrund eines zweiten fehlgeschlagenen Einfügevorgangs auseinanderlaufen.
- Idempotente Schreibvorgänge ohne tatsächliche Änderung erzeugen keine falschen doppelten Aktivitäten.
- Deterministische Tests verwenden weiterhin die gemeinsame `IClock`.
- Backup und Wiederherstellung schließen die zugehörige Historie auf natürliche Weise ein.

### Abwägungen

- SQLite-Repositories besitzen nun eine kleine querschnittliche Abhängigkeit von `SqliteActivityWriter`.
- Es handelt sich nicht um eine backendneutrale Transaktionsabstraktion.
- Vollständige Snapshots des alten und neuen Zustands stehen nicht zur Verfügung.
- Dateisystemoperationen für Anhänge können nicht Teil der SQLite-Transaktion sein.
- Die V1-Aktivitätshistorie darf weder als regulatorischer Audit-Trail vermarktet noch als solcher dokumentiert werden.

## Erneut prüfen, wenn

Diese Entscheidung ist erneut zu prüfen, sobald die Workbench Folgendes erhält:

- ein zweites Persistenz-Backend;
- Mehrbenutzer- oder Servertransaktionen;
- Event Sourcing;
- Anforderungen an ein Audit-Protokoll, das Manipulationen erkennbar macht;
- eine formale Unit of Work über mehrere Repositories hinweg;
- kryptografische Signaturen oder regulierte elektronische Aufzeichnungen.

Zu diesem Zeitpunkt kann sich der Aktivitätsmechanismus zu einer umfassenderen Architektur für Domain Events, Outbox und Audit weiterentwickeln. V1 soll diese Komplexität nicht vorzeitig einführen.
