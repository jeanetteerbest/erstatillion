# Legg ut nettappen gratis

Alt som skal på nett ligger i mappen **`nettapp`** (6 filer):
`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
Last opp alle seks, og ikke noe annet.

## Alternativ A: GitHub Pages (anbefalt, gratis for alltid)

1. Lag en gratis konto på https://github.com.
2. Trykk **+** øverst til høyre → **New repository**.
   - Navn: `erstatningsrett`
   - Velg **Public** (Pages er gratis for offentlige repoer)
   - Trykk **Create repository**.
3. Trykk lenken **uploading an existing file**.
4. Dra de seks filene fra `nettapp`-mappen inn i nettleseren → **Commit changes**.
5. Gå til **Settings** → **Pages**.
   - Under *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, mappe = **/ (root)** → **Save**.
6. Vent et par minutter. Adressen blir:
   `https://DITTBRUKERNAVN.github.io/erstatningsrett/`

## Alternativ B: Netlify Drop (raskest)

1. Gå til https://app.netlify.com/drop.
2. Dra hele `nettapp`-mappen inn i feltet.
3. Du får en adresse med en gang. Lag en gratis konto og «claim» siden, ellers forsvinner den etter kort tid.
4. Under **Site configuration** kan du gi den et finere navn, f.eks. `erstatningsrett.netlify.app`.

## Slik installerer medstudentene appen

- **iPhone:** åpne adressen i **Safari** → **Del**-knappen → **Legg til på Hjem-skjerm**.
- **Android:** åpne i **Chrome** → menyen (⋮) → **Installer app** / **Legg til på startskjermen**.
- **PC/Mac:** fungerer rett i nettleseren. Chrome og Edge tilbyr også «Installer».

Appen får §-ikonet, åpnes i fullskjerm og virker uten nett etter første besøk.
Rekord og pågående runde lagres bare på hver enkelt sin telefon.

## Oppdatere spørsmålene

1. Rediger `nettapp/index.html` (spørsmålene står i listen `Q` øverst i skriptet), eller be Claude gjøre det.
2. Last opp den nye `index.html` på samme sted (GitHub: åpne filen → blyant/«Add file» → Upload; Netlify: dra mappen inn på nytt under **Deploys**).
3. Alle får den nye versjonen neste gang de åpner appen med nett.
