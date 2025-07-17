# 🌍 WorldKit

Met **WorldKit** bouw je dynamisch Minecraft–werelden via een fluente builder en beheerinterface. Maak werelden aan, pas gamerules aan, wijzig tijd en weer, en verwijder ze van disk — zonder gedoe met `WorldCreator`, serverconfig of unsafe file operations.

---

## 🔧 Wereld aanmaken

Gebruik de fluent builder:

```java
World world = BlockKit.worldBuilder()
  .name("arena")
  .environment(Environment.NORMAL)
  .type(WorldType.FLAT)
  .seed(123456789L)
  .generateStructures(false)
  .preset(WorldPreset.VOID)   // geen mobs, weer, ticks etc.
  .build();
```

Wereld wordt aangemaakt via Spigot's WorldCreator en direct aangepast via de preset.

---

## ⚙️ Wereld beheren

Na creatie kun je alles aanpassen:

```java
BlockKit.getWorldManager().setTime(world, 1000);
BlockKit.getWorldManager().setWeather(world, WeatherType.CLEAR);
BlockKit.getWorldManager().setGameRule(world, GameRule.DO_DAYLIGHT_CYCLE, false);
BlockKit.getWorldManager().teleport(player, world);
```

Ook is er support voor:

* Wereld verwijderen (`delete`)
* Wereld unloaden (`unload`)
* Werelden serialiseren naar `WorldSpec`

---

## 📌 Features

* `WorldBuilder`: fluente DSL voor wereldconfiguratie
* `WorldPreset`: herbruikbare configuratiebundels (bijv. `VOID`)
* `WorldManager`: beheerinterface met veilige Bukkit-integratie
* Ondersteuning voor `GameRule<T>` types
* Teleportatie, tijd, weer, spawn fallback
* File-safe verwijdering via recursive delete

---

## 🎯 Wereld verwijderen

Zorg dat er geen spelers meer in zitten:

```java
boolean success = BlockKit.getWorldManager().delete(world);
```

Onderliggend wordt de wereld ge-unload en map verwijderd.

---

## 📦 Serialisatie

Exporteer settings als `WorldSpec`, ideaal voor backup of logging:

```java
WorldSpec spec = BlockKit.getWorldManager().serialize(world);
```

Later kun je deze hergebruiken in een builder.

---

← [Terug naar ItemKit](itemkit) • [Volgende: ConfigKit](configkit)
