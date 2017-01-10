Wayland needs to address some issues before claiming feature parity with Xorg.

* Change the keymap from another client such as Calamares, otherwise the user won't be able to test the keyboard layout during the installation.
* Change the cursor theme on all clients from the compositor. Without this feature, we can at most change the cursor theme on Qt clients but not on other clients.