# GnuPG (GPG)

Due to the fact, that I am mostly using [Arch Linux][archlinux], I refer to the
Arch Linux wiki or other sources regarding Arch Linux.

## General information

If there are bash commands written with curly braces, that means that there is
some information to put by the user itself, if not marked otherwise.

You **cannot delete anything** from keyservers.

## Commands

| Command                                                                  | Description                                                                                                                                    |
|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `gpg --full-gen-key`                                                     | create a new pair of keys, alternative ciphers with `--expert` option                                                                          |
| `gpg --list-keys`                                                        |                                                                                                                                                |
| `gpg --list-secret-keys`                                                 |                                                                                                                                                |
| `gpg --output {public.key} --armor --export {user-id}`                   |                                                                                                                                                |
| `gpg --output {public.key} --armor --export {user-id} --no-emit-version` | add this to prevent printing version number to file                                                                                            |
| `gpg --import public.key`                                                |                                                                                                                                                |
| `gpg --keyserver {hkps://pgp.key-server.io} --send-keys {user-id}`       | send/upload keys with id `{user-id}` to server, `hkps://pgp.key-server.io` in this case                                                        |
| `gpg --search-keys {user-id}`                                            | search for information without downloading key                                                                                                 |
| `gpg --recv-keys {key-id}`                                               | download key with id `{key-id}`                                                                                                                |
| `gpg --export-secret-keys --armor {user-id} > {privkey.asc}`             | export private key to file                                                                                                                     |
| `gpg --import privkey.asc`                                               | import a (private) key (backup)                                                                                                                |
| `gpg --edit-key {user-id}`                                               | edit key                                                                                                                                       |
| `gpg --refresh-keys`                                                     | Request updates from a keyserver for keys that already exist on the local keyring                                                              |
| `gpg --keyserver-options no-include-attributes --send-key xxxxxxx`       | Send your key to the (bad) keyserver                                                                                                           |
| `gpg --detach-sign /path/to/file`                                        | Create a signature of a file. To verify use `gpg --verify /path/to/file.sig`, both the file and the signature need to be in the same directory |
| `gpg -e file`                                                            | Encrypt a file to `file.gpg`                                                                                                                   |
| `gpg -d file.gpg`                                                        | Decrypt a file to stdout                                                                                                                       |
| `gpg -q --for-your-eyes-only --no-tty -d file.gpg`                       | Decrypt a file to stdout without unecessary output and with some precautions                                                                   |
|                                                                          |                                                                                                                                                |


[archlinux]: https://wiki.archlinux.org/index.php/GnuPG "GnuPG: Arch Wiki"
