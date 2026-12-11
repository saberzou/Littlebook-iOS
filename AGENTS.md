# Littlebook iOS

Daily curated book, quote, wallpaper, and AI podcast app. Native SwiftUI, no external dependencies. Mirrors the web app at saberzou.github.io/Littlebook.

## Build & Run

- Open `Littlebook.xcodeproj` in Xcode 15+
- iOS 17.0+ deployment target
- Two targets: **Littlebook** (app) and **LittlebookWidget** (extension)
- No CocoaPods, no SPM — Apple frameworks only
- Metal shader requires Metal Toolchain installed in Xcode

## Architecture

MVVM-style with SwiftUI. Services are `ObservableObject`s created as `@StateObject` in `LittlebookApp.swift` and injected via `.environmentObject()`.

```
Littlebook/
  Models/DailyContent.swift      — All data models (DailyContent, Book, Quote, Wallpaper, Podcast)
  Services/
    ContentStore.swift            — Main state: fetch, merge, cache content from 3 remote feeds
    PodcastPlayer.swift           — AVPlayer streaming + lock screen + remote commands
    NotificationManager.swift     — Daily quote push notifications (30-day schedule)
    FavoritesManager.swift        — Persisted favorites (quotes, books, wallpapers)
    SharedDataManager.swift       — App Group bridge for widget data sharing
    ThemeManager.swift            — Light/dark toggle
    BookMotionManager.swift       — Gyroscope input for 3D book tilt
  Views/
    MainTabView.swift             — Root: 3 tabs (Book / Quote / Listen), calendar strip, settings
    BookPageView.swift            — Book detail with 3D cover
    QuotePageView.swift           — Daily quote display
    PodcastPageView.swift         — Full podcast player (seek, speed, transcript)
    CalendarStripView.swift       — Horizontal date picker with access control
    CountdownOverlayView.swift    — Timer overlay for unreleased content
    ...
  Shaders/BookShaders.metal       — GPU specular shader for 3D book cover
LittlebookWidget/
  LittlebookWidget.swift          — Quote widget (small/medium/large), timeline provider
daily-data.json                   — Bundled content fallback
```

## Data Flow

Content loads from 3 sources in parallel (first success per date wins):
1. **Website feed** (priority): `saberzou.github.io/Littlebook/data.js` — parsed via JavaScriptCore
2. **GitHub raw** (fallback): raw.githubusercontent.com repo `data.js`
3. **Bundled JSON** (offline): `daily-data.json` in app bundle

Merged results save to App Group container (`group.com.saberzou.littlebook`) so the widget can read them.

## Key Patterns

- **Content access policy**: Free tier = 5 days history + today + 1 day preview. Premium stubs exist but aren't wired.
- **Book covers**: Fetched by ISBN from Open Library, fallback to Google Books API. Cached in `ContentStore.coverCache`.
- **ISBN-13 → ISBN-10 conversion**: Implemented in ContentStore for Open Library compatibility.
- **JavaScript feed parsing**: `data.js` exports `const dailyData = [...]` — not pure JSON. Parsed with JSContext.
- **Podcast pre-seeded duration**: Duration comes from JSON so the progress bar renders before AVPlayer reports.
- **Liquid Glass buttons**: iOS 26+ native glass morphism with fallback to `UIVisualEffect` material.

## Adding Daily Content

Each entry in `daily-data.json` / `data.js`:
```json
{
  "date": "2026-04-07",
  "book": { "isbn": "...", "title": "...", "author": "...", "category": "...", "desc": "..." },
  "wallpaper": { "id": "...", "imgBase": "https://images.unsplash.com/...", "user": "...", "userUrl": "..." },
  "quote": { "text": "...", "source": "..." },
  "podcast": { "audioURL": "https://...", "duration": 180, "script": "...", "teaser": "..." }
}
```

The `podcast` field is optional (older entries don't have it).

## Colors

- Accent: `#F8705E` (coral)
- App background: `#FCFBF8` (cream)
- Text primary: `#201814` (dark brown)
- Text secondary: `#A99D90`, `#8D8175` (taupe)
- Widget background: `#1a1a1a` → `#2d2d2d` gradient

## Commit Style

Imperative, feature-driven: `Add daily entry: Title by Author (date)`, `Add feature X`, `Fix bug Y`. No conventional commits prefix required.
