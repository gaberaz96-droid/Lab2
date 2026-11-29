[README (2).md](https://github.com/user-attachments/files/35572390/README.2.md)
# Bash Antivirus and Directory Monitor

A Bash-based directory monitoring utility that scans files for configured suspicious extensions and keywords, moves flagged files into a quarantine directory, and provides an interactive restore or delete workflow.

## Overview

The script monitors a user-selected directory at a configurable interval. It creates a directory snapshot and compares later snapshots to detect changes. When a change is detected, it scans regular files in the top level of the monitored directory.

A file is flagged when its extension matches one of the configured extensions or its content contains one of the configured suspicious keywords, unless the filename and extension are listed in the whitelist.

> This is a simple educational demonstration, not a production antivirus engine. It uses basic filename and keyword heuristics and cannot reliably detect modern malware.

## Features

- Monitor a chosen source directory.
- Configure the scan interval in seconds.
- Detect selected suspicious file extensions:
  - `.exe`
  - `.bat`
  - `.vbs`
  - `.scr`
  - `.ps1`
- Search file contents for selected keywords:
  - `virus`
  - `trojan`
  - `malware`
  - `worm`
  - `ransomware`
- Skip files matched by the whitelist.
- Copy flagged files into a quarantine directory and remove them from the monitored directory.
- Display quarantined files in an interactive restore utility.
- Restore a selected file.
- Permanently delete a selected quarantined file.
- Leave a quarantined file unchanged.
- Add restored files to the whitelist.
- Use a Makefile to simplify setup, monitoring, restore, and cleanup.

## Technology stack

- Bash
- GNU/Linux command-line utilities (`find`, `grep`, `cmp`, `ls`, `cp`, `mv`, `rm`, `sleep`)
- Make

## Project structure

```text
lab2/
├── Makefile
├── antivirusd.sh
├── restore.sh
├── whitelist_func.sh
├── whitelist.txt
├── directory_info.last
├── directory_info.new
├── quarantine/
├── test/
└── README.md
```

### Main files

| File | Purpose |
|---|---|
| `antivirusd.sh` | Validates arguments, monitors the source directory, detects suspicious files, and quarantines flagged files. |
| `restore.sh` | Lists quarantined files and prompts the user to restore, permanently delete, or leave a file. |
| `whitelist_func.sh` | Provides the `is_whitelisted` function used to skip trusted files. |
| `whitelist.txt` | Stores filenames that should be excluded from future detection. |
| `directory_info.last` | Stores the previous directory listing snapshot. |
| `directory_info.new` | Stores the latest snapshot used for comparison. |
| `quarantine/` | Stores files moved out of the monitored directory. |
| `test/` | Contains sample files for exercising the scripts. |
| `Makefile` | Provides convenience targets for setup, antivirus, restore, and cleanup. |

## Requirements

- Bash.
- GNU/Linux or a compatible Unix-like environment.
- `make`.
- Permission to read and modify the monitored directory and quarantine directory.

## Setup

1. Clone or download the repository.
2. Open a terminal in the repository root.
3. Ensure the scripts are executable:

```bash
chmod +x antivirusd.sh restore.sh whitelist_func.sh
```

4. Create the quarantine directory:

```bash
make setup
```

The Makefile defaults are:

| Variable | Default | Meaning |
|---|---|---|
| `DIR` | `./test` | Directory to monitor. |
| `MALICIOUS_DIR` | `./quarantine` | Quarantine destination. |
| `INTERVAL` | `10` | Seconds between checks. |

## Run the monitor

Use the Makefile:

```bash
make antivirus
```

Override the defaults:

```bash
make antivirus DIR=./test MALICIOUS_DIR=./quarantine INTERVAL=5
```

The script can also be run directly:

```bash
./antivirusd.sh ./test ./quarantine 5
```

The direct script requires exactly three arguments:

```text
./antivirusd.sh <source-directory> <quarantine-directory> <interval-seconds>
```

The interval must be a positive integer and the source directory must already exist.

The monitoring process continues until it is stopped (for example, with `Ctrl+C`).

## Restore or manage quarantined files

Use the Makefile:

```bash
make restore
```

Or specify the directories:

```bash
make restore DIR=./test MALICIOUS_DIR=./quarantine
```

Direct invocation:

```bash
./restore.sh ./test ./quarantine
```

The interactive utility displays quarantined files and offers three actions:

1. Restore the selected file to the source directory.
2. Permanently delete the selected file.
3. Leave the file in quarantine.

When restoring a file, the script adds its filename to `whitelist.txt` so that it is not flagged again by the current whitelist matching logic.

## Whitelist behavior

The whitelist is stored in `whitelist.txt`. The helper compares the file's basename and extension with entries in the whitelist. Restoring a quarantined file adds its filename to the whitelist.

The whitelist is a simple filename-based exception list, not a cryptographically verified trust mechanism. A file with the same name and extension may be treated as trusted even if its contents differ.

## Clean generated snapshots

```bash
make clean
```

This removes:

- `directory_info.last`
- `directory_info.new`

It does **not** remove the whitelist or quarantined files.

## How monitoring works

1. Validate the source directory and interval.
2. Create the quarantine directory if needed.
3. Load the whitelist helper.
4. On the first run, scan the directory and create an initial snapshot.
5. Sleep for the configured interval.
6. Create a new directory snapshot.
7. Compare the current and previous snapshots.
8. If a change is detected, scan the directory.
9. Copy flagged files to quarantine and remove them from the source directory.
10. Update the previous snapshot and repeat.

The scan uses `find` with `-maxdepth 1`, so it checks regular files directly inside the selected directory and does not recursively scan nested subdirectories.

## Important safety considerations

- **Use a disposable test directory first.** The monitor copies flagged files to quarantine and then removes them from the source directory.
- The scripts use filename extensions and keyword matching; legitimate files can be falsely flagged.
- Keyword detection can miss malware that does not contain the configured strings.
- This project does not perform signature verification, sandboxing, behavioral analysis, or network threat intelligence.
- Quarantine filenames are based on the original basename; files with identical basenames from different paths may collide.
- The whitelist uses filenames/extensions rather than content hashes or trusted signatures.
- The supplied `restore.sh` sources `./whitelist_func` while the helper in this repository is named `whitelist_func.sh`. If that exact file naming is retained, update the source statement to `source ./whitelist_func.sh` or provide a matching helper filename before using the restore workflow.
- The Makefile and scripts assume they are run from the repository root because helper and snapshot paths are relative.
- Do not use this project as the sole protection for a real system.

## Future improvements

- Fix and test the helper sourcing path in `restore.sh`.
- Scan nested directories with a configurable recursion option.
- Use unique quarantine paths to prevent filename collisions.
- Preserve metadata and record original file paths.
- Add logging and safer error handling.
- Use file hashes and a trusted signature database.
- Add dry-run mode and explicit confirmation before removing files.
- Add tests for whitelist behavior, false positives, and restore operations.

## License

No license file is included. Add a license before redistribution.

## Author

Developed as a Bash scripting and file-monitoring project. Add the author's name and profile links here.
