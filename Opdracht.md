# Netwerken, Security en Virtualisatie
## Programmeeropdracht
Ontwerp en bouw een client-server-applicatie om bestanden tussen een aantal werkplekken via een centrale server te synchroniseren.

De opdracht bestaat uit twee delen. Je beschrijft eerst de requirements en een applicatieprotocol. Als die goedgekeurd zijn, gaat elk team (van twee of drie personen) de details uitwerken en de client en server bouwen.

# Deel 1. 
## Bepaal de requirements en ontwerp een gezamenlijk applicatieprotocol

Maak een lijst met requirements. Maak aan de hand daarvan een voorstel voor een applicatieprotocol waarbij je de volgende punten in acht neemt:

_ Doe dit samen met één of twee andere teams!
_ Zorg voor een correcte afhandeling van netwerkproblemen
_ (storingen moeten geen verminkte of onvolledige bestanden achterlaten).
_ Zorg dat bestanden groter dan 4GB uitgewisseld kunnen worden.
_ Houd rekening met verschillende bestandssystemen bij bestandsnamen.
_ (lengte, tekenset (UTF8 / UCS2), toegestane tekens, ...)
_ Op de server moeten meerdere clients tegelijk aangesloten kunnen zijn.
_ Gebruik HTTP als inspiratie.

# Deel 2. 
## Ontwerp en bouw client en server

- Implementeer hierin je eerder beschreven applicatieprotocol.
- Gebruik sockets (zie bijvoorbeeld het knock-knock-protocol bij Oracle)
- Je hoeft geen user-interface te bouwen.
- Zorg voor een werkende demo, waarin je de requirements aantoont.
- Laat de client en de server op verschillende fysieke machines draaien.

# Extra uitdagingen

- Zorg dat de bestandsuitwisseling versleuteld plaatsvind.
- Laat de client en de server op virtuele machines draaien die elk op een andere fysieke machine staan. Zorg dat dit werkt binnen het Avans-netwerk!

# Beoordeling

Laat eerst je requirements en applicatieprotocol beoordelen. Na goedkeuring door de docent ga je bouwen. In een assessment per ontwikkelteam wordt je gevraagd een demo te geven van een werkende client en server. Ieder groepslid moet de werking en de broncode kunnen uitleggen.