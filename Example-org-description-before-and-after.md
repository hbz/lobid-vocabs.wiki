# Before

``` .turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix gbv: <http://purl.org/ontology/gbv/> .
@prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#> .
@prefix gn: <http://www.geonames.org/ontology#> .
@prefix gr: <http://purl.org/goodrelations/v1#> .
@prefix lv: <http://lobid.org/vocab/lobid#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix vcard: <http://www.w3.org/2006/vcard/ns#> .
@prefix lv: <http://purl.org/lobid/lv#> .

<http://lobid.org/organisation/DE-11>
    dct:identifier "DE-11" ;
    foaf:name "Humboldt-Universität zu Berlin, Universitätsbibliothek, Zentralbibliothek, Jacob-und-Wilhelm-Grimm-Zentrum" ;
    gr:hasOpeningHoursSpecification [
        dct:description "Mo-Fr 08.00-24.00" ;
        a gr:OpeningHoursSpecification
    ] ;
    geo:location [
        a geo:SpatialThing ;
        geo:lat "52.52041" ;
        geo:long "13.39096"
    ] ;
    vcard:adr [
        a vcard:Address, vcard:Work ;
        vcard:country-name "Germany" ;
        vcard:locality "Berlin" ;
        vcard:postal-code "10099", "10117" ;
        vcard:street-address "Geschwister-Scholl-Str. 1/3", "Unter den Linden 6"
    ] ;
    vcard:email <mailto:info@ub.hu-berlin.de> ;
    vcard:tel [
        a vcard:Fax, vcard:Work ;
        rdf:value "(030) 20 93-99311"
    ], [
        a vcard:Voice, vcard:Work ;
        rdf:value "(030) 20 93-99370, 99371 und 99399" # Hier stehen im Prinzip drei Telefonnummern in einem Feld. Soclhe Fälle könnten was bei der Umsetzung des tel:URI-Ansatzes Probleme machen.
    ] ;
    vcard:url <http://www.ub.hu-berlin.de> .
```

# After

``` .turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#> .
@prefix gn: <http://www.geonames.org/ontology#> .
@prefix gr: <http://purl.org/goodrelations/v1#> .
@prefix lv: <http://lobid.org/vocab/lobid#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix vcard: <http://www.w3.org/2006/vcard/ns#> .
@prefix lv: <http://purl.org/lobid/lv#> .

<http://lobid.org/organisation/DE-11>
    lv:isil "DE-11" ;
    foaf:name "Humboldt-Universität zu Berlin, Universitätsbibliothek, Zentralbibliothek, Jacob-und-Wilhelm-Grimm-Zentrum" ;
## We haven't settled yet on what to do with opening hours.
    gbv:openinghours "Mo-Fr 08.00-24.00" ;
    geo:location <geo:52.52041,-13.39096> ;
    vcard:adr [
        a vcard:Address, vcard:Work ;
        vcard:country-name "Germany" ;
        vcard:locality "Berlin" ;
        vcard:postal-code "10099", "10117" ;
        vcard:street-address "Geschwister-Scholl-Str. 1/3", "Unter den Linden 6"
    ] ;
    vcard:email <mailto:info@ub.hu-berlin.de> ;
    vcard:tel <tel:+49-30-2093-99311> , <tel:+49-30-2093-99370> ;
    vcard:url <http://www.ub.hu-berlin.de> .

<geo:52.52041,-13.39096>
        a geo:SpatialThing ;
        geo:lat "52.52041" ;
        geo:long "13.39096" .

<tel:+49-30-2093-99311>
        a vcard:Fax ;
        rdf:value "(030) 20 93-99311" .

<tel:+49-30-2093-99370>
        a vcard:Voice;
        rdf:value "(030) 20 93-99370, 99371 und 99399" .
```