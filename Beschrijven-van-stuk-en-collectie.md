Er werden twee beschrijvingsschema's ontwikkeld op basis van de aanwezige records in Souvenhiers:

- [Foto's individueel beschrijven](#fotos-individueel-beschrijven)
  - [Voorbeeld record XML](#voorbeeld-record-xml)
- [Fotocollectie beschrijven](#fotocollectie-beschrijven)
  - [Voorbeeld collectie XML](#voorbeeld-collectie-xml)

Lees in dit hoofdstuk hoe die schema's ingevuld moeten worden. PACKED ontwikkelt nog een XSLT en/of XQUERY document om de bestaande Souvenhiers-XML's om te zetten naar het beschrijvingsmodel en om CSV's om te zetten naar dit model.

## Foto's individueel beschrijven

Volgende velden moeten ingevuld worden (zie het voorbeeld onder de lijst voor de structuur van het XML-document):

- **Inventarisunummer**: identificatienummer of inventarisnummer van de foto.
- **Fotonummer**: het nummer, bestandsnaam of PID van de foto.
- **Titel**: de titel van de foto.
- **Omschrijving**: een beschrijvend tekstje voor de foto.
- **Beginjaar-Eindjaar**: De periode waarin de foto gemaakt wordt in de vorm _beginjaar-eindjaar_. Gebruik steeds de [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Dates) voor het registreren van datums (JJJJ of JJJJ-MM of JJJJ-MM-DD).
- **Straat, Gemeente**: de locatie die op de foto afgebeeld wordt in de vorm _Straat, Gemeente_.
- **Lon, Lat**: hier moet de lengtegraad en de breedtegraad ingevuld voor de geografische coördinaten van de locatie waar de foto getrokken is. Doe dit steeds in volgende vorm: _Lon:[lengtegraad], Lat:[breedtegraad]_. Voorbeeld: _Lon:51.1791107256885, Lat:3.03144834559732_.
- **Redactionele vorm**: de redactionele vorm van het stuk, steeds in de vorm: _Redactionele vorm: [redactionele vorm]_, zoals bijvoorbeeld _Redactionele vorm: foto_.
- **Kleur**: zwart-wit of kleur, in de vorm _Kleur: [kleur]_ zoals _Kleur: zwart-wit_.
- **Omvang**: de afmetingen van de foto; volg hiervoor een vast en afgesproken format (bv. [lengte]x[breeedte] in mm). Het dient op volgende manier ingevuld te worden: _Afmetingen: [Omvang]_, bv. _Afmetingen: 45x62_.
- **Conditie**: toestand of conditie van de foto volgens de vorm _Conditie: [conditie]_.
- **Eigenaar**: de naam van het archief die de foto bewaart.
- **Publicatie**: titel van de publicatie waarin de foto opgenomen werd of die de foto vermeldt.
- **Informatiebron**: naam van de persoon die meer informatie over het beeld gegeven heeft, volgens het model _Mondelinge bron: [informatiebron]_.
- **Opmerkingen**: opmerkingen bij de foto volgens het model _Opmerkingen: [opmerkingen]_.

### Voorbeeld record XML

```XML
<?xml version="1.0" encoding="UTF-8"?>
<record
    xmlns="http://example.org/oudenburg-dc"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dcterms="http://purl.org/dc/terms/"
    xsi:schemaLocation="
        http://example.org/oudenburg-dc oudenburg-record.xsd
        http://purl.org/dc/terms/
        http://dublincore.org/schemas/xmls/qdc/2008/02/11/dcterms.xsd">
        <dcterms:identifier>[Inventarisnummer]</dcterms:identifier>
        <dcterms:type>PhysicalObject</dcterms:type> <!-- een fysiek stuk wordt beschreven -->
        <dcterms:hasFormat>[Fotonummer]</dcterms:hasFormat>
        <dcterms:title>[Titel]</dcterms:title>
        <dcterms:description>[Omschrijving]</dcterms:description>
        <dcterms:created>[Beginjaar]-[Eindjaar]</dcterms:created>
        <dcterms:spatial>[Straat], [Gemeente]</dcterms:spatial>
        <dcterms:spatial>Lon:[51.1791107256885], Lat:[3.03144834559732]</dcterms:spatial>
        <dcterms:medium>Redactionele vorm:[redactionele vorm]</dcterms:medium>
        <dcterms:medium>Kleur:[kleur]</dcterms:medium>
        <dcterms:extent>Afmetingen:[Omvang]</dcterms:extent>
        <dcterms:extent>Conditie:[Conditie]</dcterms:extent>
        <dcterms:provenance>[Eigenaar]</dcterms:provenance>
        <dcterms:isReferencedBy>[Publicatie]</dcterms:isReferencedBy>
        <dcterms:relation>Mondelinge bron:[informatiebron]</dcterms:relation>
        <dcterms:description>Opmerkingen:[opmerkingen]</dcterms:description>
</record>
```

## Fotocollectie beschrijven

Volgende velden moeten ingevuld worden (zie het voorbeeld onder de lijst voor de structuur van het XML-document):

- **Collectienummer**: identificatienummer of inventarisnummer van de collectie.
- **Collectienaam**: naam of titel van de collectie.
- **Beschrijving**: een beschrijvende tekst over de collectie.
- **Omvang**: de grootte van de collectie, vergelijkbaar met _3.1.5 Omvang en medium_ van [ISAD(G)](https://s3-eu-west-1.amazonaws.com/assets.vvbad.be/www.vvbad.be/production/content-block-attachments/isadnl2000-ovef8c.pdf)
- **Geografisch trefwoord**: bv. de gemeente waarover de collectie gaat.
- **Eigendomsgeschiedenis**: de geschiedenis van de collectie, vergelijkbaar met _3.2.3 Geschiedenis van het archief_ van [ISAD(G)](https://s3-eu-west-1.amazonaws.com/assets.vvbad.be/www.vvbad.be/production/content-block-attachments/isadnl2000-ovef8c.pdf)
- **Eigenaar**: de naam van de eigenaar van de collectie, bv. het archief, een heemkundige kring, privéverzamelaar, etc.
- **Verzamelaar**: de naam van de persoon of organisatie die de verzameling of collectie gecreëerd heeft.
- **Datering verzameling**: de periode die de collectie ovrespant in de vorm _beginjaar-eindjaar_. Gebruik steeds de [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Dates) voor het registreren van datums (JJJJ of JJJJ-MM of JJJJ-MM-DD).
- **Bewaarplaats**: de instelling die de collecie bewaart.
- **Methode verwerving**: de methode waarmee de collectie verworven is, bv. schenking, bruikleen, aankoop,...
- **Motivering m.b.t. het verzamelbeleid**: uitleg waaorm deze collectie past binnen het collectieplan van de collectiebeherende instelling.
- **Rechthebbende**: namen van personen die rechten hebben op de collectie.
- **Beperkingen toegang**: zijn er beperkingen om de collectie te raadplegen? Te vergelijken met het veld _3.4.1 Voorwaarden voor raadpleging_ van [ISAD(G)](https://s3-eu-west-1.amazonaws.com/assets.vvbad.be/www.vvbad.be/production/content-block-attachments/isadnl2000-ovef8c.pdf)

### Voorbeeld collectie XML

```XML
<?xml version="1.0" encoding="UTF-8"?>
<descriptionSet
    xmlns="http://example.org/oudenburg-dc"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:dc=" http://purl.org/dc/elements/1.1/"
    xmlns:dcterms="http://purl.org/dc/terms/"
    xmlns:marcrel="http://www.loc.gov/loc.terms/relators/"
    xmlns:cld="http://purl.org/cld/terms/"
    xsi:schemaLocation=
        "http://example.org/oudenburg-dc oudenburg-set.xsd
        http://purl.org/dc/elements/1.1/
        http://dublincore.org/schemas/xmls/qdc/2008/02/11/dc.xsd
        http://purl.org/dc/terms/
        http://dublincore.org/schemas/xmls/qdc/2008/02/11/dcterms.xsd">
    <description>
        <dcterms:identifier>[Collectienummer]</dcterms:identifier>
        <dcterms:type>Collection</dcterms:type>
        <dcterms:title>[Collectienaam]</dcterms:title>
        <dcterms:description>[Beschrijving]</dcterms:description>
        <cld:itemFormat>[Materialen]</cld:itemFormat>
        <dcterms:extent>[Omvang]</dcterms:extent>
        <dcterms:spatial>[Geografisch trefwoord]</dcterms:spatial>
        <dcterms:provenance>[Eigendomsgeschiedenis]</dcterms:provenance>
        <marcrel:own>[Eigenaar]</marcrel:own>
        <dc:creator>[Verzamelaar]</dc:creator>
        <dcterms:created>[Datering verzameling]</dcterms:created>
        <cld:isLocatedAt>[Bewaarplaats]</cld:isLocatedAt>
        <dcterms:accrualMethod>[Methode verwerving]</dcterms:accrualMethod>
        <dcterms:accrualPolicy>[Motivering mbt Verzamelbeleid]</dcterms:accrualPolicy>
        <dcterms:rightsHolder>[Rechthebbenden]</dcterms:rightsHolder>
        <dcterms:accessRights>[Beperkingen toegang]</dcterms:accessRights>
    </description>
</descriptionSet>
```
