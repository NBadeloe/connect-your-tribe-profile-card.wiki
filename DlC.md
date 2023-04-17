# Analyseren
Voor het analayseren van de vraag heb ik voornamelijk gekeken naar de whois.fdnd website. Op de website staat alle info en documentaie over het gebruik van de api. Hier uit heb ik kunnen halen dat de meeste data soorten alleen opgehaald kunnen worden.

![image](https://user-images.githubusercontent.com/48018083/232350808-933e6936-7a73-4e8c-9f4e-58477af806a9.png)

Wat nodig is voor dit project is om alleen 1 member op te halen. Dit kan door en GET en de id van de member te sturen naar de api om de bijbehorende data op te halen.
![image](https://user-images.githubusercontent.com/48018083/232351356-585b7df7-6dd9-4cb2-b53b-5a75708445eb.png)

# Ontwerpen
Het ontwerp heb ik zonder voorwerk gedaan om dat ik wilde focussen op de technologie achter het ophalen van data uit een api. Ik heb wel een heel klein beetje gespeeld met fonts

![image](https://user-images.githubusercontent.com/48018083/232351318-587effab-0c3d-45b1-9420-f7771e4e8bc9.png)



# Bouwen

## opzet nieuw project
Ik start mijn webapplicatie door in de terminal deze lines te runnen:

`nmp init`
`npm i ejs`
`npm i express`
`npm i nodemon`
`npm i node-fetch`
als alles geinstalleerd is dan voeg ik een .gitignore bestand toe met inhoud:

* node modules

## Uitleg code
zie de comments in de volgende files:
* [index.js](https://github.com/NBadeloe/connect-your-tribe-profile-card/blob/main/index.js)
* [index.ejs](https://github.com/NBadeloe/connect-your-tribe-profile-card/blob/main/views/index.ejs)

# Intergeren
helaas heb ik nogsteeds problemen met het hosten van de website
# Testen
nvt