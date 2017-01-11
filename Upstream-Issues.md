# Wayland

Wayland needs to address some issues before claiming feature parity with Xorg.

* Change the keymap from another client such as Calamares, otherwise the user won't be able to test the keyboard layout during the installation.
* Change the cursor theme on all clients from the compositor. Without this feature, we can at most change the cursor theme on Qt clients but not on other clients.

# QtWayland

Qt 5.8.0 introduces QtWayland as an official module, finally the QtWaylandCompositor framework is considered stable.  However it still lack a few features:

* Partial subsurface support: missing raise, lower and synchronization.
* Missing xdg_shell v6 on the compositor.

# QtQuick Controls 2

* Dialog buttons order is wrong for Material: https://bugreports.qt.io/browse/QTBUG-58060

# Gtk+

While Liri OS is focused on Qt applications, we still want compatibility with Gtk+ applications.

* Bad app_id for Gtk+ apps: https://bugzilla.gnome.org/show_bug.cgi?id=769641