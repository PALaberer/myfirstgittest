# Requirement: Benutzeranmeldung

| Feld               | Wert                                |
| ------------------ | ----------------------------------- |
| Bezeichnung        | Benutzeranmeldung (Login)           |
| ID                 | REQ-LOGIN-001                       |
| Gültigkeitsbereich | WPF-Client (Demo), Modul Auth       |
| Komponente         | `LoginView.xaml` / `LoginViewModel` |
| Version            | 1.1                                 |
| Status             | FinalFinal                          |

## Beschreibung

Ein registrierter Nutzer meldet sich im WPF-Client über das `LoginView` mit E-Mail-Adresse und Passwort an. Nach erfolgreicher Anmeldung navigiert die Anwendung zum `MainView`. Die Logik liegt im `LoginViewModel` (MVVM); Eingaben werden per Data Binding gebunden.

## Akzeptanzkriterien

- Der `LoginCommand` ist nur aktiv (`CanExecute`), wenn beide Felder befüllt sind.
- Bei gültigen Zugangsdaten navigiert die App zum `MainView`.
- Bei falschen Zugangsdaten zeigt das View die gebundene Meldung "E-Mail oder Passwort ist ungültig." an (Property `ErrorMessage`).
- Nach fünf Fehlversuchen wird der `LoginCommand` für zehn Minuten deaktiviert.
- Das Passwort wird über ein `PasswordBox`-Element verdeckt eingegeben.

## Fehlerzustände

- Leeres E-Mail-Feld: Validierungshinweis "Bitte E-Mail-Adresse eingeben." (`IDataErrorInfo`/Validation).
- Leeres Passwortfeld: "Bitte Passwort eingeben."
- Backend nicht erreichbar: "Anmeldung derzeit nicht möglich. Bitte später erneut versuchen."

## Technische Hinweise (WPF/MVVM)

- Binding-Mode für die Felder: `TwoWay`, `UpdateSourceTrigger=PropertyChanged`.
- `PasswordBox` bindet nicht direkt – Passwort über Behavior oder Code-behind an das ViewModel übergeben.
- Anmeldevorgang asynchron (`async`/`await`), UI bleibt responsiv; Busy-Indikator über `IsBusy`.

## Offene Punkte

- Soll eine "Angemeldet bleiben"-Option (Token-Persistenz) ergänzt werden?

> Hinweis: Fiktive Demo-Definition zu Testzwecken. Keine realen Daten.
