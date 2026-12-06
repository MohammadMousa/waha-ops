<p align="center"><img src="docs/icon/waha_ops_512.png" width="120" alt="Waha Ops"></p>

# Waha Ops

Waha Operations — a Flutter app for the branch employee inventory-visit
workflow: pick a branch, start a visit, and record Transfer or Return
operations against it. Full Arabic/English i18n (RTL-aware), built against
the [Waha backend](github.com/MohammadMousa/waha) REST API.

## Flow

Login (auto-login supported) → pick a branch manually → start a visit
(explicit button, or implicitly by picking a process) → Transfer or
Return → search/filter/scan products → save the operation → back to the
branch screen, End Visit when done.

Every Transfer/Return is company↔branch — there's no destination-branch
picker; the only branch in play is the one already selected.

## Screenshots

<a href="https://youtu.be/pXsGHPSRKsU"><img src="https://img.youtube.com/vi/pXsGHPSRKsU/maxresdefault.jpg" width="480" alt="Waha Ops demo video"></a>

| Pick a branch | Return: product list | Return: quantity |
|---|---|---|
| <img src="docs/screenshots/branches.jpg" width="220"> | <img src="docs/screenshots/return-list.jpg" width="220"> | <img src="docs/screenshots/return-quantity.jpg" width="220"> |

| Return: staged items | Transfer: staged items | Visit saved |
|---|---|---|
| <img src="docs/screenshots/return-items.jpg" width="220"> | <img src="docs/screenshots/transfer-items.jpg" width="220"> | <img src="docs/screenshots/visit-saved.jpg" width="220"> |

## Running locally

```
flutter run -d chrome                                     # web, localhost backend
flutter run --dart-define-from-file=config/lan.json        # physical device, on the LAN
```

`API_BASE_URL` defaults to `http://localhost:8081`, which only resolves
correctly on the same machine running the backend — a physical device
needs the dev machine's LAN address instead.

## Building for an environment

The server address is not in the code — it is baked in at build time from a
per-environment settings file in `config/` (git-ignored; only the
`*.example.json` templates are committed).

```bash
cp config/prod.example.json config/prod.json   # then fill in the real values
scripts/build_release.sh prod                  # bumps version, builds the APK
flutter run --dart-define-from-file=config/lan.json   # same file works for runs
```

