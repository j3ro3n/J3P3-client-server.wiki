# Applicatie Protocol
## Protocollen voor de applicatielaag

Een Applicatielaagprotocol definieert hoe de processen van een applicatie , die op verschillende hosts draaien, berichten met elkaar uitwisselen.
In een applicatieprotocol worden voornamelijk de volgende aspecten gedefineert:

- de soorten berichten die worden uitgewisseld, bijvoorbeeld verzoekberichten en antwoordberichten;
- de syntaxis van de van de verschillende soorten berichten, zoals de velden in het bericht en de manier waarop deze velden van elkaar worden gescheiden;
- de semantiek van de velden, oftewel de betekenis van de informatie in de velden;
- de regels voor het bepalen wanneer en hoe een proces berichten verzendt en beantwoordt.

Sommige protocollen voor de applicatielaag zijn vastgelegd in RFC's. 
Het applicatielaagprotocol voor het web, HTTP (Hypertext Transfer Protocol), zijn de specificatie's te vinden in RFC 1945 en RFC 2616.
Het applicatielaagprotocol voor bestandsoverdacht, FTP (File Transfer Protocol), zin de specificaties te vinden in RFC 959. 

## Protocol voor file-sharing client-sever

Het is belangrijk om een onderscheid te maken tussen netwerkapplicaties en protocollen voor de applicatielaag.
Het web is een client-serverapplicatie waarmee gebruikers documenten kunnen ophalen die op een webserver opgeslagen zijn.
Standaarden componenten voor de webapplicatie:

- documentindelingen zoals HTML
- webbrowser zoals Mozilla Firefox, Google Chrome
- webserver zoals Apache, Nginx
- applicatielaagprotocol zoals HTTP

Het HTTP definieert de indeling van en de volgorde waarin berichten tussen de browser en de webserver worden uitgewisseld.
HTTP wordt met behulp van twee applicaties geïmplementeerd: een clientapplicatie en een serverapplicatie. De clientapplicatie en de serverapplicatie, 
die op verschillende hosts draaien, communiceren met elkaar door middel van HTTP-berichten.

## Non-persistente en persistente verbindingen

Bij non-persistente verbinding gaat elke combinatie van verzoek en een respons telkens over een afzonderlijke TCP-verbinding verzonden.
Bij persistente verbinding gaan alle verzoeken en bijbehorende respons over dezelfde TCP-verbinding.

### Non-persistente verbinding

Voorbeeld van een basis-HTML-bestand en 10 jpg-bestanden met de URL http://hostnaam.nl/pad/naam/naar/home.index
De volgende stappen moeten worden uitgevoerd:

1. Het HTTP-clientproces initieert een TCP-verbinding over met de server <server> poort 80. Voor de TCP-verbinding wordt zowel in de client en de server een socket gebruikt.
2. De HTTP-client verzendt via zijn socket een HTTP-verzoekbericht naar de server. HEt verzoekbericht bevat de padnaam /pad/naam/naar/home.index.
3. Het HTTP-serverproces ontvangt het verzoekbericht via de socket, zoekt het object /pad/naam/naar/home.index op in het geheugen (RAM of schijfstation), 
verpakt het object in een HTTP-antwoordbericht en verzendt het antwoordbericht naar de client via de socket
4. Het HTTP-serverproces geeft TCP opdracht om de TCP-verbinding te verbreken. (TCP verbreekt pas de verbinding als het zeker is dat de client het antwoordbericht in goede orde heeft ontvangen.)
5. De HTTP-client ontvangt het antwoordericht. De TCP-verbinding wordt verbroken. Het bericht geeft aan dat het verpakte object een HTML-bestand is. De client haalt het bestand uit het antwoordbericht, ontleedt het HTML-bestand en vindt mogelijk verwijzingen naar andere bestanden zoals jpg.
6. De eerste vier stappen worden vervolgens herhaald voor elk van de afzonderlijke jpg-bestanden 

### Persistente verbinding

Bij en persistente verbinding wordt de TCP verbinding niet gesloten maar worden alle verzoeken door dezelfde verbinding verzonden en verwerkt.
Er kan een tijdslimiet ingesteld worden wanneer de verbinding gesloten kan worden bij geen gebruik van de verbinding.

## De indeling van HTTP-berichten

#### Het HTTP-verzoekbericht

Hieronder zie je de inhoud van een standaard HTTP-verzoekbericht:

`GET /pad/naam/naar/home.index HTTP/1.1`

`Host: www.hostnaam.nl`

`Connection: Close`

`User-agent: Mozilla/5.0`

`Accept language: nl`

De eerste regel heet de requestregel de overige regeles zijn headerregels.
De requestregel bevat drie velden: het methodeveld, het URL veld en het versienummer veld van HTTP
Het methodevld kan verschillende waarden hebben, zoals: `GET`, `POST`, `HEAD`, `PUT`, of `DELETE`.

#### Het HTTP-antwoordbericht

Hieronder zie je de inhoud van een standaard HTTP-antwoordbericht:

`HTTP/1.1 200 OK Connection: close`

`Date: TUE, 15 Feb 2022 14:40:00 GMT`

`Server Apache/ 2.2.3 (Ubuntu)`

`Last modified: TUE, 15 Feb 2022 15:40:00 GMT`

`Content-Length: 6812`

`Content-Type: Text/HTML`

`(gegevens gegevens gegevens...)`

Het HTTP-antwoordbericht bestaat uit drie componenten: statusregel, headerregels, entity body.