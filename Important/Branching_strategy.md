# Branching strategy

## Branches

Binnen gitlab wordt er een bepaalde branching strategy afgedwongen.

Als eerste hebben we 3 main branches die altijd blijven bestaan.

Daarnaast maken we gebruik van feature branches.

### dev

Deze branch is bedoelt om meerdere features te samen te kunnen testen.

### staging

Deze branch is bedoelt om een zo goed als afgewerkt product (of deelproduct) online te hebben zodat deze door de klant bekeken kan worden.

### production

Deze branch is de branch met de laatste gereleasde code op.

### feature branches

Deze branches worden aangemaakt via issues en hierin wordt dan aan de feature gewerkt. Deze branches worden ook weer verwijdert als de feature die er aan hangt compleet is en de feature branch gemerged wordt naar de dev branch.

## Merge flows

Binnen gitlab wordt er afgedwongen dat er maar van bepaalde branches naar andere branches gemerged kan worden. Hieronder een overzicht.

|  Origin Branch | Destination Branch | Allowed |
|:--------------:|:------------------:|:-------:|
| Feature branch |         dev        |   YES   |
| Feature branch |       staging      |    NO   |
| Feature branch |     production     |    NO   |
|       dev      |   Feature branch   |   YES   |
|       dev      |       staging      |   YES   |
|       dev      |     production     |    NO   |
|     staging    |   Feature branch   |   YES   |
|     staging    |         dev        |   YES   |
|     staging    |     production     |   YES   |
|   production   |   Feature branch   |   YES   |
|   production   |         dev        |   YES   |
|   production   |       staging      |    NO   |

## Commit messages

Als laatste dwingen wij af dat er in elke commit message een issue gementioned wordt. Dit wordt gedaan aan de hand van volgende regular expression: #\d+

Deze checkt heel simpel of er ergens in de message een # met 1 of meer cijfers erachter staat.