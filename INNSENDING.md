# Erstatningsrett – fra prosjekt til App Store

Prosjektet er en ren Swift-app (SwiftUI + WKWebView) som viser quizen fra `Erstatningsrett/index.html`.
Ingen tredjepartsbiblioteker, ingen nettverk, ingen datainnsamling.

## Filer
- `Erstatningsrett.xcodeproj` – åpne denne i Xcode
- `Erstatningsrett/index.html` – selve quizen (rediger spørsmål her)
- `Erstatningsrett/ErstatningsrettApp.swift` – app-koden
- `Erstatningsrett/Assets.xcassets/AppIcon.appiconset/icon-1024.png` – app-ikonet
- `personvern.html` – personvernerklæring (fyll inn dato og e-post, legg den ut på nett)

## 1. Før du starter
1. Installer Xcode (Mac App Store).
2. Meld deg inn i Apple Developer Program: https://developer.apple.com/programs/ (ca. 99 USD/år).
3. Logg inn i Xcode: Xcode → Settings → Accounts → +.

## 2. Gjør prosjektet ditt
1. Åpne `Erstatningsrett.xcodeproj`.
2. Velg prosjektet → target «Erstatningsrett» → Signing & Capabilities.
3. Velg ditt Team.
4. Endre Bundle Identifier fra `no.erstatningsrett.quiz` til noe unikt, f.eks. `no.dittnavn.erstatningsrett`.

## 3. Test
- Velg en iPhone-simulator øverst og trykk ▶ (Cmd+R).
- Test også på din egen iPhone: koble den til, velg den og trykk ▶.

## 4. Opprett appen i App Store Connect
https://appstoreconnect.apple.com → Apper → + → Ny app
- Plattform: iOS, navn (må være ledig), språk: norsk bokmål
- Bundle ID: den samme som i Xcode
- SKU: hva som helst, f.eks. `erstatningsrett1`

Fyll ut:
- Beskrivelse, nøkkelord, kategori: Utdanning
- Skjermbilder: 6,9" iPhone (ta dem i simulatoren med Cmd+S, f.eks. på iPhone 17 Pro Max)
- Personvern-URL: der du har lagt ut `personvern.html`
- App-personvern: «Data samles ikke inn»
- Aldersgrense: svar «nei» på alt → 4+
- Pris: gratis (eller velg en pris – da må du også godta avtalen for betalte apper)

## 5. Last opp
1. Velg «Any iOS Device (arm64)» som mål i Xcode.
2. Product → Archive.
3. I Organizer: Distribute App → App Store Connect → Upload.
4. Etter noen minutter dukker bygget opp i App Store Connect (TestFlight-fanen).
5. Velg bygget på app-siden og trykk «Legg til for gjennomgang».

## Ny versjon senere
Øk `MARKETING_VERSION` (f.eks. 1.1) og/eller `CURRENT_PROJECT_VERSION` (build-nummer) under target → General, og gjør Archive på nytt.

## Viktig: retningslinje 4.2
Apple avviser ofte apper som bare er en innpakket nettside med lite innhold («Minimum Functionality»).
Du står sterkere hvis appen har mer innhold og funksjoner: flere spørsmål og temaer, en øvemodus der du
blar gjennom alle svarene, statistikk over tidligere runder, eller påminnelse om dagens runde.
