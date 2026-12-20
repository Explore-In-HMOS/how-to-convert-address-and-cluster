# How to Convert Coordinates to Address with Map Kit and Handle Map Cluster Events

HarmonyOS smart watch codelab with two Map Kit features. The first page takes a latitude and longitude (typed or from presets Ağrı, İstanbul, Paris), calls `site.reverseGeocode` and lists the address line, the address components, nearby POIs and AOIs. The second page ("Cluster demo") shows a `MapComponent` with 40 generated places in a `ClusterOverlay`, lists the places of a tapped cluster bubble and keeps a short log of map and cluster events. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | Target HarmonyOS 6.0.2(22), compatible 6.0.0(20) (`build-profile.json5`) |
| Kits | Map Kit (`site`, `map`, `mapCommon`, `MapComponent`), Ability Kit, Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.INTERNET` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Coordinate input, presets, result sections; hosts the `Navigation` stack (`pathStack`) |
| `entry/src/main/ets/pages/ClusterPage.ets` | `NavDestination` with the map, cluster overlay, event listeners and their cleanup |
| `entry/src/main/ets/model/ReverseGeocodeService.ets` | `reverseGeocode()` request, flattening of `AddressComponent`, POI/AOI mapping, error code messages |
| `entry/src/main/resources/base/profile/route_map.json` | Route `ClusterPage` -> `ClusterPageBuilder` |

## Before it runs

- Map Kit needs an AppGallery Connect project: the bundle name `com.hmosdemos.wearable.how_to_convert_address_and_cluster` registered with Map Kit enabled, the signing certificate fingerprint added, and the app's `client_id` in `module.json5` metadata (none is present in the repo). Sign with that profile, or the calls fail with 1002600003/1002600004 (mapped to readable messages in `describeError`).
- The watch needs internet access; map tiles and geocoding come from the Map Kit server.

## Gotchas

- `reverseGeocode` sets `isExtension: true` (POIs) and `isNearbyAoi: true` (AOIs), radius 1000 m, language `en`, sorted by distance.
- The city name can land in `adminLevel1`, `adminLevel2`, `locality` or the nested `city.cityName`, so those rows are always shown, with `(empty)` when missing.
- `Index.query()` drops stale responses with a request counter; keep it if you add more triggers.
- `ClusterPage.aboutToDisappear` removes every `on(...)` listener and the overlay; mirror any new listener there. Camera events go to hilog only, tap events also to the on-screen log (last 4).

## Build and run

1. Open the repository root in DevEco Studio 6.0.2 or later (target API 22).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Map Kit needs a manual signature whose fingerprint is registered in AGC; an automatic debug signature works only if its fingerprint is added there too.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Never commit `agconnect-services.json`, client secrets or signing material (`*.p12`, `*.cer`, `*.p7b`).
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
