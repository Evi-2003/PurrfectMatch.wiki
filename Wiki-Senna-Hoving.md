# Wiki Senna Hoving

## Week 4 & 3 (27/02 - 10/03)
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
Nadat mijn code werkte via het voorbeeld heb ik gekeken hoe ik dit toe kan passen op het inlog gedeelte van de app. Hiervoor heb ik eerst gekeken bij wat er allemaal van toepassing komt en wat de gebruiker verwacht bij inlog en registratie formulieren, daarbij ben ik tot de volgende functie uitgekomen: 
- Kunnen inloggen als de gebruiker een bestaand account heeft
- Kunnen registreren als nog geen account
- Als gebruiker al een account heeft, niet nog een account kunnen aanmaken
- Foutmeldingen / feedback als gebruiker dingen niet goed invuld 
- Ingevulde gegevens gblijven staan als iets fout word ingevuld (behalve wachtwoord)
- Acount gegevens later kunnen aanpassen

Hiermee ben ik begonnen met het wachtwoord herstel, wat neer komt op het patchen van een object omdat ik de rest van de funties al had maar die alleen nog anders neer moest zetten. Het patchen is alleen tot nu toe nog niet gelukt, er zit nog ergens een fout tussen de form en server, want de ingevulde data komt niet goed over.

### Vragen 
Miss ik nu nog functie voor het inloggen en registreren?

## Week 5 (11/03 - 17/03)
Deze week heb ik verder gewerkt aan de inlog en registratie feature in de app, ik ben begonnen waar ik vorige week niet helemaal uitkwam. Namelijk get aanpassen / patchen van een object in de database. Het is een heletijd niet gelukt, ik heb van alles geprobeert maar uiteindelijk heb ik het nagevraagd en ben ik erachter gekomen dat de 'methode' patch niet echt gebruikt word, en ik beter gebruik kon maken van post. 

```
/* Profiel aanpassen */
app.post("/profielAanpassen", async (req, res) => {
    let userId = { _id: new ObjectId(req.session.user.id) };
    let userGegv = await db.collection("users").findOne(userId);
    let email = userGegv.email;
    let wachtwoord = req.body.wachtwoord;

    profielAanpassen = await checkUser(email, wachtwoord);
    if (profielAanpassen) {
      let userData = {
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
      };

      await db.collection("users").updateOne(userId, { $set: userData });
      res.redirect("/profiel");
    } else {
      res.redirect("/profiel");
    }
  }
);
```

### Toevoegen
Daarna was het maken van de registratie pagina eigenlijk heel simpel, hiervoor kon ik namelijk grootendeels van mijn test post gebruiken, dus dat is samen met het aanpassen van de objecten goed gelukt. 
Het inlog was echter wel nog een kleine uitdaging, in het begin wist ik namelijk niet zo goed hoe ik dit moest gaan maken. Maar uiteindelijk heb ik het op de volgende manier gedaan: ik haal het ingevulde email en wachtwoord op uit het form die stop ik in een const, vervolgens kijk ik of de email overheenkomt met een uit de database, als laatst vergelijk ik het ingevoerde wachtwoord met het wachtwoord van de opgehaalde email.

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

### checkUser
Dus vervolgens  heb ik het vegelijken van het ingevulde en gehashed/opgeslagen wachtwoord een apparte functie gemaakt die in de post functie wordt opgeroepen en wacht op een response (true/false). Ik heb hier een apparte functie van gemaakt omdat ik deze meerdere keer gebruik, en we op deze manier deze functie kunnen aanroepen bij de routes voor de pagina's waar de gebruiker alleen op kan komen als die ingelogd is. 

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

## Week 7 (25/03 - 31/03)
Deze week ben ik bezig geweest met het maken van de verzoeken feature, waarbij een gebruiker die een dier toevoegd aan de app verzoeken krijgt van andere gebruikers en die kan accepteren of weigeren. Hiervoor heb ik een nieuwe collectie aangemaakt in de database, waar alle verzoeken worden neergezet. Voor het sturen van de verzoeken heb ik de volgende code geschreven, waarbij ik het id van de zoeker, aanbieder en het dier post naar de database. 

```
app.post("/verzoek", checkSession, async (req, res) => {
  const dierId = { _id: new ObjectId(req.body.dierId) };
  const dierCollection = await db.collection("dieren").findOne(dierId);

  let verzoekData = {
    zoekerId: req.session.user.id, 
    dierId: req.body.dierId, 
    aanbiederId: dierCollection.aanbieder,
    status: 'Nog niet beoordeeld',
  }

  await db.collection("verzoeken").insertOne(verzoekData);
  res.redirect("/profiel");
})
```

### Ophalen 
En vervolgens als een zoekende gebruiker dan een dier adopteerd, krijg de aanbieder eerst een verzoek die de aanbieder kan accepteren of weigeren. Omdat ik bij het verzoeken van een dier al een status meegeef aan het verzoek object in de database, hoef ik met deze code alleen die status waarde te veranderen. 

```
app.post("/accepteren", async(req, res) => {
  let verzoekId = { _id: new ObjectId(req.body.verzoekId) };

  if(req.body.accepteren === 'accepteren') {
    await db.collection("verzoeken").updateOne( verzoekId, { $set: { status: 'Geaccepteerd' } });
  } else if (req.body.accepteren === 'weigeren') {
    await db.collection("verzoeken").updateOne( verzoekId, { $set: { status: 'Geweigerd' } });
  }
  res.redirect('/profiel')
})
```

### Aanpassen 
Ook heb ik deze week nog het aanpassen van een account aangepast omdat we nu sessions hadden kon ik de gegevens van de gebruiker alvast inladen in het formulier, zodat de gebruiker dat nu allemaal hoeft over te typen. Bijvoorbeeld hier laad ik de naam van de gebruiker in met `<%= account.voornaam %>`, doordat ik die heb meegegevens aan de profiel pagina met sessions.

```
<div class="registreerinput">
  <label for="naam">Naam</label>
    <div class="naam">
      <input type="text" id="voornaam" name="voornaam" value="<%= account.voornaam %>" />
      <input type="text" id="tussenvoegsel" name="tussenvoegsel" value="<%= account.tussenvoegsel %>" />
      <input type="text" id="achternaam" name="achternaam" value="<%= account.achternaam %>" />
    </div>
</div>
```

Ook heb ik hierdoor de foutmeldingen kunnen geven als de gebruiker zijn wachtwoord of email verkeerd invuld, of als de gebruiker probeerd te regitreren met een bestaand account / email. 
```
if (
  logginResultaat &&
  !logginResultaat.verkeerdWachtwoord &&
  !logginResultaat.geenAccount
) {
  req.session.user = logginResultaat;
  res.redirect("/profiel");
} else if (logginResultaat && logginResultaat.verkeerdWachtwoord) {
  req.session.failedEmail = email;
  res.render("pages/inloggen", {
    error: "Wachtwoord is onjuist",
    failedEmail: req.session.failedEmail,
  });
} else if (logginResultaat && logginResultaat.geenAccount) {
  res.render("pages/inloggen", {
    error: "Email onbekend, nog geen account",
  });
}
```

## Week 8 (01/04- 07/04)
Deze week heb ik het matchen van de gebruiker met een dier gemaakt, ik heb ervoor gezorgd dat de antwoorden op de vragen van zowel de gebruiker als dieren naar de database worden gepost. Bij de volgende code zorg ik ervoor dat de gebruiker na het invullen van de vragenlijst gematched word met een dier, en dan op de detail pagina van dat dier terecht komt. Als eerst post ik de vragen naar de database, vervolgens geef ik de antwoorden mee aan de functie 'match' (zie onder voorbeeld'). En als laats zorg ik ervoor dat de hoogste matches (als er meerderen zijn) appart worden genomen, en van die er random één wordt gekozen. Die randomizer zorgt ervoor dat niet alleen het dier dat 'boven' in de database staat gekozen word, maar elk dier evenveel kans maakt om gematched te worden met een zoeker. 

```
app.post("/matchenVragenlijst", async (req, res) => {
  let antwoorden = {
    vraag1: req.body.vraag1,
    vraag2: req.body.vraag2,
    vraag3: req.body.vraag3,
    vraag4: req.body.vraag4,
    vraag5: req.body.vraag5,
    vraag6: req.body.vraag6,
  };

  let email = req.session.user.email;
  let wachtwoord = req.session.user.wachtwoord;
  logginResultaat = await checkUser(email, wachtwoord);
  let id = logginResultaat.id;
  await db
    .collection("users")
    .updateOne({ _id: id }, { $set: { antwoorden: antwoorden } });

  let matchedDier = await match(antwoorden);

  if (matchedDier.length > 0) {
    let besteMatch = matchedDier.filter(
      (dier) => dier.matchedCount === matchedDier[0].matchedCount
    );

    let randomNummer = Math.floor(Math.random() * besteMatch.length);
    res.redirect(
      `/adoptie/${besteMatch[randomNummer].naam}?id=${besteMatch[randomNummer]._id}`
    );
  } else {
    res.send("er is iets fout gegaan");
  }
});
```  

### Match
Met de volgende code vergelijk ik de antwoorden op de zes vragen van de dieren en gebruiker, en als een van die vragen overheen komt dan gaat het 'matchedCount' omhoog. Dan doet die dat bij alle dieren, en zet die ze in een array. En vervolgend order ik die array dan op basis van die 'matchedCount' zodat de dieren die het meest overeen komen / beste match zijn, als eerst in de array komen te staan en dan afloopt naar minste 'matchedCount'. 

```
async function match(antwoorden) {
  let dieren = await db.collection("dieren").find().toArray();

  let matchedDieren = dieren.map((dier) => {
    let matchedCount = 0;
    for (let vraag in antwoorden) {
      if (antwoorden[vraag] === dier[vraag]) {
        matchedCount++;
      }
    }
    dier.matchedCount = matchedCount;
    return dier;
  });

  matchedDieren.sort((a, b) => b.matchedCount - a.matchedCount);
  return matchedDieren;
}
```

### Relevant soorteren 
Omdat ik nu de code had op welke dieren het beste matchen met de gebruiker kon ik dit nu ook toepassen voor het relevant soorteren. Dus als de gebruiker was ingelogd kon ik zijn antwoorden op de vragen uit de database ophalen, en weer meegeven aan de 'match' functie. Waarbij ik dus een array terug kreeg met de meest gematchde dieren naar minst, ofto wel meest relevant naar minst relevant. 

```
    if (req.session.user && selectedSortingMethod === "relevant") {
      const userId = { _id: new ObjectId(req.session.user.id) };
      userFromDb = await db.collection("users").findOne(userId);

      let matchedDier = await match(userFromDb.antwoorden);
      dieren = matchedDier;
    } else if (selectedSortingMethod === "jongOud") {
      dieren.sort((a, b) => a.leeftijd - b.leeftijd);
    } else if (selectedSortingMethod === "oudJong") {
      dieren.sort((a, b) => b.leeftijd - a.leeftijd);
    } else if (selectedSortingMethod === "lichtZwaar") {
      dieren.sort((a, b) => a.gewicht - b.gewicht);
    } else if (selectedSortingMethod === "zwaarLicht") {
      dieren.sort((a, b) => b.gewicht - a.gewicht);
    }
```