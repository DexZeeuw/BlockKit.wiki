# ItemKit

Met **ItemKit** bouw je snel en veilig `ItemStack`-objecten met een fluente builder-stijl. Stel materiaal, naam, lore, enchantments, NBT-tags en modeldata in zonder zelf `ItemMeta` te hoeven bewerken.

---

## 🔧 Basisgebruik

```java
ItemStack sword = BlockKit
  .itemBuilder(Material.DIAMOND_SWORD)
  .amount(1)
  .name("&6Excalibur")
  .lore("&7Legendary sword", "&aUnbreakable")
  .enchant(Enchantment.DAMAGE_ALL, 5, true)
  .tag("rarity", "legendary")       // opgeslagen in NBT
  .customModelData(101)
  .build();

player.getInventory().addItem(sword);
```

---

## 📌 Features

- Fluent API voor naam, lore, enchants, tags  
- Automatische kleurcode-ondersteuning in displayName en lore  
- CustomModelData voor resource packs  
- Tags via NBT (`tag("key", "value")`)  
- Gemakkelijk te combineren met MenuKit en ChatKit

---

## ✨ Lore toevoegen

Meerdere regels:

```java
.itemBuilder(Material.APPLE)
  .name("&cMagic Apple")
  .lore("&7Eet dit voor", "&aInstant health boost")
  .build();
```

---

## 🔍 NBT-tags gebruiken

Tag opslaan:

```java
ItemStack item = BlockKit
  .itemBuilder(Material.CHEST)
  .name("Mystery Box")
  .tag("tier", "epic")
  .build();
```

Tag uitlezen:

```java
String tier = NBTUtils.getTag(item, "tier");
// → "epic"
```

---

← [Terug naar ChatKit](chatkit) • [Volgende: WorldKit](worldkit)