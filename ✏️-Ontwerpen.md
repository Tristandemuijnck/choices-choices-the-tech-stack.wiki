# Ontwerp met nieuwe tech-stack
Ik heb besloten om de designs niet aan te passen, omdat daar geen reden voor is. De gekozen tech-stack heeft geen invloed op deze ontwerpen.

## Figma designs

[Figma design bestand](https://www.figma.com/file/xnpcOdMbPP6L1RTVPIAsKC/Platform-Grote-Thema's-prototype?type=design&node-id=15%3A2&mode=design&t=dGm2Cp1KvP3f6wWU-1)

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/bfb1ca10-3804-4303-bb41-3d5c5a3e2fb2" height="500"> | <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/b4eaa5c8-67ff-4f06-a7c1-401173db4d2c" height="500"> |
| :-: | :-: |
| Home page - Werkvormen overzicht | Werkvorm - Detailpagina |

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/225f4e74-cdea-4f37-a82d-bc50e767f6c6" height="500"> |
| :-: |
| Werkvorm - Uploadformulier |

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/c328958b-8344-4061-bf91-444fa17b7de6" height="500"> |
| :-: |
| Login formulier |


## Data model
De volgende afbeelding is een schets van de te maken data models. 

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/3312dc42-93c4-4125-a922-d859d6851309" height="500"> |
| :-: |
| Data model cmd |

## Login process
De volgende afbeelding bevat het verschil in login process tussen Sveltekit en Astro/Svelte.

<img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/6901900a-7c24-435c-9498-b1b6326d6dc9" width=500>

Het belangrijkste verschil is dat Astro geen sessions heeft zoals SvelteKit deze heeft. In het geval van Astro wordt daarom gebruik gemaakt van cookies. In plaats van een hook die constant checked of een session active is, maak ik gebruik van de `onRequest()` functie binnen Astro. Iedere keer dat er een page wordt geladen wordt er gechecked of de cookies set zijn.






