INSPIRE-aineistojen ja -palvelujen metatietojen tulisi täyttää komission asettamat vaatimukset. Metatietojen INSPIRE-vaatimustenmukaisuuden voi testata komission metatietovalidaattorilla osoitteessa http://inspire-geoportal.ec.europa.eu/validator2/ 

> Huom! Palvelussa päivityksiä huhtikuussa. Validaattorin tilalle tulossa uusi Linkage Checker -palvelu, jonka avulla voi aiempaa paremmin validoida aineistojen ja palvelujen kytkentää. Vanha validaattori on edelleen pystyssä, mutta sen toiminnassa voi olla häiriöitä: http://inspire-geoportal.ec.europa.eu/validator2/validator2.html.old

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/validaattori.PNG">

Syötä isoon tekstikenttään Paikkatietohakemistossa julkaistun metatiedon osoite muodossa _http://www.paikkatietohakemisto.fi/geonetwork/srv/fin/csw?elementSetName=full&outputSchema=http://www.isotc211.org/2005/gmd&Request=GetRecordById&service=CSW&version=2.0.2&id={METATIEDON_UUID-TIEDOSTOTUNNISTE}_. Jos haluat validoida myös metatietoon linkitetyt verkkopalvelut, valitse _Probe Network Services_. Validointi käynnistetään ``Test Resource`` -painikkeella.

Voit myös avata metatietodokumentin selaimeen ja kopioida osoitteen validaattoriin. Metatiedon voit avata Paikkatietohakemistossa Metatiedon tiedot -otsikon alla olevasta Lataa metatieto -linkistä.

Painettuasi ``Test Resource`` -painiketta avautuu hetken kuluttua validointiraportti. Raportissa ensimmäinen mittari osoittaa, miten valmis metatieto on. Kun mittari muuttuu vihreäksi, on metatieto läpäissyt validoinnin.

Vihreällä pohjalla näet kohdat, joita metatiedossa tulee vielä korjata. Virheilmoitusten korjaamiseen saat vinkkejä [validoinnin usein kysytyt kysymykset (UKK)](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Validoinnin-UKK) -sivulta.
