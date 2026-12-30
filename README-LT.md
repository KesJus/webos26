# FILMAI – LG webOS TV 26 (2026)

## Kas paruošta

Tai **supakuota webOS aplikacija (IPK)**, kuri televizoriuje paleidžia nuotolinį puslapį
`https://176.97.124.215` per viso ekrano `iframe`.

- Programėlės ID paliktas tas pats: `lt.film.webapp` – atnaujinant bus atpažįstama ta pati aplikacija.
- Versija pakelta į `1.1.0`.
- Pavadinimas: `Filmai`.
- Palikta 1920×1080 raiška ir originali piktograma.
- `index.html` sutvarkytas pilnam ekrano plotui ir webOS TV naršyklei.

**Svarbu:** ši aplikacija yra vietinis paleidiklis, o ne visas filmų katalogas. Pats turinys lieka serveryje. Serveris turi būti pasiekiamas iš TV, turėti TV priimtiną HTTPS sertifikatą ir leisti įterpti puslapį į `iframe` (neturi blokuoti jo per `X-Frame-Options` arba CSP `frame-ancestors`).

## Trumpai: perkėlimas iš Mac į LG TV

### 1. Išarchyvuok projektą

Išarchyvuok `webos-app-2026.zip`, atidaryk Terminal ir pereik į aplanką, kuriame yra `appinfo.json`:

```bash
cd ~/Downloads/webos-app-2026
```

Jei išarchyvavai kitur, pakeisk kelią.

### 2. Įdiek LG webOS CLI (Mac)

Reikalingi Node.js ir npm. LG dokumentacijoje nurodyta macOS 10.13+; rekomenduojamos Node.js versijos 14.15.1–16.20.2.

```bash
node -v
npm -v
npm install -g @webos-tools/cli
ares -V
```

Naudok naują `@webos-tools/cli`, ne senąjį `webOS TV CLI` / `@webosose/ares-cli` (jis nebepalaikomas). Jei diegimas Mac su Apple Silicon arba tavo Node versija nepavyksta, išsaugok klaidos tekstą – nereikia aklai keisti Node versijos.

### 3. Paruošk LG televizorių

1. TV ir Mac prijunk prie to paties LAN/Wi‑Fi tinklo.
2. LG TV įdiek programėlę **Developer Mode** iš LG Apps.
3. Prisijunk su LG Developer paskyra.
4. Įjunk **Dev Mode Status** (TV persikraus).
5. Vėl atidaryk Developer Mode ir įjunk **Key Server**.
6. Užsirašyk TV IP adresą ir ekrane rodomą 6 simbolių Passphrase.

Developer Mode yra laikinas. Pasibaigus sesijai, per šį režimą įdiegtos programėlės pašalinamos. Prieš sesijai pasibaigiant spausk **EXTEND**.

### 4. Užregistruok TV Mac kompiuteryje

Terminale:

```bash
ares-setup-device
```

Pasirink `add` ir įvesk:

- Device Name: `LG`
- Device IP address: TV IP adresas
- Device Port: `9922`
- ssh user: `prisoner`
- password: palik tuščią
- description: `LG webOS TV`
- Set default: pasirinktinai

Tada pasiimk TV raktą:

```bash
ares-novacom --device LG --getkey
```

Įvesk TV ekrane rodomą Passphrase (skiriamos didžiosios ir mažosios raidės).

Patikrink ryšį:

```bash
ares-device --system-info --device LG
```

### 5. Supakuok, įdiek ir paleisk

Būdamas tame pačiame aplanke, kuriame yra `appinfo.json`, vykdyk:

```bash
ares-package .
```

Bus sukurtas `.ipk` paketas. Įdiek jį į TV (failo pavadinimą naudok tokį, kokį realiai sukūrė `ares-package`):

```bash
ares-install --device LG ./lt.film.webapp_1.1.0_all.ipk
```

Paleisk:

```bash
ares-launch --device LG lt.film.webapp
```

Programėlė turėtų atsirasti TV programėlių sąraše kaip **Filmai**.

### 6. Kai atnaujinsi aplikaciją

Pakeitęs `index.html` ar kitus vietinius failus, iš naujo vykdyk:

```bash
ares-package .
ares-install --device LG ./lt.film.webapp_1.1.0_all.ipk
ares-launch --device LG lt.film.webapp
```

Jei paketo failo pavadinimas pasikeitė, komandoje nurodyk naują pavadinimą.

## Jei programėlė atsidaro juodu ekranu

1. Mac ir TV naršyklėje patikrink, ar atsidaro `https://176.97.124.215`.
2. Patikrink, ar HTTPS sertifikatas galioja ir atitinka naudojamą IP adresą arba domeną.
3. Patikrink, ar serveris leidžia rodyti puslapį `iframe` viduje (`X-Frame-Options` / CSP `frame-ancestors`).
4. Patikrink, ar TV turi prieigą prie serverio per tinklą.

## Oficialūs LG šaltiniai

- SDK ir webOS 26 / Simulator 11.x: https://webostv.developer.lge.com/develop/tools/sdk-introduction
- CLI diegimas Mac: https://webostv.developer.lge.com/develop/tools/cli-installation
- TV prijungimas per Developer Mode: https://webostv.developer.lge.com/develop/getting-started/developer-mode-app
- CLI pakavimas, diegimas ir paleidimas: https://webostv.developer.lge.com/develop/tools/cli-dev-guide
