# Mutt

## Forwarding Attachments

Go to the list of attachments and tag every attachmant you want to forward,
next hit `;f`. The following is self-explanatory.

## Hotkeys

| Key                               | Description                                                                            |
|-----------------------------------|----------------------------------------------------------------------------------------|
| `<CONTROL> + g`                   | *abort* in general. accidentally started commands or flags or whatever                 |
| `j`, `k`                          | next or previous undeleted message / *up* and *down* while reading mail                |
| `<SHIFT> + g`                     | move to last line / entry                                                              |
| `gg`                              | move to first line / entry                                                             |
| `<RETURN>`                        | select                                                                                 |
| `<CONTROL> + c`                   | Quit mutt. I have remapped `q` to group reply                                          |
| `q`                               | Group reply                                                                            |
| `t`                               | tag something, either a mail or an attachment                                          |
| `ALT + k`                         | attach public key to mail                                                              |
| `<SHIFT> + b`                     | Toggle sidebar on/off                                                                  |
| `<CONTROL> + n` , `<CONTROL> + p` | Move selection in sidebar *up* and *down*                                              |
| `<CONTROL> + o`                   | Select in sidebar                                                                      |
| `<F3>`                            | Scroll one page up in sidebare                                                         |
| `<F4>`                            | Scroll one page down in sidebar                                                        |
| `<F5>`                            | select next mailbox with new/unread mails in sidebar                                   |
| `<F6>`                            | select previous mailbox with new/unread mails in sidebar                               |
| `h`                               | show mail header(s)                                                                    |
| `m`                               | write new mail                                                                         |
| `r`                               | reply                                                                                  |
| `/`                               | search                                                                                 |
| `n`                               | next search result (or search if `/` was never used before)                            |
| `b`                               | bounce message                                                                         |
| `<TAB>`                           | next new-then-unread                                                                   |
| `<ESC><TAB>`                      | previous new-then-unread                                                               |
| `<SHIFT> + t`                     | tag messages matching a pattern                                                        |
| `<CONTROL> + t`                   | **un-tag** messages matching a pattern                                                 |
| `c`                               | change folder                                                                          |
| `$`                               | sync mailbox                                                                           |
| `%`                               | toggle write                                                                           |
| `,1<RETURN>`                      | enter 1st mailbox (custom binding for me, this enters my first mail account)           |
| `,2<RETURN>`                      | like above, but my second mail account. the number (2 in this case) is interchangeable |
| `@`                               | display full address of sender (watch bottom left corner of screen)                    |
| `d`                               | delete message                                                                         |
| `<SHIFT> + d`                     | delete messages matching a pattern                                                     |
| `f`                               | forward a messagge                                                                     |
| `<SHIFT> + f`                     | flag message                                                                           |
| `\`                               | toggle search pattern coloring while reading a mail                                    |

## Random notes

- `:%!sort -n -k 3` for sorting 
