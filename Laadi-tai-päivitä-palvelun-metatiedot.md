## Sisällysluettelo

1. [Standardi on muuttunut](#standardi-on-muuttunut)
1. [Luo uusi metatietodokumentti](#luo-uusi-metatietodokumentti)
1. [Muokkaa olemassa olevaa metatietodokumenttia](#muokkaa-olemassaolevaa-metatietodokumenttia)
1. [Täytä / päivitä metatiedot](#täytä-/-päivitä-metatiedot)
   * [Yksilöiminen](#yksilöiminen)
   * [Luokittelu](#luokittelu)
   * [Avainsanat](#avainsanat)
   * [Maantieteellinen kattavuus](#maantieteellinen-kattavuus)
   * [Aikaviite](#aikaviite)
   * [Sääntöjenmukaisuus](#sääntöjenmukaisuus)
   * [Käytön ja saatavuuden rajoitteet](#käytön-ja-saatavuuden-rajoitteet)
   * [Vastuuorganisaatio](#vastuuorganisaatio)
   * [Metatiedon tiedot](#metatiedon-tiedot)
1. [Tallenna ja julkaise metatiedot](#tallenna-ja-julkaise-metatiedot)

***

## Standardi on muuttunut

Metatietodokumentti koostuu useista eri metatietoelementeistä. Alla on kuvattu metatietoelementit, jotka aineistoille on INSPIRE-vaatimusten mukaan tallennettava. Nämä kaikki metatietoelementit löytyvät ``Katselupalvelun metatiedot (mallipohja)``, ``Metadata för visningstjänster (mall)``, ``Katselupalvelun metatiedot (mallipohja) - monikielinen``, ``Latauspalvelun metatiedot (mallipohja)``, ``Metadata för laddningstjänster (mall)``, ``Latauspalvelun metatiedot (mallipohja) - monikielinen``, ``Paikkatietopalvelun metatiedot (mallipohja)``, ``Metadata för geodatatjänster (mall)``, ``Paikkatietopalvelun metatiedot (mallipohja) - monikielinen``, -nimisistä mallipohjasta valmiina.

Metatietostandardi on muuttunut ja metatiedon rakenteeseen ja sisältöön on tullut uusia vaatimuksia. Vuosina 2022 ja 2023 julkaistut mallipohjat ovat uuden standardin mukaisia. Jos olet laatinut metatietoja ennen tätä, tarkista tiedot tämän ohjeen perusteella vaiheittain, erityisesti:
* palvelun nimi ja resurssin tiivistelmä
* resurssin osoitteet
* aineistojen ja palvelujen luokittelu
* avainsanat
* sääntöjenmukaisuus
* käytön ja saatavuuden rajoitteet
* vastuuorganisaatio
* metatiedon tiedot

Päivitys lisää paikkatietoaineistojen ja palveluiden käyttöä ja parantaa niiden löydettävyyttä. Myös INSPIRE-seurantatulokset paranevat, sillä ne perustuvat Suomen osalta Paikkatietohakemistosta automaattisesti kerättyihin, validoinnin läpäisseisiin metatietoihin. Vanhan standardin mukaiset metatiedot eivät sitä läpäise.

***

## Luo uusi metatietodokumentti

Paikkatietohakemistossa on saatavilla taulukossa luetellut mallipohjat paikkatietoaineistojen ja -palveluiden kuvaamiseen. Käyttöliittymän kielen voi vaihtaa ruotsiksi tai englanniksi, mutta käyttöohjeet ovat vain suomeksi. Monikieliset pohjat näkyvät Paikkatietohakemiston käyttöliittymän kieliversioissa eri nimillä. Monikielisissä pohjissa riittää, että asiasanat sekä saatavuuden ja käytön rajoitteet lisätään yhdellä kielellä. Ne tallentuvat samalla kertaa myös kahdelle muulle kielelle. 

Ruotsinkielisiä pohjia tulisi käyttää ruotsinkielisessä käyttöliittymässä. Monikielisiä pohjia voit käyttää suomen-, ruotsin- tai englanninkielisessä käyttöliittymässä.
 
* [Suomenkielinen käyttöliittymä](https://www.paikkatietohakemisto.fi/geonetwork/srv/fin/catalog.search#/home) 
* [Ruotsinkielinen käyttöliittymä](https://www.paikkatietohakemisto.fi/geonetwork/srv/swe/catalog.search#/home)
* [Englanninkielinen käyttöliittymä](https://www.paikkatietohakemisto.fi/geonetwork/srv/eng/catalog.search#/home)

![Mallipohjat_otsikko_iso](https://user-images.githubusercontent.com/50941183/221140209-10afd343-3c73-4982-a21b-dd2931e74b64.png)

1. Kirjaudu sisään. Jos sinulla ei ole ``tunnuksia``, ota yhteyttä [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi). 
1. Valitse ylälaidan navigaatiossa: ``Metatiedon laatijalle`` >> ``Uusi metatieto``.
1. Valitse ``Valitse tyyppi`` -sarakkeesta (ensimmäinen vasemmalta) ``Palvelu``.
1. Valitse ``Mallipohja``-sarakkeesta (toinen vasemmalta) palvelun tyypin mukaisesti:
   * ``Katselupalvelun metatiedot (mallipohja)``: Katselupalvelu on esimerkiksi WMS- tai WMTS-palvelu.
   * ``Latauspalvelun metatiedot (mallipohja)``: Latauspalvelu on esimerkiksi WFS-palvelu, Atom-syöte tai OGC API Features -palvelu.
   * ``Paikkatietopalvelun metatiedot (mallipohja)``: Paikkatietopalvelu on julkinen ja yleishyödyllinen palvelu, joka sisältää INSPIRE-aineistoja. Paikkatietopalvelu ei ole INSPIRE-direktiivin mukainen katselu-, lataus-, haku- tai muunnospalvelu, vaan se voi olla esimerkiksi karttapalvelu tai REST API -palvelu. 
   * Jos olet laatimassa metatietoja ruotsiksi tai suomen lisäksi ruotsiksi ja/tai englanniksi, valitse mallipohjista ruotsinkielinen tai monikielinen vaihtoehto.
1. Valitse ``Organisaatio``-sarakkeesta (kolmas vasemmalta) oma organisaatiosi.
1. Klikkaa ``Laadi metatiedot`` ja pääset laatimaan metatietoja.

Klikkaa Uusi metatietodokumentti ja [täytä metatiedot](#täytä-metatiedot). Lopuksi [tallenna ja julkaise](#tallenna-ja-julkaise-metatiedot) metatieto.

***

## Muokkaa olemassa olevaa metatietodokumenttia

1. Kirjaudu sisään. Jos sinulla ei ole ``tunnuksia`` tai haluat ``muokata suomenkielinen metatiedon myös ruotsiksi ja/tai englanniksi``, ota yhteyttä [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi).
1. Valitse ylälaidan navigaatiossa: ``Metatiedon laatijalle`` >> ``Muokkaa metatietoja``.
1. Valitse listalta metatietodokumentti, jonka tietoja haluat päivittää. Käytä apuna hakutoimintoja:
   * Vain käyttäjän omat metatiedot: Klikkaa ``Vain käyttäjän omat metatiedot`` vieressä oleva valintaruutu valituksi ja paina suurennuslasia. Listalla näkyvät vain itse laatimasi metatiedot.
   * Vapaa tekstihaku: Kirjoita hakukenttään hakusana ja paina suurennuslasia. Listalla näkyvät vain hakuehdon mukaiset metatiedot.
   * Haku hakuehdoilla: Valitse sivun vasemman laidassa olevista hakukentistä sopivat hakuehdot. Lista suodattuu automaattisesti valintojesi mukaan. 
   * Voit hakea kerralla kaikki organisaatiosi metatiedot käyttäjäryhmästä valitsemalla, ks. [ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Hae-metatietoja)
1. Klikkaa valitsemasi dokumentin nimen oikealla puolella olevaa kynäkuvaketta ja pääset muokkaamaan metatietoja.

[Täytä metatiedot](#täytä-metatiedot) alla olevan ohjeen mukaan, ja lopuksi [tallenna ja julkaise](#tallenna-ja-julkaise-metatiedot) metatiedot.

**Huom!** Ota metatiedosta varmuuskopio lataamalla XML-tiedosto koneellesi ennenkuin teet suurempia muutoksia.

***

## Täytä / tarkista metatiedot

Metatietodokumentti koostuu useista eri metatietoelementeistä. Alla on kuvattu metatietoelementit, jotka palveluille on INSPIRE-vaatimusten mukaisesti tallennettava. Tarkemmin INSPIRE-direktiivin metatietoelementit on kuvattu [JHS 158 -suosituksen "Paikkatiedon metatiedot"](https://www.suomidigi.fi/ohjeet-ja-tuki/jhs-suositukset/jhs-158-paikkatietoaineistojen-ja-palveluiden-metatiedot) liitteessä 4.

Jos haluat käyttää muita metatietoelementtejä, voit vaihtaa JHS 158 -näkymään oikean yläkulman silmäkuvakkeesta. Saman kuvakkeen kautta voit halutessasi tutkia metatietoja myös XML-muodossa.

Huom! Metatiedot eivät tallennu automaattisesti, joten muista [tallentaa](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-p%C3%A4ivit%C3%A4-aineiston-metatiedot#tallenna-ja-julkaise-metatiedot) tekemäsi muutokset lopuksi (ja tasaisin väliajoin). Palvelu myös kirjaa sinut ulos, jos et käytä sitä hetkeen, joten muistathan tallentaa työsi, jos siirryt tekemään jotain muuta.

**Huom!** Metatiedot eivät tallennu automaattisesti, joten muista [tallentaa](#tallenna-ja-julkaise-metatiedot) tekemäsi muutokset lopuksi (ja tasaisin väliajoin). Palvelu myös kirjaa sinut ulos, jos et käytä sitä hetkeen, joten muistathan tallentaa työsi, jos siirryt tekemään jotain muuta.

***

### Yksilöiminen

#### Tiedostotunniste
Muodostuu automaattisesti

#### Nimi

Kirjoita tähän palvelun nimi. Se voi olla esimerkiksi "Turun WMS-palvelu" tai "Karttapaikka". Kirjoita palvelun nimi sillä kielellä/niillä kielillä, jolla olet laatimassa metatietoja. Tarkista, että nimessä ei ole kirjoitusvirheitä tai ylimääräisiä tietoa, kuten viittauksia päivämäärään.

Nimi on pakollinen tieto.

Huom! Jos käytät mallipohjaa, korvaa mallipohjan nimi palvelun nimellä.

#### Resurssin tiivistelmä 

Kirjoita tähän ytimekäs ja kuvaileva tiivistelmä palvelun sisällöstä. Jos käytät lyhenteitä nimessä tai tiivistelmässä, muistathan selittää ne tiivistelmässä. Kun päivität tietoja, tarkista, että tiivistelmä on ajan tasalla.

Esimerkkipohja tiivistelmälle (korvaa []-sulkeissa olevat tiedot):

"[PALVELUN NIMI] on WMS TAI WMTS-rajapintapalvelu, jonka kautta on saatavilla seuraavat karttatasot (suluissa tekninen nimi): [KARTTATASO 1 (TEKNINEN NIMI), ....]. Palvelu perustuu [MITÄ TIETOJA] sisältävään [AINEISTON NIMI] -aineistoon, [... LISÄÄ AINEISTOJA ...]. Aineistoja hallinnoi [VIRANOMAISEN NIMI]. 
Palvelun käyttö [ON / EI OLE] maksutonta [JA VAATII / EIKÄ VAADI] autentikointia eli tunnistautumista käyttäjätunnuksen ja salasanan avulla."

Tiivistelmä on pakollinen tieto.

#### Resurssin tyyppi

Valitse ``palvelu``. Palvelujen mallipohjissa tämä on oletusarvoisesti valittuna.

Resurssin tyyppi on pakollinen tieto.

#### Resurssin osoite 

Resurssin osoite on linkki palveluun. Kirjoita linkki tekstikenttään. Linkki on yleensä rajapintapalvelun (esim. WMS) osoite Get Capabilities muodossa. Lisää tarvittaessa ``?request=GetCapabilities&service=WMS`` tai ``?request=GetCapabilities&service=WFS`` osoitteen perään. 

Valitse Suositellut arvot -listalta palvelua kuvaava arvo:
* Katselupalvelu: ``WMS-palvelu`` tai ``WMTS-palvelu``
* Latauspalvelu: ``WFS-palvelu`` tai ``INSPIRE-ATOM`` (Huom! Älä valitse "Atom-syöte"-arvoa.)
* Paikkatietopalvelu: ``Jätä arvo tyhjäksi``

Voit lisätä myös muita linkkejä ``+ Resurssin osoite``-painikkeella. Jos palvelusta on esimerkiksi saatavilla lisätietoa organisaation verkkosivuilla, voit lisätä linkin tälle sivulle. Valitse sille suositelluksi arvoksi URL-osoite ja kirjoita osoite http tai https-muodossa.

Poistathan tyhjät resurssin osoitteet painamalla osoitekentän oikealla puolella olevaa punaista ruksia. Muuten metatiedot eivät mene validoinnista läpi.

Jos ``Suositellut arvot`` listalta ei löydy sopivaa vaihtoehtoa, voit jättää valinnan tyhjäksi. Voit myös ottaa meihin yhteyttä osoitteeseen [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi), niin lisäämme uuden vaihtoehdon listalle.

Resurssin osoite on pakollinen tieto.

#### Vertausjärjestelmä

Valitse ``Koordinaattijärjestelmä``-pudotusvalikosta tietoaineistossa käytetty koordinaattijärjestelmä. Se voi olla esimerkiksi "ETRS89-TM35FIN (E,N) (EPSG:3067)" ja "WGS84 (EPSG:4326)". 

Koordinaattijärjestelmä on *pakollinen tieto paikkatietopalveluille*. Muille palveluille tieto ei ole pakollinen. Voit kuitenkin lisätä myös niille yhden tai useamman koordinaattijärjestelmän, jos tieto on mielestäsi oleellinen.

***

### Luokittelu

#### Paikkatietopalvelun tyyppi

Valitse Palvelutyyppi-elementin ``Suositellut arvot`` listalta sopiva arvo:
* Katselupalvelu: Katselupalvelu (INSPIRE) >> ``view``
* Latauspalvelu: Latauspalvelu (INSPIRE) >> ``download``
* Paikkatietopalvelu: Muu palvelu (INSPIRE) >> ``other``
Muut valinnat eivät läpäise validointia.

Mallipohjissa nämä ovat oletusarvoisesti oikein valittuina.

Paikkatietopalvelun tyyppi on pakollinen tieto.

***

### Liitännäisresurssi

Liitännäisresurssi on linkki kuvailtavan palvelun kautta saatavilla olevan aineisto(je)n metatietoihin. 

Helpoimmin liitännäisresurssin lisääminen onnistuu käyttöliittymän oikeasta laidasta: 

1. Valitse Liittyvät resurssit -otsikon alta Lisää-valikosta ``Aineisto``.
1. Valitse avautuvasta ikkunasta haluamasi aineisto klikkaamalla aineiston nimeä. Voit hakea aineistoja yläreunan hakutoiminnolla tai selata lista taulukon alareunan nuolinäppäimillä.
1. Klikkaa ikkunan alareunasta valituksi kohta ``Lisää linkki aineistoon``, jos haluat että aineiston metatietokuvaukseen lisätään linkki tämän palvelun metatietoihin. Tämä ei ole pakollista, mutta tieto on käyttäjälle helpommin saavutettavissa.
1. Klikkaa ``Aineisto``. Nyt linkki aineiston metatietoihin näkyy käyttöliittymässä kohdassa ``Liitännäisresurssi (operatesOn)`` >> ``Palveluun liittyvät tietoaineistot``. 

Vähintään yksi liitännäisresurssi on pakollinen tieto. Jos palvelu tarjoaa myös muiden tuottamia aineistoja, suosittelemme linkittämään niidenkin metatietoihin, mikäli ne ovat saatavilla. 

***

### Avainsanat

vainsanat on tallennettu eri asiasanastoihin. Klikkaa asiasanaston kohdalla ``Hae avainsanoja`` ja valitse pudotusvalikosta sopiva vaihtoehto. 

#### Asiasanaston lisäys

Jos tarvitsemasi asiasanasto ei ole metatietokortilla, voit lisätä sen JHS-näkymästä, johon pääset klikkaamalla sivun oikeassa yläkulmassa olevan silmäpainikkeen kautta avautuvasta pudotusvalikosta ``Kaikki JHS158/ISO19139 -elementit``(englanninkielisessä  ja ruotsinkielisessä näkymässä FULL). . Avautuvan sivun puolivälissä on painike ``Lisää asiasanastosta``.

* Arvokkaat tietoaineistot -metatiedon päivitystä varten lisää asiasanastot EU legislation ja High-value dataset categories
* Jos olet päivittämässä ennen 2022 luodulle pohjalle laadittua metatietoa, lisää asiasanastosta hallinnolliset yksiköt ja siitä esim. kunnan nimi 
* Jos Gemet – Inspire themes, version 1.0 puuttuu, lisää myös se. Ei ole pakollinen ``Ei-inspire`` aineistoille, mutta puuttuminen aiheuttaa virheen validoinnissa. Poista mahdollinen vanha versio Gemet INSPIRE-themes sanastosta ja vie asiasanat uusimpaan.
* Lisää myös Paikkatietohakemiston asiasanasto, jos se puuttuu.

Pakolliset ja suositellut avainsanat asiasanastoittain:

#### Paikkatietopalvelut

Valitse sopivin vaihtoehto. 
* Katselupalvelu >> WMS/WMTS: ``Karttakuvapalvelu``
* Latauspalvelu >> WFS: ``Tietokohdepalvelu``
* Latauspalvelu >> ATOM-syöte: ``Tietotuotepalvelu``
* Paikkatietopalvelu >> Esim. karttapalvelu on ``Käyttöliittymäpalvelu``

Yllä mainitut avainsanat ovat oletusarvoisesti valittuina katselu- ja latauspalvelumallipohjissa. Paikkatietopalveluissa vaihtoehtoja on lukuisia, joista käyttöliittymäpalvelu on yleisin. Kaikki vaihtoehdot ovat luettavissa [komission sivuilla](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory). Suomenkielisen listan saat näkyviin valitsemalla oikeasta yläkulmassa "suomi (fi)".

Tämä avainsana on pakollinen. 

#### INSPIRE Service taxonomy

Valitse yksi avainsana. 
* Katselupalvelu >> WMS/WMTS ``infoMapAccessService``
* Latauspalvelu >> WFS ``infoFeatureAccessService``
* Latauspalvelu >> ATOM-syöte ``infoProductAccessService``
* Paikkatietopalvelu >> Esim. karttapalvelu on ``humanInteractionService`` ja paikantamispalvelu on ``spatialPositioningService``

Avainsanan on oltava vastaava kuin Paikkatietopalvelut-avainsana (ks. edellinen kohta). Vastaavan ``INSPIRE Service Taxonomy``-avainsanan saat klikkaamalla kyseistä Paikkatietopalvelu-avainsanaa [komission sivuilla](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory). ``INSPIRE Service Taxonomy`` on avautuvan verkkosivun URL-osoitteen viimeinen sana. 

Esimerkki:
* Kuvattava palvelu: katselupalvelu
* Paikkatietopalvelut asiasanaston avainsana: Karttakuvapalvelu
* Linkki komission sivulla: https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory/infoMapAccessService
* INSPIRE Service Taxonomy asiasanaston avainsana: infoMapAccessService

Tämä avainsana on pakollinen. 

#### GEMET - INSPIRE themes, version 1.0

Valitse palvelua parhaiten kuvaavat INSPIRE-teemat, jotka kuvaavat, minkä aihepiirin aineistoja palvelusta on saatavilla. INSPIRE-teemat on kuvattu [kansallisessa aineistoluettelossa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/kansallinen-aineistoluettelo). Huom! Kaavat kuuluvat Maankäyttö-teemaan.
 
#### Paikkatietohakemiston asiasanasto

Valitse ``avoindata.fi``, jos palvelu ja vähintään yksi palvelussa tarjolla olevista aineistoista on avoimesti saatavilla ja käytettävissä avoimen datan lisensseillä. Palvelu on avoin, mikäli siihen ei liity saatavuusehtoja ja siihen sekä sieltä saatavilla olevaan dataan (esim. WMS-palvelusta saatavilla oleva GeoTiff:in osalta) sovelletaan avoimen datan lisenssiä. Suosittelemme tällöin käyttämään avoimille palveluille [Nimeä 4.0 Kansainvälinen (CC BY 4.0) -lisenssiä](https://creativecommons.org/licenses/by/4.0/deed.fi), joka mahdollistaa myös kaupallista käyttöä tai vastaavia käyttöehtoja.

Valitse ``Ei-Inspire``, jos paikkatietopalvelu ei tarjoa tai hyödynnä INSPIRE-teemoihin kuuluvia aineistoja ja siten ei kuulu INSPIRE-direktiivin piiriin. 

Suosittelemme lisäämään myös muita soveltuvia [Paikkatietohakemiston asiasanaston](https://www.paikkatietohakemisto.fi/asiasanasto/) avainsanoja. 

#### Hallinnolliset yksiköt

Valitse Suomi, maakunnan nimi (esimerkiksi Etelä-Pohjanmaa) tai kunnan nimi (esimerkiksi Joensuu).

#### EU legislation

Valitse ``Arvokkaat tietoaineistot``-avainsana, jos palvelu tarjoaa Avoimen datan direktiivin mukainen Arvokas tietoaineisto bulk download:ina tai API:na. Lisäämällä Arvokkaat tietoaineistot -asiasanan EU legislation sanastosta tulee lainsäädäntöviittaus automaattisesti XML:ään [ELI-tunniste](https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj)-muodossa

Jos aineistosi on INSPIRE-direktiivin toimialaan kuuluva, valitse ``INSPIRE`` -avainsana. Jos kuuluu molempien direktiivien soveltamisalaan suosittelemme valitsemaan molemmat.

Valitse rattaasta Linkki avainsanaan -vaihtoehto  (englanninkielisessä ja ruotsinkelisessä anchor) oletuksena tulevan Tekstin sijaan. Tämä tukee metatiedon toimivuutta monikielisessä ympäristössä.

Esimerkki Anchor-rakenteesta XML:ssä:

<gmd:keyword>

<gmx:Anchor xlink:href="https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj" >Arvokkaat tietoaineistot</gmx:Anchor>

</gmd:keyword>

#### High-value dataset categories

Valitse avainsana (Paikkatiedot, Maan havainnointi ja ympäristö, Liikkuvuustiedot) joka kuvaa mihin HVD-pääkategoriaan palvelu kuuluu ja valitse lopuksi rattaasta Linkki avainsanaan -vaihtoehto (englanninkielisessä ja ruotsinkelisessä anchor) oletuksena tulevan Tekstin sijaan. Tämä tukee metatiedon toimivuutta monikielisessä ympäristössä.

Esimerkki Anchor-rakenteesta XML:ssä:

<gmd:keyword>

<gmx:Anchor xlink:href="http://data.europa.eu/bna/c_ac64a52d" >Paikkatiedot</gmx:Anchor>

</gmd:keyword>

Jos sopivaa asiasanastoa ei löydy, ota yhteyttä [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi). Samoin, jos editorissa avainsanojen kohdalla näkyy punainen virheilmoitus ``Huom! Avainsanoja ei löydy asiasanastosta.``, eikä se poistu vaihtamalla käyttöliittymän kieltä.

***

### Maantieteellinen kattavuus

Maantieteellinen kattavuus määritellään sijaintia rajaavana minimisuorakaiteena. Suorakaide muodostetaan kattavuusalueen eteläisimmän, läntisimmän, pohjoisimman ja itäisimmän koordinaatin perusteella.
Klikkaa + Maantieteellinen kattavuus (bounding box). Voit määritellä maantieteellisen kattavuuden joko
* Klikkaamalla ``Piirrä kattavuus`` ja piirtämällä kartalle minimisuorakaiteen maantieteellistä kattavuutta vastaavaan kohtaan.
* Kirjoittamalla koordinaatit WGS84-koordinaattijärjestelmässä vähintään kahden desimaalin tarkkuudella.

Jos käytät INSPIRE-metatietopohjaa, kattavuus on oletusarvoisesti koko Suomi. Jos kyseessä on kansallinen aineisto, sinun ei tarvitse tehdä muutoksia kattavuuteen.

Maantieteellinen kattavuus on pakollinen tieto.

***

### Aikaviite

Palvelulle on aina määriteltävä luontipäivä, viimeisin päivitysajankohta tai julkaisupäivä. Tämä tieto määritellään ``Päiväys``-kentässä.  

1. Valitse alasvetovalikosta päiväyksen tyyppi: julkaisu / luonti / päivitys.
1. Kirjoita päivämäärä pp.kk.vvvv -muodossa päivämääräkenttään tai valitse päivä kalenterista.

Voit lisätä toisen päiväyksen klikkaamalla ``+ Aikaviite`` -painiketta. Samaa tyyppiä olevia päivämääriä ei saa olla useita.

Päiväys on pakollinen tieto.

Päivämäärän lisäksi voit määritellä ``ajallisen kattavuuden``. Se kertoo , miltä ajanjaksolta aineiston tiedot ovat. Ajallinen kattavuus määritellään alku- ja loppupäivämääränä. Voit lisätä useamman ajallisen kattavuuden ``+ Ajallinen kattavuus``-painikkeella. 

Muista poistaa ajallinen kattavuus, jos et ole määritellyt päivämääriä. Poisto onnistuu klikkaamalla punaista ruksia elementin oikealla puolella.

***

### Sääntöjenmukaisuus

Sääntöjenmukaisuus kertoo, onko palvelu [INSPIRE-vaatimusten](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/tietotuotteet) mukainen. 

Sääntöjenmukaisuudelle on määriteltävä neljä elementtiä: otsikko, päivämäärä, selitys ja sääntöjenmukaisuuden aste.
* Otsikko on Euroopan komission asetuksen, jossa määritellään INSPIRE-vaatimukset yhteentoimiville aineistoille, nimi.
* Päivämäärä on päivämäärä, jolloin kyseinen asetus on julkaistu.
* Selitys on vapaamuotoinen teksti, jossa kerrotaan aineiston INSPIRE-vaatimustenmukaisuudesta.
* Sääntöjenmukaisuusaste on tieto siitä, onko aineisto INSPIRE-vaatimustenmukainen vai ei.

**Otsikko** ja **päivämäärä** ovat aina samat kuin "Aineiston metatiedot (mallipohja)" -mallipohjassa. **Älä muuta niiden arvoja.** Jos kuitenkin tiedot puuttuvat, voit kopioida ne tästä:

**Katselupalvelu:**
* Suomeksi: KOMISSION ASETUS (EY) N:o 976/2009, annettu 19 päivänä lokakuuta 2009, Euroopan parlamentin ja neuvoston direktiivin 2007/2/EY täytäntöönpanosta verkkopalvelujen osalta
* Ruotsiksi: KOMMISSIONENS FÖRORDNING (EG) nr 976/2009 av den 19 oktober 2009 om genomförande av Europaparlamentets och rådets direktiv 2007/2/EG med avseende på nättjänster
* Englanniksi: COMMISSION REGULATION (EC) No 976/2009 of 19 October 2009 implementing Directive 2007/2/EC of the European Parliament and of the Council as regards the Network Services
* Päivämäärä: 2009-10-19

**Latauspalvelu:**
* Suomeksi: KOMISSION ASETUS (EY) N:o 1088/2010, annettu 23 päivänä marraskuuta 2010, asetuksen (EY) N:o 976/2009 muuttamisesta latauspalvelujen ja muunnospalvelujen osalta
* Ruotsiksi: KOMMISSIONENS FÖRORDNING (EU) nr 1088/2010 av den 23 november 2010 om ändring av förordning (EG) nr 976/2009 vad gäller nedladdningstjänster och omvandlingstjänster
* Englanniksi: COMMISSION REGULATION (EU) No 1088/2010 of 23 November 2010 amending Regulation (EC) No 976/2009 as regards download services and transformation services
* Päivämäärä: 2010-11-23

**Paikkatietopalvelu:**
* Suomeksi: KOMISSION ASETUS (EU) N:o 1312/2014, annettu 10 päivänä joulukuuta 2014, Euroopan parlamentin ja neuvoston direktiivin 2007/2/EY täytäntöönpanosta paikkatietoaineistojen ja -palvelujen yhteentoimivuuden osalta annetun asetuksen (EU) N:o 1089/2010 muuttamisesta
* Ruotsiksi: KOMMISSIONENS FÖRORDNING (EU) nr 1312/2014 av den 10 december 2014 om ändring av förordning (EU) nr 1089/2010 om genomförande av Europaparlamentets och rådets direktiv 2007/2/EG vad gäller interoperabilitet för rumsliga datatjänster
* Englanniksi: COMMISSION REGULATION (EU) No 1312/2014 of 10 December 2014 amending Regulation (EU) No 1089/2010 implementing Directive 2007/2/EC of the European Parliament and of the Council as regards interoperability of spatial data services
* Päivämäärä: 2014-12-10

**Selitys** voi olla esimerkiksi:
* "Palvelu ei ole INSPIRE-vaatimusten mukainen [katselupalvelu/latauspalvelu/paikkatietopalvelu]." (Tämä on mallipohjassa oletusarvoisesti.)
* "Palvelu on INSPIRE-vaatimusten mukainen [katselupalvelu/latauspalvelu/paikkatietopalvelu]."

**Sääntöjenmukaisuusasteen** tulisi olla joko _sääntöjenmukainen_ tai _ei sääntöjenmukainen_. Huom! Paikkatietopalvelujen sääntöjenmukaisuus määritellään erikseen INSPIRE-SDS-välilehdellä. Voit jättää tämän kentän täyttämättä.

Sääntöjenmukaisuus on pakollinen tieto.

Huom! Jos metatietodokumenttisi on monikielinen, ei elementtiryhmän tietojen muokkaaminen onnistu INSPIRE-näkymässä. Klikkaa oikean yläkulman silmäkuvaketta ja siirry JHS158 -näkymään. Laatu-välilehdellä pääset muokkaamaan tietoja. INSPIRE-seurantaa varten, riittää kuitenkin, että sääntöjenmukaisuustiedot ovat saatavilla yhdellä kielellä.

***

### Käytön ja saatavuuden rajoitteet

Käytön ja saatavuuden rajoitteet koostuvat resurssin rajoitustiedoista, joita ovat saatavuuden rajoitteet ja käyttörajoitteet. 

Huom! Rajoitustietojen esittämistapa on muuttunut keväällä 2020. Jos olet päivittänyt näitä tietoja ennen sitä, poista ensin olemassa olevat rajoitustiedot painamalla ``Poista kaikki rajoitustiedot`` -painiketta. Jos haluat säilyttää vanhat tiedot, voit katsoa [videolta](https://youtu.be/EEcL4KtTNok), miten saat tiedot tallennettua uusien vaatimusten mukaisesti. Helpoin tapa saada rajoitteet korjattua on poistaa kaikki nykyiset rajoitteet ja valita sen jälkeen alasvetovalikoista sopivimmat vaihtoehdot.

**Saatavuuden rajoitteet** kertovat, onko aineiston julkista saatavuutta rajoitettu.

1. Klikkaa ``+ Saatavuuden rajoitteet`` -painiketta.
1. Klikkaa tekstikenttää ja valitse sopiva vaihtoehto pudotusvalikosta.

Suosittelemme valitsemaan ``Julkista saatavuutta ei ole rajoitettu``, vaikka palvelun käyttö vaatisi tunnistautumisen ja olisi maksullista.

**Käyttörajoitteet** kertovat, onko aineiston käyttöä rajoitettu esimerkiksi lisenssiehdoilla tai muilla sopimuksilla.

1. Klikkaa ``+ Saatavuuden rajoitteet`` -painiketta.
1. Klikkaa tekstikenttää ja valitse sopiva vaihtoehto pudotusvalikosta.

Jos palvelu ja vähintään yksi palvelussa tarjolla olevista aineistoista on avoimesti saatavilla ja käytettävissä avoimen datan lisensseillä, suosittelemme valitsemaan käyttörajoitukseksi [Nimeä 4.0 Kansainvälinen (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.fi) -lisenssin tai [CC0 1.0 Yleismaailmallinen (CC0 1.0)](https://creativecommons.org/publicdomain/zero/1.0/deed.fi) -lisenssin [JHS 189 Avoimen tiedon käyttölupa](https://www.suomidigi.fi/ohjeet-ja-tuki/jhs-suositukset/jhs-189-avoimen-tietoaineiston-kayttolupa) -suosituksen mukaisesti.

Jos mikään annetuista käyttövaihtoehdoista ei sovellu palvelulle, lähetä pyyntö käyttörajoitteen lisäämisestä sähköpostitse osoitteeseen [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi). Kerro sähköpostissa, minkä tekstin haluat lisättäväksi vaihtoehtoihin ja mistä www-osoitteesta käyttöehdot löytyvät julkisesti saatavilla, niin lisäämme ne valikkoon.

***

### Vastuuorganisaatio

Vastuuorganisaatio on palvelun luomisesta, hallinnasta, ylläpidosta tai jakelusta vastaava organisaatio.

Määrittele seuraavat tiedot:

* **Organisaation nimi:** Suosi koko organisaation virallista nimeä, kuten esimerkiksi "Maanmittauslaitos" tai "Joensuun kaupunki". Älä lisää tähän vastuuhenkilön tai yksikön nimeä ja vältä lyhenteitä. Mieti voisiko nimeä lyhentää, jos siinä jo lukee myös esim. yksikön nimi.
* **Sähköposti:** Suosi organisaation yleistä sähköpostiosoitetta. Emme suosittele henkilökohtaisia sähköpostiosoitteita, koska ne eivät pysy ajan tasalla esimerkiksi henkilövaihdosten myötä.

Vastuuorganisaatio on pakollinen tieto. Voit lisätä useamman vastuuorganisaation ``+``-painikkeella. Vastuuorganisaation rooliksi on oletusarvoisesti laitettu "Omistaja" (owner). Jos haluat vaihtaa toiseen roolin (Haltija, Jakelija, Julkaisija, Käyttäjä, Tuottaja, Yhteystaho), ole yhteydessä [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi).

**Huom!** Muistathan täyttää myös metatiedon yhteystahon tiedot.

***

#### Metatiedon tiedot

Metatiedon tiedot antavat tietoa metatietodokumentista, jota olet juuri laatimassa.

Metatiedon yhteystaho on organisaatio, joka on vastuussa metatietodokumentin laatimisesta ja päivittämisestä. Määrittele yhteystaholle seuraavat tiedot:

* **Organisaation nimi:** Suosi koko organisaation virallista nimeä, kuten esimerkiksi "Maanmittauslaitos" tai "Joensuun kaupunki". Älä lisää tähän vastuuhenkilön tai yksikön nimeä ja vältä lyhenteitä. Mieti voisiko nimeä lyhentää, jos siinä jo lukee myös esim. yksikön nimi.
* **Sähköposti:** Suosi organisaation yleistä sähköpostiosoitetta. Emme suosittele henkilökohtaisia sähköpostiosoitteita, koska ne eivät pysy ajan tasalla esimerkiksi henkilövaihdosten myötä.

**Huom!** Muistathan täyttää myös vastuuorganisaation tiedot. Metatiedon yhteystahon rooliksi on oletusarvoisesti laitettu "yhteystaho" (pointOfContact). Jos haluat vaihtaa toiseen roolin (Haltija, Jakelija, Julkaisija, Käyttäjä, Omistaja, Tuottaja), ole yhteydessä [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi). Yhden metatiedon yhteystahon rooli on oltava yhteystaho.

**Päiväys** on viimeisin ajankohta, jolloin metatietodokumenttia on päivitetty. Paikkatietohakemisto päivittää sen automaattisesti.

**Metatiedon** kieli on kieli, jolla metatietodokumentti on laadittu. ``Aineiston metatiedot (mallipohja)`` -mallipohjassa se on oletusarvoisesti suomi ("fin"). Ole yhteydessä osoitteeseen [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi), jos haluat lisätä vaihtoehtoisen kielen tai vaihtaa metatiedon pääkielen.  

***

## Tallenna, validoi ja julkaise metatiedot

### Tallenna metatiedot

Lopuksi tallenna metatiedot vielä kerran:

Klikkaa sivun oikeassa yläkulmassa toista seuraavista painikkeista:
* Tallenna ja sulje: Poistut muokkaustilasta tallennustilan jälkeen.
* Tallenna metatieto: Voit jatkaa metatietojen muokkausta tallennuksen jälkeen. Jos et halua muuttaa metatiedon päivämäärää, valitse ``Vähäinen muutos`` kohdasta ``Tallenna metatiedot``.

***

### Validoi metatiedot
Tarkista metatietojen oikeellisuus Paikkatietohakemiston validointityökalulla. Kun validoinnissa ei ilmene virheitä, metatiedot ovat INSPIRE-vaatimusten mukaiset. Vaatimusten mukaiset metatiedot löytyvät helpommin ja niistä selviävät käyttäjän kannalta oleelliset tiedot. Katso [validiointiohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Validoi-metatiedot) ja [palvelumetatietojen validoinnin tulkintaohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Palvelumetatietojen-validoinnin-tulokset).

***

### Julkaise metatiedot

Tallennuksen jälkeen julkaise metatiedot:
1. Poistu muokkaustilasta klikkaamalla ``Tallenna ja sulje``.
1. Paikkatietohakemistoon avautuu sivu, jolla on kyseiset metatiedot. Pääset samalle sivulle klikkaamalla metatietodokumentin nimeä metatietolistauksessa hakusivulla tai editorin etusivulla.
1. Klikkaa ``Hallinnoi`` ja valitse ``Julkaise``.
1. Saat poistettua metatiedon julkisen näkyvyyden toistamalla edellä mainitut vaiheet, mutta "Julkaise" sijaan valitse valikosta ``Piilota muilta``.

Kun metatieto on julkaistu näkyy se julkisena kaikille ja se voidaan hakurajapintapalvelun (CSW) avulla tuoda [tiedonhakupalveluihin](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/tiedonhakupalvelut), kuten [Paikkatietoikkunan metatietohaussa](http://www.paikkatietoikkuna.fi).

Voit julkaista kerralla useita metatietoja. 
1. Valitse hakunäkymässä ruksittamalla metatiedot, jotka haluat julkaista -> Hakutulosten yläpuolelle ilmestyy valikko ``Valitut``.
1. Valitse ``Hallinnoi`` -valikosta ``Julkaise``

***