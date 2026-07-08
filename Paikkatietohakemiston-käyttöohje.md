[Paikkatietohakemisto](http://www.paikkatietohakemisto.fi/) on Maanmittauslaitoksen ylläpitämä palvelu, jossa tiedontuottajat voivat laatia ja julkaista paikkatietoaineistojensa ja -palvelujensa metatietoja. Yhtenäisesti kuvatut metatiedot mahdollistavat paikkatietojen löytämisen, vertailun ja käyttöönoton. Paikkatietohakemisto on tarkoitettu kaikkien paikkatietoaineistojen ja -palvelujen metatietojen laatimiseen, ei pelkästään INSPIRE-aineistojen ja -palvelujen.

Kun metatiedot on laadittu kerran, niitä on päivitettävä, jotta ne pysyvät ajan tasalla. Ennen kesäkuuta 2022 laaditut INSPIRE-metatiedot tulee päivittää muuttuneen metatietostandardin mukaisiksi, sama kannattaa tehdä muillekin metatiedoille. Metatiedon rakenteeseen ja sisältöön on tullut uusia vaatimuksia. Päivitys parantaa paikkatietoaineistojen ja palveluiden löydettävyyttä ja lisää käyttöä. Mallipohjat ovat standardinmukaisia. Jos validoinnissa on ongelmia, ota yhteyttä osoitteeseen [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi).
Lue lisää metatiedoista [INSPIRE-toimeenpanon tukisivustolta](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire). 

Paikkatietohakemistossa julkaistut INSPIRE-metatiedot haetaan automaattisesti [CSW-rajapintapalvelun](https://www.paikkatietohakemisto.fi/geonetwork/srv/fin/csw?service=CSW&version=2.0.2&request=GetCapabilities=) kautta [eurooppalaiseen dataportaaliin](https://data.europa.eu/en) ja [Avoindata.fi-palveluun](https://avoindata.suomi.fi/fi), jos niille on annettu avainsana avoindata.fi. 

Metatietojen hakuun ja selailuun suosittelemme käyttämään [tiedonhakupalveluja](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/tiedonhakupalvelut), kuten [Paikkatietoikkunaa](https://kartta.paikkatietoikkuna.fi/?lang=fi).

Paikkatietohakemiston käyttöliittymästä on suomen-, ruotsin- ja englanninkieliset versiot. Kielikoodi Paikkatietohakemiston linkeissä on kolmimerkkinen (fin/eng/swe). Ennen kesäkuun 2026 versionvaihtoa toimi myös kaksimerkkinen kielikoodi.  

***
> ### Kirjaudu Paikkatietohakemistoon
> Tarvitset Paikkatietohakemistoon käyttäjätunnuksen ja salasanan. Pyydä ne sähköpostitse osoitteesta [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi). Kerro sähköpostissa nimesi, sähköpostiosoitteesi ja organisaatiosi.

> ### Aineisto vai palvelu?
> Jos olet laatimassa aineiston metatietoja, tarvitset aineistolle yksilöivän tunnisteen. Pyydä se sähköpostitse osoitteesta [metatieto@maanmittauslaitos.fi](mailto:metatieto@maanmittauslaitos.fi).
>Jos olet laatimassa palvelun metatietoja, varmistathan, että siihen liittyvien paikkatietoaineistojen metatiedot on laadittu ensin. Liittyviä aineistoja ovat esimerkiksi ne, joiden tiedot ovat saatavilla palvelun kautta.

> ### Laadi metatiedot
> Täytä tarvittavat tiedot Paikkatietohakemistossa. Tarkista käyttöohjeesta, miten pääset luomaan uuden metatietodokumentin tai muokkaamaan aiemmin luotuja metatietoja. Muista tallentaa välillä. INSPIRE-direktiivin vaatimusten mukaiset metatiedot kuvataan parinkymmenen metatietoelementin avulla.

> ### Tarkista metatietojen oikeellisuus
> Tarkista lopuksi metatietojen oikeellisuus validoimalla ne Paikkatietohakemiston validointityökalulla ja tee tarvittavat korjaukset. Kun validoinnissa ei ilmene virheitä, metatiedot ovat INSPIRE-vaatimusten mukaiset.

> ### Julkaise metatiedot
> Kun olet julkaissut metatiedot, ne voidaan esittää kaikille avoimen ja maksuttoman hakupalvelun kautta esimerkiksi [tiedonhakupalveluissa](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteentoimivuus/inspire/tiedonhakupalvelut). Muista päivittää metatiedot tarvittaessa.

***
   
### Ohjeita metatietojen laatimiseen

* Katso ohjeet tämän sivun oikean laidan sisällysluettelosta
* [Mitä ovat metatiedot?](https://www.maanmittauslaitos.fi/kartat-ja-paikkatieto/paikkatietojen-yhteiskaytto/inspire/metatiedot)
* [JHS-suositus: "Paikkatietoaineistojen ja -palveluiden metatiedot"](https://geoforum.fi/jhs-158-paikkatietoaineistojen-ja-palveluiden-metatiedot/)

***

### Paikkatietohakemiston ylläpito

* Paikkatietohakemiston sisällön ylläpidosta vastaavat tiedontuottajat
* Paikkatietohakemiston teknisestä ylläpidosta vastaa Maanmittauslaitos. Yhteystiedot: 
metatieto@maanmittauslaitos.fi 
* Paikkatietohakemisto perustuu avoimen lähdekoodin [GeoNetwork-ohjelmistoon](https://geonetwork-opensource.org/docs.html).

***

### Tekniikkaa

Paikkatietohakemisto perustuu Geonetwork-nimiseen avoimen lähdekoodin ohjelmistoon, ja se tarjoaa metatiedot Open Geospatial Consortiumin (OGC) [Catalog Service for the Web (CSW)](https://www.ogc.org/standards/cat) -standardin mukaisesta rajapinnasta.