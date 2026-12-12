# Debian 12 + KDE Plasma 5.27: fingerprint login and lock-screen unlock

End-to-end setup for the FocalTech FT9366 (`2808:a658`) on **Debian 12
(bookworm)** with **KDE Plasma 5.27.5**, **SDDM 0.19** and the community
libfprint fork from [`tattwamashi/libfprint`](https://github.com/tattwamashi/libfprint/tree/ft9366).
This is the exact configuration tested on the ASUS VivoBook S5602ZA in this
entry:

- **SDDM login** with the fingerprint, after pressing Enter on an empty password
  field.
- **Plasma lock-screen unlock** with the fingerprint, same empty-password
  gesture.
- Password fallback at every step; nothing is configured as `required`.

Plasma 5.27 has **no fingerprint UI** in the lock screen or in SDDM. Both
integrations below are plain PAM configuration on top of `fprintd`; the lock
screen shows no fingerprint icon and there is no "enroll" button in System
Settings for this sensor. That is expected. Plasma 6's native
`kde-fingerprint` service does not exist in 5.27.

The generic libfprint build/install/revert guide is
[docs/BUILD.md](../../docs/BUILD.md). This document only records the
Debian 12 + Plasma 5.27 specifics and the sequence that was actually verified.

## Contents

- [1. Safety and rescue](#1-safety-and-rescue)
- [2. Install the driver system-wide](#2-install-the-driver-system-wide)
- [3. Enroll and verify](#3-enroll-and-verify)
- [4. SDDM fingerprint login](#4-sddm-fingerprint-login)
- [5. Plasma 5.27 lock-screen unlock](#5-plasma-527-lock-screen-unlock)
- [6. Revert everything](#6-revert-everything)
- [7. Troubleshooting](#7-troubleshooting)
- [8. Tested versions and results](#8-tested-versions-and-results)
- [9. Security notes](#9-security-notes)

## 1. Safety and rescue

PAM mistakes can leave you unable to unlock the session. Before editing
anything:

- Keep a **root shell open** in another TTY (`Ctrl+Alt+F2`) or a second
  terminal, or at least know how to reach one.
- Back up every PAM file before editing it.
- Never use `required` for `pam_fprintd`; use `sufficient` or
  `[success=... default=ignore]` so the password always remains available.
- If the lock screen stops accepting anything, switch to a TTY, log in, and
  remove the file you added (commands in [section 6](#6-revert-everything)); or
  use `loginctl unlock-session` from the TTY.

The steps below were run from Konsole with `sudo`, keeping the original library
and the PAM backups under `/root`.

## 2. Install the driver system-wide

The PAM helpers needed later come from Debian packages:

```sh
sudo apt install fprintd libpam-fprintd pamtester
```

### 2.1 Build the fork

Use the fork and branch named in [`CREDITS`](CREDITS). At the time of testing
this was commit `06cda87` of branch `ft9366` (libfprint 1.94.100). Follow
[docs/BUILD.md](../../docs/BUILD.md) for dependencies, then:

```sh
git clone https://github.com/tattwamashi/libfprint.git
cd libfprint
git checkout ft9366
git log -1 --oneline        # 06cda87 at the time of writing

meson setup builddir \
  -Ddoc=false -Dgtk-examples=false -Dintrospection=false \
  --prefix=/usr
meson compile -C builddir
```

Do **not** pass `-Ddrivers=ft9366`. The default build keeps every upstream
driver, so any other fingerprint reader in the machine keeps working. Only the
new FT9366 driver is added.

### 2.2 Replace the distro library

Debian keeps libfprint at
`/usr/lib/x86_64-linux-gnu/libfprint-2.so.2.0.0`. Back it up first, then install
the fork over it:

```sh
SYSLIB=/usr/lib/x86_64-linux-gnu/libfprint-2.so.2.0.0

sudo systemctl stop fprintd
sudo cp -a "$SYSLIB" /root/libfprint-2.so.2.0.0.distrib
sudo meson install -C "$PWD/builddir"
sudo ldconfig

# fprintd is D-Bus activated; it will start on demand with the new library.
sudo pkill -9 -x fprintd
```

Check that `fprintd` really loads the new library and sees the sensor:

```sh
ldd /usr/libexec/fprintd | grep fprint
fprintd-list "$USER"
```

`fprintd-list` should print something like:

```text
found 1 devices
Device at /net/reactivated/Fprint/Device/0
Using device /net/reactivated/Fprint/Device/0
```

If it also lists fingerprints, a previous enrollment is still present; that is
fine, as long as the device name is `FocalTech FT9366 (RTS5811)`.

### 2.3 Pin the package

A normal `apt upgrade` would silently restore the distro libfprint and break the
sensor. Hold the package:

```sh
sudo apt-mark hold libfprint-2-2
```

Remember that this also blocks security updates to libfprint. To update, unhold,
reinstall, rebuild the fork against the new version, and install it again.

## 3. Enroll and verify

Enroll with the system `fprintd`, not with the private test daemon:

```sh
fprintd-enroll -f right-index-finger "$USER"
fprintd-verify -f right-index-finger "$USER"
fprintd-list "$USER"
```

Expected results: `enroll-completed` and `verify-match`.

Enrollment consistency matters much more than the matcher thresholds on this
sensor. Keep the **same finger and the same orientation for all 20 touches**;
when the tool asks to move the finger slightly, shift it 1-2 mm without
rotating. A rolled-finger enrollment produced a fragmented template in testing
and later failed almost every genuine touch.

If you change driver or want to start over, delete the old templates first:

```sh
fprintd-delete "$USER"
```

They live in `/var/lib/fprint/<user>/`.

## 4. SDDM fingerprint login

### 4.1 Back up and edit `/etc/pam.d/sddm`

```sh
sudo cp -a /etc/pam.d/sddm /root/sddm.pam.bak
```

Insert these two lines **immediately before** `@include common-auth`:

```pam
auth [success=1 new_authtok_reqd=1 default=ignore] pam_unix.so try_first_pass likeauth nullok
auth sufficient pam_fprintd.so
```

One way to do it non-interactively:

```sh
sudo sed -i '/^@include common-auth/i auth [success=1 new_authtok_reqd=1 default=ignore] pam_unix.so try_first_pass likeauth nullok\nauth sufficient pam_fprintd.so' /etc/pam.d/sddm
```

The auth block then looks like this (the rest of the file is unchanged):

```pam
#%PAM-1.0

# Block login if they are globally disabled
auth    requisite       pam_nologin.so
auth    required        pam_succeed_if.so user != root quiet_success

# auth    sufficient      pam_succeed_if.so user ingroup nopasswdlogin
auth [success=1 new_authtok_reqd=1 default=ignore] pam_unix.so try_first_pass likeauth nullok
auth sufficient pam_fprintd.so
@include common-auth
# gnome_keyring breaks QProcess
-auth   optional        pam_gnome_keyring.so
-auth   optional        pam_kwallet5.so

@include common-account
```

The first `pam_unix.so` line lets a typed password work normally. If the
submitted password is empty, it is ignored and `pam_fprintd.so` starts. A
successful scan stops the stack; a failed or timed-out scan falls through to the
normal `common-auth` password path.

Do **not** run `sudo pam-auth-update --enable fprintd` for this setup: on Debian
that edits `common-auth` globally, so every PAM service starts asking for a
fingerprint. The configuration above scopes the fingerprint to SDDM only.

### 4.2 Test before logging out

`pamtester` exercises the same PAM service without touching the session:

```sh
sudo apt install pamtester          # optional
pamtester sddm "$USER" authenticate
```

At `Password:` press **Enter with the field empty**, then touch the sensor. The
expected result is `pamtester: successfully authenticated`. Run it as your
normal user (the active-session verify action is allowed); running it under
`sudo` also works, because the PAM user is still your account.

### 4.3 Real test

Log out or reboot. In SDDM:

1. Leave the password field **empty** and press **Enter**.
2. Touch the enrolled finger when the sensor is waiting.

There is no fingerprint button or icon in SDDM 0.19; the empty Enter is the
trigger. Typing the password and pressing Enter still logs in normally.

**KWallet does not unlock with a fingerprint.** If you rely on KWallet, log in
with the password, or expect to unlock the wallet separately.

## 5. Plasma 5.27 lock-screen unlock

### 5.1 Why a separate PAM file is needed

`kscreenlocker` 5.27 authenticates against the PAM service **`kde`**, not
`kscreenlocker` and not `sddm` (the call is
`PamAuthenticator("kde", KUser().loginName())` in the 5.27 source). Debian 12
ships no `/etc/pam.d/kde`, so the lock screen falls back to the `other` service,
which contains only the password stack. That is why fingerprint unlock in the
lock screen does not work out of the box even after SDDM works.

Plasma 6 solved this differently: `kscreenlocker` ships a separate
`kde-fingerprint` service and an `Authenticators/Fingerprint=true` opt-in in
`~/.config/kscreenlockerrc`. None of that exists in 5.27; the PAM file below is
the 5.27 equivalent.

### 5.2 Create `/etc/pam.d/kde`

No such file existed on the tested system, so there is nothing to back up there.
If your system already has a `/etc/pam.d/kde`, save it first:

```sh
sudo cp -a /etc/pam.d/kde /root/kde.pam.bak
```

To revert on the tested system, delete the file and the lock screen returns to
the old `other` fallback.

```sh
sudo tee /etc/pam.d/kde >/dev/null <<'EOF'
#%PAM-1.0
# kscreenlocker (Plasma 5.27) authenticates against the "kde" service.
# Password first; submitting an empty password falls through to the fingerprint.
auth    [success=1 new_authtok_reqd=1 default=ignore]  pam_unix.so try_first_pass likeauth nullok
auth    sufficient      pam_fprintd.so
@include common-auth
@include common-account
@include common-password
@include common-session
EOF
```

The comments are not significant; the two auth lines and the includes are what
matter. The stack is deliberately the same as `/etc/pam.d/sddm`: password works
exactly as before, and an empty password starts `pam_fprintd`.

### 5.3 Test

Optionally test the PAM stack first (the live lock screen is the authoritative
test):

```sh
pamtester kde "$USER" authenticate
```

Then lock the session (`Ctrl+Alt+L` or the Leave menu) and:

1. Move the mouse or press a key so the password field appears.
2. Leave the field **empty** and press **Enter**.
3. A message from `pam_fprintd` asks for the finger
   (`Place your finger on ...`).
4. Touch the enrolled finger. The session unlocks.

This exact sequence was verified on the tested laptop. As with SDDM, there is no
fingerprint icon; password login remains available. If the scan times out or
does not match, the normal password prompt returns.

## 6. Revert everything

### Lock screen

```sh
sudo rm -f /etc/pam.d/kde
```

That restores the original behavior (the `other` fallback, password only). If a
backup existed on another system, restore it instead:

```sh
sudo cp -a /root/kde.pam.bak /etc/pam.d/kde
```

### SDDM

```sh
sudo cp -a /root/sddm.pam.bak /etc/pam.d/sddm
```

### Driver

```sh
sudo apt-mark unhold libfprint-2-2
sudo apt install --reinstall libfprint-2-2
sudo ldconfig
sudo pkill -9 -x fprintd
```

You can remove the test utility with `sudo apt remove pamtester`. Remove old
enrollments with `fprintd-delete "$USER"` **before** reverting the driver; after
restoring the distro libfprint the sensor is no longer usable.

## 7. Troubleshooting

**The sensor is not found at all.**

```sh
lsusb | grep -i 2808
fprintd-list "$USER"
ldd /usr/libexec/fprintd | grep fprint
```

If `ldd` points at a different libfprint, the install prefix or `ldconfig` is
wrong. A `--prefix=/usr/local` install next to the distro library is the usual
cause. Also check that `libfprint-2-2` is still on hold.

**`fprintd-list` works but PAM does not start the sensor.**

- Check the exact PAM file for the service that is failing:
  `/etc/pam.d/sddm` for login, `/etc/pam.d/kde` for the lock screen.
- `pamtester <service> "$USER" authenticate` with an empty password is the
  quickest check.
- Look at `journalctl -u fprintd -b` and `journalctl -b | grep -i fprint`.
- Make sure the PAM line is `sufficient`, not `required`.

**Lock screen rejects the password too.**

Switch to a TTY (`Ctrl+Alt+F2`), log in, and remove `/etc/pam.d/kde` (or restore
the backup). The lock screen will fall back to `other` at the next unlock
attempt. `loginctl unlock-session` can also release a stuck session.

**The finger is rejected repeatedly.**

Re-enroll following [section 3](#3-enroll-and-verify): same finger, same
orientation, 20 consistent touches. Delete the old template first. The FT9366
matcher is experimental; false rejects are expected.

**After a suspend/resume the sensor disappears.**

Try `sudo pkill -9 -x fprintd` and retry. If it happens every time, check
`lsusb` after resume and consider disabling USB autosuspend for `2808:a658`.
This was not observed on the tested unit.

## 8. Tested versions and results

| Component | Tested version |
| --- | --- |
| Laptop | ASUS VivoBook S5602ZA |
| Sensor | FocalTech FT9366 / Realtek RTS5811, `2808:a658`, `bcdDevice 1.10` |
| OS | Debian 12 (bookworm) |
| Kernel | `6.1.0-58-amd64` (driver measurements also on `6.1.0-54`) |
| Desktop | KDE Plasma 5.27.5, `libkscreenlocker5` 5.27.5-2 |
| Display manager | SDDM 0.19.0-5 |
| libfprint | 1.94.100 from `tattwamashi/libfprint`, branch `ft9366`, commit `06cda87` |
| fprintd | 1.94.2-2 |
| PAM module | `libpam-fprintd` 1.94.2-2 |
| Distro libfprint replaced | `libfprint-2-2` 1:1.94.5-1, held with `apt-mark` |

Results:

- System `fprintd`: `enroll-completed`, `verify-match`; the sensor is reported
  as `FocalTech FT9366 (RTS5811)`.
- SDDM: `pamtester sddm "$USER" authenticate` succeeded with empty password plus
  fingerprint, and a real reboot logged in with the fingerprint.
- Lock screen: empty Enter plus fingerprint unlocked a real Plasma 5.27
  session; the password path was kept and still works.
- Different-finger rejection and matching statistics are in the main
  [README.md](README.md).

## 9. Security notes

- This driver and its matcher are community, unaudited code. The 0/5
  different-finger result is a small sample, not a security guarantee. Treat
  fingerprint unlock as a convenience, not as a security boundary.
- Keep `pam_fprintd` as `sufficient` (or an equivalent non-fatal control). A
  `required` line turns a broken sensor into a lockout.
- Fingerprint login does not unlock KWallet.
- Holding `libfprint-2-2` blocks distro updates to libfprint; plan to rebuild
  the fork when the package is updated.
- Do not mix this library with FocalTech's proprietary libfprint build. Use one
  driver for the device.
