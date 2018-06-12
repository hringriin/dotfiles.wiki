# Vim

## Open multiple files in tabs

`vim -p file1.txt file2.txt file3.txt`

## Commands


| Command                   | Description                                               |
|---------------------------|-----------------------------------------------------------|
| `:wall`                   | Save modified buffers                                     |
| `:x`                      | Save buffer only if modified, then exit (better than :wq) |
| `]]`                      | next section                                              |
| `]m`                      | next method                                               |
| `CTRL + o` in insert mode | do any vim command and be back to insert mode             |
| `CTRL + o` in normal mode | skips through old files?                                  |

### Spell check

| Command | Description              |
|---------|--------------------------|
| `]s`    | find next error          |
| `[s`    | like above but backwards |
