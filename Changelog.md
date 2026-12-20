# Changelog

All notable changes to this project are documented in this file.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]

### Added
- **Volume per button**: the edit dialog has a *Volume* slider (0–200 %, 100 % = unchanged) that also applies to the preview; the value is saved per button and moves with the button on drag & drop
- **Master volume**: slider with percentage at the right end of the transport bar; a click on the speaker mutes and restores the previous volume; persisted in `data.json`
- **Output device**: *Playback → Output device* lists the active playback devices (Windows default device or a fixed one); switching keeps the current sound playing; persisted in `data.json`. If the chosen device is missing at startup or is unplugged during playback, playback moves to the Windows default device and a status message says so

- **Button modes**: *Normal* (stops the previous sound), *Overlay* (plays on top, e.g. a horn over the music) and *Hold* (plays while the mouse button, key, hotkey or MIDI pad is held)
- **Fade in / fade out per button** (0–10 s), sample-accurate; a fade-out also starts by itself before the end marker
- **Ducking for announcements**: the 🎙 button (Ctrl+D) lowers the music bus to an adjustable level with a smooth ramp; optionally while overlay sounds play and while a microphone is above a threshold (*Playback → Ducking …* with a live level meter)
- **Progress on the tiles**: a bar and the remaining time on every playing button; the status shows position / length and a countdown, red in the last 10 s
- **Quick search** (Ctrl+F, *Edit → Search …*): finds buttons in all tabs and playlist tracks; Enter plays, Shift+Enter shows the button
- **Global hotkeys and MIDI** (*Control → Hotkeys & MIDI …*): per button in the edit dialog (hotkey capture, MIDI learn) and for app-wide actions (stop, resume, ducking, volume, mute, playlist, tabs, score); a MIDI fader / knob can drive the master volume. Hotkeys need a modifier other than Shift alone, or F13–F24
- **Statistics and play log** (*Control → Statistics & log …*): play count and last play per button (now saved), a local CSV log in `%APPDATA%\SoundBoard\playlog.csv` with export, clear and reset; logging can be switched off
- **Profiles** (*File → Profile*): several sets of tabs and playlist (e.g. home game, season party), new / copy / rename / delete; stored in `%APPDATA%\SoundBoard\profiles`
- **Folder sync** (*Tab → Sync with a folder …*): new audio files in the folder show up as buttons automatically (folder import enables it); nothing is ever removed
- **Waveform in the edit dialog**: drag in the waveform to move the start / end marker; the trimmed parts are shaded
- **Scoreboard** (Ctrl+P, *Control → Scoreboard …*): volleyball counting (25 / 15 points, two ahead, sets to win), set ball / match ball, undo, swap sides; a point plays a random jingle from the team's tab or the set ball / match ball / set won / match won sound; the running match survives a restart
- **Web remote**:
  - live updates via server-sent events (falls back to polling), progress and countdown on the buttons, ducking button and master volume
  - all texts in the app's language; installable as a home-screen app (manifest, icon) and *Keep the screen on* (Wake Lock, needs HTTPS in most browsers)
  - guest password that only sees and plays chosen tabs (no playlist, volume or score)
  - *Score* tab and a full-screen hall display at `/score`
  - `Authorization: Bearer <password>` for Stream Deck and scripts (see README)
- **Unit tests** in `tests/SoundBoard.Tests` (xUnit): score rules, hotkey parsing, CSV, password hashing, M3U, folder sync, fades and an end-to-end test of the web server

### Changed
- **Folder import, drag & drop and file dialogs** accept MP3, WAV, M4A, AAC, WMA, FLAC and AIFF
- `MainWindow` is split into partial files by topic (playback, status & search, control, library, web, score)
- **Audio engine**: playback uses NAudio (WASAPI) instead of the WPF `MediaPlayer`; files are opened off the UI thread, crossfades are sample-accurate, and besides MP3 also WAV, AIFF and Media-Foundation formats (e.g. M4A, WMA) play

---

## [1.2.0] – 2026-12-06

### Added
- **Web interface for phones and tablets**: built-in web server (*Network → Network remote control …*) that shows all tabs and buttons and triggers the same playback as a click in the app
  - Own configurable port (default 8080), switched on and off immediately with the checkbox, setting is persisted; off by default
  - Optional second port for HTTPS (default 8443, empty = off) with a self-signed certificate stored in `%APPDATA%\SoundBoard\web-cert.pfx` (browser warning has to be accepted once)
  - Dialog shows the PC's LAN addresses, a QR code for the selected address (HTTP or HTTPS) and a button to copy the URL
  - Buttons keep a minimum size and the page scrolls; the playing button is highlighted; locked while the app is in edit mode
  - Playlist tab with *Play* / *Shuffle* buttons; tapping a track plays it, the playing track is highlighted and scrolled into view
  - Stop button that is greyed out while nothing plays
  - Optional password (*Require a password* in the same dialog): every phone signs in once on a login page and keeps a session cookie; only a PBKDF2 hash with its own salt is stored in `data.json`, and after five wrong tries from the same address the login stops answering for a minute
  - Without a password everyone on the local network can trigger sounds; state-changing requests always need a custom header so other web pages cannot trigger them
- **Endless loop**: *Playback → Repeat sound in endless loop* restarts a button sound from its start marker whenever it ends (persisted)
- **M3U import**: *📥 M3U* in the playlist appends the tracks of an M3U/M3U8 file; relative paths resolve against the file's folder, missing files, duplicates and web streams are skipped and reported
- **More languages**: Spanish, French, Brazilian Portuguese, Russian, Simplified Chinese and Japanese in addition to German and English; new top-level menu *Language* with all languages (native names, current one checked), the choice is saved in `data.json` (the web interface for phones stays German)
- **M3U via configuration import**: *File → Import…* also accepts `.m3u` / `.m3u8` files and appends them to the playlist instead of replacing the configuration
- **Stop button next to the tabs** (greyed out while nothing plays)
- **Playlist**: double-click starts the clicked track, also while shuffle is running; the playing track gets a green title and a light green background and is scrolled into view when the tab is shown
- **Status label**: double-click on the mode label (top right) switches between edit and play mode
- **Pause / resume / restart**: the transport bar has a pause button that remembers the position, a resume button (▶) that continues there and a restart button (↺) that plays the current or paused track from its start; buttons are enabled according to the playback state
- **Fine trim controls**: in the edit dialog start and end can be nudged by 1 s and 0.1 s, and set to the current preview position; the seek bar and time display show the position relative to the trimmed start and end of a button sound
- **Light / dark theme**: follows the Windows app mode live (including the title bar); themed menu bar, buttons, inputs, sliders, tabs, lists and dialogs, thin tile borders and contrast-aware tile text colours
- **Playlist lists**: drag & drop reordering, a *Play* button that plays in listed order next to *Shuffle*, and the duration of every track
- **Key hints**: Shift shows or hides the assigned keys on the buttons (hidden by default)
- **Store build**: `Build-MSIX.ps1` has a Store mode that takes the identity from the Partner Center; Store listing drafts (DE/EN) and a privacy policy are in `store/`

### Changed
- **App name**: window title and MSIX display name are now *Event Sound Board*; MSIX file name starts with `EventSoundBoard_`
- **Button click behaviour** (*Playback → Button click during playback stops*, on by default): while a button sound plays, any click only stops the current sound; when switched off, a click on another button takes over the sound, a click on the playing button still stops it; the choice is persisted and also applies to the web interface
- **Version**: assembly version 1.2.0.0; MSIX identity and display name come from the Partner Center
- **Menu bar** replaces the former toolbar; the web interface settings are in the *Network* menu, the *Playback* menu offers *Crossfade when switching: [duration]* (only available when a click does not stop, otherwise off and greyed out)
- **Crossfade duration** is saved in `data.json` and restored on the next start (default 1 second)
- **Stop → Pause**: the transport stop button now pauses (the position is kept); the former *Pause* entry has been removed from the *Playback* menu (the button next to the tabs remains)
- **Button drag & drop** to rearrange sound buttons works in edit mode only
- **App icon**: Replaced placeholder icon with a custom-designed icon featuring a 7-bar spectrum analyser (cyan → orange gradient) above a 3×3 grid of glowing coloured sound buttons on a dark background; ships as a 4-size ICO (16 / 32 / 48 / 256 px)
- **Tab shortcuts**: F1–F10 now switch tabs (replacing the former number-key mapping); badges in tab headers updated to show "F1"–"F10"; shortcuts work in both play and edit mode

### Fixed
- **Crossfade / start position**: a new sound now starts playing only after its media has been opened, so the trim start position is set before playback begins (also when crossfading)
- **Cross-tab drag & drop**: Dragging a sound button over a tab header now switches to that tab, allowing buttons to be moved between tabs; trim settings (start/end) were not included in the swap and are now also transferred correctly

### Added
- **Keyboard shortcuts**: Every button in the grid is automatically assigned a key from the current keyboard layout
  - Full typing-area coverage — 48 keys across 5 rows (all keys except F-keys, Shift, Ctrl, Alt, Win, Tab, Enter):
    - Number row: `` ` 1 2 3 4 5 6 7 8 9 0 - = ``
    - Top row: `Q W E R T Z U I O P [ ] \`
    - Home row: `A S D F G H J K L ; '`
    - Bottom row: `Y X C V B N M , . /`
    - Space
  - Layout detected automatically via `InputLanguageManager`; Y↔Z swapped for QWERTZ (de/hu/cs/sk)
  - Badge labels show the actual character produced by each key (`MapVirtualKey` P/Invoke — layout-aware)
  - Each button shows its assigned key as a small badge centred at the top (hidden in edit mode); overlay approach keeps the title label always perfectly centred
  - Each tab shows its sequential number as a small badge in front of the tab name
  - Keyboard shortcut is shown in the button tooltip when a key is assigned (e.g. *"Key: Q"*)
  - Shortcuts are suppressed when a text field has focus or a modifier key is held

---

## [1.1.0] – 2026-05-23

### Added
- **MP3 drop from Explorer**: MP3 files can be dragged directly from Windows Explorer onto a sound button
  - Label is automatically read from the ID3 tag (or filename)
  - If the button is empty, a color is automatically picked from the palette
  - Yellow border as drop feedback; existing color is kept if the button already has content

### Added
- **Button tooltip in play mode**: Each sound button shows a two-line tooltip in play mode:
  - *"Click to play · Double right-click to edit"*
  - *"Played N× since app start"* (count increments with each play, resets on app restart)
  - Tooltip is hidden in edit mode; fully localized (DE/EN)

### Changed
- **Seekbar always visible**: Seekbar is no longer toggled; it stays permanently visible and resets to `0:00 / 0:00` after playback stops
- **Seekbar at the bottom**: Seekbar is now located at the bottom of the window (below the tab area)

---

## [1.0.0] – 2026-05-23

### Added
- **DE/EN language switching**: Toolbar button switches between German and English at runtime; the chosen language is saved in `data.json` and restored on next launch
  - `Localization/de-DE.xaml` and `Localization/en-US.xaml` with all UI strings
  - `App.SetLanguage(code)` swaps the active `MergedDictionary` at runtime
  - `App.LanguageChanged` event immediately updates code-behind strings (status bar, playlist tab header)
  - `App.L(key)` helper method for string lookup from code-behind
  - All dialogs fully localized: `EditButtonDialog`, `GridSizeDialog`, `ColorPickerDialog`, `CrossfadeDurationDialog`, `InputDialog`, `PlaylistTabControl`

---

## [0.9.0]

### Added
- **Import / Export (configuration)**: Toolbar buttons to export and import the configuration as a freely named `.json` file
- **MSIX installer**: PowerShell script `Build-MSIX.ps1` creates a signable MSIX package (`dotnet publish` → `makeappx` → `signtool`)

---

## [0.8.0]

### Added
- **Double right-click → Edit dialog**: Opens the edit dialog regardless of the active mode; implemented via P/Invoke `GetDoubleClickTime()` from `user32.dll`

---

## [0.7.0]

### Added
- **Trim per button**: A start and end position can be set per sound button in the edit dialog
  - Preview seekbar with play/stop directly in the edit dialog
  - `◁ Set` / `▷ Set` buttons capture the current preview position as a marker
  - Default: full length (no trim)
  - Stored as `StartSeconds` / `EndSeconds` (double) in `data.json`

---

## [0.6.0]

### Added
- **Seekbar / position display**: Scrollbar below the toolbar shows current playback position and total duration; position can be changed by clicking or dragging
- Seekbar in `PlaylistTabControl` for playlist playback
- Status bar shows position and duration during playback (`▶  0:23 / 3:41`)

---

## [0.5.0]

### Added
- **Crossfade**: Switching to another sound button smoothly fades out the current track (default: 1 second)
- Toolbar toggle button enables/disables crossfade
- Clicking the active toggle opens a dialog to set the crossfade duration (0.5–5 seconds)

---

## [0.4.0]

### Added
- **Playlist**: Dedicated playlist tab with shuffle play
  - Add MP3 files or entire folders
  - Fisher-Yates shuffle for random order
  - Automatically advances to the next track when one ends
  - Seekbar, track name and duration in the status bar

---

## [0.1.0] – Initial

### Added
- Sound buttons across multiple tabs, playable on click
- Drag & drop to reorder sound buttons within a tab
- Folder import: all MP3 files from a folder are imported as a new tab (ID3 tags are read)
- Tab management: create, rename, delete, adjust grid size, set tab color
- Edit dialog per button: label, color, MP3 file
- Toolbar can be collapsed via collapse handle
- Configuration is automatically saved to `data.json` on exit
