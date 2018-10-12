# [qutebrowser](https://qutebrowser.org/)

A webbrowser with vim-like controls.

## Commands (notes taken by myself to memorize better)

| Handling URLs |                                            |
|---------------|--------------------------------------------|
| `go`          | Edit current *URL*                         |
| `gO`          | Edit current *URL* in new tab              |
| `xO`          | Edit current *URL* in new background-tab   |
| `yy`          | Copy/yank current *URL* to clipboard       |
| `yp`          | same as `yy` but as `pretty-url` (decoded) |
| `yd`          | Copy/yank current *domain* to clipboard    |
| `pp`          | Open *URL* from clipboard                  |
| `Pp`          | Open *URL* from clipboard in new tab       |
| `wp`          | Open *URL* from clipboard in new window    |
| `xo`          | Open in background tab                     |
| `ctrl+x`        | Decrement number in URL          |
| `ctrl+a`        | Increment number in URL          |


| Handling titles |                                      |
|-----------------|--------------------------------------|
| `yt`            | Copy/yank current title to clipboard |


| Navigagion      |                                  |
|-----------------|----------------------------------|
| `h` `j` `k` `l` | moving around like in [Vim](Vim) |
| `H` `L`         | Move backward/forward in history |
| `J` `K`         | Move to next/previous tab        |
| `ctrl+f`        | Page down                        |
| `ctrl+b`        | Page up                          |
| `ctrl+d`        | Half page down                   |
| `ctrl+u`        | Half page up                     |
| `/`             | search                           |
| `n` `N`         | next/previous search result      |
| `Sh`            | open history list                |


| Bookmarks |                             |
|-----------|-----------------------------|
| `M`       | add bookmark                |
| `Sb`      | open bookmarks list         |
| `gb`      | open bookmark               |
| `gB`      | open bookmark in new tab    |
| `wb`      | open bookmark in new window |


| Hints |                                                                         |
|-------|-------------------------------------------------------------------------|
| `f`   | Open hint mode                                                          |
| `F`   | Open hint mode. Links will open in new tab                              |
| `;y`  | Yank hinted URL to clipboard                                            |
| `;r`  | Rapid hinting, meaning hinting mode re-enables itself                   |
| `;R`  | Rapid hinting in new window                                             |
| `;d`  | Download hinted URL                                                     |
| `;o`  | Put hinted URL in command-mode line                                     |
| `;O`  | Put hinted URL in command-mode line in new tab                          |
| `gi`  | hint inputs first, seems to be the first field being able to input text |


| Downloads |                              |
|-----------|------------------------------|
| `ad`      | cancel download              |
| `gd`      | Download page                |
| `cd`      | clear first download in list |


| Quickmarks |                              |
|------------|------------------------------|
| `b`        | quickmark load               |
| `B`        | quickmark load in new tab    |
| `wb`       | quickmark load in new window |
| `m`        | add quickmark                |
|            |                              |


| Tabs              |                                                                                 |
|-------------------|---------------------------------------------------------------------------------|
| `o`               | open                                                                            |
| `O`               | open in new tab                                                                 |
| `wo`              | open in new window                                                              |
| `u`               | open closed tab                                                                 |
| `d`               | close tab                                                                       |
| `gm`              | Move tab                                                                        |
| `gl`              | Move tab to left                                                                |
| `gr`              | Move tab to right                                                               |
| `gC`              | Clone tab                                                                       |
| `g0` `g^` `alt+1` | go to first tab, pressing multiple times toggles between first and previous tab |
| `g$` `alt+9`      | go to last tab                                                                  |
| `<number> alt+1`  | go to <number> tab, eg `423 alt+1` goes to the 423th tab, if that makes sense   |
| `alt+<2-8>`       | go to tab 2 to 8                                                                |
| `ga` `ctrl+t`     | open new tab                                                                    |
| `gt`              | open buffer list (all open tabs)                                                |


|------------|--------------------------------------------------------|
| Caret Mode |                                                        |
| `v`        | toggle between *Caret-Mode* and *Caret-Selection-Mode* |
| `ctrl+v`   | toggle *Passthrough-Mode*                              |


| Page |                                                                |
|------|----------------------------------------------------------------|
| `gf` | View page source code                                          |
| `gu` | Navigate up in URL, meaning cutting the last /... from the url |
| `gU` | Navigate up in URL in new tab                                  |


| JavaScript |                                                                    |
|------------|--------------------------------------------------------------------|
| `tsu`      | enable javascript *temporarily* for **only** this url              |
| `tsh`      | enable javascript *temporarily* for this domain                    |
| `tsH`      | enable javascript *temporarily* for this domain and all subdomains |
| `tSu`      | enable javascript *permanently* for **only** this url              |
| `tSh`      | enable javascript *permanently* for this domain                    |
| `tSH`      | enable javascript *permanently* for this domain and all subdomains |


| Plugins |                                                                 |
|---------|-----------------------------------------------------------------|
| `tpu`   | enable plugins *temporarily* for **only** this url              |
| `tph`   | enable plugins *temporarily* for this domain                    |
| `tpH`   | enable plugins *temporarily* for this domain and all subdomains |
| `tPu`   | enable plugins *permanently* for **only** this url              |
| `tPh`   | enable plugins *permanently* for this domain                    |
| `tPH`   | enable plugins *permanently* for this domain and all subdomains |


| Misc |                          |
|------|--------------------------|
| `wi` | Open web inspector       |
| `q`  | macros                   |
| `Ss` | open settings            |
| `SS` | open settings in new tab |
| `ZQ` | quit                     |
| `ZZ` | quit --save              |


## Commands (from some website I cannot remember)

| Copying / Yanking I |                         |
|---------------------|-------------------------|
| `yy`                | Copy/yank URL           |
| `yY`                | Copy URL to selection   |
| `yt`                | Copy title to clipboard |
| `yT`                | Copy title to selection |


| Pasting I |                                       |
|-----------|---------------------------------------|
| `pp`      | Open URL from clipboard               |
| `pP`      | Open URL from selection               |
| `Pp`      | Open URL from clipboard in new tab    |
| `PP`      | Open URL from selection in new tab    |
| `wp`      | Open URL from clipboard in new window |
| `wP`      | Open URL from selection in new window |


| Navigation I                                         |                                      |
|------------------------------------------------------|--------------------------------------|
| `[[`        |Click "previous"-link on page           |                                      |
| `]]`                                                 | Click "next"-link on page            |
| `{{`        |Click "preious"-link on page in new tab |                                      |
| `}}`                                                 | Click "next"-link on page in new tab |
| `ctrl+a`                                             | Increment no. in URL                 |
| `ctrl+x`                                             | Decrement no. in URL                 |


| Scrolling I |                |
|-------------|----------------|
| `ctrl+f`    | Page down      |
| `ctrl+b`    | Page up        |
| `ctrl+d`    | Half page down |
| `ctrl+u`    | Half page up   |


| Opening I |                                          |
|-----------|------------------------------------------|
| `go`      | Open based on cur. URL                   |
| `gO`      | Open based on cur. URL in new tab        |
| `xO`      | Open based on cur. URL in background tab |
| `xo`      | Open in background tab                   |
| `wo`      | Open in new window                       |


| Back / Forward I |                         |
|------------------|-------------------------|
| `th`             | Back (in new tab)       |
| `wh`             | Back (in new window)    |
| `tl`             | Forward (in new tab)    |
| `wl`             | Forward (in new window) |


| Extended Hint Mode I |                                        |
|----------------------|----------------------------------------|
| `;b`                 | Open hint in background tab            |
| `;h`                 | Hover over hint (mouse-over)           |
| `;i`                 | Hint images                            |
| `;I`                 | Hint images in new tab                 |
| `;o`                 | Put hinted URL in cmd. line            |
| `;O`                 | Put hinted URL in cmd. line in new tab |


| Extended Hint Mode II |                              |
|-----------------------|------------------------------|
| `;y`                  | Yank hinted URL to clipboard |
| `;Y`                  | Yank hinted URL to selection |
| `;r`                  | Rapid hinting                |
| `;R`                  | Rapid hinting in new window  |
| `;d`                  | Download hinted URL          |


| Misc Commands I |                               |
|-----------------|-------------------------------|
| `gm`            | Move tab                      |
| `gl`            | Move tab to left              |
| `gr`            | Move tab to right             |
| `gC`            | Clone tab                     |
| `gf`            | View page source              |
| `gu`            | Navigate up in URL            |
| `gU`            | Navigate up in URL in new tab |


| Misc Commands II |                    |
|------------------|--------------------|
| `sf`             | Save config        |
| `ss`             | Set setting        |
| `sl`             | Set temp. setting  |
| `sk`             | Bind key           |
| `Ss`             | Show settings      |
| `wi`             | Open web inspector |
| `gd`             | Download page      |
| `ad`             | Cancel download    |


| Custom Commands |                                      |
|-----------------|--------------------------------------|
| `YT`            | open the current website in mpv      |
| `YS`            | as `YT`, but adds it to task-spooler |
