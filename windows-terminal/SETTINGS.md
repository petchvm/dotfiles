# Windows Terminal settings

## Files

| Path | What it is | How it gets to the computer |
| --- | --- | --- |
| `windows-terminal/settings.json` | Windows Terminal settings | Copied into the Terminal's `LocalState` folder |
| `powershell/Microsoft.PowerShell_profile.ps1` | PowerShell 7 profile, two aliases (`x` runs `explorer.exe`, `c` runs `code`) | Symlinked to `$PROFILE` |
| `mpv/` | mpv config | Linked, see the main README |

`settings.json` is copied, not symlinked, because a symlinked file loses profiles added in the Terminal UI and breaks live reload. Copy changes made in the UI back into the repo with the command in the main README.

## New computer

1. Install Windows Terminal, PowerShell 7 and the FantasqueSansM Nerd Font.
2. Clone this repo to `$HOME\dotfiles`.
3. Allow local scripts so the profile loads: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
4. Copy the settings: `Copy-Item $HOME\dotfiles\windows-terminal\settings.json $env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json`
5. Link the profile (admin PowerShell): `New-Item -ItemType SymbolicLink -Path $PROFILE -Target $HOME\dotfiles\powershell\Microsoft.PowerShell_profile.ps1`
6. Install Ubuntu with WSL if needed, then add its ID (see below).

### Add this computer's Ubuntu

Each Ubuntu install gets its own ID, so a new computer or a reinstall needs its own entry. Without it, Ubuntu can go missing from the dropdown.

1. Print the ID (PowerShell):

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\Windows Terminal\Fragments\Microsoft.WSL\*.json" | ForEach-Object { (Get-Content -LiteralPath $_.FullName -Raw | ConvertFrom-Json).profiles } | Where-Object guid | Select-Object name, guid
```

2. If that ID is not in `windows-terminal/settings.json` yet, add this block to `profiles.list`, next to the other Ubuntu entries, with the ID filled in (keep its curly braces):

```json
{
  "guid": "PASTE-ID-HERE",
  "name": "Ubuntu",
  "source": "Microsoft.WSL"
},
```

3. Copy the settings again (step 4 above), then commit and push.

Keep the entries for other computers. The Terminal ignores IDs it does not find, so only one Ubuntu shows up.

## Top level

- `$schema`: lets editors validate the file and suggest setting names.
- `defaultProfile`: the profile for new windows and tabs. The ID is the PowerShell 7 profile.
- `initialCols`, `initialRows`: new window size in characters, 120 by 30.
- `centerOnLaunch`: opens the window centered on the screen.
- `copyOnSelect`: copies text to the clipboard as soon as a mouse selection ends. Keyboard selections still need an explicit copy.
- `copyFormatting`: `none` copies plain text only, without colors or fonts.
- `wordDelimiters`: characters that stop a double click selection. `/`, `\`, `-`, `.` and `:` are left out so a double click selects a whole path, file name or URL. Spaces still break words.

## Actions and keybindings

- `ctrl+shift+k`: clears the screen and all scrollback.
- `ctrl+f12`: toggles focus mode, which hides the tab bar and title bar.

All other keys use the Terminal defaults.

## profiles.defaults

- `colorScheme`: `Gruvbox Dark Hard (base16)`, defined under `schemes`.
- `font.face`, `font.size`: FantasqueSansM Nerd Font at size 16. The font must be installed on each computer.
- `scrollbarState`: `visible` keeps the scrollbar always shown.
- `historySize`: 20000 lines of scrollback per tab (default 9001, maximum 32767).

## profiles.list

- PowerShell: runs `pwsh.exe -NoLogo` (PowerShell 7 without the welcome banner).
- Windows PowerShell and Command Prompt: the built-in Windows shells, kept visible in the dropdown.
- Ubuntu (WSL, one entry per computer), Git Bash and Azure Cloud Shell: stubs that let the Terminal list those shells. On a computer without them the entry is ignored and does not appear in the dropdown. Do not delete a stub from a computer that has the shell: the Terminal remembers it already generated the profile and will not create it again.

## schemes

`Gruvbox Dark Hard (base16)` uses the base16 slot layout, where each of the 16 slots has a fixed role.

| Role | Color | Base16 slot |
| --- | --- | --- |
| background, black | `#1D2021` | base00 |
| selection background | `#504945` | base02 |
| foreground, cursor, white | `#D5C4A1` | base05 |
| red | `#FB4934` | base08 |
| green | `#B8BB26` | base0B |
| yellow | `#FABD2F` | base0A |
| blue | `#83A598` | base0D |
| purple | `#D3869B` | base0E |
| cyan | `#8EC07C` | base0C |
| bright black | `#665C54` | base03 |
| bright white | `#FBF1C7` | base07 |

The bright red, green, yellow, blue, purple and cyan match the normal ones.
