# How to setup distro packages after the merge

After the Hawaii and Papyros merge is complete we will tell
distributions how to make packages so that the new desktop
will automatically replace both.

* fluid: replaces qml-material, quickpaper
* liri-shell: replaces hawaii-shell, papyros-shell
* liri-settings: replaces hawaii-system-preferences, papyros-settings
* liri-workspace: replaces hawaii-workspace
* vibe: replaces libhawaii, libpapyros
* liri-appcenter: replaces papyros-appcenter
* liri-files: replaces swordfish, papyros-files
* liri-themes: replaces hawaii-plymouth-theme, sddm-theme-hawaii, hawaii-widget-styles
* liri-wallpapers: replaces hawaii-wallpapers

Defunct packages:

* hawaii-icon-theme: Use paper-icon-theme instead