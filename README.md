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

## Claude Code

`claude/CLAUDE.md` holds the instructions Claude follows in every project, and `claude/settings.json` keeps Claude's name out of commits and pull requests. The terminal version and the Code tab of the desktop app read both from `~/.claude`. Claude Code also writes to `settings.json` itself, and there are bug reports about links to that file breaking, so copy it instead of symlinking.

**Create the folder if needed (PowerShell):**
```powershell
New-Item -ItemType Directory -Force $HOME\.claude
```

**Link the instructions (PowerShell - Run as Administrator):**
```powershell
New-Item -ItemType SymbolicLink -Path $HOME\.claude\CLAUDE.md -Target $HOME\dotfiles\claude\CLAUDE.md
```

**Copy the settings (PowerShell):**
```powershell
Copy-Item $HOME\dotfiles\claude\settings.json $HOME\.claude\settings.json
```

**Save changed settings back to the repo (PowerShell):**
```powershell
Copy-Item $HOME\.claude\settings.json $HOME\dotfiles\claude\settings.json
```

**Notes:**
- If either file already exists in `~/.claude`, merge it first. The link path must not exist yet, and the copy overwrites.
- Start a new session afterwards so Claude reads the instructions.
- Cloud sessions do not read `~/.claude`, so Claude adds its name to commits and pull requests there. To avoid that, commit a `.claude/settings.json` with the same `attribution` block to the repo you work on, and a `CLAUDE.md` if the instructions should apply too.
- Only add files written by hand. The rest of `~/.claude` holds conversations, caches and sometimes the login, and does not belong in a repo, not even a private one.
