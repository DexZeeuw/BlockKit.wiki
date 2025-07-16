# Examples

In deze pagina vind je uitgebreide codevoorbeelden per feature van BlockKit.

---

## 📣 ChatKit

Meerdere regels, prefix en placeholders:

```java
// Stel prefix in via ChatConfig (bijvoorbeeld "[MyPlugin] ")
BlockKit.getChat().config().setPrefix("&7[MyPlugin] &r");

// Send een multi-line bericht met placeholder
String msg = "&aWelkom &b%player%&a!%nl%Gebruik &e/help &avoor hulp.";
BlockKit.getChat().send(player, msg.replace("%player%", player.getName()));
```

---

## 🧱 ItemKit

Complex item met custom model, tags en multiple enchantments:

```java
ItemStack epicWand = BlockKit
  .itemBuilder(Material.BLAZE_ROD)
  .name("&5Epic Wand of Power")
  .lore("&7Gebruik deze staf", "&7voor destructieve krachten")
  .enchant(Enchantment.KNOCKBACK, 2, true)
  .enchant(Enchantment.FIRE_ASPECT, 1, true)
  .customModelData(202)
  .tag("type", "wand")
  .tag("level", "epic")
  .build();

player.getInventory().addItem(epicWand);
```

---

## 📋 MenuKit

Dynamisch menu met randitems en click-handlers:

```java
// Bouw menu met border
MenuBuilder mb = BlockKit.menuBuilder("Select Spell", 4);
mb.background(BlockKit.itemBuilder(Material.GRAY_STAINED_GLASS_PANE).name(" ").build());

// Voeg border toe via BorderUtils
BorderUtils.fillBorder(mb, 
  BlockKit.itemBuilder(Material.BLUE_STAINED_GLASS_PANE).name(" ").build());

List<ItemStack> spells = List.of(
  spellFire, spellIce, spellLightning, spellHeal
);

for (int i = 0; i < spells.size(); i++) {
    int row = 1 + i / 3;
    int col = i % 3 + 2;
    mb.item(row, col, spells.get(i))
      .onClick(row, col, e -> {
          Player p = (Player) e.getWhoClicked();
          p.sendMessage("You cast " + spells.get(i).getItemMeta().getDisplayName());
          p.closeInventory();
      });
}

Inventory gui = mb.build();
BlockKit.getMenuManager().register(gui);
player.openInventory(gui);
```

---

## ⚙️ ConfigKit

Configuratie met nested-secties en list:

```java
// resources/config.yml
# messages:
#   greet: "&aWelkom, %player%!"
// items:
//   starter:
//     - "IRON_SWORD"
//     - "BREAD"
//   allowed-worlds:
//     - "world"
//     - "nether"

ConfigFile cfg = ConfigBuilder.of(this)
  .fileName("config.yml")
  .autoSave(true)
  .register(BlockKit.getConfigService());

List<String> starterItems = cfg.getConfiguration()
  .getStringList("items.starter");
starterItems.forEach(matName -> {
    Material mat = Material.valueOf(matName);
    player.getInventory().addItem(new ItemStack(mat));
});
```

---

## ⏱️ TimeKit

Countdown meldingen met scheduler:

```java
Bukkit.getScheduler().runTaskTimer(this, task -> {
    String left = BlockKit.getTimeService()
        .until(LocalDateTime.now().plusHours(1));
    BlockKit.getChat().broadcast("&eServer restarts in " + left);
}, 0L, 20 * 60L); // elke 60 seconden
```

---

## ✂️ Extras

### StringPipeline

```java
String clean = StringPipeline.of(userInput)
  .trim()
  .stripAccents()
  .normalizeSpaces()
  .toLowerCase()
  .build();
```

### PaginationBuilder

```java
PaginationBuilder.Pagination pages = PaginationBuilder
  .of(shopItems, "Kist Inhoud", 5)
  .build();
pages.open(player);
```

### ChatComponentBuilder

```java
BaseComponent[] comp = ChatComponentBuilder
  .text("Klik ")
  .then("hier").color(ChatColor.GREEN)
    .hoverText("Open de shop")
    .onClickRunCommand("/shop")
  .build();
player.spigot().sendMessage(comp);
```

### FS-helpers

```java
// Backup map
DirectoryCopier.copyDirectory(dataFolder, backupFolder);

// Watch
DirWatcher.of(dataFolder.toPath(), evt ->
  getLogger().info(evt.kind() + ": " + evt.context())
).start();
```

---

← [Terug naar Extras](extras) • [Volgende: Contributing](contributing)