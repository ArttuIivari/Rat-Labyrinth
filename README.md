# Rat-Labyrinth


## Tehty 2 ensimmäistä tehtävää. Tavoitteena 4p.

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
