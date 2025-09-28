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

-----

### Script Installation & Update

The [gist repo](https://gist.github.com/boypt/3a9ec68832f27df6d0d0efb913071595) is maintaing a installation script for the plugin.

This method simplifies the installation process.

1.  **Download the Installation Script:**
    Download the [Install script](https://gist.github.com/boypt/3a9ec68832f27df6d0d0efb913071595/raw/b5d2b1b6fda81eb6d9684e0a54ff079fb9e47430/assi.sh) and save it as `assi` (without the extension, a shorter name makes it easier to type into the terminal later).

2.  **Place the Script:**
    Transfer the `assi` script file to your KOReader installation directory. 
    *   **Transfer Options:** You can transfer this file either by connecting your device to a PC via USB, or by using KOReader's Cloud Storage service. If using Cloud Storage, ensure that you have set it to display unsupported file types (like `.sh` files) so you can see and select `assi`.

3.  **Place Configuration File :**
    Prepare the `configuration.lua` file, place it in the same KOReader installation directory. You can skip this step if you are upgrading.

4.  **Access KOReader Terminal:**
    Open KOReader on your device. Navigate to the `Main Menu` ->  `Tools` ->  `More Tools` ->  `Terminal emulator` ->  `Open terminal session`. This will launch a command-line interface within KOReader.

5.  **Execute the Script:**
    Using the on-screen keyboard, carefully the following command into the terminal. After typing, press the `Enter` key (⮠).
    ```sh
    sh assi
    ```
    *   **Note:** By default, executing `sh assi` will download and install the very latest development code from the GitHub main branch.
    *   **For a Stable Release:** If you prefer to install a specific stable release (e.g., `v1.07`), type the following command instead:
        ```sh
        sh assi v1.07
        ```
    *   **Updating:** To update to the latest code in the future, simply repeat this step.

6.  **Restart KOReader:**
    After the script has finished executing (you will see the terminal prompt return), exit the terminal by tapping `X`. Then, press the `Quit` button. Finally, access the Top Left Button menu and choose `Exit` then `Restart KOReader` to ensure the new plugin is loaded correctly.

