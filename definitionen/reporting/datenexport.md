# Requirement: Datenexport

| Feld               | Wert                                |
|--------------------|-------------------------------------|
| Bezeichnung        | Datenexport (CSV)                   |
| ID                 | REQ-REPORT-001                      |
| Gültigkeitsbereich | WPF-Client (Demo), Modul Reporting  |
| Komponente         | `ReportView.xaml` / `ReportViewModel` |
| Version            | 1.0                                 |
| Status             | Entwurf                             |

## Beschreibung

Ein angemeldeter Nutzer kann die im `ReportView` angezeigten Datensätze (`DataGrid`, gebunden an eine `ObservableCollection`) als CSV-Datei exportieren. Der Export wird über den `ExportCsvCommand` im `ReportViewModel` ausgelöst.

## Akzeptanzkriterien

- Die Schaltfläche "Export CSV" ist an den `ExportCsvCommand` gebunden und nur aktiv, wenn Datensätze vorhanden sind.
- Ein `SaveFileDialog` lässt den Nutzer Speicherort und Dateinamen wählen.
- Die Datei enthält eine Kopfzeile mit den Spaltennamen.
- Trennzeichen ist das Semikolon; Kodierung UTF-8.
- Vorgeschlagener Dateiname: `export_JJJJ-MM-TT.csv`.

## Fehlerzustände

- Keine Datensätze: Button deaktiviert bzw. Hinweis "Es liegen keine Daten zum Export vor."
- Schreibfehler (Datei gesperrt/kein Zugriff): "Datei konnte nicht gespeichert werden."
- Export größer als 50.000 Zeilen: Hinweis auf eingeschränkte Verarbeitbarkeit, Export wird dennoch erzeugt.

## Technische Hinweise (WPF/MVVM)

- Export asynchron (`async`/`await`), damit die UI bei großen Datenmengen nicht blockiert; Fortschritt über `IsBusy`.
- Dateidialog über Service kapseln (testbar), nicht direkt im ViewModel instanziieren.
- CSV-Erzeugung kulturunabhängig (`CultureInfo.InvariantCulture`) zur Vermeidung von Trennzeichen-/Dezimalproblemen.

## Offene Punkte

- Soll zusätzlich ein Excel-Export (XLSX) angeboten werden?

> Hinweis: Fiktive Demo-Definition zu Testzwecken. Keine realen Daten.
