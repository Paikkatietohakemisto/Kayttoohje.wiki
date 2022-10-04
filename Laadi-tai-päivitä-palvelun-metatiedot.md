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
1. [Metatiedot muilla kielillä](#metatiedot-muilla-kielillä)

***

## Standardi on muuttunut

Metatietodokumentti koostuu useista eri metatietoelementeistä. Alla on kuvattu metatietoelementit, jotka aineistoille on INSPIRE-vaatimusten mukaan tallennettava. Nämä kaikki metatietoelementit löytyvät ``Palvelun metatiedot (mallipohja)``-nimisestä mallipohjasta valmiina.

Metatietostandardi on muuttunut ja metatiedon rakenteeseen ja sisältöön on tullut uusia vaatimuksia. Kesäkuussa 2022 julkaistut mallipohjat ovat uuden standardin mukaisia. Jos olet laatinut metatietoja ennen tätä, tarkista tiedot tämän ohjeen perusteella vaiheittain, erityisesti:
* palvelun nimi ja resurssin tiivistelmä
* resurssin osoitteet
* aineistojen ja palvelujen luokittelu
* avainsanat
* sääntöjenmukaisuus
* käytön ja saatavuuden rajoitteet
* vastuuorganisaatio
* metatiedon tiedot

Päivitys lisää paikkatietoaineistojen ja palveluiden käyttöä ja parantaa niiden löydettävyyttä. Myös INSPIRE-seurantatulokset paranevat, sillä ne perustuvat Suomen osalta Paikkatietohakemistosta automaattisesti kerättyihin, validoinnin läpäisseisiin metatietoihin. Vanhan standardin mukaiset metatiedot eivät sitä läpäise.

Tarkemmin INSPIRE-direktiivin metatietoelementit on kuvattu [JHS 158 -suosituksen "Paikkatiedon metatiedot"](http://www.jhs-suositukset.fi/suomi/jhs158) liitteessä 4. Jos haluat käyttää muita metatietoelementtejä, voit vaihtaa JHS 158 -näkymään oikean yläkulman silmäkuvakkeesta. Saman kuvakkeen kautta voit halutessasi tutkia metatietoja myös XML-muodossa.

Huom! Metatiedot eivät tallennu automaattisesti, joten muista [tallentaa](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-p%C3%A4ivit%C3%A4-aineiston-metatiedot#tallenna-ja-julkaise-metatiedot) tekemäsi muutokset lopuksi (ja tasaisin väliajoin). Palvelu myös kirjaa sinut ulos, jos et käytä sitä hetkeen, joten muistathan tallentaa työsi, jos siirryt tekemään jotain muuta.

***

## Luo uusi metatietodokumentti

1. Kirjaudu sisään. Jos sinulla ei ole tunnuksia, ota yhteyttä metatieto@maanmittauslaitos.fi.
1. Valitse ylälaidan navigaatiossa: ``Metatiedon laatijalle`` >> ``Uusi metatieto``.
1. Valitse Luo uusi -sarakkeesta (ensimmäinen vasemmalta) ``Palvelu``.
1. Valitse Mallipohja-sarakkeesta (toinen vasemmalta) palvelun tyypin mukaisesti:
   * ``Katselupalvelun metatiedot (mallipohja)``: Katselupalvelu on esimerkiksi WMS- tai WMTS-palvelu.
   * ``Latauspalvelun metatiedot (mallipohja)``: Latauspalvelu on esimerkiksi WFS-palvelu, Atom-syöte tai OGC API Features -palvelu.
   * ``Paikkatietopalvelun metatiedot (mallipohja)``: Paikkatietopalvelu on julkinen ja yleishyödyllinen palvelu, joka sisältää INSPIRE-aineistoja. Paikkatietopalvelu ei ole INSPIRE-direktiivin mukainen katselu-, lataus-, haku- tai muunnospalvelu, vaan se voi olla esimerkiksi karttapalvelu tai REST API -palvelu.
1. Valitse Organisaatio-sarakkeesta (kolmas vasemmalta) oma organisaatiosi.
1. Klikkaa ``Uusi metatietodokumentti`` ja pääset laatimaan metatietoja.

Jos haluat laatia palvelun metatiedot ruotsiksi, valitse ``INSPIRE - metadata för geodatatjänster``.

Klikkaa Uusi metatietodokumentti ja [täytä metatiedot](#täytä-metatiedot). Lopuksi [tallenna ja julkaise](#tallenna-ja-julkaise-metatiedot) metatietodokumentti.

***

## Muokkaa olemassa olevaa metatietodokumenttia

1. Kirjaudu sisään. Jos sinulla ei ole tunnuksia, ota yhteyttä metatieto@maanmittauslaitos.fi.
1. Valitse ylälaidan navigaatiossa: ``Metatiedon laatijalle`` >> ``Muokkaa metatietoja``.
1. Valitse listalta metatietodokumentti, jonka tietoja haluat päivittää. Käytä apuna hakutoimintoja:
   * Vain käyttäjän omat metatiedot: Klikkaa ``Vain käyttäjän omat metatiedot`` vieressä oleva valintaruutu valituksi ja paina suurennuslasia. Listalla näkyvät vain itse laatimasi metatiedot.
   * Vapaa tekstihaku: Kirjoita hakukenttään hakusana ja paina suurennuslasia. Listalla näkyvät vain hakuehdon mukaiset metatiedot.
   * Haku hakuehdoilla: Valitse sivun vasemman laidassa olevista hakukentistä sopivat hakuehdot. Lista suodattuu automaattisesti valintojesi mukaan. 
1. Klikkaa valitsemasi dokumentin nimen oikealla puolella olevaa kynäkuvaketta ja pääset muokkaamaan metatietoja.

[Täytä metatiedot](#täytä-metatiedot) alla olevan ohjeen mukaan, ja lopuksi [tallenna ja julkaise](#tallenna-ja-julkaise-metatiedot) metatiedot.

***

## Täytä / tarkista metatiedot

Metatietodokumentti koostuu useista eri metatietoelementeistä. Alla on kuvattu metatietoelementit, jotka palveluille on INSPIRE-vaatimusten mukaisesti tallennettava.

Tarkemmin INSPIRE-direktiivin metatietoelementit on kuvattu [JHS 158 -suosituksen "Paikkatiedon metatiedot"](http://www.jhs-suositukset.fi/suomi/jhs158) liitteessä 4. Jos haluat käyttää muita metatietoelementtejä, voit vaihtaa JHS 158 -näkymään oikean yläkulman silmäkuvakkeesta.

**Huom!** Metatiedot eivät tallennu automaattisesti, joten muista [tallentaa](#tallenna-ja-julkaise-metatiedot) tekemäsi muutokset lopuksi (ja tasaisin väliajoin). Palvelu myös kirjaa sinut ulos, jos et käytä sitä hetkeen, joten muistathan tallentaa työsi, jos siirryt tekemään jotain muuta.

***

### Yksilöiminen

#### Tiedostotunniste
Muodostuu automaattisesti

#### Nimi

Kirjoita tähän palvelun nimi. Se voi olla esimerkiksi "Turun WMS-palvelu" tai "Karttapaikka". Kirjoita aineiston nimi sillä kielellä, jolla olet laatimassa metatietoja. Tarkista, että nimessä ei ole kirjoitusvirheitä tai ylimääräisiä tietoa, kuten viittauksia päivämäärään.

Nimi on pakollinen tieto.

Huom! Jos käytät mallipohjaa, korvaa mallipohjan nimi palvelun nimellä.

#### Resurssin tiivistelmä 

Kirjoita tähän ytimekäs ja kuvaileva tiivistelmä palvelun sisällöstä. Jos käytät lyhenteitä nimessä tai tiivistelmässä, muistathan selittää ne tiivistelmässä. Kun päivität tietoja, tarkista, että tiivistelmä on ajan tasalla.

Esimerkkipohja tiivistelmälle (korvaa []-sulkeissa olevat tiedot):

"[PALVELUN NIMI] on WMS-rajapintapalvelu, jonka kautta on saatavilla seuraavat karttatasot (suluissa tekninen nimi): [KARTTATASO 1 (TEKNINEN NIMI), ....]. Palvelu perustuu [MITÄ TIETOJA] sisältävään [AINEISTON NIMI] -aineistoon, [... LISÄÄ AINEISTOJA ...]. Aineistoja hallinnoi [VIRANOMAISEN NIMI]. 
Palvelun käyttö [ON / EI OLE] maksutonta [JA VAATII / EIKÄ VAADI] autentikointia eli tunnistautumista käyttäjätunnuksen ja salasanan avulla."

Tiivistelmä on pakollinen tieto.

#### Resurssin tyyppi

Valitse "palvelu". Palvelujen mallipohjissa tämä on oletusarvoisesti valittuna.

Resurssin tyyppi on pakollinen tieto.

#### Resurssin osoite 

Resurssin osoite on linkki palveluun. Kirjoita linkki tekstikenttään. Linkki on yleensä rajapintapalvelun (esim. WMS) osoite Get Capabilities muodossa. Lisää tarvittaessa ?request=GetCapabilities&service=WMS tai ?request=GetCapabilities&service=WFS osoitteen perään. 

Valitse Suositellut arvot -listalta palvelua kuvaava arvo:
* Katselupalvelu: WMS-palvelu tai WMTS-palvelu
* Latauspalvelu: WFS-palvelu tai INSPIRE-ATOM (Huom! Älä valitse "Atom-syöte"-arvoa.)
* Paikkatietopalvelu: *Jätä arvo tyhjäksi.*

Voit lisätä myös muita linkkejä ``+ Resurssin osoite``-painikkeella. Jos palvelusta on esimerkiksi saatavilla lisätietoa organisaation verkkosivuilla, voit lisätä linkin tälle sivulle. Valitse sille suositelluksi arvoksi URL-osoite.

Poistathan tyhjät resurssin osoitteet painamalla osoitekentän oikealla puolella olevaa punaista ruksia. Muuten metatiedot eivät mene validoinnista läpi.

Jos "Suositellut arvot"-listalta ei löydy sopivaa vaihtoehtoa, voit jättää valinnan tyhjäksi. Voit myös ottaa meihin yhteyttä metatieto@maanmittauslaitos.fi, niin lisäämme uuden vaihtoehdon listalle.

Resurssin osoite on pakollinen tieto.

#### Vertausjärjestelmä

Valitse ``Koordinaattijärjestelmä``-pudotusvalikosta tietoaineistossa käytetty koordinaattijärjestelmä. Se voi olla esimerkiksi "ETRS89-TM35FIN (E,N) (EPSG:3067)" ja "WGS84 (EPSG:4326)". 

Koordinaattijärjestelmä on *pakollinen tieto paikkatietopalveluille*. Muille palveluille tieto ei ole pakollinen. Voit kuitenkin lisätä myös niille yhden tai useamman koordinaattijärjestelmän, jos tieto on mielestäsi oleellinen.

***

### Luokittelu

#### Paikkatietopalvelun tyyppi

Valitse Palvelutyyppi-elementin "Suositellut arvot" listalta sopiva arvo:
* Katselupalvelu: Katselupalvelu (INSPIRE) >> view
* Latauspalvelu: Latauspalvelu (INSPIRE) >> download
* Paikkatietopalvelu: Muu palvelu (INSPIRE) >> other

Mallipohjissa nämä ovat oletusarvoisesti oikein valittuina.

Paikkatietopalvelun tyyppi on pakollinen tieto.

***

### Liitännäisresurssi

Liitännäisresurssi on linkki kuvailtavan palvelun kautta saatavilla olevan aineisto(je)n metatietoihin. 

Helpoimmin liitännäisresurssin lisääminen onnistuu käyttöliittymän oikeasta laidasta: 

1. Valitse Liittyvät resurssit -otsikon alta Lisää-valikosta ``Aineisto``.
1. Valitse avautuvasta ikkunasta haluamasi aineisto klikkaamalla aineiston nimeä. Voit hakea aineistoja yläreunan hakutoiminnolla tai selata lista taulukon alareunan nuolinäppäimillä.
1. Klikkaa ikkunan alareunasta valituksi kohta ``Lisää linkki aineistoon``, jos haluat että aineiston metatietokuvaukseen lisätään linkki tämän palvelun metatietoihin. Tämä ei ole pakollista, mutta tieto on käyttäjälle helpommin saavutettavissa.
1. Klikkaa ``Aineisto``. Nyt linkki aineiston metatietoihin näkyy käyttöliittymässä kohdassa ``Liitännäisresurssi (operatesOn)`` >> "Palveluun liittyvät tietoaineistot". 

Vähintään yksi liitännäisresurssi on pakollinen tieto. Jos palvelu tarjoaa myös muiden tuottamia aineistoja, suosittelemme linkittämään niidenkin metatietoihin, mikäli ne ovat saatavilla. 

***

### Avainsanat

Avainsanat on tallennettu eri asiasanastoihin. Klikkaa asiasanaston kohdalla ``Hae avainsanoja`` ja valitse pudotusvalikosta sopiva vaihtoehto. Jos asiasanastoja puuttuu, löydät ne JHS-näkymästä, johon pääset klikkaamalla sivun oikeassa yläkulmassa olevan silmäpainikkeen kautta avautuvasta pudotusvalikosta "Kaikki JHS158/ISO19139 -elementit. Avautuvan sivun puolivälissä on painike ``Lisää asiasanastosta``. Jos sopivaa asiasanastoa ei löydy, ota yhteyttä [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi).

* Jos olet päivittämässä ennen kesäkuuta 2022 luodulle pohjalle laadittua metatietoa, lisää asiasanastosta hallinnolliset yksiköt ja siitä  esim. kunnan nimi 
* Jos Gemet – Inspire themes, version 1.0 puuttuu, lisää myös se. Ei ole pakollinen ei-inspire aineistoille, mutta puuttuminen aiheuttaa virheen validoinnissa. Poista mahdollinen vanha versio Gemet INSPIRE-themes sanastosta ja vie asiasanat uusimpaan.
* Lisää myös Paikkatietohakemiston asiasanasto, jos se puuttuu.

Pakolliset ja suositellut avainsanat asiasanastoittain:

#### Paikkatietopalvelut

Valitse sopivin vaihtoehto. Suosittelemme käyttämään seuraavia avainsanoja:
* Katselupalvelu: ``Karttakuvapalvelu``
* Latauspalvelu >> WFS: ``Tietokohdepalvelu``
* Latauspalvelu >> ATOM-syöte: ``Tietotuotepalvelu``
* Paikkatietopalvelu >> Karttapalvelu: ``Käyttöliittymäpalvelut``

Yllä mainitut avainsanat on oletusarvoisesti valittuna mallipohjissa. Kaikki vaihtoehdot ovat luettavissa [komission sivuilla](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory). Suomenkielisen listan saat näkyviin valitsemalla oikeasta yläkulmassa "suomi (fi)".

Tämä avainsana on pakollinen. 

#### INSPIRE Service taxonomy

Valitse yksi avainsana. Suosittelemme käyttämään seuraavia avainsanoja:
* Katselupalvelu: ``infoMapAccessService``
* Latauspalvelu >> WFS: ``infoFeatureAccessService``
* Latauspalvelu >> ATOM-syöte: ``infoProductAccessService``
* Paikkatietopalvelu >> Karttapalvelu: ``humanInteractionService``

Avainsanan on oltava vastaava kuin Paikkatietopalvelu-avainsana (ks. edellinen kohta). Vastaavan ``INSPIRE Service Taxonomy``-avainsanan saat klikkaamalla kyseistä Paikkatietopalvelu-avainsanaa [komission sivuilla](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory). ``INSPIRE Service Taxonomy`` on avautuvan verkkosivun URL-osoitteen viimeinen sana. 

Esimerkki:
* Kuvattava palvelu: katselupalvelu
* Paikkatietopalvelu-avainsana: Karttakuvapalvelu
* Linkki komission sivulla: https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory/infoMapAccessService
* INSPIRE Service Taxonomy -avainsana: infoMapAccessService

Tämä avainsana on pakollinen. 

#### GEMET - INSPIRE themes, version 1.0

Valitse palvelua parhaiten kuvaava INSPIRE-teema. INSPIRE-teemat on kuvattu [kansallisessa aineistoluettelossa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/kansallinen-aineistoluettelo). Huom! Kaavat kuuluvat Maankäyttö-teemaan.

Suosittelemme valitsemaan ainoastaan yhden teeman, joka on vastaava kuin palvelussa tarjolla olevien aineistojen teema Kansallisessa aineistoluettelossa. Tämä helpottaa huomattavasti INSPIRE-seurantaa ja -raportointia, kun aineisto näkyy teemajaotelluissa listauksissa vain kerran. 

#### Alueellinen laajuus 

Valitse _kansallinen_ tai _alueellinen_. Kansallinen aineisto kattaa koko Suomen alueen. Alueellinen aineisto kattaa pienemmän alueen, kuten kunnan tai maakunnan alueen. Voit halutessasi valita myös muita avainsanoja tästä asiasanastosta.  

#### Paikkatietohakemiston asiasanasto

Valitse ``avoindata.fi``, jos palvelu ja vähintään yksi palvelussa tarjolla olevista aineistoista on avoimesti saatavilla ja käytettävissä avoimen datan lisensseillä. Palvelu on avoin, mikäli siihen ei liity saatavuusehtoja ja siihen sekä sieltä saatavilla olevaan dataan (esim. WMS-palvelusta saatavilla oleva GeoTiff:in osalta) sovelletaan avoimen datan lisenssiä. Suosittelemme tällöin käyttämään avoimille palveluille [Nimeä 4.0 Kansainvälinen (CC BY 4.0) -lisenssiä](https://creativecommons.org/licenses/by/4.0/deed.fi), joka mahdollistaa myös kaupallista käyttöä tai vastaavia käyttöehtoja.

Valitse ``Ei-Inspire``, jos paikkatietopalvelu ei tarjoa tai hyödynnä INSPIRE-teemoihin kuuluvia aineistoja ja siten ei kuulu INSPIRE-direktiivin piiriin. 

Suosittelemme lisäämään myös muita soveltuvia [Paikkatietohakemiston asiasanaston](https://www.paikkatietohakemisto.fi/asiasanasto/) avainsanoja. Jos et löydä sopivaa avainsanaa, pyydä lisäämään se vaihtoehtoihin lähettämällä sähköpostia osoitteeseen [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi).

#### Hallinnolliset yksiköt

Valitse Suomi, maakunnan nimi (esimerkiksi Etelä-Pohjanmaa) tai kunnan nimi (esimerkiksi Joensuu).

#### Muut asiasanastot
Paikkatietohakemistossa on käytettävissä myös muita asiasanastoja. Löydät ne JHS-näkymästä, johon pääset klikkaamalla sivun oikeassa yläkulmassa olevan silmäpainikkeen kautta avautuvasta pudotusvalikosta ``Kaikki JHS158/ISO19139 -elementit``. Avautuvan sivun puolivälissä on painike ``Lisää asiasanastosta``. Jos sopivaa asiasanastoa ei löydy, ota yhteyttä [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi).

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

Palvelulle on aina määriteltävä luontipäivä, viimeisin päivitysajankohta tai julkaisupäivä. Tämä tieto määritellään **Päiväys**-kentässä.  

1. Valitse alasvetovalikosta päiväyksen tyyppi: julkaisu / luonti / päivitys.
1. Kirjoita päivämäärä pp.kk.vvvv -muodossa päivämääräkenttään tai valitse päivä kalenterista.

Voit lisätä toisen päiväyksen klikkaamalla ``+ Aikaviite`` -painiketta. Samaa tyyppiä olevia päivämääriä ei saa olla useita.

Päiväys on pakollinen tieto.

Päivämäärän lisäksi voit määritellä **ajallisen kattavuuden**. Se kertoo , miltä ajanjaksolta aineiston tiedot ovat. Ajallinen kattavuus määritellään alku- ja loppupäivämääränä. Voit lisätä useamman ajallisen kattavuuden ``+ Ajallinen kattavuus``-painikkeella. 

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

Huom! Jos metatietodokumenttisi on monikielinen, ei elementtiryhmän tietojen muokkaaminen onnistu INSPIRE-näkymässä. Klikkaa oikean yläkulman silmäkuvaketta ja siirry JHS158 -näkymään. Laatu-välilehdellä pääset muokkaamaan tietoja.

***

### Käytön ja saatavuuden rajoitteet

Käytön ja saatavuuden rajoitteet koostuvat resurssin rajoitustiedoista, joita ovat saatavuuden rajoitteet ja käyttörajoitteet. 

Huom! Rajoitustietojen esittämistapa on muuttunut keväällä 2020. Jos olet päivittänyt näitä tietoja ennen sitä, poista ensin olemassa olevat rajoitustiedot painamalla ``Poista kaikki rajoitustiedot`` -painiketta. Jos haluat säilyttää vanhat tiedot, voit katsoa [videolta](https://youtu.be/EEcL4KtTNok), miten saat tiedot tallennettua uusien vaatimusten mukaisesti. Helpoin tapa saada rajoitteet korjattua on poistaa kaikki nykyiset rajoitteet ja valita sen jälkeen alasvetovalikoista sopivimmat vaihtoehdot.

**Saatavuuden rajoitteet** kertovat, onko aineisto julkista saatavuutta rajoitettu.

1. Klikkaa ``+ Saatavuuden rajoitteet`` -painiketta.
1. Klikkaa tekstikenttää ja valitse sopiva vaihtoehto pudotusvalikosta.

Suosittelemme valitsemaan ``Julkista saatavuutta ei ole rajoitettu``, vaikka palvelun käyttö vaatisi tunnistautumisen ja olisi maksullista.

**Käyttörajoitteet** kertovat, onko aineiston käyttöä rajoitettu esimerkiksi lisenssiehdoilla tai muilla sopimuksilla.

1. Klikkaa ``+ Saatavuuden rajoitteet`` -painiketta.
1. Klikkaa tekstikenttää ja valitse sopiva vaihtoehto pudotusvalikosta.

Jos palvelu ja vähintään yksi palvelussa tarjolla olevista aineistoista avoimesti saatavilla ja käytettävissä avoimen datan lisensseillä, suosittelemme valitsemaan käyttörajoitukseksi [Nimeä 4.0 Kansainvälinen (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.fi) -lisenssin tai [CC0 1.0 Yleismaailmallinen (CC0 1.0)](https://creativecommons.org/publicdomain/zero/1.0/deed.fi) -lisenssin [JHS 189 Avoimen tiedon käyttölupa](https://www.suomidigi.fi/ohjeet-ja-tuki/jhs-suositukset/jhs-189-avoimen-tietoaineiston-kayttolupa) -suosituksen mukaisesti.

Jos mikään annetuista käyttövaihtoehdoista ei sovellu aineistolle, lähetä pyyntö käyttörajoitteen lisäämisestä sähköpostitse Maanmittauslaitokselle osoitteeseen [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi). Kerro sähköpostissa, minkä tekstin haluat lisättäväksi vaihtoehtoihin ja mistä www-osoitteesta käyttöehdot löytyvät julkisesti saatavilla, niin lisäämme ne valikkoon.

***

### Vastuuorganisaatio

Vastuuorganisaatio on palvelun luomisesta, hallinnasta, ylläpidosta tai jakelusta vastaava organisaatio.

Määrittele seuraavat tiedot:

* **Organisaation nimi:** Suosi koko organisaation virallista nimeä, kuten esimerkiksi "Maanmittauslaitos" tai "Joensuun kaupunki". Älä lisää tähän vastuuhenkilön tai yksikön nimeä ja vältä lyhenteitä. Mieti voisiko nimeä lyhentää, jos siinä jo lukee myös esim. yksikön nimi.
* **Sähköposti:** Suosi organisaation yleistä sähköpostiosoitetta. Emme suosittele henkilökohtaisia sähköpostiosoitteita, koska ne eivät pysy ajan tasalla esimerkiksi henkilövaihdosten myötä.
* **Rooli:** Suosittelemme valitsemaan rooliksi ``omistaja``, joka on mallipohjassa oletusarvoisesti. Voit myös valita toisen roolin, jos se tuntuu sopivammalta.

Vastuuorganisaatio on pakollinen tieto. Voit lisätä useamman vastuuorganisaation ``+``-painikkeella.

**Huom!** Muistathan täyttää myös metatiedon yhteystahon tiedot.

***

#### Metatiedon tiedot

Metatiedon tiedot antavat tietoa metatietodokumentista, jota olet juuri laatimassa.

Metatiedon yhteystaho on organisaatio, joka on vastuussa metatietodokumentin laatimisesta ja päivittämisestä. Määrittele yhteystaholle seuraavat tiedot:

* **Organisaation nimi:** Suosi koko organisaation virallista nimeä, kuten esimerkiksi "Maanmittauslaitos" tai "Joensuun kaupunki". Älä lisää tähän vastuuhenkilön tai yksikön nimeä ja vältä lyhenteitä. Mieti voisiko nimeä lyhentää, jos siinä jo lukee myös esim. yksikön nimi.
* **Sähköposti:** Suosi organisaation yleistä sähköpostiosoitetta. Emme suosittele henkilökohtaisia sähköpostiosoitteita, koska ne eivät pysy ajan tasalla esimerkiksi henkilövaihdosten myötä.
* **Rooli:** Roolin on oltava aina ``yhteystaho`` (pointOfContact). Se on mallipohjassa oletusarvoisesti.

**Huom!** Muistathan täyttää myös vastuuorganisaation tiedot.

**Päiväys** on viimeisin ajankohta, jolloin metatietodokumenttia on päivitetty. Paikkatietohakemisto päivittää sen automaattisesti.

**Metatiedon** kieli on kieli, jolla metatietodokumentti on laadittu. ``Aineiston metatiedot (mallipohja)`` -mallipohjassa se on oletusarvoisesti suomi ("fin"). Voit tarvittaessa vaihtaa kieleksi ruotsin ``swe`` tai englannin ``eng``. Jos haluat laatia metatiedot usealla kielellä, tutustu [erilliseen ohjeeseen](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Lis%C3%A4%C3%A4-toiminnallisuuksia#metatiedot-usealla-kielell%C3%A4).

***

## Tallenna ja julkaise metatiedot

### Tallenna metatiedot

Lopuksi tallenna metatiedot vielä kerran:

Klikkaa sivun oikeassa yläkulmassa toista seuraavista painikkeista:
* Tallenna ja sulje: Poistut muokkaustilasta tallennustilan jälkeen.
* Tallenna metatieto: Voit jatkaa metatietojen muokkausta tallennuksen jälkeen. Jos et halua muuttaa metatiedon päivämäärää, valitse ``Vähäinen muutos`` kohdasta ``Tallenna metatiedot``.

***

### Validoi metatiedot
Tarkista metatietojen oikeellisuus Paikkatietohakemiston validointityökalulla. Kun validoinnissa ei ilmene virheitä, metatiedot ovat INSPIRE-vaatimusten mukaiset. Vaatimusten mukaiset metatiedot löytyvät helpommin ja niistä selviävät käyttäjän kannalta oleelliset tiedot. Katso [validiointiohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Validoi-metatiedot) ja [aineistometatietojen validoinnin tulkintaohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Aineistojen-validoinnin-tulokset).

***

### Julkaise metatiedot

Tallennuksen jälkeen julkaise metatiedot:
1. Poistu muokkaustilasta klikkaamalla ``Tallenna ja sulje``.
1. Paikkatietohakemistoon avautuu sivu, jolla on kyseiset metatiedot. Pääset samalla sivulle klikkaamalla metatietodokumentin nimeä metatietolistauksessa hakusivulla tai editorin etusivulla.
1. Klikkaa ``Hallinnoi metatietoja`` ja valitse ``Julkaise``.

Nyt metatietodokumentti näkyy julkisena kaikille ja se voidaan hakurajapintapalvelun (CSW) avulla julkaista muissa [tiedonhakupalveluissa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/tiedonhakupalvelut), kuten [Paikkatietoikkunassa](http://www.paikkatietoikkuna.fi).

Jos haluat perua metatietodokumentin julkaisun, valitse viimeisessä vaiheessa ``Julkaise`` sijaan ``Peru julkaisu``.

***

## Metatiedot muilla kielillä

Siirry muokkausnäkymässä metatietodokumentin loppuun.
Klikkaa plus-painiketta ``Vaihtoehtoinen kieli metatiedoille`` -tekstin vieressä.
  
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/vaihtoehtoinenKieli.PNG">  
  
Paina ``+``-nappia, ja syötä haluamasi lisäkieli ``Kielikoodi``-kenttään alle avautuvassa näkymässä (voit jättää Merkistökoodaus-kentän tyhjäksi). Ala kirjoittaa hakukenttään kielen nimeä englanniksi, jolloin kenttään avautuu pudotusvalikko, josta voit valita kielen. Jos haluat lisätä useampia kieliä, paina alla olevaa ``+``-nappia. Uudet kieliominaisuudet tulevat näkyviin, kun tallennat muutokset.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/useampiLisakieli.PNG">  

Tallennuksen jälkeen metatietopohjaan päivittyy lisäkentät valituille kielille. Voit vaihtaa kielinäkymää valitsemalla yksi/kaikki.

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/multilang.PNG"> 

Tallenna metatiedot. Tekstikenttiin tulee vaihtoehtoiset tekstikentät valitsemillasi kielillä.