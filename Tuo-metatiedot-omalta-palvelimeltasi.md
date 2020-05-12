Jos organisaatiossasi ylläpidetään paikkatietoaineistojen tai -palvelujen metatietoja omalla palvelimella, metatiedot voidaan tuoda Paikkatietohakemistoon CSW-rajapintapalvelun avulla tai XML-tiedostona.

***

## Hae metatiedot CSW-rajapintapalvelusta

CSW-rajapintapalvelu ([OGC Catalogue Service for Web](https://www.ogc.org/standards/cat)) on hakupalvelu, jonka kautta metatiedot voidaan hakea organisaation omalta palvelimelta Paikkatietohakemistoon.

Kysely hakupalveluun tehdään automaattisesti säännöllisin väliajoin ja organisaation palvelimelle tehdyt päivitykset näkyvät myös Paikkatietohakemistossa. Näin metatietoja voidaan ylläpitää vain yhdessä paikassa.

Kyselyjä hakupalveluun voidaan hyödyntää myös toiseen suuntaan. Paikkatietohakemistoon tallennettuja metatietoja voidaan esittää CSW-rajapintapalvelun kautta myös [tiedonhakupalveluissa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/tiedonhakupalvelut), kuten [Paikkatietoikkunassa](http://www.paikkatietoikkuna.fi) ja [INSPIRE Geoportal -palvelussa](https://inspire-geoportal.ec.europa.eu/), tai vaikka organisaation omassa palvelussa.

Jos haluat ylläpitää metatietoja organisaatiosi omalla palvelimella, ota yhteyttä metatieto@maanmittauslaitos.fi, niin laitetaan yhdessä asetukset kuntoon. 

***

## Tuo metatiedot XML-tiedostona

Voit myös tuoda metatiedot XML-tiedostona Paikkatietohakemistoon toisesta paikkatietosovelluksesta.

Klikkaa Paikkatietohakemiston etusivun ylälaidassa Ylläpidä metatietoja -valikosta Tuo metatietoja tai metatietoeditorissa painiketta Tuo metatietoja.

Valitse tapa, jolla haluat tuoda XML-tiedoston:
* Lataa tiedosto omalta koneeltasi
* Lataa tiedosto URL-osoitteesta
* Kopioi XML-tiedosto tekstikenttään
* Lataa useita XML-tiedostoja palvelimelta

Täytä pyydetyt tekstikentät:
* Tietueen tyyppi: Valitse tyypiksi metatietodokumentti.
* Metatiedon sisältö: Jos lataat tiedoston URL-osoitteesta, kirjoita tähän linkki tiedostoon. Jos kopioit tiedoston tekstikenttään, kopioi teksti tähän
* Resurssitunniste: Jos olet luomassa uutta metatietodokumenttia, valitse "Luo uusi resurssitunniste". Jos olet päivittämässä olemassaolevaa metatietodokumenttia, valitse "Korvaa metatietodokumentti, jolla sama resurssitunniste" . 
* XSLT-muunnos: Valitse XSLT-muunnos, jolla XML-tiedosto muunnetaan alkuperäisestä muodostaan Paikkatietohakemistossa käytettyyn muotoon.
* Validoi metatiedot: Valitse tämä metatietodokumentin oikeellisuuden tarkistamiseksi. Näin saat heti tietoa, täyttääkö metatietodokumentti esimerkiksi INSPIRE-direktiivin vaatimukset vai onko siinä jotain korjattavaa.
* Julkaise metatiedot: Valitse tämä, jotta metatietodokumentti näkyy hakupalveluissa muille käyttäjille. Vaatimus metatietojen laatimisesta täyttyy vasta, kun metatiedot ovat saatavilla julkisesti.
* Tallenna Paikkatietohakemistoon: Tämä on automaattisesti valittuna, jotta metatietodokumentti tallennetaan Paikkatietohakemistoon.
* Tiedontuottaja: Tässä on automaattisesti valittuna oma organisaatiosi.
* Kategoria: Valitse listalta metatietodokumenttia kuvaava kategoria.

Kysy tarvittaessa apua sähköpostitse metatieto@maanmittauslaitos.fi.


