# Verslag Jelle

## Week 3

In de eerste weken hebben we vooral veel nieuwe backend-code geleerd. Dit was voor mij een geheel nieuw onderwerp, en ik heb hierdoor mijn kennis van frontend aanzienlijk verbreed. Ik heb geleerd hoeveel mogelijkheden er zijn met slechts enkele regels code, zoals het koppelen van een server aan een project.

## Week 4

Deze week zijn we ons meer gaan focussen op de inlog functie van de applicatie. Zo zijn we erachter gekomen dat er per gebruiker maar 1 email mag zijn. Omdat we dit stukje error handeling nog niet in ons registratie formulier hadden zocht hij bij het inloggen altijd naar de eerste gebruiker. Hier hadden we lang last van omdat ik maar niet kon inloggen. **Zo heb ik dus geleerd hoe belangrijk error handeling is als je met een database werkt.** 
*Methoden gebruikt:*
- **Expert Interview** (Vraag aan Ivo over de IP whitelist)
- **Literature Study** (Zoeken naar oplossingen op internet)

![image](https://github.com/user-attachments/assets/09361087-0033-45c7-b9b0-bd76603df57a)

Later in de week zijn we verder gegaan met een stukje hacking over het internet verkeer en hebben we geleerd dat niks op het internet veilig is. Vooral als je een http site hebt en geen https. Ook hebben we het gehad over xss en hoe je je code kan beveiligen tegen injectie code. Wachtwoorden beveiligen met bycrypt is ook iets wat we in ons eigen project willen gaan gebruiken alleen zijn we hier nog niet aan toegekomen.
*Methoden gebruikt:*
- **Literature Study** (Beveiligingsmethoden zoals XSS en bcrypt)

Ik ben begonnen met de Clash of Clans API importeren in de applicatie alleen had ik hier veel moeite mee aan het begin. Omdat de API een IP whitelist heeft heb ik aan Ivo gevraagd wat ik het beste kon doen en na verder zoeken op internet ben ik erachter gekomen dat je via een proxy van Clash of Clans zelf de requests kan omleiden.
*Methoden gebruikt:*
- **Expert Interview** (Vraag aan Ivo over proxy)
- **Literature Study** (Zoeken op internet naar de oplossing)
  
![image](https://github.com/user-attachments/assets/cb19acc7-1f58-48a0-a3b7-71ef3021401e)

## Week 5
Ik ben deze week vooral verder gegaan met bug fixing. Zo heb ik ervoor gezorgd dat er een 404-route is met een mooi gestileerde pagina, zodat gebruikers een nette foutmelding krijgen als ze een niet-bestaande pagina bezoeken. Daarnaast heb ik een uitlogfunctie geïmplementeerd, waarmee gebruikers veilig kunnen uitloggen en hun sessie correct wordt beëindigd.  
*Methoden gebruikt:*
- **Usability Testing** (Testen van de 404-pagina en uitlogfunctie)

![image](https://github.com/user-attachments/assets/3bb73c10-5b3d-4992-ba11-48b4348d9831)

Verder heb ik verschillende kleine bugs opgelost die invloed hadden op de gebruikerservaring en de stabiliteit van de applicatie. Ik heb bijvoorbeeld een probleem verholpen waarbij bepaalde pagina's niet goed werden geladen en een foutmelding gaven. Ook heb ik gewerkt aan het verbeteren van de beveiliging door ervoor te zorgen dat sessies correct worden vernietigd bij het uitloggen, zodat er geen ongeautoriseerde toegang mogelijk is.  

Tot slot heb ik nog wat optimalisaties doorgevoerd in de code om de prestaties van de applicatie te verbeteren. Dit omvatte onder andere het refactoren van sommige functies en het opruimen van overbodige code.
*Methoden gebruikt:*
- **Usability Testing** (Testen van de applicatie's functionaliteit en prestaties)
- **Benchmarking** (Prestaties van de applicatie verbeteren)

## Week 6
Deze week kwamen we erachter dat we nog niet echt een matching gedeelte hadden en alleen nog een soort standaard zoekfunctie. Omdat deze functionaliteit eigenlijk ook al bestaat in de game zelf hebben we ervoor gekozen een soort vragenlijst toegevoegd die je echt matcht aan een select aantal clans. Dit heb ik gedaan door frontend javascript alle antwoorden op te slaan en ze daarna door te sturen naar de back-end, hierna heb ik er een API aanroep van gemaakt en het resultaat getoond op de al-gemaakte resultaat pagina.
*Methoden gebruikt:*
- **Usability Testing** (Testen van de vragenlijstfunctionaliteit)

Ik had hier eerst nog veel moeite mee aangezien de API niet werkte zoals ik wou. Na veel naar de link gekeken te hebben kwam ik hier uiteindelijk wel achter en heb ik de link beter geformatteerd. Dit had uiteindelijk te maken met de landcodes die Clash of Clans accepteert. Dus heb ik na overleg met Ivo sommige landen een landcode gegeven in plaats van een naam als data attribuut om die uiteindelijk door te geven aan de API.
*Methoden gebruikt:*
- **Expert Interview** (Vraag aan Ivo over de landcodes)

![image](https://github.com/user-attachments/assets/0a6cda59-d5b0-403b-8d3e-4ffa961aa21d)

Hierna werkte alles goed en werden de juiste resultaten getoond.

## Week 7
Deze week ben ik vooral weer verder gegaan met kleine bugs fixen, zo heb ik een paar redirects verwijderd en heb ik gekeken naar functies die niet gebruikt worden en die knoppen heb ik weggehaald. Zo hebben we nog helemaal geen functie om je account te bewerken en dit hebben we dan (voor nu) ook verwijderd.
*Methoden gebruikt:*
- **Usability Testing** (Verwijderen van onbruikbare functies om de gebruikerservaring te verbeteren)
