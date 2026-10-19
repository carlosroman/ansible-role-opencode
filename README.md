OpenCode
========

Ansible role that installs [OpenCode](https://opencode.ai) on Linux, mirroring
the official installer (`https://opencode.ai/v2/install`):

* Installs the binary to `~/.opencode/bin/opencode` (the directory the
  built-in self-updater expects, so `opencode` can update itself).
* Optionally pins a specific version.
* Never modifies shell config files (equivalent of `--no-modify-path`).
* Uses the `linux-x64-baseline` build automatically on CPUs without AVX2.
* Falls back to the npm registry (like the official installer does) when the
  update API fails while installing the latest version.

Make sure `~/.opencode/bin` is on `PATH` yourself if needed.

Dependencies
------------

* `tar` must be available on the target host (present in essentially every
  base Linux install; the role deliberately does not install it so that
  home-directory installs work without root/sudo access).

The role itself never escalates privileges. Install into a system path (e.g.
`opencode_install_dir: /usr/local/bin`) by running the play with
`become: true`.

Role Variables
--------------

| Variable               | Default             | Description                                        |
|------------------------|---------------------|----------------------------------------------------|
| `opencode_version`     | `""` (latest)       | Version to install, e.g. `2.0.21` (leading `v` OK) |
| `opencode_user`        | `root`              | User the binary is installed for/owned by          |
| `opencode_install_dir` | `~/.opencode/bin`   | Install directory (`~` expands to `opencode_user`) |

Example Playbook
----------------

```yaml
- hosts: all
  become: true
  roles:
    - role: carlosroman.opencode
      vars:
        opencode_version: "2.0.21"
```

Dev commands
------------

See `AGENTS.md` (`make lint`, `make test`, distro targets).

License
-------

MIT
