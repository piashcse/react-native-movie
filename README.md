# React Native Movie 🚀

[![React Native](https://img.shields.io/badge/React%20Native-v0.89.1-green.svg)](https://reactnative.dev/)
[![React](https://img.shields.io/badge/React-19.3.1-61DAFB?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0.3-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Redux](https://img.shields.io/badge/Redux-5.0.1-764ABC?logo=redux)](https://redux.js.org/)
[![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-v2.16.0-00BFFF?logo=redux)](https://redux-toolkit.js.org/)
[![Zustand](https://img.shields.io/badge/Zustand-v5.1.0-FF0099?logo=react)](https://github.com/pmndrs/zustand)
![badge-Android](https://img.shields.io/badge/Platform-Android-brightgreen)
![badge-iOS](https://img.shields.io/badge/Platform-iOS-lightgray)
[![GitHub license](https://img.shields.io/badge/license-Apache%20License%202.0-blue.svg?style=flat)](https://www.apache.org/licenses/LICENSE-2.0)
<a href="https://github.com/piashcse"><img alt="License" src="https://img.shields.io/static/v1?label=GitHub&message=piashcse&color=C51162"/></a>

React Native Movie App 🎬 - A cross-platform React Native app for exploring [The Movie DB](https://www.themoviedb.org) using RTK Query and Redux Toolkit for optimized state and API management. Built with **React Native 0.89**, **React 19**, and the **New Architecture** enabled.<br>

<p align="center">
  <img width="30%" height="50%" src="https://github.com/piashcse/react-native-movie/blob/main/screenshots/1730741954753_100.PNG" />
  <img width="30%" height="50%" src="https://github.com/piashcse/react-native-movie/blob/main/screenshots/1730741946121_100.PNG" />
  <img width="30%" height="50%" src="https://github.com/piashcse/react-native-movie/blob/main/screenshots/1730741936047_100.PNG" />
  <img width="30%" height="50%" src="https://github.com/piashcse/react-native-movie/blob/main/screenshots/1730741920629_100.PNG" />
  <img width="30%" height="50%" src="https://github.com/piashcse/react-native-movie/blob/main/screenshots/1730741927781_100.PNG" />
  <img width="30%" height="50%" src="https://github.com/piashcse/react-native-movie/blob/main/screenshots/1730741964832_100.PNG" />
</p>

## ✨ Main Features

### 🎬 Movies

- 📃 Browse Movie List
- 🔍 Search Movies
- 📖 View Movie Details
- 🎯 Discover Recommended Movies
- ❤️ Save Favorite Movies (Local Storage)

### 📺 TV Series

- 📃 Browse TV Series List
- 🔍 Search TV Series
- 📖 View TV Series Details
- 🎯 Discover Recommended TV Series
- ❤️ Save Favorite TV Series (Local Storage)

### 🌟 Celebrities

- 👑 Popular Celebrities
- 🔥 Trending Celebrities
- 🔍 Search Celebrities
- 🎤 Artist Detail

### ⚡ App Experience

- 📚 Seamless Pagination with _RTK Query_
- 🧭 Smooth Bottom Navigation
- 📡 Network Connection Awareness with SnackBar

## Project Structure

```text
src/
├── assets/
│   └── placeholder.jpeg
├── components/
│   ├── alert-dialog/           # Confirmation dialog
│   ├── api-error-snackbar/     # Global API error feedback
│   ├── error-boundary/         # App-level error boundary
│   ├── favorite/               # Favorite card
│   ├── media/                  # PosterImage, MediaPosterCard, CelebrityCard, PaginatedMediaList
│   ├── search/                 # Debounced dynamic search
│   └── see-more/               # Expandable text
├── config/
│   └── env.ts                  # Typed environment configuration
├── constant/
│   ├── appColors.ts
│   └── appConstants.ts
├── hooks/
│   ├── __tests__/
│   ├── useDebouncedValue.ts
│   └── usePaginatedQuery.ts    # Shared pagination, dedupe, retry, refresh
├── localization/
│   ├── locale-json/
│   │   ├── bn.json
│   │   └── en.json
│   └── i18nLocale.ts
├── navigation/
│   ├── AppNavigation.Style.ts
│   └── AppNavigation.tsx       # Fully typed navigators
├── screens/
│   ├── artist-detail/
│   ├── celebrity/
│   │   ├── popular/
│   │   └── trending/
│   ├── favorite/
│   │   ├── movie/
│   │   └── tvseries/
│   ├── media-detail/           # Shared movie/TV detail screen
│   ├── movie/
│   │   ├── movie-detail/
│   │   ├── nowplaying/
│   │   ├── popular/
│   │   ├── toprated/
│   │   └── upcoming/
│   └── tvseries/
│       ├── airing_today/
│       ├── on_the_air/
│       ├── popular/
│       ├── top_rated/
│       └── tvseries-detail/
├── service/
│   ├── axiosInstance.ts        # Timeout + redacted dev logging
│   ├── baseQuery.ts
│   └── rtk-query/
│       └── rtkQuery.ts
├── store/
│   ├── apiErrorMiddleware.ts
│   ├── hooks.ts                # Typed Redux hooks
│   ├── store.ts
│   └── zustand/
│       ├── apiErrorStore.ts
│       ├── favoriteStore.ts    # Minimal persisted favorites
│       └── mmkv.ts
├── styles/
│   └── screenStyles.ts
├── types/
│   ├── api.ts
│   ├── env.d.ts
│   ├── favorite.ts
│   ├── navigation/
│   └── response/
└── utils/
    ├── __tests__/
    ├── error.ts
    ├── image.ts
    └── networkConnection.tsx
```

## Architecture

- RTK Query-Based Architecture (RTK Query - Hooks - reducer)
- Redux

<p float="left"> 
  <a href='https://redux-toolkit.js.org/rtk-query/overview'>
  <img src='https://redux-toolkit.js.org/img/redux-logo-landscape.png' height='50' alt='RTK Query Logo' aria-label='redux-toolkit.js.org/rtk-query' />
</a>
</p>

## Built With 🛠

- [React Native 0.89](https://reactnative.dev/) - React Native brings React's declarative UI framework to iOS and Android. This project uses the New Architecture with TurboModules and Fabric.
- [React 19](https://react.dev/) - The library for web and native user interfaces.
- [TypeScript 6](https://www.typescriptlang.org/) - Strongly typed JavaScript for safer, more maintainable code.
- [RTK Query](https://redux-toolkit.js.org/rtk-query/overview) - RTK Query is a powerful data fetching and caching tool. It is designed to simplify common cases for loading data in a web application, eliminating the need to hand-write data fetching & caching logic yourself.
- [Axios](https://axios-http.com/) - Axios is a simple promise based HTTP client for the browser and node.js. Axios provides a simple to use library in a small package with a very extensible interface.
- [Redux Toolkit](https://redux-toolkit.js.org/) - The official, opinionated, batteries-included toolset for efficient Redux development.
- [Redux](https://redux.js.org/) - Redux is an open-source JavaScript library for managing and centralizing application state. It is most commonly used with libraries such as React or Angular for building user interfaces.
- [React Navigation 7](https://reactnavigation.org/) - Routing and navigation for your React Native apps.
- [Zustand](https://zustand-demo.pmnd.rs/) - A small, fast and scalable bearbones state-management solution using simplified flux principles. Has a comfy API based on hooks, isn't boilerplatey or opinionated.
- [react-native-mmkv](https://github.com/mrousavy/react-native-mmkv) - ⚡️ The fastest key/value storage for React Native. ~30x faster than AsyncStorage!
- [FlashList](https://shopify.github.io/flash-list/) - A high-performance list component for React Native, built by Shopify. It provides better performance than FlatList by optimizing rendering for large datasets.
- [React Native Reanimated 4](https://docs.swmansion.com/react-native-reanimated/) - Smooth animations and gestures powered by Worklets.
- [i18next](https://www.i18next.com/) - Internationalization with English and Bengali translations.

## Requirements

- [Node.js](https://nodejs.org/) **>= 22.13.0** (required by React Native 0.89)
- npm **>= 10**
- [CocoaPods](https://cocoapods.org/) for iOS
- [Xcode](https://developer.apple.com/xcode/) 16+ for iOS
- [Android Studio](https://developer.android.com/studio) with **Android SDK 37**, **Build Tools 37**, and **JDK 17** for Android
- [Watchman](https://facebook.github.io/watchman/) (recommended for Metro)

## How to run

1. Clone the repository:

```bash
git clone git@github.com:piashcse/react-native-movie.git
cd react-native-movie
```

2. Create your local environment file and add a TMDB API key:

```bash
cp .env.example .env
```

```ini
TMDB_API_KEY=your_tmdb_api_key_here
TMDB_BASE_URL=https://api.themoviedb.org/3/
TMDB_IMAGE_BASE_URL=https://image.tmdb.org/t/p
```

> `.env` is git-ignored. Never commit real API keys.

3. Install JavaScript dependencies:

```bash
npm install
```

4. Install iOS pods (macOS only):

```bash
cd ios
pod install
cd ..
```

5. Start Metro:

```bash
npm start
```

6. Run the app on your preferred platform:

```bash
npm run ios
npm run android
```

## Available Scripts

| Command                    | Description                                 |
| -------------------------- | ------------------------------------------- |
| `npm start`                | Start the Metro bundler                     |
| `npm run start:clean`      | Start Metro with a reset transform cache    |
| `npm run clean`            | Clear Watchman and Metro caches             |
| `npm run ios`              | Build and run on the iOS simulator          |
| `npm run android`          | Build and run on an Android emulator/device |
| `npm test`                 | Run Jest tests                              |
| `npm run test:ci`          | Run tests with coverage                     |
| `npm run typecheck`        | Type-check the project with TypeScript      |
| `npm run lint`             | Run ESLint                                  |
| `npm run lintFixAll`       | Auto-fix ESLint issues                      |
| `npm run prettierFixAll`   | Format files with Prettier                  |
| `npm run fix:lintPrettier` | Run Prettier and ESLint fixes together      |

CI runs `typecheck`, `lint`, and tests through `.github/workflows/ci.yml`.

## Troubleshooting

If Metro reports that it cannot resolve a newly added module such as `src/config/env.ts`, the running watcher has a stale cache. Stop Metro and restart cleanly:

```bash
npm run clean
npm run start:clean
```

Then rebuild the app (`npm run ios` or `npm run android`).

## React Native 0.89 Notes

- New Architecture is enabled (`newArchEnabled=true`).
- iOS uses the `SceneDelegate` lifecycle and requires `pod install` after dependency changes.
- Android uses **compileSdk/targetSdk/buildTools 37**, **NDK 28.2.13676358**, **Kotlin 2.3.21**, and **Gradle 9.4.1**.
- A minimum of **Node.js 22.13.0** is required.

## 👨 Developed By

<a href="https://twitter.com/piashcse" target="_blank">
  <img src="https://avatars.githubusercontent.com/piashcse" width="80" align="left">
</a>

**Mehedi Hassan Piash**

[![Twitter](https://img.shields.io/badge/-Twitter-1DA1F2?logo=x&logoColor=white&style=for-the-badge)](https://twitter.com/piashcse)
[![Medium](https://img.shields.io/badge/-Medium-00AB6C?logo=medium&logoColor=white&style=for-the-badge)](https://medium.com/@piashcse)
[![Linkedin](https://img.shields.io/badge/-LinkedIn-0077B5?logo=linkedin&logoColor=white&style=for-the-badge)](https://www.linkedin.com/in/piashcse/)
[![Web](https://img.shields.io/badge/-Web-0073E6?logo=appveyor&logoColor=white&style=for-the-badge)](https://piashcse.github.io/)
[![Blog](https://img.shields.io/badge/-Blog-0077B5?logo=readme&logoColor=white&style=for-the-badge)](https://piashcse.blogspot.com)

# License

```
Copyright 2023 piashcse (Mehedi Hassan Piash)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
