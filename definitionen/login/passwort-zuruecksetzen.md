# Requirement: Passwort zurücksetzen

| Feld               | Wert                                  |
|--------------------|---------------------------------------|
| Bezeichnung        | Passwort zurücksetzen                 |
| ID                 | REQ-LOGIN-002                         |
| Gültigkeitsbereich | WPF-Client (Demo), Modul Auth         |
| Komponente         | `ResetPasswordView.xaml` / `ResetPasswordViewModel` |
| Version            | 1.0                                   |
| Status             | Entwurf                               |

## Beschreibung

Ein Nutzer, der sein Passwort vergessen hat, öffnet aus dem `LoginView` über einen Link das `ResetPasswordView`. Nach Eingabe der E-Mail fordert das `ResetPasswordViewModel` per Service einen Zurücksetz-Link an, der dem Nutzer per E-Mail zugestellt wird.

## Akzeptanzkriterien

- Der Link "Passwort vergessen?" im `LoginView` öffnet das `ResetPasswordView`.
- Nach Eingabe einer registrierten E-Mail wird über den `RequestResetCommand` eine Zurücksetz-E-Mail ausgelöst.
- Der Zurücksetz-Link ist 60 Minuten gültig.
- Das neue Passwort muss mindestens zehn Zeichen, einen Großbuchstaben und eine Ziffer enthalten (Validierung im ViewModel).

## Fehlerzustände

- Unbekannte E-Mail: Aus Sicherheitsgründen identische Bestätigung wie bei bekannter E-Mail.
- Abgelaufener Link: "Dieser Link ist nicht mehr gültig. Bitte fordern Sie einen neuen an."
- Passwort zu schwach: gebundener Validierungsfehler "Das Passwort erfüllt die Anforderungen nicht."

## Technische Hinweise (WPF/MVVM)

- Navigation `LoginView` → `ResetPasswordView` über den Navigation-/Dialog-Service, nicht über Code-behind-Window-Instanzen.
- `RequestResetCommand` als `AsyncRelayCommand`; Doppelklicks über `CanExecute`/`IsBusy` verhindern.
- Eingabevalidierung über `INotifyDataErrorInfo`.

## Offene Punkte

- Wie viele Zurücksetz-Anfragen pro Stunde sollen erlaubt sein (Rate-Limit)?

> Hinweis: Fiktive Demo-Definition zu Testzwecken. Keine realen Daten.
