# Liri OS packaging

Liri OS is the merge between Hawaii and Papyros.

Distributions that have packaged Hawaii and/or Papyros will find here how the new packages map to the old ones so they can make the new packages replace the old ones for safe upgrades.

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

Liri OS 0.9.0 requires Qt 5.7.
Liri OS 0.10.0 will require Qt 5.8.

Defunct packages:

* hawaii-icon-theme: Use paper-icon-theme instead
* hawaii-widget-styles: Styles are replaced by those shipped with QtQuick Controls 2 by default