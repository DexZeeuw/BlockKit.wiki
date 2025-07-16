# ChatComponentBuilder

Met **ChatComponentBuilder** bouw je JSON-chatberichten met hover- en click-events via een fluente DSL.

---

## 🔧 Basisgebruik

```java
BaseComponent[] msg = ChatComponentBuilder
    .text("Klik ")
    .then("hier")
      .color(ChatColor.GOLD)
      .hoverText("Ga naar onze site")
      .onClickOpenUrl("https://example.com")
    .then(" voor meer info")
    .build();

player.spigot().sendMessage(msg);
```

---

## 📌 Features

- Kleuren, bold, italic, underlined, strikethrough, obfuscated  
- HoverEvent: tekst (`hoverText`) of `ItemStack` (`hoverItem`)  
- ClickEvent: run command, suggest command, open URL  
- Fluent `.then("tekst")` om nieuwe fragmenten te starten  
- Uitkomsten als `BaseComponent[]` klaar voor `sendMessage`

---

← [Terug naar PaginationBuilder](paginationbuilder) • [Volgende: FS-helpers](fs-helpers)