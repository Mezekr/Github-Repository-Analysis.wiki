# GitHub project analysis

## Einleitung

Dieses Paket analysiert ein Github Repository. Als Eingabe akzeptiert es einen Repository Namen. Dann erhält es die grundlegenden Informationen des Projekts wie:
+ Repository full name
+ Repository  creation date
+ Repository  commits count
+ Repository  Pullrequeast count
+ Repository  Open Pullrequeast Count
+ Repository  Closed Pullrequeast Count
+ Repository  Issues Count
+ Repository  Open Issues Count
+ Repository  Closed Issues Count
+ Repository  folks count
+ Repository  Contributors count
+ Repository  HTML URL
+ Repository  Stars Count
+ Repository  Branchs Count
+ Repository  Branchs Name
+ Repository  Size
+ Repository  Id 
+ Repository Watchers Count

###   Vorgehen

Der Benutzer gibt den vollständigen Namen des Repositorys in der Kommandozeile als Eingabe für das Programm ein. Die Repository-Daten werden zunächst in einer Csv-Datei gespeichert bzw. geschrieben. Dann werden sie aus der Csv-Datei in das DataFrame-Objekt konvertiert als Tabellenformat gespeichert. Am Ende werden sie vom DataFrame ein Grafikdiagramm konvertiert und als Bild im aktuellen Arbeitsverzeichnis gespeichert.

### Vorgesehene Bibliothek

Für den Zugriff auf die Github-API : .NET → octokit.net ( https://github.com/octokit/octokit.net  )

zum Lesen/Schreiben von Csv in oder aus Datei : CsvHelper ( https://joshclose.github.io/CsvHelper/ )

zum Erstellen und Bearbeiten des DataFrame : Microsoft.Data.Analysis 0.4.0 ( https://github.com/dotnet/corefxlab )




### Beispiel

<!--more-->
|RepoFullName|RepoId|RepoSize|RepoBranchsCount|RepoCreationDate|RepoCommitsCount|RepoOpenPullRequeastCount|RepoClosedPullRequeastCount|RepoOpenIssuesCount|RepoClosedIssuesCount|RepoFolksCount|RepoContrubutorsCount |RepoUrl|RepoStarsCount|
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |--------|----|----|-------|---|---|
|   |   |   |   |   |   |   |   |   |   | |  |

### UML Diagramm
![UML](https://www.planttext.com/api/plantuml/img/pLN1Rjim3BthAtXquEK7lA1ebY9TWM4hcXKxgpOJ2tKiJw9Jj5d_VPGjEqfhescnmsuozVZ8zyGmvvQaeNfR294MqbfOeJHfVeELtWkOWa6PwR9u1DWesjHtjnOD9B0YeygDW9W1bRxA4gXLIG947114azairILfStR65ns1mNbDkOv8tsFPKKsIe8038pbcgpdxCNB7xtAB0TeLiChTYdXULLXcF_N2xg9AKkvHm30EBLM1C9lj5EkKXMkbmrz8aal3l57Ai9fX2JWqv_LNHvdYkRFfkYuAWxzhjBGNSV2rq7L9qFe1UvRn6IgZTf8GBDApY7zmxVVW5uMscBtC64yuwYQQ97VIOZJXCBoeFE1gyuWnl2ev2Zt9URr3OrI67x0-I6LbXz6Q_PbEfq63tRDSMSkVWaStRe-jMMDUGVCQfo5RKqx2zjKFzeFttyTV-tdi_IZiFx3TU-mT_s9acURMEUwFVgB7dVIuWpanN2ArqG79VjUCYtw_rZSK-WOxYIxUY6fKhdXXRkGJ6Xl-T0U5BhMvj-bRg5-IqlmKkWKlOy9iJlq27eIvTbVg2PDreUKmqq5HCA5Dz2jjYzkRRzxqmOKqzWx_-1K2syE7k3IoolUyplgFSCTT6FdG1hD-d8FHdZZZbE5ckTv0kIPLY5Aps0BN17hT3NYIz3Cg0Do4MdTBENO8mNh1fRRvHctoXg0dJfA-FQQuTjQHXZcisOvFyC0pW0rVWm0hTvWTECKv7_b_-Yy0)

### Beispiel für die grafische Darstellung
![Diagramm](https://user-images.githubusercontent.com/66778493/124915997-756ba280-dff2-11eb-97c5-c6a2523085b8.png)



