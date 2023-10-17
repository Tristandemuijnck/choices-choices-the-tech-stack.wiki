# Setup
De bouwfase begint met het opzetten van de benodigde codebase en tools.

## Directus
Ik ben begonnen met het opzetten van de CMS Directus. Ik volg hierbij de [Quickstart Guide](https://docs.directus.io/getting-started/quickstart.html) die te vinden is op de website van Directus. Ik heb hierbij gekozen voor de "Self-Hosted Installation optie", omdat de cloud hosting van Directus zelf een betaalde optie is. 

### Docker
Bij deze hosting heb ik ook Docker nodig. Docker zorgt ervoor dat er lokaal een container wordt aangemaakt. Een container is een proces dat wordt wijsgemaakt dat het in een virtuele omgeving zit. Deze container bevat een virtueel bestandssysteem met enkel de bestanden die benodigd zijn voor het proces. Hier kunnen onder andere code, dependencies en configs in staan. Een groot voordeel van Docker is het kunnen gebruiken van dezelfde Docker container op verschillende computers. Dit maakt het makkelijk om applicaties te verplaatsen naar verschillende omgevingen, bijvoorbeeld van een ontwikkelomgeving naar de productieomgeving.

<img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/123fd2ab-63c4-46ef-8e01-9be96923ee25" width=500>

### Directuse data model
Nu de docker container is opgezet en de Directus CMS lokaal beschikbaar is kan ik aan de slag met het opzetten van de juiste data models. Ik gebruik hierbij het data model dat ik heb geschetst tijdens de [ontwerpfase](https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/wiki/%E2%9C%8F%EF%B8%8F-Ontwerpen#data-model).

Het aanmaken van een nieuwe model is erg makkelijk en ook de velden toevoegen is goed te doen. Daarnaast zijn er verschillende opties beschikbaar per veld, zoals zorgen dat het veld uniek, required, readonly of hidden is. Ook kun je placeholders toevoegen om hints achter te laten voor de gebruiker die content toe moet voegen.

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/448f64aa-a611-4f01-9242-5b6159e69a1b" width=700> |
|:-:|
| Nieuw model aanmaken |

| <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/95aec38b-ca49-481e-adb0-e43fb95a49ef" width=500> | <img src="https://github.com/Tristandemuijnck/choices-choices-the-tech-stack/assets/43402897/bfc05fc1-bb94-45ed-9307-8af1b70164f3" width=500> |
|:-:|:-:|
| Field specific opties | Placeholder customisation |



