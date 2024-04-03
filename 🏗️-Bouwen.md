# 📅 19-03-2024 | Bouwen partials

Ik ben vandaag begonnen met het mobile first bouwen van de partials. Hiervoor heb ik gebruik gemaakt van een codepen voor het hamburger menu. Ik ben helaas de link kwijt dus kan hem (nog) niet linken. >.<

Het eindresultaat: <br>
<img height="662" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/fe053e57-3459-4130-bc8b-81fcd1f53344">
<img height="662" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/6f66e8d7-564d-4c83-b1ef-b0f7727c8f84">

Op PC is het natuurlijk geen hamburger menu maar gewoon uitgevouwd!

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/aeb8625b-3782-4181-9dc2-277cce72bcbb)

# 📅 20-03-2024 | Bouwen landing page

Ik ben vandaag begonnen met het mobile first bouwen van de landing page. Ik heb daarin de feedback mee genomen van de vorige keer, namelijk om meer content op de main page te hebben.

Dit is het eindresultaat: <br>
![Recording2024-03-21at10 53 131-ezgif com-resize](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/6b616806-3eef-41c8-be8a-45571208b18e)

# 📅 21-03-2024 | Bouwen initiatief aanmelden page

Ook heb ik de initiatief aanmelden page gemaakt, dit bestaat uit een form. Deze form heeft alle gegevens die nodig zijn voor de API.

Dit is het eindresultaat: <br>
![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/1397135b-61fb-4f3d-b559-3802671f753f)


# 📅 21-03-2024 | Lokaal posten initiatief page

Ook heb ik gezorgd dat je een initiatief kan aanmelden. Omdat ik nog geen endpoint heb voor de API, werkt dit tot nu toe alleen nog lokaal. Ik heb hiervoor de code in de server.js aangepast. Ik heb namelijk ervoor gezorgd dat alle data uit de form als object toegevoegd wordt aan de array die ik uit de API ophaal, namelijk ```all_advertisements_data```.

```js
// POST route om data van het formulier te handlen
app.post('/service-aanmelden', function (request, response) {
  const formData = request.body;

  // Maak een nieuw object met formData
  const newAdvertisement = {
    name: formData.name,
    surname: formData.surname,
    email: formData.email,
    contact: formData.contact,
    title: formData.title,
    short_description: formData.short_description,
    long_description: formData.long_description,
    location: formData.location,
    neighbourhood: formData.neighbourhood,
    start_date: formData.start_date,
    end_date: formData.end_date,
    start_time: formData.start_time,
    end_time: formData.end_time,
    image: formData.image
  };

  // Push het nieuwe object naar het all_advertisements_data array
  all_advertisements_data.push(newAdvertisement);

  // Redirect naar de gelukt pagina
  response.redirect('/service-aanmelden-gelukt');
});
```

# 📅 21-03-2024 | Bouwen overzicht page

Ook heb ik de overzicht pagina vandaag gebouwd. For some reason krijg ik de ```zelf iets plaatsen``` button echt helemaal niet aan de rechter kant, wat ik ook probeer. Hier wil ik dus later naar kijken. Verder is de pagina volledig responsive.

Dit is het eindresultaat: <br>
![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/3b292d13-5515-4abe-a032-cf2781043cf3)

# 📅 22-03-2024 | Toevoegen initiatief detail pagina

Om de detail pagina ook werkend te maken voor zelf gepostte initiatieven, moest ik ervoor zorgen dat deze een ID mee kreeg wat automatisch oploopt, hiervoor heb ik de volgende code geschreven:

```js
// Counter voor het ID van de services
let idCounter = all_advertisements_data.length;

// Maak een GET route voor een detail pagina
app.get('/service/:id', function (request, response) {
  response.render('service', { services: all_advertisements_data });
});

// Maak een nieuw object met formData
const newAdvertisement = {
  id: ++idCounter, // Verhoog de ID count
  name: formData.name,
  surname: formData.surname,
  email: formData.email,
  contact: formData.contact,
  title: formData.title,
  short_description: formData.short_description,
  long_description: formData.long_description,
  location: formData.location,
  neighbourhood: formData.neighbourhood,
  start_date: formData.start_date,
  end_date: formData.end_date,
  start_time: formData.start_time,
  end_time: formData.end_time,
};
```

Nu werkt de detail pagina zowel met de data uit de API, als de data die lokaal via de website toe gevoegd wordt.

# 📅 24-03-2024 | Leesbare URL door middel van slug

Omdat elk initiatief nu in de link een ID weergeeft, is het lastig om alleen aan de url te zien om welk initiatief het gaat. Daarom heb ik gekeken naar ```slugify``` 

Dit heb ik gedaan door de volgende code toe te voegen aan de ```server.js```: <br>
```js
// Zorg ervoor dat de URL leesbaar is door de titel te weergeven in plaats van het ID
all_advertisements_data.forEach(service => {
  service.slug = slugify(service.title, { lower: true });
});
```

En dan zie je dus dit in je url: <br>
<img width="635" alt="Screenshot 2024-03-25 at 11 26 51" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/1eedb2f0-8096-4213-870c-5b988a14d9cc">

# 📅 25-03-2024 | Slugify the URL voor zelf geposte initiatieven

Helaas ben ik er achter gekomen dat de slug functie niet werkt voor zelf geposte initiatieven middels het contact form. Dit kwam omdat de slug maar één keer gegenereerd werd met de huidige code, bij het opstarten van de server. Ik heb dit opgelost door de volgende code toe te voegen aan de POST method:

```js
// Genereer een slug voor de nieuwe advertentie
newAdvertisement.slug = slugify(formData.title, { lower: true });
```

# 📅 27-03-2024 | Form validation

Om te zorgen dat het formulier duidelijke feedback geeft, heb ik gekeen naar form validation.

Bij een geldig veld, word de achtergrond en de rand groen.
<img width="972" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/37444f9e-66a8-4e61-aee1-e9392c87cf99">

Als je een veld in focus hebt, maar hij is nog niet valid, dan is hij rood.
<img width="972" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/925ff7ce-c5f8-4ad0-8a2e-ad9e38005fa5">

# 📅 03-04-2024 | Bouwen Detail Pagina

Vandaag heb ik de pagina de detail pagina van elke service/initiatief gebouwd, het is iets anders geworden dan in de schets maar de essentie is hetzelfde!

### Dit is het eindresultaat: <br>
![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/fe242dde-3f9f-441b-a1f0-277c1ed6c980)