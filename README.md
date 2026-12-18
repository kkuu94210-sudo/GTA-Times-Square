# GTA Times Square

An open-world driving and shooting game set in Times Square, New York, that runs in the browser. It is built with [three.js](https://threejs.org/).

![Driving down 42nd Street](screenshots/driving.jpg)
![Times Square at night](screenshots/times-square-night.jpg)
![42nd Street at sunset](screenshots/42nd-street-sunset.jpg)

## Run it

You need [Node.js](https://nodejs.org/) 22.12 or later and [pnpm](https://pnpm.io/).

```bash
git clone https://github.com/pattssun/GTA-Times-Square.git
cd GTA-Times-Square
pnpm install
pnpm dev
```

Open the address that `pnpm dev` prints, usually http://localhost:5173, and click **Enter Times Square**. The first load takes a few seconds.

## Controls

| Key | On foot | In a car |
|---|---|---|
| W A S D | Walk | Accelerate, brake and reverse, steer |
| Shift | Sprint (hold) | |
| Space | Jump | Handbrake |
| F | Get in a car | Get out |
| Mouse | Look, left click to fire, right click to aim | Look around |
| R | Reload | |
| Q (hold) | Weapon wheel | |
| 1–8 | Fists, knife, pistol, rocket launcher, shotgun, rifle, sniper, grenades | |
| V | First or third person | |
| T / Y | Next time of day / rain on or off | |
| Esc | Pause menu, with the map, settings and full controls list | |

## Play with your phone

You can use your phone as the controller: tilt it to steer.

1. Connect your phone to the same Wi-Fi network as your computer.
2. In the game, press **K** to show a QR code.
3. Scan the code with your phone's camera.
4. Your phone warns that the connection is not private, because the game makes its own certificate. Accept the warning to continue.

## Android APK

The Android app is a native WebView wrapper around the existing Vite production build; it does not replace the game or its assets. The debug APK bundles the full `dist/` output, including `public/assets`, and can launch without a network connection. It uses landscape orientation, immersive fullscreen and hardware-accelerated WebView rendering. A keyboard or supported Bluetooth gamepad can control the game. The companion phone-controller page remains in `phone/`, but its relay is a development-server feature and is not included in the standalone APK.

Every push, pull request and manual workflow run builds an installable, debug-signed APK. Download the `gta-times-square-debug-apk` artifact from the completed **Android debug APK** workflow. Debug signing uses the standard local debug key; no signing secrets are needed.

To build locally, first run `pnpm install --frozen-lockfile` and `pnpm build`, then build `android/` with JDK 17, Gradle 8.11.1 and Android SDK Platform 35:

```sh
cd android
gradle --no-daemon :app:assembleDebug
```

The `BUILDINGS` label is the point where the game synchronously generates procedural city geometry. A renderer or memory failure there is plausible on constrained devices, but this repository contains no AppMint crash log or Android device evidence establishing the cause. The wrapper preserves the game's current quality settings, records the last boot phase and WebView renderer exit details, and displays a diagnostic instead of automatically restarting after a renderer exit. This is diagnostic instrumentation, not a verified fix for the reported crash.

## Credits and licence

The code is released under the [MIT licence](LICENSE). The MIT licence does not cover the assets. Each asset keeps its own licence, listed in [CREDITS.md](CREDITS.md). The title artwork and Port Authority textures are not licensed for reuse.

Some code comments mention build tools and asset sources that are not part of this repository.

This is a fan project. It is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft Auto is their trademark.
