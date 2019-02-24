# Vim

## Open multiple files in tabs

`vim -p file1.txt file2.txt file3.txt`

## Spell check

To enable spelling in two languages (for instance English and German), add `set
spelllang=en,de` into your ~/.vimrc

## Finding files

Type `:ls` to see all open(ed) buffers. Open them with `:b <FN>` where `<FN>`
is a complete filename or only a unique part of it.

## Completion

- `^x^n` for JUST this file
- `^x^f` for filenames (works with path trick!)
- `^x^]` for tags only
- `^n` for anything specified by the 'complete' option
- `^x^l` complete a whole line
- `^n` and `^p` to go back and forth in the suggestion list

## Read

Read from files into current buffer with `:read`. The Option `:-1read` sets
line minus 1.

## Registers

While in `insert`-mode, type `^r` and hit the name of any register to input its
content and return back to insert mode.

Example:  
Type the some text, leave insert mode visually select what you typed and yank
it into register a.
Start a new line and start writing. After that, type `^ra`

You can also do math, type `^r=40*20` and it will input `800`.

## Reference by [okraits](http://www.okraits.de/), adapted by [hringriin](https://github.com/hringriin)

| Modes                 |              |
|-----------------------|--------------|
| normal                | `esc`        |
| insert                | `i`          |
| append (after cursor) | `a`          |
| append (end of line)  | `A`          |
| visual (char-based)   | `v`          |
| visual (line-based)   | `V`          |
| visual (block-based)  | `^v`         |
| command               | `:<command>` |


| Motions (Navigation)                             |                      |
|--------------------------------------------------|----------------------|
| Left/Right/Up/Down                               | `h`, `l`, `k`, `j`   |
| 1/1 Page Down/Up                                 | `^f` or `^b`         |
| 1/2 Page Down/Up                                 | `^d` or `^u`         |
| Next/Previous  line in history                   | `^i` or `^o`         |
| First line of file                               | `gg`                 |
| Last line of file                                | `G`                  |
| jump to line of file                             | e.g. `21gg` or `18G` |
| Top (high) of the window                         | `H`                  |
| Middle (middle) of the window                    | `M`                  |
| Bottom (low) of the window                       | `L`                  |
| Center current line                              | `zz` or `z.`         |
| Top current line                                 | `zt`                 |
| move text up but keep cursor on line             | `^e`                 |
| move text down but keep cursor on line           | `^y`                 |
| Bottom current line                              | `zb`                 |
| Next begin of a word                             | `w`                  |
| Next begin of a big word                         | `W`                  |
| Next end of a word                               | `e`                  |
| Next end of a big word                           | `E`                  |
| Begin of a previous word                         | `b`                  |
| Begin of a previous big word                     | `B`                  |
| Begin of current line                            | `0`                  |
| End of current line                              | `$`                  |
| Move to next occurrence of <char>                | `f<char>`            |
| Move before next occurrence of <char>            | `t<char>`            |
| Move to previous occurrence of <char>            | `F<char>`            |
| Move before previous occurrence of <char>        | `T<char>`            |
| Repeat previous `t` or `f` command               | `;`                  |
| Repeat previous `t` or `f` command but backwards | `,`                  |
| Move to 42% of a file                            | `42%`                |


| Increment / Decrement          |               |
|--------------------------------|---------------|
| Increment number by `1` or `n` | `^a` or `n^a` |
| Decrement number by `1` or `n` | `^x` or `n^x` |

This works with visual selections as well.  
A useful macro for generating a numbered list:

```vim
% 1. Create the first list entry, make sure it starts with a number.

% 2. start recording into register 'a'
qa

% 3. yank the entry
Y

% 4. put a acopy of the entry below the first one
p

% 5. increment the number
^a

% 6. stop recording
q

% 7. repeat the yank, put and increment <n> times
n@a
```


| Folds                               |      |
|-------------------------------------|------|
| open fold under cursor              | `zo` |
| close fold under cursor             | `zc` |
| open fold under cursor recursively  | `zO` |
| close fold under cursor recursively | `zC` |
| open *all* folds                    | `zR` |
| close *all* folds                   | `zM` |
| reduce folding                      | `zr` |
| fold more                           | `zm` |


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


| Marks                                       |              |
|---------------------------------------------|--------------|
| set mark to register `m` or `a`             | `mm` or `ma` |
| go to mark in register `m` or `a`           | ``m` or ``a` |
| go to mark in register `m` or `a`           | `'m` or `'a` |
| jump to the position before the latest jump | `''`         |


| Combinations  <operator> <count> <motion> |       |
|-------------------------------------------|-------|
| Copy 4 words                              | `4yw` |
| Copy 4 big words                          | `4yW` |
| Copy 4 lines                              | `4yy` |
| Change word                               | `cw`  |
| Change til end of word                    | `ce`  |
| Delete 4 words                            | `4dw` |
| Delete 4 lines                            | `4dd` |
%%| Delete lines x to y                       | `x,y d` |


| Indentation                                                              |            |
|--------------------------------------------------------------------------|------------|
| indent 3 times                                                           | `3>`       |
| unindent 3 times                                                         | `3<`       |
| auto indent selection                                                    | `=`        |
| convert all spaces to tabs                                               | `:%retab!` |
| wrap line(s)                                                             | `gq`       |
| add one shiftwidth of indent to the current line while in insert mode    | `^t`       |
| delete one shiftwidth of indent to the current line while in insert mode | `^d`       |
| Delete all indent in the current line                                    | `0^d`      |


| Undo      |      |
|-----------|------|
| undo      | `u`  |
| undo line | `u`  |
| redo      | `^r` |


| Search                         |                                             |
|--------------------------------|---------------------------------------------|
| Search forward                 | `/bla enter`                                |
| Search backwards               | `?bla enter`                                |
| Next/Previous hit              | `n`, `N`                                    |
| Next match of current word     | `*`                                         |
| Previous match of current word | `#`                                         |
| Local declaration of word      | `gd`                                        |
| Global declaration of word     | `gD`                                        |
| Go to corresponding bracket    | `%`                                         |
| Search recursive in files      | `:grep -R 'searchterm' path/to/look/below/` |
| Open quick fix list            | `:copen`                                    |
| Next quick fix hit             | `:cn`                                       |
| Previous quick fix hit         | `:cp`                                       |
| Close quick fix list           | `:cclose`                                   |
| Search & Replace               | `:%s/searchterm/replacement/gc`             |
|                                | `g = replace all hits in current line`      |
|                                | `% = replace all hits in current file`      |
|                                | `c = confirm each hit`                      |


| Tags / Tag list  |            |
|------------------|------------|
| Go to definition | `^]`       |
| Go to definition | `:ta name` |
| Go back          | `^t`       |
| next section     | `]]`       |
| next method      | `]m`       |


| Auto complete  |      |
|----------------|------|
| Match next     | `^n` |
| Match previous | `^p` |


| Buffers              |        |
|----------------------|--------|
| List buffers         | `:ls`  |
| Next buffer          | `:bn`  |
| Previous buffer      | `:bp`  |
| Buffer 3             | `:b 3` |
| Delete buffer(close) | `:bd`  |
| Wipe out buffer      | `:bw`  |


| Windows                              |                            |
|--------------------------------------|----------------------------|
| Vertical Split                       | `^wv`                      |
| Horizontal Split                     | `^ws`                      |
| Back to 1 window                     | `^wo`                      |
| Move to window left, right, up, down | `^wh`, `^wl`, `^wk`, `^wj` |
| Next window                          | `^ww`                      |
| Expand size                          | `^w+`                      |
| Shrink size                          | `^w-`                      |
| Equalize size                        | `^w=`                      |
| Close window                         | `^wc`                      |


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


| Open/Save/Quit                                                          |                 |
|-------------------------------------------------------------------------|-----------------|
| Edit file                                                               | `:e test.txt`   |
| Write (new) file                                                        | `:w (test.txt)` |
| Override                                                                | `:w!`           |
| Write and quit                                                          | `:wq`           |
| Reload file                                                             | `:e!`           |
| Horizontal Split                                                        | `vim -o *.cpp`  |
| Vertical Split                                                          | `vim -O *.cpp`  |
| Horizontal Split                                                        | `:sp test.txt`  |
| Vertical Split                                                          | `:vs test.txt`  |
| Quit                                                                    | `:q`            |
| Quit all                                                                | `:qall`         |
| Save modified buffers                                                   | `:wall`         |
| Save buffer only if modified, then exit (better than :wq)               | `:x`            |
| Open file under cursor                                                  | `gf`            |
| Open file under cursor at given line (example: ~/path/to/file:20)       | `gF`            |
| Open file under cursor in new tab                                       | `^wgf`          |
| Open file under cursor in new tab at given line (example: ~/p/t/f @ 20) | `^wgF`          |


| Commands     |               |
|--------------|---------------|
| Run external | `:!<command>` |


| File Explorer                                         |             |
|-------------------------------------------------------|-------------|
| File browser                                          | `:Explore`  |
| File browser Horizontal Split & Explore               | `:Hexplore` |
| File browser Left Explorer Toggle                     | `:Lexplore` |
| File browser Split & Explore current file's directory | `:Sexplore` |
| File browser Vertical Split & Explore                 | `:Vexplore` |
| File browser Tab & Explore                            | `:Texplore` |
| Return to/from Explorer                               | `:Rexplore` |


| Misc                                          |                     |
|-----------------------------------------------|---------------------|
| do any vim command and be back to insert mode | `^o` in insert mode |
| skips through old files?                      | `^o` in normal mode |
