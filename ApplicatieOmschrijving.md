##Productverantwoording ‘applicatieprotocol’
Fictieve applicatie i.o.v. Avans Hogeschool (Academie voor Deeltijd)

###Omschrijving leeruitkomst
“Je maakt een ontwerp voor de realisatie van software op basis van gegeven specificaties waarbij standaard modelleertechnieken zijn gebruikt in een eenvoudige context. In het opgestelde ontwerp pas je basis objectoriëntatie technieken toe zodat de modellen voldoen aan de theorie van objectoriëntatie. In het ontwerp zijn specificaties voor een (lokale) infrastructuur opgenomen. Op basis hiervan is een ontwerp gemaakt waarin de software en hardware mapping van de te realiseren software en infrastructuur zijn vastgelegd.”

###Omschrijving applicatie
Het applicatieprotocol dat het Red Team heeft gemaakt, is een back-up software waarmee je bestanden kan opslaan in de server. Hiermee zorg je ervoor dat je bestanden zijn opgeslagen en toegankelijk is vanaf elke apparaat (in dit geval docker of/en virtual machine). Het kan bestanden uploaden, verwijderen, lezen en meer. En samenwerken is ook een punt, want beheer was ook een belang, zodat de andere gebruikers up to date kunnen blijven met bestanden. Dit wordt ook wel synchroniseren genoemd.
Om de werking te kunnen garanderen na het wijzigen van de code zijn testen aanwezig in het project. Deze testen omsluiten de basis-functionaliteiten die de applicatie nodig heeft om aan de eisen te voldoen. Deze eisen zijn bovenstaand beschreven en kunnen ook uit de opdrachtomschrijving worden gehaald. De basisfunctionaliteit bestaat o.a. uit het bestanden kunnen uploaden, maar ook de stappen eerder in het proces om dit correct te kunnen berekenen.

###Beheer van de applicatie
Voor optimale samenwerking in teamverband is gebruik gemaakt van Github. Github is een systeem waar versiebeheer het uitgangspunt van de applicatie is. Binnen teamverband kunnen wijzigingen worden aangebracht aan de applicatie om vervolgens tot een eindproduct door te ontwikkelen. Verder biedt Github een vorm van ‘kanban’ aan, waar eenvoudig in kan worden bijgehouden welke taken nog uitgevoerd dienen te worden, in ontwikkeling zijn, in de testfase zijn of afgerond. Ook is er een functionaliteit om te documenteren aanwezig binnen Github, de zogenoemde ‘Wiki’. Het doel van de ‘Wiki’ is om de documentatie gebundeld bij het project te houden, maar af te scheiden van de daadwerkelijke realisatie (programmatuur).

###Ontwikkelomgeving van de applicatie
Als ontwikkelomgeving is gekozen voor Jetbrains IntelliJ IDEA. Deze IDEA leent zich bij uitstek om te worden gebruikt in combinatie met Java, de programmeertaal. IntelliJ heeft veel functionaliteiten in zich om samen te werken met GIT (i.c.m. Github) om versiebeheer te kunnen gebruiken tijdens het ontwikkelen. De developer wordt enorm ontzorgt als het gaat om het testen en ontwikkelen van de code. De ontwikkelomgeving is geheel ingericht in IntelliJ, met alle functionaliteiten zoals hierboven beschreven in zich.

###Opzetten productieomgeving voor uitvoeren van de applicatie
Er zijn een aantal minimale vereisten aan het opzetten van deze productieomgeving om de applicatie werkend te krijgen. Allereerst is het noodzakelijk dat er gebruik wordt gemaakt van Java 17. Alle software dient compatible te zijn met elkaar voor optimale werking van het eindproduct.

