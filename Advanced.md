## Layout 1
De eerste was nog een makkelijke. In de CSS kan je aangeven welke areas je leeg wil hebben en welke je wilt vullen. Door middel van `". header header""nav nav ."". main main"".footer footer"` kan je reuimtes leeg laten en vullen. De middelste column is dikker dan de rest zodat het lijkt alsof de randen dunner zijn. Zo creëer je het effect van layout 1.

## Layout 2
Dit was een leuke uitdaging. Ik heb zes rijen waarvan twee rijen witregels zijn. Zo laat ik het kruis niet botsen met de `<main>`. De twee rows in het kruis hebben allebij een `grid-row 1;` en een `grid-column 2;` in de CSS waardoor ze op de zelfde plek komen. Met een z-index zet je de `<nav>` naar voren toe zodat je die helemaal kan zien.

## Layout 3
Dit is de eerste keer werken met een overlap. Ik tel het kruis niet mee want dat is anders. Met het element `grid-row-start: end;` in de CSS zet ik de main helemaal naar de botem toe in de rechter column. In de linker column zet ik de andere elementen neer met een z-index van 1. zodat ze er over komen.

## Layout 4
Dit was een hele moeilijke en ik heb het op een hele unieke manier opgelost. Doormiddel van `clip-path: polygon(0% 0%, 100% 0%, 100% 85%, 0% 100%);` kan je de container van je div aanpassen en bepaalde hoeken maken aan de hand van graden. Door daar mee te spelen kan je ieder element aanpassen zodat het past. Op mijn breakdown schets is goed te zien hoe het in elkaar zit.

## Layout 5

## Layout 6

## Layout 7

## Layout 8

## Layout 9

## Breakdown schetsen