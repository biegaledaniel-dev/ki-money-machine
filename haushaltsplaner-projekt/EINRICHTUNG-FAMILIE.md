# Familien-Cloud einrichten

Der Haushaltsplaner läuft weiter auf GitHub Pages. Für gemeinsame Daten braucht jede Familie ein eigenes kostenloses Supabase-Projekt.

## 1. Supabase einrichten
1. Auf https://supabase.com/ ein kostenloses Projekt erstellen.
2. In Project Settings → API die Project URL und den öffentlichen anon/publishable Key kopieren.
3. Beide Werte in der App unter Familie & Cloud eintragen. Niemals den service_role/secret Key verwenden.

## 2. Datenbank einrichten
1. Im Supabase-Projekt den SQL Editor öffnen.
2. Die Datei supabase-family.sql vollständig öffnen und kopieren.
3. SQL im Editor ausführen.

## 3. Familie starten
1. In der App Cloud verbinden, Konto mit E-Mail und eigenem Passwort erstellen und anmelden.
2. Familiennamen eintragen und Familie erstellen. Einladungscode sicher an die Familienmitglieder weitergeben.
3. Jedes Mitglied öffnet dieselbe App, trägt dieselbe Projekt-URL und den öffentlichen Key ein, erstellt ein eigenes Konto, meldet sich an und tritt mit dem Einladungscode bei.

## 4. Redirect-Adresse
In Supabase unter Authentication → URL Configuration als Site URL und Redirect URL eintragen:
https://biegaledaniel-dev.github.io/ki-money-machine/haushaltsplaner-projekt/

Budget, Rechnungen, Einkaufsliste, Aufgaben und Sparziele werden dann gemeinsam synchronisiert. Die zuletzt gespeicherte Änderung gewinnt bei zeitgleichen Bearbeitungen. Ohne eingerichtetes Supabase-Projekt bleibt die App lokal.
