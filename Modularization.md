Flatpak made clear that we need to modularize more.

## Vibe

Vibe contains QML modules that are mostly used by the shell with dependencies to
a lot of libraries such as networkmanager-qt, modemmanager-qt, policy kit, pulseaudio etc...
It also has a couple of libraries that are needed by most core apps such as VibeCore and VibeGSettings.

The idea is to move VibeCore to a repository called libliri and split the library into:

* Core
* DBusService
* Notifications

VibeGSettings would go into its own repository called qtgsettings.

## Workspace

The workspace repository contains desktop menu, GSettings schemas, Qt platform theme plugin, screenshot and screencast, with the most notable dependency being QtGStreamer.

The Qt platform theme plugin really need to be moved to its own repository and depend only on qtgsettings.
At this point the workspace repository would be left with a few things, so desktop menu and GSettings schemas could go into liri-shell and the screenshot and screencast utilities in their repository.