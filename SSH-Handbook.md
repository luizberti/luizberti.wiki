> [!CAUTION]
> Filenames with spaces already existing in `~/.ssh` could break these scripts in unforeseen ways.

> [!WARNING]
> All these scripts will take effect for the current shell user in `~/.ssh`, therefore **you should
> not run these scripts as `root`** as this will break the current user auto-detection mechanism.
> The scripts will invoke `sudo` themselves when they need it.

> [!NOTE]
> - All were tested and should work on both Linux and Darwin systems.
> - All were tested and should work with _Bash 4.4+_, other shells are not supported.
> - **All multiline snippets are _"copy-pastable"_ directly into the shell.**

**TODO**
- Maybe move SSH directory into `$XDG_HOME`?
- Maybe add support for hardware security keys (e.g. YubiKey) with `-t ed25519-sk`?
- Maybe add a section on SSH certificates?


## Make user a passwordless sudoer non-interactively
- **TODO** Add user to `wheel` group instead of granting passwordless sudoing directly?
- **TODO** Edit the sudoers file idempotently (if already in `wheel`, skip editing it)
- **TODO** Validate this on Darwin

0. You need to set the `user` variable to the user this operation should take effect on;
1. This operation needs to be performed by a user who is already a non-interactive sudoer,
   or by the `root` user itself by stripping the `sudo` from the second command;
2. Provided the conditions from nº 1 are satisfied, this command runs non-interactively;
3. `visudo` validates that the edit hasn't corrupted the sudoers file, as it's dangerous
   to edit the file without it. If the edit fails validation, this command will error;
4. Setting $EDITOR to `tee -a` causes `visudo` to open it, rather than an interactive
   editor to modify the sudoers file. `tee -a` will slurp STDIN appending to sudoers
   non-interactively and then exiting.

```bash promote-user-to-passwordless-sudoer.sh
#!/usr/bin/env bash

# user: the user the operation should be performed on

user="$USER" (
    set -o errexit
    set -o pipefail
    set -o nounset
    echo "$user ALL=(ALL) NOPASSWD:ALL" | sudo EDITOR='tee -a' visudo > /dev/null
)
```


## Idempotent non-interactive passwordless SSH key generation
> [!NOTE]
> Given that Ed25519 keys are the new recommended default they are hardcoded into the script.
> RSA keys should only be used for legacy systems, but it is trivial to adapt this script to
> produce them if needed.

0. Most non-interactivity is provided by `-q -N ''`, which enables quiet mode and sets
   the password to an empty-string, which disables the password prompt;
1. Security parameter is set by `-a 100`, which at this time seems like a good margin;
2. Stores key in new format with `-o`, only supported by OpenSSH 6.5+. This is already
   the default for Ed25519 keys, but this makes it explicit, and allows an easier
   adaptation of this command to produce RSA keys;
3. The output path for generated keys is specified with `-f <path>`. Private key is
   written to `<path>`, public is written to `<path>.pub`;
4. Key comment is set with `-C <comment>`. I generally use either `<username>`, `<hostname>`
   when the key is bound to a specific computer, `<username>@<hostname>` when the key is
   bound to a shared computer, or work email for corporate infrastructure;
5. The `< /dev/zero` makes that file STDIN for the process. This answers a "no" to the
   "overwrite?" prompt that shows up if the `-f` argument already exists, making the command
   more idempotent, and bypassing that interaction for better non-interactivity;
6. The tailing `&>/dev/null` shushes the rest of the outputs that haven't been turned off
   by the "quiet" option, such as the prompt from nº 7;
7. The `ssh-add` part ensures the identity is added to ssh-agent for Agent Forwarding and
   other features to work properly. On macOS it needs to use the `--apple-use-keychain` flag
   so that the identity is added to the user's keychain otherwise it won't persist across
   reboots, while on Linux it's just added to the ssh-agent directly.

```bash ssh-generate-key.sh
#!/usr/bin/env bash

# name: choose name for key as `id_ed25519.<name>[.pub], if empty defaults to `id_ed25519[.pub]`
# comm: set the key's comment, if unset defaults to no comment (empty string)

name='' comm='' (
    set -o errexit
    set -o nounset

    if [ "$EUID" = 0 ]; then echo "DO NOT RUN THIS AS ROOT!" >&2 && exit 1; fi

    local file="$(if [ -z "${name:-}" ]; then echo id_ed25519; else echo id_ed25519."$name"; fi)"
    ssh-keygen -q -N '' -o -a 100 -t ed25519 -f ~/.ssh/"$file" -C "${comm:-}" </dev/zero &>/dev/null
    if [ "$(uname -s)" = Darwin ]; then ssh-add --apple-use-keychain ~/.ssh/"$file"; else ssh-add ~/.ssh/"$file"; fi
)
```


## Scaffold SSH directory in the current user `$HOME` with correct permissions
> [!TIP]
> This command is idempotent and also **fixes broken permissions** in an existing `~/.ssh` directory.

0. This command takes effect on the SSH directory relative to the calling user, thus you should
   not be in a rooted shell for this, else it will point at the wrong directories and give the
   wrong `$USER` the permissions;
1. You might need to customize the fourth command if you have private keys that aren't named
   as `id_*`. A good naming scheme for keys is `id_<algorithm>.<purpose>[.pub]`, and you should
   try using that or something like it if possible (e.g. id_ed25519.build-server[.pub]);
2. The `mkdir` and `touch` commands ensures that all configuration and access management files
   are present, so that they can pick up the correct permissions from the subsequent commands;
3. The `chown` command ensures that the current user's SSH directory and its contents are owned
   by that user;
4. The `chmod` commands modify its permissions relative to the owner set by `chown`. 700 on a
   directory allows only the owner to write to the directory, 600 allows only the owner to read
   and write to them, 644 allows only the owner to write but makes it globally readable

```bash ssh-scaffold-and-fix-permissions.sh
#!/usr/bin/env bash

(
    set -o errexit

    if [ "$EUID" = 0 ]; then echo "DO NOT RUN THIS AS ROOT!" >&2 && exit 1; fi

    sudo mkdir -p ~/.ssh
    sudo touch ~/.ssh/{authorized_keys,known_hosts,config}
    sudo chown $USER:$USER ~/.ssh ~/.ssh/*
    sudo chmod 700 ~/.ssh
    sudo chmod 600 ~/.ssh/id_*
    sudo chmod 644 ~/.ssh/*.pub
    sudo chmod 644 ~/.ssh/{authorized_keys,known_hosts,config}
)
```