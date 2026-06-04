Offline Hockey Scorebord Pro v7

Nieuw in v7:
- WIT toegevoegd als teamkleur.
- Bovenaan kan je kiezen tussen 2, 3 of 4 teams.
- Team C en Team D verschijnen alleen wanneer nodig.
- Bij 3 of 4 teams worden alle kaartopties verborgen.
- Output-scherm past zich aan aan 2, 3 of 4 teams.

Update v8:
- Wedstrijdklok opnieuw groter gemaakt op bedieningsscherm en output-scherm.

Update v9:
- Output-scherm layout herbouwd zodat de wedstrijdklok opnieuw zeer groot bovenaan staat.
- Wedstrijdklok gebruikt nu een vaste topzone van 32% schermhoogte.

Update v10 XML:
- XML-log toegevoegd voor Hudl Sportscode import.
- Start van elk wedstrijddeel wordt gelogd als Start 1/3, Start 2/3, ...
- Scores en penalty corners worden gelogd met timeline timestamp, game clock, team, score en wall-clock timestamp.
- Nieuwe knoppen: Download XML en Wis log.

Gebruikstip:
Start je video-opname tegelijk met de eerste Start op het scorebord voor de beste timing in Sportscode.

Update v11 XML full log:
- Kaarten worden nu ook gelogd in XML.
- Stop/pauze/reset momenten worden gelogd.
- Eventklok start/stop wordt gelogd.
- Nieuwe markerknoppen: Emily en Craig.
- Emily/Craig markers komen in Sportscode als Coach Emily / Coach Craig codes.

Update v12 XML fix:
- Partij-instellingen worden nu direct uit de input gelezen voor Start.
- 2/3 blijft 2/3 en springt niet terug.
- Elke nieuwe partijstart wordt apart gelogd: Start 1/3, Start 2/3, Start 3/3.
- Match input gebruikt nu zowel input als change events, zodat iPad/Safari wijzigingen direct bewaart.

Update v13 START fix:
- Het aanpassen van partij 1/3 naar 2/3 logt geen START meer.
- START 2/3 wordt alleen aangemaakt wanneer je effectief op de Start-knop drukt terwijl 2/3 zichtbaar is.
- Match indicator mag wel al visueel veranderen op input/output, maar XML START blijft gekoppeld aan Start-knop.

Update v14 session timeline:
- Start Sessie en Einde Sessie knoppen toegevoegd.
- XML-tijdlijn loopt nu door vanaf Start Sessie, ook wanneer de wedstrijdklok stilstaat.
- Stop Klok pauzeert de XML-tijdlijn niet meer.
- Start 2/3 krijgt daardoor een correcte positie op de video-tijdlijn.
- Als Start Sessie vergeten wordt, start de sessie automatisch bij de eerste wedstrijdklok Start.

Update v15 lead/lag:
- Per type knop/event kan je XML lead en lag instellen.
- Lead = aantal seconden vóór de klik in de XML.
- Lag = aantal seconden na de klik in de XML.
- Instelbaar voor: Start wedstrijd, Score, PC, Kaart, Emily/Craig, Pauze, Stop klok, Eventklok, Sessie en Reset.
- De gekozen lead/lag waarden worden ook als labels in de XML opgenomen.

Update v16:
- Bovenste algemene instellingen zijn nu inklapbaar.
- Knop toegevoegd: Toon/verberg instellingen.
- Dit werkt zoals het XML lead/lag paneel.

Update v17 compact input:
- Input-scherm compacter gemaakt.
- Wedstrijdklok, eventklok en scores kleiner.
- Bedieningsknoppen groter en duidelijker.
- Output-scherm blijft ongewijzigd en blijft bedoeld om tijd/scores groot te tonen.
