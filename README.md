# Suomen kylät 1540–1940 – kylähaku sukututkijoille

**Versio 1.1** (1.12.2026)

Selaimessa toimiva hakuohjelma Kansallisarkiston paikkatietoaineistoon *Suomen kylät 1540–1940*. Aineistossa on Suomen vanhat maakirjakylät voudintileistä 1900-luvulle, yhteensä 14 172 kylää. Ohjelmalla voi etsiä kyliä eri tavoin, katsoa kylän pitäjähistorian, avata kylän linkit muihin palveluihin ja kopioida kylän koordinaatit eri sovellusten käyttämissä muodoissa.

Ohjelma on yksi HTML-tiedosto, jonka sisällä ovat aineisto ja karttakirjasto. Asennuksia tai palvelinta ei tarvita.

## Käyttö

1. Lataa tiedosto `suomen_kylat_haku.html` (tai koko kansio).
2. Avaa se tuplaklikkaamalla. Ohjelma aukeaa selaimessa (Chrome, Edge tai Firefox).

Ohjelma on kansiossa myös nimellä `index.html`. Kun kansio julkaistaan GitHub Pagesissa tai muulla verkkopalvelimella, ohjelma aukeaa suoraan kansion osoitteesta. Tiedostot `index.html` ja `suomen_kylat_haku.html` ovat sisällöltään samat.

Haku toimii ilman verkkoyhteyttä. Taustakartat ja ulkoiset linkit tarvitsevat verkon. Tarkempi käyttöohje on tiedostossa `docs/Suomen_kylat_haku_kayttoohje.pdf` ja ohjelman Ohje-sivulla.

## Ominaisuudet

**Haku**
- Pikahaku kylän nykyisellä nimellä, vanhalla kirjoitusasulla ja muilla nimimuodoilla. Samaan kenttään voi kirjoittaa myös pitäjän, rekisteritunnuksen tai koordinaatit.
- Nimihaun tavat: sisältää, alkaa, täsmälleen, jokerimerkit (`*`, `?`) ja sumea haku. Sumea haku sallii vanhoille lähteille tyypilliset kirjoitusvaihtelut (w/v, c/k, th/t, kaksoiskirjaimet, -inen/-is, -lax/-la).
- Pitäjä tai kunta valittuna ajankohtana (1550–2023). Haku löytää myös kappelit ja pitäjänosat.
- Aikahaku (kylä olemassa vuonna tai aikavälillä) ja tila (edelleen kylä, lakannut, luovutettu alue 1944).
- Rekisteritunnus, rekisterikunta ja -kylä, *Suomen asutus 1560-luvulla* -viite ja aineiston tunniste.
- Kylät valitun pisteen ympäriltä (1–300 km) tai kartan näkyvältä alueelta.
- Lähimmät kylät liitetyistä koordinaateista.
- Lisäsuodattimet, esimerkiksi kylät, joilla on Karjalan kartat -linkki (versio 1.1).
- Kaikki ehdot voi yhdistää. Haku tallentuu osoiteriville, joten sen voi tallentaa kirjanmerkiksi.

**Kylän tietokortti**
- Nimimuodot ja pitäjä tai kunta eri aikoina aikajanana (epävarmat merkinnät näkyvät erikseen).
- Varhaisin lähdemaininta, arvioitu lakkaaminen, rekisteritunnus ja muut tunnisteet.
- Linkit uuteen välilehteen: MML:n Nimistö ja Karttapaikka, Wikidata, YSO-paikat, Bebyggelsenamn, Heraldica, Diplomatarium Fennicum, OpenStreetMap, Google Maps, Paikkatietoikkuna ja (versiosta 1.1 alkaen) [Vanhat kartat](https://vanhatkartat.fi/). Vanhat kartat -linkki avaa vanhat painetut kartat niin, että kylä on kartan keskellä.
- **Karjalan kartat** (uusi versiossa 1.1): luovutetun Karjalan kylille linkit Maanmittauslaitoksen [Karjalan kartat](https://www.karjalankartat.fi/) -palveluun: pitäjänkartta 1:20 000, topografinen kartta 1:20 000 ja topografinen kartta 1:100 000. Kartta avautuu uuteen ikkunaan kylän kohdalle, ja kylän nimi näkyy kartalla. Luovutetun alueen tuntumassa oleville nykyisen Suomen kylille tarjotaan 1:100 000 -kartta.
- **Pitäjänkartasto:** kylän vanhan peruskarttalehden numero (yleislehtijako) ja suora linkki saman lehden pitäjänkarttaan Kansallisarkiston Astiassa.
- Koordinaatit seitsemässä muodossa kopioitaviksi: ETRS-TM35FIN (N, E ja x, y), WGS84 (desimaaliasteet, asteet ja minuutit, asteet–minuutit–sekunnit), ETRS-GK-kaista ja KKJ:n yhtenäiskoordinaatisto (YKJ). Lisäksi näytetään yleislehtijaon lehtinumero.
- Lähimmät kylät etäisyyksineen.

**Kartta ja tallennus**
- Taustakartat: Esrin maasto-, katu- ja ilmakuvakartta, OpenTopoMap sekä Senaatin kartaston aikainen venäläinen topografikartta (1870–1944).
- Kartalta voi valita pisteen ja hakea sen lähimmät kylät.
- Hakutuloksen tallennus CSV- (Excel; versiosta 1.1 alkaen mukana sarakkeet `vanhatkartat` ja `karjalankartat`), KML- (Google Earth), GPX- (GPS-laitteet) ja GeoJSON-muodossa (QGIS).
- Karttanäkymän tallennus PNG-kuvana selitteineen, mittakaavoineen ja lähdetietoineen.

## Kansion sisältö

| Tiedosto | Sisältö |
|---|---|
| `suomen_kylat_haku.html` | Hakuohjelma. Aineisto ja karttakirjasto ovat tiedoston sisällä. |
| `index.html` | Sama hakuohjelma GitHub Pagesia ja muita verkkopalvelimia varten |
| `suomen_kylat_v1.json` | Koko aineisto JSON-muodossa, mukana WGS84-koordinaatit ja täydet linkit |
| `Suomen_kylat_v1.csv` | Kansallisarkiston alkuperäinen aineisto (Zenodo) |
| `docs/Suomen_kylat_haku_kayttoohje.pdf` | Käyttöohje |
| `tyokalut/build.py` | Rakennusskripti, joka tekee ohjelman CSV-tiedostosta |
| `tyokalut/pohja.html` | Ohjelman pohja (käyttöliittymä ja ohjelmakoodi) |
| `tyokalut/pitajankartasto_astia.tsv` | Pitäjänkartaston karttaluettelo Astia-tunnisteineen |
| `tyokalut/lib/` | Leaflet 1.9.4 -karttakirjasto ja sen lisenssi |

## Ohjelman päivittäminen uuteen aineistoversioon

Kun Kansallisarkisto julkaisee aineistosta uuden version, tallenna uusi CSV ohjelman kansioon ja aja kansiossa:

```
python tyokalut/build.py Suomen_kylat_v2.csv
```

Skripti vaatii vain Pythonin (3.8 tai uudempi) vakiokirjaston. Se tarkistaa aineiston, korjaa tunnetut linkkivirheet ja kirjoittaa uudet tiedostot `suomen_kylat_haku.html`, `index.html` ja `suomen_kylat_v1.json` CSV:n viereen. Ohjelman käyttöliittymää muutetaan tiedostossa `tyokalut/pohja.html`, ja muutokset tulevat ohjelmaan, kun skripti ajetaan uudelleen.

Pitäjänkartaston luettelo on haettu Astiasta 26.11.2026. Jos Kansallisarkisto lisää karttoja, luettelo pitää hakea uudelleen. Tiedostossa on jokaisesta kartasta Astian arkistoyksikön nimeke ja tunniste (`aineistoId`).

## Tekninen toteutus

- Ohjelma on tavallista HTML:ää ja JavaScriptiä. Karttakirjasto on [Leaflet](https://leafletjs.com/).
- Koordinaattimuunnokset on toteutettu omalla koodilla JHS 154 -suosituksen kaavoilla (Krügerin sarjat). Ne on tarkistettu pyproj-kirjastoa vastaan 204 pisteessä, ja ero on alle millimetrin. KKJ-muunnos tehdään seitsemän parametrin Helmert-muunnoksella (EPSG:n "KKJ to EUREF-FIN (2)"), jonka tarkkuus on noin 1–2 m.
- Yleislehtijaon (vanhan KKJ-peruskarttalehtijaon) lehtinumero lasketaan KKJ:n kaistakoordinaateista. Laskenta on tarkistettu Maanmittauslaitoksen Nimistö-kortteja vastaan. KKJ-kaistojen rajoilla (noin 1,5 % kylistä) MML käyttää levennettyjä reunalehtiä. Niillä ohjelma näyttää lähimmän tavallisen lehden ja tarkistaa pitäjänkartat myös reunalehdeltä.
- Vanhat kartat -linkki on muotoa `https://vanhatkartat.fi/#12.59/<leveysaste>/<pituusaste>` (WGS84, viisi desimaalia). Palvelu valitsee itse vuoden ja mittakaavan.
- Karjalan kartat -linkit: ohjelma laskee kylän koordinaatit KKJ:n kaistaan 4 (EPSG:2394), jota palvelu käyttää, ja muodostaa samanlaisen osoitteen kuin palvelun oma *Tee linkki* -toiminto (`?E=…&N=…&scale=…&base=…&text=…`). Muunnos on sama kuin palvelussa; ero on tarkistettu pyproj-kirjastolla. Linkki näytetään luovutetun alueen kylille (tila *luovutettu alue 1944* sekä aiemmin lakanneet kylät, joiden viidestä lähimmästä kylästä vähintään kolme on luovutetulla alueella), jos kylä on palvelun karttarajauksen sisällä (KKJ E 4 420 000–4 660 000, N 6 650 000–7 040 000). Nykyisen Suomen kylille, jotka ovat enintään 15 km päässä luovutetun alueen kylästä, näytetään 1:100 000 -linkki. Asetukset ja palvelun karttatasojen tunnukset ovat `pohja.html`:n `KK`-vakiossa.
- Sumea nimihaku normalisoi kirjoitusasun ja vertaa nimiä Levenshteinin etäisyydellä.

## Tunnetut rajoitukset

- Kansallisarkiston mukaan aineiston versio 1 on keskeneräinen. Pitäjätietoja ei ole kaikilta osin tarkistettu.
- 768 kylältä puuttuvat koordinaatit. Ne löytyvät haulla, mutta eivät näy kartalla.
- OpenStreetMapin ja CARTOn karttapalvelimet estävät karttakuvat, kun sivu avataan tiedostosta. Siksi taustakarttoina käytetään Esrin karttoja ja OpenTopoMapia.
- Senaatin kartastosta ei ole avointa väritettyä karttapalvelua. Ohjelmassa on Maanmittauslaitoksen georeferoima mustavalkoinen versio (CSC:n Paituli-palvelu). Se kattaa Lounais-Suomen, Uudenmaan, Kymenlaakson, Hämeen ja Satakunnan, ja se näkyy vasta lähennettäessä noin mittakaavasta 1:140 000 alkaen.
- Karjalan kartat -palvelu ei näytä läntisintä Kannasta (esim. Säkkijärvi, Koivisto), Suomenlahden saaria, Sallaa eikä Petsamoa; näiden 105 kylän tietokortissa kerrotaan, ettei linkkiä ole. Kaikilta alueilta ei myöskään ole kaikkia karttoja. Linkit käyttävät palvelun karttatasojen tunnuksia; jos Maanmittauslaitos muuttaa palvelua, kartta aukeaa silti kylän kohdalle, mutta ilman nimeä ja oletuskartalla.
- Käyttöohjeen PDF (`docs/`) on kirjoitettu versiolle 1.0. Karjalan kartat -linkit on kuvattu ohjelman Ohje-sivulla.
- Selaimet avaavat yleensä vain yhden uuden välilehden napsautusta kohden. Tietokortin *Avaa kaikki* -painike avaa siksi linkit tarvittaessa yksi kerrallaan.

## Lähteet ja lisenssit

- **Kyläaineisto:** Kansallisarkisto, *Suomen kylät 1540–1940*, versio 1 (20.12.2023). CC BY 4.0. Aineisto: https://zenodo.org/records/10408884 (DOI 10.5281/zenodo.10408884). Aineistoon on tehty yksi korjaus: Wikidata-linkistä (Hummelkila, Siuntio) puuttui Q-kirjain.
- **Paikannimet:** Maanmittauslaitoksen nimistöaineisto 2023_01, CC BY 4.0 (osana kyläaineistoa).
- **Pitäjänkartaston luettelo:** Kansallisarkiston Astia-palvelu, sarja *Ia.\* Pitäjänkartasto (1749–1917)*.
- **Senaatin kartaston aikaiset kartat:** venäläiset topografiset kartat 1:21 000 ja 1:42 000 © Maanmittauslaitos, jakelu CSC Paituli (CC BY 4.0).
- **Muut taustakartat:** Esri (maasto-, katu- ja ilmakuvakartta), OpenTopoMap (CC BY-SA), © OpenStreetMapin tekijät (ODbL).
- **Vanhat kartat:** https://vanhatkartat.fi/ (Lokimaps). Ohjelma muodostaa vain linkin palveluun; palvelun karttoja ei ole ohjelmassa. Linkitykseen on saatu palvelun ylläpitäjän lupa.
- **Karjalan kartat:** Maanmittauslaitos, https://www.karjalankartat.fi/. Ohjelma muodostaa vain linkin palveluun; palvelun karttoja ei ole ohjelmassa. Palvelun käyttöehtojen mukaan se on tarkoitettu henkilökohtaiseen käyttöön, kaupallinen käyttö ja aineiston ohjelmallinen kopiointi on kielletty.
- **Karttakirjasto:** Leaflet 1.9.4, BSD 2-Clause -lisenssi (`tyokalut/lib/LEAFLET_LICENSE.txt`).

Kun käytät aineistoa tai ohjelmalla tehtyjä karttakuvia, mainitse lähteet. Ohjelman tallentamissa karttakuvissa lähdetiedot ovat mukana valmiina.

## Muutokset

- **1.1 (1.12.2026):** tietokorttiin linkit Vanhat kartat -palveluun kaikille kylille, joilla on koordinaatit, ja Maanmittauslaitoksen Karjalan kartat -palveluun luovutetun Karjalan kylille; lisäsuodatin *Karjalan kartat -linkki*; CSV-tallennukseen sarakkeet `vanhatkartat` ja `karjalankartat`; ohjelma myös nimellä `index.html` GitHub Pagesia varten. Aineisto on sama kuin versiossa 1.0.
- **1.0 (26.11.2026):** ensimmäinen versio.

## Tekijä

Jari Aro  
jari.t.aro (at) gmail.com
