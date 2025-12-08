# Rat-Labyrinth


## Tehty 2 ensimmäistä tehtävää. Tavoitteena 4p. tarvitsen kuitenkin vähintään 1,5p arvosanan korotukseen.

Toteutus alkaa riviltä 560.


## Ohjeet alustukseen

Kirjoita terminaaliin "g++ Rat-Labyrinth.cpp -o rats -pthread" luodaksesi käännöksen nimeltä rats.

## Sovelluksen ajo

*Sovelluksessa on 3 eri tapaa, jolla se ajetaan:*
- alkuperäis-ajo
- prosessi-ajo
- säie-ajo

Niitä ajetaan näin:
"./rats -m process -n 10 -d 50000000"
(Kirjoita "process" kohtaan joko process tai "thread". alkuperäis-suoritus runnataan laittamalla "./rats -m original")

-n vivun jälkeen oleva numero on rottien lukumäärä. -d vivun jälkeen tulee viive rottien aloituksen välillä nanosekunteina.


# Opettajan tehtävänanto:

Prosessien jä säikeiden käytöstä hallitusti arvosteltava harjoitus. Tämän voi palauttaa vielä syyslomalla. Järjestän halukkaille ylimääräisen kerran 2. periodissa missä voidaan käydä mahdollisia ratkaisuja lävitse. Eli viimeisin palautusajankohta on syysloman perjantai, eli 24.10 klo23.59 (tarkka aika täällä järjestelmässä). Katson lauantaina tilanteen ja silloin sen pitää olla jäätynyt.

HUOM! Päivitys kuten sovittu: ennen 2. periodin alkua eka palautus mikä arvostellaan että saadaan arvosanat kurssille. Työtä voi kuitenkin jatkaa 2.periodin loppuun asti halutettaan jolloin voi hakea arvosanan korotusta.

OHJELMARUNKO NYT LISÄTTY ALLE

TEHTÄVÄ PÄHKINÄNKUORESSA:

Harjoituksessa hyödynnetään opettajan itse tekemää pohjaa missä yksittäinen rotta alkaa selvittämään varsin monimutkaista labyrinttia (ohjelma selviää mistä tahansa labyrintista) tiettyihin algoritmeihin perustuen, ohjelma on todennettu toimivaksi eli rotta löytää alkupisteestä suuaukolle. Labyrintti on myös annettu tehtävässä. Yksittäisenä prosessina/suoritussäikeenä siis ohjelma laittaa yhden rotan kulkemaan labyrintissa etsimään sen ulostuloa. Ohjelma pyörii silmukassa ja yksi silmukan kierros on yksi rotan liikku minkä se tekee yhdellä vuorolla. Tämänhetkisessä toteutuksessa uuteen tutkittavaan suuntaan eteneminen etenee ruutu kerrallaan kun taas todetusta umpikujasta paluu "teleporttaa" rotan edelliseen risteykseen. Risteyksissä on käytössä pinorakenne, eli rotan voi ajatella edustavan ohjelmaa joka lähtee suorittamaan risteyksissä aliohjelmia, joista jää program counter arvo mihin palata kun aliohjelma on suorittunut (eli tässä reitti todettu umpikujaksi). Pinosta poistetaan risteykset jotka eivät jää oikealle reitille. Ohjelma loppuu kun suuaukko on löytynyt ja rotan reppuun on jäänyt kartta (risteyspino) oikeasta reitistä.

Tehtävänä on lisätä ohjelmaan rinnakkaisuus niin yksisäikeisillä lapsiprosesseilla kuin yhdestä prosessista muodostettavilla säikeillä. Käytännössä niin lapsiprosessit kuin säiefunktiot kutsuvat samaa rotan labyrintinaloitusfunktiota ja yksittäinen rotta (lapsiprosessi/luotu säie) toimii kulkemisensa suhteen itsenäisesti labyrintissa kaikissa tapauksissa (annetussa toteutuksessa). Oikeisiin paikkoihin ohjelmassa tulee lisätä kurssilla teoriassa opetettuja ja harjoituksissa harjoitettuja rinnakkaisen prosessoinnin menetelmiä ja sillä laajentaa ohjelmaa ja saavuttaa esitettyjä tavoitteita. Järkevintä on (mahdollisuuksien rajoissa) tehdä omat toiminnallisuudet omiin funktioihinsa joita sitten vain kutsutaan ohjelmarungosta. Käytä mahdollisimman yksinkertaista ohjelmointia niin kuin rungossakin on käytetty. Oliio-ohjelmointia varsinkaan tehtävään ei kannata sekoittaa. Olennaista tehtävässä on ymmärtää ohjelmarungon toiminta siltä osin mikä vaikuttuu rinnakkaisesta suorittamisesta ja pystyä tekemään sinne tarvittavat muutokset/lisäykset.  Alimman pistemäärän (8p) saa varsin helposti jos kurssilta on tarttuneet perusasiat harjoituksista päähän. Suurempi pistesaalis tarvitsee Advanced Software Development Techniques - menetelmien ymmärtämistä soveltamistasolla olemassa olevaan ohjelmaan, ja haastavimmissa tehtävissä jo varsin vaativaa ongelmanratkaisuohjelmointia lisäksi. 

TEHTÄVÄ OHJELMA:

Komentoriviltä kun ohjelma käynnistetään niin sen parametrina voisi olla että kumpaa toteutusta on tarkoitus ajaa (prosessien rinnakkainen suorittaminen vai säikeiden rinnakkainen suorittaminen), lisäksi parametrina voisi olla että kuinka monta rottaa labyrinttiin lähtee sillä käynnistyskerralla, ja esimerkiksi millainen viive(nanosekunteina) rottien lähtemisellä on. Tarvittaessa mieti ja keksi lisäparametreja mitä käytät ohjelmassa mitä ohjelman käynnistäjän olisi hyvä antaa ohjelmaa käynnistäessään. Saa käyttää luovuuttaan. Mutta olennaista on että prosessi- ja säietoteutus on erotettu ja että rottien määrä (=forkattavien prosessien määrä/luotavien säikeiden määrä) on annettavissa. Ideaalitapauksessa ohjelman tulisi toimia N kpl molempia oikeellisesti ilman ongelmia. Eli testaa tekemääsi ohjelmaa joillakin arvoilla. Muutama rotta nyt ainakin labyrintiin pitäisi saada että toiminnallisuuksilla on aitoa haastetta.

PALAUTUS:

Palautus on yksi .cpp tiedosto tarkastamisen yksinkertaisuuden vuoksi (ei hyvää ohjelmointityyliä kuitenkaan, opetustekninen asia tässä kyseessä).

Sinulla tulee olla github tunnus jonne teet aivan aluksi github repon palautusta varten, liität github reposi kurssilla asentamaamme ympäristöön git-versionhallintaa varten paikallisesti missä teet varsinaisen kehitystyön. Ensimmäisenä committina git/github repoosi annat alkuperäisen ohjelmarungon! Näin kaikki tekemäsi jäljemmät muutokset on helposti nähtävillä. Sinun pitää antaa tähän tekemääsi github repoon opettajalle täydet oikeudet. Committeja ei saa tehdä enää sen jälkeen kun tehtävän on merkinnyt palautetuksi täällä moodlessa. Lisää linkki jolla opettaja pääsee ottamaan gitpull menetelmällä toteutuksesi github repostasi. Kommentoi ohjelmaan lisäämiisi kohtiin selkeästi että mihin tehtävänannon kohtaan tekemäsi muutos liittyy. Täysin toimivasta ratkaisusta tehtävänannon mukaisesti saa sen 2p ja osittain toteutetusta 1p. Kerro mitä pistemäärää tavoittelet missäkin kohdassa.

PISTESUORITUKSET:

PERUSASIAT (8p max):

1) toimiva rinnakkainen prosessitoteutus missä rotat (lapsiprosessit) liikkuvat itsenäisesti labyrintissa, parent prosessi odottaa kaikkien rottien pääsemistä suuaukolle ja ohjelma poistuu
-testattavat asiat: useiden prosessien käsittely ja yksinkertainen jaetun muistin käyttäminen prosessien välillä tiedonvälittämisessä (2p)

2) toimiva rinnakkainen säietoteutus missä rotat (tehdyt säikeet) liikkuvat itsenäisesti labyrintissa,, main() - säie odottaa kaikkien rottien pääsemistä suuaukolle ja ohjelma poistuu
-testattavat asiat: useiden säikeiden käsittely omassa ohjelmassa, huom! voinet yhtä hyvin käyttää tässä 1) tehtävän jaettua muistia yhden prosessin sisällä
(2p)

3) toimiva prosessien välinen jaetun muistin toteutus labyrintin kokoiselle rottien sijaintikartalle (esimerkiksi labyrinttia vastaava kaksi-ulotteinen C-kielen taulukko mihin rotta merkitsee sijaintinsa) joka pysyy koko ajan hallitusti ajantasaisena, toteuta siis eksklusiivinen kirjoitus
-testattavat asiat: prosessien välinen writer-synkronointi semaforia käyttäen
(2p)
HUOM! Ei tarvitse välittää tässä pisteluokassa mahdollisesta sijaintipäällekkäisyydestä - karttasijainnit eivät vaikuta ohjelman perustoimintaan, halutessasi voit innovoida miten ottaisit tämän huomioon kartturoinnissa (voi ansaita vaikka lisäpisteitä)

4) toimiva säikeiden välinen toteutus labyrintin kokoiselle rottien sijaintikartalle joka pysyy koko ajan ajantasaisena, toteuta eksklusiivisuus
-testattavat asiat: säikeiden välinen eksklusiivisuus
(2p)
HUOM! Kuten yllä

SEURAAVA TASO (max 6p):

5) toimiva prosessien systeemin suspend-toiminnalisuus jäädytetyn labyrinttitilanteen talteenottamista varten
-testattavat asiat: edistyneempi prosessien hallinta
(2p)

toteuta esimerkiksi näin:
- silmukassa:
- -parent prosessi voisi nukkua vaikka tietyn ajan nanosekunteina (testaa mikä aika olisi järkevä omassa järjestelmässäsi) 
- -sitten parent prosessi jäädyttää kaikki lapset (esimerkiksi kill - SIGSTOP, tai hallitummin/synkronoidummin) jonka jälkeen tallentaa valokuvan sijaintikartasta tiedostoon:
        -> kaksiulotteisen taulukon kirjoitus tekstitiedostoon Linux tiedostonhallinnassa, tee jokaisen "valokuvan ottamisen jälkeen" tyhjä rivi ja uusi valokuva tulee aina sen tehdyn tyhjän rivin alle (eli tiedostossa ohjelman lopussa sarja jäädytettyjä valokuvia labyrintin elämisestä ohjelman aikana) <- järkevä aika valokuvien välillä että niitä on järkevä määrä!
- -tehtyään tämän parent prosessi jatkaa kaikkien lasten toimintaa (esimerkiksi kill, SIGCONT tai hallitummalla/synkronoidummalla menetelmällä)  ja ne jatkavat siitä mihin jäivät
Vaihtoehtoisesti esimerkiksi voit testata miten reader(parent)-writer (lapset) probleeman ratkaisu toimisi tässä (en ole testannut)
Jos toteutuksessa tulee ongelmia on tehtäväsi selvittää ne (lisätä eksklusiivisuutta/synkronointia tarpeen mukaan)

6) toimiva säikeiden suspend-toiminnallisuus (et voi käyttää ainkaan signaaleja säikeiden kanssa!) - main() säie siis toimii kuin parent prosessi edellä, toteuta säikeiden käsittelymenetelmillä
-testattavat asiat: edistyneempi säikeiden hallinta ja mutex/cond_variable käyttö
(2p)

7) toimiva FIFO rajattu rengaspuskuri (bounder buffer) joidenkin prosessien välillä: keksi itse miten sitä käytät ohjelmassa, esim parent voisi kirjoittaa jotain viestejä (=producer) kelle tahansa rotalle (=consumer) aika ajoin - viesteille voi keksiä hyödyntämiskeinon tai sitten ei, tämä ei ole onnaista tehtävässä, tässä tietenkin taas käytettävä jaettua muistia puskurille
-testattavat asiat: rajatun puskurin käyttö prosessien välillä (synkronointi)
(1p)

8) toimiva FIFO rengaspuskuri (bounded buffer) säikeiden välillä: kuten yllä mutta säikeiden tapauksessa
-testattavat asiat: bounder buffer säikeillä (synkronointi)
(1p)

HAASTAVAT ASIAT/EDISTYNEEMPI OHJELMOINTI (max 4p):

9) prosessien tapauksessa: toteuta kommunikaatio systeemissä (käyttäen IPC menetelmiä) siten että tavoitteena on että ensimmäinen suuaukolle pääsevä rotta pääsee sinne minimiliikkumisella (eli ei mene toisten rottien jo umpikujiksi toteamia reittejä ollenkaan, todennäköisesti siis mikään rotta ei lähde jo umpikujaksi todettuun suuntaan toteutuksessasi) - perustele toteutuksesi hyvin
-testattavat asiat: edistynyt prosessien välinen IPC ja sen hyödyntäminen ongelmanratkaisun optimoinnissa
(2p)
HUOM! tehtävässä ei mitata "reaaliaikaa" vaan yksittäisen liikkujen määrää, esimerkkitoteutuksessa on jo toteutettu laskuri mikä laskee liikkujen määrän joka palautuu kutsujalle; tehtävä optimoinee samalla myös kaikkien rottien yhteisen liikkumäärän (?), rotta-ohjelma siis palauttaa silmukan kierrosten määrän (joka voidaan tulkita liikkujen määräksi)

 10) toteuta (joko prosesseilla tai säikeillä, miten koet parhaaksi) väistämistoiminnallisuus: oleta että koko labyrintin käytävät ovat niin kapeita että rottien toistensa ohittaminen onnistuu vain risteyksissä, eli varmista (sopivaa hallittua menetelmää käyttäen) että ei ole mahdollista deadlock() tilanteelle missä rotat törmäisivät toisiinsa kapeassa käytävässä eivätkä tietäisi mitä tehdä
-testattavat asiat: aika lailla koko kurssin asioden ymmärtäminen rinnakkaisuudesta
2p
TÄMÄ VIIMEINEN ON TARKOITETTU TODELLA HAASTAVAKSI JOTEN EN ANNA SIIHEN VINKKEJÄ. 

HUOM! Olennaisinta koko ohjelmointitehtävässä on kaikissa tilanteissa jaettujen resurssien hallittu käyttö ja jaetun tiedon oikeellisuus. Ohjelman CPU suorituskykyisyydellä ei tässä nyt ole merkitystä. Tärkeintä on osoittaa että ymmärtää rinnakkaisen prosessoinnin oikeellisuuden haasteet ja osaa käyttää mentelmiä niiden ratkaisemiseen.

Harjoituksissa käsitellyt asiat ovat niitä mitä tehtävässä oletetaan sovellettavan, eli:

jaettu muisti (ehdottomasti)
semaforit (ehdottomasti)
mahdollisesti joku muu IPC menetelmä (putket, mque)
mutexit (ehdottomasti)
condition variable (hyvin todennäköisesti)
reader-writer synkronointihaaste
producer-consumer synkronointihaaste
CPU skeduloinnin vaikutuksia ei oikein pystytty demonstroimaan harjoituksissakaan joten sitä ei nyt oteta osaksi tätä harjoitusta. Jos tätä vaikutusta haluaa simuloida omaan ohjelmaansa niin eri lapsiprosesseilla/muodostetuilla säikeillä voi olla esimerkiksi silmukan lopussa erilaisia nukkumisaikoja (nanosleep), tämä siis käytännössä tarkoittaisi että rotat liikkuisivat eri nopeuksilla (kun niitä herätellään uuteen vuoroon eri tiheydellä). Järjestelmätason skedulointiasioihin ei lähdetä puuttumaan. Eli lapsiprosessit syntyvät oletusarvoilla ja synnytettävät säikeet tehdään oletusarvoilla. 

ONNEA TEHTÄVÄÄN! SE ON IHAN TEHTÄVISSÄ! Ohjelmarunkoon liittyen saa kysyä opettajalta mitä vain, olenhan sen itse tehnyt alusta loppuun asti.  Kun ohjelmarunko on julkaisukelponen niin liitän sen tänne tiedostoihin. Ja se siis ensimmäiseksi commitiksi siihen harjoitusta varten tehtyyn git/github repoon. Ja sitten ei muuta kuin tutkimaan sitä koodia ja tekemään omat tarvittavat muutokset.
