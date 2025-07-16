# Quickstart

Deze pagina begeleidt je stap voor stap bij het installeren en initialiseren van BlockKit in je Bukkit/Spigot-plugin.

---

## Requirements

- Java 11 of hoger  
- Gradle 6+ of Maven 3.6+  
- Bukkit/Spigot API 1.16+

---

## Installatie

Je kunt BlockKit zelf bouwen of als dependency toevoegen aan je project.

### A) Bouwen vanaf source

```bash
git clone https://github.com/DexZeeuw/BlockKit.git
cd BlockKit

# met Gradle
./gradlew build

# of met Maven
mvn clean install
```

### B) Toevoegen als dependency

#### Gradle

```groovy
repositories {
  mavenCentral()           // zodra gepubliceerd
  maven { url 'https://jitpack.io' }
}

dependencies {
  implementation 'com.github.DexZeeuw:BlockKit:1.0.0'
  implementation 'com.github.DexZeeuw:BlockKit-extras:1.0.0'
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

<dependencies>
  <dependency>
    <groupId>com.github.DexZeeuw</groupId>
    <artifactId>BlockKit</artifactId>
    <version>1.0.0</version>
  </dependency>
  <dependency>
    <groupId>com.github.DexZeeuw</groupId>
    <artifactId>BlockKit-extras</artifactId>
    <version>1.0.0</version>
  </dependency>
</dependencies>
```

---

## Initialisatie in je plugin

```java
@Override
public void onEnable() {
    BlockKit.init(this);
    // vanaf nu zijn alle kits beschikbaar:
    // BlockKit.getChat().send(...)
    // BlockKit.getMenuManager().register(...)
    // BlockKit.getConfigService().get(...)
    // BlockKit.getTimeService().until(...)
}
```

---

← [Terug naar Home](home) • [Volgende: Core Kits](core-kits)
~~~