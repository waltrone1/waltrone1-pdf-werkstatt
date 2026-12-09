# Usage / Bedienungsanleitung

WALTRONE PDF-Werkstatt – Independent All-in-One

[Back to README / Zurück zur README](../README.md)

## English

### Installation

Use the [Microsoft Store](https://apps.microsoft.com/detail/9N3MJF1GMCNB) or Windows Package Manager:

```powershell
winget install --id 9N3MJF1GMCNB --exact --source msstore
```

To update:

```powershell
winget upgrade --id 9N3MJF1GMCNB --exact --source msstore
```

These commands install the currently available Store version. The 3.0.2.0 release candidate may not yet be available. A portable build requires the complete application folder, not only the EXE.

### Workspaces

| Workspace | Purpose |
|---|---|
| Office & Documents | Read, edit and annotate PDFs; use forms and OCR. |
| Construction & Authorities | Compare plans, calibrate scale, measure lengths and areas. |
| PDF Tools | Merge, split, convert and organize documents; use the tool search. |

![Home](../screenshots/02-home.png)

### Edit text and work with forms

Open a PDF, select an unambiguous text range, right-click and choose the text editing command. Save a copy and reopen it to check the result. Edit restrictions may apply to complex, signed, encrypted or rotated content and unsupported font encodings.

For forms, fill existing fields using the selection tool. Standard new text, date, checkbox and dropdown fields are supported in the release candidate within supported document structures. Keep the original before flattening fields.

![PDF Editor](../screenshots/03-pdf-editor.png)

### OCR and Word export

Use OCR for scanned pages when text is not selectable. Review the recognized text. Word export is text-based; original formatting, graphics and form values may not be retained.

### Redaction and privacy

Finish ordinary text edits first. Apply redaction to confidential content, export a separate sanitized PDF and verify that the sensitive information cannot be selected, copied or found. Inspect the result for other sensitive material in metadata, attachments and annotations as appropriate. Some redaction paths may limit subsequent editing of the remaining text. Visual pixelation, highlighting and strikethrough are not substitutes for redaction.

### PDF/A

In Construction & Authorities or PDF Tools, create a PDF/A-2b document and use the integrated veraPDF validation. After edits, validate the resulting file again. A prior green status is not proof of conformance after a change. Save the original separately.

### Technical drawings

Load the comparison plan, align it with the main plan and adjust overlay opacity. Calibrate using a known reference length before relying on measurements. Technical checks assist review but do not constitute official approval.

![Plan comparison](../screenshots/04-plan-comparison.png)

## Deutsch

### Installation

Die Anwendung ist über den [Microsoft Store](https://apps.microsoft.com/detail/9N3MJF1GMCNB) oder WinGet erhältlich:

```powershell
winget install --id 9N3MJF1GMCNB --exact --source msstore
```

Aktualisieren:

```powershell
winget upgrade --id 9N3MJF1GMCNB --exact --source msstore
```

Die Befehle installieren die jeweils verfügbare Store-Version. Der Release-Kandidat 3.0.2.0 ist möglicherweise noch nicht verfügbar. Für eine portable Version wird der vollständige Programmordner benötigt, nicht nur die EXE.

### Arbeitsbereiche

| Bereich | Zweck |
|---|---|
| Büro & Dokumente | PDFs lesen, bearbeiten, kommentieren, Formulare und OCR nutzen. |
| Bau & Behörde | Pläne vergleichen, Maßstab kalibrieren, Längen und Flächen messen. |
| PDF-Werkzeuge | Dokumente zusammenführen, teilen, konvertieren und organisieren; Werkzeugsuche nutzen. |

### Textbearbeitung und Formulare

PDF öffnen, einen eindeutigen Textbereich markieren, Rechtsklick und „Text bearbeiten“ auswählen. Eine Kopie speichern, erneut öffnen und das Ergebnis kontrollieren. Komplexe, signierte, verschlüsselte oder gedrehte Inhalte sowie nicht unterstützte Schriftkodierungen können die Bearbeitung einschränken.

Vorhandene Formularfelder mit dem Auswahlwerkzeug ausfüllen. Standard-Text-, Datums-, Checkbox- und Dropdown-Felder lassen sich im Release-Kandidaten bei unterstützten Dokumentstrukturen erstellen. Vor dem Fixieren von Feldern das Original sichern.

### OCR und Word-Export

Bei nicht auswählbarem Text auf gescannten Seiten die OCR-Funktion verwenden. Erkannte Texte kontrollieren. Der Word-Export ist textbasiert; Layout, Bilder und Formularwerte werden möglicherweise nicht übernommen.

### Schwärzen und Datenschutz

Zuerst normale Textänderungen abschließen. Vertrauliche Inhalte schwärzen, eine separate bereinigte PDF exportieren und kontrollieren, dass die betreffenden Informationen nicht mehr auswählbar, kopierbar oder auffindbar sind. Je nach Dokument auch Metadaten, Anhänge und Anmerkungen auf vertrauliche Inhalte prüfen. Manche Schwärzungsverfahren können die weitere Bearbeitung der verbliebenen Texte einschränken. Optisches Verpixeln, Hervorheben und Durchstreichen ersetzen keine sichere Schwärzung.

### PDF/A

Unter Bau & Behörde oder PDF-Werkzeuge ein PDF/A-2b erstellen und mit der integrierten veraPDF-Funktion prüfen. Nach Änderungen die erzeugte Datei erneut validieren. Eine frühere grüne Anzeige bestätigt nicht die Konformität einer später geänderten Datei. Das Original separat sichern.

### Technische Zeichnungen

Vergleichsplan laden, zum Hauptplan ausrichten und Deckkraft der Überlagerung einstellen. Maßstab mit einer bekannten Referenzlänge kalibrieren, bevor Messwerte verwendet werden. Die technische Einreichungsprüfung unterstützt die Kontrolle, ersetzt jedoch keine amtliche Freigabe.

![Technical tools](../screenshots/05-technical-tools.png)

---

## Support

- [Official website / Offizielle Webseite](https://waltrone.de/)
- [Report an issue / Fehler melden](https://github.com/waltrone1/waltrone1-pdf-werkstatt/issues)

Do not publish confidential documents in issue reports. / Keine vertraulichen Dokumente in öffentlichen Fehlermeldungen veröffentlichen.

WALTRONE – Software. Mit Charakter.
