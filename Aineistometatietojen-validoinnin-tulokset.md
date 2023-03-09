Paikkatietohakemiston validointityökalu tuottaa validointiraportin, jossa on vihreällä pohjalla kuvattu virheettömät metatiedot ja punaisella pohjalla virheelliset metatiedot.

Alla on käyty läpi validointiraportti kohta kohdalta. Jokaiseen kohtaan on liitetty linkki tämän käyttöohjeen kohtaan, josta voit tarkistaa, miten kyseinen metatietoelementti pitäisi olla ilmoitettu. 

Jos ohjekaan ei auta, älä hakkaa päätäsi seinään, vaan lähetä meille sähköpostia metatieto@maanmittauslaitos.fi. Autamme mielellämme.

*** 

## Common requirements for ISO/TC 19139:2007 based INSPIRE metadata records

### General requirements (Yleiset vaatimukset)

Kohta: md common req C.1: XML Schema <br/>
Ohje: Tarkista, että metatietolomakkeeseen ei ole jäänyt kenttiä täyttämättä. Usein esimerkiksi [aikaviite](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#aikaviite) on saattanut jäädä täydentämättä. Jos et keksi, mistä virheilmoitus johtuu, ota yhteyttä INSPIRE-sihteeristöön.

Kohta: md common req C.2: Root Element <br/>
Ohje: Tätä virhettä ei pitäisi Paikkatietohakemiston metatiedoilla ilmetä. Jos virheilmoitus kuitenkin on, etkä keksi, mistä virheilmoitus johtuu, ota yhteyttä INSPIRE-sihteeristöön.

Kohta: md common req C.5: Language Code <br/>
Ohje: Tarkista, että [metatiedon kieli](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#metatiedon-kieli) ja [resurssin kieli](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#resurssin-kieli) on ilmoitettu oikein.

Kohta: md common req C.6: Metadata Point of Contact <br/>
Ohje: Tarkista, että [metatiedon yhteystaho](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#metatiedon-yhteystaho) on ilmoitettu oikein.

Kohta: md common req C.7: Metadata Date <br/>
Ohje: Tarkista, että [metatiedon päivämäärä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#aikaviite) on ilmoitettu oikein.

#### Identification (Yksilöiminen)

Kohta: md common req C.8: Resource Title <br/>
Ohje: Tarkista, että [resurssin nimi](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#nimi) ei ole tyhjä.

Kohta: md common req C.9: Resource Abstract <br/>
Ohje: Tarkista, että [resurssin tiivistelmä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#resurssin-tiivistelma) ei ole tyhjä.

Kohta: md common req C.10: Responsible Organisation <br/>
Ohje: Tarkista, että [vastuuorganisaation tiedot](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#vastuuorganisaatio) on ilmoitettu oikein.

Kohta: md common req C.11: Temporal Reference <br/>
Ohje: Tarkista, että [aikaviite](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#aikaviite) on ilmoitettu oikein.

Kohta: md common req C.12: Max One Date of Creation <br/>
Ohje: Tarkista, että metatietodokumentissa on määritelty enintään yksi luontipäivä. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#aikaviite).

Kohta: md common req C.13: Not more than one Date of Last Revision <br/>
Ohje: Tarkista, että metatietodokumentissa on määritelty enintään yksi viimeisin päivitysajankohta. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#aikaviite).

Kohta: md common req C.14: Temporal Reference <br/>
Ohje: Tarkista, että ajallinen kattavuus on ilmoitettu oikein. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#aikaviite).

Kohta: md common req C.15: Keyword Originating CV <br/>
Ohje: Tarkista, että asiasanaston tiedot on liitetty oikein. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#avainsanat).

Kohta: md common req C.16: Group Keywords by CV <br/>
Ohje: Tarkista, että samasta asiasanastosta peräisin olevat avainsanat on ryhmitelty saman asiasanaston alle. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#avainsanat).

Kohta: md common req C.17: Limitations on Public Access <br/>
Ohje: Tarkista, että julkisen saatavuuden rajoitteet on ilmoitettu oikein. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#käytön-ja-saatavuuden-rajoitteet).

Kohta: md common req C.18: Limitations on Public Access <br/>
Ohje: Tarkista, että käytön rajoitteet on ilmoitettu oikein. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#käytön-ja-saatavuuden-rajoitteet).

Kohta: md common req C.19: Geographical Bounding Box <br/>
Ohje: Tarkista, että maantieteellinen kattavuus on ilmoitettu minimisuorakaiteena. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#maantieteellinen-kattavuus).

### Data Quality (Laatu)

Kohta: md common req C.20: Dataset Conformity <br/>
Ohje: Tarkista, että metatietodokumentissa on ilmoitettu [sääntöjenmukaisuus](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#sääntöjenmukaisuus).

Kohta: md common req C.21: Dataset Conformity Specifications <br/>
Ohje: Tarkista, että sääntöjenmukaisuudelle on määritelty viittaus INSPIRE-asetukseen, ja että viittauksessa on määritelty asetuksen otsikko ja päivämäärä. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#sääntöjenmukaisuus).

Kohta: md common req C.22: Dataset Conformity Degree <br/>
Ohje: Tarkista, että sääntöjenmukaisuudelle on määritelty aste. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#sääntöjenmukaisuus).

## Conformance Class 1: INSPIRE datasets and data set series baseline metadata

### General metadata (Yleiset metatiedot)

Kohta: md datasets-and-series 1.1: Resource Type <br/>
Ohje: Tarkista, että [resurssin tyyppi](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#resurssin-tyyppi) on tietoaineisto tai tietoaineistosarja.

### Identification (Yksilöiminen)

Kohta: md datasets-and-series 1.2: Only One Data Identification
Ohje: Tarkista, että aineistolla on vain yksi [yksilöivä resurssitunniste](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#yksilöivä-resurssitunniste).

Kohta: md datasets-and-series 1.3: Dataset UUID <br/>
Ohje: Tarkista, että aineiston [yksilöivä resurssitunniste](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#yksilöivä-resurssitunniste) on ilmoitettu oikein. Voit varmistaa sähköpostitse osoitteesta metatieto@maanmittauslaitos.fi, että numerosarja on oikein. 

Kohta: md datasets-and-series 1.4: INSPIRE Theme Keyword <br/>
Ohje: Tarkista, että yksi avainsana on INSPIRE-teema. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#avainsanat).

Kohta: md datasets-and-series 1.5: Spatial Resolution <br/>
Ohje: Tarkista, että sijaintitiedon erotuskyky on ilmoitettu joko mittakaavan nimittäjänä tai näytetiheytenä. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#sijaintitiedon-erotuskyky).

Kohta: md datasets-and-series 1.6: Resource Language <br/>
Ohje: Tarkista, että [resurssin kieli](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#resurssin-kieli) on ilmoitettu oikein.

Kohta: md datasets-and-series 1.7: Topic Category <br/>
Ohje: Tarkista, että aineistolle on määritelty vähintään yksi [aiheluokka](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#aiheluokka).

### Distribution (Jakelutiedot)

Kohta: md datasets-and-series 1.8: Resource Locator <br/>
Ohje: Tarkista, että [resurssin osoite](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#resurssin-osoite) toimii ja on ilmoitettu oikein.

Kohta: md datasets-and-series 1.9: Data Quality Info Section
Ohje: Tarkista JHS-näkymästä, että laatuelementtejä on vain yksi. Tarkista, että raportoinnin laajuuden hierarkiataso on tietoaineisto tai tietoaineistosarja.

Kohta: md datasets-and-series 1.10: Dataset Conformity <br/>
Ohje: Tarkista, että [sääntöjenmukaisuus](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#sääntöjenmukaisuus) on ilmoitettu oikein. 

Kohta: md datasets-and-series 1.11: Lineage <br/>
Ohje: Tarkista, että [historiatieto](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#historiatieto) on ilmoitettu oikein. Jos elementti puuttuu, lisää se JHS-näkymästä Laatu-välilehdeltä ja kirjoita kuvaus aineiston historiasta. JHS-näkymästä pääset myös poistamaan mahdollisen ylimääräisen historia-elementin, sillä niitä voi olla vain yksi. 

## Conformance Class 2: INSPIRE data sets and data set series interoperability metadata

### General metadata (Yleiset metatiedot)

Kohta: md isdss 2.1: Coordinate Reference System <br/>
Ohje: Tarkista, että [vertausjärjestelmä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#vertausjärjestelmä) on ilmoitettu oikein.

Kohta: md isdss 2.2: Coordinate Reference System Identifiers <br/>
Ohje: Tarkista, että vertausjärjestelmän tunniste on standardin mukainen. [Katso ohje](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#vertausjärjestelmä).

Kohta: md isdss 2.3: Temporal Reference Systems <br/>
Ohje: Tarkista, että [vertausjärjestelmä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#vertausjärjestelmä) on ilmoitettu oikein.

### Identification (Yksilöiminen)

Kohta: md isdss 2.4: Spatial Representation Type <br/>
Ohje: Tarkista, että [sijaintitiedon esitystapa](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#sijaintitiedon-esitystapa) on ilmoitettu oikein.

Kohta: md isdss 2.5: Character Encoding 
Ohje: Tarkista, että [merkistön koodaus] (https://github.com/inspire-eu-validation/metadata/blob/2.0/isdss/character-encoding.md) on ilmoitettu oikein.

Kohta: md isdss 2.6: Data Encoding <br/>
Ohje: Tarkista, että [aineiston koodaus](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-aineiston-metatiedot#koodaus) on ilmoitettu oikein.

### Data Quality (Laatu)

Kohta: md isdss 2.7: Topological Consistency Quantitative Results
Ohje: Tarkista, että [tulokset](https://github.com/inspire-eu-validation/metadata/blob/2.0/isdss/topological-consistency-quantitative-results.md) on ilmoitettu oikein.

Kohta: md isdss 2.7: Topological Consistency Descriptive Results
Ohje: Tarkista, että [tulokset](https://github.com/inspire-eu-validation/metadata/blob/2.0/isdss/topological-consistency-descriptive-results.md) on ilmoitettu oikein.


## Conformance Class 2b: INSPIRE data sets and data set series metadata for Monitoring

### Monitoring requirements

Kohta: M.1: Spatial scope keyword <br/>
Ohje: Tarkista, että [alueellinen laajuus] (https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-p%C3%A4ivit%C3%A4-aineiston-metatiedot#alueellinen-laajuus) on ilmoitettu oikein.

Kohta: M.2. Priority Datasets Keyword <br/>
Ohje: Tarkista, että [priority dataset keyword] (https://github.com/inspire-eu-validation/metadata/blob/2.0/monitoring/priority-datasets.md) on ilmoitettu oikein, mikäli on kyseessä aineistosta, joka kuuluu johonkin ympäristödirektiivin piiriin.




