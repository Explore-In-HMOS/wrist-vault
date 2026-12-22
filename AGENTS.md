# WristVault

Smart wearable (HarmonyOS watch) password list. On first start the user sets a master password (at least 6 characters); later starts show an unlock screen. Once unlocked, an `ArcList` lists the saved entries (name plus password), each password hidden until the entry is tapped, with a delete button per entry and an add form with a name field and a password field. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page that switches between three views based on view-model state |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`); no target set |
| Kits | Crypto Architecture Kit (`cryptoFramework.createMd('SHA256')`), ArkData (`preferences`), ArkTS (`util.TextEncoder`, `Base64Helper`), ArkUI (`ArcList`) |
| Permissions | None |
| Tested on | Huawei Watch 5 (README) |
| Bundle | `com.hmosdemos.wearable.wrist_vault` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Puts the ability context into `AppStorage` as `appContext` |
| `entry/src/main/ets/pages/Index.ets` | `@Entry` struct `PasswordManager`: builds the view model, shows `SetupView`, `UnlockView` or `PasswordListView` |
| `entry/src/main/ets/viewmodels/PasswordManagerViewModel.ets` | Setup, unlock, load, add, delete; error messages |
| `entry/src/main/ets/services/CryptoService.ets` | SHA-256 of the master password, Base64 encoded |
| `entry/src/main/ets/services/StorageService.ets` | Preferences file `password_store`: keys `master_hash` and `passwords` (JSON array) |
| `entry/src/main/ets/models/PasswordEntry.ets` | `id` (timestamp), `name`, `password`, `createdAt` |
| `entry/src/main/ets/views/` | `SetupView`, `UnlockView`, `PasswordListView` (add dialog, reveal on tap, delete) |

## Security model

- Only the master password is hashed (single unsalted SHA-256). It gates the UI; it does not encrypt anything.
- Entries are stored in plain text as JSON in preferences, and `backup_config.json` sets `allowToBackupRestore: true`.
- A real vault would derive a key from the master password and encrypt entries (for example with Crypto Architecture Kit AES-GCM or Universal Keystore Kit); treat the current code as a UI sample.
- UI strings (placeholders, error messages) are literals in the views and the view model, not string resources.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Uninstall the app to reset the master password. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Never commit real passwords, test data included.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
