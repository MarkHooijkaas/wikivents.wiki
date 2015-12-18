Het idee is om een generiek UserItem mechanisme te hebben. Een UserItem kan gaan over een event, een thema of een gebruiker. Een UserItem heeft in ieder geval de volgende velden:
- datum
- gebruiker
- commentaar

Een UserItemList is een lijst aan UserItems, met standaard mogelijkheden om er eentje aan toe te voegen, verwijderen, of aan te passen.

De volgende UserItemLists hebben hooguit 1 Item per user:
- Like (vervangt huidige like lijst)
- Aanbeveling (alleen voor gebruikers, referentie systeem)
- Taboo (gebruiker wil dit thema of activiteit niet zien)
- Meldpunt (gebruiker wil dat beheerders actie ondernemen)  (zijn meerdere meldingen per user gewenst?)
- Deelname (vervangt huidige lijst aan deelnemers bij activiteit)
- Uitnodiging (bij besloten activiteiten en thema's)
- Geinteresseerd? (voor een thema, maar misschien ook bij event (net als facebook)???)
- Follow (krijg notificatie bij bepaalde gebeurtenissen)
- PollAntwoord

De huidige reacties zou niet zo maar gaan, omdat daar een gebruiker meer dan 1 reactie kan achterlaten. Dit betekent dat er een mechanisme moet zijn om een specifieke reactie te identificeren (voor wissen en editten).

Bij aanpassen kan een historie worden bijgehouden met originele creatiedatum en wijzigingen. Aanpassen van type zou handig zijn als een deelname-misschien verandert in deelname, zodat de plek op de lijst behouden blijft.
