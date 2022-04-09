# Requirements filesharing applicatie

File and Directory Vault

## Procesrequirements

Procesrequirements (ook wel user requirements, gebruiks- of gebruikerseisen genoemd) zijn de activiteiten of processen
die de gebruikers met het ICT-systeem gaan uitvoeren. Hiervoor wordt nogal eens de techniek van use cases (onderdeel van
UML) gebruikt.

| Requirement ID | Priority | Requirement user                                                                                                                                                                       |
|----------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Req_01         | Prio_02  | * Als gebruiker wil ik bestanden handmatig uploaden of downloaden                                                                                                                      |
| Req_02         | Prio_01  | * Als gebruiker wil ik de client-applicatie kunnen starten vanaf de terminal commandline.                                                                                              |
| Req_03         | Prio_01  | * Als gebruiker wil ik bestanden groter dan 4GB uploaden naar de remote server.                                                                                                        |
| Req_04         | Prio_02  | * Als gebruiker wil dat het systeem geïnformeerd wordt als een taak geslaagd of mislukt is.                                                                                            |
| Req_05         | Prio_01  | * Als gebruiker wil ik dat de bestanden een sha256 hashwaarde krijgen zodat ik kan controleren of de bestanden correct zijn na up- download en frequent kan verifieren voor wijzingen. |
| Req_06         | Prio_03  | * Als gebruiker wil ik een remote directory structuur aan kunnen maken.                                                                                                                |
| Req_07         | Prio_03  | * Als gebruiker wil ik dat de verbinding tussen client en server via het SUSHI applicatie-protocol en TLS transport-protocol verloopt.                                                 |

## Systeemrequirements

Systeemrequirements (ook wel functional, software, solution of product requirements genoemd) zijn de acties die het
ICT-systeem uitvoert ten behoeve van een gebruiker van het systeem.

| Requirement ID | Priority | Requirement system                                                                                      |
|----------------|----------|---------------------------------------------------------------------------------------------------------|
| Req_08         | Prio_01  | * Het systeem moet de gebruiker op de console informeren als een opdracht goed is uitgevoerd.           |
| Req_09         | Prio_01  | * Het systeem moet de gebruiker op de console informeren als een opdracht fout is uitgevoerd.           |
| Req_10         | Prio_02  | * Het systeem moet bestanden groter dan 4GB toestaan om te up- en downloaden.                           |
| Req_11         | Prio_01  | * Het systeem moet minimaal 20GB opslagruimte hebben.                                                   |
| Req_12         | Prio_03  | * Het systeem moet een remote directory structuur kunnen maken.                                         |
| Req_13         | Prio_03  | * Het systeem moet de bestanden hunnen synchroniseren: deleten, updaten, overschrijven.                 |
| Req_14         | Prio_04  | * Het systeem moet conflicterende processen stoppen.                                                    |
| Req_15         | Prio_03  | * Het systeem moet het SUSHI protocol accepteren.                                                       |
| Req_16         | Prio_01  | * Het systeem moet met een 70th percentile van de maximale upload en download snelheid van de gebruiker functioneren. |

## Niet-functionele requirements

De niet-functionele requirements zijn de kwaliteitseisen waaraan het systeem moet voldoen of anders gezegd, ze geven aan
hoe goed het systeem aan de functionele eisen moet voldoen. ISO 9126 geeft een overzicht van de verschillende
categorieën kwaliteitseisen en kan heel goed als checklist worden gebruikt.

| Requirement ID | Priority | Requirement non-functional                                                                                                                                                                                           |
|----------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Req_17         | Prio_01  | * Het systeem moet enkel voldoen aan alle functionele eisen die hierboven zijn beschreven.                                                                                                                           |
| Req_18         | Prio_02  | * Tijdens de upload en download moet de accuraatheid van het bestand gewaarborgd blijven.                                                                                                                            |
| Req_19         | Prio_01  | * Het systeem moet te gebruiken zijn op alle Operating Systems (Docker & JVM).                                                                                                                                                |
| Req_20         | Prio_01  | * De bestanden in het systeem moeten door meerdere gebruikers te benaderen zijn.                                                                                                                                     |
| Req_21         | Prio_03  | * Het systeem moet informatie over uploadsnelheid en bestandsafhandelingen delen met de gebruikers.                                                                                                                  |
| Req_22         | Prio_02  | * Het systeem moet schaalbaar zijn als er meerdere gebruikers actief zijn.                                                                                                                                           |
| Req_23         | Prio_04  | * Het systeem mag geuploade bestanden niet uitvoeren op de server (local read, write. not execute)                                                                                                                   |                                                                                                                               |
| Req_24         | Prio_01  | * De applicatie en server moeten testbaar zijn door middel van UT's.                                                                                                                                                 | 
| Req_25         | Prio_01  | * De gebruiker hoeft alleen gebruik te maken van het executable jar bestand of Docker container. Installatie moet niet nodig zijn.                                                                                                       | 




