## Sisällysluettelo

1. [Luo uusi metatietodokumentti](#luo-uusi-metatietodokumentti)
1. [Muokkaa olemassaolevaa metatietodokumenttia](#muokkaa-olemassaolevaa-metatietodokumenttia)
1. [Täytä metatiedot](#täytä-metatiedot)
   * [Yksilöiminen](#yksilöiminen)
   * [Luokittelu](#luokittelu)
   * [Avainsanat](#avainsanat)
   * [Maantieteellinen kattavuus](#maantieteellinen-kattavuus)
   * [Aikaviite](#aikaviite)
   * [Laatu](#laatu)
   * [Sääntöjenmukaisuus](#sääntojenmukaisuus)
   * [Saatavuus- ja käyttörajoitteet](#saatavuus--ja-käyttörajoitteet)
   * [Vastuuorganisaatio](#vastuuorganisaatio)
   * [Metatiedon metatiedot](#metatiedon-metatiedot)
1. [Tallenna ja julkaise metatiedot](#tallenna-ja-julkaise-metatiedot)

***

## Luo uusi metatietodokumentti

Klikkaa Paikkatietohakemiston etusivun ylälaidassa Metatiedon laatijalle -valikosta Uusi metatieto.

Valitse parhaiten palveluusi sopiva metatietopohja vasemmassa laidassa olevan Palvelu-symbolin alta:
* INSPIRE-katselupalvelu: Valitse "INSPIRE - metatiedot WMS-palvelulle".
* INSPIRE-latauspalvelu: Valitse "INSPIRE - metatiedot WFS-palvelulle" tai "INSPIRE - metatiedot Atom-syötteelle".
* Muu paikkatietopalvelu: Valitse "Paikkatietopalvelun metatiedot". 
> INSPIRE-paikkatietopalvelu täyttää seuraavat ehdot:
> * Julkinen ja yleishyödyllinen palvelu
> * Sisältää INSPIRE-aineistoja
> * Ei ole INSPIRE-rajapintapalvelu, vaan esimerkiksi karttapalvelu

Jos haluat laatia palvelun metatiedot ruotsiksi, valitse "INSPIRE - metadata för geodatatjänster".

Klikkaa Uusi metatietodokumentti ja [täytä metatiedot](#täytä-metatiedot). Lopuksi [tallenna ja julkaise](#tallenna-ja-julkaise-metatiedot) metatietodokumentti.

***

## Muokkaa olemassaolevaa metatietodokumenttia

Klikkaa Paikkatietohakemiston etusivun ylälaidassa Metatiedon laatijalle -valikosta Muokkaa metatietoja.

Valitse listalta metatietodokumentti, jota haluat muokata. Löydät sen käyttämällä hakutyökaluja:
* Vain itse tallentamasi metatietodokumentit: Klikkaa "Vain käyttäjän omat metatiedot" vieressä olevaa valintaruutua ja paina suurennuslasia.
* Vapaa tekstihaku: Kirjoita hakukenttään hakusana ja paina suurennuslasia.
* Haku hakuehdoilla: Valitse vasemmasta sarakkeesta sopivat hakuehdot.

Klikkaa dokumentin nimen oikealla puolella olevaa kynäkuvaketta ja [täytä metatiedot](#täytä-metatiedot). Lopuksi [tallenna ja julkaise](#tallenna-ja-julkaise-metatiedot) metatietodokumentti.

***

## Täytä metatiedot

Metatietodokumentti koostuu useista eri metatietoelementeistä. Alla on kuvattu metatietoelementit, jotka palveluille on INSPIRE-vaatimusten mukaisesti tallennettava.

Tarkemmin INSPIRE-direktiivin metatietoelementit on kuvattu [JHS 158 -suosituksen "Paikkatiedon metatiedot"](http://www.jhs-suositukset.fi/suomi/jhs158) liitteessä 4. Jos haluat käyttää muita metatietoelementtejä, voit vaihtaa JHS 158 -näkymään oikean yläkulman silmäkuvakkeesta.

**Huom!** Metatiedot eivät tallennu automaattisesti, joten muista [tallentaa](#tallenna-ja-julkaise-metatiedot) tekemäsi muutokset lopuksi (ja tasaisin väliajoin). Palvelu myös kirjaa sinut ulos, jos et käytä sitä hetkeen, joten muistathan tallentaa työsi, jos siirryt tekemään jotain muuta.

***

### Yksilöiminen

#### Tiedostotunniste

Paikkatietohakemisto luo uudelle metatietodokumentille automaattisesti tiedostotunnisteen, joka koostuu numeroista ja kirjaimista.

#### Nimi

Kirjoita tähän paikkatietopalvelun nimi. Se voi olla esimerkiksi "Helsingin kaupungin WMS-palvelu". Kirjoita aineiston nimi sillä kielellä, jolla olet laatimassa metatietoja.

Nimi on pakollinen tieto.

#### Tiivistelmä 

Kirjoita tähän ytimekäs ja kuvaileva tiivistelmä palvelun sisällöstä. Kuvaa myös palvelun erotuskyky eli sijainnillinen yksityiskohtaisuus, jos erotuskykyä on rajoitettu.

Jos käytät lyhenteitä nimessä tai tiivistelmässä, muistathan selittää ne tiivistelmässä.

Tiivistelmä on pakollinen tieto.

#### Resurssin tyyppi

Valitse valikosta "palvelu". Palvelujen metatietopohjissa "palvelu" on valittuna automaattisesti.

Resurssin tyyppi on pakollinen tieto.

#### Resurssin osoite 

Resurssin osoite on linkki palveluun. Kirjoita linkki tekstikenttään.

Jos laadit metatietoja ATOM-syötteelle, valitse Suositellut arvot -valikosta "INSPIRE-ATOM". Muiden palveluiden kohdalla voit jättää tämän tyhjäksi.
Paikkatietopalvelujen osalta jätä valitsematta Suositellut arvot.

Resurssin osoite on pakollinen tieto. Voit lisätä useamman linkin "+ Resurssin osoite"-painikkeella.

#### Vertausjärjestelmä
Vertausjärjestelmä määrittelee, missä koordinaattijärjestelmissä palvelu tarjoaa aineistoja. Koordinaattijärjestelmä ei ole  pakollinen tieto palvelulle. Voit lisätä aineistolle yhden tai useita koordinaattijärjestelmiä, jos tieto on mielestäsi oleellinen. Älä poista ko. elementtiä paikkatietopalveluiden osalta.

Klikkaa "+ Koordinaattijärjestelmä".
Valitse aukenevasta listasta koordinaattijärjestelmä.

***

### Luokittelu

#### Paikkatietopalvelun tyyppi

Valitse palvelun tyyppi Suositellut arvot -valikosta.  Paikkatietopalvelujen osalta tyyppi valittuna oikein automaattisesti (other/Muu palvelu).

Palvelutyyppi on pakollinen tieto.

***

### Liitännäisresurssi

Liitännäisresurssi on linkki kuvailtavan palvelun kautta saatavilla olevan aineisto(je)n metatietoihin.
1. Klikkaa "+ Liitännäisresurssi".
2. Sivun oikeaan reunaan ilmestyy Aineistot -luettelo. Klikkaa luettelon yläpuolella olevaa "+ Lisää" -painiketta.
3. Linkki aineiston metatietoihin -ikkuna aukeaa. Etsi haluamasi aineiston metatieto hakutoiminnolla, klikkaa aineiston nimeä luettelosta ja paina alareunasta Aineisto muodostaaksesi linkin. _(Jos haluat päivittää myös kyseisen aineiston metatietoon linkin tähän palveluun, valitse "Lisää linkki aineistoon" ennen kuin painat alareunan Aineisto -painiketta. Tämä ei ole pakollista.)_

Voit lisätä linkin yhden tai useamman aineiston metatietoihin.

Liitännäisresurssi on pakollinen tieto, jos aineistoille on laadittu metatiedot.

***

### Avainsanat

#### Paikkatietopalvelut

Valitse selkokielinen avainsana palvelulle, esimerkiksi WMS-palvelulle "Karttakuvapalvelu", Atom-syötteelle "Tietotuotepalvelu", WFS-palvelulle "Tietokohdepalvelu" ja karttapalvelulle "Käyttöliittymäpalvelut". Vaihtoehdot ["Paikkatietopalvelujen luokittelu"-asiasanastosta](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory). Valitse kieli: suomi(fi)

#### INSPIRE Service taxonomy
Palveluille on valittava paikkatietopalvelun luokka "INSPIRE Service taxonomy"-asiasanastosta. Esimerkiksi WMS-palvelulle luokka on "infoMapAccessService", Atom-syötteelle "infoProductAccessService" ja WFS-palvelulle "infoFeatureAccessService" ja karttapalvelulle "humanIntaractionService". Vaihtoehdot ["Paikkatietopalvelujen luokittelu"-asiasanaston](https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory) URL:ien päässä, esimerkiksi https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceCategory/humanInteractionService

Tämä asiasanasto on pakollinen. 

#### GEMET - INSPIRE themes, version 1.0
Palvelun tarjoamien aineistojen [INSPIRE-teemoja](https://inspire.ec.europa.eu/theme) kuvaava asiasana.

#### Paikkatietohakemiston asiasanasto

Valitse avoindata.fi, jos palvelu ja sieltä tarjolla olevista aineistoista vähintään yksi on avoimesti saatavilla ja käytettävissä avoimen datan lisensseillä. Suosittelemme tällöin käyttämään aineistoille [Nimeä 4.0 Kansainvälinen (CC BY 4.0) -lisenssiä](https://creativecommons.org/licenses/by/4.0/deed.fi) tai vastaavia käyttöehtoja.

Valitse "Ei-Inspire", jos paikkatietopalvelu ei tarjoa tai hyödynnä INSPIRE-teemoihin kuuluvia aineistoja ja siten ei kuulu INSPIRE-direktiivin piiriin.  Tällöin palvelujen metatietoja ei päädy Euroopan Komission INSPIRE-seurantaan.

Voit vapaasti käyttää myös muita [Paikkatietohakemiston asiasanaston](https://www.paikkatietohakemisto.fi/asiasanasto/) avainsanoja.

#### Hallinnolliset yksiköt

Valitse Suomi, maakunnan nimi (esimerkiksi Etelä-Pohjanmaa) tai kunnan nimi (esimerkiksi Joensuu).

***

### Maantieteellinen kattavuus

Maantieteellinen kattavuus määritellään sijaintia rajaavana minimisuorakaiteena. Suorakaide muodostetaan kattavuusalueen eteläisimmän, läntisimmän, pohjoisimman ja itäisimmän koordinaatin perusteella. Tieto tulee tallentaa, jos palvelulla on selkeä sijainnillinen kattavuus.

Voit määritellä maantieteellisen kattavuuden usealla tavalla:
* Kirjoita koordinaatit WGS84-koordinaattijärjestelmässä vähintään kahden desimaalin tarkkuudella.
* Klikkaa "Piirrä kattavuus" ja piirrä kartalle minimisuorakaide maantieteellistä kattavuutta vastaavaan kohtaan.

***

### Aikaviite

Aikaviite on päivämäärä, joka voi olla palvelun julkaisupäivä, viimeisin päivitysajankohta tai luontiajankohta.

Valitse päivämäärälle pudotusvalikosta tyyppi (julkaisu / päivitys / luonti). Merkitse päivämäärä viereiseen kenttään tai valitse se kalenterista, joka aukeaa klikkaamalla kentän oikeassa reunassa olevaa nuolta. Jos haluat lisätä useamman päivämäärän, klikkaa "(plus) Aikaviite". 

Päivämäärä on pakollinen tieto. Voit lisätä useamman päivämäärän "+ Aikaviite"-painikkeella. Useampaa samantyyppistä päivämäärää, esim. päivitys ei saa sisällyttää metatietoon.

Päivämäärän lisäksi voit määritellä ajallisen kattavuuden. Se kertoo , miltä ajanjaksolta palvelun tiedot ovat. Ajallinen kattavuus määritellään alku- ja loppupäivämääränä. Voit lisätä useamman ajallisen kattavuuden "+ Ajallinen kattavuus"-painikkeella.

***

### Sääntöjenmukaisuus

Sääntöjenmukaisuus kertoo, onko palvelu INSPIRE-vaatimusten mukainen. Elementtiryhmä muodostuu neljästa elementistä: otsikosta, päivämäärästä, selitteestä ja sääntöjenmukaisuuden asteesta. 

Otsikko on sen Euroopan komission asetuksen, jossa määritellään INSPIRE-vaatimukset kyseiselle palvelutyypille, nimi. Päivämäärä on asetuksen julkaisupäivämäärä. Otsikko ja päivämäärä ovat metatietopohjissa valmiina ja niitä ei tarvitse muuttaa. 

Sääntöjenmukaisuuden aste kertoo, onko palvelu vaatimusten mukainen, jos sääntöjenmukaisuutta on arvioitu. Valitse sopiva vaihtoehto. Lisäksi selitekenttään tulisi kirjoittaa tekstimuotoinen kuvaus esim. "Palvelu ei ole INSPIREn vaatimusten mukainen". Paikkatietopalvelut -pohjan osalta vaadittavat sääntöjenmukaisuustiedot löytyvät INSPRIE-SDS -välilehdeltä, eikä ko. valintaa tarvitse tehdä.

Sääntöjenmukaisuus on pakollinen tieto.

***

### Saatavuus- ja käyttörajoitteet

#### Saatavuusrajoitteet
Saatavuusrajoitteet kertovat, onko palvelun julkista saatavuutta rajoitettu. 

Klikkaa tekstikenttää ja valitse sopiva vaihtoehto.

####  Käyttörajoitteet
Käyttörajoitteet kertovat, onko palvelun käyttöä rajoitettu esimerkiksi lisenssiehdoilla tai muilla sopimuksilla.

Klikkaa tekstikenttää ja valitse sopiva vaihtoehto. Avointen palveluiden osalta suosittelemme käyttämään CC BY 4.0 ja CC0 1.0 -lisenssejä.

Jos et löydä sopivaa vaihtoehtoa, ota yhteyttä INSPIRE-sihteeristöön metatieto@maanmittauslaitos.fi. Voimme lisätä tarvitsemasi lisenssin tai käyttöehdot vaihtoehtoihin, jos ne ovat julkisesti saatavilla verkkosivuilla. 

#### Oletko tallentanut aikaisemmin käytön ja saatavuuden rajoitteita?

Rajoitteet on kirjattu uudella tavalla keväästä 2020 lähtien. Jos metatietodokumenttiin on tätä ennen tallennettu tietoja rajoitteista, katso tästä [videosta](https://youtu.be/EEcL4KtTNok), miten saat vanhat tiedot rajoitteista talteen ja tiedot tallennettua uusien vaatimusten mukaisesti.

***

### Vastuuorganisaatio

Vastuuorganisaatio on palvelun luomisesta, hallinnasta, ylläpidosta tai jakelusta vastaava organisaatio.

Kerro organisaation nimi, sähköpostiosoite ja rooli. "Omistaja" rooli on valmiiksi ehdolla

Sähköpostiosoitteen olisi hyvä olla organisaation yleinen sähköpostiosoite, ei henkilökohtainen osoite. Tällöin sähköpostiosoite toimii edelleen, vaikka organisaatiossa tapahtuisi henkilövaihdoksia.

Vastuuorganisaatio on pakollinen tieto. Voit lisätä useamman vastuuorganisaation.

***

#### Metatiedon yhteystaho

Metatiedon yhteystaho on palvelun metatiedoista vastaavan organisaatio.

Kerro organisaation nimi, sähköpostiosoite ja rooli.

Sähköpostiosoitteen olisi hyvä olla organisaation yleinen sähköpostiosoite, ei henkilökohtainen osoite. Tällöin sähköpostiosoite toimii edelleen, vaikka organisaatiossa tapahtuisi henkilövaihdoksia.

Metatiedon yhteystahon rooli on oltava "yhteystaho". Metatietopohjiin tämä on tallennettu automaattisesti.

Metatiedon yhteystaho on pakollinen tieto.

#### Metatiedon päivämäärä
Metatiedon päivämäärä on päivämäärä, jolloin metatietoja on viimeksi päivitetty.

Paikkatietohakemisto päivittää päivämäärän automaattisesti, kun tallennat metatietodokumentin.

#### Metatiedon kieli
Metatiedon kieli on kieli, jolla metatietodokumentti on laadittu.

Jos laadit metatiedot suomeksi, arvo on "fin". Metatietopohjissa kieli on oletusarvoisesti suomi lukuun ottamatta ruotsinkielistä metatietopohjaa, jossa kieli on oletusarvoisesti ruotsi ("swe").

Voit myös valita useamman kielen, jos haluat laatia metatiedot monikielisesti ( [katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Lisää-toiminnallisuuksia#metatiedot-usealla-kielellä) ). 

Tieto on pakollinen.

***

## Tallenna ja julkaise metatiedot

### Tallenna metatiedot

Lopuksi tallenna metatiedot vielä kerran:

Klikkaa sivun oikeassa yläkulmassa toista seuraavista painikkeista:
* Tallenna ja sulje: Poistut muokkaustilasta tallennustilan jälkeen.
* Tallenna metatieto: Voit jatkaa metatietojen muokkausta tallennuksen jälkeen. Jos et halua muuttaa [metatiedon päivämäärää](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatietojen-laatiminen-palvelulle#metatiedon-päivämäärä), valitse "Pieni muutos".

### Julkaise metatiedot

Tallennuksen jälkeen julkaise metatiedot:
1. Poistu muokkaustilasta klikkaamalla "Tallenna ja sulje".
1. Paikkatietohakemistoon aukeaa sivu, jolla on kyseiset metatiedot. Pääset samalla sivulle klikkaamalla metatietodokumentin nimeä metatietolistauksessa hakusivulla tai editorin etusivulla.
1. Klikkaa "Hallinnoi metatietoja" ja valitse "Julkaise".

Nyt metatietodokumentti näkyy julkisena kaikille ja se voidaan hakurajapintapalvelun (CSW) avulla julkaista muissa [tiedonhakupalveluissa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/tiedonhakupalvelut), kuten [Paikkatietoikkunassa](http://www.paikkatietoikkuna.fi).

Jos haluat perua metatietodokumentin julkaisun, valitse viimeisessä vaiheessa "Julkaise" sijaan "Peru julkaisu".