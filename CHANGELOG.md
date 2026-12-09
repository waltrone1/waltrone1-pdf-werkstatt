# Changelog

All notable changes to WALTRONE PDF-Werkstatt will be documented here.

Part of the WALTRONE Community Tools collection.

---

## [3.0.2.0] – Release candidate / Release-Kandidat

Independent All-in-One – HF12

### English

- Updated package version to resolve the MSIX identity conflict with the earlier 3.0.1.0 draft.
- Retained all HF12 improvements to direct PDF text editing, additional font encodings and text object mapping.
- Improved repeated PDF/A export: already conforming files are retained without unnecessary reconversion.
- Improved text editing after saving annotations and PDF/A documents.
- Corrected underline positioning in the editor and PDF export.
- Improved interactive form creation, form flattening, plan comparison, technical document checks and justified text export.
- Retained automated Windows build, MSIX packaging, portable ZIP output and WinGet commands for the Microsoft Store.
- No new runtime dependencies or functional changes compared with the last HF12 repeat-export fix.

### Deutsch

- Paketversion zur Behebung des MSIX-Identitätskonflikts mit dem vorherigen Entwurf 3.0.1.0 erhöht.
- Sämtliche HF12-Korrekturen zur direkten Textbearbeitung, zusätzlichen Schriftkodierungen und Textobjektzuordnung übernommen.
- Wiederholte PDF/A-Exporte verbessert: bereits konforme Dateien werden ohne unnötige Neukonvertierung übernommen.
- Textbearbeitung nach dem Speichern von Anmerkungen und PDF/A-Dokumenten verbessert.
- Unterstreichungsposition in der Ansicht und im PDF-Export korrigiert.
- Formularerstellung, Formularfixierung, Planvergleich, technische Dokumentenprüfung und Blocksatzexport verbessert.
- Automatischer Windows-Build, MSIX-Paketierung, portables ZIP und WinGet-Befehle für den Microsoft Store beibehalten.
- Keine neuen Laufzeitabhängigkeiten oder Funktionsänderungen gegenüber dem letzten HF12-Wiederholungsfix.

### Known limitations / Bekannte Einschränkungen

- Direct text editing depends on PDF structure and font resources. / Die direkte Textbearbeitung hängt von PDF-Aufbau und Schriftressourcen ab.
- Redaction can limit further editing of remaining text. / Nach dem Schwärzen kann die weitere Textbearbeitung eingeschränkt sein.
- Word export is text-based. / Der Word-Export ist textbasiert.
- HEIC/HEIF support is disabled. / HEIC/HEIF ist deaktiviert.
- PDF/A requires revalidation after changes. / PDF/A muss nach Änderungen erneut geprüft werden.

Public binary distribution remains subject to outstanding artifact, license and native security reviews. / Die öffentliche Binärverteilung setzt die ausstehenden Paket-, Lizenz- und nativen Sicherheitsprüfungen voraus.

## [3.0.1.0] – Development milestone / Entwicklungsstand

HF12 introduced the text, PDF/A, form and technical-tool corrections consolidated in 3.0.2.0. / HF12 führte die in 3.0.2.0 zusammengefassten Text-, PDF/A-, Formular- und Werkzeugkorrekturen ein.

## [3.0.0.0] – Independent All-in-One

- Redesigned PDF architecture based on open-source components. / Überarbeitete PDF-Architektur auf Basis von Open-Source-Komponenten.
- Integrated PDF/A creation and veraPDF validation. / Integrierte PDF/A-Erstellung und veraPDF-Validierung.
- Updated bundled PDF libraries, including QPDF 12.4.3 in HF11. / Aktualisierte PDF-Bibliotheken einschließlich QPDF 12.4.3 in HF11.
- Windows One-Folder and MSIX packaging established. / Windows-One-Folder-Build und MSIX-Paketierung etabliert.

---

WALTRONE – Software. Mit Charakter.
