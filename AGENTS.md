# OnlineFM Radio

Smart wearable (HarmonyOS watch) internet radio player. A landing page opens a hard-coded station list; the player page has play/pause, previous/next and volume buttons on top of a Media Kit `AVPlayer` that streams the station URL over HTTP. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | `compatibleSdkVersion` 5.1.0(18), no `targetSdkVersion` (`build-profile.json5`) |
| Kits | Media Kit (`media.AVPlayer`), Audio Kit (`audio.StreamUsage`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Landing page, hosts the `Navigation` stack |
| `pages/StationsListPage.ets` | Station list; pushes `PlayerPage` with `{ stationId: string }` |
| `pages/PlayerPage.ets` | Player controls; reads the station id in `onReady` |
| `services/AudioService.ets` | Static service holding the player, current station index and volume; loads, toggles, stops and releases the stream |
| `common/constants/stations.ets` | `DEFAULT_STATIONS`: 12 entries, ids 7-12 repeat the streams of ids 1-6 |
| `viewmodel/StationViewModel.ets`, `model/StationModel.ets` | Station lookup and the station type |
| `common/components/` | `ActionIcon`, `BackButton` |
| `entry/src/main/resources/base/profile/route_map.json` | Routes `StationsListPage` and `PlayerPage` |

## How playback works

- `AudioService.load()` releases the old player, creates a new one and sets `url`. The `stateChange` callback then drives it: `initialized` calls `prepare()`, `prepared` calls `play()`.
- `load()` returns before playback starts, so `getPlayingState()` read right after it is still `false`.
- Station URLs have no scheme; `load()` prefixes `http://` unless one is present.
- There is no background task or AVSession, and no page calls `AudioService.release()`.

## Known gaps in the code

- `StationsListPage` passes an object with a string id, but `PlayerPage` reads the param as a `number`, so the lookup finds no station and selecting one does not load it. Previous/next do load a station.
- `AudioService.setVolume()` only stores the value. `PlayerPage` also creates its own `AVPlayer`, which never plays; the volume buttons do not reach the playing instance.
- `BackButton` pushes `pages/StationsListPage`, which is not a name in `route_map.json`.

## Before it runs

- The watch needs internet access. The stations are third-party streams that can go offline; edit `stations.ets` to replace them.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep player access inside `AudioService`; pages should not create players.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
