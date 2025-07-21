# 🎧 ListenerKit

Met **ListenerKit** registreer en beheer je Bukkit-events centraal. Kies voor klassieke Listener-klassen of een fluente lambda-DSL, zonder direct met `PluginManager` te hoeven werken.

---

## 🔧 Basisgebruik

```java
// Maak een klassieke listener
public class JoinListener implements Listener {
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Welkom in de lobby!");
    }
}

// Registreer via de ListenerService
BlockKit.getListenerService().register(new JoinListener());
```

---

## ✨ Fluente lambda-registratie

```java
BlockKit.listenerRegistrar()
    .on(PlayerJoinEvent.class, event ->
        event.getPlayer().sendMessage("Welkom met de DSL!"))
    .on(PlayerQuitEvent.class, event ->
        event.getPlayer().sendMessage("Tot ziens!"))
    .bind();
```

---

## 📌 Features

- Registeren en unregistreren van Bukkit-listeners  
- Inline event-handlers met ListenerRegistrar  
- Meerdere event-types in één fluente keten  
- Centraal beheer via ListenerService  
- Gemakkelijke unregistratie van alle listeners  

---

## ⚙️ API Overzicht

| Component                       | Beschrijving                                      |
|---------------------------------|---------------------------------------------------|
| ListenerService                 | Registreert en unregistreert Listener-instanties  |
| ListenerRegistrar               | Fluent builder voor lambda-eventhandlers          |
| BlockKit.getListenerService()   | Haal de ListenerService op                        |
| BlockKit.listenerRegistrar()    | Shortcut voor een nieuwe ListenerRegistrar        |

---

← [Terug naar WorldKit](worldkit) • [Volgende: MenuKit](menukit)  
