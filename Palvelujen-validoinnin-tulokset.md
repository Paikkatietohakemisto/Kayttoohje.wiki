Paikkatietohakemiston validointityökalu tuottaa validointiraportin. 

Validointiraportissa on vihreällä pohjalla kuvattu virheettömät metatiedot ja punaisella pohjalla virheelliset metatiedot. Keltaisella on kuvattu metatiedot, joita ei voida tarkistaa automaattisesti, vaan tiedontuottajan on itse tarkistettava, että metatieto on laadittu ohjeiden mukaisesti. Validointi menee läpi, vaikka keltaisella kohdalla merkittyjä kohtia ei olisi korjattu. 

Alla on käyty läpi [palvelujen metatietojen](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-palvelun-metatiedot) validointiraportti kohta kohdalta. Jokaiseen kohtaan on liitetty linkki käyttöohjeen kohtaan, josta voit tarkistaa, miten kyseinen metatietoelementti pitäisi olla ilmoitettu.

Jos olet validoimassa aineistojen metatietoja, siirry aineistojen metatietojen validointiraportin tulkintaohjeeseen. Validointityökalun käytöstä on erillinen ohje. 

Jos ohjekaan ei auta, älä hakkaa päätäsi seinään, vaan lähetä meille sähköpostia metatieto@maanmittauslaitos.fi. Autamme mielellämme.

***

# Common requirements for ISO/TC 19139:2007 based INSPIRE metadata records
## General requirements (Yleiset vaatimukset)
Kohta: md common req C.1: XML Schema <br/>
Ohje: Tarkista, että metatietolomakkeeseen ei ole jäänyt kenttiä täyttämättä. Usein esimerkiksi [aikaviite](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#aikaviite) on saattanut jäädä täydentämättä. Jos et keksi, mistä virheilmoitus johtuu, ota yhteyttä INSPIRE-sihteeristöön.

Kohta: md common req C.2: Root Element <br/>
Ohje: Tätä virhettä ei pitäisi Paikkatietohakemiston metatiedoilla ilmetä. Jos virheilmoitus kuitenkin on, etkä keksi, mistä virheilmoitus johtuu, ota yhteyttä INSPIRE-sihteeristöön.

Kohta: md common req c.5: Language Code <br/>
Ohje: Tarkista, että [metatiedon kieli](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#metatiedon-kieli) on ilmoitettu oikein.

Kohta: md common req C.6: Metadata Point of Contact <br/>
Ohje: Tarkista, että [metatiedon yhteystaho](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#metatiedon-yhteystaho) on ilmoitettu oikein.

Kohta: md common req C.6: Metadata Date <br/>
Ohje: Tarkista, että [metatiedon päivämäärä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#metatiedon-p%C3%A4iv%C3%A4m%C3%A4%C3%A4r%C3%A4) on ilmoitettu oikein.

## Identification (Yksilöiminen)
Kohta: md common req C.8: Resource Title <br/>
Ohje: Tarkista, että [resurssin nimi](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#nimi) ei ole tyhjä.

Kohta: md common req C.9: Resource Abstract <br/>
Ohje: Tarkista, että [resurssin tiivistelmä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#tiivistelm%C3%A4) ei ole tyhjä.

Kohta: md common req C.10: Responsible Organisation <br/>
Ohje: Tarkista, että [vastuuorganisaation tiedot](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#vastuuorganisaatio) on ilmoitettu oikein.

Kohta: md common req C.11: Temporal Reference <br/>
Ohje: Tarkista, että [aikaviite](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#aikaviite) on ilmoitettu oikein.

Kohta: md common req C.12: Max One Date of Creation <br/>
Ohje: Tarkista, että [aikaviitteenä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#aikaviite) on määritelty enintään yksi luontipäivä.

Kohta: md common req C.13: Not more than one Date of Last Revision <br/>
Ohje: Tarkista, että [aikaviitteenä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#aikaviite) on määritelty enintään yksi viimeisin päivitysajankohta. 

Kohta: md common req C.14: Temporal Extent <br/>
Ohje: Tarkista, että [aikaviitteenä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#aikaviite) annettu ajallinen kattavuus on ilmoitettu oikein.

Kohta: md common req C.15: Keyword Originating CV <br/>
Ohje: Tarkista, että on asiasanaston tiedot on liitetty [avainsanoihin](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#avainsanat) oikein.

Kohta: md common req C.16: Group Keywords by CV <br/>
Ohje: Tarkista, että samasta asiasanastosta peräisin olevat [avainsanat](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#avainsanat) on ryhmitelty saman asiasanaston alle.

Kohta: md common req C.17: Limitations on Public Access <br/>
Ohje: Tarkista, että [saatavuusrajoitteet](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#saatavuusrajoitteet) on ilmoitettu oikein.

Kohta: md common req C.18: Conditions for Access and Use <br/>
Ohje: Tarkista, että [käyttörajoitteet](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#k%C3%A4ytt%C3%B6rajoitteet) on ilmoitettu oikein.

Kohta: md common req C.19: Geographical Bounding Box <br/>
Ohje: Tarkista, että [maantieteellinen kattavuus](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#maantieteellinen-kattavuus) on ilmoitettu minimisuorakaiteena. 

## Data Quality (Laatu)
Kohta: md common req C.20: Dataset Conformity <br/>
Ohje: Tarkista, että metatietodokumentissa on ilmoitettu [sääntöjenmukaisuus](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#s%C3%A4%C3%A4nt%C3%B6jenmukaisuus).

Kohta: md common req C.21: Dataset Conformity Specifications <br/>
Ohje: Tarkista, että [sääntöjenmukaisuudelle](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#s%C3%A4%C3%A4nt%C3%B6jenmukaisuus) on määritelty viittaus INSPIRE-asetukseen, ja että viittauksessa on määritelty asetuksen otsikko ja päivämäärä.

Kohta: md common req C.22: Dataset Conformity Degree <br/>
Ohje: Tarkista, että [sääntöjenmukaisuudelle](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#s%C3%A4%C3%A4nt%C3%B6jenmukaisuus) on määritelty aste.

# Conformance Class 3: INSPIRE Spatial Data Service baseline metadata
## General metadata (Yleiset metatiedot)
Kohta: md datasets-and-series 1.1: Resource Type <br/>
Ohje: Tarkista, että [resurssin tyyppi](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#resurssin-tyyppi) on palvelu.

## Identification (Yksilöiminen)
Kohta: md sds 3.2: Service Identification Element <br/>
Ohje: Tätä virhettä ei pitäisi Paikkatietohakemiston metatiedoilla ilmetä. Jos virheilmoitus kuitenkin ilmenee, ota yhteyttä INSPIRE-sihteeristöön.

Kohta: md sds 3.3: Spatial Resolution <br/>
Ohje: Tämä näytetään yleensä keltaisena. Kyseessä on vain muistutus, että sijaintitiedon erotuskyky on kuvattava [tiivistelmässä](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#tiivistelm%C3%A4), jos erotuskykyä on rajoitettu.

Kohta: md sds 3.4: Spatial Data Service Category <br/>
Ohje: Tarkista, että palvelulle on määritelty vähintään yksi paikkatietopalvelujen luokittelua kuvaava [avainsana](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#avainsanat) Classification of Spatial Data Services -asiasanastosta.

Kohta: md sds 3.5: Spatial Data Service Type <br/>
Ohje: Tarkista, että palvelulle on määritelty [paikkatietopalvelun tyyppi](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#paikkatietopalvelun-tyyppi).

Kohta: md sds 3.6: Coupled Resource <br/>
Ohje: Tarkista, että palvelun metatietoihin on lisätty [liitännäisresurssit](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#liit%C3%A4nn%C3%A4isresurssi) eli linkit palvelun kautta saatavilla olevien aineistojen metatietoihin. Tarkista, että liitännäisresurssin osoite ei ole tyhjä.

## Distribution (Jakelutiedot)
Kohta: md sds 3.7: Resource Locator <br/>
Ohje: Tarkista, että palvelun metatietoihin on määritelty [resurssin osoite](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#resurssin-osoite) eli linkki palveluun. Tarkista, että osoite ei ole tyhjä.

# Conformance Class 4: INSPIRE Network Services Metadata
## Identification (Yksilöiminen)
Kohta: md ns 4.1: Spatial Data Service Type <br/>
Ohje: Tarkista, että [paikkatietopalvelun tyyppi](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Laadi-tai-päivitä-palvelun-metatiedot#paikkatietopalvelun-tyyppi) on jokin Suositellut arvot -valikossa määritellyistä.