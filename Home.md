# Úvod
Webová aplikace FAV RDF4U je rozšíření původní aplikace pro vykreslení grafu z rdf RDF4U (https://github.com/Rathachai/rdf4u). Je rozšířena o funkce pro získání JSON souborů pomocí http requestu, o dotazování se na Apache Jena Fuseki server pomocí SPARQL datazů, rozlišování typů objektu, výpis trojic s objektem typu "literal" mimo graf a úpravu posuvníku pro váhu trojic podle hodnot získaných z dat.

# Formát objektu JSON
Pro správné vykreslení grafu je třeba dodržovat formát souboru, který je apliakce schopna číst. Hlavní objekt musí obsahovat pole objektů zvané `Triples`. Každý objekt pak musí mít následující podobu.

```
{
  "subject": { "type": "uri" , "value": "http://test/c8da1717-bd4f-4c93" },`
  "predicate": { "type": "uri" , "value": "http://test/prop/realm" },
  "object": { "type": "literal" , "value": "1" },
  "vw": 20
}
```

Parametr `vw` určuje hodnotu resp. váhu trojice. Pokud je v aplikaci zaškrtnuta volba, že se na váhu nemá brát ohled, objekt ji nemusí obsahovat. Pro vlastnost `type` jsou podporovány hodnoty `uri` pro odkaz na objekt a `literal` pro textovou hodnotu.

# Graf pomocí JSON objektu
Tato možnost se nachází v první kartě. Po vložení `url` si aplikace pomocí http requestu `GET` vyžádá objekt a ten vykreslí. Tento objekt musí mít přesný formát, jenž byl pospán výše.

# Graf pomocí SPARQL dotazu

# Získání literálů pro uzel grafu