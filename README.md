# VeloraLauncher

A fast, modern Minecraft: Java Edition launcher written in Rust with egui.

> VeloraLauncher is an independent project. It is not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Studios.

## Features

- **Modern UI:** rounded, animated design with glass/blur effects. Effects can be turned off for low-end hardware.
- **Mod loaders:** Fabric, Forge, NeoForge and Quilt are installed automatically.
- **Modrinth integration:** search and install mods, shaders and resource packs from inside the launcher, with icons, sorting and pagination.
- **Dependency resolver:** required dependencies are listed before installing and installed with your confirmation.
- **Update checker:** installed mods are identified by SHA-1 hash and can be updated in one click.
- **Version migration:** when you change the game version or loader, the launcher offers matching versions of your installed mods and warns about those that are not available.
- **Crash analyzer:** if the game exits with an error, the logs and crash reports are scanned and common causes (missing mod, wrong Java version, out of memory, etc.) are explained.
- **Performance settings:** performance mod pack (Sodium, Lithium, etc.), JVM presets, low-end mode.
- **Languages:** English, Türkçe, Deutsch, Español, 日本語. Changeable in Settings.
- **Self-update:** when a new launcher version is available, it is shown with release notes and can be installed from within the launcher.

## Download

Get the latest build from the [Releases](https://github.com/emirr-4211/VeloraLauncher/releases) page:

- `VeloraLauncher-Setup.exe`: Windows installer
- `VeloraLauncher-windows.exe`: portable single file
- `VeloraLauncher-linux`: Linux

Windows SmartScreen may warn about unsigned apps. Click "More info", then "Run anyway".

## Building from source

Requires [Rust](https://rustup.rs) (stable). On Windows, the MSVC Build Tools are needed.

```bash
git clone https://github.com/emirr-4211/VeloraLauncher.git
cd VeloraLauncher
cargo build --release
```

The binary is at `target/release/velora_launcher` (`.exe` on Windows).

On Linux you may need extra packages:

```bash
sudo apt install libxkbcommon-dev libwayland-dev libx11-dev libgl1-mesa-dev
```

Run the tests with `cargo test`.

## Windows installer

Requires [Inno Setup](https://jrsoftware.org/isinfo.php). Place the built exe at `dist/VeloraLauncher-windows.exe`, then run:

```
iscc installer.iss
```

When a `v*` tag is pushed, GitHub Actions builds these files and attaches them to the release automatically.

## Releasing a new version

The launcher compares its own version with the one in `version.json` in this repository on startup. To publish a new version:

1. Update the version in `Cargo.toml` and the `VERSION` constant in `main.rs`.
2. Create a release with the same tag (e.g. `v0.6.0`) and attach `VeloraLauncher-windows.exe`.
3. Set the same version in `version.json`.

## Accounts

Currently only offline play with a custom username is supported. Please play with a legitimately purchased copy of Minecraft.

## Contributing

Bug reports and pull requests are welcome. For larger changes, please open an issue first to discuss. New UI strings must be added to the `I18N` table at the end of `main.rs` in all 5 languages; `cargo test` catches missing translations.

## License

[MIT](LICENSE). Remember to add the `LICENSE` file to the repository.

## Contact

- Telegram: [t.me/emirproject](https://t.me/emirproject)
- YouTube: Emir Projects
- GitHub: [@emirr-4211](https://github.com/emirr-4211)
