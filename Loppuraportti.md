## NodeJS-Multiplayer

* WWW-palvelinohjelmoinnin harjoitustyö
* Aleksi Vuorela (H8346 / IIO14S1)

## Johdanto

Suurin osa loppuraportilta vaadituista asioista löytyy jo [Suunnitelmasta](https://github.com/vuoale/NodeJS-Multiplayer/wiki/Suunnitelma), joka on tehty Ohjelmistosuunnittelu-kurssin harjoitustyönä. Tämän vuoksi suunnitelmaan on panostettu huomattavasti tavallista enemmän. Suunnitelmaa on tehty jatkuvasti projektin edetessä, ja kaikki suunnitelluista asioista on myös toteutettu lopulliseen peliin. Siispä kannattaa lukea aluksi suunnitelma läpi kokonaan, sillä en lähde kopioimaan sitä tähän, vaan keskityn teknisen toteutuksen kuvaamiseen sekä loppu analyysiin.

## Tekninen toteutus

### Koodista

Koodi on kommentoitu ehkä vähän turhankin tarkasti. Syynä tähän on, että NodeJS:ää koodaamatonkin ymmärtäisi, mitä oikein tapahtuu. En itsekään ollut koodannut NodeJS:ää ennen tätä, joten tarkka kommentointi oli myös itseäni varten, jotta olisin täysin perillä kaikesta.

Koodi on jaettu kahteen tiedostoon. Kaikki serveri puolen koodi löytyy juurihakemistossa olevasta **app.js** -tiedostosta. Clientti puolen koodi taas löytyy **client/index.html** -tiedostosta.

### Pelistä

Kyseessähän on palvelinohjelmoinnin kurssi, joten keskityin pelissä täysin multiplayer-aspektiin, en ulkonäköön tai pelimekaniikkoihin. Tästä syystä peli on aika karun näköinen eikä siinä ole juurikaan tekemistä. Seuraavaksi käyn läpi alueittain pelin toiminnan yleisellä tasolla.

### Kommunikaatio

Pelin kommunikaatio voidaan jakaa kahteen osaan: **tiedosto** ja **paketti** -kommunikaatioon.

Tiedosto-kommunikaatio tarkoittaa sitä, kun client pyytää serveriltä jotakin tiedostoa, esimerkiksi _playerImage.png_. Tiedosto-kommunikaation hoitaa **ExpressJS**, ja sen käyttö jää vain noin kymmenelle koodi riville app.js:än alussa. Tämä johtuu siitä, että pelissä on vain yksi web-sivu (index.html), jota client pyytää.

Paketti-kommunikaatio taas tarkoittaa clientin ja serverin välillä tapahtuvaa tiedonsiirtoa. Esimerkiksi client lähettää dataa serverille, kun inputtia tapahtuu asiakaspäässä. Serveri päässä lasketaan inputista johtuva pelaajan sijainnin muutos, ja lähetetään kaikille clienteille datana uusi sijainti, johon pelaaja sitten piirretään. Paketti-kommunikaatio on hyvin keskeisessä roolissa, ja sen hoitaa **Socket.IO**, josta seuraavaksi tarkemmin.

### Socket.IO

Socket.IO on kaikista suosituin WebSocket-framework tällä hetkellä. Sen toiminta voidaan jakaa kahteen osaan: viestien **kuuntelu** (`socket.on`) ja viestien **lähetys** (`socket.emit`). Nämä toimivat molempiin suuntiin:
* Serveri lähettää viestin -> client kuuntelee TAI
* Client lähettää viestin -> serveri kuuntelee

Viestien mukana voidaan lähettää dataa, ja vastaanotetulla datalla voidaan tehdä mitä lystää. Esimerkiksi serveri ei tiedä, milloin client painaa vaikkapa oikeallepäin näppäintä, vaan clientin täytyy lähettää viesti serverille aina kun inputtia tapahtuu. Pieni esimerkki koodistani demonstroimaan tätä:

**index.html**
>     document.onkeydown = function(event){

>         if(event.keyCode === 68) //d

>             socket.emit('keyPress',{inputId:'right',state:true});

>         else if ...

Tätä funktiota kutsutaan aina, kun näppäintä painetaan. Mikäli painettu näppäin on `D`, lähetetään viesti serverille nimeltä `keyPress`, ja viestin datana lähetetään `inputId:'right'` kuvaamaan oikeallepäin liikkumisen näppäintä, sekä `state:true`, joka kertoo, että näppäin on painettu alas (`state:false` lähetetään, kun näppäin nousee takaisin ylös).

**app.js**
>     socket.on('keyPress',function(data){

>         if(data.inputId === 'right')

>             player.pressingRight = data.state;

>         else if ...

Tässä taas on serveri puolen koodia, jossa kuunnellaan viestiä nimeltä `keyPress`. Kun tälläinen viesti saapuu, tarkistetaan datan mukana tulleesta `inputId`:stä, mikä näppäin on kyseessä. Tämän perusteella päivitetään pelaajan `pressingRight` -ominaisuuden arvoksi se, mikä datan mukana tulleen `state`:n arvo on (_true/false_).

Viestien lähetys ja vastaanotto toimii monella clientillä yhtäaikaa, joten useampi clientti voi lähettää saman aikaisesti viestin `keyPress` serverille omilla arvoillansa.

### Login

Login-systeemi on tehty **MongoDB**:n avulla. Kun tietokannasta haetaan jotain tietoa funktiolla (esim. `isValidPassword()`, `isUsernameTaken()` ...), siinä esiintyy aina viivettä. Tästä viiveestä johtuen täytyy käyttää JavaScriptin **callback**-funktioita, jotka ovat peräisin funktionaalisesta ohjelmoinnista.

Long story short: Callback-funktiot eivät palauta vastausta heti, kuten normaalit funktiot, vaan vasta myöhemmin jonkin ajan kuluttua, esimerkiksi sitten, kun tiedot on saatu haettua tietokannasta.

MongoDB-tietokannan käsittely on hoidettu NodeJS-moduulilla nimeltä [MongoJS](https://github.com/mafintosh/mongojs). Funktiot, jotka tekevät tietokantaan queryjä, löytyvät kaikki yhdestä paikasta koodista. Näitä funktioita ovat:

* `isValidPassword()`
* `isUsernameTaken()`
* `addUser()`
* `getScore()`
* `updateScore()`
* `getHighscores()`

Funktioiden nimistä voikin jo päätellä, mitä ne tekevät. Kantani on hyvin pieni, vain yksi _collection_ (MongoDB:n termi taululle), johon tallennetaan käyttäjätunnus, salasana (plain text :blush:) sekä score. Käyttäjätunnus ja salasana tallennetaan kantaan rekisteröitymisen yhteydessä, siinä vaiheessa myös tarkastetaan, ettei samannimistä käyttäjää löydy jo. Kun peliin kirjaudutaan sisään, haetaan pelaajalle entinen score kannasta. Score tallentuu pelisession jälkeen automaattisesti kantaan kun clientti katkaisee yhteyden.

Pelissä voidaan hakea myös Top 5 pelaajien pisteet Highscores-buttonilla. MongoDB:n syntaksi voi olla vähän kryptisen näköistä ensi kertalaiselle, kuten se oli itsellenikin aluksi. Otan esimerkkinä `getHighscores()` -funktion, ja selvitän vähän mitä siinä tapahtuu:

>     var getHighscores = function(cb){

>         db.account.find({},{username:1,score:1}).sort({score:-1}).limit(5,function(err,res){

>             cb(res);

>         });

Kuten jo aiemmin mainitsin, täytyy tietokantojen kanssa käyttää aina callbackejä viiveen takia. Tässä siis `getHighscores()` -funktiolle annetaan parametrina toinen funktio (cb), joka suoritetaan sen jälkeen, kun query tietokantaan on tehty ja tulos (res) saatu sieltä pihalle. Sitten tuon yhden kryptisen rivin selvitys:

* **_db.account_** : valitaan tietokannasta taulu _account_
* **_find({},{username:1,score:1})_** : haetaan taulusta kaikki usernamet ja scoret, ensimmäiseen tyhjään {} voisi laittaa hakuehtoja, kuten {score:100} (= haetaan vain ne, joiden score on 100)
* **_sort({score:-1})_** : järjestetään tulokset scoren mukaan suurimmasta pienimpään (-1 = descending, 1 = ascending)
* **_limit(5,function(err,res)_** : otetaan vain 5 ylintä tulosta ja laitetaan ne muttujaan _res_ (mikäli virhe tapahtuu, se tulee muuttujaan _err_), jonka jälkeen suoritetaan parametrina tullut funktio _cb_, jolle annetaan parametrina _res_

## Ajan käyttö

* [Tuntikirjanpito](https://github.com/vuoale/NodeJS-Multiplayer/wiki/Tuntikirjanpito)

## Itsearvio

Ennen projektin aloitusta pohdin, onko aihe vähän liian kunnianhimoinen. Täysin uusia teknologioita, joista en ollut ennen kuullutkaan, oli iso läjä opeteltavana. Mielenkiinto aiheeseen kuitenkin oli kova, joten päätin kokeilla. 

Yllätyin positiivisesti siitä, miten hyvin ja sujuvasti kaikki pelasi. Käytetyt teknologiat ovat uusinta uutta, eikä tälläinen varmaan olisi ollut 1-2 vuotta sitten edes mahdollista. Olen hyvin tyytyväinen lopputulokseen, ja tämä harjoitustyö opetti minulle paljon enemmän kuin yksikään aikaisempi. Tulipa tätä tehdessäni myös luettua lähes kokonaan kirja JavaScriptistä ([JavaScript: The Good Parts](http://bdcampbell.net/javascript/book/javascript_the_good_parts.pdf)) ja tykästyin kieleen kovasti, kun syksyllä minulle jäi siitä huono maku suuhun.

Arvosanaksi antaisin itselleni työstä 5.

## Muuta

* [Demo](http://nodejspeli.herokuapp.com/)
* Demo laitettu pyörimään Herokussa, tietokanta MongoLabissa