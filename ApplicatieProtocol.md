# Het Sushi-applicatieprotocol  
Het applicatieprotocol dat is opgesteld voor de opdracht tussen de 2 clients van het Res-team en het @@-team wordt het Sushi protocol genoemd.
Het Sushi applicatieprotocol zorgt voor de communnicatie tussen de client en de server. 

## Waar moet het Sushi-applicaiteprotocol aan voldoen  
Request:    STATUS  
Response: 	checksum of all files currently on server
####
Request: 	SYNC  
Response: 	list of all files (filenames) and individual checksums
####
> Functie 2:    Read             ->  client.jar --list $DIR

Request:    RETRIEVE file(filename)  
Response:   filename <file>; filesize <size>; checksum <new checksum>
####
> Functie 2.1:  Read             ->  client.jar --fetch $DIR
> Functie 5:    Read             ->  client.jar --fetch $FILE

Request:	UPLOAD  
Response: 	???
####
> Functie 1:    Create/Update    ->  client.jar --make-dir $DIR
> Functie 4:    Create/Update    ->  client.jar --backup $LOCAL_FILE:$REMOTE_DIR

Request:	DELETE  
Response: 	???
####
> Functie 3:    Delete           ->  client.jar --remove $DIR
> Functie 6:    Delete           ->  client.jar --remove $FILE

# Legenda
request: IP: port  
command: status, sync, retrieve, delete, upload  
response_headers: status  
request_header: algoritme  
body: buffer type

