# Week 1 & 2
De eerste 2 weken waren de introductie opdrachten voor de back-end met mongodb. Ook hebben we de richting gekozen, en zijn we ingedeeld in een groepje. We hebben elkaar dan ook een beetje leren kennen en een idee/concept bedacht. 

# Vakantie

# Week 3

## **A. Oriënteren en begrijpen**
We hebben gekozen voor extra functionaliteiten als het opslaan van dieren om de eindgebruikers ervaring te laten verbeteren door ze sneller hun favorieten dieren terug te laten vinden. We proberen ook de standaard verwachte functies van elk soort matching website terug te brengen in de website. 

## **B. Verbeelden en conceptualiseren**
We hebben deze week vastgesteld wat er allemaal nodig is voor de applicatie, en wat de randvoorwaarde gaat zijn voor de komende weken.
1. Katachtigen adopteren door een verzoek te sturen naar de eigenaar
2: Afbeeldingen kunnen zien van het dier
3: Kunnen filteren en sorteren op de dieren
4: Kunnen inloggen en registreren
5: Gegevens van het dier in kunnen zien
6: Een dier kunnen liken, om op te slaan en later bij terug te komen.

## **C. Prototypen en uitwerken**
Deze week hebben we het over forms gehad in de les, het posten hiervan, en de data verwerken aan de server kant. Ook hebben we een eigen database aangemaakt bij MongoDB, en hebben het weer gehad over de .env bestand met de geheime variabelen. 

## **D. Evalueren**
Met de schermen die nu worden gevisualiseerd door de front-end'ers kunnen we makkelijker zien of we alles hebben of dat we nog aanvullende functies zullen toevoegen. 

## **E. Samen Ontwerpen**
We hebben het met elkaar gehad over hoe de gebruikerservaring gaat zijn, hoe ze de applicatie doorlopen, en wat er allemaal nodig is. 

# Week 4

## **A. Oriënteren en begrijpen**
Ik heb gewerkt aan de producteisen waarbij de eindgebruiker gebruik maakt van sessies met Express Sessions. Zodat ze ingelogd blijven. Ook heb ik gewerkt aan aan de veiligheid van de applicatie waarbij er encryptie wordt gebruikt voor de wachtwoorden met Bcrypt, dit is samen gedaan met Senna. We hebben gekozen voor Express Sessions omdat dit een fijne integratie heeft met Express. Express Session heeft veel functies ingebouwd, ook heeft het verschillende opties voor opslag opties. Dit kan ook fijn zijn om ooit te gaan schalen. Bcrpt is van zichzelf erg veilig, door het gebruik van een sterkte hashing methode, ook is het meer bestendig tegen brute-force methodes. Hoewel het niet 100% bestendig is tegen zulke soort aanvallen. 

## **B. Verbeelden en conceptualiseren**
Het is een groot belang voor de eindgebruiker dat hun gegevens veilig worden opgeslagen, en zo ook dat ze ingelogd blijven in de sessie. Van daar dat we ook hebben gekozen voor het gebruik van sessies. We gebruiken sessies boven localstorage, dit voorkomt gevaren als XSS-attacks/CSRF-attacks, ingelogd blijven op openbare computers.

## **C. Prototypen en uitwerken**
We gebruiken het volgende stuk code. Dit is een deel code gecombineerd van Senna en ik. Het gaat hier om het registreren van de gebruiker met het wachtwoord ge-enrypt.
`  bcrypt.hash(req.body.repassword, 10, async (err, hashedWachtwoord) => {
    let userData = {
      profielfoto: filename,
      voornaam: req.body.voornaam,
      tussenvoegsel: req.body.tussenvoegsel,
      achternaam: req.body.achternaam,
      geslacht: req.body.geslacht,
      postcode: req.body.postcode,
      straatnaam: req.body.straatnaam,
      huisnummer: parseInt(req.body.huisnummer),
      toevoeging: req.body.toevoeging,
      woonplaats: req.body.woonplaats,
      geboortedatum: req.body.geboortedatum,
      telefoonnummer: req.body.telefoonnummer,
      email: req.body.email,
      wachtwoord: hashedWachtwoord,
      liked: [],
    };`
## **D. Evalueren**
In de huidige versie laten we niet op een mooie manier zien of het wachtwoord verkeerd is ingevuld. Dit gaat dan ook op de to-do list om de gebruikerservaring te verbeteren. 

## **E. Samen Ontwerpen**
We hebben code gecombineerd van Senna en mij. Deze hebben we samen gevoegd met de code van de front-enders. 
Ook hebben we na de feedback-sessie gewerkt om GitHub bij te werken met de wiki. 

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

# Week 7
## **A. Oriënteren en begrijpen**
Deze week hebben we het over de build tools gehad. We willen ook Minify gaan gebruiken voor de Javascript en de CSS te verkleinen. Ook verkleinen we de gebruikte afbeeldingen om de snelheid dat ze worden ingeladen te optimaliseren. 
We hebben het pakket node-minify gevonden die het gemakkelijk maakt om met Node de code te verkleinen. Het vermindert ook de load op de server en aan de kant van de eindgebruiker. 

## **B. Verbeelden en conceptualiseren**
De gebruikersbehoefte hier is om een stabiele en snelle ervaring te hebben op de website. Bijvoorbeeld, met een sloom netwerk, op 3g, op een sloom apparaat, etc. Als de website traag laadt, dan klikken mensen snel weg uit frustratie. Als we het zo kunnen optimaliseren om dit te voorkomen zorgt dat voor een top-ervaring voor de eindgebruiker.

## **C. Prototypen en uitwerken**
We lazy loaden de afbeeldingen later op de pagina met het gebruik van het lazy loading attribuut:
`<img loading="lazy" src="..." alt="..." />`
We gebruiken Minify en Uglifyjs hier om de javascript te minifen:
`minify({
   compressor: uglifyES,
   input: 'static/script/script.js',
  output: 'static/script/output.min.js',
 });`

Hetzelfde doen we voor de CSS met het pakket Clean-css:
`minify({
  compressor: cleanCSS,
  input: 'static/style.css',
  output: 'static/converted-css.css',
  callback: function (err, min) {}
});`
Ook hebben ik gewerkt het het fetchen van de data voor de adoptie pagina, met het sorteren en filteren. Dit doe ik aan de server kant, met sessies.
`app.get("/adoptie", async (req, res) => {
  let likedIds;
  let dieren;
  let userFromDb;
  let selectedSortingMethod = "";
  let selectedSpecies = [];
  let selectedGenders = [];

  // Check if there's a selected sorting method in session
  if (req.session.selectedSortingMethod) {
    selectedSortingMethod = req.session.selectedSortingMethod;
  }

  // Check if there are selected species and genders from previous filtering
  if (req.session.selectedSpecies) {
    selectedSpecies = req.session.selectedSpecies;
  }
  if (req.session.selectedGenders) {
    selectedGenders = req.session.selectedGenders;
  }

  try {
    // Getting the animals
    dieren = await db.collection("dieren").find().toArray();

    // Filtering based on selected species
    if (selectedSpecies.length > 0) {
      dieren = dieren.filter((dier) =>
        selectedSpecies.includes(dier.soort.toLowerCase())
      );
    }

    // Filtering based on selected genders
    if (selectedGenders.length > 0) {
      dieren = dieren.filter((dier) =>
        selectedGenders.includes(dier.geslacht.toLowerCase())
      );
    }

    // Sorting based on selected method
    if (req.session.user) {
      // Ophalen antwoorden matching voor soorteren
      const userId = { _id: new ObjectId(req.session.user.id) };
      userFromDb = await db.collection("users").findOne(userId);
      // If the user, for whatever reaseon, does not have the answered question in it's profile, just load all the animals in default sorting
      const doesAnswersExist = userFromDb?.antwoorden ? true : false;
      if (doesAnswersExist) {
        let matchedDier = await match(userFromDb.antwoorden);
        dieren = matchedDier;
      } else {
        dieren = await db.collection("dieren").find().toArray();
      }
    } else if (selectedSortingMethod === "jongOud") {
      dieren.sort((a, b) => a.leeftijd - b.leeftijd);
    } else if (selectedSortingMethod === "oudJong") {
      dieren.sort((a, b) => b.leeftijd - a.leeftijd);
    } else if (selectedSortingMethod === "lichtZwaar") {
      dieren.sort((a, b) => a.gewicht - b.gewicht);
    } else if (selectedSortingMethod === "zwaarLicht") {
      dieren.sort((a, b) => b.gewicht - a.gewicht);
    }

    // Getting the user, for the liked animals
    if (req.session.user) {
      const userId = { _id: new ObjectId(req.session.user.id) };
      userFromDb = await db.collection("users").findOne(userId);
      likedIds = userFromDb?.liked?.map((item) => item.id._id.toString()) || [];
    }

    res.render("pages/adoptie", {
      dieren: dieren,
      user: req.session.user,
      likedIds: likedIds,
      account: req?.session?.user,
      selectedSortingMethod: selectedSortingMethod,
      selectedSpecies: selectedSpecies,
      selectedGenders: selectedGenders,
    });
  } catch (error) {
    console.error("Error fetching, sorting, and filtering animals:", error);
    res.render("pages/adoptie", {
      dieren: [],
      user: null,
      likedIds: null,
      account: req?.session?.user,
      selectedSortingMethod: selectedSortingMethod,
      selectedSpecies: selectedSpecies,
      selectedGenders: selectedGenders,
    });
  }
});` 
## **D. Evalueren**
Ik wil kijken of ik nog de tijd ga hebben om misschien ook de meerdere foto's van het dier te verwerken op de adoptie pagina inplaats van alleen de eerste afbeelding. Maar dit zal in combinatie samen gaan met de front-end(ers). 

## **E. Samen Ontwerpen**
We hebben deze week het vooral gehad over de toegankelijkheid van de code. Ook hebben we gekeken naar elkaar code en het proberen netter te maken door functies te combineren en op te schonen. 

# Week 8

## **A. Oriënteren en begrijpen**
Deze week lag de focus op de laatste puntjes op de i zetten, fouten oplossen, bugs oplossen, en de laatste functies maken. 
Ik heb ook nog een extra functie ingebracht waardoor we kunnen mailen vanaf de website. Bij het aanmaken van een account, adoptie verzoek sturen, contactformulier werkend maken. Ik heb hiervoor gebruik gemaakt van het pakket node-mailer (https://www.nodemailer.com/) en de smtp-service MailSend (https://www.mailersend.com) door hun gratis SMTP dienst, met hun eigen domein. NodeMailer is erg simpel om op te zetten, en neemt veel werk van je af om de mail te versturen. 

## **B. Verbeelden en conceptualiseren**
Ik heb gewerkt aan het duidelijk weergeven wanneer je al een adoptie-verzoek hebt gestuurt naar de desbetreffende gebruiker. 
In de bezoeker sla ik op welke verzoeken zijn gestuurd, met het verzoek-id, en de id van het desbetreffende dier. 
```app.post("/verzoek", checkSession, async (req, res) => {
  // Ophalen aanbiederId via de dierId
  const dierId = { _id: new ObjectId(req.body.dierId) };
  const dierCollection = await db.collection("dieren").findOne(dierId);
  const verzoekData = {
    zoekerId: req.session.user.id,
    dierId: req.body.dierId,
    aanbiederId: dierCollection.aanbieder,
    status: "Nog niet beoordeeld",
  };

  const data = await db.collection("verzoeken").insertOne(verzoekData);

  // Koppel het verzoek dat je stuurt aan de gebruiker die het stuurt
  const idNieuwVerzoek = data.insertedId;
  const profielId = { _id: new ObjectId(req.session.user.id) };

  try {
    await db.collection("users").updateOne(profielId, {
      $push: {
        verstuurdeVerzoeken: {
          verzoekId: idNieuwVerzoek,
          animalId: req.body.dierId,
        },
      },
    });
    sendEmail({
      toEmail: req.session.user.email,
      subject: "Je adoptie verzoek is verstuurd!",
      content:
        "Je adoptie verzoek is verstuurd naar het baasje van " +
        dierCollection.naam,
    });
  } catch (error) {
    console.log(error);
  } finally {
    // Fetch the user again after modifying it. So the session doesnt have old data of the user
    let userRefetched;
    try {
      userRefetched = await db.collection("users").findOne(profielId);
    } catch (error) {
      console.log(error);
    } finally {
      req.session.user = userRefetched;
      res.redirect("/adoptie");
    }
  }
});
```

Vervolgens sla ik dit op in de sessie, dit voorkomt extra verzoeken naar de database. 
Nu kan ik controleren of het verzoek al is gestuurd en kan ik de knop omzetten in 'Verzoek al gestuurd'.
`                        <button type="submit" name="dierId" aria-label="Adopteren" value="<%= dier._id %>" <% if(adoptionRequestAlreadySent) { %> disabled="true" <% } %>><% if(adoptionRequestAlreadySent) { %>
                          Verzoek gestuurd
                          <% } else { %>
                          Adopteren
                          <% } %>
                        </button>`
      if (req.session.user.verstuurdeVerzoeken) {
        req.session.user.verstuurdeVerzoeken.forEach((element) => {
          Object.keys(element).forEach(function (key) {
            if (element[key] == dierId) {
              adoptionRequestAlreadySent = true;
            }
          });
        });
      }`

## **C. Prototypen en uitwerken**
Om de e-mail werkend te maken heb ik gebruik gemaakt van node-mailer.
`const nodemailer = require("nodemailer");`
Deze moet je instellen met de SMTP-instellingen. Het wachtwoord van het SMTP-account hebben we in onze .env gezet.
`const smtpServer = nodemailer.createTransport({
  host: "smtp.mailersend.net",
  port: 587,
  secure: false,
  auth: {
    user: "MS_dbCI4o@trial-ynrw7gyqe2k42k8e.mlsender.net",
    pass: process.env.SMTP_PASSWORD,
  },
});`
Ik heb een aparte functie gemaakt om de e-mail gemakkelijk te kunnen versturen vanaf verschillende plekken in de server.js
`function sendEmail({ toEmail, content, subject }) {
  const mailOptions = {
    from: "PurrfectMatch <purrfect@trial-ynrw7gyqe2k42k8e.mlsender.net>",
    to: toEmail, // Geadresseerde e-mailadres
    subject: subject, // Onderwerp van het e-mailbericht
    text: content, // Tekst van het e-mailbericht
  };
  smtpServer.sendMail(mailOptions, (error, info) => {
    if (error) {
      console.log("Fout bij het versturen van het e-mailbericht:", error);
    } else {
      console.log("E-mailbericht succesvol verstuurd:", info.response);
    }
  });
}`

Deze kan worden gebruikt met een simpele regel code:
`sendEmail({ toEmail: "mail@eviwammes.nl", subject: "test", content: "This is a test!" });`

In de e-mail komt alsnog de naam PurrfectMatch te staan, door de naam die ik heb ingesteld bij de van-adres.

## **D. Evalueren**
De mail functie zou fijn zijn als we het met SSL kunnen versturen. Hiervoor hebben we SSL nodig. Dit zou in principe kunnen zodra de website live staat op een server met een certificaat. 

## **E. Samen Ontwerpen**
Senna en ik hebben elkaars code nog eens goed doorgenomen en vragen aan elkaar gesteld erover. Ook hebben we elkaar tips te geven om de code te verbeteren. 
Dit is de feedback die ik van Senna heb gekregen:
1. Soms staan sommige stukjes van jouw code tussen de routes, ik zou het erboven zetten.
2. En als laaste zou je misschien nog een apparte functie kunnen maken van het renderen van de page adoptie, want je voert precies dezelfde code bij adoptie (regel 412) en like (regel 621) uit.

Hierna heb ik mijn code aangepast en er een aparte functie voor gemaakt:
`async function fetchingAnimals(
  user,
  selectedSortingMethod,
  selectedSpecies = [],
  selectedGenders = []
) {
  let likedIds = [];
  let dieren = [];
  let userFromDb;

  try {
    // Getting the animals
    dieren = await db.collection("dieren").find().toArray();

    // Getting the user, for the liked animals
    if (user) {
      const userId = { _id: new ObjectId(user.id) };
      userFromDb = await db.collection("users").findOne(userId);
      likedIds = userFromDb?.liked?.map((item) => item.id._id.toString()) || [];
    }

    // Filtering based on selected species
    if (selectedSpecies.length > 0) {
      dieren = dieren.filter((dier) =>
        selectedSpecies.includes(dier.soort.toLowerCase())
      );
    }

    // Filtering based on selected genders
    if (selectedGenders.length > 0) {
      dieren = dieren.filter((dier) =>
        selectedGenders.includes(dier.geslacht.toLowerCase())
      );
    }

    // Sorting based on selected method
    if (user && selectedSortingMethod === "relevant") {
      // Ophalen antwoorden matching voor soorteren
      const userId = { _id: new ObjectId(user.id) };
      userFromDb = await db.collection("users").findOne(userId);
      // If the user, for whatever reaseon, does not have the answered question in its profile, just load all the animals in default sorting
      const doesAnswersExist = !!userFromDb?.antwoorden;
      if (doesAnswersExist) {
        const matchedDier = await match(userFromDb.antwoorden);
        dieren = matchedDier;
      } else {
        dieren = await db.collection("dieren").find().toArray();
      }
    } else if (selectedSortingMethod === "jongOud") {
      dieren.sort((a, b) => a.leeftijd - b.leeftijd);
    } else if (selectedSortingMethod === "oudJong") {
      dieren.sort((a, b) => b.leeftijd - a.leeftijd);
    } else if (selectedSortingMethod === "lichtZwaar") {
      dieren.sort((a, b) => a.gewicht - b.gewicht);
    } else if (selectedSortingMethod === "zwaarLicht") {
      dieren.sort((a, b) => b.gewicht - a.gewicht);
    }

    return { dieren, userFromDb, likedIds };
  } catch (error) {
    console.error("Error fetching, sorting, and filtering animals:", error);
    return { dieren: [], userFromDb: null, likedIds: [] };
  }
}`


# Week 9 (/10) Beoordeling

# Bronnen
ChatGPT. (n.d.). https://chat.openai.com/ voor het filteren van de dieren, om hier hulp bij te krijgen
MDN Web Docs. (n.d.). MDN Web Docs. https://developer.mozilla.org/en-US/
EJS -- Embedded JavaScript templates. (n.d.). https://ejs.co/#docs