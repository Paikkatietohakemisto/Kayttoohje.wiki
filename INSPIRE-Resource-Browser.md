INSPIRE Geoportal Resource Browserin kautta pääset tarkastelemaan metatietojasi kootusti. Voit selvittää, missä metatiedoissa on vielä puutteita ja nähdä tiedot raportilla. Tämä helpottaa työtäsi, kun siirryt korjaamaan metatietoja Paikkatietohakemistoon. <br>

Resource Browseriin pääset osoitteessa: <br>
http://inspire-geoportal.ec.europa.eu/proxybrowser/#q=*%3A*

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/ResourceBrowser.PNG?raw=true">

Valitse ylhäältä Filter-otsikon alta kohta `errors`, jolloin hakutuloksiin suodattuvat vain ne aineistot, jotka ovat virheellisiä eivätkä läpäise validointia.
Valitse myös `Only metadata resources`, jolloin saat hakutuloksiin ainoastaan metatietodokumentit, etkä esimerkiksi aineistotasoja. <br>

Add selection criteria -otsikon alta valitse Country -välilehdeltä ensin Suomen aineistot, `fi`. Sen jälkeen palaa MD-välilehdelle, jossa alaspäin selaamalla löydät valikon `Responsible Organisations`, mistä voit valita oman organisaatiosi.<br>

Nyt pystyt selaamaan oman organisaatiosi metatietoja, joissa on puutteita.

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/ResourceBrowser_2.PNG?raw=true"> <br>


Metatiedon otsikon alla on kolme sinistä linkkiä, joista valitse `Evaluation report`. Raportissa ensimmäinen viisari osoittaa, miten valmis metatieto on. Kun mittari muuttuu vihreäksi, on metatieto läpäissyt validoinnin.

Vihreällä pohjalla näet kohdat, joita metatiedossa tulee vielä korjata. Näihin saat vinkkejä [validoinnin usein kysytyt kysymykset (UKK)](https://github.com/Paikkatietohakemisto/Kayttoohje/wiki/Validoinnin-UKK) -sivulta.

<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/EvaluationReport.PNG?raw=true"> <br>


Kun olet valmis siirtymään metatiedon korjaukseen Paikkatietohakemistossa, kelaa evaluointiraporttia alaspäin, kunnes löydät kirkkaamman vihreällä pohjalla olevan .xml-raportin. Klikkaa se auki ensimmäisen rivin alussa olevasta +-merkistä. Kohdan <gco:CharacterString> alla on metatiedon tunniste, jonka avulla voit hakea aineiston suoraan Paikkatietohakemistosta.


<img src="https://github.com/Paikkatietohakemisto/Kayttoohje/blob/master/img/ResourceBrowser_metatietolinkki.PNG?raw=true"> <br>


Kun olet tehnyt korjaukset Paikkatietohakemistossa, validointiraportit eivät päivity heti, vaan raportin päivitys edellyttää koko Paikkatietohakemiston sisällön harvestoinnin uudelleen Geoportaaliin. Harvestointi ajetaan säännöllisesti, mutta jos haluat nopeuttaa harvestointia, niin ota yhteyttä INSPIRE-sihteeristöön. Jos haluat heti käydä validoimassa metatiedon, voit tehdä sen Paikkatietoalustan [metatietovalidaattorilla](http://www.paikkatietoalusta.fi/tiedontuottajille/validointipalvelu ). Validoinnin tuloksena saamastasi raportista voit tarkistaa, läpäisikö metatietosi validoinnin, vai vieläkö tarvitaan korjauksia.