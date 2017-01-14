# How to setup distro packages after the merge

After the Hawaii and Papyros merge is complete we will tell
distributions how to make packages so that the new desktop
will automatically replace both.

* [fluid](https://github.com/lirios/fluid): replaces qml-material, quickpaper
* [liri-shell](https://github.com/lirios/shell): replaces hawaii-shell, papyros-shell
* [liri-settings](https://github.com/lirios/settings): replaces hawaii-system-preferences, papyros-settings
* [liri-workspace](https://github.com/lirios/workspace): replaces hawaii-workspace
* [vibe](https://github.com/lirios/vibe): replaces libhawaii, libpapyros
* [liri-appcenter](https://github.com/lirios/appcenter): replaces papyros-appcenter
* [liri-files](https://github.com/lirios/files): replaces swordfish, papyros-files
* [liri-themes](https://github.com/lirios/themes): replaces hawaii-plymouth-theme, sddm-theme-hawaii
* [liri-wallpapers](https://github.com/lirios/wallpapers): replaces hawaii-wallpapers

Special mention for [greenisland](https://github.com/greenisland/greenisland) that will be replaced by [liri-wayland](https://github.com/lirios/wayland) with Liri OS 0.10.

Defunct packages:

* hawaii-icon-theme: Use paper-icon-theme instead
* hawaii-widget-styles: Styles are replaced by those shipped with QtQuick Controls 2