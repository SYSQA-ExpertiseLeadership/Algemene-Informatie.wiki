# Docker

## Algemeen

Docker is een implementatie van de "container" technologie.

Je kunt een container vergelijken met een gesimuleerde computer
die niet (Zoals gebruikelijk bij VM’s) zijn eigen operating system(OS) draait. <br/>
Containers maken gebruik van de OS van de machine waarop ze bestaan.<br/>
Dit maakt dat ze minder resources in gebruik nemen.

### **Waar wordt docker voor gebruikt?**

Docker wordt in mijn ervaring voornamelijk gebruikt om
de omgeving waarin een applicatie draait voorspelbaar te maken.

``` text
Bijvoorbeeld:

Een nieuwe webapplicatie werkt alleen met 
de nieuwste verzie van java op de host geïnstalleerd.
Je wil deze applicatie over de OTAP straat trekken.
Niet alleen moet je zorgen dat alle machines op OTAP
de nieuwste java verzie beschikbaar hebben,maar je moet ook controleren of
het updaten niet betekend dat andere applicaties om gaan vallen.

Stel je vergeet de update op de productie omgeving te doen.
Dan maakt het niet uit hoe goed je de applicatie hebt getest, je systeem valt om.

Docker creëert een voorspelbare omgeving waar de applicatie alleen
Zo kunnen twee applicaties die van verschillende
java versies gebruikmaken op de zelfde machine gehost worden. 
```

Er zijn manieren om deployment van  Docker images te managen zodat:

* Er altijd een image van de applicatie beschikbaar is.
  Dit door te monitoren wanneer een image gecrashed 
  is en automatisch een nieuwe instance op te starten.
* Updates uit te rollen zonder dat de service stopt met werken.
  Dit door meerdere instances van de applicatie naast elkaar
  te draaien en ze één voor één te updaten.

(Zoek naar informatie over container orchestration systems)

## 📜 Bronnen

* [Het ABC van Docker](https://www.youtube.com/watch?v=90Y6YhmwFVs&list=PL6tu16kXT9PqdhOZk4MNVtQDJp6xFrotg)


* [Selenium grid in docker](https://www.youtube.com/watch?v=3qCVYTa2JuY&list=PL6tu16kXT9PrgjktYZJ9-ISDTEimjjxv7)


## 🛠️ Voorbeelden