# What's different from Debian Live

### Grub Menu


### Desktop Environment

- GNOME Tweaks


### Updated Apps

- Ptyxis replaces Gnome Terminal as the default terminal app

### New App

- All applications below were installed with flatpak:
  - VLC
  - ...


### Default user accounts




With the default settings, a VivienneOS stick differs from the Debian 13 Live GNOME ISO it's built from in these ways. Section 4 says where to change each one.

### System and safety:

- Changes are saved on the stick, instead of a throwaway session that resets at every boot.
- There's no automatic login, and no password-less `sudo`.
- Debian's disk-erasing installer (Calamares) is removed, and so is `unattended-upgrades`.
- The ufw firewall is on. It blocks incoming connections, except mDNS, so printers and casting devices are still found.
- The kernel is held. `routine-update` installs updates (Flatpak apps included) and checks the boot image afterwards, `kernel-update` moves to a new kernel, and a backup boot image is kept on the stick.
- GNOME Software's automatic updates are off, since `routine-update` does that job.
- The computer is named `vivienne` instead of `debian`. The time zone is America/Los_Angeles, and the hardware clock is set to local time for dual booting with Windows.

### Boot menu:

- The default entry saves changes. A Private session (read-only) entry forgets everything at shutdown, keeps off the PC's swap and wipes memory.
- Advanced options has Run from RAM, Private session run from RAM, Discrete GPU off (blocks `nouveau` and powers the NVIDIA card off) and Firmware settings.
- The menu runs at 1024×768, so its text is readable on 4K screens. Secure Boot blocks custom fonts.

### Accounts:

- There are two accounts instead of "Debian Live user": `user` without `sudo` for everyday use, and `admin` with `sudo`. When `user` needs admin rights, GNOME asks for admin's password.
- Each has a Vivi account picture: blue for `user`, red with a bow for `admin`.

### Desktop and apps:

- Desktop icons (Desktop Icons NG), an Applications menu at the top left, and the Extensions app.
- Secrets (password manager), GNOME Tweaks, and Flatpak with Flathub in GNOME Software. VLC comes installed from Flathub.
- Ptyxis replaces GNOME Terminal, which is removed. It shows in the dock and app grid as "Terminal" with the classic terminal icon (its About window still says Ptyxis), opens with Ctrl+Alt+T, and has a "Vivienne" profile (Campbell colours, dark style).
- In Files, right-clicking adds "Open in Terminal" (Ptyxis) and "New Empty File".
- The keyboard layouts are English (US) first, then Japanese (Anthy).
- The pinned apps are Firefox, Files, Text Editor, Terminal, VLC, Secrets and Software.

### Look:

- The Vivi wallpaper on the desktop and lock screen, and the VivienneOS wordmark on the login screen.
- A teal accent colour, and minimise and maximise buttons next to close.
