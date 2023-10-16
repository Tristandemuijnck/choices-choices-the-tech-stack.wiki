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
