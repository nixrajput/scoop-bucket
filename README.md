# nixrajput/scoop-bucket

One Scoop bucket for the command-line tools of [nixrajput](https://github.com/nixrajput). Scoop is an installer for Windows.

Add the bucket once:

```powershell
scoop bucket add nixrajput https://github.com/nixrajput/scoop-bucket
```

Then install a tool:

| Tool | Install | Status |
| --- | --- | --- |
| [siphon](https://github.com/nixrajput/siphon) - backup, restore and sync for databases | `scoop install nixrajput/siphon` | available |
| [keepwake](https://github.com/nixrajput/keepwake) - keeps your computer awake | `scoop install nixrajput/keepwake` | available |

This bucket was `nixrajput/scoop-siphon` before. If you added it with that address, you do not have to do anything. GitHub forwards the old address.

The release of each tool writes its `.json` file here, in the root folder. Do not edit these files by hand. Do not add a folder with the name `bucket`, because Scoop then ignores the files in the root.
