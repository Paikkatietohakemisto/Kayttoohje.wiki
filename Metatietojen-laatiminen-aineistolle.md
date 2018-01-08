Tässä osiossa on ohjeet aineistojen metatietojen laatimiseen. Ohjeet palvelun metatietojen laatimiseen löytyvät erikseen [täältä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatietojen-laatiminen-palvelulle). 

### Metatietopohjan valinta
Valitse ensin käyttötarkoitukseesi sopiva metatietopohja (ks. [ohje täällä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatiedon-luonti-editorilla)). 

Jos laadit metatietoja INSPIRE-aineistolle, valitse pohjaksi "INSPIRE-metatiedot aineistolle". Kuntien ja maakuntien INSPIRE-aineistoille on erikseen omat pohjansa. Jos laadit metatietoja ei-INSPIRE-aineistolle, valitse pohjaksi "Ei-Inspire-aineiston metatiedot". 

Valmiit metatietopohjat helpottavat työtäsi, sillä ne sisältävät osan kentistä valmiiksi täytettynä sekä ohjeistusta metatietojen täyttämiseen.

Kun olet valinnut pohjan, pääset täyttämään varsinaisia metatietoja. Klikkaamalla kenttää kunkin metatietoelementin kohdalla saat lisätietoa.

### Metatietojen täyttökielen vaihtaminen ja lisääminen 

Haluatko kirjoittaa metatiedot useammalla kielellä? Voit valita lisäkieliä dokumentin lopusta kohdasta **Metatieto > Vaihtoehtoinen kieli metatiedolle**.  
  
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/vaihtoehtoinenKieli.PNG">  
  
Paina `+`-nappia, ja syötä haluamasi lisäkieli `Kielikoodi`-kenttään alle avautuvassa näkymässä (voit jättää Merkistökoodaus-kentän tyhjäksi). Jos haluat lisätä useampia kieliä, paina alla olevaa `+`-nappia. Uudet kieliominaisuudet tulevat näkyviin, kun tallennat muutokset.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/useampiLisakieli.PNG">  

## Metatietojen laatiminen INSPIRE-aineistolle 

* Tutustu ensin ohjeisiin osoitteessa [http://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteiskaytto/inspire/metatiedot](http://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteiskaytto/inspire/metatiedot)

Alla on ohjeet INSPIRE-direktiivin mukaiseen aineistojen kuvailemiseen. 

### Aineiston yksilöimistä koskevat metatiedot

**Nimi**  (Pakollinen kenttä)  
  
Täytä tähän paikkatietoaineiston nimi, esimerkiksi "Helsingin kaupungin ajantasa-asemakaava".  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/AineistonNimi.PNG">  

***

**Palvelun tiivistelmä**  (Pakollinen kenttä)  

Täytä tähän tiivistelmä aineiston sisällöstä.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/PalvelunTiivistelma.PNG">

***

**Resurssin tyyppi**  (Pakollinen kenttä)  

Valitse pudostusvalikosta sopivin vaihtoehto, esimerkiksi "Tietoaineisto". Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "Tietoaineisto").  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/dropdownmenu.PNG">  


***

**Resurssin kieli**  (Pakollinen kenttä, jos aineistossa on tekstisisältöä)  

Jos aineisto sisältää tekstiä, vallitse valikosta kieli, jolla aineiston tekstisisältö on kirjoitettu. Klikkaamalla kieltä, täyttyy kenttään kieltä vastaava kolmikirjaiminen koodi. Kielet löytyvät niiden englanninkielisillä nimillä.  
  
Jos aineiston sisältö on kirjoitettu suomeksi, valitse kentän arvoksi "fin". Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "fin"). 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/kieli.PNG"> 

HUOM! Huomaathan, että metatiedon kieltä varten on erikseen oma metatietoelementtinsä dokumentin lopussa. 

***
 
**Yksilöivä resurssitunniste**  (Pakollinen kenttä)  
 
Täytä tähän aineiston yksilöivä tunnus. Yksilöivä tunnus on 7-numeroinen merkkijono (esimerkiksi "1234567"), jonka saat INSPIRE-sihteeristöltä. Jos sinulla ei vielä ole yksilöivää tunnusta, pyydä tunnus osoitteesta metatieto[at]nls.fi. 
 
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/Resurssitunniste.PNG">

### Avainsanat

**Avainsana | GEMET-INSPIRE Themes** (Pakollinen kenttä) 
  
Lisää pudotusvalikosta avainsanaksi [INSPIRE-teeman](http://inspire.ec.europa.eu/theme) nimi, johon aineisto kuuluu. 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/INSPIREteemaAvainsana.PNG">  
 
***

### Jakelu
### Aikaviite
### Maantieteellinen kattavuus  

### Laatu  

**Sääntöjenmukaisuus**  (Pakollinen kenttä)  

Ilmoita, onko aineisto INSPIRE-vaatimusten mukainen. Jos aineisto täyttää INSPIRE-vaatimukset, valitse vaihtoehto "yhteentoimiva".  


### Saatavuus- ja käyttörajoitukset  

### Yhteystiedot  
  
**Resurssin yhteystaho**  (Pakollinen kenttä)
  
Täytä tähän aineistosta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/ResurssinYhteystiedot.PNG">  
  
HUOM! Huomioi, että aineiston metatiedoista vastaavan tahon yhteystiedot täytetään erikseen.  

### Metatiedon metatiedot  

**Metatiedon yhteystaho** (Pakollinen kenttä)  

Täytä tähän metatietojen ylläpidosta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  

***
   
**Metatiedon kieli**  (Pakollinen kenttä)  

Kirjoita kenttään se kieli, jolla metatiedot on kirjoitettu. Esimerkiksi jos aineiston sisältö on kirjoitettu suomeksi, valitse kentän arvoksi "fin". Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "fin").  
 
## Metatietojen laatiminen muille aineistoille

* Varmista, että käytössäsi on Ei-INSPIRE-avainsana. Voit tarkistaa tämän dokumentin kohdassa "Avainsanat".
* Tutustu paikkatiedon metatietoja koskevaan kansalliseen suositukseen ([JHS 158](http://www.jhs-suositukset.fi/suomi/jhs158))  