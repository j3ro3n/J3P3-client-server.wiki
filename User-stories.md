# User stories applicatie

- Als gebruiker wil ik bestanden uploaden in een (shared) database zodat de bestanden centraal op een server staan.
- Als gebruiker wil ik geïnformeerd worden wanneer een job is geslaagd.
- Als gebruiker wil ik geïnformeerd worden wanneer een job is gefaald.
- Als gebruiker wil ik bestanden van meer dan 4GB uploaden.
- Als gebruiker wil ik een remote directory structuur maken. 
- Als gebruiker wil ik dat de bestanden worden gesynchroniseerd met de server zodat alle gebruikers hetzelfde bestand hebben.
- Als gebruiker wil ik geuploade bestanden ophalen, zodat ik de bestanden lokaal in mijn bezit heb.

- Als gebruiker wil ik dat de verbinding altijd over https gaat zodat de verbinding veilig is.
- Als gebruiker wil ik dat de bestanden een sha256 hashwaarde krijgen zodat gecontroleerd kan worden dat het bestand correct is.
- Als gebruiker wil ik dat er een correcte afhandeling van netwerkproblemen is.



### Directory
>Functie 1:    Create/Update    ->  client.jar --make-dir $DIR
>
>Functie 2:    Read             ->  client.jar --list $DIR
>
>Functie 2.1:  Read             ->  client.jar --fetch $DIR
>
>Functie 3:    Delete           ->  client.jar --remove $DIR


### File
>Functie 4:    Create/Update    ->  client.jar --backup $LOCAL_FILE:$REMOTE_DIR
>
>Functie 5:    Read             ->  client.jar --fetch $FILE
>
>Functie 6:    Delete           ->  client.jar --remove $FILE