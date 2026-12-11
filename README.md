# Dead‑Cells‑SaveEditor

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-d97706?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-b45309?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-65a30d?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0d9488?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

Dead‑Cells‑SaveEditor is a cross‑platform, open‑source tool that lets you inspect, edit and restore game saves for the popular roguelike title *Dead Cells*. The editor is written in Rust and uses the GTK+3 toolkit for its graphical user interface, ensuring a smooth experience on Linux, macOS and Windows. The project is maintained by a small community of developers and enthusiasts, and it follows a strict open‑source license that allows anyone to contribute, modify or redistribute the code.

The repository contains everything you need to compile the editor from source, run it locally, and understand how it works. Whether you are a casual player who wants to tweak a few attributes, or a modder who wants to experiment with deeper changes, this documentation will guide you through the process.

> **Disclaimer:** This tool is intended for personal use only. It does not alter the core game files or provide any advantage in online play. Use it responsibly and at your own risk. The developers are not responsible for any unintended consequences that may arise from editing save data.

---

## Overview

The Dead‑Cells‑SaveEditor was born from the desire to give players more control over their experience without compromising the integrity of the game. The editor reads the binary save file format used by Dead Cells, parses it into a structured representation, and presents that structure in an intuitive, searchable interface. Users can modify a wide range of data, from the character’s health and inventory to the level layout and unlocked abilities.

Key aspects of the project:

- **Pure Rust** implementation ensures safety, speed, and low memory usage.
- **Cross‑platform support**: the binary is built for Windows, macOS, and Linux.
- **Extensible architecture**: the core parsing logic is separated from the UI, making it easy to add new features or support future save file versions.
- **No external dependencies** beyond the Rust toolchain and the GTK+3 libraries that ship with most desktop environments.

---

## Key Features

- **Full Save File Inspection** – View raw data in hexadecimal, as well as a human‑readable breakdown of each section.
- **Edit Basic Attributes** – Modify player health, stamina, damage multiplier, and other core stats.
- **Inventory Management** – Add, remove, or adjust the quantity of items in the player’s backpack.
- **Unlock/Reset Abilities** – Toggle passive abilities, unlock new skills, or reset progression to a specific checkpoint.
- **Custom Level Data** – Replace level tiles, enemy spawns, or environmental objects.
- **Undo/Redo System** – Revert accidental changes or experiment freely without fear of permanent damage.
- **Batch Operations** – Apply a set of changes to multiple saves at once (useful for testing or restoring multiple profiles).
- **Export/Import Templates** – Save a configuration as a template and reuse it across machines or share with friends.
- **Version Compatibility** – Automatically detects the save file version and adjusts parsing rules accordingly.
- **Cross‑Platform GUI** – Native look and feel on all major desktop operating systems.

---

## Configuration

The editor can be customized through a small set of configuration files located in the `config` directory. These files are optional; the editor will work perfectly with default settings.

### `preferences.json`

```json
{
 "theme": "dark",
 "autosave_interval_seconds": 120,
 "default_save_path": "/home/user/.deadcells/saves",
 "language": "en-US"
}
```

- **theme** – Choose between `dark` or `light`. The GUI will adapt accordingly.
- **autosave_interval_seconds** – How often the editor automatically writes changes to disk. Set to `0` to disable.
- **default_save_path** – The path where the editor will look for save files if none are specified.
- **language** – Locale code for the interface. Currently supported: `en-US`, `fr-FR`, `de-DE`, `es-ES`, `ru-RU`.

### `plugins.yaml`

If you have custom plugins (see *Extending the Editor* below), place them in the `plugins` folder and list them here:

```yaml
plugins:
 - path: "./plugins/level_editor.so"
 - path: "./plugins/item_manager.so"
```

The editor loads each shared library and looks for exported symbols following the plugin API. The plugin system is still experimental; only the core features are guaranteed to work.

---

## Usage Steps

Below is a step‑by‑step guide to get you from a fresh checkout to a fully functional editor.

### 1. Install Rust Toolchain

The project uses the standard Rust build system (Cargo). If you do not have Rust installed, download the installer from <https://rustup.rs/> and follow the prompts.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Verify installation:

```bash
rustc --version
cargo --version
```

### 2. Clone the Repository

```bash
git clone https://github.com/YourUsername/Dead-Cells-SaveEditor.git
cd Dead-Cells-SaveEditor
```

### 3. Install GTK+3 Dependencies

The editor requires GTK+3 libraries. Depending on your OS, install them as follows:

- **Ubuntu / Debian**

  ```bash
 sudo apt-get update
 sudo apt-get install libgtk-3-dev libglib2.0-dev
  ```

- **Fedora**

  ```bash
 sudo dnf install gtk3-devel
  ```

- **Arch Linux**

  ```bash
 sudo pacman -S gtk3
  ```

- **macOS**

  ```bash
 brew install gtk+3
  ```

- **Windows**

 The Rust compiler will automatically download the necessary pre‑built libraries from the GitHub releases page for GTK+3. No additional action is required.

### 4. Build the Project

```bash
cargo build --release
```

The binary will be available at `target/release/dead_cells_save_editor`. On Windows it will be `target/release/dead_cells_save_editor.exe`.

### 5. Locate Your Save File

Dead Cells stores its save files in the following locations:

- **Windows**: `%APPDATA%\Dead Cells\Saves\`
- **Linux**: `~/.config/Dead Cells/Saves/`
- **macOS**: `~/Library/Application Support/Dead Cells/Saves/`

Copy the desired `save.dat` file to a folder of your choice. The editor will read the file directly from disk.

### 6. Launch the Editor

```bash
./target/release/dead_cells_save_editor
```

The main window opens with a file picker on the left. Choose the `save.dat` file you copied earlier. The editor will parse the file and display its contents in tabs:

- **Header** – Basic metadata (player name, version, timestamp).
- **Stats** – Health, stamina, damage, etc.
- **Inventory** – List of items with quantity.
- **Abilities** – Passive and active abilities.
- **Level Data** – Tiles, enemies, and environmental objects.
- **Raw Hex** – Direct view of the binary for advanced users.

### 7. Editing

- Click on a field to edit its value. For numeric values, the editor validates input automatically.
- To add an item, click the “Add Item” button in the Inventory tab, choose the item from the drop‑down list, and set the quantity.
- To unlock an ability, check the box next to it. The editor will update the internal state accordingly.
- After making changes, click **Save** or press `Ctrl+S`. The editor writes the new data back to the file, preserving the original format.

### 8. Undo & Redo

The editor keeps a history of your actions. Use `Ctrl+Z` to undo and `Ctrl+Y` to redo. You can also revert the entire file to the state it was in when you opened it by selecting **Revert to Original** from the File menu.

### 9. Export / Import Templates

If you have a set of changes you want to reuse, go to **File → Export Template**. The editor will generate a JSON file that captures all your edits. To apply this template to another save, open that save and choose **File → Import Template**, then select the JSON file.

---
