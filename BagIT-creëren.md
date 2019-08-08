Bagger is software van de Library of Congress om een reeks bestanden te bewaren als een pakket volgens de [BagIt-specificatie](https://tools.ietf.org/html/rfc8493).

## BagIt

_BagIt_ is een formaat om bestanden te bewaren. Het bestaat uit een bag waarin de bestanden bewaard worden (de _payload_) en wordt vergezeld door metadata (_tag files_) die de bewaring en het verplaatsen van de bag documenteren.

BagIt verschilt van andere archiefformaten zoals TAR of ZIP op twee manieren:

1. verzekering van de integriteit van de bestanden. Het formaat ondersteunt checksumalgoritmes die garanties geven tegen datacorruptie
2. Directe toegang tot de bestanden. Je hoeft het formaat niet uit te pakken om toegang te hebben tot de bestandne.

## Bagger gebruiken

### Installeer Bagger

- Als je nog geen Java hebt, installeer het dan via [https://java.com](https://java.com)
- Download de [laatste versie van Bagger](https://github.com/LibraryOfCongress/bagger/releases/latest)
- Pak het bestand uit op een locatie naar keuze. In de rest van dit hoofdstuk wordt deze locatie `BAGGER` genoemd.

### Bagger starten

- Ga naar `BAGGER/bin`
- Dubbelklik op `bagger.bat`, Bagger zal vervolgens openen

### Een bag maken

- Klik op _Create new bag_ en kies een profiel naar keuze. Je mag _no profile_ kiezen.
- Voeg in het Payload-venster de afbeeldingen en beschrijvende metadata toe (XML-files)
- In het venster Tag Files kan je de DROID-CSV over deze bestanden toevoegen

  ![payload en tag files bagger](images/payload_tags_bagger.png )

### Een bag opslaan

  ![bag opslaan](images/save_bag.png)

- Klik op _Save Bag As..._
- Kies vervolgens de locatie waar je de bag wil opslaan en geef het een naam. Gebruik hiervoor de _Browse_-knop.
- Gebruik geen serialisatie (maar er dus geen zip van), anders wordt de originele datum van de bestanden aangetast.
- Vink Generate Tag Manifest en Generate Payload Manifest aan en kies als algoritme voor MD5. Op deze manier worden er checksums gemaakt van alle bestanden en metadata in de bag die bewaard worden in de resp. manifests. Dit geeft je de mogelijkheid om na te gaan of er geen bitrot gebeurd is op de bestanden.
- Klik op OK. Het kan zijn dat je een error-bericht krijgt, maar dat de bag toch opgeslagen is
- Je kan later opnieuw de bag openen, content toevoegen en opslaan.

### Controleer de bag

- Kies voor _Open Existing Bag_. De bag opent en je ziet de inhoud.
- Om te controleren of de bag valide en volledig is, kan je op resp. _Validate bag_ en _Is Bag Complete_ klikken.
  