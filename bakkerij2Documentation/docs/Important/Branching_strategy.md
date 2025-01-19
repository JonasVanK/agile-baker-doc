# Branching strategy

## Branches

Binnen GitLab wordt een specifieke branching strategy afgedwongen.

### Hoofdbranches

We hebben drie hoofdbranches die altijd blijven bestaan:

1. dev
   Deze branch is bedoeld om meerdere features samen te kunnen testen.
2. staging
   Deze branch is bedoeld om een bijna-afgewerkt product (of deelproduct) online beschikbaar te maken, zodat dit door de klant bekeken kan worden.
3. production
   Deze branch bevat de laatste gereleasde code.

### feature branches

Feature branches worden aangemaakt via issues, en hierin wordt aan specifieke features gewerkt. Zodra een feature compleet is, wordt de feature branch gemerged naar de dev-branch en daarna verwijderd.

## Merge flows

Binnen GitLab wordt afgedwongen dat er alleen tussen specifieke branches gemerged kan worden. Hieronder een overzicht van de toegestane merge flows:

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

We dwingen af dat elke commit message een issue vermeldt. Dit gebeurt met behulp van de volgende regular expression: 
```
#\d+
```

Deze controleert of er ergens in de commit message een # staat, gevolgd door één of meer cijfers.