# ConfigKit

Met **ConfigKit** laad, bewaar en bewerk je YAML-configuratiebestanden in je plugin via een eenvoudige API en optionele DSL.

---

## 🔧 Basisgebruik

```java
// 1) Initialisatie in onEnable()
ConfigFile cfg = ConfigBuilder.of(this)
  .fileName("config.yml")
  .autoSave(true)
  .register(BlockKit.getConfigService());

// 2) Waarden uitlezen met defaults
String welcome = cfg.getConfiguration()
  .getString("messages.welcome", "&aWelkom, %player%!");
int maxPlayers = cfg.getConfiguration()
  .getInt("game.maxPlayers", 100);

// 3) Gebruik in je plugin
BlockKit.getChat().broadcast(
  welcome.replace("%player%", player.getName()));
```

---

## 📌 Features

- Automatisch aanmaken van `config.yml` bij eerste run  
- Fluent DSL om bestandspad, autosave en reload in te stellen  
- Toegang tot de onderliggende SnakeYAML-`FileConfiguration`  
- Hernoemen, kopiëren en migreren van configs via core-API  
- Ondersteuning voor nested secties, lijsten en maps  

---

## ✨ Voorbeeldstructuur

```yaml
# resources/config.yml
messages:
  welcome: "&aWelkom op de server, %player%!"
game:
  maxPlayers: 50
allowed-worlds:
  - world
  - world_nether
settings:
  debug: true
```

---

## 🔄 Config herladen

```java
// /config reload command
ConfigFile cfg = BlockKit.getConfigService().get("config.yml");
cfg.load(); 
BlockKit.getChat().send(sender, "&aconfig.yml herladen!");
```

---

## 📜 Geavanceerd: waarden aanpassen

```java
// Direct opslaan
cfg.getConfiguration().set("game.maxPlayers", 200);
cfg.save();

// Auto-save bij shutdown zorgt voor opslag zonder explicit save()
```

---

← [Terug naar MenuKit](menukit) • [Volgende: TimeKit](timekit)