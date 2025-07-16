# StringPipeline

Met **StringPipeline** kun je meervoudige string-transformaties ketenen in een fluente API. Handig voor cleanup, normalisatie en formatting van gebruikersinput of tekst vanuit je plugin.

---

## 🔧 Basisgebruik

```java
String clean = StringPipeline.of("  héllö   wørld  ")
    .trim()               // whitespace verwijderen
    .stripAccents()       // accenten weg
    .normalizeSpaces()    // meervoudige spaties naar één
    .capitalizeAllWords() // Eerste letter van elk woord uppercase
    .center(20, '*')      // centreren in 20 karakters, opvullen met '*'
    .build();
// clean == "**Hello World****"
```

---

## 📌 Beschikbare transformaties

- trim()  
- stripAccents()  
- normalizeSpaces()  
- toLowerCase(), toUpperCase()  
- capitalizeAllWords()  
- center(int totalWidth, char padChar)  

Je kunt zelf extra stappen toevoegen door `steps` uit te breiden of je eigen `Function<String,String>` in te lassen vóór `build()`.

---

← [Terug naar Extras](extras) • [Volgende: PaginationBuilder](paginationbuilder)