<img src="docs/garbage.jpeg" alt="A pixel-art trash can spattered with blood, the garbage logo" width="200">

# garbage

A package manager for the terminal that also tells you what you never use, and cleans it away.
For Arch Linux and its relatives. Written in [Blood](https://github.com/anomalyco/blood).

| Tab | What it does |
|---|---|
| **1 Packages** | Lists pacman, AUR and Flatpak packages. Update or remove them. |
| **2 Unused** | Lists packages nothing needs and nobody opens. Select them all and remove them together. |
| **3 Clean** | Looks through the computer for old package files, caches, build folders and big forgotten files. |

![The Clean tab, with old package files, caches and forgotten files listed by size](docs/clean.png)

[Install](#install) · [Use](#use) · [Keys](#keys) · [What it deletes](#what-it-deletes-and-what-it-does-not) · [Troubleshooting](#troubleshooting)

## Install

You need Arch Linux, or a relative that uses pacman, on a 64-bit PC.

**1. Install the tools it uses.**

```sh
sudo pacman -S --needed clang pacman-contrib
```

`clang` is only needed to build. Without `pacman-contrib`, garbage cannot check for updates to repo packages or clean the package cache.

These are optional:

| Program | For |
|---|---|
| `yay` | Updating AUR packages |
| `flatpak` | Listing, updating and removing Flatpaks |
| `gio`, from `glib2` | Moving big old files to the trash, and emptying it |

**2. Install Blood**, if `blood --version` does not work yet.

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

**3. Build garbage and put it in your `PATH`.** Run this in the folder with this README. The first build downloads a few Blood packages.

```sh
blood build --release -o garbage
install -Dm755 garbage ~/.local/bin/garbage
```

Then start it with `garbage`. If your shell cannot find it, add this line to `~/.bashrc` or `~/.zshrc` and open a new terminal:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

To **update** garbage after its source changed, repeat step 3. To **uninstall** it:

```sh
rm ~/.local/bin/garbage
rm -r ~/.cache/garbage
```

## Use

Run `garbage` as yourself, not with `sudo`. It asks for your password only when a step needs it.

### Remove packages you never use

1. Press `2` for the Unused tab. The biggest packages come first, each with the reason it is listed.
2. Press `a` to select everything that looks safe, or `Space` to pick packages yourself.
3. Look through the list. Press `Space` on a package to keep it.
4. Press `d`. garbage shows what will go, **including packages that only came along for these**. Scroll with the arrow keys.
5. Press `y`, then answer pacman's own question.

Press `t` to change how long a package must go unopened: 30, 60, 90 or 180 days.

> [!TIP]
> To keep a package that is listed as "left behind", or that came along with something you remove, mark it as wanted:
> `sudo pacman -D --asexplicit NAME`

### Clean the computer

1. Press `3`. The scan starts by itself and only reads.
2. Press `a` for everything that is easy to get back, or pick with `Space`.
3. Press `d`, check the list, then press `y`.

Close your browser and other programs before you clean their caches.

### Update

- `U` updates the whole system, with AUR packages and Flatpaks.
- `u` updates the selected AUR packages or Flatpaks. For a repo package it offers the whole system, because Arch does not support updating just one.
- `o` shows only the packages that have an update.

### Remove one package

Press `1`, then `/` and type part of its name. Press `Enter`, then `d`.

### Without the app

`garbage --report` prints the unused packages as text and changes nothing.

## Keys

| Key | Action |
|---|---|
| `1` `2` `3`, `Tab` | Switch tab |
| Arrows, `j` `k`, `PgUp` `PgDn`, `g` `G` | Move |
| `Space` | Select a row |
| `a` | Select everything safe, or nothing |
| `d` or `Enter` | Remove or clean what is selected, or the current row |
| `u` / `U` | Update what is selected / the whole system |
| `o` | Only show packages with an update |
| `t` | Unused after 30, 60, 90 or 180 days |
| `/`, `s`, `r` | Filter, sort, look again |
| `?`, `q` | Help, quit |

The mouse works too: click a tab, a row or its box, and scroll.

## How it knows what is unused

Linux notes when a file was last read. pacman sets that time to the moment of installation, so a
program whose time never moved was never started. garbage checks the programs and libraries of every
package that nothing else needs. Flatpaks are judged by when they last wrote their own data.

What this cannot see:

- **An update starts the clock again.** "Never opened in 3 months" means since the package was last installed or updated.
- **Reading is not always using.** A backup or a search over `/usr` also counts as opening.
- **Some packages have nothing to open**, such as fonts and themes. They are never listed as unused, unless they are orphans.
- **On a disk mounted with `noatime`** there are no such times. Then only orphans are listed, and the app says so.

Kernels, drivers, boot loaders and other parts of the system are never offered as unused.

## What it deletes, and what it does not

- Nothing happens before you confirm a list of exactly what goes. For packages, pacman makes that list and then asks once more itself.
- Only caches and build folders inside your home are deleted for good. Build folders count only when their project was left alone for 90 days.
- Big old files go to the trash and are never selected for you. Neither are caches that cost a long download, such as AI models.
- Anything that needs root runs in the open in your terminal, through `sudo`.
- Network drives and other people's homes are left out of the scan.

## Troubleshooting

| You see | Do this |
|---|---|
| "could not check for updates" | Install `pacman-contrib`, check your connection, then press `r` |
| No "Old package versions" on the Clean tab | Install `pacman-contrib`. If you have it, there is nothing old to clean |
| "These cannot be removed" | Other packages need them; the list says which |
| "Could not fully clean ..." | A program may be using those files. Close it and try again |
| A package you use is listed as unused | Deselect it, or press `t` for a longer time |
| Too much was removed | Install it again with `sudo pacman -S NAME`. `/var/log/pacman.log` lists what went |

## Tests

```sh
blood test                   # everything; the live test only reads
blood test --skip-tag live   # without looking at this computer
```

## License

[MIT](LICENSE)
