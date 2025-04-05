**Student**: Jean-Carlos De Leon Vitiello  
**Periode**: Blok 3, Jaar 2024–2025  

---

# 📑 Inhoudsopgave

- [Week 1-3](#week-1-tot-3)
- [Week 4](#week-4)
- [Week 5](#week-5)
- [Week 6](#week-6)
- [Week 7](#week-7)
- [Week 8](#week-8)

---

## Week 1 tot 3
In de eerste 3 weken hebben we ons in de les gefocust op het leren van een server maken en hoe je de backend kan vormgeven met javascript. Voor mij was dat een volledige nieuwe wereld die ik nog moest gaan verkennen. Zelf wist ik al van mij zelf dat ik moeite had met javascript waardoor de oefeningen in de lesmateriaal een goeie opfris beurt voor mij waren. Een aantal belangrijke leerpunten waren:
* Hoe je werkt met de terminal
* Hoe je een route maakt
* wat een api is
* wat een json bestand is en hoe je er 1 kan maken en aanspreken met fetch
* werken met templates EJS bestanden

Voor mij is dat nu niet allemaal duidelijk hoe het bij elkaar komt tot één product maar ik hoop dat dat met de komende weken zou veranderen.


## Week 4
In week 4 ben ik samen met mijn team gaan kijken naar wat we zouden kunnen maken als eindopdracht. We hebben gekeken naar verschillende concepten zo als een schoen matching website. Uiteindelijk hebben we met ze alle besloten om iets te gaan doen waar iedereen interessen aan heeft. Een clash of clans matching website waarbij je als speler of als clan mensen kunt rekruten voor je clan of om vrienden te worden.

Deze week hebben we ons vooral beziggehouden met de inlogfunctie van onze applicatie. Tijdens het testen kwamen we erachter dat je meerdere accounts kon aanmaken met hetzelfde e-mailadres, terwijl dit niet de bedoeling was. Omdat we hiervoor nog geen foutmelding hadden ingesteld in het registratieformulier, probeerde het systeem bij het inloggen altijd de eerste gebruiker met dat e-mailadres te vinden. Dit zorgde ervoor dat ik vaak niet kon inloggen, wat best frustrerend was. Uiteindelijk heb ik hierdoor geleerd hoe belangrijk goede foutafhandeling is bij het werken met databases.

Later in de week hebben we gekeken naar de beveiliging van internetverkeer en geleerd hoe kwetsbaar online systemen eigenlijk zijn. Vooral websites zonder HTTPS-versleuteling zijn makkelijk te hacken. Daarnaast hebben we kennis gemaak met bcrypt waarmee je je website kan beveiligen en hoe je css gebruikt om je code op te schonen voor dat je doorverwezen wordt.

Ik heb in week 4 vooral gefocust op de competenties Oriënteren en begrijpen en Conceptualiseren & verbeelden. Dit omdat we in deze week onze volledige ontwerp hebben uitgewerkt. 

### Oriënteren en begrijpen
Ik ben online gaan kijken naar andere websites die er zijn die ook een soort matching website hebben om te kijken hoe zei het doen. Daarbij is het mij opgevallen dat het niet perse een matching website was maar een manier om te kijken hoever mensen zijn de game. Je kon je zelf matchen aan een clan maar het was niet de focus van de website. Een voorbeeld daarvan is de website hieronder:
<img width="1600" alt="Scherm­afbeelding 2025-03-07 om 13 59 15" src="https://github.com/user-attachments/assets/6836de2b-210e-490b-977d-0fc166285387" />

Verder ben ik samen met jelle gaan zoeken naar api's die we kunnen gebruiken. We zijn direct bij de officiële website van Clash of clans gekomen waar ze hun eigen api online hebben staan. Ik ben toen gaan kijken wat we allemaal met de api konden. Daar stond eigelijk alles wat we nodig hadden. 

Deze stappen hebben mij geholpen om de doelgroep beter te begrijpen en te bepalen welke functionaliteiten essentieel zijn om aan hun verwachtingen te voldoen. Hierdoor heb ik een sterke basis gelegd voor de verdere ontwikkeling van de website.

### Conceptualiseren & verbeelden
Ik ben gaan werken aan een aantal moodboards om onze visie en de visuele stijl van de game in kaart te brengen zie afbeeldingen hieronder:

<img width="889" alt="Scherm­afbeelding 2025-03-07 om 14 06 55" src="https://github.com/user-attachments/assets/67bcbc89-8f8c-4e8a-af82-30290d7f6eef" />

<img width="326" alt="Scherm­afbeelding 2025-03-07 om 14 09 03" src="https://github.com/user-attachments/assets/66e0754d-b613-485b-a640-65a1e9d6b1a7" />

Aan de hand van de moodboards ben ik naar de adobe color website gegaan om een color pallet te realiseren die wij kunnen gebruiken voor onze visuele stijl voor de website.
<img width="884" alt="Scherm­afbeelding 2025-03-07 om 14 10 42" src="https://github.com/user-attachments/assets/ae966e38-724f-458f-b445-14efe40fcb0d" />

Deze stappen hebben mij geholpen bij het in kaart brengen van de richtlijnen van het concept en welke elementen we kunnen gebruiken voor ons design. Daaruit heb ik samen met mijn team een aantal concepten kunnen maken zoals de schermen hieronder:

<img width="617" alt="Scherm­afbeelding 2025-03-07 om 14 16 55" src="https://github.com/user-attachments/assets/3eec7794-d240-4032-953d-6ab3c8c6b74a" />

<img width="437" alt="Scherm­afbeelding 2025-03-07 om 14 17 19" src="https://github.com/user-attachments/assets/d4e94f65-5f82-4153-9da7-30e84cf375b0" />

<img width="434" alt="Scherm­afbeelding 2025-03-07 om 14 17 38" src="https://github.com/user-attachments/assets/6b97b15b-b800-4117-b604-a7be35e215be" />

## week 5
### Prototypen
in week 5 ben ik begonnen met het vormgeven van de zoek pagina van de website aan de hand van het figma ontwerp.
<img width="1684" alt="Scherm­afbeelding 2025-03-28 om 14 03 51" src="https://github.com/user-attachments/assets/55368262-ed04-4357-b98a-fb19a7335b3a" />

iets wat ik voor het eerst had gedaan is werken met een gradiënt op text om de uitkomst te realiseren die hier onder op de foto te zien is.

<img width="500" alt="Scherm­afbeelding 2025-03-28 om 14 05 19" src="https://github.com/user-attachments/assets/aa1adcc2-486e-4de9-9b85-8cf46df75bf8" />

zo ben ik erachter gekomen dat je met -webkit-background-clip: text; background-clip: text; ervoor kan zorgen dat je de gradiënt alleen op de tekst kan krijgen. Hiermee had ik nog nooit mee gewerkt dus dat von ik al een mooie toevoeging op mijn werk.

<img width="860" alt="Scherm­afbeelding 2025-03-28 om 14 06 35" src="https://github.com/user-attachments/assets/6821cf46-4e48-46f6-a2a9-71138fa2585f" />


Ik ben toen verder gegaan met het vormgeven van de resultaten pagina. In het begin vond ik het een beetje lastig omdat het wel een tijdje geleden was dat ik bezig was met html en css maar eenmaal in de flow had ik het weer te pakken. Tot nu toe was het voor mij wat herhaling, maar vond ik het toch wel goed om even weer te werken met html en css code.

<img width="1700" alt="Scherm­afbeelding 2025-03-28 om 14 12 10" src="https://github.com/user-attachments/assets/22133e44-b1cf-4d20-951b-67055e3feba8" />

### Samen ontwerpen
Jelle en ik hebben een plug-in gevonden genaamd live Share die de mogelijkheid bied om samen live te coderen. Ik ben samen met jelle aan de slag gegaan bij het maken van de registratie en login functie. Ik vond dit zelf heel goed werken omdat we elkaar live feedback kunnen geven. Ook zorgt het ervoor dat we op een lijn waren en niet door elkaar gingen werken waardoor we eventuele conflicten hebben voorkomen.

Ik merkte dat we in week 5 allemaal ons plekje moesten vinden in het project. We hadden veel conflicts omdat we niet goed in branches gingen werken en de communicatie met elkaar ging wat moeizaam. Uiteindelijk hebben we met elkaar gezeten zodat iedereen een taak kan pakken om zelf te gaan doen. Dit mij heel erg omdat ik op de hoogte was van wat iedereen aan het doen was en ga ik zelf niet opeens iets doen wat een andere al doet wat voor conflicten kan zorgen.

na dat ik deze functie samen met jelle ben gaan maken heb ik zelf nog even een functie toegevoegd die ervoor zorgt dat als er al een e-mail bestaat waarmee je wilt registreren dat je niet weer met de zelfde mail een account kan aan maken.

<img width="715" alt="Scherm­afbeelding 2025-04-06 om 00 02 14" src="https://github.com/user-attachments/assets/4f991499-23b4-4720-b851-fa26570a9612" />


## week 6
In week 6 kwamen ik erachter dankzij feedback van de team dat we van de header beter een ejs bestand kunnen maken om het op elke pagina te kunnen tonen met 1 regel code. Dit vond ik een beetje vervelend want dat betekende dat wij onze css moesten aanpassen omdat wij code hebben weg gehaald van de pagina's. Ik ben toen aan de slag gegaan met het maken van de header.ejs zodat het later makkelijker was om de header toe te voegen.
Met de regel code op de afbeelding konden wij vervolgens de header op elke pagina laden.

<img width="345" alt="Scherm­afbeelding 2025-03-28 om 14 18 42" src="https://github.com/user-attachments/assets/dc00f7b6-44c5-4764-b404-877726db0bab" />


## week 7
### samenontwerpen
Na de feedback sessie van week 6 kwamen we erachter dat de docent bij sommige in de groep wat meer javascript wilde zien omdat ze dat niet genoeg hebben gebruikt in het project. Ik merkte dat ze niet wisten wat ze moesten doen dus ben ik ze gaan helpen bij het bedenken van functies die ze eventueel nog zouden kunnen toevoegen. 

* Zo kwam ik met het voorstel van het tonen van de top 10 Clans van clash of clans te tonen op de home pagina. 
* Het mogelijk maken om de profiel foto te kunnen aanpassen.
* als je pas inlogt eerst twee vragen te stellen om te weten wat een gebruiker wilt gaan doen.

Door dit besproken te hebben hebben mijn teamleden ervoor gekozen om de eerste twee ideeën door te gaan voeren en te maken. Zelf heb ik niks aan de code gedaan maar ik ben blij dat heb kunnen helpen bij het bedenken van de ideeën. Ik was blij met de positieve reactie van de team.

<img width="1554" alt="Scherm­afbeelding 2025-04-05 om 23 15 50" src="https://github.com/user-attachments/assets/3cd436fa-f5e6-42eb-b445-a07cc75b3d66" />

<img width="1705" alt="Scherm­afbeelding 2025-04-05 om 23 17 02" src="https://github.com/user-attachments/assets/2a645065-74c3-4457-a69c-937c464bcdfb" />

### Prototypen en uitwerken
Zelf ben ik verder gegaan bij het maken van de wachtwoord rest functie met Nodemailer. Met Nodemailer Kon ik een transporter maken waarmee ik via een gmail account emails kon versturen. 
<img width="920" alt="Scherm­afbeelding 2025-04-05 om 23 23 49" src="https://github.com/user-attachments/assets/453d2c07-6a6c-490b-8b8a-ad24c9ac384e" />

## week 8

### Readme
Ik heb de taak op me genomen op de readme te gaan maken. een aantal belangrijke punten die ik heb verwerkt in de readme zijn:

* Een korte beschrijving van wat we hebben gemaakt.
* installatie instructies
* API
* MongoDB
* functionaliteiten
* licentie 
* contact/support

Ik heb hierin uitgelegd wat je moet doen om dit project zelf aan de praat te krijgen en eraan te werken. Door aan de readme te werken ben ik erachter gekomen dat je code op de volgende manier kan declareren in markdown ```code``` .

### evalueren
In week 8 ben ik samen met een test persoon ons ontwerp gaan testen. Hiermee konden wij een goed beeld krijgen of we onze visie hebben hebben behaald. We hebben een aantal tips en verbeteringen voorstellen gekregen zoals, de vragenlijst om een match te vinden kan wat meer uitblinken zodat mensen die functie meer gaan gebruiken. Ook kwamen ik erachter dat de structuur van onze website een beetje onlogisch was. Zo was de zoek en de home pagina hetzelfde maar waren er twee knoppen op de navigatie en verschillende namen die naar de zelfde pagina route. Ik heb een voorstel aan de team gedaan omdat anders te gaan doen. Dat hebben we direct doorgevoerd.
