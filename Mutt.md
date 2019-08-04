# Mutt

## Installing on Ubuntu/Debian

If you're really that stupid or in need to install mutt on Ubuntu/Debian, make
sure that the following packages are installed

- `openssl`
- `gdbm` (preferably from source and >=1.17) *(this may be outdated by now, who
  cares about Debian/Ubuntu anyway)*

### Install gdbm

Download the tarball from gnu.org, unpack it und run `./configure && make &&
sudo make install`

### Install isync/mbsync

Download the tarball from source forge, unpack it and run `./configure
--with-ssl`

### Install mutt

After `gdbm` was installed, download the mutt-sources from the mutt.org ftp
server, unpack it and run:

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

If updating libraries was necessary (`gdbm`), you need to run `sudo ldconfig`
afterwards.

## Forwarding Attachments

Go to the list of attachments and tag every attachmant you want to forward,
next hit `;f`. The following is self-explanatory.

## Hotkeys

**Note:** Hotkeys are shown here according to vim's style (see `:h keycodes` in vim vor help)

| Key               | Description                                                                                     |
|-------------------|-------------------------------------------------------------------------------------------------|
| `<C-g>`           | *abort* in general. accidentally started commands or flags or whatever                          |
| `j`, `k`          | next or previous undeleted message / *up* and *down* while reading mail                         |
| `<S-g>`           | move to last line / entry                                                                       |
| `gg`              | move to first line / entry                                                                      |
| `<CR>`            | select                                                                                          |
| `<C-c>`           | Quit mutt. I have remapped `q` to group reply                                                   |
| `q`               | Group reply                                                                                     |
| `t`               | tag something, either a mail or an attachment                                                   |
| `<M+k>`           | attach public key to mail                                                                       |
| `<S-b>`           | Toggle sidebar on/off                                                                           |
| `<C-n>` , `<C-p>` | Move selection in sidebar *up* and *down*                                                       |
| `<C-o>`           | Select in sidebar                                                                               |
| `<F3>`            | Scroll one page up in sidebare                                                                  |
| `<F4>`            | Scroll one page down in sidebar                                                                 |
| `<F5>`            | select next mailbox with new/unread mails in sidebar                                            |
| `<F6>`            | select previous mailbox with new/unread mails in sidebar                                        |
| `h`               | show mail header(s)                                                                             |
| `m`               | write new mail                                                                                  |
| `r`               | reply                                                                                           |
| `/`               | search                                                                                          |
| `n`               | next search result (or search if `/` was never used before)                                     |
| `b`               | bounce message                                                                                  |
| `<Tab>`           | next new-then-unread                                                                            |
| `<Esc><Tab>`      | previous new-then-unread                                                                        |
| `<S-t>`           | tag messages matching a pattern                                                                 |
| `^t`              | **un-tag** messages matching a pattern                                                          |
| `c`               | change folder                                                                                   |
| `$`               | sync mailbox                                                                                    |
| `%`               | toggle write                                                                                    |
| `,{N}<CR>`        | enter `{N}`<sup>th</sup> mailbox (custom binding for me, other examples: `,1<CR>` or `,8<CR>` ) |
| `@`               | display full address of sender (watch bottom left corner of screen)                             |
| `d`               | delete message                                                                                  |
| `<S-d>`           | delete messages matching a pattern                                                              |
| `f`               | forward a messagge                                                                              |
| `<S-f>`           | flag message                                                                                    |
| `\`               | toggle search pattern coloring while reading a mail                                             |

## Searching in Mutt

Many of Mutt's commands allow you to specify a pattern to match (limit,
tag-pattern, delete-pattern, etc.). There are several ways to select messages:

```
~A              all messages
~b {EXPR}       messages which contain {EXPR} in the message body
~B {EXPR}       messages which contain {EXPR} in the whole mssage
~c {EXPR}       messages carbon-copied to {EXPR}
~d MIN-MAX      messages with date-sent in a date range (dd/mm/yyyy)
~e {EXPR}       messages which contains {EXPR} in the `Sender` field
~f {USER}       messages which contains {USER} in the `From` field
~F              flagged messages
~g              signed messages
~G              encrypted messages
~h {EXPR}       messages which contain {EXPR} in the header
~H {EXPR}       messages with a spam attribute matching {EXPR}
~k              messages which contain PGP key material
~l              messages addressed to a known mailing list
~L {EXPR}       messages either originated or received by {EXPR}
~N              new messages
~O              old messages
~p              messages addressed to you
~P              messages from you
~Q              messages which have been replied to
~r MIN-MAX      messages with date-received in a Date range
~R              read messages
~s {SUBJECT}    messages having {SUBJECT} in the `Subject` field
~S              superseded messages
~t {USER}       messages which contain {USER} in the `To` field
~U              unread messages
~=              duplicate messages, see $duplicate_threads
```

For a more detailed list please have a look at the mutt manual.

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
select all messages which do not contain `mutt` in the `To` or `Cc` field and
which are from `elkins`.

```
!(~t mutt|~c mutt) ~f elkins
```

### Searching by Date

All dates must be in DD/MM/YY format (month and year are optional, defaulting
to the current month and year). An example of a valid range of dates is:

Limit to messages matching: `~d 20/1/95-31/10`

If you omit the minimum (first) date, and just specify `-DD/MM/YY`, all
messages before the given date will be selected. If you omit the maximum
(second) date, and specify `DD/MM/YY-`, all messages after the given date will
be selected. If you specify a single date with no dash (`-`), only messages
sent on the given date will be selected.
