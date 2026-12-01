# Hollerbox: downloads

*(Formerly "Not ass call loader". Same app, new name; your sound library carries over.)*

A desktop app for managing electronic predator call sounds (FOXPRO-style calls such as the Prowler):
keep a library of your sounds, sort them by animal, choose what goes on the call, back up the call,
load it, and eject it safely.

## Download

Get the newest version from **[Releases](../../releases/latest)**:

- **Mac with Apple silicon** (M1 and newer): `…-Mac-Apple-silicon.dmg`
- **Mac with Intel**: `…-Mac-Intel.dmg`
- **Windows**: `…-Windows.zip`. Unzip it and run `Hollerbox.exe`.
  If Windows SmartScreen appears, click **More info → Run anyway**.
- **Fedora Linux**: `…-Fedora.rpm`. Double-click it to install.
- **Other Linux**: `…-Linux-other.tar.gz`. Unpack it and run `install.sh`.

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip: Apple M…" is Apple silicon,
"Processor: Intel" is Intel.

### Installing on a Mac (first time only)

The app isn't signed by Apple, so the first time you open it macOS says it
**"could not verify 'Hollerbox' is free of malware"**. To open it anyway:

1. Open the `.dmg` and drag **Hollerbox** onto the **Applications** folder.
2. Open the app from Applications. When the warning appears, click **Done** (not Move to Trash).
3. Open **System Settings → Privacy & Security**, scroll down to the line about
   "Hollerbox", and click **Open Anyway**. Enter your Mac's password if asked.

After that it opens normally. (Right-click → Open no longer skips this on newer macOS.)

If macOS instead says the app **"is damaged and can't be opened"**, open **Terminal** and run:

```
xattr -cr "/Applications/Hollerbox.app"
```

then open the app again.

The app checks here for new versions and tells you when one is out.

Your library starts empty. Your sounds stay on your own computer.
