# KI Money Machine

Installierbare Web-App (PWA) für Android, iPhone und PC.

## Enthalten
- Produktideen und Produktwerkstatt
- Arbeitspläne, Aufgaben und Kontakte
- Marketingentwürfe und Finanznotizen
- Lokale Datenspeicherung im Browser
- JSON-Sicherung und Wiederherstellung
- PWA-Manifest und Offline-Service-Worker

## Lokal starten
Einfach `index.html` über einen lokalen Webserver öffnen. Für Installation und Offline-Modus muss die App über HTTPS oder localhost bereitgestellt werden.

## Veröffentlichung über GitHub Pages
1. Im Repository unter **Settings → Pages** bei **Build and deployment** die Quelle **GitHub Actions** wählen.
2. Den Workflow unter `.github/workflows/deploy.yml` ausführen lassen (automatisch bei Push oder über Actions → Deploy KI Money Machine to GitHub Pages).
3. Nach erfolgreicher Bereitstellung die von GitHub angezeigte Pages-Adresse öffnen.

## Wichtige Hinweise
- Die App ist derzeit eine lokale Business-Workbench, kein autonomer Geldverdiener.
- Es gibt keine automatische KI-Generierung, Zahlungsabwicklung, Shop-Anbindung oder garantierten Einnahmen.
- Daten bleiben im jeweiligen Browserprofil; es gibt keine geräteübergreifende Synchronisation.
- Die Datenschutzhinweise in `privacy.html` sind eine Vorlage. Vor öffentlicher Nutzung müssen Betreiberkontakt und rechtliche Angaben ergänzt und geprüft werden.
- Die Schriftarten werden derzeit extern über Google Fonts geladen.
