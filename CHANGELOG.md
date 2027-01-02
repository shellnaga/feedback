# Changelog

All notable changes to Shell'Naga, newest first. Downloads and checksums: [Releases](https://github.com/shellnaga/feedback/releases) or <https://shellnaga.sh/?utm_source=github&utm_medium=changelog#download>.

## 0.3.18 — 2027-01-02

- Projects: the × on a tab's row in the sidebar lights up under the pointer, and only the box that lights up closes the tab.
- Sidebar: Projects and Profiles have icons beside their names.
- Notices: the pointer is an arrow over the update card and other notices, not the text cursor.

## 0.3.17 — 2027-01-01

- Projects: every tab sits under its project in the sidebar, even when there is only one, and a small × on its row closes it.
- Tabs: closing the last tab opens a new terminal instead of closing the app. Close the window, or type exit, to leave.

## 0.3.16 — 2027-01-01

- Split panes: with the pointer at the top of a pane, buttons to move, split, maximize and close it. The divider is easier to grab, and a double click on it makes the panes the same size. Settings › Window turns the buttons off.
- Projects: put projects in groups you can fold, and drag projects and groups into the order you want. Each tab in the sidebar now takes a single line.
- Agents: the app's icon shows how many agents are waiting for you, and Settings › Agent usage can link each pane to its own Claude Code session.
- Terminal: moving the mouse no longer types stray characters at the prompt after a program or an SSH connection ends without cleaning up.
- macOS: a single icon in the Dock after an update, Ctrl+Tab switches tabs, and programs in the terminal can ask for the microphone and control other apps.

## 0.3.15 — 2026-12-29

- Projects: switching the sidebar between Projects and Profiles no longer changes the tabs you see, and Loose tabs is now called No project.
- Skills: a cleaner list, with the buttons only on the row you are on, and the details of a skill scroll smoothly.
- Packages: the page says what Chocolatey is doing and what it did, with the name and version of the package, instead of its raw output.

## 0.3.14 — 2026-12-29

- Projects: the tab strip shows only the tabs of the project you are in, and tabs with no project have their own place, Loose tabs. Ctrl+T opens in the project, Ctrl+Shift+T outside it.
- Projects: a project with two or more tabs lists them under its name, to open or fold, and it can have an emoji for an icon.
- Claude Code plans: read the plan in a panel beside the terminal, comment on any part of it, ask for changes or approve it there. A new version shows what changed. Turn it on in Settings › Agent usage.

## 0.3.13 — 2026-12-28

- Skills: read what a skill tells the agent before you install it. Details shows its text, license and files, with a link to GitHub.
- Projects: with two or more agents in a project, each one gets its own row, and a click goes to it.
- Projects: the branch beside the name, how long an agent has been working or waiting, how far it is, and a ring that turns while it works.

## 0.3.12 — 2026-12-27

- Projects sidebar: pin the folders you work on, and one click goes back to their tab or opens a terminal there. Ctrl+Shift+H switches between projects and profiles.
- Claude Code: each project shows when it is working, waiting for you, finished or stopped with an error. Ctrl+Shift+Y goes to the one that needs you.
- Projects: the git branch in the list, a colour, an icon and a shell for each one, and folders dropped on the sidebar are added.

## 0.3.11 — 2026-12-26

- Screen readers: notices are read out when they appear, and their buttons can be reached and pressed.

## 0.3.10 — 2026-12-25

- New tab button: on macOS and Linux it stays in place at the end of the tab bar instead of following the last tab.
- Tabs: on macOS and Linux the close button and the highlight under the pointer now fade in and out.
- Notices: updates and other notices are now a card in the corner of the window, and the terminal keeps its size.
- What's new: easier to read, and only with what matters on your system.
- macOS: Reduce motion in System Settings now turns the animations off.

## 0.3.9 — 2026-12-25

- New Settings › Skills page: find skills for Claude Code and Codex by downloads, trend or GitHub stars, install them, turn them on or off, update and remove them.
- Chocolatey packages now install, update and uninstall inside Shell'Naga, with no tab or window: Windows asks for permission once and the page shows the progress and the result.
- Agent usage: the day's total of tokens shows up sooner after the app opens.

## 0.3.8 — 2026-12-25

- macOS: Shell'Naga is now signed with a Developer ID and notarized by Apple, so it opens the first time without a trip to Privacy & Security.
- macOS: an update is now installed only if it carries Shell'Naga's Apple signature, besides the checks it already had.

## 0.3.7 — 2026-12-19

- Agent usage: turning on Claude Code in it, or changing the status line that Shell'Naga draws, now also asks to connect to Claude Code, as none of it shows there before that.
- macOS: Agent usage now recognizes Claude Code from its native installer in a tab whose shell does not report the running command.

## 0.3.6 — 2026-12-19

- macOS: the Shell'Naga icon and name no longer show at the left of the title bar, beside the window buttons.
- A tab's close button now fades in when the pointer comes onto the tab, as on the Mac.
- Agent usage: turning it on asks right away to connect Claude Code's status line, which the line needs to show.
- Homebrew: Update, Update all and Update Homebrew now run inside Shell'Naga, with their progress in the panel. An update that asks for a password opens in a terminal tab, where you can type it.

## 0.3.5 — 2026-12-16

- Windows: Packages no longer shows an empty output for a command that finished while the computer was busy.

## 0.3.4 — 2026-12-16

- Claude Code status line: a new look, with bars for the context and for each quota, ↻ with the time to a quota's reset, ▲ before the cost and ◆ before today's tokens (Codex's next to them). The default meter is now Blocks.
- Claude Code status line: while Shell'Naga draws it, Claude Code refreshes it every 3 seconds, so a layout change, today's tokens and a quota reset show without waiting for the next answer. Disconnect still gives your file back, with your own interval if you had one.
- Claude Code status line: today's tokens now show even with Shell'Naga closed, and the line shows only the agents you turned on in Settings › Agent usage.
- Homebrew: zsh now gets the command typed in the new tab even when your .zshrc does not load shell integration. When a shell still does not take it, a sheet shows the command to type and, if shell integration is off, points to Turn on shell integration. It also waits up to 15 seconds for a shell that starts slowly.
- The local MCP server keeps accepting connections after a brief "too many open files" error, instead of going deaf until Shell'Naga restarts.

## 0.3.3 — 2026-12-11

- Window colors: the bar, tabs and menus now follow your color scheme, unless you chose otherwise. To go back to Shell'Naga's own colors, choose Shell'Naga in Settings › Appearance › Window colors.
- A window with opacity below 100% now blurs what is behind it, where the system can. To see through it as before, choose Transparent, no blur in Settings › Window › Background.
- When a program ends without turning off mouse reports, as when an SSH connection drops, the next prompt turns them off: moving the mouse no longer types stray characters. It needs shell integration.
- Tab bar: larger button icons, a softer close button, and outlines that stay sharp at every display scale.
- macOS and Linux: your home folder shows as ~ in the title.
- Linux: fixed a rare crash on X11, when two parts of the app connected to the display at the same time.
- Windows: the Microsoft Store copy no longer asks for special access to your files. If you already use Shell'Naga on this computer, it keeps your settings; otherwise they are in the package's own folder.

## 0.3.2 — 2026-12-07

- macOS: every default shortcut of Windows now has its own on the Mac, as a rule with ⌘ in place of Ctrl: ⌘⇧O opens Connect…, ⌘⇧B shows the sidebar, ⌘⇧E opens the profile menu and ⌘⇧/ lists all the shortcuts. Connect… is also in the Shell menu.
- The tab bar follows your system's style unless you chose one: on Windows, that is now separate tabs with rounded tops. To go back to the single rounded bar, choose the Mac style in Settings › Window › Tabs › Style.
- macOS: SF Mono, the font of the Mac's Terminal, is in the font list, with nothing to install.
- macOS: while new tabs open another shell, Settings › Shell has a Use zsh button that makes zsh the default in one click.
- The window opacity goes down to 20% (it stopped at 40%).
- Mac tab style: the new tab, menu, settings and sidebar buttons have the same size and spacing, with the icon in the center.
- macOS and Linux: the sidebar button and some Settings pages show the icons they were missing.

## 0.3.1 — 2026-12-05

- Links open the way your system opens items: with a double click (or a single click, if File Explorer is set to open items with one click on Windows). Ctrl+click (⌘+click on macOS) still opens a link. Choose Double click, Single click or Ctrl+click only in Settings › Terminal › Open links with.
- Ctrl+W now closes the tab while a full-screen program runs in it, such as Claude Code, vim or less: it asks first, as the tab's × does. To give Ctrl+W back to the program, set "ctrl+w" = "none" in Key bindings.
- Single click: the click that brings the window to the front no longer opens the link under the pointer.
- tmux: with tmux.close_tab = "kill", Ctrl+W asks before closing a tmux window where a full-screen program runs.
- Linux: the third-party notices no longer list components that only the Windows version uses.

## 0.3.0 — 2026-11-29

- macOS: Shell'Naga now runs natively on macOS 13 Ventura or later, as one universal app for Apple silicon and Intel Macs.
- macOS: download the DMG from shellnaga.sh, or install it with Homebrew: brew install --cask shellnaga/tap/shellnaga.
- macOS: the copy from the DMG updates itself from inside the app; a copy installed with Homebrew shows the command that updates it, brew upgrade --cask shellnaga.
- macOS: drawn with Metal, with the system's window buttons and the tabs in the title bar; native full screen and Retina screens.
- macOS: ⌘ runs the terminal's actions (⌘C, ⌘V, ⌘T, ⌘W, ⌘N, ⌘F, ⌘K, ⌘, and ⌘+ ⌘− ⌘0) and Ctrl goes to the shell; your Mac shortcuts live in their own [keybindings_macos] table.
- macOS: Option types special characters, as in other Mac apps; keyboard.option_as_meta makes the left or the right Option work as Meta.
- macOS: dead keys and input methods (Japanese, Chinese) with the candidates at the cursor, and secure keyboard entry while a password is asked.
- macOS: the menu bar (Shell'Naga, Shell, Edit, View, Window, Help); ⌘Q asks before closing programs that are still running.
- macOS: the vault's key is kept in your login Keychain, and Touch ID can open the vault instead of the master password.
- macOS: an icon in the menu bar, notifications, progress and a menu in the Dock.
- macOS: Start at login, ssh:// and telnet:// links, and "New Shell'Naga Tab Here" for a folder in the Finder (Services).
- macOS: follows the system's light or dark appearance, with the translucent window background.
- macOS: the quake window shows over every Space with a global shortcut, and a tab can be dragged out of its window or into another one.
- macOS: VoiceOver reads the tabs, the terminal and its new output.
- macOS: serial ports (/dev/cu.*), the Homebrew packages in Settings › Packages, and Import from Tabby (~/Library/Application Support/tabby).
- macOS: Import Terminal.app… in Settings › Color schemes turns a Terminal.app profile (.terminal) into a color scheme.
- macOS: anonymous statistics work as on Windows: choose All statistics, Errors only or Off in Settings › App › Privacy, or set SHELLNAGA_NO_USAGE_STATS=1.
- SSH: cancelling a connection right as it starts no longer leaves the pane waiting for good.
- tmux: once tmux control mode ends, Shell'Naga sends nothing more to it, so commands still queued and keys typed in a tmux pane no longer reach the shell.
- Screen readers read a character made of several parts whole: a letter with a combining accent, an emoji with a skin tone, a flag or joined emoji.
- Screen readers: a tab stays the same tab after it is dragged to another place, the move is announced at once, and a closed tab is no longer taken for the one now in its place.
- Linux: Shell'Naga now sends the anonymous statistics, as on Windows: choose All statistics, Errors only or Off in Settings › App › Privacy, or set SHELLNAGA_NO_USAGE_STATS=1.
- Linux, Wayland (KDE, sway): turning the dock on or off with a remote tab (SSH, Telnet, serial) or a package tab open now takes effect at once; the tabs move to the new window with their connections instead of waiting for them to close.
- Linux: More fonts installs and removes fonts only in its own folder (~/.local/share/fonts/shellnaga): if that folder is a link or belongs to another account, nothing is installed there.
- Windows: Sync no longer stops with an error when its folder is deleted while another program still has it open; it waits for the folder and goes on by itself.
- macOS: the Dock menu opens a new window with any of your profiles.
- Screen readers read a line that wraps at the window's edge as one line, and a letter with an accent typed in two keys as one character.
- Choosing Errors only in Settings › App › Privacy stops sending usage details at once, also for a report already on its way.
- If the configuration folder can't be read, the status line says so, and the settings come back by themselves once it can be read again.
- Linux and macOS: an error reading the configuration file now shows its real cause instead of "access denied".
- Bash shell integration keeps working beside starship, bash-preexec and set -u or set -T, and no longer changes $? or $_ for your commands.
- Windows: cancelling the Windows Hello prompt while unlocking the vault closes it.
- An earlier version kept after an update that couldn't be removed then is removed on a later start (Windows portable, Linux AppImage).

## 0.2.14 — 2026-11-28

- Linux: the apt and dnf repositories and the GitHub release get this version, with the changes of 0.2.13, which reached only Windows and the download page.

## 0.2.13 — 2026-11-27

- Windows: in the Store copy, the taskbar and the Start menu show the Shell'Naga icon sharp at every size, with no colored plate behind it.
- The public changelog shows the real date of each version again.

## 0.2.12 — 2026-11-27

- Windows: Shell'Naga is ready for the Microsoft Store. The Store signs the package, so Windows installs it without the SmartScreen or Smart App Control prompts. A copy installed from the Store gets its updates from the Store, and Settings says so; the shellnaga command works in any terminal through the Store's app alias.
- In the Store copy, Start with Windows and Open in Shell'Naga in the Explorer menu are not available yet, and Settings explains why.
- Linux: Fedora and other rpm systems can install Shell'Naga from its signed dnf repository, with updates through dnf upgrade. The signed .rpm is also on the download page.

## 0.2.10 — 2026-11-24

- The font list (Settings › Appearance › Font) opens under its field and shows each font in its own face, grouped into installed fonts and free fonts to install. The preview follows the highlighted font, and Esc goes back to the one you had. A free font installs in place with Install and use.
- The Fallback font and Default shell for new tabs lists also open under their field.
- Menus opened from a button (the new tab ▾, the tab list's …, the sidebar's +, and New ▾ and ⋯ in Settings › Profiles) open below or above the button and never cover it.
- Agent usage history: a filter and a column by account (Claude Code and Codex), and you can give each account a name (Rename accounts…). Up to two cards show when they matter: an expensive model on light work, sessions that re-read too much context, and the pace against the 7-day limit.
- The Agent usage history tab is simpler: four numbers, one chart of tokens by day, the top projects and the token mix, and a session's detail opens in a dialog.
- Status line: Shell'Naga can draw the status line under the Claude Code prompt, laid out in a visual editor in Settings › Agent usage, and Apply to Codex sets the matching items of the Codex status line.
- Windows: window opacity works again: with the Auto background, an opacity below 1 lets the desktop show through, unblurred, as in Windows Terminal (choose Acrylic or Mica for a blurred material). The Solid background is always opaque, and Settings says so. In the Windows tab style, the new-tab button now sits right after the tabs, and the settings and sidebar buttons stay at the right end of the title bar.
- More fonts shows each font as a card with a sample drawn in that font.
- Dialogs open in the middle of the window, with the window dimmed behind them.
- SSH and mosh show a Connecting… card with each step while they connect (Esc cancels). When the connection fails, the card says why in plain words and offers Retry (Enter) and Close (Esc).
- SSH: ConnectTimeout in ~/.ssh/config now sets how long Shell'Naga waits for that host, as in OpenSSH.
- The profile sidebar no longer has the footer of key hints; the keys are in the buttons' tooltips and in the right-click menu.

## 0.2.9 — 2026-11-23

- Docker: a Windows container without sh (nanoserver) now opens with cmd.
- Screen readers: Narrator activates a tab from the tab list again (it used to say "Item is disabled"), and a renamed tab is announced with its new name.
- Screen readers: the search bar (with its options and the "3 of 12" count) and the SFTP panel (path, buttons, file actions and the transfer queue, with progress) can be reached and used.
- SFTP panel: works from the keyboard. Ctrl+Shift+S takes the keyboard to it and Esc gives it back; Tab moves between the path, the files and the queue; Enter, Backspace, Del, F2 and Ctrl+C act on the selection; Del in the queue cancels a transfer.
- ZMODEM over a slow or pausing serial line finishes cleanly instead of ending with "too many CRC errors".
- Linux, Wayland: the window no longer closes by itself now and then right after it opens.
- Linux: the quake window shows on the first press of its shortcut, drawn at once, on GNOME, KDE and sway.
- Linux: the global shortcut works for an AppImage that is not installed in the menu, and on KDE its permission dialog shows above the quake window.
- Linux: Open in Files for an SFTP folder opens it in Files (GNOME) or Dolphin (KDE).
- Linux: a serial port that the system does not list, such as a virtual one, opens when you type its name or its path under /dev.
- Linux: SFTP downloads make the Downloads folder when it is missing, an unknown --profile no longer tries WSL, and closing a window says that programs started with nohup or disown keep running.
- Windows: updates run through a small updater installed with the app, instead of a temporary copy of Shell'Naga, and a damaged install without it offers the installer from the site.
- Windows: when an update fails on a per-user install, Shell'Naga stays in Settings › Apps and can still be uninstalled.

## 0.2.8 — 2026-11-21

- What's new also shows the notes of the versions you skipped when you update from 0.2.6 or earlier.

## 0.2.7 — 2026-11-21

- Tabs: Settings › Window › Tabs › Style chooses the look of the tab bar: Mac, the rounded bar with the tabs inside, as before; or Windows, tabs with rounded tops up in the title bar, the active one joined to the terminal, as in Windows Terminal.
- Tabs: the × that closes a tab is two thin strokes, quiet until the pointer is on it.
- Tabs: the title of a tab under the pointer is easier to read in the light theme.
- Tabs: in the light theme, the ring around the active tab of the Mac style is easier to see.
- Ctrl+Shift+B shows the profile sidebar faster, and the sidebar now slides open and shut.
- What's new after an update shows the notes of every version you skipped, newest first, each under its version.
- Statistics: at All statistics, the daily count also says, in ranges, on how many of the 7 days before you opened the app, how much memory the PC has and who makes its graphics card (never the model); the days of use stay on your PC and go away when you turn the statistics off. Errors only and Off send none of it.

## 0.2.6 — 2026-11-21

- The terminal is no longer announced as "read only", so NVDA speaks the letters and words you type, as it does in Windows Terminal.

## 0.2.5 — 2026-11-21

- SSH: the passphrase of an encrypted key is asked only after the server accepts that key; a key the server refuses asks nothing, and the login goes on to the next way in (the saved password, for example). An old PEM key with no .pub beside it still asks first, as in OpenSSH.
- The passphrase sheet says it unlocks the key file on this computer and is not the server's password; "Skip this key" (or Esc) goes on to the next way in, a passphrase you chose to save goes to the vault only once the key has logged in, and the question closes by itself if the connection drops.
- Hosts of ~/.ssh/config can be edited: Edit… (Settings › Profiles, F2 in the sidebar, Ctrl+E in Connect…) opens the SSH sheet filled with the host, and saving makes a profile in profiles.toml in its place, with the host's saved password, favorite and recent entry; ~/.ssh/config is never changed.
- A profile's color (or its group's) now colors the tabs it opens and its initials in the narrow sidebar; a color picked from the tab's menu still comes first.
- The sidebar has a + beside its search with New SSH connection…, New profile… and Connect…; a destination typed in the search (user@host, host:port, ssh://…) puts "Connect to …" on top, and Enter connects.
- The sidebar's footer shows its keys as keycaps in two aligned columns: Enter open, Ctrl+Enter split, F2 edit, Ctrl+. pin, with the pin key as your keyboard layout types it.
- A double click on a profile in the sidebar opens one tab and the list stays still under the pointer; after Ctrl+Shift+B, what you type goes to the sidebar's search, never to the shell.
- Each window has its own sidebar: Ctrl+Shift+B shows or hides it in that window only, and the setting is how the next window opens.
- Favorites can be put in order with Alt+↑ and Alt+↓, Move up and Move down in the row's menu, or by dragging; the menu also has Pin to Favorites and Unpin from Favorites.
- In "Open now", a tab whose profile was deleted only goes to its tab, its other buttons dimmed with the reason in the tooltip; a deleted profile also leaves Favorites and the recent list.
- In the sidebar's search, the first Esc clears it and the second goes back to the terminal, "No profile matches" says when nothing is found, and screen readers stay in the field while you type and hear how many results there are.
- Ctrl+Shift+B (profile sidebar), Ctrl+Shift+L (save output) and Ctrl+Shift+/ (keyboard shortcuts) are the window's, so a program in the terminal does not get them; if you need one there (a tmux prefix typed with Shift held), give it back with "none" in Settings › Key bindings.
- Focus rings show only when you use the keyboard: a click hides them in that window until the next key, a text field keeps its ring, and moving with a screen reader shows them again.
- Checkboxes have a smooth check mark and an outline that stays visible in every color scheme and at every display scale.
- Agent usage: the panel is now a card with the context as a meter, the 5-hour and 7-day quotas and when they reset (or Connect to Claude Code), the session's estimated cost at API prices and how long it has run, and today's tokens of each agent; Esc or a click outside closes it.
- The agent chip shows the context ("claude · ctx 26%") and its dot says working (green) or idle (grey); the click that brings the window back, or one on the chip of a tab behind, only selects the tab instead of opening the panel.
- Agent usage history (Open history on the card, the command palette or Settings › Agent usage) opens a tab with this computer's usage: tokens, estimated cost, sessions and active hours against the period before, by day, project, model, kind of token and hour of the week, each session in detail, and Export CSV. It reads only the session files on this computer, and nothing leaves it.
- Importing from MobaXterm 26.6 brings its serial sessions with their port and speed (they were skipped as "invalid port"); data bits, parity and flow control stay at 8N1 without flow control.
- Screen readers say the window and the terminal when you come back with Alt+Tab, switch tabs, or split or close a pane, also in a window that opened behind another.
- An SSH key file that exists but cannot be read is named in the login error with the reason ("access denied"), and the login goes on to the next way in.
- A profile in profiles.toml with an invalid id shows a warning on Settings › Profiles instead of disappearing silently; the other profiles still load.
- Tab titles show a composed emoji (a family, a skin tone) as one, cut it whole when the title is too long, and show Hebrew or Arabic in reading order; so do the sidebar's names.

## 0.2.4 — 2026-11-20

- The profile sidebar has a search field on top: type to filter by name, user, host or group, with the part found in bold; ↑ ↓ move, Enter opens, Ctrl+Enter opens in a pane to the right, F2 edits.
- Ctrl+Shift+B now puts the keyboard in the sidebar's search, opening the sidebar if it is closed, and closes it when the keyboard is already there; Esc goes back to the terminal and leaves the sidebar open.
- "Open now", at the top of the sidebar, lists the profiles that have a tab in this window: a connection with a green dot (connected) or a red one (dropped) and for how long, a local shell with a grey one; Enter there goes to the open tab instead of opening another.
- Ctrl+. in the sidebar pins a profile to "Favorites ★", under the open tabs, or takes it off (a ★ marks it in its group too); the sidebar also remembers which groups were folded.
- The sidebar's row under the pointer, or selected, has buttons to open in a new tab, open in a pane to the right and edit, each with its key in the tooltip; the keys are also in the sidebar's footer.
- The right-click menu of a connection in the sidebar has "Copy ssh command", as in Connect….
- Drag the sidebar's edge to change its width; below 120 px it becomes a narrow column of initials with the state dot, the full name in the tooltip and for screen readers.
- Screen readers find the sidebar's search and its rows, with each connection's state in words.
- New shortcuts: Ctrl+Shift+S opens or closes the SFTP panel (SSH tabs only; elsewhere the key goes to the program), Ctrl+Shift+L starts or stops saving the output, Ctrl+Alt+Shift+B turns broadcasting to all panes on or off. With Tabby's shortcuts imported, Ctrl+Shift+S stays split right, and any of them can be given back with "none" in Settings › Key bindings.
- Ctrl+Shift+/ opens "Keyboard shortcuts": every shortcut in use, yours included, by area, with a search; the same key closes it.
- The key that opens a panel or sheet also closes it (Ctrl+Shift+L with the Save output sheet, the palettes), and the keys of symbols are shown as your keyboard layout types them.
- The terminal menu shows the keys of Open SFTP, Save output to file and the broadcasts.
- Agent usage (Settings › Agent usage, off by default): a tab running Claude Code or Codex shows a chip with the 5-hour quota (or the context), and a click on it or Ctrl+Shift+M opens a panel with the context, the 5-hour and 7-day quotas, a warning when a quota runs out at the current pace before it resets, the session's estimated cost and today's tokens of each agent. A bar at the bottom of the window with the whole line is an option.
- Agent usage reads the session files of Claude Code and Codex on this computer only: numbers, model, time and folder, never the conversation, and nothing leaves the computer. A file in a form the app does not know hides the numbers instead of showing wrong ones.
- Agent usage: Claude Code tells its quotas only to its status line. "Connect to Claude Code…" adds Shell'Naga's command beside your status line in ~/.claude/settings.json, after showing it; your line stays the same and keeps working even if Shell'Naga is removed, a copy of the file is kept, and "Disconnect…" puts it back. On Windows without Git Bash (PowerShell) it connects only when you have no status line of your own. Codex's quotas need nothing.
- The installer opens on one screen with the brand: "Install for me" (no administrator rights) or "Options…" for all users, the PATH and the shortcuts; at the end, "Launch Shell'Naga".
- When Shell'Naga is already installed for all users, the installer offers "Update for all users" first, instead of a second copy for you.
- "Launch Shell'Naga" at the end of the installer opens the first tab in your user folder, not in C:\Windows\system32.
- From the update after 0.2.4 on, updating from the app shows Shell'Naga's splash screen where the window was until the new version opens, instead of the Windows Installer box (an install for all users still asks for administrator rights).
- The Roll back option is gone; a failed update still restores the previous version by itself.

## 0.2.3 — 2026-11-20

- Ctrl+Shift+B now shows or hides the profile sidebar, and a button for it sits at the end of the tab bar; to give the key back to a program (nvim, helix), set `"ctrl+shift+b" = "none"` in Settings › Key bindings.
- The ~/.ssh/config section is now called "SSH config" in Connect…, the sidebar and Settings › Profiles, with the path beside it.
- Settings: an option that has a key of its own shows it beside its name (Profiles sidebar, Ctrl+Shift+B) and follows Key bindings when you change it.
- The broadcast indicator no longer disappears in a narrow window: with no room left it becomes a small ● mark that shows the full text when you point at it.
- Screen readers (Narrator, NVDA) now find the buttons of the tab bar and the title bar (New tab, Profiles, Settings, the sidebar button, Minimize, Maximize, Close) in a "Window controls" group, each named with its key, and can press them.
- Snippets from a plugin or the synced folder that are not yet confirmed here are typed only while the pane's shell waits at its prompt, checked when you are asked and again when you confirm, and never go to the other panes by broadcast.
- When a program keeps a snippet from outside out, the message names it ("pwsh runs in this pane…"); on Windows any program the shell started counts, a Start-Job too.
- MCP: when a client asks to type, the question names the program in front of the shell ("python3 is running in front of the shell."), and Type checks the pane again: if the shell or that program changed, nothing is typed and the client gets an error.
- SFTP: the progress bars and the state of transfers can now be read in every color scheme.
- The splash screen's loading bar is blue again.
- Updating is faster: Windows no longer creates a restore point for each update.
- Tabs opened with `--profile` or from the jump list no longer say "restored": they show "[SSH session · Enter to connect]" (or the serial, Telnet or raw socket version) and wait for Enter; only a session brought back from the last run says "restored".
- Correction to the 0.2.2 notes: in Connect…, “Save this connection” is on for a destination typed in the box and off when the destination comes from a link or `--quick-connect`.

## 0.2.2 — 2026-11-19

- Connect… (Ctrl+Shift+O): one box for saved connections, recent ones and ~/.ssh/config hosts; type user@host to connect.
- Command line: `shellnaga --quick-connect [destination]` and a `ssh://` or `telnet://` link given as an argument open Connect… with the text filled in; nothing connects until you press Enter.
- Connect…: “Save this connection” (on by default) in the password question saves a destination you typed as a profile, with its password in the vault, once the server accepts it; or choose “Save…” on the strip after connecting. The tab keeps its connection.
- Connect…: Ctrl+Enter splits right and connects, Ctrl+Shift+Enter splits below, Alt+Enter replaces the pane (asking first if something runs); Tab completes the box with the row.
- Connect…: the row's menu (Menu key) offers Edit… (Ctrl+E), Duplicate, Copy ssh command, Delete… (Del; its saved password leaves the vault too) and Remove from recent; Ctrl+S saves a recent connection. Hosts of ~/.ssh/config can only be opened or copied.
- Connect…: each connection shows a badge: connected (and in how many tabs), connecting, or failed last time; the empty box has Recent, Saved and ~/.ssh/config sections, says when the config is being read or cannot be read, and points to the importers.
- Connect…: a pasted `ssh -p 2222 user@host` is read (only -p and -l); a screen reader hears each connection's state, the reason a connection failed and how many results the text leaves.
- Ctrl+Shift+E now also finds a connection by its host or user and connects to a typed `user@host`; the sidebar has a "＋ Connect…" row and "New connection in this group…"; the short Save connection sheet can create a new group.
- SSH: Quick connect and new profiles now refuse user and host names with shell characters (`$ ; | \` & ...`); saved profiles keep opening.
- SSH: a login with an @ can be the user (like name@company.com, from Entra ID or Active Directory): in the profile sheet and group defaults, in Connect… (name@company.com@host) and in Copy ssh command.
- SSH: Hosts in importers and `~/.ssh/config` must be ASCII or punycode (`xn--`); a `~/.ssh/config` on a network drive is not read (see Diagnostics).
- SSH: the app now asks the server for UTF-8 (LC_CTYPE=C.UTF-8), so accents and symbols show right. Older servers (RHEL/CentOS 7, Amazon Linux 2, SLES 12) may print a locale warning at every login: turn off Settings › SSH › Ask the server for UTF-8 and nothing is sent, as in 0.2.1.
- ZMODEM: cancelling a download no longer shows any of the file in the terminal, even on a slow connection or if you type meanwhile. The server's prompt may go missing with it (a blank line shows instead); press Enter to get it back.
- ZMODEM: if the server's rz stops in the middle of an upload, the pane says so instead of going silent, and the rest of the file is kept from running in the server's shell. Press Enter to get the prompt back; if the shell stays busy, reconnect.
- ZMODEM: uploads now escape every control byte and keep at most 64 KiB in flight, so binary files send about 20% more data and uploads to distant servers are slower (about 0.5 MB/s with 100 ms of latency).
- The AI card shows each answer's cost in US$ and how much of the day's limit is used.
- Optional daily AI limit in US$, a warning at 80% of the limit, and the last 30 days in Settings › AI.
- AI token counts are written the same way everywhere: the review says ≈ 3,200 tokens, no longer ≈ 3.2k.
- Panes: Ctrl+Shift+Enter zooms a pane and Alt+Shift+arrows move the divider, in a split tab. Balance panes and Rotate split are in the terminal menu and the palette, and a zoomed tab says how many panes are hidden.
- In a split tab, Alt+Shift+arrows now belong to Shell'Naga (Emacs org-mode and micro lose those keys there). To get them back, set "alt+shift+up", "alt+shift+down", "alt+shift+left" and "alt+shift+right" to "none" under [keybindings] in config.toml.
- Restore tab contents: closing the app no longer waits for the tab contents to be saved, and a pane whose saved contents were not shown keeps them and this run's output together at the next start.
- Vault: Restore the .bak copy no longer replaces the vault while it is being unlocked or its protection is being changed, and a profile's Save that waited for the vault no longer saves changes made after it was pressed: press Save again.
- Vault: Delete vault no longer deletes a vault that changed after the question.
- A frame that fails to draw is drawn once more right away instead of waiting for the next key or mouse move.
- Deleting a group now moves its layouts and serial and Telnet profiles into the parent group, like its other profiles, instead of to the top.
- If the new version can't start after an update, the previous one is put back and the app stays open.
- Closing the last window while an update is being installed no longer interrupts it: Shell'Naga finishes, or puts the previous version back, before it exits.
- Other stability fixes.

## 0.2.1 — 2026-11-17

- Optional AI assistant, off by default: explains a failed command or writes one for you.
- The AI uses a local model or your own key, and never runs a command on its own.
- Drag a pane by its handle to another spot, to the tab bar or out into a new window.
- Split menus show where the new pane goes, and panes can swap places.
- "Update now" looks for the newest version first, so it no longer installs an older one.
- Settings › Appearance › Window colors › Match the scheme: the bar, tabs, menus, dialogs and Settings take your color scheme's own accent instead of Shell'Naga's cyan.
- Window colors › Shell'Naga: the bar and menus follow the light or dark mode you chose in Shell'Naga.
- The default font now has every weight from 100 to 800, and the weight lists show only the weights your font has.
- Bold in bright colors shows again in Grass, Ocean and Red Sands.
- The Appearance preview now shows ligatures, symbols from the fallback font, bold in bright colors and the inner margin.
- Open in WinSCP: keys that only came from the synced folder aren't trusted; WinSCP asks.
- Vault: a vault that can't be read right now (say, in use by another program) offers Try again and can no longer be deleted until it reads again.
- Sync: if this PC's record of the vault's version is damaged, new versions from the folder wait for Push now or Pull now instead of coming in on their own.
- Vault: when a change can't be saved, it is no longer kept as if it were: a removed entry comes back and an updated password goes back to the saved one.
- The splash screen's loading bar is now amber, in Shell'Naga's gold.
- Keyboard focus rings are easier to see on every background.
- shellnaga --version prints the version without opening a window.
- Other stability fixes.

## 0.2.0 — 2026-11-14

- 15 free coding fonts to install from Settings › Appearance, no admin needed.
- What's new now shows in your language, as an easy-to-read list.
- Anonymous statistics have three levels: All statistics, Errors only and Off.
- Unexpected closes and failed updates are now counted, so we can fix them sooner.
- How long you use the app is counted only in broad ranges, and only with All statistics.
- Closing a tab no longer asks about system programs that aren't running in it.
- Commands typed while the PC is busy are no longer marked as finished before they end.
- tmux: if the connection drops while opening a session, the tab no longer gets stuck.
- Plugins: removing a plugin no longer fails with an "Access denied" error.
- Other stability fixes.

## 0.1.2 — 2026-11-12

- Settings: the "Modified" filter now also works on the page you are on.
- Settings work with screen readers (Narrator, NVDA).
- Settings keep your place after "Reset to default" or a change made outside the app.
- Settings reload on their own when another program had the file locked.
- Vault: a vault from a newer version asks you to update instead of saying it is damaged.
- Symbols such as ✳ ✔ ☂ show as text in the text color; real emoji stay in color.
- Warnings in Settings show in the warning color.

## 0.1.1 — 2026-11-12

- Settings: modified options are marked, each one has "Reset to default", and the search has a "Modified" filter.
- Settings: labels fit in every language, and options that only apply to new tabs or connections say so.
- Appearance: "Reset appearance…" brings back the default look in one step.
- Color schemes: a new editor with search and a live preview; editing a built-in scheme saves a copy.
- Color schemes changed outside the app reload right away.
- Panes: "Move pane to new tab", "New tab with profile" in the menu, and a clearer focus ring.
- Installer: in English, with a desktop shortcut and a "Launch Shell'Naga" option at the end.
- Anonymous usage statistics: no banner inside the app anymore; the installer and the website explain them.
- Closing a tab with a program still running in it asks first more reliably.

## 0.1.0 — 2026-11-11

- First public release.
- Native Windows terminal: WSL, PowerShell, Git Bash and cmd in one window, with tabs and split panes.
- SSH, SFTP, Serial and Telnet, with passwords in an encrypted vault.
- Images in the terminal (Sixel and Kitty) and tmux -CC integration.
- Color schemes, keyword highlighting, snippets and a command palette.
- Settings, profiles and snippets sync through a folder you choose.
- Interface in English, Portuguese (Brazil) and Spanish.
- Signed updates with one-click roll back.
