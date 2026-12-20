# App Store Checkliste

## Vor Apple-Konto
- [x] Spielprototyp QA-geprüft
- [x] Capacitor-Struktur vorbereitet
- [x] StoreKit-Produktkatalog entworfen
- [x] Spielcode in www/index.html übernommen (offline, keine externen Fonts/Abhängigkeiten, JS-Syntax geprüft)
- [x] Dauerhafter Speicherstand im Spiel (localStorage, lokal auf dem Gerät)
- [x] App-Icon exportiert: store-assets/app-icon-1024.png (1024×1024, ohne Transparenz)
- [ ] Screenshots final exportieren (Platzhalter 1290×2796 vorhanden, echte aus TestFlight nötig)
- [x] Datenschutz- und Support-Seite vorbereiten
- [ ] Neue Support-E-Mail später erstellen, private Gmail nicht öffentlich verwenden
- [ ] WKO/Gewerbe/Steuern klären

## Apple-Konto, erst nach Freigabe
- [ ] Apple Developer Program: 99 US-Dollar/Jahr
- [x] Entscheidung: privates Apple-Konto als Einzelperson nutzen, Support-E-Mail getrennt erstellen
- [ ] App Store Connect App anlegen
- [ ] Bundle ID registrieren
- [ ] Steuer- und Bankdaten hinterlegen
- [ ] StoreKit-Produkte anlegen

## Build und Test
- [ ] Capacitor iOS-Projekt erzeugen (auf Mac: npm install, npx cap add ios, npx cap sync ios, npx cap open ios; Linux-VM kann kein Xcode)
- [ ] Xcode Signing einrichten
- [ ] StoreKit 2 einbauen
- [ ] Restore Purchases testen
- [ ] Sandbox-Käufe testen
- [ ] TestFlight-Build hochladen
- [ ] Auf iPhone testen: Ton, Touch, Speicherstand, Offline

## Einreichung
- [ ] Beschreibung, Keywords, Kategorie
- [ ] Altersfreigabe
- [ ] Datenschutz-Angaben
- [ ] Support-URL und Datenschutz-URL
- [ ] Review-Notizen für Apple
- [ ] Einreichen und auf Apple Review warten
