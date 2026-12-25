# Microsoft-login instellen (eenmalig)

De site heeft een knop "Sign in with Microsoft". Die werkt pas als je één keer een gratis
app-registratie maakt bij Microsoft en het App-ID (Client ID) in de site zet. Doe dit samen
met een volwassene, want het hoort bij een Microsoft-account.

## Stap 1 - App registreren (gratis)
1. Ga naar https://entra.microsoft.com (of https://portal.azure.com) en log in met een Microsoft-account.
2. Zoek "App registrations" en klik "New registration".
3. Naam: `SeCase Mods`.
4. Supported account types: kies **"Accounts in any organizational directory and personal Microsoft accounts"** (zodat gewone Microsoft/Minecraft-accounts werken).
5. Platform / Redirect URI: kies **Single-page application (SPA)** en vul in:
   `https://trackpixel.github.io/secase-mods/`
6. Klik Register.

## Stap 2 - Client ID kopiëren
- Na het registreren zie je een **Application (client) ID** (een lange code). Kopieer die.

## Stap 3 - In de site plakken
- Open `index.html`, zoek bovenaan het script:
  ```js
  const MS_CLIENT_ID = "";
  ```
- Zet je code ertussen, bv.:
  ```js
  const MS_CLIENT_ID = "12345678-aaaa-bbbb-cccc-1234567890ab";
  ```
- Zet `index.html` terug in de GitHub-repo (of vraag Claude om het live te zetten).

Klaar. Nu kan iedereen op de knop "Sign in with Microsoft" klikken en inloggen met zijn eigen
Microsoft-account (hetzelfde als bij Minecraft). De site toont dan jouw naam en jouw eigen profiel.

## Let op
- Dit bewijst dat het jouw Microsoft-account is, niet automatisch dat je Minecraft bezit. Voor "wie ben je" is de naam genoeg.
- Zolang het Client ID leeg is, blijft de naam + pincode-login gewoon werken.
