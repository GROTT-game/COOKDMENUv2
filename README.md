# COOKD MENU

**A community-made Gorilla Tag mod menu fork focused on a clean, customizable interface.**

COOKD MENU is a rebranded fork of [Nova Menu](https://github.com/HZMGTX/Nova), which builds on [Poison Menu](https://github.com/heycanihavethis/Poison) (formerly Seralyth Menu) and ii's Stupid Menu. This repository preserves those upstream credits and the original GPL-3.0 licensing.

> This is an independent community project. It is not affiliated with, endorsed by, or sponsored by Another Axiom LLC. Use mods only where they are permitted and avoid disrupting other players or public matches.

## Project status

- **Current stage:** COOKD branding and interface theme pass.
- **Base:** Nova Menu.
- **License:** GNU General Public License v3.0 (see [LICENSE](LICENSE)).
- **Build:** Source build requires a local Gorilla Tag installation and its game assemblies.

## Building from source

1. Install Visual Studio 2022 with the **.NET desktop development** workload.
2. Clone this repository and open `NovaMenu.sln`.
3. If Gorilla Tag is installed somewhere other than the paths detected in `Directory.Build.props`, set `GamePath` to your local game folder.
4. Build the **Release** configuration.

The project targets `.NET Standard 2.1`. Game and BepInEx references are resolved from the configured game installation, with the repository's `References` folders used as fallback references. A successful build should produce `COOKD Menu.dll` in the project's Release output directory. Confirm the output and review any build errors before installing it.

## Installation

For a BepInEx installation, place the built DLL in your Gorilla Tag `BepInEx/plugins` folder, then launch the game. Back up your existing mod setup before replacing files. Do not run two copies of the same menu at once.

## COOKD interface

The first pass uses a dark navy base, blue accents, readable contrast, and the existing menu's layout and customization options. More visual changes will be made without replacing upstream code wholesale.

## Credits and acknowledgements

COOKD MENU is a derivative work. Original authors and upstream projects retain their respective copyrights:

- [Nova Menu — HZMGTX](https://github.com/HZMGTX/Nova)
- [Poison Menu — Poison Software](https://github.com/heycanihavethis/Poison)
- ii's Stupid Menu — upstream project acknowledged by Nova/Poison

The names, logos, and artwork of upstream projects remain the property of their respective owners. COOKD branding does not claim ownership of upstream work.

## Privacy and network connections

This fork inherits network-connected features from Nova. The upstream project documents requests to `menu.management`, `text.pollinations.ai` (when its AI Assistant feature is enabled), `lazypy.ro` for text-to-speech voices, a Supabase WebSocket relay for friend/administrative features, and the Nova Console asset repository. Review the upstream [README](https://github.com/HZMGTX/Nova#readme) before enabling network-connected features. Do not enter passwords, tokens, or other secrets into menu fields.

## License

This project is distributed under **GPL-3.0-or-later**. If you redistribute modified versions, comply with the license, preserve required notices, and provide corresponding source under the same license. See [LICENSE](LICENSE) and the [GNU GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.html).

---

*COOKD MENU is an independent community project and is not affiliated with Gorilla Tag or Another Axiom LLC. Portions of the materials contained in the upstream project are property of their respective owners. © Another Axiom LLC.*
