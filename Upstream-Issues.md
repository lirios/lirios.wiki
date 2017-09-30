This is a living document that lists issues from upstream projects that introduce problems to Liri OS and apps and whose resolution is not a Liri responsability.

# Qt
* Qt*Config.cmake doesn't provide INCLUDE_DIRS for private headers (https://bugreports.qt.io/browse/QTBUG-37417)

# Wayland

Wayland needs to address some issues before claiming feature parity with Xorg.

* A client cannot change the keymap. This would be required to let Calamares change the keyboard layout, otherwise the user won't be able to test the keyboard layout during the installation.
* A compositor cannot change the cursor theme on all clients. We can craft a solution only for Qt clients, but it won't work for other toolkits. This means that changing the cursor theme from Settings requires to restart the desktop.

# QtDeclarative

* QtQml and QtQuick cmake modules do not set private include dirs.
* TextEdit doesn't correctly update formats set by QSyntaxHighlighter: https://bugreports.qt.io/browse/QTBUG-58092
* Crash in QQuickWindow::mouseGrabberItem() in Qt 5.9/5.9.1: https://bugreports.qt.io/browse/QTBUG-61434
* ListView with transitions does not always position delegates properly: https://bugreports.qt.io/browse/QTBUG-62148

# QtWayland

Qt 5.8.0 introduces QtWayland as an official module, finally the QtWaylandCompositor framework is considered stable.  However it still lack a few features or has bugs that need to be fixed:

* Compositor does not account for custom device pixel ratio: this is needed to make Liri OS work on HiDPI
  **FIXED, 5.9.0**
* Partial subsurface support: missing raise, lower and synchronization.
* Missing xdg_shell v6 on the compositor, means that Gtk+ clients no long work: https://codereview.qt-project.org/#/c/178677/
* D&D works only on one output: https://bugreports.qt.io/browse/QTBUG-55584
* Build failure with cmake due to duplicate target definition: https://bugreports.qt.io/browse/QTBUG-58491
  **FIXED, 5.9.0**
* Third parties cannot create shell integrations: https://bugreports.qt.io/browse/QTBUG-58579
  **FIXED, 5.9.0**
* CMake module doesn't set private include dirs which means that we need build hacks: https://bugreports.qt.io/browse/QTBUG-56123
  **IGNORED, we don't use CMake anymore**
* No support for animated mouse cursors: http://bugreports.qt.io/browse/QTBUG-48181
* Dropdown window closes on key press: https://bugreports.qt.io/browse/QTBUG-55403
* Missing compose key support: https://bugreports.qt.io/browse/QTBUG-54792
* Key repeat settings ignored: https://bugreports.qt.io/browse/QTBUG-55615
* Misplaced popup menus: https://bugreports.qt.io/browse/QTBUG-60932

# QtQuick Controls 2

* Dialog buttons order is wrong for Material: https://bugreports.qt.io/browse/QTBUG-58060
  **PARTIALLY FIXED, 5.9.0**
* Roboto doesn't support all languages, should fallback to Noto: https://bugreports.qt.io/browse/QTBUG-59579

# QtWebEngine

* Crashes on Wayland, means that Liri Browser doesn't work on Wayland: https://bugreports.qt.io/browse/QTBUG-55384
* Crashes on Nouveau: https://bugreports.qt.io/browse/QTBUG-41242

# Solid

* udisks2 backend makes blocking dbus calls: https://bugs.kde.org/show_bug.cgi?id=380990

# Gtk+

While Liri OS is focused on Qt applications, we still want compatibility with Gtk+ applications.

* Bad app_id for Gtk+ apps: https://bugzilla.gnome.org/show_bug.cgi?id=769641

# Snap Online Services
* [build.snapcraft.io](https://build.snapcraft.io/) doesn't respect publishing rights for shared snaps: https://github.com/canonical-websites/build.snapcraft.io/issues/799
* [build.snapcraft.io](https://build.snapcraft.io/) doesn't allow building from branches other than `master`: https://github.com/canonical-websites/build.snapcraft.io/issues/440

# Snapcraft
* `qmake` plugin doesn't support choosing a custom Qt version: https://bugs.launchpad.net/snapcraft/+bug/1670146
* Cannot use snaps as build dependencies: https://bugs.launchpad.net/snapcraft/+bug/1677974