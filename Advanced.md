## Layout 1
[Advanced layout 1](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-1.html).
De eerste was nog een makkelijke. In de CSS kan je aangeven welke areas je leeg wil hebben en welke je wilt vullen. Door middel van `". header header""nav nav ."". main main"".footer footer"` kan je reuimtes leeg laten en vullen. De middelste column is dikker dan de rest zodat het lijkt alsof de randen dunner zijn. Zo creëer je het effect van layout 1.

## Layout 2
[Advanced layout 2](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-2.html).
Dit was een leuke uitdaging. Ik heb zes rijen waarvan twee rijen witregels zijn. Zo laat ik het kruis niet botsen met de `<main>`. De twee rows in het kruis hebben allebij een `grid-row 1;` en een `grid-column 2;` in de CSS waardoor ze op de zelfde plek komen. Met een z-index zet je de `<nav>` naar voren toe zodat je die helemaal kan zien.

## Layout 3
[Advanced layout 3](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-3.html).
Dit is de eerste keer werken met een overlap. Ik tel het kruis niet mee want dat is anders. Met het element `grid-row-start: end;` in de CSS zet ik de main helemaal naar de botem toe in de rechter column. In de linker column zet ik de andere elementen neer met een z-index van 1. zodat ze er over komen.

## Layout 4
[Advanced layout 4](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-4.html).
Dit was een hele moeilijke en ik heb het op een hele unieke manier opgelost. Doormiddel van `clip-path: polygon(0% 0%, 100% 0%, 100% 85%, 0% 100%);` kan je de container van je div aanpassen en bepaalde hoeken maken aan de hand van graden. Door daar mee te spelen kan je ieder element aanpassen zodat het past. Op mijn breakdown schets is goed te zien hoe het in elkaar zit.

## Layout 5
[Advanced layout 5](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-5.html).
Deze vond ik erg moeilijk. Met `Position: relative;` `top: 0;` `left: 100px;` kan je de elementen een beetje in de juiste richting sturen. Ik heb ook veel `grid-column: 3 / 5;` gedaan. Dit zorgt er voor dat je element de breedte van column drie tot vijf pakt. Als je daar een z-index aan toevoegt kan je de rows en columns over elkaar schuiven.

## Layout 6
[Advanced layout 6](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-6.html).
De main en de footer zijn hier twee grote blokken en de header en de nav zijn er overheen gezet met een z-index. Doormiddel van `grid-row: 3 / 5;` en `grid-row: 4 / 6;` heb ik de elementen neergezet.

## Layout 7
[Advanced layout 7](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-7.html).
Dit vond ik de lastigste. Deze layout lijkt op layout vijf dus ik ben vanuit daar verder gaan werken in een nieuw document. je kan de elementen positioneren met `top:10;` en `left:-100;` als voorbeeld. Ik heb een hoop moeite gehad met de juiste vorm te behouden. Door middel van `aspect-ratio: 1;` in de CSS kan je een gelijke vorm maken. met `transform: rotate(45deg);` kan je het element 45 graden draaien. Zo maak je van een vierkantje een ruitje.

## Layout 8
[Advanced layout 8](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-8.html).
Ik heb hier heel veel me waardes gespeeld om de elementen uit zicht te laten verdwijnen.

## Layout 9
[Advanced layout 9](https://thomasscheepers.github.io/the-client-layout-in-css/src/advanced/advanced-layout-9.html).
Dit moet je in vierkanten neerzetten en daarna pas in cirkels transformeren. Dit doe je door middel van de `border-radius: 50;` in de CSS te zetten.

## Breakdown schetsen
![IMG_5385](https://user-images.githubusercontent.com/60781257/194001984-f91d2da0-56b7-4e7b-b172-67aa2712225c.jpeg)
![IMG_5386](https://user-images.githubusercontent.com/60781257/194002005-e40f2689-8a17-4a2a-8759-6af4a3259f5a.jpeg)
![IMG_5387](https://user-images.githubusercontent.com/60781257/194002031-6107e3c7-a641-4407-a931-ddae5b1b7dae.jpeg)
![IMG_5388](https://user-images.githubusercontent.com/60781257/194002053-c2a178be-86cc-4436-ac4d-b8a8fcc4fcdf.jpeg)
![IMG_5389](https://user-images.githubusercontent.com/60781257/194002081-f52a2535-08e1-41e9-a7cc-068f551080ad.jpeg)

