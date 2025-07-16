# FS-helpers

De **FS-helpers** bieden handige utilities voor bestands- en map-operaties, resource-extractie en directory-watching.

---

## 🔧 Voorbeelden

```java
// 1) Resource uit jar naar disk
ResourceExtractor.extract(
    plugin, "defaults/config.yml",
    new File(plugin.getDataFolder(), "config.yml"),
    false
);

// 2) Map backuppen
DirectoryCopier.copyDirectory(
    new File(plugin.getDataFolder(), "maps"),
    new File(plugin.getDataFolder(), "maps_backup")
);

// 3) Directory watchen
DirWatcher.of(
    plugin.getDataFolder().toPath(),
    evt -> plugin.getLogger().info("FS change: " + evt.kind())
).start();

// 4) Lijst alle bestanden in folder
List<File> files = FileUtils.list(plugin.getDataFolder());
files.forEach(f -> plugin.getLogger().info(f.getName()));
```

---

## 📌 Beschikbare classes

- FileUtils (exists, copy, delete, list)  
- ResourceExtractor (extract resource uit jar)  
- DirectoryCopier (wrapper voor recursief kopiëren)  
- DirWatcher (WatchService-wrapper met callback)  

---

← [Terug naar ChatComponentBuilder](chatcomponentbuilder) • [Volgende: Examples](examples)
