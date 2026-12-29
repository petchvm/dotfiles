# dotfiles

Each program has a folder here that holds its real config file. The computer either links to that file or keeps a copy of it.

| File | Goes to | How |
| --- | --- | --- |
| `windows-terminal/settings.json` | Windows Terminal's `LocalState` folder | Copy |
| `powershell/Microsoft.PowerShell_profile.ps1` | `$PROFILE` | Link |
| `mpv/mpv.conf` | mpv's `portable_config` folder in Scoop | Link |
| `kanata/kanata.kbd` | `$HOME\Kanata` | Link |
| `claude/CLAUDE.md` | `~/.claude` | Link |
| `claude/settings.json` | `~/.claude` | Copy |

Linked files stay in sync, so just commit and push after editing. Copied files have to be saved back to the repo first.

## Before you start

- Install Windows Terminal, PowerShell 7, the FantasqueSansM Nerd Font, and mpv with Scoop.
- Clone this repo to `$HOME\dotfiles`.
- Run every command below in PowerShell 7. The link commands need it to run as administrator, unless Developer Mode is on (Settings > Privacy & security > For developers).
- If a config file already exists, move or merge it first. A link fails if something is already there, and a copy overwrites it.

## Windows Terminal

Copied because linking `settings.json` makes profiles added in the UI disappear after a restart and breaks hot-reload.

**Install:**
```powershell
Copy-Item $HOME\dotfiles\windows-terminal\settings.json $env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json
```

**Save changes back to the repo:**
```powershell
Copy-Item $env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json $HOME\dotfiles\windows-terminal\settings.json
```

Preview builds use the `Microsoft.WindowsTerminalPreview_8wekyb3d8bbwe` folder instead.

### Add this computer's Ubuntu

Each Ubuntu install gets its own ID. Without an entry for it, Ubuntu can go missing from the dropdown.

1. Print the ID:

   ```powershell
   Get-ChildItem "$env:LOCALAPPDATA\Microsoft\Windows Terminal\Fragments\Microsoft.WSL\*.json" | ForEach-Object { (Get-Content -LiteralPath $_.FullName -Raw | ConvertFrom-Json).profiles } | Where-Object guid | Select-Object name, guid
   ```

2. If the ID is not in `windows-terminal/settings.json` yet, add this next to the other Ubuntu entries in `profiles.list` (keep the curly braces around the ID):

   ```json
   {
     "guid": "PASTE-ID-HERE",
     "name": "Ubuntu",
     "source": "Microsoft.WSL"
   },
   ```

3. Run the install command again, then commit and push.

Do not delete the Ubuntu, Git Bash or Azure Cloud Shell entries. The Terminal hides the ones a computer does not have, and will not create a deleted one again on a computer that does.

## PowerShell

Adds two aliases: `x` for `explorer.exe` and `c` for `code`.

**Allow local scripts, once per computer:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Create the folder and link the profile:**
```powershell
New-Item -ItemType Directory -Force (Split-Path $PROFILE)
New-Item -ItemType SymbolicLink -Path $PROFILE -Target $HOME\dotfiles\powershell\Microsoft.PowerShell_profile.ps1
```

Open a new tab afterwards so the profile loads.

## mpv

```powershell
New-Item -ItemType SymbolicLink -Path $HOME\scoop\apps\mpv\current\portable_config\mpv.conf -Target $HOME\dotfiles\mpv\mpv.conf
```

Scoop keeps `portable_config` when mpv updates, so the link stays. Link only the file, not the folder, because mpv also saves watch positions and cache there.

## Kanata

Tapping Caps Lock sends Backspace, and holding it turns on a navigation layer.

Needs Kanata 1.13.0 or newer. Older versions reject `windows-sync-keystates none` and will not load the config.

Download it from the [releases page](https://github.com/jtroo/kanata/releases/), put `kanata_windows_gui_winIOv2_x64.exe` in `$HOME\Kanata`, then link the config next to it:

```powershell
New-Item -ItemType SymbolicLink -Path $HOME\Kanata\kanata.kbd -Target $HOME\dotfiles\kanata\kanata.kbd
```

To start it with Windows, hold Alt and drag the `.exe` into `shell:startup` to make a shortcut, or better, create a task in Task Scheduler. In a task, set `Start in` to the `Kanata` folder, because Kanata loads `kanata.kbd` from the folder it starts in.

## Claude Code

`CLAUDE.md` holds the instructions Claude follows in every project. `settings.json` keeps Claude's name out of commits and pull requests. It is copied because Claude Code also writes to it, and there are bug reports about links to it breaking.

**Install:**
```powershell
New-Item -ItemType Directory -Force $HOME\.claude
New-Item -ItemType SymbolicLink -Path $HOME\.claude\CLAUDE.md -Target $HOME\dotfiles\claude\CLAUDE.md
Copy-Item $HOME\dotfiles\claude\settings.json $HOME\.claude\settings.json
```

**Save changed settings back to the repo:**
```powershell
Copy-Item $HOME\.claude\settings.json $HOME\dotfiles\claude\settings.json
```

- Start a new session afterwards so Claude reads the instructions.
- Cloud sessions do not read `~/.claude`, so Claude adds its name there. To avoid that, commit a `.claude/settings.json` with the same `attribution` block to the repo you work on, and a `CLAUDE.md` if the instructions should apply too.
- Only add files written by hand. The rest of `~/.claude` holds conversations, caches and sometimes the login, and does not belong in a repo, not even a private one.

## Making other links

`[link_name]` is where the program looks for its config, and `[target]` is the real file or folder.

**PowerShell:**
```powershell
New-Item -ItemType SymbolicLink -Path [link_name] -Target [target]
```

**CMD (`/D` is for folders, leave it out for files):**
```bat
mklink /D [link_name] [target]
```

**Linux/WSL:**
```bash
ln -s [target] [link_name]
```
