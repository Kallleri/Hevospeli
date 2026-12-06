# Hevospeli

Ensimmäisen persoonan ratsastuspeli puhelimelle (Three.js / WebGL). Kaksi kenttää:

- **Maasto**: metsäpolku, kivet ja puut (törmäys pysäyttää hevosen, uralta poistuminen hidastaa) sekä esteitä.
- **Maneesi**: oikea esterata virhepisteineen, kieltoineen ja hylkäyksineen. Peruuttaminen onnistuu. Radan voi myös rakentaa itse ylhäältä katsottavassa karttanäkymässä (esteet 30° välein, ylityssuunta nuolella) ja tallentaa.
- **Kisasarja**: kahdeksan luokkaa (maneesi ja maasto, helposta mestaruusfinaaliin). Seuraava luokka avautuu, kun sijoitut edellisessä 1–4 kahdeksasta. Kilpailijat ovat samat joka kerta.
- **Säät ja valmiit radat**: maastoradat selkeässä, pilvisessä, sumuisessa, sateisessa ja iltavalossa. Maneesissa neljä valmista vaikeustasoa (70–115 cm) sekä klassinen rata.
- **Hevoset**: jokaisella on luonne (säikky, itsepäinen, laiska, innokas, leikkisä), taso, XP ja luottamus. Hevonen kehittyy ratsastamalla, ja luottamus vähentää luonteen haitallisia tapahtumia.
- **Ennätykset**: jokaisen radan top 5 tallentuu laitteelle (aika, virheet, hevosen nimi). Lista voidaan tyhjentää.

Ohjaus: vasen peukalo ohjaa ja säätää vauhtia, oikea nappi hyppää. Tietokoneella nuolet/WASD ja välilyönti.

Peli on yksi staattinen verkkosivu (ei palvelinosaa, ei rakennusvaihetta). Kolmannen osapuolen kirjasto `vendor/three.min.js` (Three.js r152.2, MIT) on mukana, jotta peli toimii ilman verkkoa.

## Julkaisu GitHub Pagesiin (testaajan linkki)

1. Luo GitHubissa uusi repo (esim. `hevospeli`) ja lataa kaikki tämän kansion tiedostot sen juureen (myös piilotiedosto `.nojekyll`).
   ```bash
   git init
   git add .
   git commit -m "Hevospeli"
   git branch -M main
   git remote add origin https://github.com/KÄYTTÄJÄ/hevospeli.git
   git push -u origin main
   ```
2. Repossa: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
3. Hetken päästä peli on osoitteessa `https://KÄYTTÄJÄ.github.io/hevospeli/`. Jaa tämä linkki testaajalle.

Pagesin sivusto on julkinen, vaikka repo olisi yksityinen, jos tilisi plan sallii sen. Tarkista asetus ennen jakamista.

## Asennus puhelimeen (ei kauppaa)

Avaa linkki puhelimen selaimessa ja lisää peli aloitusnäytölle. Ensimmäisen latauksen jälkeen peli toimii ilman verkkoa.

**Android (Chrome):** avaa linkki → valikko ⋮ → **Asenna sovellus** (tai **Lisää aloitusnäytölle**).

**iPhone / iPad (Safari):** avaa linkki **Safarilla** → jaa-painike → **Lisää Koti-valikkoon** → **Lisää**. (Muilla iOS-selaimilla asennus ei välttämättä onnistu.)

Peli käynnistyy sen jälkeen omalla kuvakkeellaan koko näytön tilassa. Äänet alkavat ensimmäisestä kosketuksesta.

## Paikallinen testaus tietokoneella

Palvelutyöntekijä (offline-tuki) ja asennus vaativat `https`- tai `localhost`-osoitteen, joten `index.html`:n avaaminen tiedostona toimii pelaamiseen mutta ei asennukseen.

```bash
python3 -m http.server 8080
# avaa http://localhost:8080
```

Saman Wi-Fin puhelimella: `http://TIETOKONEEN_IP:8080` (pelaamiseen kyllä, asennukseen ei, koska ei ole https).

## Päivitys

Muuta tiedostoja, **kasvata `VERSION` tiedostossa `sw.js`** (esim. `hevospeli-v6`) ja pushaa. Testaajan puhelin hakee uuden version seuraavalla käynnistyskerralla (joskus vasta toisella).

## Tiedostot

| Tiedosto | Tarkoitus |
|---|---|
| `index.html` | koko peli |
| `manifest.webmanifest` | asennettavan sovelluksen tiedot |
| `sw.js` | offline-välimuisti |
| `vendor/three.min.js` | Three.js r152.2 (MIT, lisenssi `vendor/LICENSE-three.txt`) |
| `icons/` | sovelluskuvakkeet |

Fontit (Barlow Semi Condensed, Fraunces) haetaan Google Fontsista, kun verkko on käytössä. Ilman niitä käytetään järjestelmän fontteja.
