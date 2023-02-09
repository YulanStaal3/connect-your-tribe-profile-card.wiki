# Analyseren

Voor het maken van deze opdracht, ben ik eerst mijn gegevens in gaan vullen in de WHOIS API. Ik deed dit door mijn id op te zoeken in de Member lijst, en de ontbrekende gegevens aan te vullen. 

# Ontwerpen

Ik ben gaan kijken naar mijn eerst design. Toen ik de versie van sprint 1 er bij pakte, schrok ik van mijn eigen codes. Het was echt een zooitje... Veel verschillende div's die niks deden, 3 h1's, etc etc. Ik heb er hierom voor gekozen om ipv mijn hele ontwerp opnieuw te maken, mijn codes te verbeteren maar wel ongeveer het zelfde ontwerp aan te houden. 

# Bouwen

Ik heb met npm start gecheckt of mijn wijzigingen in de .ejs bestanden goed zijn doorgevoerd. Hierna heb ik met behulp van de Fetch API de aanroep naar whois.fdnd.nl toegevoegd aan index.js:

![Schermafbeelding 2023-02-09 om 15 31 01](https://user-images.githubusercontent.com/112861488/217841759-5a592c03-f3f5-4dc1-b170-e62089da6a0c.jpeg)

Ik heb de gegevens uit de REST API doorgevoerd in jouw visitekaartje, hieronder zie je een paar voorbeelden van onder andere mijn naam en mijn avatar:

![Foto 09-02-2023 om 15 37](https://user-images.githubusercontent.com/112861488/217843299-2f97c072-6355-4782-b32d-8bbd1ecf370f.jpg)

Eerst lukte het niet goed met de tekst van mijn bio, er stond namelijk telkens 'object, object'. Ik heb hier even mee gepuzzeld en kwam er achter dat het ipv Member.bio, Member.bio.html moest zijn. Na deze aanpassing werkte het goed.

# Integreren

Ik heb mijn project ge commit en gepusht naar GitHub. Hierna heb ik me aan gemeld bij [cyclic.sh](https://www.cyclic.sh/). Ik heb mijn reposity gepubliceerd.

# Testen

Als aller laatste ben ik mijn visitekaartje gaan testen. Ik heb de Url link op verschillende devices geopend en ik ik keek of alles er nog het zelfde uit zag. Dit was gelukkig zo.
