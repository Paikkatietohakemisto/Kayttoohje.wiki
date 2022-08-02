Oletko päivittämässä INSPIRE-metatietoja [Paikkatietohakemistoon](www.paikkatietohakemisto.fi)? Tässä ohjeessa kerromme, mitä puutteita metatiedoissa useimmiten on. Käy tarkistuslista läpi oman organisaatiosi metatietojen osalta ja täydennä tai korjaa niitä tarvittaessa. Alla luetellut tiedot näkyvät, kun laitat metatietosi muokkaustilaan. Yksityiskohtaisemmat ohjeet löytyvät sivuilta [Laadi aineiston metatiedot](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-aineiston-metatiedot) ja [Laadi palvelun metatiedot](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-palvelun-metatiedot).

Muistathan pitää mielessä myös käyttäjän näkökulman! Mitä asioita käyttäjä haluaisi tietää organisaationne aineistoista tai palveluista? Mitkä linkit auttaisivat käyttäjää löytämään paremmin tarvitsemansa tiedot ja palvelut mahdollisimman helposti ja luotettavasti? 

## 1. Aineiston metatiedot

## Aineiston nimi 

Tarkista, että nimessä ei ole kirjoitusvirheitä tai ylimääräisiä tietoa, kuten viittauksia päivämääriin. Harkitse myös, voisiko aineisto nimi olla vastaava kuin [kansallisessa aineistoluettelossa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/kansallinen-aineistoluettelo). 

## Aineisto: Resurssin tiivistelmä

Tarkista, että tiedot ovat ajan tasalla.

## Aineisto: Resurssin tyyppi

Tarkista, että tyyppinä on 'Tietoaineisto'

## Aineisto: Resurssin osoite

Tarkista linkit. Korjaa ja täydennä tarvittaessa. Voit halutessasi lisätä useamman linkin helpottaaksesi, että asiakas löytää tarvitsemansa tiedon tai palvelun. 

Kirjoita mahdollinen linkki aineistoa tarjoavaan rajapintapalveluun Get Capabilities muodossa tarvittaessa lisäämällä ?request=GetCapabilities&service=WMS tai ?request=GetCapabilities&service=WFS osoitteen perään. Tarkenna valitsemalla Suositellut arvot-alasvetolaatikosta sopivin vaihtoehto, esim. WMS-palvelun osalta 'WMS-palvelu', WFS-palvelun osalta 'WFS-palvelu', INSPIRE-ATOM-syötteen osalta 'INSPIRE-ATOM' tai karttapalvelun tai muun verkkopalvelun osoitteen osalta 'URL-osoite'.

Voit myös lisätä linkin palveluun, josta ko. aineisto on saatavilla, vaikka palvelu ei ole oman organisaatiosi ylläpidossa, esimerkiksi opiskelijoille suunnattu Paituli-palvelu.

## Aineisto: Tunniste

Pakollinen tieto. Tiedon tulisi olla muodossa http://paikkatiedot.fi/so/1000000 tai 100000. Jos tarvitset tunnisteen aineistoille, laita viesti osoitteeseen inspire@maanmittauslaitos.fi.

## Aineisto: Resurssin kieli

Pakollinen tieto. Suomenkielisten metatietojen arvo on 'fin'. Kaksikielisten esim. 'fin' ja 'swe'

## Aineisto: Sijainnin esitystapa

Tämä on uusi metatietoelementti. Valitse sopiva vaihtoehto alasvetovalikosta. Voit valita useamman vaihtoehdon. 

## Aineisto: Koodaus

Tämä on uusi metatietoelementti. Valitse sopiva vaihtoehto alasvetovalikosta. Voit valita useamman vaihtoehdon. Älä syötä käsin tietoa versiosta tai käytetystä spesifikaatiosta.

## Aineisto: Koordinaattijärjestelmä

Tämä on uusi metatietoelementti. Valitse sopiva vaihtoehto alasvetovalikosta. Voit valita useamman vaihtoehdon. 

## Aineisto: Avainsanat

Tarkista, että aineistolle on määritelty seuraavat avainsanat: 

* INSPIRE-teema: Paikollinen tieto. Valitse GEMET - INSPIRE themes, version 1.0 -asiasanastosta avainsana, jo(t)ka parhaiten vastaa(vat) aineiston teemaa kansallisessa aineistoluettelossa. Käytä apuna [kansallista aineistoluetteloa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/kansallinen-aineistoluettelo). Huom! Kaavat kuuluvat Maankäyttö-teemaan. 

* Alueellinen/Kansallinen: Pakollinen tieto. Valitse Alueellinen laajuus -asiasanastosta 'Kansallinen' koko Suomea kattaville aineistoille ja 'Alueellinen' muille aineistoille.

* Ei-Inspire: Valitse tämä avainsana Paikkatietohakemiston asiasanastosta, jos kyseessä ei ole INSPIREn piiriin kuuluva aineisto. Katso [kuntien INSPIRE-velvoitteet](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/inspire-velvoitetulle#kunnat).

* Avoindata.fi: Valitse tämä avainsana Paikkatietohakemiston asiasanastosta, jos kyseessä on avoin aineisto. Aineisto on avointa, mikäli siihen ei liity saatavuusehtoja ja siihen sovelletaan avoimen datan lisenssiä kuten CC BY 4.0, joka mahdollistaa myös kaupallista käyttöä.

* Kunnan nimi: Jos kyseessä on kunnan tarjoama aineisto, valitse Hallinnolliset yksiköt -asiasanastosta kunnan nimi. 

Lisäksi suosituksena on käyttää muita Paikkatietohakemiston asiasanaston avainsanoja tarpeen mukaan. Jos sopivaa avainsanaa ei löydy, pyydä lisäämään se lähettämällä sähköpostia osoitteeseen metatieto@maanmittauslaitos.fi. 

Saat lisättyä puuttuvia asiasanastoja JHS-näkymässä silmän kuvasta oikeassa yläkulmassa.

## Aineisto: Maantieteellinen kattavuus (koordinaatit)

Lisää tarvittaessa aineiston maantieteellinen kattavuus. 

## Aineisto: Aikaviite
Tarkista, että aineistolla on päiväys, joka on pakollinen tieto. Aineistolla tulee olla luonti, julkaisu tai päivityspäivämäärä. Samaa tyyppiä olevia päivämääriä ei saa olla useita.

## Aineisto: Historiatiedot

Tarkista, että tämä pakollinen tieto löytyy. Tarvittaessa voit kopioida osan resurssin tiivistelmän tiedoista tänne. 

## Aineisto: Sääntöjenmukaisuus

Tarkista onko sääntöjenmukaisuustieto olemassa ja ajan tasalla INSPIRE-aineisojen osalta.

Teknisen määrittelyn otsikko tulisi olla: 'KOMISSION ASETUS (EU) N:o 1089/2010, annettu 23 päivänä marraskuuta 2010, Euroopan parlamentin ja neuvoston direktiivin 2007/2/EY täytäntöönpanosta paikkatietoaineistojen ja -palvelujen yhteentoimivuuden osalta'

Teknisen määrittelyn URL tulisi olla: 'http://data.europa.eu/eli/reg/2010/1089'

Päivämäärän tulisi olla: '08.12.2010'

Selitys tulisi olla 'Aineisto ei ole INSPIRE-tietotuotemäärittelyn mukainen' tai 'Aineisto on INSPIRE-tietotuotemäärittelyn mukainen'

Sääntöjenmukainen tulisi olla 'Sääntöjenmukainen' tai 'Ei sääntöjenmukainen'

## Aineisto: Saatavuus- ja käyttörajoitteet

Rajoitteiden ilmoittamistapa on muuttunut keväällä 2020. Helpoin tapa saada rajoitteet korjattua on poistaa kaikki nykyiset rajoitteet ja valita sen jälkeen alasvetovalikosta sopivimmat vaihtoehdot.

Jos on tarpeen säilyttää jokin olemassa oleva tieto, katso tästä [videosta](https://www.youtube.com/watch?v=EEcL4KtTNok), miten saat päivitettyä ko. tiedot uusien vaatimusten mukaisiksi. 

Jos mikään annetuista käyttövaihtoehdoista ei sovellu aineistolle, lähetä pyyntö käyttörajoitteen lisäämisestä sähköpostitse Maanmittauslaitokselle osoitteeseen metatieto@maanmittauslaitos.fi. Kerro sähköpostissa, minkä tekstin haluat lisättäväksi vaihtoehtoihin ja mistä www-osoitteesta käyttöehdot löytyvät. Käyttäjä ei voi itse lisätä linkkiä. 

## Aineisto: Vastuuorganisaation nimi ja rooli

Tee seuraavat tarkistukset:
* Tarkista vastuuorganisaation nimi ja mieti voisiko sitä lyhentää. 
* Tarkista, että sähköpostiosoite on ajan tasalla ja ei henkilöriippuvainen.
* Tarkista, että vastuuorganisaation rooli on sopiva, esimerkiksi ’yhteystaho’ (pointOfContact).  

## Aineisto: Metatiedoista vastaava organisaatio

Tee seuraavat tarkistukset:
* Tarkista vastuuorganisaation nimi ja mieti voisiko sitä lyhentää. 
* Tarkista, että sähköpostiosoite on ajan tasalla ja ei henkilöriippuvainen.
* Tarkista, että yhden vastuuorganisaation rooli on ’yhteystaho’ (pointOfContact).

## 2. Palvelun metatiedot

## Palvelun nimi

Tarkista, että nimessä ei ole kirjoitusvirheitä tai ylimääräisiä tietoa, kuten viittauksia päivämääriin.

## Palvelu: Resurssin tiivistelmä

Tarkista, että tiedot ovat ajan tasalla.

## Palvelu: Resurssin tyyppi

Tarkista, että se on 'Palvelu'

## Palvelu: Resurssin osoite

Tarkista linkki. Linkki on yleensä rajapintapalvelun (esim. WMS) osoite Get Capabilities muodossa. tarvittaessa lisäämällä ?request=GetCapabilities&service=WMS tai ?request=GetCapabilities&service=WFS osoitteen perään. Tarkenna valitsemalla Suositellut arvot-alasvetolaatikosta sopivin vaihtoehto, esim. WMS-palvelun osalta 'WMS-palvelu', WFS-palvelun osalta 'WFS-palvelu', INSPIRE-ATOM-syötteen osalta 'INSPIRE-ATOM' tai karttapalvelun tai muun verkkopalvelun osoitteen osalta 'URL-osoite'.

## Palvelu: Palvelutyyppi

Pakollinen tieto. Valitse sopiva palvelutyyppi. Esimerkiksi 'INSPIRE katselupalvelu' (WMS, WMTS), 'INSPIRE latauspauspalvelu' (WFS, INSPIRE ATOM) tai 'INSPIRE Muu palvelu' (Karttapalvelu, joka esittää tai tarjoaa INSPIRE-aineistoja). 

## Palvelu: Liitännäisresurssi (operatesOn)

Paikollinen tieto. Tarkista, että palvelumetatiedolle on lisätty linkit niiden aineistojen aineistometatiedoille, joka palvelu tarjoaa. Liitännäisresursseja saa lisättyä helpoiten oikealla Lisää resurssit ikkunassa Lisää>Aineistot kirjoittamalla liitettävän aineiston nimen, valitsemalla sen ja klikkaamalla Aineistot-nappia lopuksi.

## Palvelu: Avainsanat

Tarkista, että palvelulle on määritelty seuraavat avainsanat: 

* INSPIRE Service taxonomy: Pakollinen tieto. Valitse yksi avainsana [INSPIRE Service taxonomy asiasanastosta](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory). Valitse WMS-palvelun osalta infoMapAccessService, INSPIRE Atom-syötteen osalta infoProductAccessService, WFS-palvelu osalta infoFeatureAccessService ja karttapalvelun osalta humanInteractionService. 

* Paikkatietopalvelut: Valitse sopivin vaihtoehto Paikkatietopalvelut -asiasanastosta, jonka arvot saat esiin valitsemalla suomenkielinen versio [INSPIRE Service taxonomy asiasanastosta](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory) oikeassa yläkulmassa. Valitse esimerkiksi WMS-palvelun osalta Karttakuvapalvelu, INSPIRE Atom-syötteen osalta Tietotuotepalvelu, WFS-palvelun osalta Tietokohdepalvelu ja karttapalvelun osalta Käyttöliittymäpalvelut.

* INSPIRE-teema: Pakollinen tieto. Valitse GEMET - INSPIRE themes, version 1.0 -asiasanastosta avainsana, kertoen, minkä INSPRIE-teemojen aineistot ovat saatavilla palvelusta, mikäli palvelu tarjoaa sellaisia. Käytä apuna [kansallista aineistoluetteloa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/kansallinen-aineistoluettelo). Huom! Kaavat kuuluvat Maankäyttö-teemaan. 

* Ei-Inspire: Valitse tämä avainsana Paikkatietohakemiston asiasanastosta, jos palvelu ei tarjoa INSPIRE:n piiriin kuuluvia aineistoja. 

* Avoindata.fi: Valitse tämä avainsana palvelulle, jos kyseessä on avoin palvelu. Palvelu on avoin, mikäli siihen ei liity saatavuusehtoja ja siihen sekä sieltä saatavilla olevaan dataan (esim. WMS-palvelusta saatavilla oleva GeoTiff:in osalta) sovelletaan avoimen datan lisenssiä kuten CC BY 4.0, joka mahdollistaa myös kaupallista käyttöä.

* Kunnan nimi: Jos kyseessä on kunnan tarjoama palvelu, valitse Hallinnolliset yksiköt -asiasanastosta kunnan nimi. 

Lisäksi suosituksena on käyttää muita Paikkatietohakemiston asiasanaston avainsanoja tarpeen mukaan. Jos sopivaa avainsanaa ei löydy, pyydä lisäämään se lähettämällä sähköpostia osoitteeseen metatieto@maanmittauslaitos.fi. 

Saat lisättyä puuttuvia asiasanastoja JHS-näkymässä silmän kuvasta oikeassa yläkulmassa.

## Palvelu: Maantieteellinen kattavuus (koordinaatit)

Tarkista, että tämä tieto löytyy. Jos olet kunnan edustaja riittää, että valitset Hallinnolliset yksiköt -asiasanastosta kunnan nimi avainsanaksi. Koordinaatit päivittyvät valinnan mukaiseksi seuraavassa Paikkatietohakemiston versionpäivityksessä. 

## Palvelu: Aikaviite
Tarkista, että palvelulla on päiväys, joka on pakollinen tieto. Palvelulla tulee olla luonti, julkaisu tai päivityspäivämäärä. Samaa tyyppiä olevia päivämääriä ei saa olla useita.

## Palvelu: Saatavuus- ja käyttörajoitteet

Rajoitteiden ilmoittamistapa on muuttunut keväällä 2020. Helpoin tapa saada rajoitteet korjattua on poistaa kaikki nykyiset rajoitteet ja valita sen jälkeen alasvetovalikoista sopivimmat vaihtoehdot.

Jos on tarpeen säilyttää jokin olemassa oleva tieto, katso tästä [videosta](https://www.youtube.com/watch?v=EEcL4KtTNok), miten saat päivitettyä ko. tiedot uusien vaatimusten mukaisiksi. 

Jos mikään annetuista käyttövaihtoehdoista ei sovellu aineistolle, lähetä pyyntö käyttörajoitteen lisäämisestä sähköpostitse Maanmittauslaitokselle osoitteeseen metatieto@maanmittauslaitos.fi. Kerro sähköpostissa, minkä tekstin haluat lisättäväksi vaihtoehtoihin ja mistä www-osoitteesta käyttöehdot löytyvät. Käyttäjä ei voi itse lisätä linkkiä. 

## Palvelu: Vastuuorganisaation nimi ja rooli

Tee seuraavat tarkistukset:
* Tarkista vastuuorganisaation nimi ja mieti voisiko sitä lyhentää. 
* Tarkista, että sähköpostiosoite on ajan tasalla ja ei henkilöriippuvainen.
* Tarkista, että vastuuorganisaation rooli on sopiva, esimerkiksi ’yhteystaho’ (pointOfContact). 

## Palvelu: Metatiedoista vastaava organisaatio

Tee seuraavat tarkistukset:
* Tarkista vastuuorganisaation nimi ja mieti voisiko sitä lyhentää. 
* Tarkista, että sähköpostiosoite on ajan tasalla ja ei henkilöriippuvainen.
* Tarkista, että yhden vastuuorganisaation rooli on ’yhteystaho’ (pointOfContact).
