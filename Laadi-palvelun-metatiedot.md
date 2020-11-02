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

Valitse parhaiten palveluusi sopiva metatietopohja:
* INSPIRE-katselupalvelu: Valitse "INSPIRE - metatiedot WMS-palvelulle".
* INSPIRE-latauspalvelu: Valitse "INSPIRE - metatiedot WFS-palvelulle" tai "INSPIRE - metatiedot Atom-syötteelle".
* INSPIRE-paikkatietopalvelu: Valitse "INSPIRE - metatiedot SDS-palvelulle". 
> INSPIRE-paikkatietopalvelu täyttää seuraavat ehdot:
> * Julkinen ja yleishyödyllinen palvelu
> * Sisältää INSPIRE-aineistoja
> * Ei ole INSPIRE-rajapintapalvelu
> 
> Se voi olla esimerkiksi Helsingin karttapalvelu tai Karttapaikka.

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

Resurssin osoite on pakollinen tieto. Voit lisätä useamman linkin "+ Resurssin osoite"-painikkeella.

#### Vertausjärjestelmä
Vertausjärjestelmä määrittelee, missä koordinaattijärjestelmissä palvelu tarjoaa aineistoja. Koordinaattijärjestelmä ei ole  pakollinen tieto palvelulle. Voit lisätä aineistolle yhden tai useita koordinaattijärjestelmiä, jos tieto on mielestäsi oleellinen.

Klikkaa "+ Koordinaattijärjestelmä".
Valitse aukenevasta listasta koordinaattijärjestelmä.

***

### Luokittelu

#### Paikkatietopalvelun tyyppi

Valitse palvelun tyyppi Suositellut arvot -valikosta.

Palvelutyyppi on pakollinen tieto.

***

### Liitännäisresurssi

Liitännäisresurssi on linkki palvelun kautta saatavilla olevan aineiston metatietoihin.
1. Klikkaa "+ Liitännäisresurssi".
2. Sivun oikeaan reunaan ilmestyy Aineistot -luettelo. Klikkaa luettelon yläpuolella olevaa "+ Lisää" -painiketta.
3. Linkki aineiston metatietoihin -ikkuna aukeaa. Etsi haluamasi aineiston metatieto hakutoiminnolla, klikkaa aineiston nimeä luettelosta ja paina alareunasta Aineisto muodostaaksesi linkin. _(Jos haluat päivittää myös kyseisen aineiston metatietoon linkin tähän palveluun, valitse "Lisää linkki aineistoon" ennen kuin painat alareunan Aineisto -painiketta. Tämä ei ole pakollista.)_

Voit lisätä linkin yhden tai useamman aineiston metatietoihin.

Liitännäisresurssi on pakollinen tieto, jos aineistoille on laadittu metatiedot.

***

### Avainsanat

Avainsanat on tallennettu eri asiasanastoihin. Jos kyseinen asiasanasto ei ole näkyvissä, valitse asiasanasto "Lisää avainsana asiasanastosta" -pudotusvalikosta, minkä jälkeen voit valita avainsanan asiasanastosta. Klikkaa kyseisen asiasanaston kohdalla "Hae..." -tekstiä ja valitse avautuvasta pudotusvalikosta sopiva avainsana. Voit valita useamman avainsanan samasta asiasanastosta kliikkaamalla uudelleen Hae... -tekstiä.

#### Paikkatietopalvelujen luokittelu
Palveluille on valittava paikkatietopalvelun luokka "INSPIRE Service taxonomy"-asiasanastosta. 

Lisäksi palvelulle on kirjattava paikkatietopalvelun luokka "Classification of Spatial Data Services"-asiasanastosta. Valitse asiasana [sanastosta (pdf)](https://www.paikkatietoikkuna.fi/documents/108478/f01db7b1-8669-4836-9474-7c79fb3f779f) ja kirjoita se tekstikenttään.

#### Avoimet aineistot

Jos palvelu on avoimesti saatavilla, sille on annettava avainsana "avoindata.fi" Paikkatietohakemiston asiasanastosta. Tällöin aineiston metatiedot esitetään [avoindata.fi](http://www.avoindata.fi)-palvelussa.

#### Ei-INSPIRE-aineistot

Jos palvelu ei ole INSPIRE-palvelu, , sille on annettava avainsana "Ei-Inspire" Paikkatietohakemiston asiasanastosta. Tällöin aineiston metatietoja ei viedä Euroopan Komission [INSPIRE Geoportal](https://inspire-geoportal.ec.europa.eu/) -palveluun.

***

### Maantieteellinen kattavuus

Maantieteellinen kattavuus määritellään sijaintia rajaavana minimisuorakaiteena. Suorakaide muodostetaan kattavuusalueen eteläisimmän, läntisimmän, pohjoisimman ja itäisimmän koordinaatin perusteella.

Voit määritellä maantieteellisen kattavuuden usealla tavalla:
* Kirjoita koordinaatit WGS84-koordinaattijärjestelmässä vähintään kahden desimaalin tarkkuudella.
* Klikkaa "Piirrä kattavuus" ja piirrä kartalle minimisuorakaide maantieteellistä kattavuutta vastaavaan kohtaan.
* Valitse avainsanaksi hallinnollisen yksikön (esimerkiksi kunnan tai maakunnan) nimi, jolloin minimisuorakaide määritellään automaattisesti sen perusteella.

Jos käytät INSPIRE-metatietopohjaa, kattavuus on oletusarvoisesti koko Suomi. Jos kyseessä on kansallinen aineisto, sinun ei tarvitse tehdä muutoksia kattavuuteen.

Maantieteellinen kattavuus on pakollinen tieto, joille voidaan määritellä maantieteellinen kattavuus. Voit valita useampia minimisuorakaiteita "+ Maantieteellinen kattavuus (minimisuorakaide)"-painikkeella.

***

### Aikaviite

Aikaviite on päivämäärä, joka voi olla palvelun julkaisupäivä, viimeisin päivitysajankohta tai luontiajankohta.

Valitse päivämäärälle pudotusvalikosta tyyppi (julkaisu / päivitys / luonti). Merkitse päivämäärä viereiseen kenttään tai valitse se kalenterista, joka aukeaa klikkaamalla kentän oikeassa reunassa olevaa nuolta. Jos haluat lisätä useamman päivämäärän, klikkaa "(plus) Aikaviite".

Päivämäärä on pakollinen tieto. Voit lisätä useamman päivämäärän "+ Aikaviite"-painikkeella.

Päivämäärän lisäksi voit määritellä ajallisen kattavuuden. Se kertoo , miltä ajanjaksolta aineiston tiedot ovat. Ajallinen kattavuus määritellään alku- ja loppupäivämääränä. Voit lisätä useamman ajallisen kattavuuden "+ Ajallinen kattavuus"-painikkeella.

***

### Sääntöjenmukaisuus

Sääntöjenmukaisuus kertoo, onko palvelu INSPIRE-vaatimusten mukainen. Elementtiryhmä muodostuu kolmesta elementistä: otsikosta, päivämäärästä ja sääntöjenmukaisuuden asteesta. 

Otsikko on sen Euroopan komission asetuksen, jossa määritellään INSPIRE-vaatimukset kyseiselle palvelutyypille, nimi. Päivämäärä on asetuksen julkaisupäivämäärä. Otsikko ja päivämäärä ovat metatietopohjissa valmiina ja niitä ei tarvitse muuttaa.

Sääntöjenmukaisuuden aste kertoo, onko palvelu vaatimusten mukainen, jos sääntöjenmukaisuutta on arvioitu. Valitse sopiva vaihtoehto. 

Sääntöjenmukaisuus on pakollinen tieto.

***

### Saatavuus- ja käyttörajoitteet

#### Saatavuusrajoitteet
Saatavuusrajoitteet kertovat, onko aineisto julkista saatavuutta rajoitettu. 

Klikkaa tekstikenttää ja valitse sopiva vaihtoehto.

####  Käyttörajoitteet
Käyttörajoitteet kertovat, onko aineiston käyttöä rajoitettu esimerkiksi lisenssiehdoilla tai muilla sopimuksilla.

Klikkaa tekstikenttää ja valitse sopiva vaihtoehto.

Jos et löydä sopivaa vaihtoehtoa, ota yhteyttä INSPIRE-sihteeristöön metatieto@maanmittauslaitos.fi. Voimme lisätä tarvitsemasi lisenssin tai käyttöehdot vaihtoehtoihin, jos ne ovat julkisesti saatavilla verkkosivuilla. 

#### Oletko tallentanut aikaisemmin käytön ja saatavuuden rajoitteita?

Rajoitteet on kirjattu uudella tavalla keväästä 2020 lähtien. Jos metatietodokumenttiin on tätä ennen tallennettu tietoja rajoitteista, katso tästä [videosta](https://youtu.be/EEcL4KtTNok), miten saat vanhat tiedot rajoitteista talteen ja tiedot tallennettua uusien vaatimusten mukaisesti.

***

### Vastuuorganisaatio

Vastuuorganisaatio on aineiston luomisesta, hallinnasta, ylläpidosta tai jakelusta vastaava organisaatio.

Kerro organisaation nimi, sähköpostiosoite ja rooli.

Sähköpostiosoitteen olisi hyvä olla organisaation yleinen sähköpostiosoite, ei henkilökohtainen osoite. Tällöin sähköpostiosoite toimii edelleen, vaikka organisaatiossa tapahtuisi henkiövaihdoksia.

Vähintään yhden vastuuorganisaation rooli on oltava "haltija".

Vastuuorganisaatio on pakollinen tieto. Voit lisätä useamman vastuuorganisaation.

**Huom!** Muistathan täyttää myös [metatiedosta vastaavan tahon](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-aineiston-metatiedot#metatiedon-yhteystaho) tiedot. 

***

### Metatiedon metatiedot

Metatiedon metatiedot ovat metatietodokumentista kertovia tietoja, joita ovat metatiedon yhteystahon tiedot, metatiedon päivämäärä ja metatiedon kieli. Metatiedon metatiedot ovat pakollisia tietoja.

#### Metatiedon yhteystaho

Metatiedon yhteystaho on aineiston metatiedoista vastaavan organisaatio.

Kerro organisaation nimi, sähköpostiosoite ja rooli.

Sähköpostiosoitteen olisi hyvä olla organisaation yleinen sähköpostiosoite, ei henkilökohtainen osoite. Tällöin sähköpostiosoite toimii edelleen, vaikka organisaatiossa tapahtuisi henkiövaihdoksia.

Metatiedon yhteystahon rooli on oltava "yhteystaho". Metatietopohjiin tämä on tallennettu automaattisesti.

**Huom!** Muistathan täyttää myös [vastuuorganisaation](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-aineiston-metatiedot#vastuuorganisaatio) tiedot. 

#### Metatiedon päivämäärä
Metatiedon päivämäärä on päivämäärä, jolloin metatietoja on viimeksi päivitetty.

Paikkatietohakemisto päivittää päivämäärän automaattisesti, kun tallennat metatietodokumentin. Valitse tallentaessasi "Pieni muutos", jos et halua muuttaa päivämäärää.

#### Metatiedon kieli
Metatiedon kieli on kieli, jolla metatietodokumentti on laadittu.

Jos laadit metatiedot suomeksi, arvo on "fin". Metatietopohjissa kieli on oletusarvoisesti suomi lukuunottamatta ruotsinkielistä metatietopohjaa, jossa kieli on oletusarvoisesti ruotsi ("swe").

Voit myös valita useamman kielen, jos haluat laatia metatiedot monikielisesti ( [katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Lisää-toiminnallisuuksia#metatiedot-usealla-kielellä) ). 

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