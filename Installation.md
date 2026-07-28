## Installation Guide

This guide provides two methods for installing the plugin: an automatic script-based installation and a manual installation.
---

### Manual Installation

This method requires you to manually download and place the plugin files into the correct directory.

1.  **Download the Plugin Files:**
    - Visit [github release](https://github.com/omer-faruq/assistant.koplugin/releases).
    - Download the release zip from `Assets`.

2.  **Extract and Place the Plugin:**
    Extract the downloaded ZIP file. You will find a folder named `assistant.koplugin` inside. Place this entire folder into the `plugins` directory of your KOReader installation. The exact path varies depending on your device:

    *   **Kobo:** `.adds/koreader/plugins/`
    *   **Kindle:** `koreader/plugins/`
    *   **PocketBook:** `applications/koreader/plugins/`
    *   **Android:** `koreader/plugins/`
    *   **Mac:** `~/Library/Application Support/koreader/plugins/`

3.  **Create/Modify Configuration File:**
    If necessary, create or modify your `configuration.lua` file at the `assistant.koplugin` folder (your KOReader installation directory) to include any desired settings for the new plugin. This step is only required if you need specific customizations.
