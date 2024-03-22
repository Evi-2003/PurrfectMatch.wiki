# Wiki Senna Hoving

## Week 4 (04/03 - 10/03)
Deze week ben ik begonnen met het aan maken van een database op mongoDB, daar heb ik vervolgens objecten uit proberen te verbinden met de database en te posten en get naar/van de database. Dit heb ik als eerst gedaan aan de hand van de guide van mongoDB(https://www.mongodb.com/docs/guides/crud/read/). Hiermee heb ik dus de sample data over planeten uit mijn databse opgehaald en weergeven op een pagina. Ook heb een form hierbij toegevoegd waarmee je een objecten toe kan voegen aan de database met bijna dezelfde soort code als het ophalen. 

```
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
Nadat het verbinden met de database en te posten en get naar/van de database was gelukt kwam ik door de voorbeelden dat ik het op een onhandige manier had gemaakt en het niet logisch is voor mezelf en andere. Dus ik heb gekeken naar dingen die beter konden, zoals: twee keer verbinding maken met de database, de finally en catch functie, de manier van data meegeven aan de ejs files. Op basis hiervan heb ik mijn code verbeterd waardoor het een stuk beter werkte en vooral duidelijke is wat er gebeurt. 

```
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

```
app.post("/inloggen", async (req, res) => {
  const user = await db.collection("users").findOne({ email: req.body.email });
  if (user) {
    let checkWachtwoord = req.body.wachtwoord === user.wachtwoord;
    if (checkWachtwoord) {
      res.redirect("/profiel");
    } else {
      res.send("password not correct");
    }
  } else {
    res.redirect("/registreren");
  }
});
```

## Week 6 (18/03 - 24/03)
Afgelopen week heb de wacthwoorden van de gebruiker gehashed. Dit heb ik gedaan met behulp van bycrypt, bcrypt was op een makkelijke manier toe te voegen aan de huidige code en had ook een goede beschrijving op github. Dus als de gebruiker nu registreerd wordt het wachtwoord dat naar de database wordt gepost eerst gehashed, doormiddel van de volgende code `bcrypt.hash(req.body.repassword, 10, async (err, hashedWachtwoord)`. Het inloggen met de gahashde wacthwoorden was iets lastiger, eerst had ik het namelijk allemaal in één functie waardoor ik het zelf niet echt overzichtelijk meer vond. 
```
async function checkUser(email, wachtwoord) {
  const user = await db.collection("users").findOne({ email: email });
  if (user) {
    let checkWachtwoord = req.body.wachtwoord === user.wachtwoord;
    let checkWachtwoord = await bcrypt.compare(wachtwoord, user.wachtwoord);

    if (checkWachtwoord) {
      res.redirect("/profiel");
      return true;
    } else {
      res.send("password not correct");
      return false; 
    }
  } else {
    res.redirect("/registreren");
    return false;
  }
}
```

Dus vervolgens  heb ik het vegelijken van het ingevulde en gehashed/opgeslagen wachtwoord een apparte functie gemaakt die in de post functie wordt opgeroepen en wacht op een response (true/false).
```
async function checkUser(email, wachtwoord) {
  const user = await db.collection("users").findOne({ email: email });
  if (user) {
    let checkWachtwoord = await bcrypt.compare(wachtwoord, user.wachtwoord);

    if (checkWachtwoord) {
      return true;
    } else {
      return false; 
    }
  } else {
    return false;
  }
}
```

### Sessions
Ook ben ik deze week nog bezig geweest met het toevoegen van sessions, waarbij ik express-sessions heb gebruikt. Hierbij heb ik eigenlijk heel simpel alleen de 'logginResultaat' samen met de user id meegegeven aan session, en vervolgens kijk ik bij de profile route of de session.user true of false is en op basis daarvan kan de gebruiker wel of niet naar de profile page. Wel heb ik het gevoel dat ik nog iets mis. 

```
app.post("/inloggen", async (req, res) => {
  let email = req.body.email
  let wachtwoord = req.body.wachtwoord

  logginResultaat = await checkUser(email, wachtwoord);

  if (logginResultaat) {
    req.session.user = logginResultaat;
    res.redirect("/profiel");
  } else {
    res.send('email of wachtwoord is onjuist');
  }
});
```

### Vragen
- Heb ik de sessions nu helemaal goed geimplementeerd, of mis ik nog een belangrijk onderdeel? 
- Moet ik nog meer waardes meegeven aan session? 