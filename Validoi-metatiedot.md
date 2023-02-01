Tarkista metatietojen oikeellisuus tallennuksen jälkeen Paikkatietohakemiston validointityökalulla ja tee tarvittavat korjaukset. Kun validoinnissa ei ilmene virheitä, metatiedot ovat INSPIRE-vaatimusten mukaiset. Vaatimusten mukaiset metatiedot löytyvät helpommin ja niistä selviävät käyttäjän kannalta oleelliset tiedot.

Paikkatietohakemiston validointityökalu tekee samat testit kuin Euroopan komission ylläpitämä INSPIRE-validaattori. Validaattori käy kohta kohdalta läpi metatietoelementit ja tarkistaa, että ne täyttävät INSPIRE-direktiivin vaatimukset metatiedoille.

# Tee validointi näin

[Katso videolta, jolla opastamme miten validointityökalu toimii.](https://youtu.be/zwM8CRpTZtg)

Paikkatietohakemistosta löytyvä validointipalvelu (validaattori) tarkistaa, että metatiedot täyttävät kaikki INSPIRE-direktiivin vaatimukset metatiedoille. Se testaa jokaisen metatietoelementin erikseen. Vastaavat testit tehdään kaikille INSPIRE-aineistoille ja -palveluille [Euroopan komission INSPIRE-validaattorissa]( https://inspire.ec.europa.eu/validator/test-selection/index.html), josta on käytettävissä myös sen ns. [Stanging instanssi](http://staging-inspire-validator.eu-west-1.elasticbeanstalk.com/etf-webapp/home/index.html).

Voit validoida metatiedot Paikkatietoikkunassa, kun ne ovat muokkaustilassa. Tallenna työsi ennen validointia ``"Tallenna metatiedot"`` -painikkeesta).  

Käynnistä validointi valitsemalla ajettava testi ja odota hetki.
* ``aineistometatiedot (TG version 2.0 - Data sets and series)``
* ``katselu- ja latauspalvelumetatiedot (TG version 2.0 - Network services)``
* ``paikkatietopalvelumetatiedot (TG version 2.0 - Invocabele SDS services)``

**Huom!**
Jos laadit metatiedot aineistolle tai palvelulle, joka ei kuulu INSPIRE-direktiivin piiriin, lisää metatietoihin avainsana "Ei-Inspire". Tällöin metatietoja ei tarvitse validoida INSPIRE-vaatimusten mukaan ja ne eivät vaikuta Suomen INSPIRE-seurannan tuloksiin. Paikkatietohakemistossa julkaistut INSPIRE-metatiedot haetaan nimittäin automaattisesti CSW-rajapintapalvelun kautta Euroopan komission ylläpitämään [INSPIRE Geoportal](https://inspire-geoportal.ec.europa.eu/) -palveluun. Tämä koskee tosiaan ainoastaan niitä metatietoja, joille ei ole asetettu avainsanaksi "Ei-Inspire"-avainsanaa.

# Menikö validointi läpi?

Metatietodokumentin vasemmalla puolella olevalla symbolilla on kuvattu, onko metatietodokumentti läpäissyt validoinnin.

* Vihreä: Dokumentille on tehty validointi ja sen mukaan dokumentti on vaatimusten mukainen.
* Punainen: Dokumentille on tehty validointi ja sen mukaan dokumentissa on virheitä.
* Harmaa: Dokumentille ei ole tehty validointia.

Validointityökalu tekee validointiraportin, jossa on kuvattu, onko metatiedoissa virheitä. Mikäli validointitulos on PASSED tai PASSED_MANUAL, tarkoittaa se, että metatieto läpäisi validoinnin. Jos tuloksena tulee FAILED, avaa validointitulos ja katso punaisella olevat kohdat ja niihin liittyvät vihjetiedot. 
Virheettömät kohdat on merkitty vihreällä ja virheelliset punaisella. Jos raportissa ei ole punaisella merkittyjä kohtia, validointi on mennyt läpi ja metatietodokumentti täyttää INSPIRE-direktiivin vaatimukset.

# Korjaa mahdolliset virheet

* [Aineistometatietojen validointiraportin tulkinta](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Aineistometatietojen-validoinnin-tulokset)
* [Palvelumetatietojen metatietoraportin tulkinta](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Palvelumetatietojen-validoinnin-tulokset)

Voit etsiä ja tarkastella validoinnin tuloksia myös [Resource Browser -palvelulla](https://inspire-geoportal.ec.europa.eu/proxybrowser/#q=*%3A*). Metatietojen ja katselu- ja latauspalvelujen väliset linkitykset voit tarkistaa [Linkage Checker -työkalulla](https://inspire-geoportal.ec.europa.eu/linkagechecker.html).
