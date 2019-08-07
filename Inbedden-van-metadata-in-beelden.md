In dit hoofdstuk leer je hoe je met behulp van ExifTool metadata kunt inbedden in beeldbestanden. We maken gebruik van de command line tool omdat deze het meest krachtig is. 

## Open de command prompt

Ga naar `run` of `uitvoeren` en typ `cmd.exe` in het venster. De command prompt zou nu moeten opstarten.

## Installeer ExifTool

- Download de [Windows Executable](http://owl.phy.queensu.ca/~phil/exiftool/exiftool-11.61.zip) van [ExifTool](http://owl.phy.queensu.ca/~phil/exiftool/)
- Pak de Zip-folder uit en hernoem het bestand `exiftool(-k).exe` naar `exiftool.exe`
- Verplaats het `exiftool.exe`-bestand naar de map `C:\Windows`. Het kan zijn dat je hier administratierechten voor nodig hebt.
- ExifTool is nu klaar om te gebruiken! Ga naar de command prompt en typ `exiftool`. Je zou dan moeten zien dat ExifTool werkt.

## Maak een CSV-bestand met de metadata voor de beelden

- Maak een CSV-bestand aan met onderstaande velden. Je kan hiervoor Google Sheets of LibreOffice gebruiken (Geen Excel!)

```csv
SourceFile,XMP-dc:Identifier,XMP-dc:Title-nl,XMP-dc:Description-nl,XMP-dc:Rights-nl
```

- Vul voor iedere foto de metadata in de CSV in. Gebruik een nieuwe rij voor iedere foto
  - **SourceFile**: het absolute path naar de afbeelding, bv: `C:\Users\nastasia\Documents\Foto1.jpg`
  - **XMP-dc:Identifier**: het inventarisnummer of id voor de foto
  - **XMP-dc:Title-nl**: de titel van de foto
  - **XMP-dc:Description-nl**: een beschrijving van de foto
  - **XMP-dc:Rights-nl**: Vermeld de rechtenstatus van het beeld. Raadpleeg de website [rightsstatements.org](https://rightsstatements.org/en/) met richtlijnen over het registreren van rechteninformatie.
- Het is mogelijk om vertalingen toe te voegen voor de titel, beschrijving en rechteninformatie. Om bv. een Engelse titel toe te voegen, voeg je het veld `XMP-dc:Title-en`; voor een Franse titel dien je dan weer het veld `XMP-dc:Title-fr` toe te voegen, etc.

### Voorbeeld van een CSV voor ExifTool

```csv
SourceFile,XMP-dc:Identifier,XMP-dc:Title-nl,XMP-dc:Description-nl,XMP-dc:Rights-nl
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00442.jpg,ODB00442,Roksem: Vanderkinderenweg,"Dia van de Vanderkinderenweg in Roksem omzoomd door een bomenrij, genomen vanaf de Zeeweg. [1965-1975].",https://creativecommons.org/publicdomain/mark/1.0/
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00443.jpg,ODB00443,Roksem: Vanderkinderenweg,"Dia van de Vanderkinderenweg in Roksem omzoomd door een bomenrij. [1965-1975].",https://creativecommons.org/publicdomain/mark/1.0/
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00444.jpg,ODB00444,Roksem: Witte Molen Roksem,"Dia van de Witte molen van Roksem, genomen vanaf de Zeeweg, [1965-1975].",https://creativecommons.org/publicdomain/mark/1.0/
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00445.jpg,ODB00445,Roksem: Witte Molen Roksem,"Dia van de Witte molen van Roksem, genomen vanaf de Ossenweg, [1965-1975].",https://creativecommons.org/publicdomain/mark/1.0/
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00446.jpg,ODB00446,Roksem: Witte Molen Roksem,"Dia van de Witte molen van Roksem. Op de achtergrond bevinden zich de zendmast en de watertoren op de Roksemberg.",https://creativecommons.org/publicdomain/mark/1.0/
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00447.jpg,ODB00447,Roksem: Witte Molen Roksem,"Dia van de velden in Roksem, met links op de achtergrond de witte molen van Roksem. De schuur rechts in beeld is de laatste restant van een vroegere hoeve dewelke zichtbaar is op de Ferrarisatlas. [1970-1980].",https://rightsstatements.org/page/CNE/1.0/?language=nl
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00448.jpg,ODB00448,Roksem: Schuur langs de Zeeweg,"Dia van de schuur langs de Zeeweg die de laatste restant is van een vroegere hoeve, [1970-1980].",https://rightsstatements.org/page/CNE/1.0/?language=nl
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00449.jpg,ODB00449,Roksem: Schuur langs de Zeeweg,"Dia van een winters landschap met centraal in beeld de schuur langs de Zeeweg die de laatste restant is van een vroegere hoeve, [1970-1980].",https://rightsstatements.org/page/CNE/1.0/?language=nl
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00450.jpg,ODB00450,Roksem: Moerbeiboom,"Dia van de moerbeiboom langs de Zeeweg. [1975-1990].",[1975-1990,](https://rightsstatements.org/page/CNE/1.0/?language=nl)
/Users/nastasia/Documents/PACKED/demo_oudenburg/werkbestanden/ODB00451.jpg,ODB00451,Westkerke: Waerebrug,"Dia van de Waerevaart en de Waerebrug, genomen vanaf de Waerevaartstraat, [1970-1980].",https://rightsstatements.org/page/CNE/1.0/?language=nl
```

## Gebruik ExifTool om metadata in te bedden in de beelden

- De metadata kan je vervolgens inbedden met één enkel commando in de command prompt. Gebruik hiervoor volgend commando: `exiftool -csv=path/to/csv path/to/folder/images -overwrite_original`. Voorbeeld: `exiftool -csv=C:\Users\nastasia\Documents\my_csv.csv -overwrite_original`
- Je kan ook ExifTool gebruiken om te controleren of de metadata daadwerkelijk opgenomen zijn in de beelden: `exiftool -xmp-dc:* /path/to/folder/or/file`. Voorbeeld: `exiftool -xmp-dc:* C:\Users\nastasia\Documents\mijn-folder-met-beelden`.
