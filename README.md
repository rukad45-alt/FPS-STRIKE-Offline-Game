# FPS Strike

Browser FPS arena shooter built for phones and desktop. Bots, LAN multiplayer, and a
scripted training tutorial. Ships as a web app; wraps into an Android APK with
Capacitor.

## What's in it

| Piece | File |
|---|---|
| Arena geometry, AABB colliders, spawns | `www/js/world.js` |
| Keyboard / pointer-lock / touch input | `www/js/input.js` |
| Player controller (move, jump, look, recoil, bob) | `www/js/player.js` |
| Bot AI (patrol → chase → attack, LOS, strafing) | `www/js/bots.js` |
| LAN relay client | `www/js/net.js` |
| Game loop, shooting, HUD, tutorial, net glue | `www/js/main.js` |
| Static server + WebSocket relay | `server/server.js` |

- **Arena**: 48×48 m enclosed map, four corner towers, centre platform, crates and
  low cover. 8 spawn points.
- **Weapon**: hitscan rifle, 30-round mag, 120 reserve, 1.6 s reload, headshot = 100,
  body = 34. Spread widens while moving.
- **Bots**: 6 in offline arena, 4 in LAN, 3 in the tutorial. Line-of-sight gated,
  strafe while shooting, 4 s respawn.
- **Modes**: Training, Offline Arena (5 min), LAN Multiplayer.

## 1. Run it

```bash
cd fps-strike
npm install
npm start
```

The server prints every LAN address:

```
FPS Strike server
  local:   http://localhost:8080
  lan:     http://192.168.1.42:8080
  ws:      ws://<host>:8080/ws
```

- Desktop: open `http://localhost:8080`, click the canvas to lock the mouse.
- Phone on the same Wi-Fi: open `http://192.168.1.42:8080`.

Firewall: allow Node.js on port 8080 for the private network, or phones get a
timeout.

### No Node yet?

A single-player instance runs from any static server. `serve.ps1` is a zero-dependency
PowerShell static server — no admin rights, no install:

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```

It serves `www/` on `http://<lan-ip>:8080` but has no WebSocket relay, so LAN
multiplayer stays dark until Node is installed.

## 2. LAN multiplayer

1. One machine runs `npm start` — that is the relay.
2. Every player opens the same `http://<lan-ip>:8080`.
3. **LAN Multiplayer** → the address field pre-fills `ws://<current-host>:8080/ws`.
4. All players land in the same arena. Remote humans are blue, bots are red.

The relay is client-authoritative for movement and hit reports — right shape for a
trusted LAN, not for open internet play. Everything is flat JSON over one WebSocket
at 15 Hz.

## 3. Tutorial

Steps gate in order, each with a progress bar:

1. Move — 6 m of travel
2. Look — accumulate look delta
3. Shoot the target — 3 hits on a rotating dummy
4. Reload — mag is forced to 3 rounds
5. Eliminate 3 bots

## 4. Android APK

Two build paths. The native one is the one that already produced `FPSStrike.apk` —
no Node, no Gradle, no Android Studio.

### 4a. Native build (recommended, no Gradle)

**Prereqs**

- JDK 17
- Android SDK command-line tools with `platforms;android-34` and `build-tools;34.0.0`

**Toolchain location** — the script looks in this order:

1. `-Toolchain <dir>` (expects `<dir>\jdk` and `<dir>\sdk`)
2. `%LOCALAPPDATA%\fpsstrike-tc`
3. `JAVA_HOME` + `ANDROID_HOME`

**Build**

```powershell
cd fps-strike
powershell -ExecutionPolicy Bypass -File android-native\build-native.ps1
```

Output: `FPSStrike.apk` in the project root.

What the script does, in order:

1. Downloads `three.module.js` into `www/vendor/` if missing
2. Copies `www/` into `build-native/assets/www`
3. `javac --release 11` against `android.jar`
4. `jar` → `d8 --min-api 24` → `classes.dex`
5. `aapt2 link` (manifest only)
6. Adds `assets/**` and `classes.dex` with forward-slash zip paths — aapt2 `-A`
   writes backslashes on Windows, which `AssetManager` cannot resolve
7. `zipalign -p 4`
8. `keytool` debug key → `apksigner sign`

**How the app runs the game** — `MainActivity` starts a loopback HTTP server on
`127.0.0.1:<ephemeral>` and points the WebView at it. `file://` is not used because
Chromium blocks ES modules from that origin; loopback HTTP makes modules, the
WebSocket and localStorage all behave exactly like the browser build. It is all
offline — the server only reads from `assets/www`.

### 4b. Capacitor build (needs Node + Gradle)

`build-apk.ps1` is still there for the Gradle route:

```powershell
powershell -ExecutionPolicy Bypass -File build-apk.ps1
```

It runs `npm install`, `npx cap add android`, `npx cap sync android`,
`gradlew assembleDebug`, and copies the result to `FPSStrike-debug.apk`.

### Multiplayer from the APK

Single-player and training work with no network. For LAN play, type the relay
address on the multiplayer screen:

```
ws://192.168.1.42:8080/ws
```

The manifest sets `android:usesCleartextTraffic="true"`, so plain `ws://` is not
blocked as mixed content.

### Install

```bash
adb install -r FPSStrike.apk
```

### Release signing

```bash
keytool -genkeypair -v -keystore fps.keystore -alias fps -keyalg RSA -keysize 2048 -validity 10000
```

Then rebuild with your key instead of the debug one — copy `build-native.ps1` and
change `$ks` plus the `apksigner` flags, or add a `--ks` block of your own.

## 5. Tuning

| What | Where |
|---|---|
| Move / sprint speed | `www/js/player.js` — `speed` in `update` |
| Bot count, damage, accuracy | `www/js/main.js` — `spawnBots`, `botShoot` |
| Bot aggression / range | `www/js/bots.js` — `CHASE_RANGE`, `ATTACK_RANGE`, `fireCd` |
| Weapon rate, damage | `www/js/main.js` — `fireRate`, `dmg` in `fire` |
| Arena layout | `www/js/world.js` — `crates`, `block(...)` calls |
| Match length | `www/js/main.js` — `matchT = 300` |

Graphics quality toggle lives on the main menu (High/Low). Low disables shadows and
caps pixel ratio at 1.25 — that's the phone default.

## Known limits

- Bots run locally per client. They are not synchronised across the LAN, so two
  players see different bot positions. Human-vs-human is synchronised.
- No anti-cheat, no matchmaking, no accounts. It's a LAN arena.
- WebGL2 required. Anything from a 2019 mid-range phone up is fine.
