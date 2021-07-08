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
![UML](https://www.planttext.com/api/plantuml/img/nLPDSzem4BthL-pHbF87N2OJIeOqCvqs4vhfeTE3i1VR4s6vaknCGlFVkx9b8y0ESEe9VRnzk_lUMWExreOhKsu4Ov7WMiCIkOhI1opabi445F9Ovk858CbCKguUDIe8OMbKbYSCnc2HTt48PPORs2PeFa6XieeR18tcZG4RUvp1YD7-jgEQbIQLWP5FcBUaez3Ubwkvo90eBHoDebWjZLGlWLr-unlqy9PPP_QMqBEYm3p-8UUw2WfkKWS3mkbcDPrM6VNCnTMLXx_XXYyK4GUHhXQbG6fpaGcakEvgBvIzjPhTbq8e_5EYDblgpzlEPKaz3Aip_ax9By7FXTGO7qOC1-nL4up25TVOc72GkKTNoqd0evJ3qDFQauAoGgMo6DzHFnjItukbtdPpDVqxcKoy4bjdxhIcBQDH7ZVBHgx1OQtzE0_Po78Mjik-Cm2S0-xyMD5zzGTX3UgScVTblt3ctrNTIUm4_wnu7gNQ2kwMRgI7XNIuVMtectVdjj-UnflVNx__R_EknhPxUrxtQ_jVqikQy5TKsl-gUoLOIFMaerEedzn4wJbqStgr3SOpqxtKlJ1RxJ9xnN0j9Ezdif0lPYCU7xuwnVizx1hVTt7G6cZPBhNcN6TsLlZUt2fUfFQ9xZR-atYZ-7Dp67TPl5aOjM82fTjbWmykMntAM2v95e5h0tBTVWvXsCqp0x23hEsjIR55CEeRR6WJhx8ahGawuZ3ioYEAUokcaJ23DSdoaKwUQJAmPgmne7c5yG7hKLMUFoT82L4xSCZBhcb9Vn_-0G00)

### Beispiel für die grafische Darstellung
![Diagramm](https://user-images.githubusercontent.com/66778493/124915997-756ba280-dff2-11eb-97c5-c6a2523085b8.png)



