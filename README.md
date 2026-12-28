# aidiem-box

The small Linux that the [aiDiem](https://aidiem.app) app starts when an agent runs a command. It has no network and lasts for one answer.

The files are under [Releases](../../releases).

| File | What it is |
| --- | --- |
| `box-arm64-….img` | The disk: Ubuntu 24.04 packages, Node.js and two small scripts that start it (`/box/init`, `/box/agent.py`) |
| `box-arm64-….kernel.gz` | The Ubuntu kernel, unchanged |
| `ubuntu-sources.tar` | The source of every Ubuntu package in the two files above |
| `packages.txt` | Every package with its version and SHA-256 |

The app checks the size and SHA-256 of both files before it uses them.

## Licenses

Each package keeps its own license. They are on the disk under `/usr/share/doc/<package>/copyright`, and in `ubuntu-sources.tar`. The Linux kernel is GPL-2.0. Node.js is unchanged from [nodejs.org](https://nodejs.org/dist/), with its license at `/usr/local/LICENSE`.

Ubuntu is a trademark of Canonical Ltd. This project is not made or endorsed by Canonical.
