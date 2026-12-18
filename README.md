# Tigre Made App

<img src="./assets/logo.png" alt="Saco Cheio" width="300" align="right" />

An **unofficial podcast client for _Desinformação_**, the show produced by Saco Cheio TV — built with React Native, Expo and TypeScript.

Users sign in with their Saco Cheio account, pick which podcasts from the network they want in their library, and listen to episodes in a custom player with a persistent mini player across the app.

`Status` **archived** · `Platform` Android (native project checked in) + iOS via Expo · `Stack` React Native 0.72 · Expo SDK 49 · TypeScript 5.1 (strict) · `~2.4k` lines of TS/TSX

> [!NOTE]
> **This project is archived on purpose.** It was written in 2023 as a personal, unofficial client for _Desinformação_. When the podcast was discontinued, the app was deprecated along with it: there was nothing left to listen to. The code is published as-is as a record of the work, not as a maintained product. See [Status](#status) for what still works and what doesn't.

---

## Table of contents

- [The idea](#the-idea)
- [Screens](#screens)
- [Features](#features)
- [Architecture](#architecture)
- [How a podcast gets into the library](#how-a-podcast-gets-into-the-library)
- [Implementation notes](#implementation-notes)
- [Tech stack](#tech-stack)
- [Running it locally](#running-it-locally)
- [Project structure](#project-structure)
- [Data model & local storage](#data-model--local-storage)
- [Known limitations](#known-limitations)
- [What I'd do differently today](#what-id-do-differently-today)
- [Status](#status)
- [Credits & disclaimer](#credits--disclaimer)

---

## The idea

_Desinformação_ published its episodes as a plain RSS feed, like almost every podcast. That means the show's identity lived inside whatever generic podcast app a listener happened to use — buried between unrelated subscriptions, with none of the network's own branding or catalogue around it.

Tigre Made App was an attempt to give the show a dedicated home:

- **One login, the network's catalogue.** Sign in with the Saco Cheio account you already had, and see every podcast the network publishes — not just one feed.
- **Choose your library instead of importing OPML.** Toggle a show on and the app fetches and parses its RSS feed on the spot, then keeps it in a local library that survives app restarts.
- **A player built for the show.** Cover art, episode metadata, ±15 s skip, a draggable seek bar, background playback, and a mini player that follows you through the tabs.

It was never a full-featured podcast app on purpose: no search, no recommendations, no sync across devices. The scope was "listen to _Desinformação_ (and its siblings) without leaving the ecosystem".

## Screens

| Screen | Where | What it does |
| --- | --- | --- |
| **Login** | Stack root when signed out | E-mail + password, validated against the Saco Cheio API. Shows the API's verdict as an inline error. |
| **Meus Podcasts** | Tab 1 | The user's library — cover, title, episode count, plus RSS and Telegram shortcuts per show. |
| **Atualizações** | Tab 2 | Timeline of new episodes (UI scaffold — see [limitations](#known-limitations)). |
| **Histórico** | Tab 3 | Recently played (same caveat). |
| **Podcasts** | Tab 4 | The network catalogue with a switch per show; enabling one fetches and parses its feed. |
| **Mais / Configurações** | Tab 5 | Account section with logout. |
| **PodcastScreen** | Stack | Show header (cover, hosts, episode count, description) and the episode list. The nav bar morphs from transparent "Voltar para Meus Podcasts" to the show's title as you scroll. |
| **Player** | Stack | Full-screen playback: artwork, episode title, show name, publish date, seek bar and transport controls. |

> No screenshots are committed to this repository. Add yours to `docs/screenshots/` and uncomment the table below.
>
> <!--
> | Library | Catalogue | Podcast | Player |
> | --- | --- | --- | --- |
> | ![](docs/screenshots/library.png) | ![](docs/screenshots/catalogue.png) | ![](docs/screenshots/podcast.png) | ![](docs/screenshots/player.png) |
> -->

## Features

**Authentication**
- HTTP Basic sign-in against the Saco Cheio API, credentials base64-encoded client-side.
- Silent session restore on cold start: the stored token is re-validated before the app decides between `Login` and `Home`.
- Logout drops the token from storage and returns to the login screen.

**Library**
- Catalogue fetched from Firestore on first run and cached locally, so later launches don't hit the network for it.
- Switching a show on fetches its feed and parses it; switching it off removes it from the library.
- Active shows float to the top of the catalogue list.
- Library persisted to `AsyncStorage` and reloaded on launch.

**Playback**
- `expo-av` sound created lazily the first time an episode is played, then reused — switching episodes unloads the previous one first.
- Custom seek bar with live current-time/duration readouts.
- ±15 s skip forward and back.
- Persistent mini player above the tab bar with artwork, play/pause and progress; hidden entirely until a sound exists.
- Audio session configured for background playback, playing in silent mode on iOS, and ducking other apps.

**Interface**
- Inter + Poppins loaded through `expo-font`, with the splash screen held until fonts are ready (no flash of unstyled text).
- Dark theme built around `#0E0E0E` with a single `#FFC739` accent.
- Full-screen loading overlays for feed fetching and audio buffering.
- Type-safe navigation: the stack's param list is exported and reused by every screen and card that navigates.

## Architecture

Three React contexts do the heavy lifting; screens stay presentational.

```
NavigationContainer
├── Login                                  (signed out — e-mail + password → Basic token)
└── Home                                   (bottom tabs)
    ├── Meus Podcasts                      library ── Card ──► PodcastScreen ── EpisodeCard
    ├── Atualizações                       placeholder timeline
    ├── Histórico                          placeholder timeline
    ├── Podcasts                           catalogue ── SourceCard switch ──► fetch + parse feed
    └── Mais                               account / logout

Providers wrapping all of it
├── AuthProvider     credentials + token ──────────────► AsyncStorage `token`
├── DataProvider     catalogue ──► Firestore `podcasts`, cached ──► AsyncStorage `podcastsource`
│                    library   ────────────────────────► AsyncStorage `mypodcasts`
└── PlayerProvider   Audio.Sound + position/duration ──► expo-av `Audio.Sound`
                     shared by Player and MiniPlayer
```

`Menu.tsx` and an empty `Notification.tsx` are leftovers from the planning stage and are not wired into the app.

## How a podcast gets into the library

1. `DataProvider` loads the catalogue — `podcasts` collection in Firestore, mapped to `{ id, name, rss, image, isActive }` — and caches it in `AsyncStorage` under `podcastsource`.
2. The user flips a `SourceCard` switch. `SourceCard` calls `getPodcastData(rss, token)`.
3. `services/api.ts` requests the feed with the user's `Authorization: Basic …` header, then hands the XML to `react-native-rss-parser`.
4. Each `item` is normalised into an `EpisodeType`: title, joined author names, first enclosure URL, publish date, description. The feed itself becomes a `PodcastType` (title, description, `image.url`, copyright, first link).
5. The podcast is appended to the library and written to `AsyncStorage` under `mypodcasts`; the catalogue entry is marked `isActive` and re-sorted.
6. Tapping a card opens `PodcastScreen`; tapping an episode seeds `PlayerProvider` and pushes `Player`. `expo-av` streams the enclosure URL — there is no download step.

## Implementation notes

**RSS parsed on the client.** The API exposes feeds, not JSON models, so the app carries the normalisation logic itself. That kept the backend untouched (it wasn't mine) at the cost of the parsing quirks living in the app — missing authors, empty enclosures and inconsistent dates all had to be defended against in the mapper.

**One player context, two consumers.** `PlayerProvider` owns the `Audio.Sound` instance plus position, duration and progress geometry, so `Player` and `MiniPlayer` never duplicate playback state and the mini player can appear over any tab without remounting the sound.

**A seek bar without a library.** `expo-av` doesn't ship a slider, so the bar is a `View` measured with `measure()`, plus a 1 s interval that advances a dot by `barWidth / durationInSeconds` and pauses the sound when it reaches the end. Dragging uses a `PanResponder` that maps horizontal movement to `setPositionAsync`. It works, it's lightweight, and it's the part I'd most want to replace with a proper slider today.

**Offline-tolerant by accident, kept on purpose.** The catalogue only reaches Firestore on a cache miss, and the library is always read from `AsyncStorage`. Once a feed had been parsed, the app opened with content even without network for the catalogue.

**Session restore before first paint.** `isLogged` starts `false`, so the app resolves the stored token before choosing a root screen — no login flash on launch.

**Design system in styles.** Colours, radii and font families are repeated as constants inside `StyleSheet.create` objects rather than a theme file. Fine at this size (16 components, 10 screens), wrong at the next one.

## Tech stack

| Layer | Choice |
| --- | --- |
| Runtime | React Native 0.72.3, React 18.2, Expo SDK 49 |
| Language | TypeScript 5.1 (`strict: true`) |
| Navigation | `@react-navigation/native` 6 — native stack + bottom tabs |
| Auth | HTTP Basic (base64) against the Saco Cheio API; token in `@react-native-async-storage/async-storage` |
| Catalogue | Firebase Firestore (`firebase` 10) |
| Networking | `axios` |
| Feeds | `react-native-rss-parser` |
| Audio | `expo-av` (`Audio.Sound`, background session, ducking) |
| Local persistence | `AsyncStorage` |
| UI | `@expo/vector-icons`, `expo-font` (Inter, Poppins), `expo-splash-screen` |
| Build | Expo prebuild — Android native project checked in (`com.devalmagno.tigremadeapp`, versionCode 1, v1.0.0) |

## Running it locally

```bash
git clone git@github.com:shiazinho/tigremadeapp.git
cd tigremadeapp
npm install
```

Create `.env` in the project root — Expo picks up `EXPO_PUBLIC_*` variables automatically:

```dotenv
EXPO_PUBLIC_FIREBASE_APIKEY=your_firebase_web_api_key
```

Then:

```bash
npx expo start        # Metro + QR code for Expo Go
npm run android       # native build on an emulator or device
npm run ios           # same for iOS
```

**Expect the login to fail.** The authentication endpoint (`apisacocheiotv.herokuapp.com`) is no longer serving — it returns `404` — so `handlerAuth` always resolves to `false` and the app stops at the login screen. Rendering the rest of the UI would require mocking `handlerAuth`, `getPodcast`, and the Firestore `podcasts` collection.

## Project structure

```
├── App.tsx                     # fonts, splash, navigation container, auth provider
├── src/
│   ├── Router.tsx              # stack: Login | Home | PodcastScreen | Player
│   ├── contexts/
│   │   ├── AuthContext.tsx     # credentials, token, session restore, logout
│   │   ├── DataContext.tsx     # catalogue, library, feed fetching, persistence
│   │   └── PlayerContext.tsx   # Audio.Sound instance, position, seek geometry
│   ├── screens/
│   │   ├── Login.tsx
│   │   ├── Home.tsx            # bottom tab navigator
│   │   ├── MyPodcasts.tsx      # library
│   │   ├── Podcast.tsx         # catalogue with toggles
│   │   ├── PodcastScreen.tsx   # show header + episodes
│   │   ├── Player.tsx          # full-screen player
│   │   ├── Update.tsx / History.tsx / Settings.tsx
│   │   └── Menu.tsx            # unused
│   ├── components/             # Card, SourceCard, EpisodeCard, MiniPlayer,
│   │                           # AudioPlayer, Header, Title, Loading, …
│   ├── services/api.ts         # auth probe + RSS fetch/parse
│   ├── db/firebaseConfig.ts    # Firestore client
│   └── types/                  # PodcastType, EpisodeType, PodcastSourceType
├── assets/                     # logo, splash, fonts, icons
└── android/                    # Expo prebuild output
```

## Data model & local storage

```ts
interface PodcastSourceType {   // a catalogue entry (Firestore -> cache)
  id: string; name: string; rss: string; image: string; isActive: boolean;
}

interface PodcastType {         // a parsed feed, i.e. a library item
  title: string; rss: string; image: string;
  description: string; copyright: string;
  episodes: EpisodeType[];
}

interface EpisodeType {
  title: string; creator: string; url: string;
  pubDate: string; content: string;
}
```

Firestore document shape expected by the app — `podcasts/{autoId}`: `{ name: string, rss: string, image: string }`.

| `AsyncStorage` key | Contents |
| --- | --- |
| `token` | base64-encoded `email:password` used as the Basic credential |
| `podcastsource` | cached catalogue, with each entry's `isActive` flag |
| `mypodcasts` | the parsed library — full podcast objects, episodes included |

## Known limitations

Documented honestly rather than hidden, since the project is frozen:

- **Nothing can be listened to anymore.** The auth endpoint returns `404`, so no session is ever established and no feed is ever fetched.
- **`Atualizações` and `Histórico` are static mockups.** They render a hardcoded "Tarja Preta FM — #52" card with a demo avatar. The tabs, the layout and the copy exist; the data layer behind them doesn't.
- **No offline downloads.** The download/chevron icon on episode cards is decorative — episodes stream from their enclosure URLs.
- **The seek bar is approximate.** Position advances on a 1 s timer from a measured width, drag maps absolute screen X (not bar-relative), and the initial duration placeholder is hardcoded to `10:00` until the sound reports its own.
- **Credentials are stored in the clear.** `AsyncStorage` holds the base64 of `email:password`, and Basic auth means the token is fully replayable. This should be a short-lived token in a secure keystore.
- **Firebase project identifiers are committed.** Only the API key comes from the environment; the rest of the web config is hardcoded in `src/db/firebaseConfig.ts`.
- **No tests, no CI, no lint config.** Only `tsc` via Expo's type checking.
- **Dead ends left in place:** unused `notifee` dependency (notifications were planned), empty `Notification.tsx`, unused `Menu.tsx`, a few `console.log` calls, and a `catch (err) { console.error }` in `getPodcast` that swallows the error and returns `undefined` — the caller then just logs `"An error ocurred"`.
- **Android is the only native project in the repo.** iOS runs through the same Expo code but was never prebuilt here.

## What I'd do differently today

- **Normalise feeds server-side.** A small function or proxy that turns any feed into the same JSON the app expects would remove XML handling, per-feed quirks and retry logic from the device.
- **Replace the hand-rolled slider and timer** with a maintained seek component and derive progress from `expo-av`'s status callbacks instead of a `setInterval` racing the sound.
- **Model the player as a reducer/state machine** rather than a dozen `useState` calls that must agree with each other.
- **Real auth**: a token with an expiry, refresh, and `expo-secure-store` instead of Basic credentials in `AsyncStorage`.
- **A theme module** for colours, spacing and type scale.
- **Finish what was started**: notifications for new episodes and offline downloads, both of which the UI already hints at.
- **Tests around the risky part** — the RSS mapper — since it's the one piece that had to absorb every source's irregularities.

## Status

| | |
| --- | --- |
| **Development** | July – September 2023 (last commit `e2f5061`, Sep 12 2023) |
| **Version** | 1.0.0 (`versionCode 1`) |
| **Dependency health** | Expo SDK 49 / React Native 0.72 — several releases behind current, no security maintenance |
| **Runtime today** | Login unreachable (API `404`), so the app can't get past the first screen without mocks |
| **Why it's frozen** | The podcast was discontinued; the client outlived its reason to exist |

The repository stays public as a sample of the architecture (three contexts, typed navigation, custom audio UI) rather than as something to install.

## Credits & disclaimer

Built by [@shiazinho](https://github.com/shiazinho). The visual language borrows the show's dark-and-yellow identity.

- This is an **unofficial** project and was never affiliated with, endorsed by, or supported by Saco Cheio TV or the _Desinformação_ team. "Saco Cheio", "Desinformação" and all related artwork belong to their respective owners; the logo in `assets/` is included only as part of the original app.
- Audio is streamed from the URLs published in each podcast's own RSS feed — the app hosts and redistributes nothing.
- No license file is included. The code is published for reading and reference; if you want to reuse a piece of it, open an issue.
