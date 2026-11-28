# track-digger

Android aplikace pro objevování hudby na základě tvé Bandcamp knihovny. Načte veřejný **wishlist** a **kolekci** uživatele, zobrazí detaily alb, umožní přehrávat ukázky a doporučí nová alba podle toho, co si kupují fanoušci se stejným vkusem.

> Školní projekt do předmětu Mobilní technologie (UTB FAI). Projekt je ve vývoji – README se průběžně doplňuje.

## Funkce (plán)

- **Onboarding** – zadání Bandcamp username, dohledání `fan_id`.
- **Knihovna** – wishlist a kolekce v mřížce s covery, filtr, řazení, pull-to-refresh, stránkování.
- **Detail alba / tracku** – cover, umělec, tracklist s délkami, tagy, datum vydání, přehrávání.
- **Umělec** – informace a diskografie.
- **Hledání** – alba, umělci a tracky.
- **Podobné** a **Pro tebe** – doporučení podle kolekcí fanoušků, kteří koupili stejná alba.
- **Nastavení** – změna účtu, interval synchronizace, smazání cache, demo režim.
- **MiniPlayer** – globální přehrávač nad spodní navigací, přehrávání na pozadí.

## Architektura

MVVM s oddělenou datovou vrstvou: `UI (Compose) → ViewModel → Repository → API / Room / DataStore`.
Obrazovky nikdy nepřistupují k síti ani databázi přímo.

```
app/src/main/java/cz/utb/fai/trackdigger/
├── data/          # remote (Retrofit, Jsoup), local (Room, DataStore), fake, mapper, repository
├── domain/        # doménové modely, rozhraní repozitářů, RecommendationEngine
├── worker/        # WorkManager (synchronizace, doporučení)
├── player/        # Media3 přehrávač
├── ui/            # navigation, components, theme, obrazovky po featurách
└── di/            # Hilt moduly
```

## Technologie

Kotlin, Jetpack Compose, Material 3 (dynamic color, tmavý režim), Navigation Compose (type-safe routes), Hilt, Coroutines + Flow.
Další knihovny (Retrofit, Room, DataStore, WorkManager, Media3, Coil) přibývají v dalších fázích.

## Spuštění

Požadavky: JDK 17+ (doporučeno 21), Android SDK s platformou podle `compileSdk`.

```bash
./gradlew assembleDebug
```

APK najdeš v `app/build/outputs/apk/debug/`. Aplikaci lze také otevřít a spustit v Android Studiu na emulátoru.
