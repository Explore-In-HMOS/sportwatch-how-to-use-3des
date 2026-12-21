# How to Implement 3DES Encryption using HUKS on Huawei SportWatch devices

SportWatch codelab that encrypts data with 3DES through HUKS. When the page opens it imports a fixed 24-byte demo key, encrypts a fixed 8-byte block and shows the result as a hex string. There is no input, no button and no decryption flow. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS, compatible 4.0.0(10), target 5.1.0(18) (`build-profile.json5`) |
| System modules | `@ohos.security.huks`: `importKeyItem`, `initSession`, `finishSession`, `abortSession` |
| Permissions | None |
| Supported devices (README) | Huawei Watch GT 4/5, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/CryptoHelper.js` | HUKS key import, encrypt session, key and cipher properties, hex conversion helpers |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Demo data and key, calls `encryptText` in `onInit` |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Text with the encrypted hex string |
| `entry/src/main/js/MainAbility/i18n/` | Default template strings (`hello`, `world`); no page uses them |

## How the encryption works

- Order: `importKeyItem` under alias `3des_key`, `initSession`, `finishSession` with the data, then `finishData.outData` is returned.
- `encrypt3DES` returns its result synchronously although HUKS takes callbacks. It only works when the callbacks run before the call returns; if they run later the result is `undefined`. Keep this in mind before porting the code to another device type.
- Cipher: 3DES, 192-bit key, ECB, no padding. The input length must be a multiple of 8 bytes.
- Argument order is `(data, key)`. The parameter names of `encryptText(key, data)` are swapped, but the values pass through in the right order.
- Expected result for the demo data: `29758928e580e4f8`. Use it to check changes.
- The key in `pages/index/index.js` is a demo value. Do not ship a key in source, and prefer AES for new code: 3DES with ECB is only suitable for compatibility with existing systems.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing in DevEco Studio before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Check the result on a SportWatch or the emulator; the Previewer is for layout only.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. `@ohos.*` modules work only when the SportWatch supports them; check the API reference first.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Titles of how-to repos use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
