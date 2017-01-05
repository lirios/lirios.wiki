# Project Announcement

We are proud to announce Liri, an OS and apps built with modern design and features.

Liri is a merge between [Hawaii](http://hawaiios.org), [Papyros](http://papyros.io) and the [Liri Project](https://github.com/liri-project).

Along with the project we are proud to announce the immediate availability of Liri OS 0.9.0, the QtQuick and Wayland based system.  This is a preview release, the culmination of the merger between Hawaii and Papyros that has started around July 2016.

## Workflow changes

* We use the [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow for development

## Infrastructure changes

* All repositories have an Arch Linux based Travis continuous integration and run tests
* Continuous integration builds with gcc and clang with clazy level 1, it also build Arch Linux packages and upload artifacts to Bintray
* Continuous integration install Liri dependencies from artifacts uploaded to Bintray
* Fast and lightweight [CI](https://github.com/lirios/ci) written in Go and running on our server, builds the Arch Linux packages archive and ISO images

## Code changes

### Fluid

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

### Vibe

Vibe is our support library for the shell and applications.
It is the merge between [libhawaii](https://github.com/hawaii-desktop/libhawaii) and [libpapyros](https://github.com/papyros/libpapyros).

* Qt-style wrapper of GSettings that provides a nice settings API based on schemas with change notifications
* Qt-style API for freedesktop.org notification clients
* Enhanced `QList` that provides a model with change notifications for QML
* Formatting functions
* QML wrapper around `KWallet`
* QML plugin to access storage devices and batteris
* QML plugin for freedesktop.org notification servers
* QML plugin for freedesktop.org notification clients
* QML plugin for MPRIS2 clients
* QML plugin to implement PolicyKit agent
* QML plugin for PulseAudio support
* QML plugin for NetworkManager support
* CLI notifications client
