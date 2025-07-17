# 🚀 Quickstart

Deze pagina begeleidt je stap voor stap bij het installeren en initialiseren van BlockKit in je Bukkit/Spigot-plugin.

---

## ✅ Vereisten

- **Java 17** of hoger (Spigot 1.21.x vereist dit)  
- Gradle 6+ of Maven 3.6+  
- Spigot API 1.16+ (1.21.5 aanbevolen)

---

## 📦 Installatie

Je kunt BlockKit zelf bouwen of toevoegen via JitPack.

### 🔨 A) Bouwen vanaf source

```bash
git clone https://github.com/DexZeeuw/BlockKit.git
cd BlockKit

# met Gradle
./gradlew build

# met Maven
mvn clean install
```

### 🧩 B) Toevoegen als dependency

#### Gradle

```groovy
repositories {
  maven { url 'https://jitpack.io' }
}

dependencies {
  implementation 'com.github.DexZeeuw:BlockKit:1.0.1'
  implementation 'com.github.DexZeeuw:BlockKit-extras:1.0.1'
}
```

#### Maven

```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>
```

```xml
<dependencies>
  <dependency>
    <groupId>com.github.DexZeeuw</groupId>
    <artifactId>BlockKit</artifactId>
    <version>1.0.1</version>
  </dependency>
</dependencies>
```

---

## ⚙️ Initialisatie in je plugin

```java
@Override
public void onEnable() {
    BlockKit.init(this);

    // Stel ChatConfig pas na init in (vanaf v1.0.1)
    ChatConfig cfg = new ChatConfig(this);
    cfg.setPrefix("&7[DemoPlugin] &r");
    cfg.setMultiLine(true);
    BlockKit.setChatConfig(cfg);

    // Nu zijn alle kits beschikbaar:
    BlockKit.getChat().broadcast("BlockKit is live!");
    BlockKit.getMenuManager().register(...);
    BlockKit.getConfigService().get(...);
    BlockKit.getTimeService().until(...);
}
```

---

← [Terug naar Home](home) • [Volgende: Core Kits](core-kits)
