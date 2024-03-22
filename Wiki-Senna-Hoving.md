# Wiki Senna Hoving

## Week 4 (04/03 - 10/03)
Deze week ben ik begonnen met het aan maken van een database op mongoDB, daar heb ik vervolgens objecten uit proberen te 'lezen' en 'creëren'. Dit heb ik als eerst gedaan aan de hand van de guide van mongoDB(https://www.mongodb.com/docs/guides/crud/read/). Hiermee heb ik dus de sample data over planeten uit mijn databse opgehaald en weergeven op een pagina. Ook heb een form hierbij toegevoegd waarmee je een objecten toe kan voegen aan de database met bijna dezelfde soort code als het ophalen. 

```
/* mongodb datebase lezen */
const { MongoClient } = require("mongodb");
const uri = process.env.API_KEY;
const client = new MongoClient(uri);
async function run() {
  try {
    await client.connect();
    // database and collection code goes here
    const db = client.db("sample_guides");
    const coll = db.collection("planets");

    // find code goes here
    const cursor = coll.find();

    // iterate code goes here
    await cursor.forEach(planet =>{
      console.log(planet), 
      planetsArray.push(planet);
    })

  } finally {
    // Ensures that the client will close when you finish/error
    await client.close();
  }
}
run().catch(console.dir);

/* route */
app.get('/planets', function (req, res) {
  res.render('planets', { planets: planetsArray })
})

/* mongodb datebase creëren */ 
app.post('/', async (req, res) => {
  try {
    await client.connect();
    const db = client.db('sample_guides');
    const coll = db.collection('planets');

    const planetData = {
      name: req.body.name,
      orderFromSun: req.body.orderFromSun
    };

    await coll.insertOne(planetData);

    // Vernieuw de lokale array met de nieuwste gegevens uit de database
    const cursor = coll.find();
    planetsArray = await cursor.toArray();

    res.redirect('/planets');
  } catch (error) {
    console.error('Fout bij het toevoegen van de planeet:', error);
    res.status(500).send('Interne serverfout');
  } finally {
    await client.close();
  }
});
```

### Verbetering 
Nadat het verbinden met de database en te posten naar de database was gelukt kwam ik door de voorbeelden dat ik het op een onhandige manier had gemaakt en het niet logisch is voor mezelf en andere. Dus ik heb gekeken naar dingen die beter konden, zoals: twee keer verbinding maken met de database, de finally en catch functie, de manier van data meegeven aan de ejs files. Op basis hiervan heb ik mijn code verbeterd waardoor het een stuk beter werkte en vooral duidelijke is wat er gebeurt. 

```
/* DB */
const { MongoClient, ServerApiVersion, ObjectId, CommandStartedEvent } = require('mongodb')
const uri = `mongodb+srv://${process.env.DB_NAME}:${process.env.DB_PASSWORD}@project-tech.aryifkw.mongodb.net/?retryWrites=true&w=majority&appName=project-tech`

// Create a MongoClient with a MongoClientOptions object to set the Stable API version
const client = new MongoClient(uri, {
  serverApi: {
    version: ServerApiVersion.v1,
    strict: true,
    deprecationErrors: true,
  }
});

client.connect();
const db = client.db("sample_guides");

/* Find */
app.get('/', async (req, res) => {
  let query = {}
  let options = { 
    sort: { orderFromSun: 1 },
    collation: { locale: 'en', caseLevel: false }
  };

  const planets = await db.collection('planets').find(query, options).toArray();
  res.render('index', { planets });
})

/* Post */
app.post('/', async (req, res) => {
  let planetsData = {
    name: req.body.name,
    orderFromSun: parseInt(req.body.orderFromSun)
  }

  db.collection('planets').insertOne(planetsData)
  res.redirect('/')
})
```

### Toepassing 
Nadat mijn code werkte via het voorbeeld heb ik gekeken hoe ik dit toe kan passen op het inlog gedeelte van de app. Hiervoor heb ik eerst gekeken bij wat er allemaal van toepassing komt bij inlog en registratie formulieren, daarbij ben ik tot de volgende functie uitgekomen: 
- Kunnen inloggen als de gebruiker een bestaand account heeft
- Kunnen registreren als nog geen account
- Als gebruiker al een account heeft, niet nog een account kunnen aanmaken
- Foutmeldingen / feedback als gebruiker dingen niet goed invuld 
- Vergrendeling na meerdere mislukte pogingen (nice to have)
- Wachtwoord herstel

Hiermee ben ik begonnen met het wachtwoord herstel, wat neer komt op het patchen van een object omdat ik de rest van de funties al had maar die alleen nog anders neer moest zetten. Het patchen is alleen tot nu toe nog niet gelukt, er zit nog ergens een fout tussen de form en server, want de ingevulde data komt niet goed over.

### Vragen 
Miss ik nu nog functie voor het inloggen en registreren?

## Week 5 (11/03 - 17/03)
Deze week heb ik verder gewerkt aan de inlog en registratie feature in de app, ik ben begonnen waar ik vorige week niet helemaal uitkwam. Namelijk get aanpassen / patchen van een object in de database. Het is een heletijd niet gelukt, ik heb van alles geprobeert maar uiteindelijk heb ik het nagevraagd en ben ik erachter gekomen dat de 'methode' patch niet echt gebruikt word, en ik beter gebruik kon maken van post. 

### Toevoegen
Daarna was het maken van de registratie pagina eigenlijk heel simpel, hiervoor kon ik namelijk grootendeels van mijn test post gebruiken, dus dat is samen met het aanpassen van de objecten goed gelukt. 
Het inlog was echter wel nog een kleine uitdaging, in het begin wist ik namelijk niet zo goed hoe ik dit moest gaan maken. Maar uiteindelijk heb ik het op de volgende manier gedaan: ik haal het ingevulde email en wachtwoord op iit het form die stop ik in een const, vervolgens kijk ik of de email overheenkomt met een uit de database, als laatst vergelijk ik het ingevoerde wachtwoord met het wachtwoord van de opgehaalde email.

### Verbeteren
En het hashen en sessions toegevoegd.