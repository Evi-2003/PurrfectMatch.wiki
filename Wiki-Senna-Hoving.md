# Wiki Senna Hoving

## Week 4 (04/03 - 10/03)
Deze week ben ik begonnen met het aan maken van een database op mongoDB, daar heb ik vervolgens objecten uit proberen te 'lezen' en 'creëren'. Dit heb ik als eerst gedaan aan de hand van de guide van mongoDB(https://www.mongodb.com/docs/guides/crud/read/). Hiermee heb ik dus de sample data over planeten uit mijn databse opgehaald en weergeven op een pagina. Ook heb een form hierbij toegevoegd waarmee je een objecten toe kan voegen aan de database met bijna dezelfde soort code als het ophalen. 

### Verbetering 
Nadat het 'lezen' en 'creëren' was gelukt kwam ik door de voorbeelden dat ik het op een onhandige manier had gemaakt en het niet logisch is voor mezelf en andere. Dus ik heb gekeken naar dingen die beter konden, zoals: twee keer verbinding maken met de database, de finally en catch functie, de manier van data meegeven aan de ejs files. Op basis hiervan heb ik mijn code verbeterd waardoor het een stuk beter werkte en vooral duidelijke is wat er gebeurt. 

### Toepassing 
Nadat mijn code werkte via het voorbeeld heb ik gekeken hoe ik dit toe kan passen op het inlog gedeelte van de app. Hiervoor heb ik eerst gekeken bij wat er allemaal van toepassing komt bij inlog en registratie formulieren, daarbij ben ik tot de volgende functie uitgekomen: 
- Kunnen inloggen als de gebruiker een bestaand account heeft
- Kunnen registreren als nog geen account
- Als gebruiker al een account heeft, niet nog een account kunnen aanmaken
- Foutmeldingen / feedback als gebruiker dingen niet goed invuld 
- Vergrendeling na meerdere mislukte pogingen (nice to have)
- Wachtwoord herstel
<<<<<<< HEAD
Hiermee ben ik begonnen met het wachtwoord herstel, wat neer komt op het patchen van een object omdat ik de rest van de funties al had maar die alleen nog anders neer moest zetten. Het patchen is alleen tot nu toe nog niet gelukt, er zit nog ergens een fout tussen de form en server, want de ingevulde data komt niet goed over.

### Vragen
Mis ik nu nog functies voor het inloggen en registreren
=======

Hiermee ben ik begonnen met het wachtwoord herstel, wat neer komt op het patchen van een object omdat ik de rest van de funties al had maar die alleen nog anders neer moest zetten. Het patchen is alleen tot nu toe nog niet gelukt, er zit nog ergens een fout tussen de form en server, want de ingevulde data komt niet goed over.
>>>>>>> e576af6a43196d4ef0f8204fe87ab63e361a6181
