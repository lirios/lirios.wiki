We are proud to announce Liri, an OS and apps built with modern design and features.

Liri is the merge between [Hawaii](http://hawaiios.org), [Papyros](http://papyros.io) and the [Liri Project](https://github.com/liri-project).

Along with the project we are proud to announce the immediate availability of Liri OS 0.9.0, the QtQuick and Wayland based system.  This is a preview release, the culmination of the merger between Hawaii and Papyros that has started around July 2016.

Development of Liri OS 0.10.0 has already been started, the release date planned is the first week of February 2017. More on this later.

Distributions that ships Hawaii and/or Papyros should read [how to migrate](https://github.com/lirios/lirios/wiki/Distro-Migration) their packages.

## Workflow changes

* We use the [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow for development

## Infrastructure changes

* All repositories have an Arch Linux based Travis continuous integration and run tests
* Continuous integration builds with gcc and clang with clazy level 1, it also build Arch Linux packages and upload artifacts to Bintray
* Continuous integration install Liri dependencies from artifacts uploaded to Bintray
* Fast and lightweight [CI](https://github.com/lirios/ci) written in Go and running on our server, builds the Arch Linux packages archive and ISO images

## Code changes

### Fluid

[Repository](https://github.com/lirios/fluid)

Fluid is our toolkit for cross-platform and responsive applications that supports Material Design and optionally the Microsoft Universal design language.

It replaces [qml-material](https://github.com/papyros/qml-material) which was using QtQuick Controls 1.

* Supports QtQuick Controls 2.
* Full Material Design support.
* Ships Material Design icons.
* Almost all qml-material components are now available.
* Improved ListItem API.
* Sort filter model.
* Standardized spacing and margins.
* Typography components.
* Per-project QMake installation.
* Demo application.
* Initial API documentation.
* Application store friendly license (MPL v2).

### QtAccountsService

[Repository](https://github.com/lirios/qtaccountsservice)

A Qt-style wrapper around Freedesktop.org Accounts Service.

It is the continuation of [qtaccountsservice](https://github.com/hawaii-desktop/qtaccountsservice) from Hawaii.

### Vibe

[Repository](https://github.com/lirios/vibe)

Vibe is our support library for the shell and applications.

It is the merge between [libhawaii](https://github.com/hawaii-desktop/libhawaii) and [libpapyros](https://github.com/papyros/libpapyros).

* Qt-style wrapper of GSettings that provides a nice settings API based on schemas with change notifications
* Qt-style API for freedesktop.org notification clients
* Enhanced `QList` that provides a model with change notifications for QML
* Formatting functions
* QML wrapper around `KWallet`
* QML plugin to access storage devices and batteries
* QML plugin for freedesktop.org notification servers
* QML plugin for freedesktop.org notification clients
* QML plugin for MPRIS2 clients
* QML plugin to implement PolicyKit agent
* QML plugin for PulseAudio support
* QML plugin for NetworkManager support
* CLI notifications client

### Shell

[Repository](https://github.com/lirios/shell)

A Wayland compositor written with QML that delivers smooth animations and an easy to use UX.
It is the continuation of [hawaii-shell](https://github.com/hawaii-desktop/hawaii-shell) with some elements backported from [papyros-shell](https://github.com/papyros/papyros-shell).

* Material Design decorations for Qt applications
* Supports wl_shell and xdg_shell_v5 Wayland protocols
* Customizable keyboard shortcuts
* Multimedia keys to control volume and players are supported
* MPRIS support
* Notifications support
* Devices list
* Batteries information
* Wired and wireless networks controls with NetworkManager
* PulseAudio volume control
* Automatically run autostart programs at boot
* Frequently used applications list

### Workspace

[Repository](https://github.com/lirios/workspace)

Base applications and settings.
It is the continuation of [hawaii-workspace](https://github.com/hawaii-desktop/hawaii-workspace).

* Qt platform theme plugin
* Screenshot application
* Screencaster CLI application
* Freedesktop.org menu definition

### Themes

[Repository](https://github.com/lirios/themes)

The themes here provide a unified look and feel for GRUB, Plymouth and SDDM.

### Wallpapers

[Repository](https://github.com/lirios/wallpapers)

Default wallpapers for Liri OS.