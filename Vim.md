# Vim

## Open multiple files in tabs

`vim -p file1.txt file2.txt file3.txt`

## Spell check

To enable spelling in two languages (for instance English and German), add `set spelllang=en,de` into your ~/.vimrc

## Reference by [okraits](http://www.okraits.de/), adapted by hringriin

| Modes                 |              |
|-----------------------|--------------|
| normal                | `esc`        |
| insert                | `i`          |
| append (after cursor) | `a`          |
| append (end of line)  | `A`          |
| visual (char-based)   | `v`          |
| visual (line-based)   | `V`          |
| visual (block-based)  | `ctrl + v`   |
| command               | `:<command>` |


| Motions (Navigation)      |              |
|---------------------------|--------------|
| Left/Right/Up/Down        | `h/l/k/j`    |
| Page Down/Up              | `ctrl + d/u` |
| Next/prev line in history | `ctrl + i/o` |
| First line of file        | `gg`         |
| Last line of file         | `G`          |
| Top of the window         | `H`          |
| Middle of the window      | `M`          |
| Bottom of the window      | `L`          |
| Next begin of a word      | `w`          |
| Next end of a word        | `e`          |
| Prev begin of a word      | `b`          |
| Begin of current line     | `0`          |
| End of current line       | `$`          |
| Move to <char>            | `f<char>`    |
| Move before <char>        | `t<char>`    |


| Operators       |             |
|-----------------|-------------|
| Copy line       | `yy`        |
| Copy(yank)      | `y<motion>` |
| Change          | `c<motion>` |
| Change line     | `cc`        |
| Delete/cut char | `x`         |
| Delete/cut      | `d<motion>` |
| Delete/cut line | `dd`        |
| Replace char    | `r<char>`   |
| Paste           | `p`         |
| New line above  | `O`         |
| New line below  | `o`         |


| Combinations  <operator> <count> <motion> |         |
|-------------------------------------------|---------|
| Copy 4 words                              | `4yw`   |
| Copy 4 lines                              | `4yy`   |
| Change word                               | `cw`    |
| Change til end of word                    | `ce`    |
| Delete 4 words                            | `4dw`   |
| Delete 4 lines                            | `4dd`   |
| Delete lines x to y                       | `x,y d` |



| Indentation                |            |
|----------------------------|------------|
| indent 3 times             | `3>`       |
| unindent 3 times           | `3<`       |
| autoindent selection       | `=`        |
| convert all spaces to tabs | `:%retab!` |
| wrap line(s)               | `gq`       |
|                            |            |
| undo                       | `u`        |
| undo line                  | `u`        |
| redo                       | `ctrl + r` |


| Search                      |                                             |
|-----------------------------|---------------------------------------------|
| Search forward              | `/bla enter`                                |
| Search backwards            | `?bla enter`                                |
| Next/prev hit               | `n/N`                                       |
| Next match of current word  | `*`                                         |
| Prev match of current word  | `#`                                         |
| Local declaration of word   | `gd`                                        |
| Global declaration of word  | `gD`                                        |
| Go to corresponding bracket | `%`                                         |
| Search recursive in files   | `:grep -R 'searchterm' path/to/look/below/` |
| Open quickfix list          | `:copen`                                    |
| Next quickfix hit           | `:cn`                                       |
| Prev quickfix hit           | `:cp`                                       |
| Close quickfix list         | `:cclose`                                   |
| Search & Replace            | `:%s/searchterm/replacement/gc`             |
|                             | `g = replace all hits in current line`      |
|                             | `% = replace all hits in current file`      |
|                             | `c = confirm each hit`                      |


| Tags/Taglist     |            |
|------------------|------------|
| Go to definition | `ctrl + ]` |
| Go to definition | `:ta name` |
| Go back          | `ctrl + t` |
| next section     | `]]`       |
| next method      | `]m`       |


| Autocomplete |            |
|--------------|------------|
| Match next   | `ctrl + n` |
| Match prev   | `ctrl + p` |


| Buffers              |        |
|----------------------|--------|
| List buffers         | `:ls`  |
| Next buffer          | `:bn`  |
| Prev buffer          | `:bp`  |
| Buffer 3             | `:b 3` |
| Delete buffer(close) | `:bd`  |
| Wipeout buffer       | `:bw`  |


| Windows              |                    |
|----------------------|--------------------|
| Horizontal Split     | `ctrl+w s`         |
| Vertical Split       | `ctrl+w v`         |
| Back to 1 window     | `ctrl+w o`         |
| Move between windows | `ctrl+w cursorkey` |
| Next window          | `ctrl+w w`         |
| Expand size          | `ctrl+w +`         |
| Shrink size          | `ctrl+w -`         |
| Equalize size        | `ctrl+w =`         |
| Close window         | `ctrl+w c`         |


| Spell check                 |           |
|-----------------------------|-----------|
| find next error             | `]s`      |
| like above but backwards    | `[s`      |
| spelling suggestions        | `z=`      |
| spelling good, add          | `zg`      |
| spelling good, session      | `zG`      |
| spelling wrong, add         | `zw`      |
| spelling wrong, session     | `zW`      |
| spelling repeat all in file | `:spellr` |


| Open/Save/Quit                                            |                 |
|-----------------------------------------------------------|-----------------|
| Edit file                                                 | `:e test.txt`   |
| Write (new) file                                          | `:w (test.txt)` |
| Override                                                  | `:w!`           |
| Write and quit                                            | `:wq`           |
| Reload file                                               | `:e!`           |
| Horizontal Split                                          | `vim -o *.cpp`  |
| Vertical Split                                            | `vim -O *.cpp`  |
| Horizontal Split                                          | `:sp test.txt`  |
| Vertical Split                                            | `:vs test.txt`  |
| Quit                                                      | `:q`            |
| Quit all                                                  | `:qall`         |
| Save modified buffers                                     | `:wall`         |
| Save buffer only if modified, then exit (better than :wq) | `:x`            |


| Commands     |               |
|--------------|---------------|
| Run external | `:!<command>` |


| File Explorer                                        |             |
|------------------------------------------------------|-------------|
| Filebrowser                                          | `:Explore`  |
| Filebrowser Horizontal Split & Explore               | `:Hexplore` |
| Filebrowser Left Explorer Toggle                     | `:Lexplore` |
| Filebrowser Split & Explore current file's directory | `:Sexplore` |
| Filebrowser Vertical Split & Explore                 | `:Vexplore` |
| Filebrowser Tab & Explore                            | `:Texplore` |
| Return to/from Explorer                              | `:Rexplore` |


| Misc                                          |                           |
|-----------------------------------------------|---------------------------|
| do any vim command and be back to insert mode | `CTRL + o` in insert mode |
| skips through old files?                      | `CTRL + o` in normal mode |
