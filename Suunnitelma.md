## NodeJS-Multiplayer
* Ohjelmistosuunnittelun harjoitustyö
* Aleksi Vuorela (H8346 / IIO14S1)

## Yleiskuvaus

Päätin tehdä WWW-palvelinohjelmoinnin harkkatyönä reaaliaikaisen verkkopelin. Ensinnäkin siksi, että peliohjelmointi on aina ollut ykkösjuttuni. Ja siksi, että vihaan PHP:tä...

PHP:lla voidaan tehdä HTTP:n (POST/GET) avulla "semi reaaliaikaisia" verkkopelejä, kuten korttipelit tai shakki. Näissä peleissä pienestä viiveestä ei ole haittaa, mutta reaaliaikaiset verkkopelit vaativat viestien lähettämistä ja vastaanottamista serverin ja clientin välillä n. 60 kertaa sekunnissa, johon HTTP ei yksinään pysty.
Nykyaikaisista selaimista löytyy tuki **WebSocket**-teknologialle, joka mahdollistaa reaaliaikaisen yhteyden serverin ja clientin välillä. Harkkatyön tarkoituksena olisi tutkia tätä teknologiaa, ja toteuttaa pieni reaaliaikainen verkkopeli sen avulla.

Tällä hetkellä suosituin WebSocket-framework on Socket.IO, joka pyörii NodeJS:än päällä. NodeJS tarvitsee lisäksi web frameworkin, ExpressJS:än. Ajattelin vielä tehdä peliin login-systeemin MongoDB:llä, mikäli aika riittää. 
Uusia teknologioita olisi siis melkoinen läjä opeteltavana. Tätä läjää itseasiassa kutsutaan **MEAN-pinoksi** (MongoDB, ExpressJS, AngularJS, NodeJS), tosin AngularJS tästä puuttuu. AngularJS on tarkoitettu MVC-mallin tekemiseen, mutta peliohjelmoinnissa MVC-mallia ei käytetä, vaan sille löytyy ihan omat vastineensa. Niihin en kuitenkaan tässä mene, sillä homma on jo muutenkin sen verran laaja.

Keskeinen asia MEAN-pinossa on, että kaikki komponentit tukevat JavaScriptiä, eli frontend (client) ja backend (server) voidaan kirjoittaa yhdellä kielellä. Toisin sanoen, PHP:tä ei tarvita lainkaan (onneksi).

## Kokonaisarkkitehtuuri

![](https://raw.githubusercontent.com/vuoale/NodeJS-Multiplayer/master/img/arkkitehtuuri.jpg)

Tekninen toteutus kuvattu tarkemmin loppuraportissa.

## Mockupit

Ajattelin tehdä pelistä hyvin simppelin, "deathmatch" tyylisen 2D-ammuntapelin, joka on ylhäältäpäin kuvattu. Ideana deathmatchissa on ampua muita pelaajia, ja tapoista tienaa pisteitä. Jos pelaaja kuolee, hän "respawnaa" (herää henkiin uudelleen) hetken kuluttua. Lisäksi ajattelin tehdä peliin chatin, login-systeemin (aluksi kovakoodattu, MongoDB jos aikaa) sekä highscorejen tallennuksen.

![](https://raw.githubusercontent.com/vuoale/NodeJS-Multiplayer/master/img/mock1.png)
![](https://raw.githubusercontent.com/vuoale/NodeJS-Multiplayer/master/img/mock2.png)

## Use Cases

![](https://raw.githubusercontent.com/vuoale/NodeJS-Multiplayer/master/img/usecase.png)


## Käsitemalli

![](https://github.com/vuoale/NodeJS-Multiplayer/blob/master/img/kasitemalli.png)

Tarkoituksella hieman liioiteltu, luultavasti tulen toteuttamaan vain luokat Entity, Player ja Bullet.

## Luokkamalli

![](https://raw.githubusercontent.com/vuoale/NodeJS-Multiplayer/master/img/luokkamalli.png)

Luokkia lisäillään käsitemallista mikäli aikaa jää toteuttaa enemmän luokkia (tuskin).

## Sekvenssikaavio

![](https://raw.githubusercontent.com/vuoale/NodeJS-Multiplayer/master/img/sekvenssi.png)

Tätä olisi voinut jatkaa vaikka kuinka pitkälle, mutta jo tämän tekemiseen meni kuusi vuotta Violet UML:llä... Siitä pitäisi kuitenkin selvitä hyvin idean ydin, eli kuinka kommunikaatio eri kerrosten välillä pelaa.

## Projektisuunnitelma

* Teen projektin yksin, joten vastuu kaikesta on itselläni
* Työaika arvio: 50 h
* [Tuntikirjanpito](https://github.com/vuoale/NodeJS-Multiplayer/wiki/Tuntikirjanpito)

## Tietokanta

Tietokanta tehdään MongoDB:llä, ja se on sen verran pieni (yksi taulu: username, password, score), että E&R -kaavion tekeminen olisi aivan turhaa. Tietokannan tekninen toteutus on kuvattu loppuraportissa tarkemmin.

## Muuta

* [Loppuraportti](https://github.com/vuoale/NodeJS-Multiplayer/wiki/Loppuraportti)
* [Demo](http://nodejspeli.herokuapp.com/) (Pyörii Herokussa, tietokanta MongoLabissa)