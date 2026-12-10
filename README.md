<p align="center">
  <img src="app-icon.svg" width="112" alt="Cookie Launcher logo" />
</p>

<h1 align="center">Cookie Launcher 🍪</h1>

<p align="center">
  A free, ad-free desktop launcher for <b>Minecraft: Java Edition</b>.<br/>
  Multiple isolated instances, mod loaders, automatic Java and a dark purple UI you can theme yourself.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-8B3DFF" />
  <img alt="Built with Tauri" src="https://img.shields.io/badge/built%20with-Tauri%202%20%2B%20Rust-A855F7" />
  <img alt="Status" src="https://img.shields.io/badge/status-in%20development-orange" />
  <img alt="No ads" src="https://img.shields.io/badge/ads-none-34d399" />
</p>

---

## Features

### Available now

- **Multiple instances.** Each instance has its own folder for mods, worlds, configs, resource packs and shader packs, so different setups never conflict. Game assets and libraries are shared between instances to save disk space.
- **Mod loaders.** Vanilla, Fabric and Quilt, installed automatically. You can pick a specific loader version or use the latest stable one.
- **Automatic Java.** The launcher downloads the Java runtime each Minecraft version needs (Java 8, 17, 21 or 25) from Mojang's official runtime servers. No system-wide Java installation is required.
- **Fast, verified downloads.** Files are downloaded in parallel, checked against SHA-1 hashes, retried on failure and written atomically. After the first install, the game starts in under a second.
- **Live game logs.** Logs are shown in the launcher with highlighting, search and copy-to-clipboard. There is a Stop button and play-time tracking.
- **Themes.** Four presets (Cookie Purple, Midnight Neon, Chocolate Gold, Cyber Blue), a custom accent color picker, and adjustable blur, transparency and animations.

### In progress

- **Microsoft account sign-in** for players who own Minecraft. See [Microsoft account & privacy](#microsoft-account--privacy) below.
- **Content browser** for Modrinth (mods, modpacks, resource packs, shaders, data packs), with dependency resolution, update checks and one-click install straight into an instance.
- **Instance editor** for managing mods (enable/disable, update), worlds, resource packs, data packs and screenshots per instance.
- **Forge and NeoForge** support.
- **3D skin preview** and skin upload for Microsoft accounts.

## Microsoft account & privacy

Cookie Launcher signs players in with the official Microsoft identity platform:

1. **Sign-in.** It uses the OAuth 2.0 **device code flow**. The launcher shows a short code, and you enter it on Microsoft's own sign-in page (`microsoft.com/link`). The launcher never sees your password.
2. **Xbox authentication.** The Microsoft token is exchanged for Xbox Live and XSTS tokens.
3. **Minecraft Services.** Only these Minecraft Services API endpoints are called:
   - `authentication/login_with_xbox`: get the Minecraft access token
   - `entitlements/mcstore`: verify that the account owns Minecraft
   - `minecraft/profile`: read the username, UUID and skin

Your data:

- **Tokens stay on your computer.** They are stored only in the operating system's secure storage (Windows Credential Manager) and are never sent to any server other than Microsoft's, Xbox Live's and Mojang's.
- **No tracking.** There is no telemetry, no analytics and no ads. The launcher collects no personal data.
- **Ownership check.** Playing on online-mode servers requires an account that owns Minecraft.

## Building from source

Requirements: [Node.js](https://nodejs.org) 20+ and [Rust](https://rustup.rs) (stable).

```powershell
npm install
npm run tauri dev     # run the desktop app in development mode
npm run tauri build   # build an installer
```

`npm run dev` runs only the UI in a browser at `http://localhost:1420`, with demo data, which is handy for UI work.

Rust tests and a headless install check:

```powershell
cd src-tauri
cargo test
cargo run --example install_smoke -- C:\temp\cl-test 1.21.4 fabric
```

### Tech stack

| Layer | Technology |
|---|---|
| App shell & launcher logic | [Tauri 2](https://tauri.app), Rust (reqwest, tokio, serde) |
| UI | React 19, TypeScript, Tailwind CSS 4, Zustand |
| Game metadata | Mojang version manifest, Fabric Meta, Quilt Meta |

### Project structure

```
src/                 UI (React)
  features/          home, instances, settings
  components/        layout (title bar, sidebar, play bar), UI controls
  stores/            app state (instances, accounts, launch, settings)
  theme/             theme presets and runtime theming
src-tauri/src/       launcher core (Rust)
  install.rs         version metadata → loader → Java → libraries → assets
  launch.rs          builds the Java command line, streams logs, tracks running games
  download.rs        parallel downloads with SHA-1 verification
  java_runtime.rs    Java runtimes from Mojang
  loaders.rs         Fabric / Quilt
  mojang.rs          version JSON format, OS rules, Maven paths
```

## Disclaimer

Cookie Launcher is an independent, unofficial project. It is **not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft**. "Minecraft" is a trademark of Mojang Synergies AB. All game files are downloaded directly from Mojang's official servers; the launcher does not distribute any Minecraft game files.
