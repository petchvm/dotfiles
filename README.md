# dotfiles

## How it works

1. Each program gets a folder in this repo, and its real config file lives there.
2. A symlink at the location the program normally reads its config from points to that file.
3. Edit, commit, push. On a new machine, clone the repo and recreate the symlinks.

## Create Symbolic Links

- `[link_name]` is the path where the program looks for its config. This is the symlink being created, so nothing should exist there yet.
- `[target]` is the real file or folder in this repo that the link points to.

Example for the PowerShell profile on Windows: `[link_name]` is `$PROFILE` and `[target]` is `$HOME\dotfiles\powershell\Microsoft.PowerShell_profile.ps1`.

**Linux/WSL:**
```bash
ln -s [target] [link_name]
```
Example: `ln -s /mnt/c/Users/petchvm/Downloads/ ~/downloads`

**Windows (CMD - Run as Administrator):**
```powershell
mklink /D [link_name] [target]
```

Example: `mklink /D C:\Users\petchvm\downloads C:\Users\petchvm\Downloads`

**Windows (PowerShell - Run as Administrator):**

```powershell
New-Item -ItemType SymbolicLink -Path [link_name] -Target [target]
```

Example: `New-Item -ItemType SymbolicLink -Path $PROFILE -Target $HOME\dotfiles\powershell\Microsoft.PowerShell_profile.ps1`

**Notes:**
- Windows requires admin privileges for symbolic links, unless Developer Mode is on (Settings > Privacy & security > For developers)
- `/D` flag is for directories (omit for files)

---

## Windows Terminal

The config is `windows-terminal/settings.json`. Every setting in it is explained in `windows-terminal/SETTINGS.md`. Linking only `settings.json` makes profiles added in the UI disappear after a restart and breaks hot-reload when editing the file in an editor, so copy it instead of symlinking.

**Install (PowerShell):**
```powershell
Copy-Item $HOME\dotfiles\windows-terminal\settings.json $env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json
```

**Save changes made in Windows Terminal back to the repo (PowerShell):**
```powershell
Copy-Item $env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json $HOME\dotfiles\windows-terminal\settings.json
```

**Notes:**
- Needs the FantasqueSansM Nerd Font installed and PowerShell 7 (`pwsh.exe`).
- Preview builds use the `Microsoft.WindowsTerminalPreview_8wekyb3d8bbwe` folder instead.

## PowerShell

The profile is `powershell/Microsoft.PowerShell_profile.ps1`. It only sets two aliases (`x` for `explorer.exe`, `c` for `code`), so PowerShell starts fast. `$PROFILE` is the path PowerShell 7 reads on startup, so the link goes there.

**Allow local scripts first (PowerShell), once per computer:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Without a policy set, Windows clients default to Restricted, which blocks the profile from loading. This writes a `powershell.config.json` next to the profile, which is not kept in this repo.

**Check for an existing profile first (PowerShell):**
```powershell
Test-Path $PROFILE
```
If this prints `True`, move or merge that file before linking, because the link path must not exist yet.

**Create the folder if needed (PowerShell):**
```powershell
New-Item -ItemType Directory -Force (Split-Path $PROFILE)
```

**Link it (PowerShell - Run as Administrator):**
```powershell
New-Item -ItemType SymbolicLink -Path $PROFILE -Target $HOME\dotfiles\powershell\Microsoft.PowerShell_profile.ps1
```

**Notes:**
- Open a new PowerShell tab afterwards so the profile loads.
