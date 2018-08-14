# Mutt

## Installing on Ubuntu/Debian

If you're really that stupid or in need to install mutt on Ubuntu/Debian, make sure that the following packages are installed

- `openssl`
- `gdbm` (preferably from source and >=1.17)

### Install gdbm

Download the tarball from gnu.org, unpack it und run `./configure && make && sudo make install`

### Install isync/mbsync

Download the tarball from source forge, unpack it and run `./configure --with-ssl`

### Install mutt

After `gdbm` was installed, download the mutt-sources from the mutt.org ftp server, unpack it and run:

```
./configure \
    --enable-sidebar \
    --enable-imap \
    --with-ssl \
    --enable-debug \
    --enable-smtp \
    --enable-pgp \
    --enable-hcache \
    --with-gdbm
```

### Libraries

If updating libraries was necessary (`gdbm`), you need to run `sudo ldconfig` afterwards.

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

## Searching in Mutt

Many of Mutt's commands allow you to specify a pattern to match (limit,
tag-pattern, delete-pattern, etc.). There are several ways to select messages:

```
~c USER         messages carbon-copied to USER
~d MIN-MAX      messages in a Date range
~f USER         messages originating from USER
~s SUBJECT      messages having SUBJECT in the `Subject` field.
~t USER         messages addressed to USER
all             all messages
flagged         flagged messages
new             new messages
old             old messages
replied         messages which have been replied to
tagged          tagged messages
unread          unread messages
M-N             messages in the range `M` through `N`
```

Logical AND is performed by specifying more than one criterion. For example:
`~t mutt ~f elkins` would select messages which contain the word `mutt` in the
list of recipients and that have the word `elkins` in the `From` header field.

Mutt also recognizes the following operators to create more complex search
patterns:

```
!   --  logical NOT operator
|   --  logical OR operator
()  --  logical grouping operator
```

Here is an example illustrating a complex search pattern. This pattern will
select all messages which do not contain `mutt` in the `To` or `Cc` field
and which are from `elkins`.

```
!(~t mutt|~c mutt) ~f elkins
```

### Searching by Date

All dates must be in DD/MM/YY format (month and year are optional, defaulting
to the current month and year). An example of a valid range of dates is:

Limit to messages matching: `~d 20/1/95-31/10`

If you omit the minimum (first) date, and just specify `-DD/MM/YY`, all
messages before the given date will be selected. If you omit the maximum
(second) date, and specify `DD/MM/YY-`, all messages after the given date
will be selected. If you specify a single date with no dash (`-`), only
messages sent on the given date will be selected.
