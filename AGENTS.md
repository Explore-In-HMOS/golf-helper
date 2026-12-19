# Golf Helper

HarmonyOS smart watch golf course guide. The start page opens a "Trails" `ArcList` of six built-in holes; a hole shows its description, par and layout image, and "Map" opens a Map Kit page centred on the hole with the fairway drawn as a polygon, circles for tee and green, the distance from the user's position to the hole, and a compass needle driven by the rotation vector sensor. Hole data (coordinates of one real course) are hard-coded. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `routerMap` (`resources/base/profile/router_map.json`, builder functions per page) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `MapPolygon`, `MapCircle`, `map.calculateDistance`), Location Kit (`geoLocationManager.getCurrentLocation`), Sensor Service Kit (`sensor.SensorId.ROTATION_VECTOR`), ArkUI (`ArcList`, `ArcButton`), Basic Services Kit |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.ACCELEROMETER`; location is requested when the map page opens |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Entry page: title, course image, "Trails" button; hosts the `Navigation` |
| `pages/TrailList.ets`, `components/TrailListComponent.ets` | `ArcList` of holes from `mockHoleData` |
| `pages/HoleDetail.ets` | Hole name, description, image, button to the map (hole passed as the route `param`) |
| `pages/MapPage.ets` | Map, polygon and circles, distance to the hole, compass from the rotation vector quaternion |
| `models/HoleModel.ets` | `HoleModel` and `mockHoleData` (6 holes: coordinates, fairway outline, tee and green points, image) |
| `utils/PermissionsUtil.ets` | Check and request permissions; uses `GlobalContext.abilityContext` set in `EntryAbility` |
| `resources/base/media/cukur1.png` ... `cukur6.png`, `golfPitch.png` | Hole layout and start page images |

## Before it runs

- Map Kit only renders when the app is signed with a profile from AppGallery Connect for a project with Map Kit enabled; the auto-generated debug signature is not enough. `bundleName` is `com.hmosdemos.wearable.golf_helper`; change it to your own AppGallery Connect app.
- Distances are only meaningful on or near the course in `mockHoleData`; elsewhere they are kilometres.
- The compass needs a watch with the rotation vector sensor.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (API 20).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use a manual AppGallery Connect profile (see above) with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch with location on. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- New pages go into `router_map.json` with an exported `@Builder` function.
- Unsubscribe sensors (`sensor.off`) when a page disappears.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
