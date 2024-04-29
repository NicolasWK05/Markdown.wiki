# Problemstilling
Kunden (TEC) har brug for et program som skal kunne:
* Vise alle elever som har et bruger valgt fag
* Vise lærer af et bruger valgt fag
* Vise alle fag som en lærer underviser i
* Vise alle fag en elev har

Referer til [Product Backlog](https://github.com/NicolasWK05/Markdown/wiki/Product-Backlog) og [Sprint Board](https://github.com/NicolasWK05/Markdown/wiki/Sprint-Board)

# Brugervejledning og eksempel
Programmet åbnes, du vælger Elev/Lærer/Fag, indtaster dine søgekriterier, og klikker på "Search".  
Derefter får du informationen du leder efter i boksen under. (referer til mockup i [Home](https://github.com/NicolasWK05/Markdown/wiki)).

# Teknisk beskrivelse af programmet
På et search i programmet, ville den query en Restful API hosted på en backend.  
Backenden henter dataen fra databasen, som derefter sender et response tilbage med den relevante data.

UI består af en hovedmenu med 3 knapper Elev/Lærer/Fag. De tager der alle til samme søge side, men ændre på en variabel i baggrunden. Indtast den relevante information for din query, og klick søg. Derefter får du et response fra en backend, som så vises som formateret data i en tekst boks.