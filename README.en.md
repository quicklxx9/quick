# Quick

[中文](README.zh-CN.md)

A cross-platform window switcher and search tool. Invoke a floating panel with a global hotkey to find, switch, and close windows. Supports slash commands, app aliases, and license activation.

## Positioning

| Item | Description |
| --- | --- |
| Platforms | macOS, Windows (some features differ by platform) |
| Interaction | Global hotkey floating panel + system tray menu |
| Search | Filter by app name, window title, pinyin, or window alias |
| Language | Chinese / English / follow system |

## Core Features

### Window list & search

- List visible windows (icon, app name, title, pinyin, window alias, etc.)
- Instant keyword filtering; multiple words match together
- App aliases: type a short key to match the configured app
- Navigate with arrow keys, activate with Enter; optional hover selection
- Themes: light / dark / follow system; optional rounded UI

### Show & hide

- Configurable show/hide hotkey (default Alt+Space)
- Esc to hide (optional)
- Double-tap a modifier (Ctrl / Alt / Shift / Meta) to show or hide
- Can replace system Cmd+Tab (macOS) or Alt+Tab (Windows); optional live preview while switching
- Launch at login; tray menu (Settings / Quit)

### Configurable hotkeys

Each can be customized and enabled or disabled individually:

- Clear search
- Close the selected window (license required)
- Show/hide panel
- Hide panel

## Slash Commands

Type `/` in the search box to list commands:

| Command | Action | License |
| --- | --- | --- |
| `/close` | Close windows matching the keyword | Pro |
| `/exit` | Quit apps matching the keyword; with no keyword, quit Quick | Free |
| `/setting` | Open settings | Free |
| `/alias` | Show configured app aliases; Enter to apply | Free (quota limited) |
| `/name "alias"` | Set an alias for the selected window | Pro |
| `/count` | Count windows (optional keyword filter) | Free |
| `/top` | Count windows per app, sorted descending | Free |
| `/help` | Show command and hotkey help | Free |

Free features include settings, help, stats, sorting, and normal keyword search. Pro features include window aliases, batch close, and the close-window hotkey. Commands remain visible without a license; running a Pro command prompts for activation.

## Settings

| Tab | Contents |
| --- | --- |
| General | Hover, preview, system Tab replacement, logging, launch at login, double-tap wake, theme, rounded corners, hotkeys |
| App aliases | Search shorthand → app name mappings |
| Language | Chinese / English / follow system |
| License | Machine serial, license status, activation |
| About | App name, version, build info, feedback email |
| Help | Commands and hotkey reference |

## License

- Local activation based on the machine serial number
- Free tier: up to 3 app aliases; unlimited after activation
- Without a license, keyword search is disabled if aliases exceed the free quota (settings remain available)

## Non-goals (current)

- No cloud sync for settings or aliases
- Not a full window manager (no snap layouts, multi-desktop orchestration, etc.)
