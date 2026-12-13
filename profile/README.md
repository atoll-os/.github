<p align="center"><img src="atoll-logo.svg" width="96" alt="Atoll logo"></p>
<h1 align="center">Atoll</h1>

**Atoll is a phone OS on Debian with GNOME Shell Mobile and GNOME's apps.** It is made first for the OnePlus 6T
(`fajita`) and grew out of [VibeOS](https://github.com/pulpoff/vibeos): what is useful there is taken over, in
GNOME's design.

| Repository | What it is |
|---|---|
| [atoll](https://github.com/atoll-os/atoll) | the OS: session, shell extension, packaging, image, tests |
| [gnome-shell-mobile](https://github.com/atoll-os/gnome-shell-mobile) | GNOME Shell Mobile with Atoll's patches, each meant to go upstream |
| [gnome-clocks](https://github.com/atoll-os/gnome-clocks) | GNOME Clocks with alarms that wake a sleeping phone |
| [gnome-control-center](https://github.com/atoll-os/gnome-control-center) | GNOME Settings that changes the phone's PIN and unlocks the keyring with it |
| [gnome-software](https://github.com/atoll-os/gnome-software) | GNOME Software on gnome-software-next, with Atoll's patches |
| [gnome-initial-setup](https://github.com/atoll-os/gnome-initial-setup) | GNOME Initial Setup for a phone's first start: early work |
| [priel](https://github.com/atoll-os/priel) | touch-first Adwaita widgets on GTK 4 and libadwaita |
| [linux-fajita](https://github.com/atoll-os/linux-fajita) | mainline Linux for the OnePlus 6T, based on sdm845-mainline |
| [linux-m7](https://github.com/atoll-os/linux-m7) | mainline Linux for the HTC One M7, based on the APQ8064 mainline tree: an early armhf port |
| [atoll-archive](https://github.com/atoll-os/atoll-archive) | the apt and Flatpak archive, [on GitHub Pages](https://atoll-os.github.io/atoll-archive/) |

Forks of GNOME apps are patch series on the upstream release, listed in each fork's `PATCHES.md`.

Atoll is early work: expect rough edges. The first image for the 6T is
[Atoll 0.2 Preview 1](https://github.com/atoll-os/atoll/releases/tag/image%2Ffajita%2F0.2.0-preview1), a pre-release;
read its `INSTALL-fajita.txt` first, installing erases the phone.
