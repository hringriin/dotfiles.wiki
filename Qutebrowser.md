# [qutebrowser](https://qutebrowser.org/)

A webbrowser with vim-like controls.

## Commands

| Command             | Description                                            |
|---------------------|--------------------------------------------------------|
| adblock-update      | Update the adblock block lists                         |
| bind                | bind a key to a command                                |
| bookmark-add        | Save the current page as a bookmark or specific url    |
| bookmark-del        | Delete a bookmark                                      |
| bookmark-load       | Load a bookmark                                        |
| buffer              | Open new window with all current buffers or select one |
| config-cycle        | Cycle to specified values for specified option         |
| edit-command        | Open an editor to modify the current command           |
| edit-url            | Navigate to a url formed in an external editor         |
| greasemonkey-reload | Re-read Greasemonkey scripts from disk                 |
| help                | Show help about a command or setting                   |
| later               | Execute a command after some time                      |
| nop                 | Do nothing                                             |
| repeat              | Repeat a given command                                 |
| repeat-command      | Repeat the last executed command                       |
| run-with-count      | Run a command with the given count                     |
| session-delete      | Delete a session                                       |
| session-load        | Load a session                                         |
| session-save        | Save a session                                         |
| set                 | Set an option                                          |
| set-cmd-text        | Preset the statusbar to some text                      |
| spawn               | Spawn a command in a shell                             |
| unbind              | Unbind a keychain                                      |
| version             | Show version information, paths and other info         |
| w                   | Save a session                                         |
| wq                  | Quit and save session                                  |
| x                   | Quit and save session                                  |


## Keybindings

### Normal Mode

#### Opening Tabs and Windows

| Command          | Description                                  |
|------------------|----------------------------------------------|
| `ga`             | Open new tab with blank page                 |
| `<CTRL+n>`       | Open new window with blank page              |
| `<Ctrl+Shift+n>` | Open new *private* window with blank page    |
|                  |                                              |
| `o [String]`     | Open `[String]` in this tab                  |
| `O [String]`     | Open `[String]` in new tab                   |
| `xo [String]`    | Open `[String]` in new background tab        |
| `wo [String]`    | Open `[String]` in new window                |
|                  |                                              |
| `go`             | Edit current *URL* in this tab               |
| `gO`             | Edit current *URL* in new tab                |
| `xO`             | Edit current *URL* in new background-tab     |
| `wO`             | Edit current *URL* in new window             |
|                  |                                              |
| `pp`             | Open `[String]` from clipboard               |
| `Pp`             | Open `[String]` from clipboard in new tab    |
| `wp`             | Open `[String]` from clipboard in new window |
|                  |                                              |
| `th`             | Open last page in history in new tab         |
| `wh`             | Open last page in history in new window      |
| `tl`             | Open next page in history in new tab         |
| `wl`             | Open next page in history in new window      |
|                  |                                              |
| `r`              | Reload current tab                           |
| `R`              | Reload current tab disregarding cache        |
| `gC`             | Clone current tab                            |
|                  |                                              |
| `gt`             | open buffer list (all open tabs)             |
| `gD`             | Move current tab to new window               |
| `gT`             | Take tab from other window                   |

If `[String]` is a URL, it will be opened, if not, it will parse the first word
of the string. If the first word is a keyword, like `wikien` or `arch`, it will
behave correctly and use specified search queries. If nothing from the above,
it will query Google with that String as a search query.


#### Closing / Restoring Tabs and Windows

| Command          | Description                                            |
|------------------|--------------------------------------------------------|
| `d`              | Close current tab and switch to the tab above / before |
| `D`              | Close current tab and switch to the tab below / after  |
| `<Ctrl+Shift+w>` | Close current window                                   |
| `u`              | Reopen closed tab                                      |


#### Tabs movement / handling

| Command      | Description                                                  |
|--------------|--------------------------------------------------------------|
| `[num]T`     | Switch to `[num]`th tab, e.g. `12T` switches to the 12th tab |
| `<Alt+1>`    | Switch to first tab                                          |
| `<Alt+2>`    | Switch to second tab                                         |
| `<Alt+3>`    | Switch to third tab                                          |
| `<Alt+4>`    | Switch to fourth tab                                         |
| `<Alt+5>`    | Switch to fifth tab                                          |
| `<Alt+6>`    | Switch to sixth tab                                          |
| `<Alt+7>`    | Switch to seventh tab                                        |
| `<Alt+8>`    | Switch to eighth tab                                         |
| `<Alt+9>`    | Switch to last tab and back again                            |
| `[num]gl`    | Move tab `[num]` steps upwards / left                        |
| `[num]gr`    | Move tab [num]` steps downwards / right                      |
| `J`          | Next tab                                                     |
| `K`          | Previous tab                                                 |
| `<Ctrl+Tab>` | Switch to last used tab                                      |
| `<Ctrl+p>`   | Pin tab                                                      |
| `<Alt+m>`    | Mute tab                                                     |


#### Searching

| Command      | Description                    |
|--------------|--------------------------------|
| `/ <String>` | Forward search for `<String>`  |
| `? <String>` | Backward search for `<String>` |
| `n` `N`      | Next/previous search result    |

#### Hints

| Command | Description                                          |
|---------|------------------------------------------------------|
| `f`     | Follow hint                                          |
| `F`     | Follow hint in new tab                               |
| `wf`    | Follow hint in new window                            |
| `;b`    | Follow hint in new background tab                    |
| `;f`    | Follow hint in new foreground tab                    |
| `;r`    | Follow hint in new tab and keep hint mode active     |
| `;R`    | Follow hint in new window and keep hint mode active  |
| `;h`    | Hover over a hint                                    |
| `;i`    | Hint images                                          |
| `;I`    | Hint images in new tab                               |
| `;o`    | Edit hint *URL* in current tab                       |
| `;O`    | Edit hint *URL* in new tab                           |
| `;y`    | Copy / yank hint *URL*                               |
| `;d`    | Download hint (the file or website behind that hint) |
| `;t`    | Hint inputs (e.g. form fields)                       |
| `;YT`   | Try to open page's video in mpv                      |
| `;YS`   | Like `;YT` but add to `tsp-youtube` (task-spooler)   |


#### Handling URLs

| Command    | Description                                |
|------------|--------------------------------------------|
| `yy`       | Copy/yank current *URL* to clipboard       |
| `yp`       | Same as `yy` but as `pretty-url` (decoded) |
| `yd`       | Copy/yank current *domain* to clipboard    |
| `<Ctrl+x>` | Decrement number in URL                    |
| `<Ctrl+a>` | Increment number in URL                    |


#### Handling titles

| Command | Description                          |
|---------|--------------------------------------|
| `yt`    | Copy/yank current title to clipboard |


#### Navigation

| Command         | Description                                                |
|-----------------|------------------------------------------------------------|
| `h` `j` `k` `l` | Scroll left, down, up, right                               |
| `H`             | History backwards                                          |
| `L`             | History forwards                                           |
| `[num]g`        | Scroll to `[num]` percent of page                          |
| `<Ctrl+f>`      | Page down                                                  |
| `<Ctrl+b>`      | Page up                                                    |
| `<Ctrl+d>`      | Half page down                                             |
| `<Ctrl+u>`      | Half page up                                               |
| `Sh`            | Open history list                                          |
| `gg`            | Scroll to top of page                                      |
| `G`             | Scroll to bottom of page                                   |
| `[[`, `]]`      | Click *previous* / *next* link on page                     |
| `{{`, `}}`      | Click *previous* / *next* link on page and open in new tab |
| `gu`            | Navigate *up*                                              |
| `gU`            | Navigate *up* in new tab                                   |
| `<Ctrl+a>`      | Navigate increment                                         |
| `<Ctrl+a>`      | Navigate decrement                                         |
| `<Ctrl+h>`      | Go to home page                                            |
| `<Ctrl+s>`      | Stop loading the tab                                       |


#### Bookmarks

| Command | Description                 |
|---------|-----------------------------|
| `M`     | add bookmark                |
| `Sb`    | open bookmarks list         |
| `Sq`    | somewhat like `Sb`          |
| `gb`    | open bookmark               |
| `gB`    | open bookmark in new tab    |
| `wb`    | open bookmark in new window |


#### Quickmarks

| Command | Description                  |
|---------|------------------------------|
| `b`     | quickmark load               |
| `B`     | quickmark load in new tab    |
| `wb`    | quickmark load in new window |
| `m`     | add quickmark                |


#### Downloads

| Command | Description         |
|---------|---------------------|
| `ad`    | cancel download     |
| `gd`    | Download page       |
| `cd`    | clear download list |
| `\o`    | Open download       |


#### Mode switches

| Command    | Description            |
|------------|------------------------|
| `i`        | Enter insert mode      |
| `v`        | Enter caret mode       |
| `<Ctrl+v>` | Enter passthrough mode |
| `:`        | Enter command mode     |
| `` ` ``    | Enter set-mark mode    |
| `'`        | Enter jump-mark mode   |


#### Zoom

| Command | Description      |
|---------|------------------|
| `-`     | Zoom out         |
| `+`     | Zoom in          |
| `=`     | Set default Zoom |


#### JavaScript

| Command | Description                                                        |
|---------|--------------------------------------------------------------------|
| `tsu`   | enable javascript *temporarily* for **only** this url              |
| `tsh`   | enable javascript *temporarily* for this domain                    |
| `tsH`   | enable javascript *temporarily* for this domain and all subdomains |
| `tSu`   | enable javascript *permanently* for **only** this url              |
| `tSh`   | enable javascript *permanently* for this domain                    |
| `tSH`   | enable javascript *permanently* for this domain and all subdomains |


#### Plugins

| Command | Description                                                     |
|---------|-----------------------------------------------------------------|
| `tpu`   | enable plugins *temporarily* for **only** this url              |
| `tph`   | enable plugins *temporarily* for this domain                    |
| `tpH`   | enable plugins *temporarily* for this domain and all subdomains |
| `tPu`   | enable plugins *permanently* for **only** this url              |
| `tPh`   | enable plugins *permanently* for this domain                    |
| `tPH`   | enable plugins *permanently* for this domain and all subdomains |


#### Images

| Command | Description                                                    |
|---------|----------------------------------------------------------------|
| `tiu`   | enable images *temporarily* for **only** this url              |
| `tih`   | enable images *temporarily* for this domain                    |
| `tiH`   | enable images *temporarily* for this domain and all subdomains |
| `tiu`   | enable images *permanently* for **only** this url              |
| `tih`   | enable images *permanently* for this domain                    |
| `tiH`   | enable images *permanently* for this domain and all subdomains |


#### Misc

| Command          | Description                    |
|------------------|--------------------------------|
| `wi`             | Open web inspector             |
| `q`              | Record macros                  |
| `@`              | Run macro                      |
| `ss`             | Set setting                    |
| `sl`             | Set temp. setting              |
| `Ss`             | Open settings                  |
| `SS`             | Open settings in new tab       |
| `sk`             | Bind key                       |
| `sf`             | Save config                    |
| `gf`             | View page source code          |
| `<Ctrl+Shift+p>` | Open print dialog              |
| `.`              | Repeat last command            |
| `<Shift+Esc>`    | Clear currently shown messages |


#### Videos

| Command | Description                                        |
|---------|----------------------------------------------------|
| `YT`    | Try to open page's video in mpv                    |
| `YS`    | Like `;YT` but add to `tsp-youtube` (task-spooler) |


### Caret Mode

| Command            | Description                                            |
|--------------------|--------------------------------------------------------|
| `v`                | toggle between *Caret-Mode* and *Caret-Selection-Mode* |
| `<Ctrl+Space>`     | Stop selection                                         |
| `c`                | Enter normal mode                                      |
| `y`                | Yank selection to clipboard                            |
| `H`, `J`, `K`, `L` | Scroll left, down, up, right                           |
| `<Esc>`            | Leave mode                                             |


### Command Mode

| Command          | Description                             |
|------------------|-----------------------------------------|
| `<Ctrl+p>`       | Complete previous item                  |
| `<Ctrl+n>`       | Complete next item                      |
| `<Ctrl+d>`       | Delete completion item                  |
| `<Ctrl+c>`       | Yank completion item                    |
| `<Return>`       | Accept / Execute                        |
| `<Ctrl+Return>`  | Accept / Execute in rapid mode          |
| `<Esc>`          | Leave mode                              |
| `<Ctrl+Shift+p>` | Backward scroll through command history |
| `<Ctrl+Shift+n>` | Forward scroll through command history  |


### Hint Mode

| Command    | Description                                      |
|------------|--------------------------------------------------|
| `<Return>` | Follow hint                                      |
| `<Ctrl+r>` | Switch to rapid mode and open tabs in background |
| `<Ctrl+f>` | Switch to *normal* hint mode                     |
| `<Ctrl+b>` | Switch to open tabs in background                |
| `<Esc>`    | Leave mode                                       |


### Insert Mode

| Command    | Description       |
|------------|-------------------|
| `<Ctrl+e>` | Open editor       |
| `<Esc>`    | Leave insert mode |


### Passthrough mode

| Command       | Description            |
|---------------|------------------------|
| `<Shift+Esc>` | Leave passthrough mode |


### Prompt Mode

| Command    | Description             |
|------------|-------------------------|
| `<Return>` | Accept                  |
| `<Ctrl+x>` | Open download           |
| `<Alt+y>`  | Copy *URL* to clipboard |
| `<Esc>`    | Leave mode              |


### Register Mode

| Command | Description |
|---------|-------------|
| `<Esc>` | Leave mode  |


### Yesno mode

| Command    | Description             |
|------------|-------------------------|
| `<Return>` | Accept                  |
| `y`        | Yes                     |
| `n`        | No                      |
| `<Alt+y>`  | Copy *URL* to clipboard |
| `<Esc>`    | Leave mode              |
