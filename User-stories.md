# User stories applicatie

- Als gebruiker wil ik bestanden uploaden in een (shared) database zodat de bestanden centraal op een server staan.
  (Req_01, Req_02, Req_08, Req_09)
- Als gebruiker wil ik geïnformeerd worden wanneer een job is geslaagd. (Req_04, Req_08)
- Als gebruiker wil ik geïnformeerd worden wanneer een job is gefaald. (Req_04, Req_09)
- Als gebruiker wil ik bestanden van meer dan 4GB uploaden. (Req_03)
- Als gebruiker wil ik een remote directory structuur maken. (Req_06, Req_12)
- Als gebruiker wil ik dat de bestanden worden gesynchroniseerd met de server zodat alle gebruikers hetzelfde bestand hebben. (Req_13)
- Als gebruiker wil ik geuploade bestanden ophalen, zodat ik de bestanden lokaal in mijn bezit heb. (Req_10, Req_11)

- Als gebruiker wil ik dat de verbinding altijd over https gaat zodat de verbinding veilig is. (Req_07, Req_15, Req_16)
- Als gebruiker wil ik dat de bestanden een sha256 hashwaarde krijgen zodat gecontroleerd kan worden dat het bestand correct is. (Req_05)
- Als gebruiker wil ik dat er een correcte afhandeling van netwerkproblemen is. (Req_14)


### Directory
>#####Functie 1:    Create/Update    ->  client.jar --make-dir $DIR
>- Req_01, Req_02, Req_03, Req_04, Req_05, Req_06, Req_07, Req_08, Req_09, Req_11, Req_12, Req_13, Req_14, Req_15,
   Req_16, Req_17, Req_18, Req_19, Req_20, Req_21, Req_22. Req_23
>
>#####Functie 2:    Read             ->  client.jar --list $DIR
>
>- Req_02, Req_04, Req_05, Req_07, Req_08, Req_09, Req_14, Req_17, Req_19, Req_20

>#####Functie 2.1:  Read             ->  client.jar --fetch $DIR
>
>- Req_02, Req_04, Req_05, Req_07, Req_08, Req_09, Req_, Req_14, Req_16, Req_17, Req_18, Req_19, Req_20, Req_22, Req_23

>
>#####Functie 3:    Delete           ->  client.jar --remove $DIR
>
>- Req_02, Req_04, Req_, Req_08, Req_09, Req_14, Req_22
   o0o

### File
>#####Functie 4:    Create/Update    ->  client.jar --backup $LOCAL_FILE:$REMOTE_DIR
>- Req_01, Req_02, Req_03, Req_04, Req_05, Req_06, Req_07, Req_08, Req_09, Req_11, Req_12, Req_13, Req_14, Req_15,
   Req_16, Req_17, Req_18, Req_19, Req_20, Req_21, Req_22, Req_23
>
>#####Functie 5:    Read             ->  client.jar --fetch $FILE
>
>- Req_02, Req_04, Req_05, Req_07, Req_08, Req_09, Req_, Req_14, Req_16, Req_17, Req_18, Req_19, Req_20, Req_22, Req23
>
>#####Functie 6:    Delete           ->  client.jar --remove $FILE
>
>- Req_02, Req_04, Req_, Req_08, Req_09, Req_14, Req_22
