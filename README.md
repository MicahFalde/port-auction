# port-auction

When a port is "already in use" or a `curl` gives you "connection refused," this tells
you **what is actually holding the port** — the process, its PID, and the exact command —
instead of leaving you to guess.

```
$ port-auction 5000
Port 5000 is IN USE (1 holder(s)).

  PID       694
  User      you
  Process   ControlCe
  Command   /System/Library/CoreServices/ControlCenter.app/Contents/MacOS/ControlCenter
  State     LISTENING
  Family    IPv4, IPv6
  Address   *:5000
```

(That one is a classic: on recent macOS, the AirPlay Receiver — part of ControlCenter —
quietly sits on port 5000, which is why so many dev servers "won't start" there.)

## Requirements

- Python 3.6+ (standard library only — no `pip install`)
- `lsof` (preinstalled on macOS and most Linux distros)
- macOS or Linux

## Install

```bash
git clone https://github.com/MicahFalde/port-auction.git
cd port-auction

# Put it on your PATH so you can call it by name from anywhere:
ln -s "$PWD/port-auction" ~/.local/bin/port-auction   # if ~/.local/bin is on your PATH
# ...or copy it into any PATH directory:
cp port-auction /usr/local/bin/
```

You can also just run it in place: `./port-auction <port>`.

## Usage

```
port-auction <port|host:port|url> [--json]
port-auction --help
```

You can pass a bare port, a `host:port`, or a whole URL — it figures out the port:

```
port-auction 3000
port-auction localhost:3000
port-auction http://127.0.0.1:8080
```

### Free port

```
$ port-auction 65000
Port 65000 is FREE.
No process is listening on TCP port 65000.
```

### JSON output

Add `--json` for machine-readable output you can pipe into other tools:

```
$ port-auction 5000 --json
{
  "status": "in_use",
  "port": 5000,
  "holders": [
    {
      "pid": "694",
      "user": "you",
      "command": "ControlCe",
      "state": "LISTENING",
      "families": ["IPv4", "IPv6"],
      "addresses": ["*:5000"],
      "command_line": "/System/Library/CoreServices/ControlCenter.app/Contents/MacOS/ControlCenter"
    }
  ]
}
```

A free port returns `{"status": "free", "message": "..."}`.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Ran successfully (whether the port was free or in use) |
| 2 | Usage error (missing or invalid argument) |

## How it works

It runs `lsof -nP -iTCP:<port>` to find which processes hold the port, then asks
`ps -p <pid> -o command=` for each one's full command line (because `lsof`'s own name
column is truncated). A process listening on both IPv4 and IPv6 shows up as two `lsof`
rows; those are collapsed into a single entry that lists both families. If `lsof` isn't
available, it says so instead of crashing.

## License

MIT — see [LICENSE](LICENSE).
