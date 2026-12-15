# cpr

Interactive CLI copy utility powered by rsync with a custom ANSI progress bar, instant single-key overwrite prompts, and FAT32/exFAT guardrails.

## Features

- Powered by `rsync` (`--partial`, `--protect-args`, `--info=progress2`, `--from0` / `--files-from`) with safe handling for spaces and special characters.
- Custom progress bar with cyan completed bar, gray remaining bar, green percentage, white speed, and colored ETA, while hiding raw `rsync` progress noise.
- Automatic color suppression when `NO_COLOR` is set, `TERM=dumb`, or `stderr` is not a TTY.
- Instant single-key overwrite prompt (`y`, `n`, `a`, `s`) on TTYs by default (unless `-f` / `--force` is passed), with `input()` fallback for non-TTY input.
- FAT32/exFAT support (`--modify-window=2`, `--no-perms`, `--no-owner`, `--no-group`, `--copy-links`, no extended attributes) plus skipping files over FAT32's 4 GiB limit or with invalid FAT/exFAT characters.

## Install

```bash
cp -p ./cpr ~/.local/bin/cpr
chmod +x ~/.local/bin/cpr
cpr --version
```

## Usage

```bash
cpr [OPTIONS] SOURCE [SOURCE...] DEST
cpr ~/Pictures /mnt/backup/
cpr -f ~/Downloads/file.iso /mnt/backup/
cpr -n ~/Documents /mnt/backup/
```
