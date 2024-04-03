# 📅 18-03-2024 | Sprint planning

Vandaag zijn we samen met onze docent Cyd begonnen om de instructies van deze leertaak door te lezen, de sprintplanning te bekijken en een User Story uit te kiezen. Wij hebben gekozen voor de volgende user story:

```
Als stichting of bewoner van Amsterdam West wil ik een initiatief kunnen plaatsen op de website.
```

Ook hebben we gezamenlijk een schets gemaakt hoe we data kunnen posten en welke data we nodig hebben in de form. Dit ziet er zo uit:

<img width="662" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/05634a17-1fa6-411c-b32e-1c10e6d17df0">

# 📅 18-03-2024 | Wireflow Succes State

Vandaag heb ik een wireflow gemaakt (succes state) voor mijn form die ik deze opdracht ga bouwen. Ik leg hierin stap voor stap uit hoe het moet gaan werken.

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/55ba0811-2670-4a4d-8339-cb731c82f2a4)

# 📅 18-03-2024 | UML Diagram

Ook heb ik vandaag een UML diagram gemaakt voor alle pagina's. Ik weet nog niet of ik ze allemaal ga kunnen bouwen deze opdracht, maar dit is in ieder geval hoe het hele project eruit hoort te zien. Ook heb ik wat psuedo code geschreven die ik ga gebruiken in de server/ejs bestanden.

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/f55c366d-1bbe-4eeb-86d8-2bfb048776b6)

# 📅 18-03-2024 | Breakdown schets

Ook heb ik nog een breakdown schets gemaakt voor de contact form, het is natuurlijk een redelijk simpel iets om te bouwen maar toch fijn om even te doen.

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/7a631f12-ba75-4055-a923-472f0b70211d)

# 📅 19-03-2024 | Bouwen partials

Ik ben vandaag begonnen met het mobile first bouwen van de partials. Hiervoor heb ik gebruik gemaakt van een codepen voor het hamburger menu. Ik ben helaas de link kwijt dus kan hem (nog) niet linken. >.<

Het eindresultaat: <br>
<img height="662" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/fe053e57-3459-4130-bc8b-81fcd1f53344">
<img height="662" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/6f66e8d7-564d-4c83-b1ef-b0f7727c8f84">

Op PC is het natuurlijk geen hamburger menu maar gewoon uitgevouwd!

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/aeb8625b-3782-4181-9dc2-277cce72bcbb)

# 📅 20-03-2024 | Wireflow Error State

Vandaag heb ik een wireflow gemaakt voor een error state. Dit zorgt ervoor dat er duidelijk aangegeven wordt wat er niet goed is gegaan, zodat je je fouten kan corrigeren en alsnog een succes state kan bereiken.

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/fbec54cc-4bae-44fe-84e6-7949f1c3c1c0)

# 📅 20-03-2024 | Schetsen landing page

Omdat ik de vorige keer in de knoop kwam met het bouwen van de landing page, heb ik dit keer een uitgebreide schets ervoor gemaakt, zodat ik meer een plan heb wat ik wil doen. Links is mobile en rechts is PC.

<img width="420" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/2164ce7d-b463-4724-b4c6-5b98070c4050">
<img width="420" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/ef2b98c8-1945-4440-a0f5-85fffe76e028"> 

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

# 📅 22-03-2024 | Code & Design review met Joost

Vandaag hebben Yu-Jing, Jesse, Lisa en ik een code en design review gehad met Joost. Hier heb ik de volgende feedback punten uit gehad:

* Service aanmelden in url -> initiatief aanmelden van maken
* Misschien een pop-up op de overzicht pagina als succes page ipv een aparte pagina?
* Je hebt een goede active/focus state bij je form!
* Je form states als volgende stap!
* Let op je HTML structuur, form <fieldset> ipv sections,  <p> is ook oke, & <legend> voor heading van fieldset.

Naar aanleiding van deze feedback heb ik de form aangepast! Jeej! Hier een kort voorbeeld:

```html
    <!-- Contact Gegevens -->
   <fieldset class="flex">
      <legend>Contact gegevens</legend>
      <p class="flex column">
        <label for="name">Voornaam<span>*</span></label>
        <input type="text" id="name" name="name" required>
      </p>
      <p class="flex column">
        <label for="surname">Achternaam<span>*</span></label>
        <input type="text" id="surname" name="surname" required>
      </p>
      <p>
        <label for="email">E-mail<span>*</span></label>
        <input type="text" id="email" name="email" required>
      </p>
    </fieldset>
```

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

# 📅 25-03-2024 | Analyse CanIUse.com

Vandaag moeten we naar aanleiding van het college onze HTML elementen en attributes invoeren in CanIUse.com en 5 hiervan uit kiezen om te presenteren aanstaande woensdag.

### 1. <fieldset> <br>
Voor mijn form gebruik ik de ```<fieldset>``` element. Zoals hier onder te zien is deze door alle browsers ondersteund, jeej!

<img width="1182" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/801dd648-df35-4071-a16f-6d12f9bcfa6f">

### 2. <legend> <br>
Voor mijn form gebruik ik ook de ```<legend>``` element. Zoals hier onder te zien is deze door alle browsers ondersteund, jeej!

<img width="1182" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/7ddd44e1-01fd-488f-8ba5-512885e76a5d">

### 3. <input type="radio"> <br>
Voor mijn form gebruik ik ook de ```type="radio"``` attribute. Zoals hier onder te zien is deze door alle browsers ondersteund, jeej!

<img width="1182" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/85454733-ffa1-4e9b-a771-050e36cabdfa">

### 4.<input type="email"> <br>
Voor mijn form gebruik ik ook de ```type="email"``` attribute. Zoals hier onder te zien is deze door alle browsers ondersteund, jeej!

<img width="1182" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/ddcec898-15fe-41f9-b5e7-2657f4c602bd">


### 5. <input type="file"> <br>
Voor mijn form gebruik ik ook de ```type="file"``` attribute. Zoals hier onder te zien is deze door alle browsers ondersteund, jeej!

<img width="1182" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/24ae7473-ffca-4d4c-98f9-56e76c0388b1">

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

# 📅 02-04-2024 | Schets Detail Pagina

Ik heb vandaag een schets gemaakt voor de detail pagina van elke service/initiatief!

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/e83fea22-2a64-4373-acba-fe9383bc918a)

# 📅 03-04-2024 | Bouwen Detail Pagina

Vandaag heb ik de pagina de detail pagina van elke service/initiatief gebouwd, het is iets anders geworden dan in de schets maar de essentie is hetzelfde!

### Dit is het eindresultaat: <br>
![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/fe242dde-3f9f-441b-a1f0-277c1ed6c980)

# 📅 03-04-2024 | Live zetten site op Render.com

Ik heb mijn site [live](https://the-web-is-for-everyone-interactive-vwv4.onrender.com/) gezet op render.com, zodat iedereen deze kan bekijken. 

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/1fde8d81-ed3d-4224-bb6d-bfd06276bc9d)


# 📅 03-04-2024 | Testen site op telefoon en Firefox

### Firefox <br>
Op Firefox werkt de site eigenlijk super, enkel is de submit button van de form ineens een ''submit query'' button geworden haha. Het is in dit geval een input type submit, maar het zal uiteindelijk een button worden met een POST method en dan is dit probleem verholpen.

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/1054cbad-ac73-4ea5-b1bd-f9c9af331478)

### Telefoon (safari) <br>
Jaaah, op de telefoon gebeurd er wel iets heel interessants.... Waarom de aligment zo raar doet weet ik niet, de input styling is duidelijk niet goed genoeg voor safari.

<img width="380" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/9e232af8-9431-4f2f-b1a9-30cb5725f828">
<img width="380" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/3d6296ef-4d7a-423c-9475-cd9fca9eec2c">

# 📅 03-04-2024 | Lighthouse test

### Lighthouse zonder prefers-contrast:more <br>
Uit deze Lighthouse test bleek dat de groene kleur faalt, dit wist ik al. Dit heb ik opgelost met een prefers-contrast:more media query die de groene kleur donkerder maakt.

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/046d491c-f8be-4d3a-91e8-bbd7ff70c604)

