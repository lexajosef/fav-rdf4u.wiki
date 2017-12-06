# Popis aplikace

## Úvod
Webová aplikace FAV RDF4U je rozšíření původní aplikace pro vykreslení grafu z rdf RDF4U (https://github.com/Rathachai/rdf4u). Je rozšířena o funkce pro získání JSON souborů pomocí http requestu, o dotazování se na Apache Jena Fuseki server pomocí SPARQL datazů, rozlišování typů objektu, výpis trojic s objektem typu "literal" mimo graf a úpravu posuvníku pro váhu trojic podle hodnot získaných z dat.

## Formát objektů v JSON
Pro správné vykreslení grafu je třeba dodržovat formát souboru, který je apliakce schopna číst. Hlavní objekt musí obsahovat pole objektů zvané `Triples`. Každý objekt pak musí mít následující podobu.

```
{
  "subject": { "type": "uri" , "value": "http://test/c8da1717-bd4f-4c93" },
  "predicate": { "type": "uri" , "value": "http://test/prop/realm" },
  "object": { "type": "literal" , "value": "1" },
  "vw": 20
}
```

Parametr `vw` určuje hodnotu resp. váhu trojice. Pokud je v aplikaci zaškrtnuta volba, že se na váhu nemá brát ohled, objekt ji nemusí obsahovat. Pro vlastnost `type` jsou podporovány hodnoty `uri` pro odkaz na objekt a `literal` pro textovou hodnotu.

## Graf pomocí JSON objektu
Tato možnost se nachází na první kartě. Po vložení url si aplikace pomocí http requestu `GET` vyžádá objekt a ten vykreslí. Tento objekt musí mít přesný formát, jenž byl pospán výše.

## Graf pomocí SPARQL dotazu
Druhou možností pro vykreslení grafu je dotázání se na data skrze _Apache Jena Fuseki API_. Tato možnost je na druhé kartě a pro její učinění je nutné vyplnit dvě pole. Prvním je pole pro SPARQL dotaz a druhým adresa, kde běží SPARQL endpoint. Aplikace vykoná SPARQL dotaz, výsledný JSON objekt upraví do požadovaného formátu a vykreslí graf.

## Získání literálů pro uzel grafu
Pro přehlednost grafu se vykreslují pouze hrany mezi uzly objektů. Po dvojkliku na uzel se pak na třetí kartě zobrazí vlastnosti objektu resp. trojice, ve kterých je uzel obsažen a objekt v této trojice je typu `literal`. Tato volba jde v aplikaci zneaktivnit pomocí zaškrtávacího pole.

# Struktura projektu
Původní aplikace obsahovala skripty přímo v html stránce, což je značně nepřehledné. Tento projekt je tak rozdělen do 4 javascriptových souborů, které jsou do html vloženy. Vzhledem k původní aplikaci však tyto skripty používají společné proměnné.

## `main.js`
Obsahuje všechny proměnné a funkce pro vykreslení grafu. Pro tuto aplikaci byly funkce upraveny pouze s ohledem na změnu formátu objektu, podle kterého se vykresluje graf. Jedinou novou funkcí je `showNodeLiteralData()`, která po dvojkliku na uzel získá data a zavolá jejich vykreslení pomocí následujícího souboru.

## `metadata.js`
Vypisují se v něm hodnoty typu `literal` pro vybraný uzel. Obsahuje jedinou funkci, pomocí které se definuje formát a místo výpisu dat.

## `query.js`
Slouží pro získání JSON souboru popř. pro zaslání SPARQL dotazu. Obsahuje hlavní funkci pro parsování objektu s trojicemi `parseResult()` a funkci s ajax requesty, která získává již zmíněná data `queryGraph()`. Je to tedy hlavní nadstavba původní aplikace.

## `slider.js`
Zaručuje inicializaci posuvníku pro zobrazení trojic podle jejich váhy a interakci aplikace v případě změny jeho hodnot.
