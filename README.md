# topdirs

A command-line tool for Linux that lists directories by allocated disk space, with absolute paths and optional JSON output.

**Bash 4+ · GNU coreutils · Linux**

[Português (BR)](README.pt-BR.md) · English

## Example

```console
$ topdirs "$demo" -n 4 -d 1 --no-color --no-bar
> varrendo /tmp/topdirs-demo.XXXXXX (profundidade 1)

#       TAMANHO      %
 1     8.0MiB  53.3%   /tmp/topdirs-demo.XXXXXX/archive
 2     4.0MiB  26.6%   /tmp/topdirs-demo.XXXXXX/cache
 3     2.0MiB  13.3%   /tmp/topdirs-demo.XXXXXX/logs
 4     1.0MiB   6.6%   /tmp/topdirs-demo.XXXXXX/nome\nquebrado

4 pasta(s) · total varrido 15.0MiB · 0s
Filesystem único (-x). Use -X para incluir outros mounts.
```

Output from a local test of version 1.0.0, with the temporary directory suffix shortened. File allocation and percentages may vary by filesystem. The CLI currently uses Portuguese labels.

## Installation

```bash
git clone https://github.com/glearflame/topdirs.git
cd topdirs
./install.sh
```

The installer uses ~/.local/bin for a normal user and /usr/local/bin when run as root. Make sure the destination is on your PATH.

Requires Bash 4+ and GNU coreutils. Install jq for JSON output; ionice is optional for gentle mode.

## Usage

```bash
topdirs /home -n 10
topdirs /var -d 3 -t 1G
topdirs / -d 2 --no-nested
topdirs /home --json | jq -r '.[].path'
topdirs /home -g
```

| Option | Effect |
| --- | --- |
| `-n, --count N` | Number of entries (default: 20). |
| `-d, --depth N` | Scan depth (default: 2). |
| `-X, --cross-mounts` | Include other filesystems. |
| `-e, --exclude PATTERN` | Exclude a path; repeatable. |
| `-t, --threshold SIZE` | Minimum size (e.g. 500M, 2G). |
| `--no-nested` | Hide descendants of included directories. |
| `--df-check` | Compare scanned blocks with filesystem usage. |
| `--apparent-size` | Measure logical rather than allocated size. |
| `--json` | Structured output (requires jq). |
| `--no-bar, --no-color, --ascii` | Display options. |
| `-g, --gentle` | Lower CPU and I/O priority. |
| `-q, --quiet` | Suppress headings and summary. |
| `-h, --help; -V, --version` | Help or version. |

Short options take a separate argument: `-n 10`, not `-n10`. Long options also accept an equals sign.

## Implementation

- Uses a single GNU `du -k -0` invocation and sorts NUL-delimited records numerically.
- Reports paths containing newlines and tabs with escaped display characters; JSON retains the original names.
- Counts hardlinked files once per scan.
- Excludes /proc, /sys, /dev and /run by default and stays on one filesystem unless `-X` is selected.
- Reports unreadable directories and other I/O failures in normal output.

By default the tool reports allocated blocks, not logical file size. Percentages are relative to the scanned tree and can exceed 100% when parent and child directories are included.

A basic `du -h | sort -h | head` pipeline sorts ascending and is unsafe for filenames with newlines. topdirs handles those cases using numeric sorting and NUL-separated records.

## Reproduce the example

```bash
demo="$(mktemp -d /tmp/topdirs-demo.XXXXXX)"
mkdir -p "$demo"/{archive,cache,logs} "$demo/"$'nome\nquebrado'
dd if=/dev/zero of="$demo/archive/data" bs=1M count=8 status=none
dd if=/dev/zero of="$demo/cache/data" bs=1M count=4 status=none
dd if=/dev/zero of="$demo/logs/data" bs=1M count=2 status=none
dd if=/dev/zero of="$demo/"$'nome\nquebrado'/data bs=1M count=1 status=none
topdirs "$demo" -n 4 -d 1 --no-color --no-bar
```

Use this test directory to inspect behavior without scanning system files. The temporary directory is left available for inspection.

## Known limitations

- `-a/--all` is accepted but does not yet include individual files.
- `--df-check` is meaningful only when the target is a mountpoint. It is a comparison, not a guarantee of exact equality.
- Files held open after deletion, filesystem overhead, exclusions, permissions and bind mounts may cause differences between `du` and `df`.
- Layered or copy-on-write filesystems require care when interpreting allocated sizes.
- Interface messages are in Portuguese. JSON keys are language-neutral.

## Development

```bash
bash -n topdirs
./topdirs --version
./topdirs --help
shellcheck topdirs install.sh
```

## License

[MIT](LICENSE) — copyright 2026 Glear flame.
