Welcome to the datawarehouse-architectuur wiki!

Welkom op de architectuurontwikkelen wiki!

# Inleiding
Dit is een cheatsheet hoe een omgeving kan worden opgezet waarmee gezamenlijk kan worden gewerkt aan dit architectuurmodel. 

# Gitflow
Samenwerken aan hetzelfde architectuurmodel vergt een goede werkafspraken en tooling. Architecten werken in een eigen werkkopie van het collectieve model, de mainline. Als het lokale werk is gedaan, wordt het gemerged met de mainline. Dit basisidee wordt wereldwijd toegepast bij softwareontwikkeling met Git-commando’s. De opzet van de zogenaamde Gitflow kan ingewikkeld worden, onder andere met review en vaststelling vóór opname in de mainline. Maar laten we zo eenvoudig mogelijk beginnen. In deze flow mag iedereen zijn resultaten zelf wegschrijven naar de mainline. Maar, als er een element wordt veranderd en teruggeschreven dat in de tussentijd al is veranderd en teruggeschreven door iemand anders, dan is er een mergeconflict. In dit geval moet de laatste architect kiezen tussen beide versies van het element. Natuurlijk na onderlinge afstemming met de maker van de andere versie.
 
![Gitflow](https://github.com/onderwijsarchitectuur/architectuurontwikkelen/blob/master/gitflow.png)

Kenmerkend voor deze meest simpele git-flow is dat A en B het gehele model laden maar alleen nieuwe of gewijzigde (of verwijderde) elementen terugschrijven. Hierdoor wordt het proces efficiënt. 
Niettemin is het aan te raden om mergeconflicten zoveel mogelijk te voorkomen. Dat kan door regelmatig het lokale model te verversen (niet getekend) en door regelmatig het gedane werk te mergen met de mainline.
 

# Github of Gitlab
Dit zijn open source tools in de cloud die werken volgens de Git-principes. DUO/ICT heeft ook een on premise variant van Gitlab. Daar kan dit ook mee, maar het is eenvoudiger om te starten met Github in de cloud. De werking is verder geheel hetzelfde en de modellen zijn portabel. Dus we kunnen altijd nog veranderen.
Om te kunnen werken met Github heb je een account nodig. Als je die nog niet hebt dan kun je je aanmelden. Geef daarna je gebruikersnaam door zodat ik je als collaborator (samenwerker) kan toevoegen aan deze repository.
Om vanuit een architectuurtool te kunnen mergen met de mainline is het verder nodig om in Github een Personal Access Token (PAT) te maken. Dat kun je in Github genereren via (Account)Settings/Developer settings. Resultaat is hieronder weer nodig. 

# AMEFF
Alle Archimate 3 gecertificeerde tools moeten zogenaamde AMEFF bestanden kunnen lezen en schrijven. Dit garandeert portabiliteit. Een AMEFF bestand is platte tekst in de vorm van een XML-bestand. 
Een AMEFF bestand kan op Github worden geplaatst en daarmee de stabiele versie zijn van architectuurontwikkeling en -beheer. Zo biedt bijvoorbeeld Gemma het aan aan partijen in gmeenteland. Voorbeelden van bruikbare tools:
* Sparx Enterprise Architect
* Archi (Open Source)
* Bizz design

Werken met AMEFF heeft een aantal nadelen:
* Het is kennisintensief
   
  Het maken van een lokale kloon en terugschrijven van een gewijzigd resultaat vergt een serie commandline commando’s van GIT.

* Het duurt lang.

  Een AMEFF bestand, zeker van het “kernmodel", bevat veel elementen. Het inlezen, het opsporen van merge-conflicten, en weer terugschrijven duurt relatief lang.

Wat wel een voordeel is is dat ArchiXL de inhoud van een AMEFF kan publiceren op een Semantische wiki (in de cloud of on-premise). Dat is een betaalde dienst die wordt afgenomen door vrijwel alle referentiearchitecturen van de overheid (NORA, ROSA, HORA…). Als ook een kennismodel is toegevoegd kan dat een elegante ontsluiting opleveren. Bijvoorbeeld: [HORA bedrijfsobjectenmodel](https://hora.surf.nl/index.php/Informatiemodel)


# Archi

De genoemde nadelen bij het vorige punt zijn opgelost in de tool Archi. Archi is een populaire open source tool die hier te vinden: [Archi download-pagina](https://www.archimatetool.com/download/). Als het bevalt wordt trouwens een donatie gewaardeerd. 

Archi wordt “git-friendly’ gemaakt met een extra plugin genaamd coArchi. Dit is ook open source en de code en wiki van coArchi vind je hier: [coArchi github](https://github.com/archimatetool/archi-modelrepository-plugin). Op de wiki vind je setup- en configuratie aanwijzingen. 

In het kort. 
1.	Download the coArchi plug-in zip file from the [coArchi plugins page](https://www.archimatetool.com/plugins/) 
2.	In Archi, select "Manage Plug-ins..." from the main Help menu. From the Plug-ins Manager window, select "Install New..." and select the plug-in file and then, when prompted, allow Archi to restart
3.	The "Collaboration" menu should now be visible
4.	Configure coArchi through Archi’s menu Edit/Preferences/Collaboration. At least:
     * Naam en email
     * Lokale workspace (default)
     * Primary password
 

### Klonen in coArchi
Je kunt nu in het Collaboration-menu in Archi de repo klonen (de optie met het groene plusje). Er volgt ene popup:

![coarchi-control](https://github.com/onderwijsarchitectuur/architectuurontwikkelen/blob/master/coarchi-control.png)
 
Hier vul je in:
1. URL: Dit is het internetadres van de repo. Dat vind je achter de groene "code" button in Github. Kies de https-versie.
2. Username: Dit mag een random naam zijn, maar niet afwezig
3. Password: Hier vul je je Personal Access Token (PAT) van Github in.

### Wijzigen in Archi
Nadat de repo is geladen in Archi kun je wijzigingen doorvoeren zoals gebruikelijk in Archi. Sla het model op in de lokale workspace (control-s)

Let op dat er door iemand anders wijzigingen aangebracht kunnen zijn aan hetzelfde model. Mochten daar aanwijzingen voor zijn of duurt het langer dan een dag, voorkom dan verrassingen met:
* Refresh model

### Terugschrijven naar Github
Daarna kun je de gewijzigde model terugschrijven in het Collaboration menu:

* Commit changes
* Publish changes

Mocht er een mergeconfict zijn (zie paragraaf Gitflow), dan toont Archi beide varianten en kan de architect kiezen om de eerdere versie te overrulen met zijn eigen versie of om zijn eigen versie te af te blazen.
 

