# Checklist
Voor de bouwfase heb ik een checklist gemaakt om overzicht te krijgen in de volgorde waarin onderdelen gemaakt gaan worden.

- [x] Project Setup
  - [x] CMS Directus setup
  - [x] Docker
  - [x] Data models
  - [x] Astro setup
- [x] Global Css, Reset classes etc...
- [x] Layout page
- [ ] Api connectie opzetten
- [ ] Login page
- [ ] Werkvormen lijst
- [ ] Werkvormen detailpage
- [ ] Werkvorm uploaden
- [ ] Zoeken werkvormen
- [ ] Sorteren werkvormen

# Setup
De bouwfase begint met het opzetten van de benodigde codebase en tools.

## CMS Directus setup
Ik ben begonnen met het opzetten van de CMS Directus. Ik volg hierbij de [Quickstart Guide](https://docs.directus.io/getting-started/quickstart.html) die te vinden is op de website van Directus. Ik heb hierbij gekozen voor de "Self-Hosted Installation optie", omdat de cloud hosting van Directus zelf een betaalde optie is. 

## Docker
Bij deze hosting heb ik ook Docker nodig. Docker zorgt ervoor dat er lokaal een container wordt aangemaakt. Een container is een proces dat wordt wijsgemaakt dat het in een virtuele omgeving zit. Deze container bevat een virtueel bestandssysteem met enkel de bestanden die benodigd zijn voor het proces. Hier kunnen onder andere code, dependencies en configs in staan. Een groot voordeel van Docker is het kunnen gebruiken van dezelfde Docker container op verschillende computers. Dit maakt het makkelijk om applicaties te verplaatsen naar verschillende omgevingen, bijvoorbeeld van een ontwikkelomgeving naar de productieomgeving.

<img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/123fd2ab-63c4-46ef-8e01-9be96923ee25" width=500>

## Directuse data model
Nu de docker container is opgezet en de Directus CMS lokaal beschikbaar is kan ik aan de slag met het opzetten van de juiste data models. Ik gebruik hierbij het data model dat ik heb geschetst tijdens de [ontwerpfase](https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/wiki/%E2%9C%8F%EF%B8%8F-Ontwerpen#data-model).

Het aanmaken van een nieuwe model is erg makkelijk en ook de velden toevoegen is goed te doen. Daarnaast zijn er verschillende opties beschikbaar per veld, zoals zorgen dat het veld uniek, required, readonly of hidden is. Ook kun je placeholders toevoegen om hints achter te laten voor de gebruiker die content toe moet voegen.

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/448f64aa-a611-4f01-9242-5b6159e69a1b" width=700> |
|:-:|
| Nieuw model aanmaken |

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/95aec38b-ca49-481e-adb0-e43fb95a49ef" width=500> | <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/bfc05fc1-bb94-45ed-9307-8af1b70164f3" width=500> |
|:-:|:-:|
| Field specific opties | Placeholder customisation |

Naast de gewone fields kan je ook gemakkelijk kiezen voor verschillende relational types; Many to Many, One to Many, Many to One en One to One met [een trucje](https://docs.directus.io/app/data-model/relationships.html#one-to-one-o2o).

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/e1557520-01f7-4829-b91c-ddc77b8ad15a" width=500> | <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/d59fa930-e73b-4a3a-8431-94450cc013a5" width=500> |
|:-:|:-:|
| Field relational opties | Relation reference field kiezen |

## Astro setup
Het opzetten van Astro is soepel verlopen. Ik heb hierbij de [documentatie van Astro](https://docs.astro.build/en/getting-started/#start-your-first-project) gevolgd. 

```javascript
npm create astro@latest
```

Vervolgens heb ik gekeken naar de basics van Astro, zoals de projectstructuur, components, pages en layouts. Met al deze opgedane kennis ben ik vervolgens aan de slag gegaan in de code editor.

# Globals
In de codebase begin ik met het instellen van globale variabelen en CSS. Ook stel ik reset classes en fonts in. 

```css
/* -------------------------------------------------------------------------- */
/*                               Root variables                               */
/* -------------------------------------------------------------------------- */
:root {
	--color-hva-blue: #351eb6;
	--color-hva-navy: #1e1649;
	--color-hva-pink: #f25379;
	--color-hva-green: #02857d;
	--color-white: #ffffff;
}
```

```css
/* -------------------------------------------------------------------------- */
/*                                Reset classes                               */
/* -------------------------------------------------------------------------- */
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}

ul {
	list-style-type: none;
}

a {
	text-decoration: none;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
textarea:focus-visible {
	outline: none;
}
```

```css
/* -------------------------------------------------------------------------- */
/*                                Font imports                                */
/* -------------------------------------------------------------------------- */
@font-face {
	font-family: 'Open Sans';
	src: url('../../src/fonts/OpenSans-VariableFont_wdth\,wght.ttf');
}

@font-face {
	font-family: 'Open Sans Italic';
	src: url('../../src/fonts/OpenSans-Italic-VariableFont_wdth\,wght.ttf');
}
```

```css
/* -------------------------------------------------------------------------- */
/*                                 General CSS                                */
/* -------------------------------------------------------------------------- */
html {
	scroll-behavior: smooth;
	height: 100%;
}

body {
	background-color: var(--color-hva-blue);
	font-family: 'Open Sans', sans-serif;
	color: var(--color-white);
	height: 100%;
}

a {
	color: var(--color-white);
}
```

# Layout page
De layout page bevat alle components die op elke page voorkomen, zoals de header en footer.

```html
---
import '../styles/global.css'
import Header from '../components/Header.svelte'
import Footer from '../components/Footer.svelte'
---
<html lang="nl">
	<head>
		<meta charset="utf-8" />
		<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
		<meta name="viewport" content="width=device-width" />
		<meta name="generator" content={Astro.generator} />
		<title>Astro</title>
	</head>
	<body>
        <Header />
		<slot />
        <Footer />
	</body>
</html>
```

De page content van alle child components die gebruik maken van de layout komt in het `<slot/>` element te staan.

# API connectie opzetten
Nu de basis voor de website staat, kan ik aan de slag met het opzetten van de connectie met Directus CMS. Hier maak ik gebruik van de fetch api om data op te halen bij de CMS. 

```javascript
// index.astro
const werkvormReq = await fetch('http://localhost:8055/items/Werkvorm')
const data = await werkvormReq.json()
```

Vervolgens geef ik de data uit de fetch door aan het svelte component waar ik gebruik ga maken van de opgehaalde data.

```html
// index.astro
<WerkvormList werkvormData={data}/>
```

Nu kan ik in het svelte component gebruik maken van het data object met alle werkvormen. Hier kan ik vervolgens een each loop gebruiken om elke werkvorm apart weer te geven.

```html
// WerkvormList.svelte
<script>
    export let werkvormData
</script>

<ul>
    {#each werkvormData.data as werkvorm}
    <li>
        <h3>{werkvorm.id}</h3>
        <h3>{werkvorm.Titel}</h3>
    </li>
    {/each}
</ul>
```



