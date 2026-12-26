# Scoop bucket for BACnetIO

[BACnetIO](https://github.com/Wobi848/bacnetio) is a free BACnet explorer and browser tool for
building automation. With [Scoop](https://scoop.sh) it installs on Windows without administrator
rights:

```powershell
scoop bucket add wobi848 https://github.com/Wobi848/scoop-bucket
scoop install wobi848/bacnetio
```

Update to the newest release:

```powershell
scoop update
scoop update bacnetio
```

`.github/workflows/excavator.yml` looks for a new release once a day and updates the manifest.
