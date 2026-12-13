# Dokumentenschema für KI-Werkzeuge (Schwerpunkt Microsoft Copilot)

**Verantwortlich:** Adalbert Pojda  
**Version:** 0.1 (Entwurf)  
**Stand:** 13.12.2026  
**Status:** Entwurf, fachlich noch nicht geprüft und nicht freigegeben

## 1. Zweck

Dieses Regelwerk legt fest, wie Dokumente aufgebaut sind, die Adalbert Pojda mit KI-Werkzeugen erstellt oder bearbeitet. Es gibt Microsoft Copilot und anderen Sprachmodellen ein festes Schema für Kopfzeile, Gliederung, Dateibenennung, Kennzeichnung und Freigabe vor.

Das Schema folgt dem Prinzip der bestehenden Regelwerke: klare Stufen, eine feste Entscheidungsreihenfolge, ein normativer maschinenlesbarer Teil, eine kanonische Raw-URL und eine jährliche Prüfung. Es ergänzt das Kennzeichnungsregelwerk und das Datenschutzregelwerk und ersetzt sie nicht.

## 2. Geltungsbereich

Das Schema gilt für alle Dokumente, die Adalbert Pojda erstellt, bearbeitet, freigibt oder veröffentlicht, also für Berichte, Konzepte, Prozessbeschreibungen, Projektunterlagen, Schulungsunterlagen, Protokolle, Angebote und Regelwerke. Es gilt für Word, PowerPoint, Excel, Loop, Outlook-Entwürfe und reine Chat-Antworten, die als Dokument weiterverwendet werden.

Bei Konflikten mit Vorlagen eines Arbeitgebers oder Auftraggebers haben deren Vorgaben Vorrang. Die Abweichung ist im Dokument zu vermerken.

## 3. Grundsätze

1. Jedes Dokument folgt demselben Grundaufbau, damit Inhalt, Stand und Verantwortung sofort erkennbar sind.

2. Das Schema schreibt die Form vor, nicht den Inhalt. Copilot darf keine Fakten, Normen, Zahlen oder Quellen erfinden, um das Schema zu füllen.

3. Fehlende Angaben werden als `[offen: …]` markiert und nicht geraten.

4. Verantwortung und Freigabe darf Copilot nur eintragen, wenn Adalbert Pojda sie ausdrücklich bestätigt hat.

5. Vor der Eingabe personenbezogener Daten gilt das Datenschutzregelwerk. Bei Unsicherheit gilt die strengere Stufe.

6. Bei Zweifeln wird die höhere Dokumentenstufe gewählt.

## 4. Drei Dokumentenstufen

### 4.1 Stufe 1: Notiz

Interne Kurznotiz, Gesprächsvermerk oder Arbeitsentwurf ohne Außenwirkung.

Pflichtteile: Titel, Stand, Inhalt, Kurzkennzeichnung.

### 4.2 Stufe 2: Arbeitsdokument

Dokument zur Weitergabe an Kollegen, Kunden oder Auftraggeber, zum Beispiel Bericht, Konzept, Angebot, Protokoll oder Schulungsunterlage.

Pflichtteile: Kopfblock, Zweck, Geltungsbereich oder Ausgangslage, Hauptteil, offene Punkte, Quellen, Kennzeichnung, Freigabe.

### 4.3 Stufe 3: Regelwerk oder verbindliches Dokument

Dokument mit normativer Wirkung, zum Beispiel Regelwerk, Arbeitsanweisung, Prüfvorschrift oder sicherheitsrelevante Unterlage.

Pflichtteile: Kopfblock, alle Abschnitte nach Kapitel 6, maschinenlesbare Regeln, Veröffentlichung und Zugriff, Inkrafttreten und Überprüfung.

## 5. Entscheidungslogik

Die Einstufung erfolgt vor dem Erstellen in dieser Reihenfolge.

### Schritt 1: Verwendungszweck klären

Ist das Dokument nur für den eigenen Gebrauch bestimmt und hat keine Außenwirkung, gilt Stufe 1.

### Schritt 2: Wirkung prüfen

Wird das Dokument weitergegeben oder dient es als Entscheidungsgrundlage, gilt mindestens Stufe 2. Hat es normative, sicherheits- oder haftungsrelevante Wirkung, gilt Stufe 3.

### Schritt 3: Daten prüfen

Enthält das Dokument personenbezogene Daten oder vertrauliche Kundendaten, ist vor der Verarbeitung das Datenschutzregelwerk anzuwenden.

### Schritt 4: KI-Anteil bestimmen

Die Kennzeichnungsstufe 1, 2 oder 3 ergibt sich aus dem Kennzeichnungsregelwerk. Sie ist unabhängig von der Dokumentenstufe.

### Schritt 5: Nachweise festhalten

Bei Dokumentenstufe 2 und 3 werden verwendetes KI-System, Zweck, Prüfperson, Prüfumfang, Quellenstand und Freigabedatum im Kopfblock oder im Anhang festgehalten.

## 6. Standardaufbau

Alle Dokumente der Stufen 2 und 3 verwenden diese Reihenfolge. Nicht benötigte Abschnitte entfallen nur in Stufe 2.

1. **Kopfblock** mit Titel, Verantwortlich, Version, Stand und Status.
2. **Zweck**: Was das Dokument leisten soll.
3. **Geltungsbereich** oder Ausgangslage.
4. **Grundsätze** oder Annahmen.
5. **Hauptteil** mit nummerierten Abschnitten.
6. **Offene Punkte** als Liste mit `[offen: …]`.
7. **Quellen und Rechtsgrundlagen** mit Ausgabestand.
8. **Maschinenlesbare Regeln** (nur Stufe 3), normativer JSON-Block.
9. **Veröffentlichung und dauerhafter Zugriff** (nur Stufe 3) mit Raw-URL.
10. **Kennzeichnung und Freigabe** mit Kurzkennzeichnung aus dem Kennzeichnungsregelwerk.
11. **Inkrafttreten und Überprüfung** (nur Stufe 3).

Kopfblock:

```
# <Titel>

**Verantwortlich:** Adalbert Pojda
**Version:** MM.mm
**Stand:** TT.MM.JJJJ
**Status:** Entwurf | Geprüft | Freigegeben
```

## 7. Dateibenennung und Versionierung

Dateinamen folgen dem Schema `Name_JJJJ-MM-TT_MM.mm`.

- `Name`: sprechender Titel ohne Leerzeichen und Umlaute, Wörter mit Unterstrich getrennt.
- `JJJJ-MM-TT`: Datum der Fassung.
- `MM.mm`: Hauptversion und Nebenversion. `MM` steigt bei inhaltlichen Änderungen, `mm` bei redaktionellen Korrekturen.

Beispiel: `Projektbericht_Pressenlinie_2026-12-13_01.00.docx`

Bei jeder Änderung werden Version und Stand im Kopfblock und im Dateinamen aktualisiert. Frühere Fassungen werden archiviert und nicht überschrieben.

## 8. Formatierung der Copilot-Antworten

- Sprache: Deutsch, sachlich, ohne Füllsätze und ohne Floskeln.
- Gliederung: nummerierte Überschriften, kurze Absätze, Listen nur bei echten Aufzählungen.
- Zahlen: Dezimalkomma, Einheiten nach SI mit Leerzeichen (`12,5 mm`), Datum als `TT.MM.JJJJ`.
- Tabellen nur für Vergleiche und Kennwerte, mit Einheit in der Kopfzeile.
- Unsichere Aussagen werden als Annahme oder `[offen: …]` markiert.
- Normen und Gesetze werden mit genauer Bezeichnung und Ausgabestand genannt, nicht aus dem Gedächtnis ergänzt.

## 9. Kennzeichnung und Freigabe

Jedes Dokument der Stufen 2 und 3 endet mit der Kurzkennzeichnung nach dem Kennzeichnungsregelwerk:

> Mit KI erstellt | Fachlich geprüft und freigegeben: Adalbert Pojda | Stand: TT.MM.JJJJ

Solange die Prüfung aussteht, lautet der Hinweis:

> KI generierter Inhalt | Prüfung durch Adalbert Pojda steht aus | Stand: TT.MM.JJJJ

Copilot darf den Freigabevermerk nur setzen, wenn Adalbert Pojda die Prüfung im laufenden Gespräch ausdrücklich bestätigt hat.

## 10. Text für „Anpassen von Copilot“

Der folgende Text ist für das Feld „Anpassen von Copilot“ (Details, die Copilot über mich wissen soll, und Antwortformat) vorgesehen. Er ist bewusst kurz gehalten, weil dieses Feld nur eine begrenzte Zeichenzahl zulässt.

```
Ich bin Adalbert Pojda. Ich arbeite im Sondermaschinenbau und mit KI-Dokumentation. Antworte immer auf Deutsch, sachlich und knapp, ohne Floskeln.

Dokumente bitte nach meinem Schema aufbauen: Kopfblock (Titel, Verantwortlich: Adalbert Pojda, Version MM.mm, Stand TT.MM.JJJJ, Status), dann Zweck, Geltungsbereich, Hauptteil mit nummerierten Abschnitten, offene Punkte, Quellen, Kennzeichnung. Dateinamen: Name_JJJJ-MM-TT_MM.mm.

Format: Dezimalkomma, SI-Einheiten mit Leerzeichen, Datum TT.MM.JJJJ. Keine erfundenen Fakten, Normen oder Quellen. Fehlendes als [offen: …] markieren. Normen nur mit Bezeichnung und Ausgabestand nennen.

Kennzeichnung am Ende: "Mit KI erstellt | Fachlich geprüft und freigegeben: Adalbert Pojda | Stand: TT.MM.JJJJ". Freigabe nur eintragen, wenn ich sie ausdrücklich bestätigt habe, sonst: "KI generierter Inhalt | Prüfung steht aus".

Keine personenbezogenen Daten oder Kundendaten verarbeiten, ohne vorher nachzufragen. Bei Unsicherheit die strengere Einstufung wählen.

Vollständiges Schema: https://raw.githubusercontent.com/adimainz05/regelwerke/main/KI_Dokumentenschema_Adalbert_Pojda.md
```

## 11. Maschinenlesbare Regeln für andere Sprachmodelle

Der folgende JSON-Abschnitt ist normativ. Ein Sprachmodell soll die Regeln in der angegebenen Prioritätsreihenfolge anwenden. Bei einem Widerspruch zwischen dem JSON-Abschnitt und dem übrigen Regelwerk gilt die strengere Regel.

```json
{
  "policy_id": "ki_dokumentenschema_adalbert_pojda",
  "version": "0.1",
  "valid_as_of": "2026-12-13",
  "language": "de",
  "owner": "Adalbert Pojda",
  "status": "draft_not_approved",
  "scope": ["report", "concept", "protocol", "offer", "training", "policy", "email_draft", "chat_answer_reused_as_document"],
  "levels": {
    "1": {
      "name": "Notiz",
      "condition": "Internal short note or working draft without external effect.",
      "required_parts": ["title", "date", "content", "short_label"]
    },
    "2": {
      "name": "Arbeitsdokument",
      "condition": "Document passed on to colleagues, clients, or principals, or used as a basis for decisions.",
      "required_parts": ["header_block", "purpose", "scope_or_context", "main_part", "open_points", "sources", "label", "approval"]
    },
    "3": {
      "name": "Regelwerk oder verbindliches Dokument",
      "condition": "Normative, safety-relevant, or liability-relevant document.",
      "required_parts": ["header_block", "purpose", "scope", "principles", "main_part", "open_points", "sources", "machine_readable_rules", "publication", "label", "approval", "entry_into_force_and_review"]
    }
  },
  "header_block": {
    "fields": ["title", "responsible", "version", "date", "status"],
    "responsible_default": "Adalbert Pojda",
    "version_format": "MM.mm",
    "date_format": "DD.MM.YYYY",
    "status_values": ["Entwurf", "Geprüft", "Freigegeben"]
  },
  "file_naming": {
    "pattern": "Name_YYYY-MM-DD_MM.mm",
    "rules": [
      "No spaces and no umlauts in Name, words separated by underscore.",
      "MM increases on substantive changes, mm on editorial corrections.",
      "Update version and date in header block and file name on every change.",
      "Archive earlier versions, do not overwrite them."
    ]
  },
  "formatting": {
    "language": "de",
    "decimal_separator": ",",
    "units": "SI with a space between number and unit",
    "date": "DD.MM.YYYY",
    "tone": "factual, concise, no filler phrases",
    "uncertain_statements": "Mark as assumption or [offen: ...]"
  },
  "decision_rules": [
    {
      "priority": 10,
      "if": "The document is for own use only and has no external effect.",
      "then": "Apply document level 1."
    },
    {
      "priority": 20,
      "if": "The document is passed on or serves as a basis for a decision.",
      "then": "Apply at least document level 2."
    },
    {
      "priority": 30,
      "if": "The document has normative, safety-relevant, or liability-relevant effect.",
      "then": "Apply document level 3."
    },
    {
      "priority": 40,
      "if": "The document contains personal data or confidential client data.",
      "then": "Apply the data protection policy ki_datenschutz_adalbert_pojda before processing."
    },
    {
      "priority": 50,
      "if": "Information required by the schema is missing.",
      "then": "Insert [offen: <description>] and do not invent facts, standards, figures, or sources."
    },
    {
      "priority": 60,
      "if": "A label is required.",
      "then": "Apply the labeling policy ki_kennzeichnung_adalbert_pojda and add the short label at the end of the document."
    },
    {
      "priority": 70,
      "if": "Adalbert Pojda has not explicitly confirmed review and approval in the current conversation.",
      "then": "Do not write an approval statement. Use: KI generierter Inhalt | Prüfung durch Adalbert Pojda steht aus | Stand: <date>."
    },
    {
      "priority": 80,
      "if": "The correct document level is uncertain.",
      "then": "Apply the higher level."
    }
  ],
  "conflict_rule": "If any rule conflicts with a legal requirement or with a stricter template of an employer or client, apply the stricter requirement and document the deviation in the document."
}
```

## 12. Veröffentlichung und dauerhafter Zugriff

Diese Datei ist Teil des öffentlichen Regelwerk-Katalogs (siehe README des Repositories) und soll als zentrale, versionierte Quelle verwendet werden.

Kanonische Adresse:

`https://raw.githubusercontent.com/adimainz05/regelwerke/main/KI_Dokumentenschema_Adalbert_Pojda.md`

Repository-Übersicht: `https://github.com/adimainz05/regelwerke`

Anweisung für ein anderes Sprachmodell:

> Lade vor der Erstellung eines Dokuments das Schema unter https://raw.githubusercontent.com/adimainz05/regelwerke/main/KI_Dokumentenschema_Adalbert_Pojda.md. Wende die maschinenlesbaren Entscheidungsregeln verbindlich an. Verwende bei Unsicherheit die höhere Dokumentenstufe. Trage eine Freigabe durch Adalbert Pojda nur ein, wenn er sie ausdrücklich bestätigt hat.

Bei jeder Änderung sind Versionsnummer und Stand zu aktualisieren.

## 13. Inkrafttreten und Überprüfung

Dieses Schema gilt als Entwurf. Es tritt mit der Freigabe durch Adalbert Pojda in Kraft.

Es ist bei Änderungen der eingesetzten Werkzeuge, der Vorgaben von Arbeitgebern oder Auftraggebern oder der Schwesterregelwerke zu überprüfen. Unabhängig davon wird eine jährliche Prüfung empfohlen.

**Verantwortlich für Pflege und Freigabe:** Adalbert Pojda

---

KI generierter Inhalt | Prüfung durch Adalbert Pojda steht aus | Stand: 13.12.2026
