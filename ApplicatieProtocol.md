# Het Sushi-applicatieprotocol  
Het applicatieprotocol dat is opgesteld voor de opdracht tussen de 2 clients van het Red-team en het Rob/Bryan-team wordt het Sushi protocol genoemd.
Het Sushi (Standard Uniform Staging Highway Interface) applicatieprotocol zorgt voor de communnicatie tussen de client en de server. 

## Waar moet het Sushi-applicatieprotocol aan voldoen
### Sushi Order
> Request: STATUS  
> Response: checksum sha256 of all files currently on server   
> Requirement ID: Req_05

> Request: FILE   
> Response: List all files within the given directory  
> Requirement ID: Req_06  

> Request: PUSH   
> Response: upload or send a file to the given directory  
> Requirement ID: Req_01

> Request: PULL   
> Response: download or retrieve a file from the given directory   
> Requirement ID: Req_01, Req_10

> Request: REMOVE  
> Response: synchroniseer, delete, update, overwrite a file from the given directory from the server  
> Requirement ID: Req_13

### Sushi Serving

> Request: STATUS  
> Response: Serving statuses 0 through 8    
> Requirement ID: Req_08, Req_09  

> Request:    RETRIEVE    
> Response:   filename, filesize, checksum, progressbar  
> Requirement ID: Req_

## Legenda
Order -> request: IP: port  
Serving -> command: status, file, push, pull, remove 
response headers: status 0 through 8  
request header: method, encryption, path  
body: data stream  
only support utf8

# Visualisatie van het sushi-protocol

![Sushi Applicatie Protocol](images/SushiProtocol.png)

