# Capacitor + Codemagic – Anleitung für Constantin

Ziel: Echte iOS-App ohne Mac. Codemagic baut auf einem Cloud-Mac, signiert die App und lädt sie zu TestFlight hoch. Du brauchst nur dein iPhone und die Konten unten. Nichts davon wurde schon erstellt oder bezahlt.

## Was schon vorbereitet ist

- Spiel (neueste Version) in `www/index.html`
- Capacitor-Konfiguration: App-Name „Night Shift: Tram Depot“, Bundle-ID `at.constantin.nightshifttramdepot`
- `codemagic.yaml` mit zwei Workflows: `ios-capacitor-simulator` (kostenloser Test-Build ohne Apple-Konto, ohne Signierung, ohne Upload) und `ios-capacitor-testflight` (später, mit Apple Developer Program)
- App-Icon und Startbild werden beim Build automatisch in die iOS-App eingesetzt
- Capacitor-Versionen sind fest auf 9.2.0 gepinnt, damit der Build nicht durch ein unerwartetes Update bricht
- App-Icon: `store-assets/app-icon-1024.png`
- Store-Texte, Datenschutz-/Support-Entwürfe, StoreKit-Produktliste in `docs/`

## Schritte

### 1. GitHub-Repo (kostenlos)
1. Auf github.com ein kostenloses Konto erstellen (falls noch keins).
2. Neues privates Repo erstellen, z. B. `night-shift-tram-depot`.
3. ZIP entpacken, den Ordner `tram-depot-ios-app/` öffnen und dessen **Inhalt** ins Repo hochladen, nicht die ZIP und nicht den Ordner selbst. Oben im Repo müssen `codemagic.yaml`, `package.json`, `capacitor.config.json` und `www/` liegen. Keine Passwörter an Muse schicken.

### 2. Codemagic-Konto (kostenlos)
1. Auf codemagic.io mit GitHub anmelden.
2. „Add application“ → das GitHub-Repo auswählen.
3. Codemagic erkennt die `codemagic.yaml` automatisch.
4. Für Einzelpersonen gibt es 500 freie macOS-Build-Minuten pro Monat – für unsere Builds reicht das locker.

### 3. Erster Build ohne Apple-Konto (Simulator)
1. In Codemagic den Workflow `ios-capacitor-simulator` starten.
2. Der Cloud-Mac baut die App ohne Signierung und ohne Upload. Das beweist, dass der Code als echte iOS-App kompiliert.
3. Ergebnis ist `NightShiftTramDepot-simulator.zip` mit einer Simulator-App. Die läuft nur im iOS-Simulator auf einem Mac, **nicht** auf deinem iPhone. Fürs iPhone brauchst du später TestFlight (Schritt 4-8) oder weiter den Home-Bildschirm-Link.
4. Bei Fehlern: Build-Log an Muse schicken, Muse repariert die Konfiguration.

### 4. Apple Developer Program (99 US-Dollar/Jahr) – erst nach Freigabe
- Erst abschließen, wenn WKO/Gewerbe geklärt ist und du ausdrücklich freigibst.
- Mit deinem privaten Apple-Konto als Einzelperson registrieren.
- Danach in App Store Connect die App „Night Shift: Tram Depot“ mit Bundle-ID `at.constantin.nightshifttramdepot` anlegen, Steuer-/Bankdaten hinterlegen.

### 5. App Store Connect API-Key erstellen
1. App Store Connect → Benutzer und Zugriff → Integrationen → App Store Connect API.
2. Neuen Schlüssel mit Rolle „App Manager“ erstellen, `.p8`-Datei herunterladen (nur einmal möglich, sicher aufbewahren).
3. Key ID und Issuer ID notieren.

### 6. Geheimnisse in Codemagic eintragen
In Codemagic: App → Environment variables, Gruppe `appstore`, alle als „Secure“ markieren:
- `APP_STORE_CONNECT_PRIVATE_KEY` – Inhalt der `.p8`-Datei
- `APP_STORE_CONNECT_KEY_IDENTIFIER` – Key ID
- `APP_STORE_CONNECT_ISSUER_ID` – Issuer ID
- `CERTIFICATE_PRIVATE_KEY` – privater Schlüssel für das Signatur-Zertifikat (Codemagic kann ihn beim Einrichten der Code-Signierung erzeugen)

Diese Werte nie in Dateien, Chats oder ins GitHub-Repo schreiben.

### 7. TestFlight-Build
1. In Codemagic den Workflow `ios-capacitor-testflight` starten.
2. Der Cloud-Mac installiert alles, baut die IPA und lädt sie zu TestFlight hoch (ca. 10–25 Minuten).
3. Bei Fehlern: Build-Log an Muse schicken, Muse repariert die Konfiguration.

### 8. TestFlight auf dem iPhone
1. App „TestFlight“ aus dem App Store installieren.
2. In App Store Connect dich selbst als internen Tester eintragen.
3. Einladung per E-Mail annehmen, App in TestFlight installieren und testen.
4. Feedback an Muse, dann nächste Version bauen.

## Offene Punkte vor dem echten Start

- Apple Developer Program (99 US-Dollar/Jahr) – erst nach WKO-Klärung + deiner Freigabe
- Neue Support-E-Mail erstellen und in Datenschutz-/Support-Seite eintragen, beide Seiten öffentlich hosten (URLs für App Store Connect)
- Echte StoreKit-In-App-Käufe einbauen (im Moment simuliert) + Sandbox-/Restore-Tests
- Echte Screenshots aus TestFlight statt Platzhaltern
- Apple Review: Freigabe ist nicht garantiert
