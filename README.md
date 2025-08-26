# Movie Basket

A feature-rich Flutter movie application that allows users to browse, search, and manage movies and TV shows with a beautiful dark theme.


# Setup and run on simulator IOS - entry to project folder
```bash
    flutter pub get
    cd ios
    pod install
    cd ..
    flutter run
```

## Features

- 🎬 Browse trending, popular, and upcoming movies
- 📺 Discover TV shows and their details
- 🔍 Advanced search for both movies and TV shows
- ❤️ Add movies to favorites
- ⏰ Schedule movie reminders
- 🎭 Browse by genres and categories
- 🔔 Push notifications for upcoming releases
- 📱 Responsive design for all screen sizes
- 🌓 Dark theme support
- 📊 User statistics and watch history
- 🔐 Privacy-focused with proper permission handling

## Prerequisites

- Flutter SDK (latest stable version)
- Dart SDK (latest stable version)
- Xcode (for iOS development)
- Android Studio (for Android development)
- TMDB API key
- AdMob App ID and Ad Unit IDs

## iOS Setup

### 1. Clone the repository
```bash
git clone [https://github.com/tarikmsr/movie_basket.git](https://github.com/tarikmsr/movie_basket.git)
cd movie_basket
```
2. Install dependencies
```bash
flutter pub get
```
Configure iOS project
* Open the iOS project in Xcode:
* open ios/Runner.xcworkspace
* Set up the bundle identifier:
* Select the Runner project in the Project Navigator
* Select the Runner target
* Update the Bundle Identifier to your unique identifier (e.g., com.yourcompany.moviebasket)
* Set up signing & capabilities:
* Go to the "Signing & Capabilities" tab
* Select your team
* Enable "Push Notifications" capability
* Add "Background Modes" capability and check "Remote notifications"
* Set iOS deployment target to 14.0 or higher
4. Configure environment variables
Create a .env file in the root of your project:
```bash
    TMDB_API_KEY=your_tmdb_api_key
    ADMOB_APP_ID=your_admob_app_id
    ADMOB_BANNER_ID=your_admob_banner_id
    ADMOB_INTERSTITIAL_ID=your_admob_interstitial_id
```
5. Install CocoaPods dependencies

```bash
    cd ios
    pod install
    cd ..
```
6. Run the app
```bash
flutter run
```
# Android Setup
1. Configure Android project
    Open the Android project in Android Studio
    Update the applicationId in android/app/build.gradle
    Set minSdkVersion to 21 or higher
    Set targetSdkVersion to 33 or higher

# Features Implementation Details
* Search
  * Search for both movies and TV shows
  * Real-time search suggestions
  * Toggle between movie and TV show search
  * Notifications
  * Local notifications for upcoming releases
  * Permission handling for notifications
  * Background updates
  * Ads Integration
  * Banner ads with proper lifecycle management
  * Interstitial ads at strategic points
  * Ad-free experience for premium users
  * State Management
  * Provider for state management
  * Efficient data caching
  * Offline support for favorites and watchlist

# Project Structure
```
    lib/
    ├── core/
    │   ├── api/           # API clients (TMDB, YouTube)
    │   ├── config/        # App configuration and constants
    │   ├── models/        # Data models (Movie, TV Show, etc.)
    │   ├── services/      # Core services (storage, ads, notifications)
    │   ├── theme/         # App theming and styling
    │   ├── utils/         # Utilities and helpers
    │   └── widgets/       # Reusable widgets
    │
    └── features/         
        ├── home/          # Home feed with trending content
        ├── categories/    # Browse by categories and genres
        ├── movie_details/ # Movie details and info
        ├── tv_show_details/ # TV show details and seasons
        ├── search/        # Search functionality
        ├── favorites/     # User's favorite movies/shows
        ├── watch_later/   # Watchlist functionality
        └── settings/      # App settings and preferences
```
# Dependencies
    provider: State management
    dio: HTTP client
    hive: Local storage
    flutter_local_notifications: Local notifications
    url_launcher: Open external links
    youtube_player_flutter: YouTube video player
    cached_network_image: Image caching
    flutter_dotenv: Environment variables
    app_tracking_transparency: iOS tracking permission



# License
Distributed under the MIT License. See LICENSE for more information.
