# kobad

Archive safety inspector: kobad lists what a zip or tar file would do to your disk before you let it.

## Risks it reports

An archive is a set of instructions written by someone else. Entries can climb out of the target folder with `../`, use absolute paths, create symlinks that later entries write through, expand 40 KB into 40 GB, or set the executable and setuid bits.

## Usage

```sh
kobad download.tar.gz
```

```
entries          3,412
unpacked size    1.8 GB      ratio 61:1
BLOCK  ../../.ssh/authorized_keys     escapes destination
BLOCK  cache -> /etc                   symlink out of tree
WARN   bin/helper                      setuid bit
WARN   README and readme               collide on case insensitive disks
```

Nothing is written during inspection.

## Unpacking with rules

```sh
kobad extract download.tar.gz --into ./out
```

Extraction refuses every BLOCK entry, strips special mode bits and stops when a limit is passed. The destination must be empty or absent, so existing files are never replaced. If any blocked entry is found, the default is to unpack nothing at all; `--skip-blocked` takes the rest.

## Limits you can set

| Option | Default |
|---|---|
| `--max-bytes` | 4G |
| `--max-files` | 100000 |
| `--max-ratio` | 200 |
| `--max-depth` | 32 |

Nested archives are reported but not opened. Use `--recurse 2` to look inside them, with the same limits applied to the running total.

## Why check while streaming

The sizes declared in headers can be false. kobad counts bytes as they are decompressed and aborts the moment the true total crosses the limit, removing the partial output.

## Install

```sh
python3 -m zipapp src -o kobad.pyz -p "/usr/bin/env python3"
```

Then move `kobad.pyz` onto your path. Python 3.11 covers zip, tar, gzip, bzip2 and xz. Other formats are declined by name.

## Exit status

0 safe to unpack, 1 warnings, 2 blocked entries or exceeded limits, 3 corrupt archive.

## What stays your job

kobad judges structure and says nothing about content. A well behaved archive can contain a malicious installer, and unpacking it safely does not make running it safe. Encrypted zip entries are listed with their names but cannot be measured, so the ratio shown excludes them.

## Inside a service

If users upload archives to your application, call the inspector before any other code touches the file and run extraction in a process with its own memory and time limits. Treat a nonzero status as a rejected upload and show the first blocking reason to the sender. Unpack onto a volume with a quota, so that a mistake in the limits fills one small disk and leaves the rest of the machine running.

The same reasoning applies to build pipelines that fetch release bundles from third parties.

Log the archive name, the verdict and the limit that fired. Patterns in those lines show whether your limits are too tight for honest users or whether someone is probing, and the two call for quite different responses.

Review those limits again as your users' files grow.
