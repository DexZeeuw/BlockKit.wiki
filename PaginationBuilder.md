# PaginationBuilder

**PaginationBuilder** helpt je grote lijsten in menu’s netjes op te splitsen in pagina’s met “Vorige”/“Volgende” knoppen.

---

## 🔧 Basisgebruik

```java
List<ItemStack> items = /* vul met je items */;
PaginationBuilder.Pagination pages = PaginationBuilder
    .of(items, "Shop Items", 5)  // titel en 5 rijen hoog
    .build();

// Open pagina 1 voor een speler:
pages.open(player);
```

---

## 📌 Features

- Automatische paging gebaseerd op rijen  
- Instelbare achtergrond, prev- en next-knoppen  
- Zelf posities bepalen (`prevPosition()`, `nextPosition()`)  
- Titels met “[huidige/total]” page-indicator  
- Eenvoudige `openPage(player, index)` API  

---

← [Terug naar StringPipeline](stringpipeline) • [Volgende: ChatComponentBuilder](chatcomponentbuilder)