# James Gmail Reader 0.3.30

**Gmail-Benachrichtigungs-Plugin für OpenPets**

James Gmail Reader ist ein Plugin für [OpenPets](https://openpets.dev/), das den Gmail-Posteingang überwacht und James über neu eingegangene E-Mails informiert.

Das Plugin wurde bewusst auf das Wesentliche reduziert: Es erkennt neue Nachrichten und gibt eine Sprachbenachrichtigung aus, ohne den Inhalt der E-Mails vorzulesen.

## ✨ Funktionen

- Überwachung des Gmail-Posteingangs.
- Automatische Erkennung neu eingegangener E-Mails.
- Sprachbenachrichtigung über James.
- Deutsche und englische Lokalisierung.
- Google OAuth 2.0 zur sicheren Anmeldung.
- Keine Ansage von Absender, Betreff oder Nachrichteninhalt.
- Für die Verwendung mit OpenPets entwickelt.

## 🔊 Sprachbenachrichtigung

Bei einer neu eingegangenen E-Mail sagt James:

**„New Email for You“**

Es werden keine weiteren Informationen über die eingegangene Nachricht vorgelesen.

## 🔐 Datenschutz und Berechtigungen

Datenschutz und minimale Berechtigungen stehen bei diesem Plugin im Vordergrund.

- Keine Wiedergabe von E-Mail-Inhalten.
- Keine Ansage von Absendern.
- Keine Ansage von Betreffzeilen.
- Keine Weitergabe von E-Mail-Inhalten an Dritte durch die Benachrichtigungsfunktion.
- Google OAuth 2.0 für die Authentifizierung.

Die tatsächlich benötigten Google-Berechtigungen richten sich nach den im Plugin hinterlegten OAuth-Scopes.

## ⚙️ Installation

1. OpenPets starten.
2. Das Plugin `James Gmail Reader` installieren.
3. Das Plugin aktivieren.
4. Die Google OAuth-Anmeldung durchführen.
5. Den Zugriff auf das gewünschte Google-Konto autorisieren.
6. Nach erfolgreicher Anmeldung kann James den Gmail-Posteingang überwachen.

## 🔑 Google OAuth Einrichtung

Für die Verwendung wird eine eigene Google OAuth-Konfiguration benötigt.

1. [Google Cloud Console öffnen](https://console.cloud.google.com/).
2. Ein Google-Cloud-Projekt erstellen oder auswählen.
3. Die Gmail API aktivieren.
4. Die Google Auth Platform konfigurieren.
5. Eine OAuth-Client-ID für die passende Anwendung erstellen.
6. Client-ID und Client-Secret entsprechend der OpenPets-Konfiguration hinterlegen.

**Wichtig:** OAuth-Zugangsdaten und Client-Secrets dürfen niemals öffentlich in GitHub hochgeladen werden.

## 📦 Plugin-Informationen

| Eigenschaft | Wert |
|---|---|
| Name | James Gmail Reader |
| Version | 0.3.30 |
| Plattform | OpenPets |
| Plugin-ID | `dizzy-capybara-1966.james-gmail-reader` |
| Manifest | `openpets.plugin.json` |
| Hauptdatei | `index.js` |
| Sprachen | Deutsch / Englisch |
| Authentifizierung | Google OAuth 2.0 |

## 📁 Projektstruktur

```text
james-gmail-reader/
│
├── openpets.plugin.json
├── index.js
├── locales/
│   ├── de.json
│   └── en.json
└── assets/
```

## ❤️ Credits

Entwickelt für OpenPets mit besonderem Augenmerk auf Datenschutz, einfache Bedienung und eine möglichst unaufdringliche E-Mail-Benachrichtigung.

**James – Dein persönlicher Desktop-Begleiter.**

Version 0.3.30
