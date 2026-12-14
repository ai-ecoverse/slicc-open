# slicc-open

`open` and `xdg-open` for SLICC, and `scopen` for every machine.

In SLICC, `open https://example.com` opens a browser tab, `open site/index.html` shows a file from SLICC's file system in a tab, `open -d report.pdf` downloads it to your computer, and `open -v chart.png` shows the image inline to the agent. On macOS, Linux and Windows, `scopen` hands off to the platform's own opener (`open`, `xdg-open` or `Start-Process`) with the same option names, and a usage error where the platform can't do one, so a script or an agent can use one command everywhere.

SLICC runs in the browser, so there is no desktop to hand a file to. slicc-open gives SLICC the `open` and `xdg-open` that scripts and agents expect, answered by seven's page. `scopen` is the same command under a name that never clashes: in SLICC it is `open`, and on a host it leaves the host's own `open` and `xdg-open` alone.

## Install

In SLICC, installing the package puts `open`, `xdg-open` and `scopen` in `/usr/bin`:

```sh
pnpm add -g @ai-ecoverse/slicc-open
```

On macOS or Linux, the installer puts `scopen` in `~/.local/bin`, and downloads Node 24 or later (checked against nodejs.org's `SHASUMS256.txt`) when none is on `PATH`:

```sh
curl -fsSL https://get.sliccy.ai/open | sh
```

On Windows, in PowerShell:

```powershell
irm https://get.sliccy.ai/open.ps1 | iex
```

[get.sliccy.ai](https://github.com/ai-ecoverse/sliccy-ai#how-it-works) redirects to the latest release's `install.sh`, which also works directly: `https://github.com/ai-ecoverse/slicc-open/releases/latest/download/install.sh`. Options go after `sh -s --` (`curl -fsSL https://get.sliccy.ai/open | sh -s -- --version 1.2.0 --dir ~/bin`), or to `install.ps1` through a script block (`& ([scriptblock]::Create((irm https://get.sliccy.ai/open.ps1))) -Version 1.2.0`); see [The installer](#the-installer).

With npm and Node 24 or later, `npm install -g @ai-ecoverse/slicc-open`, or without installing, `npx -p @ai-ecoverse/slicc-open scopen https://example.com`.

`scopen --upgrade` replaces an installed `scopen` with the latest release in place; see [`--upgrade`](#--upgrade).

## Use

```sh
open https://example.com
open site/index.html
open -d build/report.pdf
open -v plot.png
ls -l | open -f
scopen -a Safari https://example.com
```

In SLICC these open a tab, show the file in a tab from a one-off sandboxed URL, download the file to the user's machine, show the image inline to the agent, and show stdin as plain text. `xdg-open` does what `open` does with one target. On a Mac, `scopen -a Safari` is `open -a Safari`.

Every command exits 0 when everything opened, 1 when something failed, and 2 for a usage error. An option the platform can't do is a usage error that says so (`scopen: -g is not supported on Linux`), never a silent no-op. [Commands](#commands) lists every option on every platform.

## What to rely on

- **seven asks first.** It opens only `http:` and `https:` URLs that aren't its own pages or the vault, and asks the user unless `open` was typed in seven's tab right after a keystroke or click there; the agent's requests always ask. See [In SLICC](#in-slicc).
- **Files are read with the caller's permissions,** and each is served alone, with no way back into the file system.
- **No shell on a host.** `scopen` runs the platform's tool with a fixed argv and absolute file paths, and on Windows a constant PowerShell script. See [On a host](#on-a-host).
- **Requirements:** slicc-kernel 1.153.0 or later; slicc-bios 1.43.0 or later for URLs; slicc-agent 7.7.0 or later for inline images; Node 24 or later on a host.

## Where next

- [slicc-bios: Requests from programs](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder): how seven's page answers `open.url` and the other requests.
- [slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel): the kernel the SLICC commands run in, which installs them from `slicc.commands` and gives them `/dev/embedder`.
- [slicc-agent: The browser](https://github.com/ai-ecoverse/slicc-agent#the-browser): how the agent turns `<img:PATH>` lines into inline images.
- [slicc-capture](https://github.com/ai-ecoverse/slicc-capture), [slicc-audio](https://github.com/ai-ecoverse/slicc-audio) and [slicc-man](https://github.com/ai-ecoverse/slicc-man): host commands that share [the installer](#the-installer).
- [slicc-serve](https://github.com/ai-ecoverse/slicc-serve): `serve --open` asks for a tab the same way.

---

## Reference

This part is the spec: the commands, the page's contract and the installer. The code is held to it in review and in `test/integration/`.

### Commands

| command | in SLICC | on a host | options |
| --- | --- | --- | --- |
| `open` | opens in the browser | not installed | macOS `open(1)`'s, and slicc 6's `-d` and `-v` |
| `xdg-open` | opens in the browser | not installed | `xdg-open(1)`'s |
| `scopen` | the same as `open` | the platform's opener | the same as `open` |

Each command takes one or more targets (`xdg-open`: exactly one). A target is a URL when it starts with a scheme of two or more characters and a colon (`https:`, `mailto:`, `file:`, `about:`), so `C:\notes.txt` is a path; anything else is a path, relative to the working directory. Options come before the targets; `--` ends the options, and a target after it may start with `-`.

The exit status is **0** when everything opened, **1** when a target or the tool failed (a file that doesn't exist, no opener on `PATH`, a tool that exits non-zero), and **2** for a usage error: an unknown option, a missing option value, no target, or an option unsupported where it runs. A usage error prints `<cmd>: <what is wrong>` and the usage line to stderr; an unsupported option prints `<cmd>: <option> is not supported in SLICC` (or `on Linux`, `on Windows`, `on macOS`), and one that needs `-a` there `<cmd>: <option> without -a is not supported on Linux` (or `on Windows`). Nothing is opened until every option and target is accepted, and with several targets the first failure stops the rest.

#### `open` and `scopen`

*(`-a`)* marks an option that works there only with `-a`, and is unsupported without it.

| option | in SLICC | macOS | Linux | Windows |
| --- | --- | --- | --- | --- |
| *target* | URL: a new tab; path: the file in a tab, from a one-off sandboxed URL | `open` | `xdg-open` | `Start-Process` |
| `-a APP` | unsupported | `open -a APP` | runs `APP` from `PATH` with the targets as its arguments | `Start-Process -FilePath APP -ArgumentList` *targets* |
| `-b BUNDLE_ID` | unsupported | `open -b` | unsupported | unsupported |
| `-e` | the file as plain text in a tab | `open -e` (TextEdit) | unsupported | Notepad |
| `-t` | the file as plain text in a tab | `open -t` | unsupported | Notepad |
| `-f` | stdin, saved to `/tmp/open-<random>.txt`, as plain text in a tab | `open -f` | stdin, saved to a temporary `.txt` file, opened with `xdg-open` | stdin, saved to a temporary `.txt` file, opened in Notepad |
| `-F` | unsupported | `open -F` | unsupported | unsupported |
| `-W` | unsupported | `open -W` | (`-a`) waits for `APP` to exit | `Start-Process -Wait` |
| `-R` | asks the page to reveal the file (`open.reveal`) | `open -R` (reveals in Finder) | `xdg-open` on the file's directory | `explorer.exe /select,<path>` |
| `-n` | accepted; every target already gets a new tab | `open -n` | (`-a`) accepted; a new process is always started | (`-a`) accepted; a new process is always started |
| `-g` | the tab opens without taking focus | `open -g` | unsupported | unsupported |
| `-j` | unsupported | `open -j` | unsupported | `Start-Process -WindowStyle Hidden` |
| `-u URL` | `URL` in a new tab | `open -u URL` | `xdg-open URL` | `Start-Process URL` |
| `-s SDK` | unsupported | unsupported | unsupported | unsupported |
| `--args ARG…` | unsupported | `open --args` | (`-a`) appended to `APP`'s arguments | (`-a`) appended to `-ArgumentList` |
| `--env VAR` | unsupported | `open --env` | sets `VAR` (`NAME=VALUE`, or `NAME` to pass the current value) for the process it starts | the same, inherited by what `Start-Process` starts |
| `--stdin PATH` | unsupported | `open --stdin` | (`-a`) `APP`'s stdin | (`-a`) `-RedirectStandardInput` |
| `--stdout PATH` | unsupported | `open --stdout` | (`-a`) `APP`'s stdout | (`-a`) `-RedirectStandardOutput` |
| `--stderr PATH` | unsupported | `open --stderr` | (`-a`) `APP`'s stderr | (`-a`) `-RedirectStandardError` |
| `--arch ARCH` | unsupported | `open --arch` | unsupported | unsupported |
| `-d`, `--download` | downloads the file, or an http or https URL fetched with `curl`, through the page | unsupported | unsupported | unsupported |
| `-v`, `--view` | prints `<img:PATH>` for the agent to show the image inline | unsupported | unsupported | unsupported |
| `--size SPEC` | unsupported | unsupported | unsupported | unsupported |
| `-h`, `--help` | the usage, to stdout, exit 0 | the same | the same | the same |
| `--version` | the version alone (`1.2.0`), to stdout, exit 0 | the same | the same | the same |
| `--upgrade` | see [`--upgrade`](#--upgrade) | the same | the same | the same |

- **In SLICC** there is one browser and no application to choose, wait for or start fresh, hence the unsupported `-a`, `-b`, `-F`, `-W`, `-j`, `--args`, `--env`, `--stdin`, `--stdout`, `--stderr` and `--arch`.
- **On macOS** every supported option goes to `open` unchanged, except `-h`, `--help`, `--version` and `--upgrade`, which `scopen` answers itself, and `--`, which it doesn't pass on.
- **`-s`** (macOS `open`'s SDK for header search) and header search are unsupported everywhere, because `-h` is help in every slicc-open command: `scopen -h NSView` prints the usage.
- **`--size`** was slicc 6's box for `-v`. Seven's agent fits every inline image itself, so it is unsupported, but still parsed (with its value) so that it gives that message rather than an unknown option.
- **On Linux and Windows,** `-R` takes paths only, and no `-a`, `-e`, `-t` or `-f`; `-a` takes no `-e` or `-t`. These are usage errors.
- `-u` takes a URL (a scheme of two or more characters and a colon); anything else is a usage error, and with `-f` it counts as a target.
- `-v` takes paths only, and `-d` paths and `http:` or `https:` URLs; any other target is a usage error. At most one of `-d`, `-v`, `-e`, `-t` and `-f` may be given, and `-f` takes no targets. In SLICC, `-R`, `-e` and `-t` take paths only, and `-R` counts as one of those five.

#### `xdg-open`

| option | does |
| --- | --- |
| *file or URL* | opens it, exactly as `open` does with one target |
| `--help` | the synopsis, to stdout, exit 0 |
| `--manual` | the full usage with the exit codes, to stdout, exit 0 |
| `--version` | slicc-open's version alone (`1.2.0`), to stdout, exit 0 |
| `--upgrade` | see [`--upgrade`](#--upgrade) |

`xdg-open` takes exactly one target and no other options, as freedesktop's does, but uses slicc-open's exit codes (2 for a usage error, 1 for everything that failed) rather than freedesktop's 1 to 4.

#### Help

`-h` and `--help` (`--help` alone for `xdg-open`) print `usage: <cmd> …` and one line per option to stdout and exit 0, wherever they appear among the options; the other arguments are not checked. `open` and `scopen` with no arguments print the same usage to stderr and exit 2. `--version` and `--upgrade` take no other arguments.

### In SLICC

The commands run in the slicc-kernel; tabs and downloads belong to seven's page, the kernel's embedder. The commands are POSIX sh over coreutils and reach the page through `/dev/embedder`, so every error comes from a real `cat` with the kernel's errno. A request is a JSON header line `{"kind": …, …options}`, then the body, then the page's reply until EOF. The package's `engines` asks for `slicc-kernel >=1.153.0`, so an older kernel refuses to install the commands; a kernel without the device anyway prints `<cmd>: /dev/embedder not available (needs slicc-kernel >= 1.153.0)` and exits 1 before reading any target.

- **URLs** open in a new tab: `open` writes an `open.url` request and closes the device (`O_WRONLY`), and the close's errno is the page's answer. `-g` sets `background` (no focus change); seven ignores it. seven's prompt rules are [slicc-bios's](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder): only `http:` and `https:` URLs that aren't seven's own pages or the vault; a prompt unless `open` was typed in seven's tab just after a keystroke or click there, and always for the agent; Cancel or 60 s without an answer is `EACCES`; one prompt per session at a time; after a Cancel or a timeout, 10 s in which the session's requests are refused without a prompt unless typed in an active tab. The refusal texts are in [the table](#the-embedder-contract).
- **Files** are read by the command itself, with the caller's permissions. `open` checks each one first (`open: notes.txt: No such file or directory`, `Permission denied`, `Is a directory`, from coreutils), resolves it with `realpath` against the working directory, and sends its bytes as the body of `open.file`, with its name and the type its extension implies (`-e`, `-t` and `-f` send `text/plain`). The page serves it alone from a one-off sandboxed URL in a new tab, and replies with that URL; its links to other files, relative or root-absolute, don't reach the file system.
- **`-f`** saves stdin to `/tmp/open-<random>.txt` and opens that file as plain text.
- **`-d`, `--download`** sends a file's bytes as `open.download`, and the page saves them to the user's machine under the file's name. An `http:` or `https:` URL, also one given with `-u`, is first fetched with `curl -fsSL` into a temporary file named after the URL's last path segment (`download` when it has none), and sent only if `curl` succeeded. A missing `curl` is `open: -d with a URL needs curl on PATH`, exit 1, before anything is sent; a failing one passes its last line on, exit 1.
- **`-R`** checks only that the path exists (a directory is fine) and sends `open.reveal` with the absolute path.
- **`-v`, `--view`** needs no page. It checks that each path is readable and a PNG, JPEG, GIF or WebP image by its magic bytes (otherwise `open: <path>: not a PNG, JPEG, GIF or WebP image`, exit 1, before anything is printed), then prints one line `<img:/absolute/path>` per path, resolved by `realpath`. A seven agent with slicc-agent 7.7.0 or later turns each into an inline image in the tool result (at most 4 per command, fit to 1600 px; see [slicc-agent](https://github.com/ai-ecoverse/slicc-agent#the-browser)); anywhere else the line is shown as it is.
- **Followers:** each request goes to the page of the session the command runs in, so on a follower the tab opens and the download starts in that follower's browser. A session no page answers for is `ENOTSUP`, `no page answers requests for this session`.
- **Output:** one line per target: `opened <url>`, `opened <path> → <url>`, `downloaded <path or url>`, or `revealed <path>`.
- **Errors:** a refused request prints `<cmd>: <target>: <the first line of the page's message>` (or the errno's text when there is none) and exits 1; `EACCES` adds `<cmd>: if seven asked, answer in seven's tab (a click allows it), then run <cmd> again`. The page's progress lines are not shown.

#### The embedder contract

The kinds the embedder answers; the tests run the scripts in a node kernel against a fake page that answers them.

| kind | options | body | reply | errors |
| --- | --- | --- | --- | --- |
| `open.url` | `url`, `background` (`true` with `-g`; seven ignores it) | none, `O_WRONLY` | none | `EACCES`: `that isn't a URL`, `seven opens only http and https URLs`, `seven doesn't open its own pages or the vault for a program`, `the request to open the page was dismissed`, `another request is waiting for you`, `nobody answered the request to open the page within 60 s` |
| `open.file` | `name`, `type` (when the extension implies one) | the file's bytes | the URL opened, and a newline | `ENOTSUP`, `EACCES`, `EIO` |
| `open.download` | `name`, `type` | the file's bytes, or the fetched URL's once the fetch succeeded | none | `ENOTSUP`, `EACCES`, `EIO` |
| `open.reveal` | `path`, absolute | none, `O_WRONLY` | none | `ENOTSUP` |

Option values are JSON strings: `"` and `\` are escaped, control characters are `\u00XX`, and everything else, UTF-8 included, is passed as it is, so no path or URL can break the header. The kernel's errno map applies (`EACCES`, `ENOTSUP`, `ENOENT`, `EIO`, `EINTR`); every errno prints the one-line message above and exits 1. seven answers `open.url` from slicc-bios 1.43.0 on; `open.file`, `open.download` and `open.reveal` are `ENOTSUP` until the slicc-bios release that adds them. `-v` works in any seven, and shows images inline with slicc-agent 7.7.0 or later.

**In SLICC, the unprefixed names win.** `bin` and `slicc.commands` both name `scopen`. The kernel ignores a `bin` entry for a name the same package declares in `slicc.commands` (where it reads `bin` at all, in its appended command roots), so `/usr/bin/scopen` is always the SLICC command. bios's base set puts no `bin` links on `PATH`, and after a `pnpm add -g` bios removes the `$PNPM_HOME/bin` link for each name a package declares in both, so the Node script, which SLICC has no Node to run, never shadows `open`, `xdg-open` or `scopen`.

### On a host

Only `scopen` is installed (the package's `bin`, a small Node script in `host/`); the host's own `open` and `xdg-open` are never shadowed. It hands off to the platform's opener:

| platform | opener | a target is run as |
| --- | --- | --- |
| macOS | `open`, the first on `PATH` (`/usr/bin/open`) | `open` *options* *targets*, all in one call |
| Linux | `xdg-open`, else `gio open`, the first on `PATH` | `xdg-open TARGET` (or `gio open TARGET`), once per target, in order |
| Windows | `powershell.exe`, else `pwsh.exe`, the first on `PATH` | `Start-Process`, once per target, in order |

- **Spawning:** the tool runs with a fixed argv and no shell, and `scopen` exits with the status above once the opener (or with `-W`, the application) has exited. File targets are checked first (`scopen: <path>: No such file or directory`, exit 1) and passed as absolute paths, so none can be read as an option; URLs are passed unchanged. The opener's stdout is discarded, so a browser it starts can't hold the caller's pipe open. Other Unix systems are treated as Linux.
- **Windows:** `scopen` runs `powershell.exe -NoProfile -NonInteractive -Command <script>` with a constant script, which reads the targets and options as JSON from the `SCOPEN_ARGV` environment variable and binds them to `Start-Process`'s parameters (`-FilePath`, `-ArgumentList`, `-Wait`, `-WindowStyle`, `-Redirect…`). No URL or path is ever part of the script's text, and `cmd /c start` is never used. With `-a`, the targets and the `--args` reach `-ArgumentList` as one command line, quoted the way Windows programs split it. `-R` runs `explorer.exe` with the single argument `/select,<path>` and ignores its exit status (1 even when the folder opened); `-e`, `-t` and `-f` run `notepad.exe` with the path, waiting only with `-W`.
- **`-a` on Linux** starts `APP` from `PATH`, detached unless `-W` is given, with the targets and then the `--args` as its argv; a missing `APP` prints `scopen: APP: command not found` and exits 1.
- **Errors:** with no opener on `PATH`, `scopen: no opener found (tried xdg-open, gio)` (the names tried on that platform) to stderr, exit 1. An opener that exits non-zero has its stderr passed through, and `scopen` exits 1.

### `--upgrade`

Every host command takes `--upgrade`. It runs the latest release's installer (`install.sh`, or `install.ps1` on Windows) with `--dir` set to the command's own directory, so the new version replaces the old one in place, then prints `<cmd>: <old> → <new>` (for example `scopen: 1.2.0 → 1.3.0`), or `<cmd>: already up to date (<version>)`, to stdout and exits 0. If the installer fails, its stderr is passed through and the command exits 1. A command installed with npm prints `npm install -g @ai-ecoverse/<package>@latest` to run instead, and exits 0. In SLICC, `--upgrade` installs nothing: it prints `pnpm add -g @ai-ecoverse/<package>@latest` to run, and exits 0. `--upgrade` takes no other arguments.

For slicc-open, `<package>` is `slicc-open`, and the commands are `scopen` on a host and `open`, `xdg-open` and `scopen` in SLICC.

### The installer

The contract that slicc-open, [slicc-capture](https://github.com/ai-ecoverse/slicc-capture), [slicc-audio](https://github.com/ai-ecoverse/slicc-audio) and [slicc-man](https://github.com/ai-ecoverse/slicc-man) share. slicc-open's `install.sh`, `install.ps1`, `scripts/assets.mjs` and `host/upgrade.mjs` are the reference implementation, which the others copy with the names swapped. The names below are placeholders; for slicc-open:

| placeholder | slicc-open |
| --- | --- |
| `<pkg>` | `slicc-open` (the npm package is `@ai-ecoverse/<pkg>`, the repo `ai-ecoverse/<pkg>`) |
| `<cmd>` | `scopen`, each of the package's host commands (its `bin`) |
| `<CMD>` | `SCOPEN`, `<cmd>` in upper case with `-` as `_` |

#### Release assets

semantic-release's `@semantic-release/npm` packs the package into `release/` (`tarballDir`). `@semantic-release/exec` then runs `node scripts/assets.mjs release <version>`. It refuses (exit 1, leaving `release/` as it was, npm's tarball name included) when the tarball's `package.json` has no `bin` or lacks a file a `bin` entry names. Otherwise it renames the tarball to `<pkg>-<version>.tgz`, copies `install.sh` and `install.ps1` next to it, and writes `SHA256SUMS`: one `<sha256>  <name>` line each for the tarball, `install.sh` and `install.ps1`, in that order. `@semantic-release/github` attaches all four files to the release; `ci.yml` needs no release step of its own.

#### Options and exit codes

| `install.sh` | `install.ps1` | |
| --- | --- | --- |
| `--version VERSION` (or `--version=VERSION`; a leading `v` is dropped) | `-Version VERSION` | the release to install (default: the latest) |
| `--dir DIR` (or `--dir=DIR`) | `-Dir DIR` | where the launchers go (default: `~/.local/bin`; on Windows `%LOCALAPPDATA%\<pkg>\bin`) |
| `--help` (or `-h`) | `-Help` | print the usage to stdout and exit 0 |

- **Only the flags select anything:** no environment variable stands in for `--version` or `--dir`.
- **`install.sh`** handles its options (`--help` and the usage errors included) before it works out any directory, so they work without `HOME`. `HOME` is needed only for the defaults: without it, and without both `--dir` and `XDG_DATA_HOME`, it exits 1 with `install.sh: HOME is not set; give --dir and set XDG_DATA_HOME`. It exits **0** when it installed; **1** when something failed (a download, a checksum, an archive that doesn't unpack, no Node and no way to get one), with `install.sh: <what>` on stderr; and **2** for an unknown option or a missing value, with the usage on stderr.
- **`install.ps1`** exits 0 or 1 the same way when run as a file; an unknown parameter is PowerShell's own error. Run through `irm … | iex` or a script block, it prints the error and returns instead of calling `exit`, so it never closes the user's PowerShell. `$PSNativeCommandUseErrorActionPreference = $false` in its own scope keeps a caller's `$true` (pwsh 7.4 and later) from turning the exit code of `node`, `tar` or `npm` into an error that stops the install, and it runs `node --version`, `tar` and `npm` with `$ErrorActionPreference = 'Continue'` in a child scope, because Windows PowerShell 5.1 turns each line a native command writes to a redirected stderr into an error, and under `'Stop'` the first would end the install before its `install.ps1:` message.

#### Node

The launchers run the package with Node 24 or later. The installer uses the first `node` on `PATH` when it is new enough, otherwise one it downloaded before into `<data>/node`. Failing both, it downloads the newest LTS release of 24 or later (or the newest release, when no LTS qualifies) from `index.json`: `node-<version>-<os>-<arch>.tar.gz` (`darwin` or `linux`, `x64` or `arm64`), or `node-<version>-win-<arch>.zip` on Windows, checked against that release's `SHASUMS256.txt`. `.tar.gz` because `xz` isn't on every minimal Linux. An archive that doesn't unpack exits 1 with `install.sh: could not unpack node-<version>-<os>-<arch>.tar.gz` (or `install.ps1: could not unpack node-<version>-win-<arch>.zip`), and leaves neither its temporary directory nor a partial `<data>/node` behind. On musl Linux, where nodejs.org has no build, the installer says to install Node with the package manager and exits 1.

#### Downloads

| variable | default | |
| --- | --- | --- |
| `SLICC_INSTALL_BASE_URL` | `https://github.com/ai-ecoverse/<pkg>/releases/latest/download`, or `…/releases/download/v<version>` with `--version` | the directory holding the release assets (`SHA256SUMS`, `<pkg>-<version>.tgz`, `install.sh`, `install.ps1`) |
| `SLICC_NODE_DIST_BASE` | `https://nodejs.org/dist` | where `index.json`, `v<version>/SHASUMS256.txt` and the Node archives are |

`install.sh` fetches with `curl`, else `wget` (`curl` also reads the `file://` URLs the tests use), and checks checksums with `sha256sum`, else `shasum -a 256`; `install.ps1` uses `Invoke-WebRequest` and `Get-FileHash`. Without `--version`, the tarball is the `<pkg>-<version>.tgz` named in `SHA256SUMS`, so the version comes from the release itself. A tarball whose checksum doesn't match is refused before anything is unpacked.

#### Files

- **Unpacking:** the tarball is unpacked (with `tar`, `%SystemRoot%\System32\tar.exe` on Windows) into a temporary directory next to the versioned data directory `<data>/<version>`. A tarball that doesn't unpack exits 1 with `install.sh: could not unpack <pkg>-<version>.tgz` (or `install.ps1: …`) and removes the partial directory.
- **Dependencies:** when its `package.json` has a non-empty `dependencies` or `optionalDependencies`, the installer removes `devDependencies` from that copy of `package.json` (npm would still resolve them against the registry, `--omit=dev` or not), then runs `npm install --omit=dev --ignore-scripts --no-audit --no-fund` there, with the npm that comes with the Node it picked, run by that Node (`<node dir>/../lib/node_modules/npm`, or `node_modules\npm` next to `node.exe`; `install.sh` falls back to `npm` on `PATH`). npm's output goes to stderr. Without such dependencies the step is skipped, so it needs neither npm nor the network. A failed `npm install`, or a missing npm, exits 1 and removes the partial directory.
- **Versions:** only then does the directory replace `<data>/<version>`, so a failed install never leaves a broken version behind. `<data>` is `${XDG_DATA_HOME:-~/.local/share}/<pkg>`, or `%LOCALAPPDATA%\<pkg>` on Windows. Other versions stay where they are, and there is no `current` link. Each launcher names its version's entry script, `<data>/<version>/host/<cmd>.mjs`, and the Node it was installed with, by absolute path.

| platform | launchers in `DIR` |
| --- | --- |
| macOS, Linux | `<cmd>`, a POSIX sh script |
| Windows | `<cmd>.ps1` (UTF-8 with a BOM) and `<cmd>.cmd` (UTF-8, code page 65001 while it runs) |

Every launcher sets `<CMD>_INSTALL_DIR` to `DIR`, and `NODE_USE_ENV_PROXY=1` unless it is set, so Node's `fetch` (and so `--upgrade`) honours `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` the way curl does. The Windows launchers only start `node.exe` with the entry script and the arguments; `<cmd>` never runs `cmd.exe`.

- **`<cmd>`** exports both variables, then `exec '<node>' '<entry>' "$@"`. Every path is single-quoted, so no path is ever evaluated.
- **`<cmd>.ps1`** runs inside the caller's PowerShell session, so it leaks nothing into it: it runs `& '<node.exe>' '<entry>' @scopenArgs` in `try`, and in `finally` restores the caller's `$env:<CMD>_INSTALL_DIR` (or removes it when it was unset) and removes a `NODE_USE_ENV_PROXY` it set, then exits with node's exit code.
  - A `node.exe` that can't start (deleted, or not a program) exits 1: `$global:LASTEXITCODE` is set to `$null` before the call and 1 is kept when node left it unset, and a `catch` writes PowerShell's error to stderr with `Write-Error` and keeps 1, so neither the caller's previous exit code nor a caller's `trap { continue }` makes it exit 0.
  - `@scopenArgs` is `@args` as text, with each array argument (`a,b`) flattened into separate arguments, as PowerShell passes them to a program. So an unquoted `scopen https://x/?a=1,2` is two targets; quote any argument with a comma (`scopen 'https://x/?a=1,2'`).
  - Under legacy argument passing, which drops empty arguments and doesn't escape `"` (Windows PowerShell 5.1 whatever `$PSNativeCommandArgumentPassing` says, `$PSNativeCommandArgumentPassing = 'Legacy'`, or pwsh before 7.3 without the variable), each `"` becomes `\"` (doubling the backslashes before it), an empty argument `""`, and on Windows PowerShell an argument with whitespace gets its trailing backslashes doubled, so `node.exe` gets the arguments it was given.
  - `$PSNativeCommandUseErrorActionPreference = $false` and `$ErrorActionPreference = 'Continue'` in its own scope keep a caller's `$true` (pwsh 7.4 and later), or on Windows PowerShell 5.1 a caller's `'Stop'` with stderr redirected, from turning node's exit code or stderr into an error.
- **`<cmd>.cmd`** sets both variables through `setlocal`, then runs `"<node.exe>" "<entry>" %* & call :done %%ERRORLEVEL%% & call exit /b %%ERRORLEVEL%%` as one line, so a `)` in an argument can't end anything early, and a launcher that `--upgrade` rewrites mid-run is never read again. `:done` restores the code page and returns node's status; `call exit /b` exits with it explicitly, because a bare `exit /b` leaves the exit code of `cmd /c` (how PowerShell and every other program runs a `.cmd`) at 0. A `node.exe` that can't start leaves cmd's own non-zero code (9009 when it is missing). Arguments go through cmd's parsing: `%`, `^`, `&` and `)` are safe inside `"…"`, and a `\"` inside one counts as a quote to cmd, so the quotes in an argument have to pair up.

After writing the launchers:

- **`PATH`:** on Windows the installer adds `DIR` to the user's `PATH` when it isn't there already, and says so, along with the PowerShell command that removes it again. Elsewhere it prints the `export PATH=…` line to add when `DIR` isn't on `PATH`.
- **Execution policy:** when `Get-ExecutionPolicy` is `Restricted`, `AllSigned` or `Undefined`, PowerShell won't run `<cmd>.ps1`, so `install.ps1` prints to stderr that `<cmd>` needs `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or `<cmd>.cmd` instead. It never changes the policy itself.
- **Check:** the installer runs each command's `--version` and requires the version it installed, either alone (`1.2.0`) or in the older `<cmd> 1.2.0` form, so that a `--version` naming an older release still installs. Then it prints `<cmd> <version> installed to <launcher>` to stdout for each command.

#### How `--upgrade` uses it

`<CMD>_INSTALL_DIR` is how a command knows the installer put it there; without it, the command counts as installed with npm. When it is set, `--upgrade` uses Node's `fetch` to download `install.sh` (or `install.ps1` on Windows) from `SLICC_INSTALL_BASE_URL`, or the latest release without it, into a temporary directory, with 60 seconds to do so (`AbortSignal.timeout`); after that it prints `<cmd>: download timed out` to stderr and exits 1. It then runs `sh install.sh --dir <CMD>_INSTALL_DIR`, or `powershell.exe` (else `pwsh.exe`) `-NoProfile -NonInteractive -ExecutionPolicy Bypass -File install.ps1 -Dir <CMD>_INSTALL_DIR` without `PSModulePath` in its environment (run from PowerShell 7, the command inherits pwsh's `PSModulePath`, and Windows PowerShell started with it loses `Get-FileHash`), with the installer's stderr passed through. The new version is the one in the installer's `<cmd> <version> installed to` line. A failed download (an HTTP error status prints `<cmd>: could not download <url>: HTTP <status>`, and its body is cancelled, not left open), an installer that exits non-zero or doesn't print that line, or a missing `sh` or PowerShell makes `--upgrade` exit 1. Commands remove `<CMD>_INSTALL_DIR` from the environment of everything they start.

---

## Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

- `npm run lint`: Biome, the no-comment check and the other [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web) checks, plus `shellcheck` and `dash -n` on `install.sh` and `bin/*`.
- `npm test`: the integration tests in `test/integration/`: the repo rules and what `npm pack` ships, `bin/*` in a node kernel behind a fake page (and on slicc-kernel 1.152.2, which has no `/dev/embedder`), `host/` against fake openers on a temporary `PATH` with the platform forced, and the installers against a fake nodejs.org and a local release.
- `npm run test:windows`: on Windows, the host tests and `windows.test.mjs`, which installs with `install.ps1` under Windows PowerShell and `pwsh` and checks the launchers, `--upgrade` and the Node download for real. CI runs it on `windows-latest`; elsewhere it is skipped.
- `npm run test:unit`: the unit tests in the gitignored `test/unit/`, with the coverage of `host/` and `bin/*` in `coverage/unit/lcov.info`. The pre-commit hook wants 100% coverage of the changed lines.

CI is `.github/workflows/ci.yml`, which runs [slicc-shared-web's pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline): lint, tests, `npm run test:windows` on pull requests and in the merge queue, and the Claude and Codex reviews on pull requests. The merge queue requires `ci / integration` and `ci / review`. On a push to `main`, semantic-release publishes to npm through trusted publishing, with provenance from `ci.yml`.

## License

Apache-2.0
