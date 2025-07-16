# ChatKit

Met ChatKit stuur je eenvoudig geformatteerde berichten naar spelers of de console, inclusief kleurcodes, placeholders, broadcast-mogelijkheden en rich-text ondersteuning.

---

## 🔧 Basisgebruik

```java
BlockKit.getChat().send(player, "&aWelkom op de server!");
BlockKit.getChat().broadcast("&cServer herstart over 5 minuten!");
BlockKit.getChat().send(console, "&e[INFO] Plugin succesvol geladen.");
```

---

## 📌 Features

- Ondersteuning voor Minecraft kleurcodes (`&a`, `&b`, etc.)  
- Automatische placeholder-vervanging (optioneel)  
- Berichten naar speler, alle spelers, of console  
- Optioneel multi-line en prefix-handling  
- JSON-chat: hover/click via [ChatComponentBuilder](chatcomponentbuilder)

---

## 📣 Broadcasts

Stuur een bericht naar alle online spelers:

```java
BlockKit.getChat().broadcast("&eEr is een nieuw event gestart!");
```

---

## 🧑‍💻 Advanced: console als ontvanger

```java
BlockKit.getChat().send(Bukkit.getConsoleSender(), "&7[BlockKit] Console bericht");
```

---

## 🖱️ Rich Chat (hover / click)

Gebruik in combinatie met `ChatComponentBuilder`:

```java
BaseComponent[] msg = ChatComponentBuilder
    .text("Klik ")
    .then("hier")
      .color(ChatColor.GOLD)
      .hoverText("Open de website")
      .onClickOpenUrl("https://example.com")
    .build();

player.spigot().sendMessage(msg);
```

---

← [Terug naar Core Kits](core-kits) • [Volgende: ItemKit](itemkit)
