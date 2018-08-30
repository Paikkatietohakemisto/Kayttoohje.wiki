INSPIRE-aineistojen ja -palvelujen metatietojen tulisi täyttää komission asettamat vaatimukset. Metatietojen INSPIRE-vaatimustenmukaisuuden voi testata komission metatietovalidaattorilla osoitteessa http://inspire-geoportal.ec.europa.eu/validator2/ 

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/validaattori.PNG">

Syötä isoon tekstikenttään Paikkatietohakemistossa julkaistun metatiedon osoite muodossa _http://www.paikkatietohakemisto.fi/geonetwork/srv/fin/csw?elementSetName=full&outputSchema=http://www.isotc211.org/2005/gmd&Request=GetRecordById&service=CSW&version=2.0.2&id={METATIEDON_UUID-TIEDOSTOTUNNISTE}_. Jos haluat validoida myös metatietoon linkitetyt verkkopalvelut, valitse _Probe Network Services_. Validointi käynnistetään ``Test Resource`` -painikkeella.

Voit myös avata metatietodokumentin selaimeen ja kopioida osoitteen validaattoriin. Metatiedon voit avata Paikkatietohakemistossa Metatiedon tiedot -otsikon alla olevasta Lataa metatieto -linkistä.

Painettuasi ``Test Resource`` -painiketta avautuu hetken kuluttua validointiraportti. Raportissa ensimmäinen viisari osoittaa, miten valmis metatieto on. Kun mittari muuttuu vihreäksi, on metatieto läpäissyt validoinnin.

Vihreällä pohjalla näet kohdat, joita metatiedossa tulee vielä korjata. Virheilmoitusten korjaamiseen saat vinkkejä validoinnin usein kysytyt kysymykset -sivulta.


### Validoinnin UKK
---
K: Miten korjaan virheen "_The content "" of element `<Date>` does not match the required simple type. Value "" does not match any member of union type Date_Type at column…_"? <br>
Tai "_The content of element `<TimePeriod>`: The content is incomplete. The following elements would be valid here, all in namespace http://www.opengis.net/gml: endPosition, end. at column [numero], line [numero]_"

V: Metatiedoissa on tyhjä aikaelementti, joka tulee täydentää tai poistaa. Usein tyhjäksi on saattanut jäädä INSPIRE-metatietopohjassa oleva "Ajallinen kattavuus" -elementti (kts. kuva alla). Täydennä tai poista tämä kenttä Paikkatietohakemiston editorilla.

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/ajallinen_kattavuus.png">

---
K: Miten korjaan seuraavanlaiset virheet: <br> 
"_The content "" of element `<Boolean>` does not match the required simple type. The string "" cannot be cast to a boolean at column…_"? <br>
"_In content of element <DQ_ConformanceResult>: The content is oncomplete. Expected >Q{.../gms}pass>. At column [numero], line [numero]_" <br>
"_The content model for element <DQ_ConformanceResult> does not allow character content at column [numero], line [numero]_" <br>
 <br>
V: Metatiedoissa "Sääntöjenmukaisuus" -elementtiin annetut tiedot ovat puutteelliset (kts. kuva alla). Valitse "Sääntöjenmukainen" -kohtaan "Yhteentoimiva", jos aineisto on saatavilla INSPIRE-tietotuotemäärittelyjen mukaisena. Muussa tapauksessa valitse "Ei yhteentoimiva". Kyse voi olla myös virheestä Otsikko-kentässä.

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/saantojenmukaisuus_uusi.PNG?raw=true">

---
K: Miten korjaan virheen "_The required metadata element "Coordinate Reference System" is missing._"? <br>
 <br>
V: Täydennä elementti "Projektio" (kts. kuva alla). Syöttämällä alempaan kenttään esim. arvon 3067 löydät EPSG:3067 -koordinaattijärjestelmän tiedot.

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/koordinaattijarjestelma.png">

---
K: Miten korjaan virheen "_The content "" of element `<Integer>` does not match the required simple type. Cannot convert empty string to an integer at column [numero], line [numero]_" <br>

V: Kun virheilmoitus osoittaa tietyn rivinumeron, käy tarkistamassa editorin xmlView:n kautta (löytyy oikeasta yläkulmasta Näkymä-painikkeen alta) kyseisen rivinumeron kohdalta, mistä elementistä on kyse. Sen jälkeen voit palata takaisin perusnäkymään ja tarkastaa onko kyseinen elementti jäänyt tyhjäksi tai täytetty väärin.

---
K: Miten korjaan virheen "_A keyword defining the INSPIRE Spatial Data Theme is required for Spatial Data Sets and Series but it could not be found_" <br>

V: Aineiston metatiedossa on oltava vähintään yksi Inspire-teeman avainsana. Lisää sopiva avainsana.

---
K: Miten korjaan virheen: "_A non empty lineage statement is required for Spatial Data Sets  and Spatial Data Set Series but none could be found_" <br>

V: Aineiston historiatieto on pakollinen täytettäväksi, vaikka "tähtimerkki" puuttuu. Voit esimerkiksi kuvata kentässä miltä vuodelta/vuosilta kyseinen aineisto on kerätty.