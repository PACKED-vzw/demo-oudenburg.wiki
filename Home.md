## Gebruikershandleiding workflow

1. [Beschrijf zowel de collectie als stuk](Beschrijven-van-stuk-en-collectie) in [Google Sheets](https://www.google.com/sheets/about/) en exporteer deze naar CSV (of maak voor ieder bestand zelf een CSV aan - gebruik geen Excel!).
2. Zet de CSV's om naar Dublin Core/XML via een aangepaste versie van [CSV2DC](https://github.com/PACKED-vzw/CSV2DC).
3. Maak een beschrijving voor ieder beeld in CSV en [embed ze vervolgens in de beelden](Inbedden-van-metadata-in-beelden) via [ExifTool](http://owl.phy.queensu.ca/~phil/exiftool/).
4. Doe een [bestandsidentificatie](Bestandsidentificatie) van de beeldbestanden via [DROID](http://www.nationalarchives.gov.uk/information-management/manage-information/policy-process/digital-continuity/file-profiling-tool-droid/)
5. [Creëer een BagIT](BagIT-creëren) met alle bestanden (metadata en beelden) via [Bagger](https://github.com/LibraryOfCongress/bagger)
6. Optioneel: [Controleer de BagIT op bitrot]((Optioneel)-bagIt-zip-controleren-op-bitrot) via [Fixity](https://www.weareavp.com/products/fixity/) (indien BagIT gezipt wordt)
