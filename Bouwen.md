# Mappenstructuur
Ik ben de bouwfase begonnen met het maken van een goede mappenstructuur. Hierbij was het van belang dat de folders goed ingedeeld zijn, zoals de public folder met de assets, styling en scripts.

<img src="https://user-images.githubusercontent.com/43402897/220766913-73155146-3082-428e-801f-ed83038e8f19.png" width="500">

# Node
Vervolgens heb ik node geinstalleerd samen met de benodigde packages.

![image](https://user-images.githubusercontent.com/43402897/220767549-176e5035-4b00-420e-9979-6d34e94b19b7.png)

# Code
Nu ik alles klaar heb gezet en alles heb geinstalleerd kan ik beginnen aan het maken van de app.

## Start
Ik begin met het maken van de partials voor de header en footer. In de header plaats ik links naar de stylesheet en stel ik de viewport in. Ook zet ik hier neer wat de title van de page wordt.

![image](https://user-images.githubusercontent.com/43402897/220772202-ca228ed4-6de9-4647-9b44-c488ca18c229.png)

## Reset classes en variables
Vervolgens maak ik variabelen aan voor de kleuren die ik ga gebruiken op de website. Door de kleuren in een variabele te zetten kan ik deze makkelijk hergebruiken. Ook zet ik de margin en padding van alle elementen op 0, zodat ik met een page kan starten met geen enkele vorm van styling. Ten slotte zet ik de standaard font van de website op 'Open sans' met een lineheight van 1.4.

![image](https://user-images.githubusercontent.com/43402897/220773161-66c8ca3f-dddc-4913-99d9-9dc99f8a9641.png)
![image](https://user-images.githubusercontent.com/43402897/220773188-8e60c3c9-d8bd-4186-90d4-3581775fa397.png)

## Base HTML
Nu ik een nieuw canvas heb om op te werken begin ik met het maken van de basis html layout. Dit houdt in dat ik alle content in de code ga zetten zonder styling toe te voegen. Tijdens deze fase verzamel ik ook svg icons die ik wil gaan gebruiken, samen met andere assets die benodigd zijn.

## Mobile CSS
Als alle elementen op hun plek staan begin ik met de styling van de website volgens de mobile first methode. Hier begin ik met het stylen van de website op het kleinste formaat om zo een basis styling te krijgen.

<img src="https://user-images.githubusercontent.com/43402897/220774310-7b0e7b47-5f40-4083-9090-7cc7ebcaff95.png" height="500">

## Api call
Vervolgens ben ik aan de slag gegaan met het ophalen van benodigde data met een API call. Als response krijg ik een JSON object terug die ik vervolgens in mijn EJS bestand kan gebruiken voor het displayen van specifieke data zoals naam, squad, rol etc.

![image](https://user-images.githubusercontent.com/43402897/220776088-b9b29200-9319-4676-ba3a-e65717db325c.png)

<img src="https://user-images.githubusercontent.com/43402897/220776164-5540d07b-2d2a-454a-994b-1cf1cec58d52.png" width="700">

## HTML dynamisch maken
Nu ik de data in JSON format heb, kan ik mijn HTML vervangen met een dynamische elementen. Dit houdt in dat ik een loop gebruik om een element zo vaak als nodig te laten printen. Staan er 10 personen in de JSON file, dan komen er 10 elementen bij. Staan er 6, dan komen er 6 elementen bij enz.

<img src="https://user-images.githubusercontent.com/43402897/220776771-74a30808-6f47-4a8e-bf4b-1f11a33463f5.png" width="600">

## Data sorteren
Het kan lastig zijn om een specifiek persoon te vinden. Daarom maak ik een filter optie, om preciezer op zoek te gaan naar een persoon.

Ik maak een aparte partial aan voor het filter, omdat ik deze op meerdere pages gebruik. Hierin staat een formulier met de verschillende filter opties.
Dit formulier wordt vervolgens naar de index.js file gestuurd voor verwerking. Tijdens het submitten van het formulier wordt er een url gegenereerd die wordt gebruikt om de juiste data op te vragen van de API. Dit doe ik door een method="get" toe te voegen aan het formulier.

![image](https://user-images.githubusercontent.com/43402897/220777599-b163dc89-638e-49d7-853c-a7f447a1dc88.png)

Vervolgens heb ik meerdere checks gemaakt om te kijken welke checkbox precies is aangevinkt en welke niet. 

<img src="https://user-images.githubusercontent.com/43402897/220777903-5865bea1-287f-46b8-bb65-aabcf1db8dba.png" width="600">

## Allround Responsiveness
Ten slotte heb ik op een aantal punten CSS aangepast om ervoor te zorgen dat de website er op alle schermformaten goed uit ziet, en goed te gebruiken is.

![image](https://user-images.githubusercontent.com/43402897/220778440-b2fd0a32-cb4d-4f48-a4a3-519b03e29ae0.png)
![image](https://user-images.githubusercontent.com/43402897/220778518-1ec4451d-74f2-45e0-b021-0231866feb37.png)
![image](https://user-images.githubusercontent.com/43402897/220778767-fcf3ba3e-3059-4ba9-a52c-2cd7508bedbf.png)

