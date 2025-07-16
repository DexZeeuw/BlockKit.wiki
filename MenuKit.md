# MenuKit

Met **MenuKit** bouw je interactieve GUI’s in Bukkit/Spigot met een fluente DSL-stijl. Voeg items toe, stel klik-handlers in en registreer het menu met één regel code.

---

## 🔧 Voorbeeld: eenvoudig GUI-menu

```java
Inventory shop = BlockKit
  .menuBuilder("Equipment Shop", 3)
  .background(fillerItem)
  .item(1, 1, chestplate)
  .item(1, 3, excalibur)
  .onClick(1, 1, e -> {
      Player p = (Player) e.getWhoClicked();
      p.getInventory().addItem(chestplate);
      p.closeInventory();
      BlockKit.getChat().send(p, "Je hebt de chestplate gekocht!");
  })
  .onClick(1, 3, e -> {
      Player p = (Player) e.getWhoClicked();
      p.getInventory().addItem(excalibur);
      p.closeInventory();
      BlockKit.getChat().send(p, "Je hebt Excalibur gekocht!");
  })
  .build();

BlockKit.getMenuManager().register(shop);
player.openInventory(shop);
```

---

## 📌 Features

- Fluent DSL: `menuBuilder("titel", rows)`  
- Positie-gebaseerd `.item(row, col, item)`  
- Click-handlers per slot: `.onClick(row, col, ...)`  
- Automatische achtergrond (`.background(...)`)  
- MenuManager voor registratie en openen  
- Scrollbare en paginated menus via [PaginationBuilder](paginationbuilder)

---

## 🧠 Click-handler voorbeeld

Je kunt eenvoudig interactieve logica toevoegen:

```java
.onClick(2, 5, event -> {
    Player clicker = (Player) event.getWhoClicked();
    clicker.sendMessage("Je hebt op het midden geklikt!");
})
```

---

← [Terug naar ItemKit](itemkit) • [Volgende: ConfigKit](configkit)