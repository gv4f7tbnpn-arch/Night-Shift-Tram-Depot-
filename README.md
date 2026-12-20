# Night Shift: Tram Depot – Capacitor iOS App

Stand: 19. Dezember 2026 (Capacitor-Vorbereitung kostenlos fertig, kein Apple-Konto, keine Ausgabe, nichts veröffentlicht)

## Was fertig ist
- `www/index.html` – aktuelles Spiel aus dem Prototyp übernommen, offline-fähig:
  Google Fonts entfernt, System-Schriften statt externer Fonts, keine externen
  Abhängigkeiten mehr, `viewport-fit=cover` + Safe-Area-Abstände vorhanden,
  Speicherstand lokal per localStorage, Währung Depotgeld, kein Stadtbezug.
  Käufe im Spiel sind weiterhin **simuliert** (Testkäufe), bis StoreKit 2 eingebaut ist.
- `store-assets/app-icon-1024.png` – App-Icon 1024×1024 PNG ohne Transparenz
  (rote Straßenbahn im Depot, Mond, kein Text, keine Marken).
- `store-assets/screenshots/` – 5 Screenshot-**Platzhalter** 1290×2796 mit
  Überschriften; vor Einreichung durch echte Screenshots aus TestFlight ersetzen.
- `docs/privacy.html` + `docs/support.html` – fertig bis auf die Support-E-Mail
  (Platzhalter `[Neue Support-E-Mail später erstellen und hier eintragen]`);
  müssen vor Einreichung unter öffentlichen URLs erreichbar sein.
- `docs/storekit-produkte.md`, `docs/store-texte-final.md`,
  `docs/app-store-checkliste.md` – Katalog, Store-Texte, Checkliste.

## Ordner
- `www/` – Spielcode für die App (Capacitor webDir)
- `docs/` – Checklisten, StoreKit-Katalog, Datenschutz/Support
- `store-assets/` – Icon + Screenshot-Platzhalter
- `ios-notes/` – Xcode-/Build-Notizen

## App-Daten Entwurf
- App-Name: Night Shift: Tram Depot
- Untertitel: Depot Simulator
- Bundle ID Entwurf: at.constantin.nightshifttramdepot
- Kategorie: Spiele / Simulation
- Sprache Start: Deutsch, später Englisch

## Auf dem Mac bauen (braucht Mac + Xcode)
Diese Linux-VM kann kein iOS/Xcode bauen. Auf einem Mac mit Xcode und Node.js:

```bash
cd tram-depot-ios-app
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```

Danach in Xcode: Signing-Team wählen (Apple Developer Konto nötig),
Icon aus `store-assets/app-icon-1024.png` ins Asset Catalog ziehen,
auf eigenem iPhone testen (Ton, Touch, Speicherstand, Offline, Safe Areas).
Bei jeder Änderung am Spiel: `www/index.html` aktualisieren, dann `npx cap sync ios`.

## Noch offen / Blocker
1. Mac mit Xcode für iOS-Build (hier nicht möglich).
2. Apple Developer Program: 99 US-Dollar/Jahr, privates Apple-Konto als
   Einzelperson – erst nach Constantins ausdrücklicher Freigabe.
3. Neue Support-E-Mail erstellen und in privacy/support eintragen.
4. Datenschutz- und Support-Seite öffentlich hosten (URLs für App Store Connect).
5. WKO/Gewerbe/Steuern klären, bevor Geld verdient wird.
6. StoreKit 2 einbauen (Produkte in App Store Connect anlegen,
   „Käufe wiederherstellen“, Sandbox-Tests) – bis dahin bleiben Käufe simuliert.
7. Echte Screenshots aus TestFlight statt Platzhalter.
8. TestFlight-Test, dann Apple Review (Freigabe nicht garantiert).
