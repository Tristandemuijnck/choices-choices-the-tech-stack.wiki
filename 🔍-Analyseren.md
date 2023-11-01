# Gekozen epic
Tijdens deze sprint ga ik aan de slag met de volgende epic: 
- Werkvormen toevoegen

![image](https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/a03eeb3f-ca2b-4c76-8419-2e57ec96596a)

# Tech-stack
Mijn tech-stack bestaat uit het volgende:
- [Astro](https://docs.astro.build/en/getting-started/) (**Svelte Framework**)
- [Directus](https://docs.directus.io/getting-started/introduction.html) (**CMS**)
- Docker (**Lokaal Server Omgeving**)

## Platform
Het verwachte platform van de eindgebruikers bestaat uit het volgende:
- De website wordt bezocht op een laptop of pc. (**Groot scherm**)
- Goede WiFi is beschikbaar vanuit de HvA. (**Hoge snelheid**)
- De website wordt gebruikt door docenten tijdens colleges. (**Website moet snel zijn**)

## Project Type
Dit project valt onder het type **"Small projects"**. Dit betekent dat er geen gebruik wordt gemaakt van ingewikkelde technologieën of meerdere programmeertalen. Wel wordt er gebruik gemaakt van een **CMS** voor het uploaden van content naar de website.

## Scalability
Door het gebruiken van Astro en Directus is de scalability hoog. Op dit moment is het gebruik ervan zelfs mogelijk overkill.

Astro maakt het mogelijk om met verschillende frontend frameworks te werken. Zo kun je onder andere gebruik maken van Svelte, React of Vue binnen hetzelfde project. Dit zorgt ervoor dat toekomstige developers van dit project verder kunnen werken aan het project met hun frontend framework naar keuze.

Ook wordt er binnen Astro gebruik gemaakt van "[Islands](https://docs.astro.build/en/concepts/islands/)". Astro maakt standaard elke website zonder client-side JavaScript. Het toevoegen van een UI element waar client side JavaScript voor nodig is zou er normaal voor zorgen dat de page een single-page application wordt. Dit zorgt ervoor dat het grootste deel van de page puur html en css blijft en enkel de "Islands" JavaScript gebruiken. Op deze manier behoudt je de snelheid van de website.

## Team expertise
Naast scalability wordt er ook rekening gehouden met de expertise van teamgenoten. Astro lijkt erg veel op SvelteKit wat het leren van Astro makkelijker maakt en aangezien mijn teamgenoten ervaring hebben met SvelteKit is dit geen al te grote stap. 

Ook zijn er meer dan [14.000 GitHub repositories](https://github.com/search?q=astro+language%3AAstro&type=repositories&l=Astro) waar Astro wordt gebruikt, wat aantoont dat er genoeg developers bezig zijn met Astro en er dus genoeg voorbeelden beschikbaar zijn.

Wat betreft Directus is er [duidelijke documentatie](https://docs.directus.io/getting-started/quickstart.html) aanwezig voor developers. Op het eerste gezicht lijkt Directus niet veel te verschillen met de al gebruikte CMS Hygraph. Ook dit zal dus niet een al te grote stap zijn voor mijn teamgenoten.

## User Experience
De website zal gebruikt worden door docenten van de studie CMD aan de HvA. Hierbij wordt gebruik gemaakt van laptops/pc die verbonden zijn met een tv/smartboard. Tijdens het gebruiken van de website is er snel internet beschikbaar in de vorm van wifi van de HvA. Daarnaast zal de website weinig tot geen 3d animaties bevatten; Zal de frontend weinig tot geen JS rekenkracht vereisen; En is een constante verbinding vereist voor het ophalen van materiaal bij een werkvorm. 

## Developer Experience

### Functies
De developer experience van de tech stack mist een belangrijke functie. Namelijk het inloggen met behulp van magic links. Waar ik dit in SvelteKit kan doen met de +hooks.server.js file en bijbehorende form actions, is dit mij in Astro niet gelukt. Dit zal verder onderzoek vereisen om mogelijk voor elkaar te krijgen.

### Betrouwbaarheid
Met 1495 releases kan ik zeggen dat er met regelmaat bugfixes worden toegepast en gereleased. Ook zijn er 622 contributors aanwezig op de [officiele github repository van Astro](https://github.com/withastro/astro). 

### Gemak
Astro heeft een uitgebreide documentatie klaar staan voor developers. Hierin zijn de basics te vinden, maar ook meer geavanceerde functies. Wat betreft community is het nog niet groot genoeg om alles te kunnen vinden. Zo heb ik geen werkend voorbeeld kunnen vinden voor het maken van de magic link login.

### Helderheid
Astro is erg helder als het aankomt op bug fixes. Bij elke foutmelding staat er een knopje om de regels waar de bug zich bevindt te openen in de code editor. Dit maakt het erg makkelijk om direct naar de bug te kunnen kijken. Ook is de interface van Astro overzichtelijk en begrijpelijk. Dit komt mede omdat er gebruik kan worden gemaakt van een taal naar keuze bij het maken van custom components. Deze kunnen dus is Svelte, React, Vue etc.

## Content Management Experience
Het content management gedeelte van deze tech stack is WYSIWYG. De interface is erg duidelijk, ook voor gebruikers die niet tech-savvy zijn. Verder lijkt Directus erg op Hygraph. (In mijn geval heeft de eindgebruiker al ervaring met Hygraph). 