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

# 📅 04-04-2024 | Sprint Review

Vandaag hadden wij de sprint review online met Sophie van de Hallen. 

Ze had voor mij de volgende feedback punten
* Ziet er goed uit!
* Styling is duidelijk en fris.
* Dat de huisstijl kleur terug komt in de afbeeldingen op de website is heel fijn.
* Misschien kun je naast uitgelichte initiatieven ook de nieuwste initiatieven tonen.
* Form validation, een datum in het verleden kan natuurlijk niet. (dit punt had ik zelf ook!)

Hier kan ik volgende sprint weer mee veerder! Ook wil ik dan eindelijk de FAQ en Over ons gaan bouwen. Jeej!

