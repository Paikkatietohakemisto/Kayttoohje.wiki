Tässä osiossa on ohjeet palvelun metatietojen laatimiseen Paikkatietohakemistossa. Ohjeet aineiston metatietojen laatimiseen löytyvät erikseen [täältä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatietojen-laatiminen-aineistolle).

* [Metatietojen laatiminen INSPIRE-palvelulle](#metatietojen-laatiminen-inspire-palvelulle)
* [Metatietojen laatiminen muille palveluille](#metatietojen-laatiminen-muille-palveluille)

## Metatietojen laatiminen INSPIRE-palvelulle

Tutustu ensin ohjeisiin osoitteessa http://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteiskaytto/inspire/metatiedot

### Uuden dokumentin luominen ja metatietopohjan valinta
Luo ensin uusi tietue ja valitse käyttötarkoitukseesi sopiva metatietopohja (ks. [ohje täällä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Metatiedon-luonti-editorilla)). 

Valitse pohja palvelutyypin mukaan:   
 
* INSPIRE katselupalvelu (WMS/WMTS)   
`Valitse pohjaksi "INSPIRE - metatiedot WMS-palvelulle.  `

* INSPIRE latauspalvelu (WFS/Atom)  
`Valitse pohjaksi "INSPIRE - metatiedot WFS-palvelulle" tai "INSPIRE - metatiedot Atom-syötteelle".`

* INSPIRE-paikkatietopalvelu (Spatial Data Service, SDS)  
`Valitse pohjaksi "INSPIRE - metatiedot SDS-palvelulle".`  

Valmiit metatietopohjat helpottavat työtäsi, sillä ne sisältävät osan kentistä valmiiksi täytettynä sekä ohjeistusta metatietojen täyttämiseen. 

> Mitä ovat INSPIRE-paikkatietopalvelut?    

> INSPIRE-paikkatietopalveluita ovat ne julkiset yleishyödylliset palvelut, jotka sisältävät INSPIRE-aineistoja mutta eivät ole INSPIRE-direktiivin edellyttämiä rajapintapalveluilta.  
> 
> Esimerkkejä INSPIRE-paikkatietopalveluista:  
Helsingin karttapalvelu, http://kartta.hel.fi/  
Karttapaikka, https://asiointi.maanmittauslaitos.fi/karttapaikka/  

### Ennen kuin aloitat...  

Kun olet valinnut pohjan, pääset täyttämään varsinaisia metatietoja. Tutustu ensin kuitenkin seuraaviin ohjeisiin:  
* [INSPIRE-metatietojen ohjesivut](http://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteiskaytto/inspire/metatiedot)  
* [JHS 158 Paikkatiedon metatiedot (erityisesti Liite 4 - INSPIRE-metatietoprofiili)](http://www.jhs-suositukset.fi/suomi/jhs158)  

### INSPIRE-palvelun metatietoelementit 

Alla on kuvattu kaikki INSPIRE-direktiivin palvelulle edellyttämät metatietoelementit ja ohjeet niiden täyttämiseen Paikkatietohakemistossa.   

> Vinkki: Klikkaamalla kenttää kunkin metatietoelementin kohdalla saat lisätietoa.  

#### Aineiston yksilöimistä koskevat metatiedot

**Nimi**  (Pakollinen kenttä)  
  
Täytä tähän palvelun nimi, esimerkiksi "Helsingin kaupungin WMS-palvelu".  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/.PNG">  

***

**Palvelun tiivistelmä**  (Pakollinen kenttä)  

Täytä tähän tiivistelmä palvelun sisällöstä.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/.PNG">

***

**Resurssin tyyppi**  (Pakollinen kenttä)  

Valitse pudostusvalikosta tyypiksi `Palvelu`.
Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "palvelu").

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/.PNG">  


***

**Resurssin osoite** (Pakollinen, jos palveluun on olemassa linkki)

Täytä tähän linkki palveluun. 

**Resurssin yhteystaho**  (Pakollinen kenttä)
  
Täytä tähän palvelusta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  
 
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/resurssinYhteystaho.PNG">  

  
HUOM! Huomioi, että aineiston metatiedoista vastaavan tahon yhteystiedot täytetään erikseen.  

### Metatiedon metatiedot  

**Metatiedon yhteystaho** (Pakollinen kenttä)  

Täytä tähän metatietojen ylläpidosta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/metatiedonYhteystaho.PNG">  

***  

**Metatiedon kieli**  (Pakollinen kenttä)  

Kirjoita kenttään se kieli, jolla metatiedot on kirjoitettu. Jos kirjoituskieli on suomi, valitse kentän arvoksi `fin`. Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "fin").  

## Metatietojen laatiminen muille palveluille





