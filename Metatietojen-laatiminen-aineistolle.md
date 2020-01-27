Tässä osiossa on ohjeet aineistojen metatietojen laatimiseen. Ohjeet palvelun metatietojen laatimiseen löytyvät erikseen [täältä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatietojen-laatiminen-palvelulle). 

* [Metatietojen laatiminen INSPIRE-aineistolle](#metatietojen-laatiminen-inspire-aineistolle)
* [Metatietojen laatiminen muille paikkatietoaineistoille](#metatietojen-laatiminen-muille-aineistoille)

## Metatietojen laatiminen INSPIRE-aineistolle  

### Uuden dokumentin luominen ja metatietopohjan valinta
Luo ensin uusi tietue ja valitse käyttötarkoitukseesi sopiva metatietopohja (ks. [ohje täällä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatiedon-luonti-editorilla)). 

* Kun laadit metatietoja INSPIRE-aineistolle, valitse pohjaksi "INSPIRE-metatiedot aineistolle". 
* Kuntien ja maakuntien INSPIRE-aineistoille on erikseen omat pohjansa (käytä hakusanaa "kunnan" tai "maakunnan"). 

Valmiit metatietopohjat helpottavat työtäsi, sillä ne sisältävät osan kentistä valmiiksi täytettynä sekä ohjeistusta metatietojen täyttämiseen.   

### Ennen kuin aloitat...  

Kun olet valinnut pohjan, pääset täyttämään varsinaisia metatietoja. Tutustu ensin kuitenkin seuraaviin ohjeisiin:  
* [INSPIRE-metatietojen ohjesivut](http://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteiskaytto/inspire/metatiedot)  
* [JHS 158 Paikkatiedon metatiedot (erityisesti Liite 4 - INSPIRE-metatietoprofiili)](http://www.jhs-suositukset.fi/suomi/jhs158)  

### INSPIRE-aineiston metatietoelementit 

Alla on kuvattu kaikki INSPIRE-direktiivin aineistolle/aineistosarjalle edellyttämät metatietoelementit ja ohjeet niiden täyttämiseen Paikkatietohakemistossa.   

#### Yksilöiminen

**Nimi**  (Pakollinen kenttä)  
  
Täytä tähän paikkatietoaineiston nimi, esimerkiksi "Helsingin kaupungin ajantasa-asemakaava".  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/AineistonNimi.PNG">  

***

**Palvelun tiivistelmä**  (Pakollinen kenttä)  

Täytä tähän tiivistelmä aineiston sisällöstä. Laatimisohjeita:
* Tiivistelmä on ytimekäs ja kuvaileva tiivistelmä resurssin sisällöstä.
* Tiivistelmässä voidaan kuvata tärkeimmät yksityiskohdat, kattavuus, tärkeimmät ominaisuustiedot, tietolähteet, lakiviittaukset ja resurssin merkitys.
* Jos tiivistelmässä on käytetty lyhenteitä, ne on selitettävä. 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/PalvelunTiivistelma.PNG">

***

**Resurssin tyyppi**  (Pakollinen kenttä)  

Valitse pudostusvalikosta sopivin vaihtoehto. INSPIRE-aineistolle mahdolliset vaihtoehdot ovat `Tietoaineisto` ja `Tietoaineistosarja`. Merkitse tyypiksi tietoaineistosarja, jos kyseessä on kokoelma paikkatietoaineistoja, joihin liittyy pääosin sama metatietosisältö (esim. salamahavainnot). Muussa tapauksessa valitse tyypiksi tietoaineisto.  
 
Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "Tietoaineisto").

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/dropdownmenu.PNG">  

***

**Resurssin osoite**  (Pakollinen, jos aineistosta on verkossa saatavilla lisätietoja tai sen saatavuuteen liittyviä palveluita)  

Lisää tähän mahdolliset linkit verkkosivuille, joista aineisto on saatavilla, tai joilta löytyy lisätietoa aineistosta. Näitä ovat esimerkiksi katselu- ja latauspalveluiden osoitteet. Voit lisätä lisää kenttiä alla olevasta `+`-napista.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/URL_lahde.PNG">

***

**Yksilöivä resurssitunniste**  (Pakollinen kenttä)  
 
Täytä tähän aineiston yksilöivä tunnus. Yksilöivä tunnus on 7-numeroinen merkkijono (esimerkiksi "1234567"), jonka saat INSPIRE-sihteeristöltä. Jos sinulla ei vielä ole yksilöivää tunnusta, pyydä tunnus osoitteesta metatieto[at]maanmittauslaitos.fi. 
 
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/Resurssitunniste.PNG">

***

**Resurssin kieli**  (Pakollinen kenttä, jos aineistossa on tekstisisältöä)  

Jos aineisto sisältää tekstiä, valitse valikosta kieli, jolla aineiston tekstisisältö on kirjoitettu. Klikkaamalla kieltä, täyttyy kenttään kieltä vastaava kolmikirjaiminen koodi. Kielet löytyvät niiden englanninkielisillä nimillä.  
  
Jos aineiston sisältö on kirjoitettu suomeksi, valitse kentän arvoksi "fin". Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "fin"). 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/kieli.PNG"> 

HUOM! Huomaathan, että metatiedon kieltä varten on erikseen oma metatietoelementtinsä dokumentin lopussa. 

***

**Projektio**  (Pakollinen kenttä)  

Valitse pudotusvalikosta projektio.  

***

**Aineistojen ja palvelujen luokittelu**  (Pakollinen kenttä)  

Valitse pudotusvalikosta aineiston sisältöä parhaiten kuvaileva aiheluokka.

***
 
**Avainsana | GEMET-INSPIRE Themes** (Pakollinen kenttä) 
  
Klikkaa hakukenttää ja lisää pudotusvalikosta avainsanaksi [INSPIRE-teema(t)](http://inspire.ec.europa.eu/theme), johon aineisto kuuluu. 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/avainsanatINSPIREteema.PNG">  

***
  
**Muut avainsanat | Paikkatietohakemiston asiasanasto** 

Jos haluat, että metatietosi harvestoituu eli välittyy automaattisesti Avoindata.fi-palveluun, klikkaa hakukenttää, ja lisää avautuvasta pudotusvalikosta avainsanaksi `avoindata.fi`. Aineistolle voi ja kannattaa lisätä useita avainsanoja. Niiden avulla parannat esimerkiksi metatiedon löydettävyyttä.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/avoindatafi.PNG">

***

**Muut avainsanat | Alueellinen laajuus -asiasanasto**

INSPIRE-aineistojen metatiedoissa tulee antaa aineiston alueellista laajuutta kuvaava avainsana Alueellinen laajuus -asiasanastosta. Koko maan kattaville aineistoille tulee valita "Kansallinen" ja pienemmän alueen (kuten esim. kunnan tai maakunnan) kattaville "Alueellinen". Lisätäksesi tai muokataksesi Alueellinen laajuus -asiasanoja toimi seuraavasti:
1. Paina kohdasta Muut avainsanat "tai valitse tesauruksesta" -painiketta ja valitse "Alueellinen laajuus"
1. Paina "Alueellinen laajuus" -asiasanavalitsimen rataskuvaketta ja valitse avautuvasta valikosta "ankkuri"
1. Lisää haluamasi Alueellinen laajuus -asiasanat (Kansallinen tai Alueellinen) valitsimella ja tallenna dokumentti

***

**Muut avainsanat | INSPIRE Priority Datasets -asiasanasto**

Jos kuvailemasi aineisto kuuluu EUn ympäristöraportoinnin piiriin, tulee metatiedoissa antaa vaaditut avainsanat INSPIRE Priority Datasets -asiasanastosta. Lisätäksesi tai muokataksesi Priority Datasets -asiasanoja toimi seuraavasti:
1. Paina kohdasta Muut avainsanat "tai valitse tesauruksesta" -painiketta ja valitse "INSPIRE priority data set"
1. Paina "INSPIRE priority data set" -asiasanavalitsimen rataskuvaketta ja valitse avautuvasta valikosta "ankkuri"
1. Lisää haluamasi INSPIRE Priority Dataset -asiasanat valitsimella ja tallenna dokumentti

***

**Muut avainsanat | Hallinnolliset yksiköt -asiasanasto**

Jos haluat kuvata aineiston kattavuutta tarkemmin avainsanalla (esim. kunnan tai maakunnan nimi) ja hyödyntää avainsanaa Sijaintia rajaava suorakaide -tiedon määrittelyssä, voit lisätä metatietoihin yhden tai useampia asiasanoja Hallinnolliset yksiköt -asiasanastosta. Lisätäksesi tai muokataksesi Hallinnolliset yksiköt -asiasanoja toimi seuraavasti:
1. Paina kohdasta Muut avainsanat "tai valitse tesauruksesta" -painiketta ja valitse "Hallinnolliset yksiköt"
1. Lisää haluamasi Hallinnolliset yksiköt -asiasanat valitsimella ja tallenna dokumentti
1. Jos haluat muodostaa Sijaintia rajaava suorakaide -elementin sisällön valitsemiesi avainsanojen mukaisesti, paina "Tuo kattavuus avainsanoista". Rullaa näkymää vähän alaspäin, niin näet muodostetut suorakaiteet "Sijaintia rajaava suorakaide" -elementeissä.

### Maantieteellinen kattavuus  

**Sijaintia rajaava suorakaide** (Pakollinen kenttä)  

Merkitse aineiston maantieteellinen kattavuus sitä rajaavalla minimisuorakaiteena, joka muodostuu aineiston länsireunan, itäreunan, eteläreunan ja pohjoisreunan koordinaateista. Ilmoita reunojen koordinaatit WGS 84 -koordinaattijärjestelmässä kahden desimaalin tarkkuudella. Aineistolla voi tarvittaessa olla useampia rajaavia suorakaiteita.  

Huomaa, että jos käytät valmista INSPIRE-metatietopohjaa, kattavuus on merkitty valmiiksi kattamaan koko Suomi. Jos aineistosi maantieteellinen kattavuus on koko Suomi, ei sinun tarvitse tehdä muutoksia. Muussa tapauksessa muuta kattavuus. 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/BBOX.PNG">  

### Aikaviite  

**Päiväys**  (Pakollinen kenttä)  
	
Merkitse tähän vähintään yksi seuraavista aikaviitteistä: aineiston `julkaisupäivä`, `viimeisin päivitysajankohta` tai `luontiajankohta`. Valitse sopiva vaihtoehto pudotusvalikosta ja merkitse päiväys viereiseen kenttään. Ilmoita päivämäärä muodossa yyyy-mm-dd, missä yyyy = vuosi, mm = kuukausi ja dd = päivä. Voit lisätä useamman aikaviitteen painamalla Päiväys-kentän alla olevaa `+`-painiketta. 

Aineistolle voidaan lisäksi määritellä ajallinen kattavuus kohdassa `Ajallinen kattavuus`.  


### Laatu ja käyttökelpoisuus 

**Historiatieto** (Pakollinen kenttä)  

Kirjoita kenttään vapaamuotoinen kuvaus aineiston luontiprosessista ja laadusta. 
 
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/historiatieto.PNG">  

***

**Sijaintitiedon erotuskyky**  (Pakollinen jos aineistolle voidaan määritellä mittakaava tai näytetiheys)  

Ilmoita aineiston sijaintitarkkuus `mittakaava` tai `näytetiheys` kentän avulla, jos sellainen voidaan aineistolle määrittää. Paina `+`-painiketta elementin oikealla puolella avataksesi kenttä tietojen täyttämistä varten. 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/erotuskyky.PNG">  
  
  
Aineiston mittakaava ilmoitetaan kirjoittamalla kenttään nimittäjän lukema (esim. 1:25000 -> 25000). Voit poimia arvon myös pudotusvalikosta.  
 
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/mittakaava.PNG">  

Näytetiheyttä voidaan käyttää esimerkiksi pikselikoon ilmoittamiseen. Merkitse ensimmäiseen kenttään kokonaisluku (esim. 100) ja toiseen kenttään etäisyyden yksikkö (esim. metri). Voit poimia arvon myös pudotusvalikosta.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/naytetiheys.PNG"> 


***

**Sääntöjenmukaisuus**  (Pakollinen kenttä)  

Ilmoita, onko aineisto INSPIRE-vaatimusten mukainen. Jos aineisto täyttää INSPIRE-vaatimukset, valitse vaihtoehto "yhteentoimiva".  


### Käyttörajoitteet   

**Käyttöehdot** (Pakollinen kenttä)  

Ilmoita aineiston saatavuuteen ja käyttöön liittyvät ehdot ja maksut. Jos käytät valmista INSPIRE-metatietopohjaa, kenttään on oletuksena merkitty "Ei rajoituksia".  


***

**Saatavuuden rajoitteet** (Pakollinen kenttä)    

Ilmoita aineiston julkisen saatavuuden mahdolliset rajoitteet ja turvaluokittelu. Jos käytät valmista INSPIRE-metatietopohjaa, kenttään on oletuksena merkitty "Ei rajoituksia".  


### Vastuutaho  
  
**Resurssin yhteystaho**  (Pakollinen kenttä)
  
Täytä tähän aineistosta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  
 
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/resurssinYhteystaho.PNG">  

  
HUOM! Huomioi, että aineiston metatiedoista vastaavan tahon yhteystiedot täytetään erikseen.  

### Tietoa metatiedosta  

**Metatiedon yhteystaho** (Pakollinen kenttä)  

Täytä tähän metatietojen ylläpidosta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/metatiedonYhteystaho.PNG">  

***
   
**Metatiedon kieli**  (Pakollinen kenttä)  

Kirjoita kenttään se kieli, jolla metatiedot on kirjoitettu. Jos metatiedot on kirjoitettu suomeksi, valitse kentän arvoksi `"fin"`. Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "fin").  
 
## Metatietojen laatiminen muille aineistoille  

* Luo ensin uusi tietue ja valitse käyttötarkoitukseesi sopiva metatietopohja (ks. [ohje täällä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatiedon-luonti-editorilla)).
* Kun laadit metatietoja ei-INSPIRE-aineistolle, valitse pohjaksi "Ei-Inspire-aineiston metatiedot". 

* Varmista, että käytössäsi on `Ei-INSPIRE`-avainsana. Voit tarkistaa tämän kohdassa "Avainsanat".
* Tutustu paikkatiedon metatietoja koskevaan kansalliseen suositukseen ([JHS 158 Paikkatiedon metatiedot](http://www.jhs-suositukset.fi/suomi/jhs158))  

## Metatietojen tallentaminen

Muista laadittuasi metatiedot tallentaa ne klikkaamalla 'Tallenna metatieto' -painiketta. Klikkaammalla alaspäin olevaa nuolta voit myös valita tallentaa pohjan mallidokumenttina. Lisäksi, jos et halua pienestä muutoksesta metatietoon aikaleimaa, niin laita ruksi 'Pieni muutos' -kohtaan. 

![](https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/Paikkatietohakemisto_tallenna_2020.PNG)

Palvelu ei tallenna muutoksia automaattisesti. Tehdessäsi muutoksia metatietoon, muista aina tallentaa ne, jotta muutokset säilyvät ja tulevat näkyviin. Huomaa myös, että palvelu katkaisee kirjautumisen, jos et käytä sitä hetkeen. Silloin tallentamatta jääneet muutokset saattavat hävitä.

