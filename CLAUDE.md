# Portfoliosivuston päivitysohje

Reetta Purhosen portfoliosivusto, https://reettapurhonen.art

## Roolit
- **Sisällön päivittäjä:** Reetta, Clauden avustamana
- **Hyväksyjä ja mergeäjä:** repositorion omistaja (puoliso, `saulipurhonen`)

## Päivityksen kulku
1. Reetta kertoo, mitä haluaa muuttaa, ja liittää tarvittavat kuvat.
2. Claude hakee tuoreen `main`-haaran ja tekee muutoksen uuteen haaraan.
3. Claude näyttää Reetalle muutoksen ennen PR:ää.
4. Claude avaa PR:n, kuvaa muutoksen suomeksi ja selkokielellä ja pyytää
   aina käyttäjää `saulipurhonen` katselmoijaksi.
5. Omistaja tarkistaa, hyväksyy ja mergeää.

**Claude ei koskaan pushaa `main`-haaraan eikä mergeä.** Merge julkaisee
muutoksen heti oikeille sivuille.

## Claudelle
- Keskustele suomeksi ja vältä teknistä jargonia.
- Yksi PR per asiakokonaisuus.
- Älä keksi teostietoja (nimi, mitat, vuosi, materiaalit). Kysy puuttuvat.
- Älä muuta ulkoasua, koodia tai riippuvuuksia pyytämättä.
- Repositorio on julkinen: älä lisää mitään, mikä ei saa näkyä kaikille.
- Päivitä tätä tiedostoa samassa PR:ssä, kun toimintatapa tai rakenne muuttuu.

## Missä sisältö on
Sivusto on kansiossa `v3/` (Astro, TinaCMS, Tailwind). Tekstit ovat
kansiossa `v3/content/fi/`.

| Sivu | Tiedosto |
|---|---|
| Etusivu | `home/index.md` |
| Keramiikka | `works/ceramic.md` |
| Installaatio | `works/installation.md` |
| Asiakastyö | `works/customer.md` |
| Veistos (tyhjä, ei valikossa) | `works/sculpture.md` |
| CV | `cv/index.md` |
| Taiteilijan lausunto | `statement/index.md` |
| Ota yhteyttä | `contact/index.md` |

- Valikon nimet: `v3/src/lib/i18n.ts`.
- Etusivun mobiilinäkymän lainaus on koodissa: `v3/src/pages/index.astro`.
- CV:ssä on erikseen osio "Tulevat näyttelyt". Kun näyttely on ollut,
  siirrä se oikeaan näyttelyosioon.

## Uuden teoksen kuvat
Kuvat eivät pienene automaattisesti. Jokaisesta kuvasta tehdään:

| Tiedosto kansiossa `v3/public/images/` | Leveys |
|---|---|
| `nimi.jpg` (suurennos) | pisin sivu enintään noin 1600 px |
| `thumbnails/nimi.jpg` ja `thumbnails/nimi.webp` | 250 px |
| `thumbnails/nimi_500.jpg` ja `thumbnails/nimi_500.webp` | 500 px |

- Tiedostonimet pienillä kirjaimilla, ilman välilyöntejä ja ääkkösiä.
- Pienoiskuvan on oltava `.jpg` tai `.jpeg`, jotta webp-versio löytyy.
- Korjaa kuvan suunta EXIF-tiedon mukaan ja poista EXIF (mm. sijainti).

Teos lisätään oikean sivun `works`-listaan:

```yaml
  - title: Teoksen nimi
    description: Lyhyt kuvaus (valinnainen)
    dimensions: 10 x 20 x 30cm
    year: "2026"
    materials: Keramiikka
    images:
      - image: /images/nimi.jpg
        thumbnail: /images/thumbnails/nimi.jpg
        alt: Kuvaus kuvan sisällöstä
```

## Tarkistus ennen PR:ää
Kansiossa `v3/`:

```bash
npm ci
npx astro build
npm run test
```

GitHubin CI ajaa PR:ssä lisäksi `npx tinacms build` -vaiheen, joka vaatii
salaisuudet. Jos se epäonnistuu, kerro asiasta omistajalle.

## Huomioitavaa
- Julkaisu: `.github/workflows/deploy.yml` (GitHub Pages) ajetaan, kun
  `main` muuttuu.
- Juuren `.kiro/steering/` sisältää lisää taustaa rakenteesta ja tyylistä.
  Osin se on vanhentunutta (mainitsee kansiot, joita ei enää ole).
