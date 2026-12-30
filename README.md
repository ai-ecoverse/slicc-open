# slicc-open

![Sliccy, a felt ice-cream cone, watches a round stone door roll open and golden light pour out of a cave](https://raw.githubusercontent.com/ai-ecoverse/slicc-open/main/docs/hero.webp)

`open` and `xdg-open` for SLICC, and `scopen` for every machine.

In SLICC, `open https://example.com` opens a browser tab, `open site/index.html` shows a file from SLICC's file system in a tab, `open -d report.pdf` downloads it to your computer, and `open -v chart.png` shows the image inline to the agent. On macOS, Linux and Windows, `scopen` hands off to the platform's own opener (`open`, `xdg-open` or `Start-Process`). It takes the same option names everywhere, and gives a usage error where the platform can't do one, so a script or an agent can use one command on every machine.

SLICC runs in the browser, so there is no desktop to hand a file to. slicc-open gives it the `open` and `xdg-open` that scripts and agents expect, answered by seven's page. `scopen` is the name that never clashes: in SLICC it is `open`, and on a host it leaves the host's own `open` and `xdg-open` alone.

## Install

In SLICC, installing the package puts `open`, `xdg-open` and `scopen` in `/usr/bin`:

```sh
pnpm add -g @ai-ecoverse/slicc-open
```

On macOS or Linux, the installer puts `scopen` in `~/.local/bin`:

```sh
curl -fsSL https://get.sliccy.ai/open | sh
```

On Windows, in PowerShell:

```powershell
irm https://get.sliccy.ai/open.ps1 | iex
```

[get.sliccy.ai](https://github.com/ai-ecoverse/sliccy-ai#how-it-works) redirects to the latest release's installer, which also works directly from `https://github.com/ai-ecoverse/slicc-open/releases/latest/download/install.sh`. The installer needs nothing else: it downloads Node 24 or later when there is none. See [The installer](#the-installer) for its options.

With npm and Node 24 or later, run `npm install -g @ai-ecoverse/slicc-open`. To try it without installing, run `npx -p @ai-ecoverse/slicc-open scopen https://example.com`.

## Use

```sh
open https://example.com
open site/index.html
open -d build/report.pdf
open -d https://example.com/data.zip
open -v plot.png
ls -l | open -f
scopen -a Safari https://example.com
```

In SLICC, these open a tab, show the file in a tab, download the file to the user's machine, fetch a URL and download it, show the image inline to the agent, and show stdin as plain text. On a Mac, `scopen -a Safari` is `open -a Safari`.

A target that starts with a scheme (`https:`, `mailto:`, `file:`) is a URL; anything else is a path relative to the working directory. Options come before the targets, and `--` ends them. Every command exits **0** when everything opened, **1** when something failed (a missing file, no opener, a tool that failed), and **2** for a usage error. An option the platform can't do is a usage error that says so, for example `scopen: -g is not supported on Linux`, never a silent no-op.

## Commands

| command | in SLICC | on a host |
| --- | --- | --- |
| `open` | opens in the browser | not installed, so the host's own `open` stays |
| `xdg-open` | the same as `open`, with exactly one target | not installed |
| `scopen` | the same as `open` | hands off to the platform's opener |

`open` and `scopen` take macOS `open(1)`'s options, plus `-d` and `-v` from SLICC 6. These are the ones people use:

| option | in SLICC | macOS | Linux | Windows |
| --- | --- | --- | --- | --- |
| *target* | a new tab | `open` | `xdg-open`, else `gio open` | `Start-Process` |
| `-a APP` | no | `open -a APP` | runs `APP` from `PATH` | `Start-Process -FilePath APP` |
| `-e`, `-t` | the file as plain text in a tab | TextEdit, or the default text editor | no | Notepad |
| `-f` | stdin as plain text in a tab | `open -f` | stdin in a temporary `.txt` file | stdin in Notepad |
| `-R` | reveal the file | Finder | the file's folder | Explorer |
| `-W` | no | wait for the app to exit | with `-a`, wait for `APP` | wait for the process |
| `-g` | open without taking focus | in the background | no | no |
| `-u URL` | open `URL` | `open -u` | `xdg-open URL` | `Start-Process URL` |
| `--args ARG…` | no | arguments for the app | with `-a`, arguments for `APP` | with `-a`, arguments for `APP` |
| `-d`, `--download` | download the file or an http(s) URL | no | no | no |
| `-v`, `--view` | show the image inline to the agent | no | no | no |
| `-h`, `--help` | the usage | the same | the same | the same |
| `--version` | the version | the same | the same | the same |
| `--upgrade` | see [`--upgrade`](#--upgrade) | the same | the same | the same |

macOS also gets `-b`, `-F`, `-j`, `-n`, `--env`, `--stdin`, `--stdout`, `--stderr` and `--arch`, passed to `open` unchanged. Linux and Windows support `--env` too, and with `-a` also `-n`, `--stdin`, `--stdout` and `--stderr`; Windows also has `-j`, which starts the window hidden. `scopen --help` describes every option. `-h` is always help, so macOS `open`'s header search (`-h`, `-s`) isn't available.

`xdg-open` takes one file or URL, plus `--help`, `--manual`, `--version` and `--upgrade`, as freedesktop's does. It uses slicc-open's exit codes rather than freedesktop's.

## In SLICC

The commands are small shell scripts that run in [slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel). They ask seven's page for tabs and downloads through the kernel's `/dev/embedder` device, so they need slicc-kernel 1.153.0 or later; an older kernel refuses to install them. How seven answers these requests is described in [slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder).

- **URLs** open in a new tab. seven opens only `http:` and `https:` pages, never its own pages or the vault, and asks the user first unless you typed `open` in seven's tab just after a keystroke or click there. Requests from the agent always ask. If you cancel or don't answer within a minute, `open` fails and tells you to answer in seven's tab and try again.
- **Files** are read by `open` itself, with your permissions, and shown in a new tab from a one-off sandboxed URL. The file is served on its own: links in it to other files don't reach the file system. `-e`, `-t` and `-f` show it as plain text.
- **Downloads** (`-d`) save the file to the user's machine under its name. For an `http:` or `https:` URL, `open` fetches it with `curl` first and sends it only when the fetch succeeded.
- **Images** (`-v`) don't need the page. `open` checks that the file is a PNG, JPEG, GIF or WebP image and prints `<img:/absolute/path>`; [slicc-agent](https://github.com/ai-ecoverse/slicc-agent) 7.7.0 or later turns that line into an inline image for the agent.
- **Followers** open tabs and start downloads in their own browser, not the leader's.

URLs work from slicc-bios 1.43.0 on, and showing files and downloads from SLICC 3.42.0 on. Revealing a file (`-R`) isn't supported yet and fails with an error.

`open` prints one line per target (`opened https://example.com`, `downloaded report.pdf`), and a refusal prints the page's reason. `open`, `xdg-open` and `scopen` are always the SLICC commands in SLICC: the package's Node script for hosts never shadows them.

## On a host

Only `scopen` is installed; the host's own `open` and `xdg-open` are left alone. It hands off to:

| platform | opener |
| --- | --- |
| macOS | `/usr/bin/open`, with the options and all targets in one call |
| Linux and other Unix systems | `xdg-open`, else `gio open`, once per target |
| Windows | PowerShell's `Start-Process` (`powershell.exe`, else `pwsh.exe`), once per target |

File targets are checked first and passed as absolute paths; URLs are passed unchanged. With no opener on `PATH`, `scopen` says which ones it tried and exits 1. If the opener fails, its error is passed through.

## `--upgrade`

`scopen --upgrade` downloads the latest release's installer and runs it on the directory `scopen` was installed in, so the new version replaces the old one in place. It prints `scopen: 1.2.0 → 1.3.0`, or `scopen: already up to date (1.2.0)`. It honours `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY`.

If you installed with npm, it prints the `npm install -g @ai-ecoverse/slicc-open@latest` command to run instead. In SLICC, it prints the `pnpm add -g @ai-ecoverse/slicc-open@latest` command to run.

## The installer

`install.sh` and `install.ps1` are attached to every release, next to the package tarball and a `SHA256SUMS` file. slicc-open's installer is the shared one: [slicc-capture](https://github.com/ai-ecoverse/slicc-capture), [slicc-audio](https://github.com/ai-ecoverse/slicc-audio) and [slicc-man](https://github.com/ai-ecoverse/slicc-man) use copies of it with their names swapped in.

| `install.sh` | `install.ps1` | |
| --- | --- | --- |
| `--version VERSION` | `-Version VERSION` | the release to install (default: the latest) |
| `--dir DIR` | `-Dir DIR` | where `scopen` goes (default: `~/.local/bin`, on Windows `%LOCALAPPDATA%\slicc-open\bin`) |
| `--help` | `-Help` | the usage |

Options reach `install.sh` after `sh -s --`:

```sh
curl -fsSL https://get.sliccy.ai/open | sh -s -- --version 1.2.0 --dir ~/bin
```

and `install.ps1` through a script block:

```powershell
& ([scriptblock]::Create((irm https://get.sliccy.ai/open.ps1))) -Version 1.2.0
```

What it does:

- **Checks everything it downloads.** The tarball must match `SHA256SUMS`, and a downloaded Node must match nodejs.org's `SHASUMS256.txt`. Nothing is unpacked before the check.
- **Finds Node 24 or later.** It uses the `node` on `PATH` when it is new enough, else one it downloaded before, else the newest LTS from nodejs.org. On musl Linux, where nodejs.org has no build, it asks you to install Node with your package manager.
- **Keeps versions apart.** Each version goes into its own directory under `~/.local/share/slicc-open` (or `$XDG_DATA_HOME`, or `%LOCALAPPDATA%\slicc-open` on Windows). A failed install never leaves a broken version behind.
- **Writes launchers.** It puts a small `scopen` script in `DIR`; on Windows, it writes `scopen.ps1` and `scopen.cmd`. Each launcher runs that version with that Node, and the Windows launchers leave nothing behind in your PowerShell or cmd session.
- **Tells you about `PATH`.** On Windows it adds `DIR` to your user `PATH` and prints the command that removes it again; elsewhere it prints the `export PATH=…` line to add. If PowerShell's execution policy blocks `scopen.ps1`, it says so and suggests `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` or `scopen.cmd`, but never changes the policy itself.
- **Exits 0 or 1:** 0 when it installed, 1 when something failed, with the reason; `install.sh` exits 2 for a usage error. Run through `irm … | iex`, `install.ps1` never closes your PowerShell.

`SLICC_INSTALL_BASE_URL` and `SLICC_NODE_DIST_BASE` point it at a mirror of the release assets and of nodejs.org.

On Windows, quote an argument that contains a comma (`scopen 'https://x/?a=1,2'`); otherwise PowerShell splits it into two targets.

## What you can rely on

- **seven asks first.** A program in SLICC can't open a page without the user's say-so, unless the user just typed the command in seven's tab, and it can never open seven's own pages or the vault.
- **Your permissions, your files.** `open` reads files as the user running it, and a file shown in a tab can't reach the rest of the file system.
- **No shell on a host.** `scopen` runs the platform's tool with a fixed argument list, so no URL or file name is ever interpreted by a shell. On Windows, the PowerShell script is fixed and reads its targets as data.
- **Requirements:** slicc-kernel 1.153.0 or later, slicc-bios 1.43.0 or later for URLs, SLICC 3.42.0 or later for showing files and downloads, slicc-agent 7.7.0 or later for inline images, and Node 24 or later on a host.

## Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

- `npm run lint`: Biome, `shellcheck` and `dash -n`, and the shared checks from [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web).
- `npm test`: the integration tests in [`test/integration/`](test/integration), which specify how the commands behave. They run the SLICC commands in a kernel behind a fake page, `scopen` against fake openers on a temporary `PATH` for each platform, and the installers against a local release and a fake nodejs.org.
- `npm run test:windows`: the Windows install and launcher tests. CI runs them on `windows-latest`.
- `npm run test:unit`: the unit tests in the gitignored `test/unit/`. The pre-commit hook wants 100% coverage of the changed lines.

CI runs [slicc-shared-web's pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline): lint, the integration tests, the Windows tests and AI review. Releases come from `main` through semantic-release, and are published to npm with provenance.

## License

Apache-2.0
