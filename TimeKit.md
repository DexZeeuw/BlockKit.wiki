# TimeKit

Met **TimeKit** format je eenvoudig `java.time.Duration`, countdowns en elapsed times.

---

## 🔧 Basisgebruik

```java
// Countdown tot morgen 12:00
String untilNoon = BlockKit.getTimeService()
    .until(LocalDateTime.now()
        .plusDays(1)
        .withHour(12).withMinute(0));
// bv. "22 hours 30 minutes"

// Verstreken tijd sinds een moment
String sinceStart = BlockKit.getTimeService()
    .since(LocalDateTime.of(2025,7,16,9,0));
// bv. "1 day 2 hours"
```

---

## 📌 Features

- Pluggable `DurationFormatter` interface voor maatwerk output  
- Standaard `DefaultDurationFormatter`: dagen, uren, minuten, seconden  
- `TimeService.until(...)` en `TimeService.since(...)` voor countdowns en elapsed times  
- Optionele DSL `DurationFormatterBuilder` in blockkit-extras voor:
  - Aangepaste labels en meertaligheid  
  - Skip-zero units of alle units tonen  

---

## ✨ Extra: custom formatter

```java
DurationFormatter custom = DurationFormatterBuilder.of()
    .locale(new Locale("nl"))
    .skipZeroUnits(false)
    .labelDays("dag","dagen")
    .labelHours("uur","uur")
    .build();

TimeService svc = new TimeService(custom);
String formatted = svc.until(LocalDateTime.now().plusHours(5).plusMinutes(15));
// "5 uur 15 minuten"
```

---

← [Terug naar ConfigKit](configkit) • [Volgende: Extras](extras)