# How to Build JWT with Crypto Kit

HarmonyOS smart watch codelab: builds and signs a JWT on the watch with Crypto Architecture Kit (PS256: `RSA2048|PSS|SHA256|MGF1_SHA256`, salt length 32), verifies it with the public key, exchanges it for an access token (JWT bearer grant, RFC 7523) and calls a protected API. One screen shows each step with status and duration, the token split into colored parts, and an event log. A built-in mock server or a Node.js reference server checks the token. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | Target HarmonyOS 6.1.1(24), compatible 6.0.1(21) (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Crypto Architecture Kit (`cryptoFramework`), Network Kit (`http`), ArkTS (`util`), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.INTERNET` |
| Tests | `@ohos/hypium` local unit tests in `entry/src/test` (`Base64Url`, `JwtBuilder`, `PemKeyLoader`) |
| Reference server | `tools/verify-server/server.js`, Node.js, no dependencies |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Step list, Generate JWT / Get token / Call API buttons, "Local mock server" switch, log |
| `entry/src/main/ets/jwt/PemKeyLoader.ets` | Reads PEM from rawfile, detects PKCS#8 or PKCS#1, `convertPemKey` |
| `entry/src/main/ets/jwt/JwtBuilder.ets`, `Base64Url.ets` | Header and claims (`iss`, `sub`, `aud`, `iat`, `exp`, `jti`), Base64URL without padding in plain ArkTS |
| `entry/src/main/ets/jwt/PssSigner.ets` | PS256 sign and verify |
| `entry/src/main/ets/auth/ServiceAccountAuth.ets` | Token cache (reuse until 30 s before expiry), one retry on 401, clock skew warning (> 60 s) |
| `entry/src/main/ets/auth/HttpAuthTransport.ets`, `MockAuthTransport.ets`, `AuthTransport.ets` | Real HTTP vs in-app mock server (120 s tokens) |
| `entry/src/main/ets/auth/AuthConfig.ets` | Loads `rawfile/config.json` |
| `entry/src/main/resources/rawfile/config.json` | `tokenUrl`, `apiUrl`, `issuer`, `subject`, `audience`, `keyId`, `lifetimeSeconds` |
| `entry/src/main/resources/rawfile/keys/` | Test RSA key pair `service_account.pem` / `.pub.pem` |
| `tools/verify-server/` | Reference token and API server with its copy of `public.pem` |

## Before it runs

- Empty `tokenUrl` and `apiUrl` select the in-app mock server; nothing else is needed.
- For the reference server: run `node server.js` in `tools/verify-server` (port `PORT`, default 8080), copy the printed `tokenUrl`/`apiUrl` into `config.json`, keep watch and computer on the same network, turn the mock switch off.
- `audience` in `config.json` must equal the server's `AUDIENCE` env value.
- Replacing the key: put both PEM files in `rawfile/keys` and copy the public key to `tools/verify-server/public.pem`. Encrypted PEM keys are not supported.
- The watch clock must be within about a minute of the server, or `iat` lands in the future and the server rejects the JWT.

## Signing gotchas

- Call `setSignSpec(PSS_SALT_LEN_NUM, 32)` after `init` and before `sign`; another salt length fails server verification.
- `Base64Url` stays plain ArkTS on purpose: native `util` functions return no real values in local unit tests.
- The bundled private key is a test key. Never ship a real private key in rawfile; use HUKS or server-side signing. Never log key material.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Unit tests: `hvigorw --mode module -p module=entry@default -p product=default -p buildMode=test test`.
5. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or real private keys.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
