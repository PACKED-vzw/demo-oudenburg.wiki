Er werden twee beschrijvingsschema's ontwikkeld op basis van de aanwezige records in Souvenhiers:

1. voor het becshrijven van een individuele foto
2. voor het beschrijven van een collectie foto's (bv. alle foto's van een bepaalde archiefvormer of schenker)

Lees in dit hoofdstuk hoe die schema's ingevuld moeten worden. PACKED ontwikkelt nog een XSLT en/of XQUERY document om de bestaande Souvenhiers-XML's om te zetten naar het beschrijvingsmodel en om CSV's om te zetten naar dit model.

## Foto's individueel beschrijven

Volgende velden moeten ingevuld worden (zie het sample onder de lijst voor de structuur van het XML-document):

* **Inventarisunummer**: identificatienummer of inventarisnummer van de foto.
* **Fotonummer**: het nummer, bestandsnaam of PID van de foto.
* **Titel**: de titel van de foto.
* **Omschrijving**: een beschrijvend tekstje voor de foto.
* **Beginjaar-Eindjaar**: De periode waarin de foto gemaakt wordt in de vorm _beginjaar-eindjaar_. Gebruik steeds de [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Dates) voor het registreren van datums (JJJJ of JJJJ-MM of JJJJ-MM-DD).
* **Straat, Gemeente**: de locatie die op de foto afgebeeld wordt in de vorm _Straat, Gemeente_.
* **Lon, Lat**: hier moet de lengtegraad en de breedtegraad ingevuld voor de geografische coördinaten van de locatie waar de foto getrokken is. Doe dit steeds in volgende vorm: _Lon:[lengtegraad], Lat:[breedtegraad]_. Voorbeeld: _Lon:51.1791107256885, Lat:3.03144834559732_.
* **Redactionele vorm**: de redactionele vorm van het stuk, steeds in de vorm: _Redactionele vorm: [redactionele vorm]_, zoals bijvoorbeeld _Redactionele vorm: foto_.
* **Kleur**: zwart-wit of kleur, in de vorm _Kleur: [kleur]_ zoals _Kleur: zwart-wit_.
* **Omvang**: de afmetingen van de foto; volg hiervoor een vast en afgesproken format (bv. [lengte]x[breeedte] in mm). Het dient op volgende manier ingevuld te worden: _Afmetingen: [Omvang]_, bv. _Afmetingen: 45x62_.
* **Conditie**: toestand of conditie van de foto volgens de vorm _Conditie: [conditie]_.
* **Eigenaar**: de naam van het archief die de foto bewaart.
* **Publicatie**: titel van de publicatie waarin de foto opgenomen werd of die de foto vermeldt.
* **Informatiebron**: naam van de persoon die meer informatie over het beeld gegeven heeft, volgens het model _Mondelinge bron: [informatiebron]_.
* **Opmerkingen**: opmerkingen bij de foto volgens het model _Opmerkingen: [opmerkingen]_.

__sample:__

```XML
<?xml version="1.0" encoding="UTF-8"?>
<record
    xmlns="http://example.org/oudenburg-dc"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xmlns:dcterms="http://purl.org/dc/terms/"
    xsi:schemaLocation="
        http://example.org/oudenburg-dc oudenburg-record.xsd 
        http://purl.org/dc/terms/ http://dublincore.org/schemas/xmls/qdc/2008/02/11/dcterms.xsd">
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

Voor collecties moeten volgende velden ingevuld worden:

* **dcterms:identifier**: identificatienummer of inventarisnummer van de foto
* **dcterms:type**: PhysicalObject
* **dcterms:hasFormat**: [vragen aan Bert]
* **dcterms:title**: titel van de foto
* **dcterms:description**: een beschrijving van de foto
* **dc:creator**: de naam van de fotograaf
* **dcterms:createrd**: de creatiedatum van het stuk in de vorm JJJJ of JJJJMM of JJJMMDD
* **dcterms:spatial**: de gemeente waarvan het stuk afkomstig is
* **dcterms:medium label="redactioneleVorm"**: redactionele vorm van het stuk
* **dcterms:medium label="color"**: zwart-wit of kleur
* **dcterms:extent label="dimensions"**: de afmetingen van de foto; volg hiervoor een vast en afgesproken format (bv. lengtexbreeedte in mm)
* **dcterms:extent label="condition"**: conditie van de foto
* **dcterms:provenance**: het archief die de foto bewaart
* **dc:rights**: de rechtsvermelding op het beeld; volg hiervoor het righsstatement.org framework
* **dcterms:isReferencedBy**: publicaties die de foto vermelden
* **dcterms:relation label="oralSource"**: een mondelinge bron bij de foto
* **dcterms:description label="internalNotes"**: opmerkingen
