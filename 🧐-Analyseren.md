# 📅 18-03-2024 | Sprint planning

Vandaag zijn we samen met onze docent Cyd begonnen om de instructies van deze leertaak door te lezen, de sprintplanning te bekijken en een User Story uit te kiezen. Wij hebben gekozen voor de volgende user story:

```
Als stichting of bewoner van Amsterdam West wil ik een initiatief kunnen plaatsen op de website.
```

Ook hebben we gezamenlijk een schets gemaakt hoe we data kunnen posten en welke data we nodig hebben in de form. Dit ziet er zo uit:

<img width="662" alt="image" src="https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/05634a17-1fa6-411c-b32e-1c10e6d17df0">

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

# 📅 03-04-2024 | Pincipes en conventies

### Deze sprint heb ik de volgende principes gevolgd: <br>
1. **Mobile first:** Elke pagina bouw ik eerst voor mobiel, en vergroot ik daarna voor Tablet, Laptop en PC. Ik heb hiervoor deze media queries gebruikt.

```css
@media screen and (min-width: 768px) {}
@media screen and (min-width: 1099px) {}
@media screen and (min-width: 1599px) {}
@media screen and (min-width: 1799px) {}
```

2. **Accessibility (WCAG)**: <br>
Ik heb gelet op accessibility door bijvoorbeeld een prefers-contrast:more media query te gebruiken, zodat falende kleuren goed leesbaar worden voor mensen met slecht zicht.

```css
@media (prefers-contrast: more) {
  :root {
    --primary--green-accent: #2e7c46;
  };
}
```

3. **UI States**: <br>
Ik heb verschillende UI states toegevoegd zodat het duidelijk is of je wel of niet goed bezig bent in het formulier wat je invult, zie voor meer informatie [hier](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/wiki/%F0%9F%A7%90-Analyseren/_edit). Ik heb dit gedaan door input invalid en input valid te stylen.

```css
input:valid {
  border-color: var(--primary--green-accent);
  background: var(--light--green-accent);
}

input:required:focus:invalid {
  border-color: var(--primary-red-accent);
  background: var(--secondary-red-accent);
}
```

![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/c76ec051-a424-4210-b4a1-801108b870cf)
![image](https://github.com/itsValyria/the-web-is-for-everyone-interactive-functionality/assets/76444716/e63a4104-dbae-454b-bb65-afafab4e95b3)
