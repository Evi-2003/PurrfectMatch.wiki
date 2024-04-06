# Week 4
Deze week was ik begonnen met het verder maken van het registreren en van gegevens, en deze kunnen inzien op een andere pagina. 
Nadat ik dit werkend had gemaakt, ging ik over in het veranderen naar een login scherm hiervan maken, waarbij je nadat je was ingelogd bij de inzendingen/gebruikers pagina terecht kon.

Ook heb ik meteen even gekeken naar het encryptie gedeelte van het wachtwoord, dit heb ik gedaan met het pakket bcrypt die ChatGPT heeft aangeraden. Zo kon ik na registratie en bij het inloggen het wachtwoord encrypted opslaan in de database. 

Ook heb ik het pakket "express-session" gebruikt om de sessie bij de te houden aan de serverkant van de applicatie. Ook kunnen gebruikers uitloggen, hier 'detroy' ik de sessie waardoor de gebruiker is uitgelogd. Dan kan de gebruiker vervolgens ook niet meer bij de inzendingen/gebruikers pagina.

Dit wil ik meenemen naar volgende week, waarbij we de login gaan gebruiken voor het project. 

Ik heb momenteel niet echt vragen voor de andere. Ook omdat we wel goed met elkaar communiceren. 

# Week 5

## **A. Oriënteren en begrijpen**
Deze week was een combinatie van de techniek maar ook een stuk interactie. We hebben gefocust op Git maar ook Ejs. Ook hebben we de database ingericht. 

## **B. Verbeelden en conceptualiseren**
De belang van de gebruiker is om de nieuwste data te zien binnen de website. Ook verwacht dat de gebruiker dat de header en footer op de pagina's niet veranderen van styling. Omdat we deze hebben opgesplit in partials is dit makkelijker te beheren voor de ontwikkelaars, maar heeft het ook een voordeel voor de eindgebruiker. 

## **C. Prototypen en uitwerken**
We hebben de footer en header in verschillende partials opgesplit. 

## **D. Evalueren**
We hebben deze week de statische pagina's omgezet naar dynamische pagina's. Waarbij de nieuwe data meteen in de pagina's komen. Hier hebben we met elkaar aan gewerkt. 

## **E. Samen Ontwerpen**
Deze week liepen we tegen enkele problemen aan met Git. Het ging vooral om merge conflicten met de verschillende branches. Hier hebben we samen aan gewerkt. Tijdens de feedback sessie hebben we gewerkt de to-do's. 

# Week 6
## **A. Oriënteren en begrijpen**
Deze week heb ik vooral de focus gelegd op de dynamische paden, bijvoorbeeld, naar de pagina van het dier dat geadopteerd kan worden. 
Hierin probeerde ik het dier, via de url, terug te krijgen op de pagina. Maar ik moest er wel voor zorgen dat als er 2 dezelfde dieren zijn met bijvoorbeeld de naam dat het wel kan. In principe kon dit makkelijk opgelost worden door gebruik te maken van ID's. Maar ik was hier toch niet helemaal fan van, omdat het linkje er uit zou zien als '/adopteren/234tbvcde4t43' inplaats van de dier van de naam. Dit kon ook worden opgelost door bijvoorbeeld een gebruikersnaam te koppelen aan de dieren, maar dat zou ook niet optimaal gaan, want de dieren maken niet zelf een account/username maar het baasje voor de dieren. 
Hierdoor heb ik gekozen voor een andere oplossing, nog wel het gebruik maken van de id's, maar wel in combinatie met de naam van 't dier. 
Nu is het linkje geworden: '/adopteren/charlie?id=234gfe234'.

Zo kan het linkje nog wel worden herkend door de gebruiker, en kan het dier goed worden terugvonden.

## **B. Verbeelden en conceptualiseren**
Zoals in A aangegeven heb ik geprobeerd rekening te houden met de eindgebruiker in het linkje zelf. Ik heb geprobeerd verschillende ideeën  hier in mee te nemen, zoals een username aan een dier, of dat 1 dier maar een keer kan bestaan. Ik vond de beste oplossing, voor de eindgebruiker, om een combinatie van het id en de naam te gebruiken in de URL.

Ook ben ik bezig geweest met het liken van een dier. Door het liken kan de gebruiker het dier snel terugvinden. Dit kan meteen op de assortiment pagina, en kan de gelikte dieren terug vinden op zijn account.

## **C. Prototypen en uitwerken**
Voor de eindgebruiker is het van belang dat punten als de URL en hoe je bijvoorbeeld een dier een like moet geven zo duidelijk mogelijk zijn. We hadden in het prototype in Figma al wel een goede opzet hiervoor. Maar deze week heb ik dus rekening geprobeerd te houden met het herkennen van de URL met gemak.

Op deze manier wordt het linkje opgesteld:
`            <a
              href="/adoptie/<%= dier.naam %>?id=<%= dier._id %>"
              aria-label="Ga naar dit <%= dier.naam %>"
            >`

`// Dynamic route for the animals
app.get("/adoptie/:name", async function (req, res) {
  const id = req.query.id;
  let dier;
  try {
    // Zoek de bijhorende dier erbij
    dier = await db.collection("dieren").findOne({ _id: new ObjectId(id) });
  } finally {
    return res.render("pages/dier", { dier: dier });
  }
});`

Het liken van een dier is nog in ontwikkeling, omdat ik nog geen toegang heb tot de ingelogde user kan je nu tijdelijk oneindig liken. 
Maar het liken is op deze manier ingericht:
`// Liken van een dier
app.post("/like", async (req, res) => {
  const id = { _id: new ObjectId(req.body.dier) };
  let likeCount; // Voor het bijhouden van de likes
  let dier;
  let dieren;
  try {
    // Zoek de bijhorende dier erbij
    dier = await db.collection("dieren").findOne(id);
  } finally {
    console.log(dier);
    // If there is no likes, make it 1.
    if (dier) {
      console.log(dier);
      likeCount = dier.likes ? (dier.likes += 1) : 1;
    }
    // Updating the likes
    await db.collection("dieren").updateOne(id, { $set: { likes: likeCount } });
    // Getting the updated dieren array
    dieren = await db.collection("dieren").find().toArray();
    // Re-rendering the page with the new dieren
    res.render("pages/adoptie", { dieren: dieren });
  }
});`

## **D. Evalueren**
Ik probeer zelf mijn code goed na te lezen of het begrijpbaar is met de comments. Ook probeer ik gekregen feedback zoveel mogelijk mee te nemen naar de code toe en probeer ook andere tips te geven. 


## **E. Samen Ontwerpen**
We proberen elkaar zoveel mogelijk feedback te geven tijdens het programmeren en het ontwerp zelf. Ik had als tip meegegeven aan de front-enders om te letten op de aria-labels, meta titles, en de toegankelijkheid in het algemeen. Ik probeer ook zoveel mogelijk open te staan voor feedback van de anderen. 