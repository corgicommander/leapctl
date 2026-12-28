AI disclosure: This project was developed with the assistance of AI tools (Claude Opus 5.5, Claude Opus 5.6).

# leapctl

See and change what your Lutron system does on its own: what each Pico button does, Lutron's schedules, rooms and names, and
adding devices. Home Assistant's Lutron Caséta integration can't do that. leapctl uses the certificate that integration already
has, and works from the command line or from Claude Code. It talks to the bridge on your network, without a cloud.

> **Unofficial**, and not affiliated with Lutron Electronics. Use it at your own risk. Tested on one **RA2 Select main repeater**
> with Picos. On a **Caséta Smart Hub** reading should work, but nothing has been tested there yet. The code hasn't had an
> independent review.

This is a separate program, not a Home Assistant integration, so it isn't in the Marketplace or HACS.

## What it does

| Area | Commands | Tested on a real system |
|---|---|---|
| Overview and health | `doctor`, `devices`, `rooms`, `zones`, `programming`, `schedules` | yes |
| Control | `level`, `fan`, `press` | yes |
| Remote programming | `assign`, `unassign`, `clear-button` | 3-button, 2-button and engraved 4-button Picos |
| Names and rooms | `rename-device`, `rename-zone`, `rename-room`, `room-add`, `room-delete`, `move-device` | yes |
| Schedules | `schedule-add`, `-time`, `-days`, `-rename`, `-enable`, `-disable`, `-delete` | yes |
| Devices | `pair`, `remove-device` | Picos only |
| Safety | `backup`, `backups`, `diff`, `restore` | yes |
| Dimmer trim | `trim` | reading only, no real change |

Not tested: wall keypads, the 4-button L31 Pico, and pairing dimmers, switches, shades or sensors. RadioRA 3, HomeWorks QSX and
Athena work differently, so changes probably won't work there.

## Install

Needs Ruby 2.6 or newer (macOS has it), Home Assistant's config folder on this computer (the Samba share app does that) and a
network path to the bridge on TCP port 8081.

**Claude Code:** run this, then ask Claude to "set up leapctl".

```bash
claude plugin install leapctl --marketplace corgicommander/leapctl
```

**Command line** (on Linux, use `~/.bashrc`):

```bash
cd ~ && curl -fsSL https://github.com/corgicommander/leapctl/releases/latest/download/leapctl.tar.gz | tar xz
echo 'export PATH="$HOME/leapctl/exe:$PATH"' >> ~/.zshrc && source ~/.zshrc
leapctl setup --from-home-assistant=/Volumes/config
```

## Use

```bash
leapctl programming                                   # what every remote button does in Lutron
leapctl assign "Pico 1" "Family Room / Floor Lamp" --yes
leapctl clear-button /button/150 --yes                # Home Assistant still sees the press
leapctl pair "Office" --name="Desk Pico" --no-auto-program --yes
leapctl restore --yes                                 # back to before the last change
```

- Every change needs `--yes` and takes a backup first. `restore` puts back which lights the buttons, scenes and schedules
  control, but not names, rooms or times.
- Lutron gives a new or moved remote its own button actions. `--no-auto-program` takes them off again.
- After adding, removing, renaming or moving a device, reload the Lutron Caséta integration in Home Assistant.

[Guide](docs/guide.md) · [How Lutron's protocol works](docs/leap-notes.md) · [Changelog](CHANGELOG.md) · [MIT](LICENSE)

Thanks to [pylutron-caseta](https://github.com/gurumitts/pylutron-caseta), its
[issue #77](https://github.com/gurumitts/pylutron-caseta/issues/77) and
[alxgmpr's LEAP reference](https://github.com/alxgmpr/leap-api). Lutron, Caséta, RadioRA and Pico are trademarks of Lutron
Electronics Co., Inc.
