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
 

***

**Palvelun tiivistelmä**  (Pakollinen kenttä)  

Täytä tähän tiivistelmä palvelun sisällöstä.  

Ilmoita tiivistelmässä myös palvelun erotuskyky (sijainnillinen yksityiskohtaisuus), jos erotuskykyä palvelussa on rajoitettu.  


***

**Resurssin tyyppi**  (Pakollinen kenttä)  

Valitse pudostusvalikosta tyypiksi `Palvelu`.
Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "palvelu").
 
***


**Resurssin osoite** (Pakollinen, jos palveluun on olemassa linkki)

Täytä tähän linkki palveluun.

Mikäli olet tekemässä metatietoja Atom-syötteelle, tulee alasvetovalikosta "Suositellut arvot" valita kohta INSPIRE-ATOM. Muiden palveluiden kohdalla tämän valikon voi jättää täyttämättä.


***

**Aineistojen ja palvelujen luokittelu** (Pakollinen kenttä)  

Valitse palvelun tyyppi oikeanpuoleisesta pudotusvalikosta.  


***  
**Liitännäisresurssi (operatesOn)** (Pakollinen kenttä)

Lisää linkki kunkin palvelusta saatavilla olevan aineiston metatietoihin. 

Esimerkki:
http://www.paikkatietohakemisto.fi/geonetwork/srv/en/csw?service=CSW&Request=GetRecordById&version=2.0.2&outputSchema=http://www.isotc211.org/2005/gmd&elementSetName=full&id=704a1a62-1072-4a10-9ab2-70faf230cb6d 

Esimerkki 2: http://www.paikkatiedot.fi/so/1000018

Jos palvelussa on useita aineistoja, lisää kullekin oma linkkinsä. 

***
**Avainsanat**  (Pakollinen kenttä)  

Valitse palvelua kuvailevat avainsanat. Yhden avainsanan on oltava [paikkatietopalvelun luokka](http://www.paikkatietoikkuna.fi/documents/108478/f01db7b1-8669-4836-9474-7c79fb3f779f).  



***  

**Maantieteellinen kattavuus**  (Pakollinen, jos palvelulla on selkeä sijainnillinen kattavuus)

Merkitse palvelun maantieteellinen kattavuus minimisuorakaiteena. Paina `+`-merkkiä dokumentin kohdassa "Sijaintia rajaava suorakaide", ja saat auki karttanäkymän.

***  

**Aikaviite**  (Pakollinen kenttä)  

Merkitse tähän vähintään yksi seuraavista aikaviitteistä: palvelun `julkaisupäivä`, `viimeisin päivitysajankohta` tai `luontiajankohta`. Valitse sopiva vaihtoehto pudotusvalikosta ja merkitse päiväys viereiseen kenttään. Ilmoita päivämäärä muodossa yyyy-mm-dd, missä yyyy = vuosi, mm = kuukausi ja dd = päivä. Voit lisätä useamman aikaviitteen painamalla Päiväys-kentän alla olevaa `+`-painiketta.  


***  

**Sääntöjenmukaisuus**  (Pakollinen kenttä)  

Otsikkoa ja päivämäärää ei tule muuttaa, mikäli ne ovat pohjassa valmiina. Mikäli palvelu ei ole Inspire-vaatimusten mukainen, valitse "Ei yhteentoimiva".

***
  
**Käyttörajoitteet**  (Pakollinen kenttä)  

Ilmoita palvelun saatavuuteen ja käyttöön liittyvät ehdot ja maksut.  

***

**Vastuutaho**  (Pakollinen kenttä)
  
Täytä tähän palvelusta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  
 
<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/resurssinYhteystaho.PNG">  

  
HUOM! Huomioi, että aineiston metatiedoista vastaavan tahon yhteystiedot täytetään erikseen.  
  
***   

**Tietoa metatiedosta** (Pakollinen kenttä)  

Täytä tähän metatietojen ylläpidosta vastaavan organisaation nimi, sähköpostiosoite ja rooli.  

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/metatiedonYhteystaho.PNG">  

***  

**Metatiedon kieli**  (Pakollinen kenttä)  

Kirjoita kenttään se kieli, jolla metatiedot on kirjoitettu. Jos kirjoituskieli on suomi, valitse kentän arvoksi `fin`. Jos käytät valmista INSPIRE-metatietopohjaa, on kenttä jo valmiiksi täytetty (oletusarvona "fin").  


## Metatietojen tallentaminen

Muista laadittuasi metatiedot tallentaa ne klikkaamalla `"Tallenna metatieto"` -painiketta. Klikkaammalla alaspäin olevaa nuolta voit myös valita tallentaa pohjan mallidokumenttina. Lisäksi, jos et halua pienestä muutoksesta metatietoon aikaleimaa, niin laita ruksi 'Pieni muutos' -kohtaan. 

![](https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/Paikkatietohakemisto_tallenna_2020.PNG)

Palvelu ei tallenna muutoksia automaattisesti. Tehdessäsi muutoksia metatietoon, muista aina tallentaa ne, jotta muutokset säilyvät ja tulevat näkyviin. Huomaa myös, että palvelu katkaisee kirjautumisen, jos et käytä sitä hetkeen. Silloin tallentamatta jääneet muutokset saattavat hävitä.
