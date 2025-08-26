## Installation Guide

This guide provides two methods for installing the plugin: an automatic script-based installation and a manual installation.

### Script Installation

This method simplifies the installation process by using a script to download and set up the plugin automatically.

1.  **Download the Installation Script:**
    Download the [Install script](https://gist.github.com/boypt/3a9ec68832f27df6d0d0efb913071595/raw/4f84ea698a2ee13de01e9d4d1bd7c80a1bf275ac/assi.sh) and save it as `assi` (without a file extension). Using a shorter name like `assi` makes it easier and quicker to type into the terminal later.

2.  **Place the Script:**
    Transfer the `assi` script file to your KOReader installation directory. This is typically the root folder where KOReader's executable or main files reside.
    *   **Transfer Options:** You can transfer this file either by connecting your device to a PC via USB and copying the file, or by using KOReader's Cloud Storage service. If using Cloud Storage, ensure that you have configured it to display unsupported file types (like `.sh` files) so you can see and select `assi`.

3.  **Place Configuration File (if applicable):**
    If you have a customized `configuration.lua` file, place it in the same KOReader installation directory. You can skip this step if you are installing the plugin for the first time or if you do not have personalized configurations.

4.  **Access KOReader Terminal:**
    Open KOReader on your device. Navigate to the `Main Menu`, then select `Tools`, followed by `More Tools`, and finally `Terminal emulator`. From there, choose `Open terminal session`. This will launch a command-line interface within KOReader.

5.  **Execute the Script:**
    Using the on-screen keyboard, carefully type `sh assi` into the terminal. After typing, press the `Enter` key (⮠).
    *   **Note:** By default, executing `sh assi` will download and install the very latest development code from the GitHub main branch.
    *   **For a Stable Release:** If you prefer to install a specific stable release (e.g., `v1.07`), type the following command instead:
        ```sh
        sh assi v1.07
        ```

6.  **Restart KOReader:**
    After the script has finished executing (you will see the terminal prompt return), exit the terminal by tapping `X`. Then, select `Quit` from the menu. Finally, access the Top Left Button menu and choose `Exit` followed by `Restart KOReader` to ensure the new plugin is loaded correctly.

---

### Manual Installation

This method requires you to manually download and place the plugin files into the correct directory.

1.  **Download the Plugin Files:**
    You have two options for obtaining the plugin files:
    *   **Stable Release:** Download a [stable release](https://www.github.com/omer-faruq/assistant.koplugin/releases) directly from the GitHub releases page.
    *   **Latest Development Version:** Alternatively, you can download the latest development version by clicking the `Code` button on the GitHub repository page and selecting `Download ZIP`. If you are familiar with Git, you can also clone the repository.

2.  **Extract and Place the Plugin:**
    Extract the downloaded ZIP file. You will find a folder named `assistant.koplugin` inside. Place this entire folder into the `plugins` directory of your KOReader installation. The exact path varies depending on your device:

    *   **Kobo:** `.adds/koreader/plugins/`
    *   **Kindle:** `koreader/plugins/`
    *   **PocketBook:** `applications/koreader/plugins/`
    *   **Android:** `koreader/plugins/`
    *   **Mac:** `~/Library/Application Support/koreader/plugins/`

3.  **Create/Modify Configuration File:**
    If necessary, create or modify your `configuration.lua` file at the root of your KOReader installation directory to include any desired settings for the new plugin. This step is only required if you need specific customizations.