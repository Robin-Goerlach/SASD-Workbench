# Studienabläufe und persönliche Entwicklung – Anforderungsergänzung

[English](046_Study_Workflows_and_Personal_Development.md)

**Stand:** 2026-12-15  
**Status:** Anforderungen und Entwurfsvorschlag; nicht implementiert oder freigegeben  
**Geltung:** gemeinsame Workbench-Fähigkeiten und Biblical-Research-Fachprofil. Ergänzt [Lastenheft](010_Lastenheft.md), [Pflichtenheft](020_Pflichtenheft_MVP.md), [Architektur](030_Architektur_Dokument.md), [Datenbankdesign](040_Database_Design.md), [Querschnittsfunktionen](045_Cross_Cutting_Features.md), [Roadmap](050_Development_Roadmap.md) und [Teststrategie](070_Test_Strategy.md). Die bestehende V1-Abnahme bleibt unverändert.

## 1. Ziel und Abgrenzung

Eine Frage soll im Moment ihres Entstehens erfasst werden können. Der Anwender soll Belege nachvollziehbar untersuchen, Erkenntnisse bewahren, zum ursprünglichen Studium zurückkehren und sie freiwillig im Alltag anwenden können. Eine kleine Frage darf kein umfangreiches Projekt und keine vollständig ausgefüllte Forschungsmaske voraussetzen. Eine Untersuchung muss wachsen können, ohne Belege verschieben oder kopieren zu müssen.

Beispiele aus dem Bibelstudium: Vergebung führt zur Frage nach Reue; ein im Alltag gehörter religiöser Titel führt zu einer eigenständigen zehnminütigen Untersuchung; ein Studium über Selbstbeherrschung führt zu einem längerfristigen persönlichen Übungsziel. Auch technische Fehlersuche, Sprachenlernen und allgemeine Forschung profitieren von Erfassung, Abzweigungen, Begriffen und Übungen. Die Übernahme in den Core unterliegt dem profilübergreifenden Gate in 045. Bibelstellen, Urtextsprachen, Theologie, Predigtdienst und geistige Trainingsinhalte bleiben Fachlichkeit des Biblical-Research-Profils. Die Übersetzungswerkbank bleibt ein eigenständiger Arbeitsbereich; Wortstudien können darauf verweisen.

## 2. Begriffe und Identität

Ein Studium ist ein stabiles logisches Forschungsobjekt, zunächst als Entry (z. B. research_question) mit Vorlage und typisierten Beziehungen. Kein eigener QuickStudy-Datensilo. Die folgenden Dimensionen sind unabhängig; Schlüssel sind Beispiele eines offenen Vokabulars, kein festes Enum und kein endgültiges Schema.

| Dimension | Beispiele |
|---|---|
| Art | Frage, Wort-/Begriffsstudium, Thema, historische Untersuchung, Belegvergleich |
| Umfang | kurz, regulär, langfristig |
| Arbeitsstatus | Eingang, aktiv, unterbrochen, vorläufig abgeschlossen, abgeschlossen, archiviert |
| Erkenntnisstand | offen, vorläufig, gestützt, umstritten, unzureichend belegt |
| Beziehung | eigenständig, Abzweigung von, weiterführend, verweist auf, stützt, widerspricht |
| Anwendung | optional verknüpftes Ziel/Plan, keine Forschungsschlussfolgerung oder Belegbewertung |

Der Umfang ist nicht an eine Zeitgrenze gebunden. Ein Side Track ist eine kontextuelle Beziehung, keine weitere Speicherart. Eine Wortstudie kann kurz, langfristig, eigenständig oder abgezweigt sein. Erkenntnisstand ist kein Arbeitsstatus und kein automatisches Wahrheitsurteil. Abschluss muss nicht alle Fragen lösen. Mehrere Studien dürfen auf dieselbe Untersuchung verweisen. Wiedereröffnung oder Erweiterung behalten ID, Referenzen, Notizen und Quellen bei.

## 3. Kurzstudien und Schnellerfassung (QS)

| ID | Funktionale Anforderung und Abnahmeziel |
|---|---|
| QS-001 | Studium in einem einzigen Erfassungsablauf mit Frage oder Kurztitel anlegen; Art, Quellen, Fazit und eigener Projektassistent sind nicht verpflichtend. Verständliches Standardziel (Notebook/Eingang), spätere Klassifikation. |
| QS-002 | Optional Anlass, Datum, Beobachtung, ursprünglichen Wortlaut und Fundstelle erfassen; unbestätigte Erinnerung von überprüftem Zitat unterscheiden. |
| QS-003 | Bibelstellen über den Referenzadapter des Fachprofils verknüpfen; Textreferenzen bereits vor vollständiger Bibelintegration ermöglichen. |
| QS-004 | Urtextbelege verknüpfen und verfügbare Ausgaben/Übersetzungen mit Vers-, Editions- und Quellenkennzeichnung vergleichen. Fehlende Ausgaben nicht erfinden. |
| QS-005 | Externe Literatur, Lexika, historische Quellen und sonstige Belege referenzieren oder anhängen; Herkunft, Abruf und Rechte dokumentieren. |
| QS-006 | Unterschiedliche Interpretationen mit Zuordnung, Argumenten, Gegenargumenten und stützenden/widersprechenden Belegen dokumentieren. |
| QS-007 | Eigenes bearbeitbares Fazit getrennt von Beobachtung, Quellenaussage und Interpretation speichern. |
| QS-008 | Offene Fragen und optionale Wiedervorlagen anlegen/verknüpfen; auch nach Abschluss auffindbar halten. |
| QS-009 | Unterbrechen, fortsetzen, wiedereröffnen; nach Neustart gespeicherten Stand und letzten nutzbaren Kontext wiederfinden. Ungespeicherte Entwürfe nicht als gespeichert ausgeben. |
| QS-010 | Kurzstudium ohne Kopie, ID-Wechsel, Verlust von Links, Anhängen, Belegen oder Historie erweitern. |
| QS-011 | Studien semantisch verknüpfen und zu ihren Ursprüngen navigieren. |
| QS-012 | Mögliche vorhandene Treffer lokal anzeigen; Anwender entscheidet über Wiederverwendung, Verknüpfung oder Neuanlage. Niemals still zusammenführen. |
| QS-013 | Erkenntnisse mit wiederverwendbaren Begriffs-/Wissenseinträgen verknüpfen, ohne Herkunft zu verlieren. |
| QS-014 | Offline auf unterstützten Hosts erfassen; künftige Mobilhosts speichern lokal und synchronisieren nur über gesondert entworfene konfliktbewusste Sync-Schicht. Spracheingabe optional und explizit, kein Offline-Zwang. |
| QS-015 | Vorläufige Erkenntnisse korrigieren, Herkunft erhalten; bei verfügbarer Versionshistorie frühere Fazits abrufen. Activity History nicht als vollständige Versionshistorie ausgeben. |
| QS-016 | Widersprüchliche Quellen und Argumente mit Kontext, Unsicherheit und Herkunft gegenüberstellen; kein automatisches theologisches Urteil. |

Ablauf: Frage eingeben, speichern, zum Lesen zurückkehren; sofort untersuchen oder im Eingang lassen. Wiedervorlage unabhängig vom Status. Suche und Filter für Eingang, unterbrochene Studien, offene Fragen, Umfang und Themen, sobald strukturiert unterstützt. Mobil/Sprache, automatische Vorschläge und externe Quellenbeschaffung sind spätere Erweiterungen, keine V1-Zusagen.

**Beispiel für die fachliche Abnahme (kein theologisches Ergebnis):** Der Anwender hört „Habemus Papam“ und erfasst „Ist der Titel Vater/Heiliger Vater mit Matthäus 23:9 vereinbar?“ Er dokumentiert Wortlaut und Fundstelle, unterscheidet lateinische, italienische und griechische Verwendung, Etymologie und heutigen Gebrauch. Er verknüpft Matthäus 23:5–12, Johannes 17:11 und 1. Korinther 4:14–17, vergleicht Kontext, religiöse Interpretationen und Gegenargumente mit Quellenzuordnung. Eine Frage zur historischen Verwendung des Titels wird weiterführendes Studium. Keine Lehrmeinung ist als Tatsache vorgegeben; Beispiele sind Forschungsfragen, keine verifizierten historischen Ergebnisse oder mitgelieferten urheberrechtlich geschützten Texte.

## 4. Side Track Research – Forschungsabzweigungen (ST)

| ID | Funktionale Anforderung |
|---|---|
| ST-001 | Aus Studium, Bibelstelle, markiertem Wort, Notiz, Zitat oder Quelle neue oder bestehende Untersuchung verknüpfen; Ursprungs-ID und optional Edition/Anker/Auswahlkontext erfassen. |
| ST-002 | Ursprüngliche Lese-/Editorposition und ungespeicherte Änderungen erhalten; vor Navigation speichern oder Entwurf ausdrücklich sichern. |
| ST-003 | Beliebig verschachtelte logische Abzweigungen im Rahmen normaler Ressourcengrenzen, Breadcrumb und Rückkehr; keine fest vorgegebene Zweistufigkeit. |
| ST-004 | Sofort bearbeiten oder im Eingang zurückstellen; Ursprung bleibt erhalten, Abzweigung eigenständig auffindbar. |
| ST-005 | Vorhandene Untersuchungen nach Bezeichnung, Varianten oder Inhalt finden; verlinken statt duplizieren. |
| ST-006 | Zu eigenständigem Studium machen oder Umfang ändern, ursprüngliche Beziehung und Identität erhalten. |
| ST-007 | Ein-/ausgehende Verweise, gemeinsame Referenzen und offene Fragen anzeigen; bei archivierten/gelöschten/nicht verfügbaren Ursprüngen verständlicher Ersatz statt Absturz oder stillem Verlust. |
| ST-008 | Beziehungsrichtung bewahren; Selbst-/Doppelabzweigungen verhindern, Zyklen in hierarchischer Elternprojektion abweisen, zyklische nicht-hierarchische Wissensnetze sicher traversieren. Mehrere Ursprünge zulassen. |

Navigationsstack gehört zur Host-/Application-Sitzung, getrennt von persistierten Forschungsbeziehungen. Quellenanker benötigen stabile Referenz und Ersatzmetadaten. Bei veränderter Ausgabe oder fehlender Position verständlich zur verfügbaren Position bzw. gekennzeichnetem Ersatz zurückkehren. Eine grafische Netzansicht ist später optional, keine Voraussetzung für Nutzbarkeit.

## 5. Wort- und Begriffsuntersuchungen (WC)

| ID | Funktionale Anforderung |
|---|---|
| WC-001 | Wiederverwendbaren Begriff mit Hauptbezeichnung, Aliasen, Sprache, Thema und verknüpften Studien anlegen; Homonyme und verschiedene Bedeutungen unterscheiden. |
| WC-002 | Originalform/Lemma, Transliteration, Morphologie, Bedeutungen, Kontext und Beispiele mit Quelle und Ausgabe erfassen. Hebräisch, Aramäisch, Griechisch und Schriftstellenmetadaten liefert das Fachprofil; Core interpretiert weder Theologie noch Grammatik. |
| WC-003 | Moderne Definitionen, historischen Gebrauch, Übersetzungsvarianten und verwandte/abzugrenzende Begriffe vergleichen; Wortherkunft nicht mit Kontextbedeutung verwechseln. |
| WC-004 | Primärtexte, außerbiblischen Sprachgebrauch, Lexika, Kommentare, unterschiedliche theologische Deutungen und Gegenbeispiele verknüpfen; Fundstellen dokumentieren, Lizenzgrenzen für Speicherung/Weitergabe wahren. |
| WC-005 | Quellenzitate, Beobachtungen, Hypothesen, Interpretationen, persönliche Anwendung, Fazit und offene Fragen unterscheiden; Belegstärke als Anwenderbewertung kennzeichnen. |
| WC-006 | Begriff aus mehreren Studien wiederverwenden, Rückverweise navigieren, mögliche Duplikate/verwandte Begriffe zur Auswahl vorschlagen und unterschiedliche Bedeutungsidentitäten erhalten. |
| WC-007 | Begriffe aktualisieren, ohne ursprüngliche Studienbelege zu überschreiben; nach Bezeichnungen, Aliasen, Sprache und Referenzen suchen, sobald strukturiert indiziert. |

Beispiel: Vergebung → „Was bedeutet Reue?“ Bedauern, Schuldgefühl, Sinnesänderung, Verhaltensänderung und verwandte Begriffe werden als Untersuchungsfragen unterschieden, nicht als vorgegebene Synonyme. Urtext, Kontext, Übersetzungen, biblische Beispiele, historische Quellen, unterschiedliche Auslegungen und persönliche Anwendung getrennt dokumentieren. Später verlinkt eine Studie über Barmherzigkeit denselben Begriff. Das persönliche Wissenslexikon ist benutzergepflegt und quellenbasiert, kein autoritatives Wörterbuch und kein Ersatz für die Übersetzungswerkbank.

## 6. Freiwillige persönliche Entwicklung und Training (PT)

Ziel ist die Anwendung von Erkenntnissen durch selbst gewählte Ziele, konkrete Übungen und Reflexion. Allgemeine Übungsverwaltung ist ein Wiederverwendungskandidat für Lern-/Forschungsprofile; geistige Trainingsinhalte, Bibelstellen und seelsorgerlich/theologische Bedeutungen bleiben im Bibelprofil. Kein medizinisches, therapeutisches oder seelsorgerliches Entscheidungssystem.

| ID | Funktionale Anforderung |
|---|---|
| PT-001 | Persönliches Ziel mit Motivation, optionaler Dauer und verknüpften Studien/Begriffen definieren, bearbeiten, pausieren, abschließen oder aufgeben; keine Pflichtzeit oder feste Progression. |
| PT-002 | Bibelstellen, Quellen und selbst gewählte Grundsätze mit Ziel, Plan oder Übung verbinden; Vorlagenvorschlag von eigenem Vorhaben unterscheiden. |
| PT-003 | Bearbeitbare Übungen mit Kontext, beabsichtigtem Verhalten, optionaler Häufigkeit, Notiz, Erinnerung und Rückblickdatum; einmalig oder wiederkehrend. |
| PT-004 | Freiwillige Reflexion: Situation, Reaktion, Alternative, hilfreicher Grundsatz/Quelle, nächster Vorsatz; auch Vorbereitung auf bevorstehende Situationen. |
| PT-005 | Erledigung selbst gewählter Aktivitäten und qualitative Reflexion dokumentieren; auslassen, überspringen, pausieren und verschieben ohne Schuldzuweisung. Keine geistigen/moralischen Reifepunkte, Ranglisten, Streak-Druck oder automatische Charakterbewertung. |
| PT-006 | Eigene wiederverwendbare Vorlagen/Pläne und konfigurierbare Phasen; ausdrücklich neue Instanz starten; Vorlagenänderungen überschreiben keine alten Reflexionen oder laufenden Vorhaben. |
| PT-007 | Erinnerungen nur nach Zustimmung, neutrale Texte, diskrete Benachrichtigung, verschieben/deaktivieren; keine privaten Inhalte öffentlich anzeigen. Offline ohne externe Konten/KI. |
| PT-008 | Private Reflexionen standardmäßig nicht in allgemeinen Suchvorschauen, Telemetrie, automatischen Aktivitätsbeschreibungen oder gewöhnlichen geteilten Exporten anzeigen; ausdrückliche kontrollierte Aufnahme auch für externe KI/Sync. Vollbackup/Wiederherstellung ausdrücklich und geschützt; keine nicht implementierte Verschlüsselung behaupten. |
| PT-009 | Langzeitreflexion anhand eigener Notizen und optionaler sachlicher Aktivitätshistorie; keine Vergleiche mit anderen Personen oder Bewertung moralischer/theologischer Konformität. |
| PT-010 | Studium → Übung → Erfahrung/Reflexion → neue Frage/Studium; Beziehungen und Privatheitsgrenzen bewahren statt sensible Texte zu kopieren. |

Beispiel: Selbstbeherrschung ausgehend von Galater 5:22–23, ergänzend etwa Sprüche 16:32, 25:28, Jakobus 1:19–20 und 1. Korinther 9:25–27. Freiwillige Phasen: verstehen, Auslöser beobachten, andere Verhaltensweise auswählen und ausprobieren (z. B. vor einer Antwort nachdenken), reflektieren und anpassen. Vier Wochen sind nur ein änderbares Beispiel. Weitere Themen: Geduld, Liebe, Freude, Frieden, Freundlichkeit, Güte, Glauben/Treue, Milde, Vergebung, Demut, Zuhören, Kritik, Dankbarkeit, Vorurteile, Konfliktlösung, Lehren, Predigtdienst, Studiergewohnheiten und Gebet. Benennungen können je nach Bibelübersetzung variieren. Das Programm unterstützt eigene Entscheidungen, beurteilt weder Glauben, geistige Reife, Gesundheit noch moralischen Wert.

Datenschutz-Gate: vor Speicherung sensibler Reflexion in einer als privat bezeichneten Funktion Bedrohungsmodell und tatsächlichen Schutz dokumentieren; kontrollierte Suche/Export/Benachrichtigung/Logs, ggf. getrennte lokale Datenbereiche, klare Backup-Aufnahme, verfügbare Zugriffs- und Verschlüsselungskontrollen. Kein Schutzversprechen gegen Nutzer desselben OS-Kontos, Administratoren oder kompromittierte Geräte. Keine externe Übertragung ohne ausdrückliche Wahl. Löschung und Backup-Aufbewahrung erläutern. Öffentliche Beispiele und Tests verwenden fiktive Daten.

## 7. Architekturgrenze und gestufte Bereitstellung

Zunächst bestehende Project/Entry/Template/Tag/Collection/EntryLink/Attachment/Search und neutrale Forschungsfrage-/Quellenvorlagen verwenden. V1 kann Studien mit manuellen Vorlagen und Links annähern, nicht als fertige Spezialfunktion ausgeben. Früher Ausbauschritt nach V1: Frage erfassen, Eingang/Status, stabile Links/Wiederverwendung, Ursprung/Rückkehr, einfache Begriffsvorlage und optionale Ziel-/Übungs-/Reflexionsvorlage nach Datenschutzprüfung. Strukturierte Metadaten erst, wenn Filter, Ankerqualität, Integrität oder Privatheit mit den vorhandenen Mitteln nicht ausreichen. Diese Dokumentationsänderung führt keine Migration ein.

Später: strukturierte Studienfacetten, Begriffsbedeutungen und Quellenanker, Backlink-Explorer, bearbeitbare Pläne und Übungsvorkommen, Erinnerungen, private Such-/Exportregeln, Mobil/Sync, optionale Graph-/Duplikatvorschläge. V1-Abnahme bleibt bestehen. Persönliches Studium nicht auf vollständigen Bibelkorpus, Graph, Automatisierung, Mobil, KI oder Übersetzungswerkbank warten lassen. Konkrete Ausbauschritte und Abnahmebelege vor Verfügbarkeitsbehauptung. Core-Dienste hostneutral; Fach-/Hostadapter für Bibelauswahl, Terminologie, Benachrichtigung und Berechtigungen. Keine Theologie, Gesundheitsbewertung oder fest verdrahtetes Fachvokabular in gemeinsamer Domain.

Persistenz: stabile IDs, transaktionales Erstellen/Verknüpfen wenn als gemeinsamer Vorgang zugesagt, idempotente Wiederholung, optimistische Versionsprüfung, keine destruktive Erweiterung, expliziter Beziehungslebenszyklus und Archiv-/Restore-Verhalten. Export/Backup erhalten Referenzen über stabile IDs und versionierte Metadaten unter Beachtung von Lizenzen und Privatheit. Neue nummerierte Migrationen, offenes Vokabular nach ADR-002. Aktivitätsbeschreibungen ohne sensible Inhalte; transaktionale Garantien nach ADR-003 erhalten. Keine ungenehmigten projekt-/datenstammübergreifenden Zugriffe. Künftige Sync muss Beziehungen und explizite Konflikte ohne stilles Last-write-wins bewahren.

## 8. Abnahme und Rückverfolgbarkeit

| Szenario | Deckt ab | Nachweis vor Fertigmeldung |
|---|---|---|
| A-Q1 | QS-001,002,008,009,014 | Offline-Frage ohne Pflichtfelder; Neustart, Eingang, Wiedervorlage, Fortsetzen ohne Online-Zwang |
| A-Q2 | QS-003–007,015,016 | Ausgabe/Fundstelle, zugeordnete gegensätzliche Argumente, bearbeitbares eigenes Fazit, fehlende Quelle und Unsicherheit, Korrekturverhalten |
| A-Q3 | QS-010–013 | Gleiche Studien-ID und Quellen-/Anhangslinks nach Erweiterung; keine stille Zusammenführung; Begriffs-Rückverweis |
| A-S1 | ST-001–004 | Dreistufige Abzweigung aus Stelle/Entry; sichere Entwurfsspeicherung, genaue Rückkehr oder Ersatz, zurückgestellte Frage nach Neustart |
| A-S2 | ST-005–008 | Geteilter Untereintrag, Erweiterung, Rückverweise, Selbst-/Doppel-/Hierarchiezyklus-Abweisung, zyklischer Graph, archivierter/fehlender Ursprung |
| A-W1 | WC-001–007 | Gleichlautende Begriffe mit zwei Bedeutungen, Aliase, Fundstellen, Beleg-/Interpretationstrennung, Wiederverwendung und Aktualisierung |
| A-P1 | PT-001–006,009,010 | Freiwilliger Plan, Übungen, auslassen/pausieren/verschieben, unabhängige Vorlagenrevision, Reflexion mit Folgefrage; keine Punkte/Ranglisten |
| A-P2 | PT-007,008 | Erinnerung standardmäßig aus, diskrete Vorschau, kein privater Text in Logs/gewöhnlichem Export oder unberechtigter Suche/KI/Sync; explizite geschützte Sicherung/Wiederherstellung, Aufbewahrung und Löschung |
| A-X1 | alle zutreffenden | Transaktionsfehler/Rollback, konkurrierende Bearbeitung, Neustart, Migration aus bestehender DB, Export/Restore mit stabilen Links und Privatheit, Offline und profilübergreifende Nutzung |

Bei Umsetzung gezielte Domain-/Application-/Infrastructure-Tests und Host-Interaktionstests ergänzen; reale Desktop-/Mobilbedienung manuell prüfen, soweit nicht automatisiert. Bestehenden Smoke-Gate und produktive Komposition bei neuen Core-Diensten prüfen. Ausschließlich synthetische Testdaten, keine echten privaten Tagebücher. Dies sind zukünftige Abnahmefälle, keine Testergebnisse.

## 9. Offene Entscheidungen

Konkrete Metadaten/Speicherform, projektübergreifende Reichweite, private Suche und Export, Benachrichtigungs-Host-API, Sync/Konfliktmodell, lokalisierte Terminologie, verfügbare und lizenzierte Bibel-/Lexikonquellen, Editionsanker und optionaler eigener Host sind vor jeweiliger Umsetzung zu entscheiden. Core-Aufnahme erfordert mindestens zwei plausible Profile und eine konkret neutrale Abstraktion. Keine neue externe Abhängigkeit oder Release-Zusage.
