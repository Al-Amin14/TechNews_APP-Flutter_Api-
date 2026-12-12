# Tech News App

A **Flutter** app that shows the latest **technology news** from [NewsAPI](https://newsapi.org/). Browse tech headlines, search for a keyword or phrase, and open the full story in your browser.

## Features

- Latest technology news from NewsAPI
- Search news by keyword or phrase
- News cards with image, title and publish time
- Tap a card to open a bottom sheet with the image, title and description
- "Read more" link that opens the full article in the browser (`url_launcher`)
- Cached network images for smooth scrolling
- Custom dark theme with Google Fonts

## Tech Stack

- Flutter / Dart (SDK >= 3.4.3)
- [`http`](https://pub.dev/packages/http): API requests
- [`cached_network_image`](https://pub.dev/packages/cached_network_image): image caching
- [`url_launcher`](https://pub.dev/packages/url_launcher): open articles
- [`google_fonts`](https://pub.dev/packages/google_fonts): typography
- NewsAPI `/v2/everything` endpoint

## Project Structure

```
lib/
├── bacnend/
│   └── fetching.dart        # Fetches news from NewsAPI
├── components/
│   ├── appbar.dart          # Custom app bar
│   ├── Search_bar.dart      # Search input
│   ├── newsbox.dart         # News card
│   ├── bottom_sheet.dart    # Article detail sheet
│   └── components.dart      # Shared widgets
├── pages/
│   └── home.dart            # Home screen
├── utils/
│   ├── colors.dart          # App colors
│   ├── constant.dart        # Placeholder image URL
│   ├── keys.dart            # NewsAPI key
│   └── text.dart            # Text styles
└── main.dart
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- An emulator or a physical device
- A free API key from [newsapi.org](https://newsapi.org/register)

### Installation

```bash
git clone https://github.com/Al-Amin14/TechNews_APP-Flutter_Api-.git
cd TechNews_APP-Flutter_Api-
flutter pub get
```

### Run with your API key

The key is passed at build time, so it's never stored in the code:

```bash
flutter run --dart-define=NEWS_API_KEY=your_newsapi_key
```

For a release build:

```bash
flutter build apk --dart-define=NEWS_API_KEY=your_newsapi_key
```

> Note: NewsAPI's free plan only allows requests from `localhost` on the web, so run the app on Android or iOS.
