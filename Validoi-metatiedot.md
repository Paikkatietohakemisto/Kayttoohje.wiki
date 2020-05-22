
[![Video: Näin validoit INSPIRE-metatiedot](https://i9.ytimg.com/vi/zwM8CRpTZtg/mqdefault.jpg)](https://www.youtube.com/watch?v=zwM8CRpTZtg "Näin validoit INSPIRE-metatiedot")



INSPIRE-aineistojen ja -palvelujen metatietojen tulisi täyttää komission asettamat vaatimukset. Metatietojen INSPIRE-vaatimustenmukaisuuden voi testata itse Paikkatietoalustan INSPIRE-validointipalvelulla osoitteessa https://beta.paikkatietoalusta.fi/validointipalvelu/. Ohjeet validointipalvelun käyttöön löydät sivulta https://beta.paikkatietoalusta.fi/ohjeet/PTA-ohjeet-inspire

Kaikki Paikkatietohakemiston metatiedot, joissa ei ole käytetty "Ei-Inspire" -avainsanaa harvestoidaan säännöllisesti komission ylläpitämään INSPIRE-Geoportaaliin: https://inspire-geoportal.ec.europa.eu/. Harvestoinnin yhteydessä metatiedot validoidaan ja validointitulokset julkaistaan INSPIRE Resource Browser -palvelussa. Ohjeet validointiraporttien selailuun Resource Browserilla: https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/INSPIRE-Resource-Browser. HUOM! Proxy Browserin validointiraportit päivittyvät vasta, kun koko Paikkatietohakemiston sisältö harvestoidaan uudelleen Geoportaaliin. Jos haluat nopeuttaa validointiraportin päivittymistä, ota yhteyttä INSPIRE-sihteeristöön.

Aineistojen ja palvelujen näkyvyys oikein edellyttää, että Paikkatietohakemiston metatietojen lisäksi myös aineistoa tarjoavat rajapintapalvelut on INSPIREn teknisten ohjeiden mukaisesti toteutettu. Näkyvyys Geoportaalissa edellyttää erityistä tarkkaavuutta metatietojen ja rajapintapalvelujen GetCapabilities -viestien välisten linkitysten toteuttamiseen. Linkitysten toimivuuteen liittyviä virheraportteja voi katsoa Proxy Browser -palvelusta. Linkitysten testaamiseen on kehitteillä myös käyttäjäystävällisempi Linkage Checker -palvelu, jonka beta-versiota voit kokeilla osoitteessa https://inspire-geoportal.ec.europa.eu/linkagechecker.html. Jos haluat lisätietoja Linkage Checker -palvelusta, ota yhteyttä INSPIRE-sihteeristöön.
