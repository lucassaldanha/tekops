# tekops usage

Every command. See the [README](README.md) for installing and building.

Anything you would otherwise export as a `TEKOPS_*` variable can live in a
config file instead - see [Configuration file](#configuration-file).

    tekops logs [path]
    tekops dump-logs [path] [-n N|all] [-o FILE|-] [--gist] [--header] [--doctor]
    tekops peers
    tekops health
    tekops head
    tekops doctor
    tekops duties
    tekops validators
    tekops version
    tekops log-level <LEVEL> [--filter=org.example ...]
    tekops log-level <URL> [-y]
    tekops about
    tekops autocomplete [bash|zsh|fish]
    tekops update [check|latest|<version>]

## logs

    tekops logs                  # /var/log/teku/teku.log, or $TEKOPS_LOGS_FILE, or a detected container
    tekops logs /var/log/x.log   # tails that path instead
    tekops logs -n 2000          # 2000 lines of scrollback instead of the default 500
    tekops logs --lines 0        # skip existing output, follow only new lines
    tekops logs --container rocketpool_eth2   # read a container's logs
    tekops logs --el             # just the execution client's log, once one is set up

`logs` opens with the last 500 lines already in the buffer and then follows
new output. `-n`/`--lines` changes that count; it is passed straight to
`tail -n`, so `0` means "show nothing existing, follow only what arrives
next". The pre-loaded lines go into the scrollback buffer, not just on
screen, so searching covers all of them from the moment the session starts.

**`tekops logs teku` no longer works.** The source-name argument was removed:
the first positional is now always a path. Typing `teku` there reads as a file
named `./teku` in the current directory, which almost never exists, so it fails
with a bare "no such file" error that gives no hint why. Drop the word -
`tekops logs` alone already tails the Teku log (or a detected container).

Under Docker the source is a container rather than a file. See
[Docker deployments](#docker-deployments).

### Reading a UTC log in your own time

    tekops logs --tz local               # this host's timezone
    tekops logs --tz Pacific/Auckland    # any IANA zone name

Logging UTC is the recommendation (see
[Timezones](#timezones-the-two-processes-must-agree-on-a-clock)), but a UTC
stamp is awkward to read when you are asking "what happened ten minutes
ago". `--tz` rewrites each line's timestamp into the zone you name, keeping
the line's own layout and appending the offset so a converted time can never
be mistaken for one the node wrote:

    2026-09-17T19:17:51,172 INFO ...            # as written
    2026-09-18T07:17:51,172+12:00 INFO ...      # with --tz Pacific/Auckland

- **Timestamps are read as UTC.** That is what the flag is for. A node that
  already logs local time gets shifted a second time, and nothing in the line
  tells tekops otherwise. The exception is a timestamp that states its own
  offset, like the `+0000` in Teku's log-file layout: that one is converted
  from the time it actually names.
- **The offset is looked up per line**, so a session spanning a DST change
  shows each side at its own offset. The exception is Teku's time-only console
  layout, which carries no date: those lines use the offset in force when the
  session started.
- Lines without a recognisable timestamp - stack-trace continuations, anything
  shown as-is - are left untouched.
- `--tz UTC` is accepted and renders `+00:00`, which is a way to confirm the
  node really is logging UTC.
- `--tz` can also come from `$TEKOPS_TZ` or `tz` in the config file. An unknown
  name is an error naming where it came from, including from the variable:
  silently falling back to UTC when you asked for local time would be the
  confusing outcome.

**`dump-logs` does not take `--tz`.** A dump is something you share, and it
stays in the node's own time.

### Separated deployments: two logs at once

    tekops logs                                    # both processes, merged, if both are found
    tekops logs --vc                               # just the validator client
    tekops logs --bn                               # just the beacon node
    tekops logs --vc-container rocketpool_validator
    tekops logs --vc-logs-file /var/log/teku/validator.log

A separated deployment runs the beacon node and the validator client as two
processes with two logs. Rocket Pool's External Consensus Client mode is the
common case - the validator runs under Docker against a beacon node Rocket
Pool did not start - but a separated bare-metal node has the same shape with
two files.

**With both sources known, `logs` shows both, merged into one timeline and
tagged:**

    [bn] 14:02:11.104 INFO  - Slot event: slot=1234567
    [vc] 14:02:11.210 INFO  - Attestation published slot=1234567
    [bn] 14:02:11.402 WARN  - Late block import (312ms)
    [vc] 14:02:11.887 INFO  - Duties scheduled for epoch 38580

Lines are ordered by their own timestamps, not by when they arrived, so what
the beacon node was doing at the moment the validator did something reads off
in sequence. Live output is held for 250ms before being written, which is what
buys that ordering when one producer delivers in bursts - `docker logs`
routinely does. **With one source there is no tag and no delay**; the output
is exactly what it has always been.

`-n` is per source. `-n 500` means the last 500 lines of each, merged.

The validator's source resolves on its own ladder, the same shape as the
beacon node's: `--vc-container` / `--vc-logs-file`, then
`$TEKOPS_VC_CONTAINER` / `$TEKOPS_VC_LOGS_FILE`, then `vc_container` /
`vc_logs_file` in the config file, then `docker ps` detection. The beacon
node's existing spellings - the positional path, `--container`,
`$TEKOPS_CONTAINER`, `$TEKOPS_LOGS_FILE`, `container`, `logs_file` - are
its own.

**Naming one side by flag or environment variable shows only that side.**
`tekops logs --container rocketpool_validator` prints that one stream, as it
always has, even on a host where detection also finds a consensus container.
Naming both shows both.

**The config file does not work that way, and this is a real change.** A
configured `container` alongside a detected validator container now yields
*both* streams where it previously yielded one. That is deliberate: a flag or
a variable is typed for this invocation, whereas the config file is ambient
and describes the node. It is also what makes the common separated deployment
work with no flags at all - a bare-metal beacon node with `logs_file`
configured, beside a Rocket Pool validator container.

**A bare-metal beacon node needs no config at all if it writes the default
path.** `docker ps` cannot see a process that is not in a container, so
`/var/log/teku/teku.log` being there is the only evidence tekops has of one:
when it exists and nothing else named the beacon node, that is the `bn`
source, detected validator container or not. On a host without that file -
Rocket Pool's External Consensus Client mode, where the beacon node lives
somewhere else entirely - nothing is assumed, and `tekops logs` shows the
validator alone.

`--bn`, `--vc` and `--el` filter whatever resolved, rather than naming
anything. Each one keeps its own process and drops the other two. They are
mutually exclusive, and asking for a process that has no source is an error
naming that process rather than an empty session.

#### Timezones: the two processes must agree on a clock

**The merge orders lines by the timestamps the processes write, and takes them
at face value.** That is only meaningful if both processes stamp the same
clock. Almost nothing Teku writes states a zone - a stock bare-metal node's
JSON is `2026-09-17T19:17:51,172` and the console layout both Docker stacks
use is `2026-09-14 01:16:54.217`; only log4j2's ECS template writes the
`Z`-suffixed UTC form. Teku's log-file layout does state one
(`2026-12-09 01:10:51.119+0000`), but the merge still orders by the time as
printed and ignores the offset, so every layout is compared the same way. So a
bare-metal beacon node logging local time beside a
validator container running UTC produces two sets of timestamps that cannot be
compared, and the merge then puts every line of one process before every line
of the other.

tekops does not try to correct that. It cannot know which reading is right,
and rearranging a node's logs on a guess is worse than an ordering you can
explain. **It notices and tells you**, once, in the output:

    *** tekops: bn stamps its log 12h ahead of vc, so the two are interleaved
    by times that do not mean the same thing - set both processes to log UTC
    (log4j2: %d{ISO8601}{UTC})

It notices by comparing each line's timestamp against the machine's own clock
when that line arrived, and taking the smallest such difference as that
process's offset - smallest because the delay in delivering a line is never
negative, so the smallest sample is the least distorted. A backlog is harmless
to this: its lines were stamped long before they arrived and produce large
differences, and the first live line produces a small one that wins.

It only speaks when the two disagree **by at least fifteen minutes, and by
within a second of a multiple of fifteen minutes**. Every real timezone offset
is a multiple of that; a process that has merely been quiet for a while is
only that, to the second, by coincidence. Below the bar is ordinary delivery
jitter and is ignored.

**The fix is in the node, and it is one word.** In Teku's log4j2 configuration,
give the date pattern a timezone:

    %d{ISO8601}{UTC}

Do the same for the validator client, and for the console appender if you read
the journal too. With `monitorInterval` set, log4j2 picks the change up
without a restart. Once both processes agree, the note stops appearing - which
is a convenient way to confirm the change took.

#### One more limitation worth knowing

**Midnight in a backlog.** Teku's console layout has a time-only variant with
no date. Those lines inherit the date of the last full timestamp from the same
source, and a backwards jump in time of day is read as a day rollover. With
no full timestamp to go on, the first line is placed on the day nearest when
the session started. A live session crosses midnight correctly; a `-n` backlog
that spans midnight can misorder around the boundary.

### Execution-client logs

    tekops logs                                        # Teku and the EL, merged, once the EL is set up
    tekops logs --el                                   # just the execution client
    tekops logs --el-container eth-docker-execution-1  # just that container's log
    tekops logs --el-logs-file /var/log/besu/besu.log  # just that file

tekops does not find an execution client on its own: there is no detection
and no default path. Besu writes no log file unless configured to, so on most
Docker nodes the container is the thing to name. Set it once in the config
file:

```toml
el_container = "eth-docker-execution-1"   # or:
el_logs_file = "/var/log/besu/besu.log"   # only reached when el_container is unset
```

or with `$TEKOPS_EL_CONTAINER` / `$TEKOPS_EL_LOGS_FILE`, or per run with
`--el-container` / `--el-logs-file`. The ladder is flag, then variable, then
config file, container before file within each.

With the EL configured, `tekops logs` merges it with Teku's log into one
timeline, and every line is tagged `[bn]`, `[vc]` or `[el]`:

    [bn] 2026-12-09 01:13:36.990 INFO  - Slot Event  *** Slot: 15829566 ...
    [el] 2026-12-09 01:13:37.151+0000 | engine-ordered-execution-0 | INFO  | EngineForkchoiceUpdatedV3 | FCU(VALID) | ...

Lines with the same timestamp go in `bn`, `vc`, `el` order. `-n` is per
source, so a three-source session buffers up to three times as much.

**Besu's lines are coloured and ordered**, because Besu writes the same
pipe-delimited layout as Teku's log file. Other execution clients (Geth,
Nethermind, Reth) pass through as-is, tagged `[el]`. tekops cannot read their
timestamps, so their lines are not ordered against Teku's.

How the EL fits the rules above:

- **Naming any process by flag or variable shows only the processes you
  named.** `tekops logs --el-logs-file x` shows the EL alone, and
  `tekops logs --container c` hides a configured EL. A config entry is not a
  name in this sense: a configured EL joins whatever else resolved.
- **An exported variable counts.** With `$TEKOPS_CONTAINER` set in your
  shell, a configured EL stays hidden, and `tekops logs --el` says so.
- **With only the EL configured**, `tekops logs` still looks for Teku at its
  default path, and if that file is missing says so beside the EL stream.

`dump-logs` does not include the execution client's log. Its anonymiser is
tuned for Teku, and Besu lines carry enode URLs, IP addresses and peer IDs
that `--gist` would upload.

### In the pager

`logs` opens `less` in follow mode, so everything `less` does is available:

| Key | Effect |
| --- | --- |
| `q` | quit the session |
| `Ctrl+C` | stop following, leaving the buffer on screen |
| `F` | resume following after `Ctrl+C` |
| arrows, `PgUp`/`PgDn` | scroll back through everything buffered this session |
| `/pattern`, `?pattern` | search forward, search backward |

`Ctrl+C` does not kill tekops. The terminal delivers it to the whole
foreground process group, so `less` catches it and drops out of follow mode
while tekops and the log producer keep running - which is what makes `F` able
to resume. Quitting with `q` is how a session ends.

`tekops` deliberately ignores `SIGTERM` and `SIGHUP` too, so that a dropped
SSH connection cannot kill it mid-session and orphan the process feeding the
pager. One consequence: `kill <tekops-pid>` will not end a session either.
Use `q`, or `pkill -9 -f tekops` for one that is genuinely stuck.

A session buffers at most 256 MiB of colourized output. On reaching that it
stops following and says so in-band:

    *** tekops: 256 MiB buffer limit reached, stopped following.
    *** Scrollback and search still work. Quit and rerun to resume.

The buffer is a real file rather than a pipe, which is what lets `less`
answer a failed search immediately instead of blocking forever waiting for
output that may never arrive.

## dump-logs

    tekops dump-logs                       # last 1000 lines -> ./tekops-dump-<timestamp>.txt
    tekops dump-logs -n 2000               # 2000 lines instead
    tekops dump-logs -n all                # the whole log
    tekops dump-logs -o ./teku-issue.txt   # write somewhere specific
    tekops dump-logs -o - | less           # write to stdout
    tekops dump-logs --header              # prepend a provenance block
    tekops dump-logs --doctor              # embed a doctor report above the logs
    tekops dump-logs --gist                # upload to a secret gist instead of writing a file

`dump-logs` produces one artifact you can hand to a maintainer: the last N log
lines with sensitive values anonymised. The source is resolved exactly as for
[`logs`](#logs) - the same optional path, the same `--container`, the same
`$TEKOPS_CONTAINER` / `$TEKOPS_LOGS_FILE` / `docker ps` ladder - so anything
that works there works here.

That includes [separated deployments](#separated-deployments-two-logs-at-once):
`--vc-container`, `--vc-logs-file`, `--bn` and `--vc` all work the same, and
with both sources known the dump is one merged, `[bn]`/`[vc]`-tagged stream
rather than one process's half of it. The header names both sources. `-n` is
per source here too.

The tag is added *after* anonymising, so the redactor only ever sees the
node's own bytes and cannot rewrite the column saying which process a line
came from.

A source that cannot be read does not cost the dump its working half, but it
does not vanish silently either - the reason is written into the artifact as a
`*** tekops:` note, because the dump exists to be handed to someone else. Only
when nothing can be read does the command fail.

Where the output goes:

| Flags | Result |
| --- | --- |
| neither | writes `./tekops-dump-<timestamp>.txt` |
| `-o PATH` | writes `PATH` |
| `-o -` | writes the dump to stdout, and nothing else to stdout |
| `--gist` | uploads, writes no file |
| `--gist -o PATH` | writes `PATH` **and** uploads |
| `--gist -o -` | refused: both want stdout |

With a file, its path is printed on stdout once it is written; with `-o -`
it is not, so the output pipes cleanly. The redaction summary always goes to
stderr.

`-n all` reads the whole log. Whatever `-n` says, tekops stops reading a
source at 16 MiB and notes it in the dump, so a months-old log file cannot
fill the node's memory.

The file is written with owner-only permissions (0600). With no flags the
contents are exactly the redacted lines and nothing else, so the file stays
pipeable and diffable; `--header` and `--doctor` each add a labelled block
above them.

### What gets anonymised

Every byte written passes through the anonymiser - the header and the doctor
report included, not just the log lines.

| Replaced | Becomes |
| --- | --- |
| IPv4 and IPv6 addresses, including inside multiaddrs | `<ip-1>` |
| libp2p peer ids (`16Uiu2HA…`, `12D3KooW…`, `Qm…`) | `<peer-1>` |
| ENRs (`enr:-…`) | `<enr-1>` |
| BLS validator pubkeys (`0x` + 96 hex) | `<pubkey-1>` |
| Execution addresses (`0x` + 40 hex): fee recipient, withdrawal, deposit | `<address-1>` |
| Validator indices, when a keyword names them (`Validator 471293`, `index=…`) | `<validator-1>` |
| Graffiti | `<graffiti-1>` |
| Usernames in `/home/<user>/…` and `/Users/<user>/…` | `<user-1>` |
| Hostnames, when a keyword names them (`host=…`, `hostname: …`) | `<host-1>` |
| Credentials in URLs: `user:pass@`, and API keys in the path | `<secret-1>` |

**Placeholders are stable within one dump.** The same peer is `<peer-1>` every
time it appears, so "this peer disconnected, then reconnected" and "this
validator missed two attestations" survive anonymisation. That is the whole
reason values are pseudonymised rather than blanked - a flat `<redacted>`
destroys exactly the correlations that make a log diagnosable.

Ports, hostnames of well-known providers and the rest of a path are kept. An
endpoint URL comes out as `https://mainnet.infura.io/v3/<secret-1>`: which
provider the node talks to is diagnostic, the key is not.

### What is deliberately not anonymised

Block roots, state roots, slots, epochs, ports, peer counts, byte counts,
durations, timestamps, version strings, logger and exception class names.

These are left alone on purpose. Block and state roots are `0x` + 64 hex and
appear on nearly every line; a validator index is a bare integer,
indistinguishable in shape from a slot or a port. Redacting them would make
the dump unreadable, which is why validator indices are matched by the keyword
in front of them rather than by their shape, and why pubkeys and addresses are
matched on an exact hex length rather than a range.

**The anonymiser is pattern matching, not a guarantee.** It is good at the
shapes Teku actually emits, and it can miss something unusual. Read
the file before you share it - that is what the `--gist` confirmation exists
for.

### Anonymising any log file

    tekops dump-logs ./lighthouse.log -n all -o ./lighthouse-anon.txt
    journalctl -u geth --no-pager | tekops dump-logs /dev/stdin -n all -o -
    tekops dump-logs ./besu.log -n all --gist

The anonymiser does not care where the log came from. Give `dump-logs` a path
and it reads that file as plain text, one line at a time: a consensus or
execution client, a systemd journal export, a log copied off another machine.
It does not parse the lines, so they come out in the same order they went in,
and the file does not need to be Teku's or to have timestamps at all.

With a path it touches nothing on the node - no `docker`, no Beacon API - so
it works on your own machine too, against a log someone copied over. It needs
`tail`, which every Linux and macOS machine has.

A few things to know:

- **Pass `-n all` for the whole file.** Without it you get the last 1000
  lines, same as on the node. Either way, reading stops at 16 MiB with a
  `*** tekops:` note.
- **Piped input goes through `/dev/stdin`.** `-` is not special as a path; it
  is read as a file named `-`. It is special for `-o`, where it means stdout.
- **The patterns were written for what Teku logs.** Other clients may print
  sensitive values in shapes it does not recognise - a validator index after a
  keyword Teku does not use, for instance. Read the result before you share it.

### Uploading to a gist

    export GITHUB_TOKEN=ghp_...     # a PAT with the 'gist' scope
    tekops dump-logs --gist

`--gist` needs a GitHub token, read from `$GITHUB_TOKEN` and then `$GH_TOKEN`.
GitHub removed anonymous gist creation in 2018, so there is no token-free
path. The token is checked before a single log line is read, so a missing one
fails immediately rather than after the work. See
[Getting a token](#getting-a-token) below.

Gists are created **secret**: unlisted and not indexed, but still readable by
anyone who has the link. There is no `--public` flag. Treat the link as the
secret.

Before uploading, `dump-logs` shows the redaction summary and the first few
lines and asks:

    about to upload 1000 lines (214 KB) to a secret gist
    redacted 47 values across 9 categories

      2026-09-14 21:14:09.884 INFO  - Peer <peer-1> at /ip4/<ip-1>/tcp/9000 connected
      ...

    upload? [y/N]

`-y`/`--yes` skips the prompt. Writing a local file never prompts - nothing
has been published, and the file is the thing you would inspect.

On success the gist URL is the only thing printed to stdout, so
`tekops dump-logs --gist | pbcopy` does the obvious thing; the redaction
summary goes to stderr. Dumps over 2 MB are refused rather than uploaded,
because GitHub truncates large gist files in the web view and a silently
truncated dump is worse than an error.

#### Getting a token

The token only needs permission to create gists - nothing else. Either kind of
personal access token works (github.com > Settings > Developer settings >
Personal access tokens):

- **Fine-grained:** no repository access, and under *Account permissions* set
  **Gists** to *Read and write*.
- **Classic:** tick only the **`gist`** scope.

If the `gh` CLI is already logged in on the machine, you can reuse its token
instead of creating one:

    GITHUB_TOKEN=$(gh auth token) tekops dump-logs --gist

A browser `gh auth login` includes the `gist` scope. If `gh` was set up some
other way and the upload is rejected, add the scope with
`gh auth refresh -s gist`.

To keep the token out of your shell history, read it in rather than typing it
on the command line:

    read -rs GITHUB_TOKEN && export GITHUB_TOKEN

`sudo` drops environment variables by default. If the log is only readable by
root, pass the token through explicitly:

    sudo --preserve-env=GITHUB_TOKEN tekops dump-logs --gist

### --doctor

`--doctor` runs the same checks as [`tekops doctor`](#doctor) and embeds the
report above the logs, so one paste carries both the symptom and the node's
state. It is opt-in because it is the one flag that costs real time: doctor
makes up to seven calls against the node, which on a node that is not
answering is around twenty seconds.

A doctor failure never fails the dump. If the probes cannot reach the node the
report says so and the logs are still written - this command exists for the
case where the node is sick.

## peers

Prints peer counts grouped by direction and protocol, plus the total, rather
than one row per peer:

    +-----------+----------+-------+-------+
    | Direction | Protocol | Count | Total |
    +======================================+
    | inbound   | QUIC     | 95    | 200   |
    |-----------+----------+-------+-------|
    | inbound   | TCP      | 75    | 200   |
    |-----------+----------+-------+-------|
    | outbound  | QUIC     | 24    | 200   |
    |-----------+----------+-------+-------|
    | outbound  | TCP      | 6     | 200   |
    +-----------+----------+-------+-------+

The Protocol column is derived from each peer's `last_seen_p2p_address`
multiaddr (QUIC if it advertises a `/quic` component, TCP otherwise) rather
than the peer's ENR, which the Beacon API doesn't reliably populate.

## health, head

`health` reports health and sync status. `head` reports the chain head slot
and root plus the finality checkpoints.

## doctor

    tekops doctor
    tekops doctor --stack eth-docker
    tekops doctor --data-dir /mnt/teku-data
    tekops doctor --json

`health` answers one narrow question - what does `/eth/v1/node/health` say,
plus the syncing endpoint. `doctor` is the comprehensive pass: it runs a
series of checks across the Beacon API, the Prometheus metrics page, Docker
container state, and host resources (disk, memory, load), then prints a
pass/warn/fail report. It's built for two situations: an operator
self-assessing a node, and an operator pasting the output into a chat when
asking for help - which is why the report is plain aligned text rather than a
boxed table.

It accepts `--api-url` (or `$TEKOPS_API_URL`), `--bn-metric-url` (or
`$TEKOPS_BN_METRIC_URL`), `--vc-metric-url` (or `$TEKOPS_VC_METRIC_URL`),
`--stack` (or `$TEKOPS_STACK`), `--data-dir` (or `$TEKOPS_DATA_DIR`), and
`--json` - see [Endpoints](#endpoints) for the defaults.

**`doctor` applies `docker ps` detection to the port defaults; the other network
commands don't.** Every other command reads only `--stack`/`$TEKOPS_STACK`
and, if the endpoint turns out to be unreachable, suggests `--stack` in a hint
afterward. `doctor` is already running `docker ps` for the container checks, so
it applies that detection up front to `--api-url`, `--bn-metric-url` and
`--vc-metric-url` as well - on an Eth Docker host with no flags given, it
probes `:5052`, `:8008` and `:8009` straight away rather than failing against
the bare-metal defaults first. One consequence: `doctor` never prints the
`--stack` hint, because detection has already had its say by the time an
endpoint would be judged unreachable.

`--data-dir` only matters on bare-metal. The disk-free check resolves its
target as `--data-dir` > `$TEKOPS_DATA_DIR` > `/var/lib/teku`. On the two
Docker stacks it ignores that default entirely and instead reads the
consensus container's own mounts, picking the most specific one; `--data-dir`
(or the environment variable) still overrides that if you pass it.

**Container checks don't appear in the report at all on bare-metal** - not as
a greyed-out "n/a" row, just absent, since a bare-metal node has no restart
count to show.

**`doctor` detects the two processes separately.** It looks for a consensus
container (`*-consensus-1`, `*_eth2`) and a validator container
(`*-validator-1`, `*_validator`), and lets them answer independently. That
matters on a separated deployment: Rocket Pool in External Consensus Client
mode runs the validator under Docker against a beacon node it did not start,
which used to be reported as plain `bare-metal` with the validator container
unchecked and the validator metrics probed on the bare-metal port.

The report header names both processes when they disagree, and collapses to
one name when they don't:

    bare-metal · teku/v25.1.0 · linux x86_64                  # all-in-one
    bn bare-metal teku/v25.1.0 · vc rocketpool teku/v25.1.0   # separated
    bn bare-metal teku/v25.9.0 · vc bare-metal teku/v25.7.1   # mid-upgrade

The version half splits on the same rule, so a validator left behind on an
older Teku than the beacon node is visible rather than hidden behind the
beacon node's number. Neither process borrows the other's version: an
unreachable endpoint reads `version unknown`.

**`validator container` appears only on a deployment that has one.** A
combined deployment runs Teku's validator inside the consensus container, so
there is no second container to inspect and no row for it - absence is not a
failure here, unlike a missing consensus container. `container restarts`
stays a single row covering whichever container has restarted most, whether
that is the consensus one, the validator one, or the only one on the host.

A dead execution container is not checked directly; it is usually caught
indirectly instead (`execution layer` if Teku notices the execution client is
offline, `validator metrics` if the validator client stops answering its
scrape).

### Exit code

`0` when every check passes or the worst outcome is a warning. `1` when any
check fails. Unlike `tekops update check`, whose `0` means only that the
check itself completed, doctor's exit code is a direct function of the
findings - script against it (`tekops doctor || alert`) rather than assuming
`0` just means the command ran.

### Checks

The thresholds below are conservative defaults picked for a home-staker
mainnet node, not measurements taken from a specific setup - treat them as a
starting point.

| Check | Pass | Warn | Fail |
| --- | --- | --- | --- |
| beacon api | ready | syncing | not ready, unreachable |
| beacon node metrics | reachable, version found | reachable but the metric family is absent (wrong port) | unreachable |
| validator metrics | reachable, version found | reachable but the metric family is absent (wrong port) | unreachable |
| sync status | synced | syncing | - |
| execution layer | online | - | offline (`el_offline`) |
| optimistic head | verified | - | unverified |
| finality lag | <= 3 epochs behind | 4-6 epochs | > 6 epochs |
| peer count | >= 20 peers | 1-19 peers | 0 peers |
| validator keys | any `active_ongoing` | 0 `active_ongoing` (none loaded, or only other statuses) | - |
| duties published | any of blocks/attestations/sync messages/aggregates > 0 | all four are 0 | - |
| consensus container (Docker stacks only) | the consensus container is up | - | the consensus container is not running, or none found |
| validator container (when a separate one exists) | the validator container is up | - | the validator container is not running |
| container restarts (Docker stacks only) | 0 restarts | 1-4 restarts | >= 5 restarts |
| disk free | >= 50 GiB | < 50 GiB | < 20 GiB |
| memory available | >= 1 GiB | < 1 GiB | - |
| load average (1 min) | <= number of CPUs | > CPUs, up to 2x | > 2x CPUs |

`duties published` and `memory available` never fail, only warn: a validator
client that restarted moments ago legitimately reports zero duties, and
Teku's heap is preallocated, so low available memory (as distinct from low
*total* memory) is a healthy node's normal steady state, not a leak.

`metrics layout` isn't in the table above because it isn't a fixed-threshold
check - it's a diagnostic that only appears when the two metrics endpoints
disagree with each other, and it only ever warns. It fires on exactly two
shapes: `--bn-metric-url` turning out to be a validator client's endpoint
(most often because `metric_url` is still set under its old meaning - see
"The metrics endpoints" below), or `--bn-metric-url` exporting both
processes' metrics while `--vc-metric-url` is unreachable, which reads as an
all-in-one deployment.

### Sample output

    tekops doctor

      eth-docker · teku/v25.1.0 · linux x86_64

      ✔  beacon api           ready at http://localhost:5052
      ✔  beacon node metrics  teku/v25.1.0 at http://localhost:8008/metrics
      ✔  validator metrics    teku/v25.1.0 at http://localhost:8009/metrics
      ✔  sync status          synced, head 8891234
      ✔  execution layer      online
      ✘  optimistic head      head unverified by the execution client; duties will not be performed
      ✔  finality lag         1 epoch
      ⚠  peer count           12 peers (want >= 20)
      ✔  validator keys       142 active_ongoing, 4544.00 ETH
      ⚠  duties published     none yet (normal if the validator client restarted recently)
      ✔  consensus container  eth-docker-consensus-1 up
      ✔  validator container  eth-docker-validator-1 up
      ✔  container restarts   0
      ✔  disk free            412.0 GiB on /var/lib/docker/volumes/eth-docker_consensus-data/_data
      ⚠  memory available     0.8 GiB of 31.3 GiB
      ✔  load average         1.20 (8 cpus)

    1 failure, 3 warnings.

No ANSI escape sequences are ever emitted, and every value interpolated into a
finding (versions, mount paths, container names, node error text) is
sanitized first, the same as everything else tekops prints from data it
didn't author.

## log-level

    tekops log-level info                                  # global change
    tekops log-level debug --filter=tech.pegasys.teku.sync # scoped to loggers
    tekops log-level https://gist.github.com/someone/abc123 # a prepared body
    tekops log-level https://gist.github.com/someone/abc123 -y

Sends a `PUT` to `/teku/v1/admin/log_level` to change the node's runtime log
level - the only mutating command `tekops` has. The level is a positional
argument, e.g. `tekops log-level info`, sent to the API exactly as typed (no
case normalization). Repeat `--filter` to scope the change to one or more
logger names (e.g. `tech.pegasys.teku.networking`, or a fully-qualified
class); omit
it entirely to change the global log level - `log_filter` is left out of the
request body in that case rather than sent as `null` or `[]`.

### Applying a prepared body from a URL

Working out which Teku packages or classes to turn up is not something an
operator can reasonably be expected to know. So the same positional also takes
an **https URL** serving the request body, which is how a Teku maintainer can
hand over exactly the right set of loggers: put the body in a gist, share the
link, and the operator runs one command.

The body is the same JSON the endpoint takes, and nothing else:

```json
{
  "level": "DEBUG",
  "log_filter": [
    "tech.pegasys.teku.networking.eth2",
    "tech.pegasys.teku.sync"
  ]
}
```

`log_filter` may be omitted for a global change. Any other key is an error
rather than something quietly ignored, so a body with `log_filters` in it
fails instead of applying a change missing the filters it was written to
carry. Requires `curl` on the host, like `tekops update` does.

Before anything is sent, tekops prints what the body would apply and asks:

    $ tekops log-level https://gist.github.com/someone/abc123
    fetched from https://gist.github.com/someone/abc123
      level:  DEBUG
      filter: tech.pegasys.teku.networking.eth2
              tech.pegasys.teku.sync
    apply? [y/N]

Answer anything but `y`/`yes` and nothing is sent. Pass `-y` to skip the
prompt when scripting. The preview and the prompt go to stderr, so `--json`
still writes nothing but JSON to stdout.

Notes on the URL:

- A gist **page** URL works; tekops rewrites it to its `/raw` form before
  fetching, dropping any `#file-...` fragment first. A
  `gist.githubusercontent.com` URL is used as-is.
- **Put one file in the gist.** A gist's `/raw` URL serves only its first
  file, so a second file is silently not what gets applied.
- Any https URL serving the body works - a gist is just the convenient one.
  Plain `http` is refused.
- `--filter` cannot be combined with a URL: the fetched body carries its own
  `log_filter`, and honouring one while discarding the other silently is worse
  than saying so.

## duties, validators

`duties` and `validators` read the validator client's Prometheus `/metrics`
page instead of the Beacon API. They are a local equivalent of Grafana panel
queries like
`sum(validator_beacon_node_requests_total{method="...",outcome="success"})`.
`tekops` fetches the raw exposition text and filters/sums locally, since a
single node's `/metrics` page has no query engine behind it (and no `instance`
label to filter on - that's added by Prometheus at scrape time).

- **`duties`** prints published-duty counts: blocks, attestations, sync
  committee messages, aggregates.
- **`validators`** prints two tables: validator key counts grouped by status (a
  local equivalent of `sort_desc(sum by (status)
  (validator_local_validator_counts{instance=~"$system"}))`), and total
  locally-stated ETH balance (summed from `validator_local_validator_balances`,
  reported in Gwei and converted to ETH).

If the endpoint responds but doesn't export the metric being asked for, they
fail with an error rather than reporting a confident zero - pointing at the
beacon node's metrics port instead of the validator client's would otherwise
render as "this validator published nothing".

## version

Prints a three-column table (Process, Version, Endpoint), one row for the
beacon node and one for the validator client, each version read from the
`version` label on that process's own `beacon_teku_version_total` or
`validator_teku_version_total`.

`version` reads both processes' `/metrics` pages, since only one of them
exports the version metric it's after at a time. If the two resolve to the
same URL, tekops scrapes it once rather than twice - that's one process
exporting both families, the shape an all-in-one deployment takes.

A process that didn't answer gets the failure reason in place of a version,
and the command still exits `0` as long as one of the two answered - both have
to be unreachable for `version` to fail. `--json` prints `{"beacon_node":
{...}, "validator_client": {...}}`, one object per process rather than a
single list.

## autocomplete

    tekops autocomplete           # detect the shell from $SHELL, show the plan, confirm
    tekops autocomplete zsh       # install for a named shell (bash, zsh, or fish)
    tekops autocomplete zsh -y    # skip the confirmation (--yes also works)
    tekops autocomplete zsh --print   # write the script to stdout, install nothing

Nothing is written until you have seen exactly what will be written and said
yes. Re-running is safe: the completion script is rewritten, and the rc stanza
is added once and then recognized and left alone.

What lands where, per shell:

| Shell | Completion script | rc file |
|-------|-------------------|---------|
| bash  | `~/.local/share/bash-completion/completions/tekops` | one guarded `source` line |
| zsh   | `~/.zfunc/_tekops` | `fpath` + `compinit` stanza |
| fish  | `~/.config/fish/completions/tekops.fish` | none needed |

`$XDG_DATA_HOME` and `$XDG_CONFIG_HOME` are honoured where they apply. On
macOS the bash stanza goes to `~/.bash_profile` rather than `~/.bashrc`,
because Terminal starts bash as a login shell and a login bash never reads
`.bashrc`.

bash gets a `source` line even though its directory is `bash-completion`'s own
auto-loading one, because that package is not installed by default on macOS,
whose system bash is 3.2. The generated script is self-contained, so sourcing
it directly works either way.

Start a new shell to pick the completions up.

To remove them, delete the completion script and the three marked lines from
your rc file. There is no uninstall command.

The script is generated from the CLI definition at the moment you run the
command, so it can never drift from the commands tekops actually has. It is
still a snapshot on disk, so `tekops update` re-renders any completion script
you already have installed, using the newly installed binary.

## update

    tekops update              # check, show current -> latest, confirm, install
    tekops update check        # check only, never installs
    tekops update latest       # install the latest release, no prompt
    tekops update 0.3.0        # install that exact release, no prompt
    tekops update -y           # take the latest without confirming (--yes also works)

An explicit version installs exactly that, older or newer, so
`tekops update <previous-version>` is also the rollback.

`tekops update check --json` prints
`{"current":"0.3.1","latest":"0.4.0","update_available":true}` and exits 0
whether or not an update exists - 0 means the check succeeded.

The download is verified against the release's `SHA256SUMS` and the new binary
is run once with `--version` before it replaces anything, so a failed update
leaves the working binary in place. Note what the checksum proves: it is
fetched from the same release as the tarball, so it catches corruption and a
wrong-platform asset, not a compromised repository. The channel guarantee is
TLS.

If tekops lives in a root-owned directory such as `/usr/local/bin`, run the
update under `sudo`. It checks for write access before downloading anything,
so the wrong invocation fails immediately.

After a successful install, any shell completion script you already have is
re-rendered by running the new binary, so a release that adds a command does
not leave you completing the old set. Nothing is installed that was not there
before, and no rc file is touched. If that step fails the update still
succeeded - it prints a warning naming `tekops autocomplete` as the fix.

If you installed tekops with Homebrew, update it with `brew upgrade tekops`.
`tekops update` refuses to install over a Homebrew-managed binary, before it
downloads anything, because Homebrew would still think the old version was
installed. `tekops update check` works either way.

## Docker deployments

### Finding the container

`tekops logs` reads a container's logs when one is named or detected. With
nothing configured it runs `docker ps` and looks for an Eth Docker
(`*-consensus-1`) or Rocket Pool (`*_eth2`) consensus container, using it only
if exactly one matches. Anything you state yourself wins over that: a path, a
`--container` name, `$TEKOPS_CONTAINER`, or `$TEKOPS_LOGS_FILE`.

If `docker ps` finds more than one consensus container, tekops cannot guess
which one you mean; it prints a note naming the candidates and falls through
to the rest of the precedence chain (`$TEKOPS_LOGS_FILE`, then the hardcoded
default path) rather than failing the session outright.

On a host that runs both a bare-metal node and Docker, `--stack bare-metal`
(or `TEKOPS_STACK=bare-metal`) turns container detection off entirely and
restores the plain file-path behaviour, since narrowing to a stack with no
container suffix can never match anything `docker ps` returns. That switch is
total: it turns off validator-container detection too, and `doctor` skips the
`docker ps` spawn altogether.

**A validator container is detected as well** - `*-validator-1` on Eth Docker,
`*_validator` on Rocket Pool - and the two are resolved independently, so a
validator running under Docker against a beacon node that isn't is seen as
what it is. `doctor` reports both; `logs` and `dump-logs` read both, merged
(see [Separated deployments](#separated-deployments-two-logs-at-once)).
Naming a stack yourself still outranks both detections and applies to both
processes.

One `docker ps` answers both questions, and it is skipped only when both slots
are already answered by a flag, a variable or the config file. A configured
beacon node alone does not suppress it: the same spawn is what finds the
validator container beside it.

### Stack profiles

`--stack` sets the port defaults for a known deployment, since both Docker
stacks differ from a bare-metal node and from each other:

| | Beacon API | Metrics (beacon node) | Metrics (validator client) |
| --- | --- | --- | --- |
| bare-metal | 5051 | 8008 | 8010 |
| eth-docker | 5052 | 8008 | 8009 |
| rocketpool | 5052 | 9100 | 9101 |

    tekops logs --stack rocketpool     # narrow autodetection
    tekops health --stack eth-docker   # take that stack's port defaults

Neither stack publishes those ports to the host by default, so exposing them is
a change you make in the stack itself: Eth Docker needs `cl-shared.yml` added to
`COMPOSE_FILE`, and Rocket Pool needs its "Expose API Port" setting changed from
the default of closed.

When a command can't reach an endpoint and no stack was named, the error
suggests one based on what `docker ps` shows.

### Unrecognized stacks

A stack tekops does not recognize is fully supported; it just gets no defaults.
Name the pieces directly and skip `--stack` entirely:

    export TEKOPS_CONTAINER=mynode-teku
    export TEKOPS_API_URL=http://localhost:5099
    export TEKOPS_VC_METRIC_URL=http://localhost:9109/metrics

Every value a stack profile would supply is independently overridable, and a
profile is a layer in the precedence chain rather than a mode that locks the
rest: `tekops health --stack rocketpool --api-url http://localhost:5099` uses
the explicit API URL instead of Rocket Pool's 5052 default, and `tekops duties
--stack rocketpool` takes the Rocket Pool metrics default with nothing else
typed.

### Log colourizing under Docker

Under Docker, Teku logs in its console layout rather than the JSON a bare-metal
node is usually configured to write, and `tekops logs` colourizes both. It
also colourizes the pipe-delimited layout Teku writes to its log file
(`2026-12-09 01:10:51.119+0000 | TimeTickTask | INFO  | teku-event-log | ...`).

## Configuration file

Every setting with a `TEKOPS_*` environment variable can also be written to a
config file, so it survives a new shell and can be copied to a second node.

    ~/.config/tekops/config.toml

or `$XDG_CONFIG_HOME/tekops/config.toml` when that variable is set. An absent
file is not an error, and neither is an absent `$HOME`.

`config.example.toml` ships in the release tarball and documents all thirteen
keys. Its keys are commented out, so copying it verbatim changes nothing -
uncomment only the lines you want. Be deliberate about `stack` in particular:
uncommenting it changes every default port at once.

| Key             | Variable                | What it sets                            |
|-----------------|--------------------------|------------------------------------------|
| `stack`         | `$TEKOPS_STACK`         | Deployment profile and its ports        |
| `api_url`       | `$TEKOPS_API_URL`       | Beacon API base URL                     |
| `bn_metric_url` | `$TEKOPS_BN_METRIC_URL` | Beacon node Prometheus scrape URL       |
| `vc_metric_url` | `$TEKOPS_VC_METRIC_URL` | Validator client Prometheus scrape URL  |
| `metric_url`    | `$TEKOPS_METRIC_URL`    | Deprecated alias for `bn_metric_url`    |
| `container`     | `$TEKOPS_CONTAINER`     | Beacon node's container to read logs from |
| `logs_file`     | `$TEKOPS_LOGS_FILE`     | Beacon node's log file to tail          |
| `vc_container`  | `$TEKOPS_VC_CONTAINER`  | Validator client's container            |
| `vc_logs_file`  | `$TEKOPS_VC_LOGS_FILE`  | Validator client's log file             |
| `el_container`  | `$TEKOPS_EL_CONTAINER`  | Execution client's container            |
| `el_logs_file`  | `$TEKOPS_EL_LOGS_FILE`  | Execution client's log file             |
| `data_dir`      | `$TEKOPS_DATA_DIR`      | Filesystem `doctor` checks for space    |
| `tz`            | `$TEKOPS_TZ`           | Zone `logs` shows timestamps in         |

`container` and `logs_file` keep their spelling and now mean the beacon
node's - on an all-in-one node that is the same container and the same file,
so nothing about an existing file changes meaning. Unlike `metric_url`, they
need no deprecated alias.

### The metrics endpoints

Two of the eight keys above point at two different processes, and getting
that pairing wrong is easy enough that it's worth its own section.

`duties` and `validators` read the validator client's own scrape
(`vc_metric_url`); `version` and `doctor` read both processes and report
them separately.

**`metric_url` changed meaning.** It used to resolve to the validator
client's endpoint. It now resolves to the beacon node's, matching `api_url`,
which is likewise unprefixed and likewise the beacon node's. If you set
`metric_url` for your validator client under the old meaning, move that
value to `vc_metric_url` - leaving it in `metric_url` doesn't fail, it just
quietly points `version` and `doctor` at the wrong process from now on.
`tekops doctor` detects this exact situation: its "metrics layout" check
warns when the beacon node URL turns out to export only validator metrics.

On an all-in-one deployment, where one process exports both families, set
`bn_metric_url` and `vc_metric_url` to the same URL; tekops scrapes it once
rather than twice.

The default ports per stack:

| Stack | BN metrics | VC metrics |
| --- | --- | --- |
| bare-metal | `http://localhost:8008/metrics` | `http://localhost:8010/metrics` |
| eth-docker | `http://localhost:8008/metrics` | `http://localhost:8009/metrics` |
| rocketpool | `http://localhost:9100/metrics` | `http://localhost:9101/metrics` |

### Precedence

    flag  >  environment variable  >  config file  >  detection  >  default

A flag always wins, then the variable, then the file. Below the file sit
`docker ps` detection and the built-in defaults, so anything you write down
beats anything tekops guesses.

`tekops logs` and `tekops dump-logs` apply that rule across two keys at once,
giving a seven-step chain: `--container` or a positional path, then
`$TEKOPS_CONTAINER`, then `$TEKOPS_LOGS_FILE`, then `container` from the file,
then `logs_file` from the file, then a detected container, then the built-in
Teku log path. Naming a container beats naming a file within each tier, for the
same reason in both: it is the more specific statement.

The execution client's source has a shorter chain: `--el-container` or
`--el-logs-file`, then `$TEKOPS_EL_CONTAINER`, then `$TEKOPS_EL_LOGS_FILE`, then
`el_container`, then `el_logs_file`. No detection and no default sits below
it; see [Execution-client logs](#execution-client-logs).

### A typo is fatal, on purpose

An unknown key, or a bad value, fails the next command you run and names the
file. This is deliberately stricter than `$TEKOPS_STACK`, which is ignored when
it cannot be parsed: a variable is set once in a shell rc and must not break a
whole session, but a config file is a deliberate artifact you can edit, and a
silently dropped setting there surfaces much later as a confusing connection
error against a port you thought you had changed.

Because the file is read before any command runs, a broken one fails even
`tekops about`. That is intended - the file being broken is a fact about the
installation, not about one command.

### Nothing else goes in the file

Per-command defaults like `-n/--lines` and `--json` are not configurable, and
neither is a GitHub token. `dump-logs --gist` reads `$GITHUB_TOKEN` or
`$GH_TOKEN` as before; those are shared conventions with the `gh` CLI, and
tekops does not store credentials.

## Common behaviour

### Endpoints

The commands that read the Beacon API (`peers`, `health`, `head`, `doctor`,
`log-level`) accept `--api-url` (or `$TEKOPS_API_URL`) to point at a
non-default endpoint (default: `http://localhost:5051`).

The commands that read a Prometheus `/metrics` page accept `--vc-metric-url`
(or `$TEKOPS_VC_METRIC_URL`, default `http://localhost:8010/metrics`) for the
validator client. `version` and `doctor` also read the beacon node's page and
accept `--bn-metric-url` (or `$TEKOPS_BN_METRIC_URL`, default
`http://localhost:8008/metrics`).

Those defaults are bare-metal's; the other stacks move them - see
[Stack profiles](#stack-profiles) and
[The metrics endpoints](#the-metrics-endpoints).

### --json

`peers`, `health`, `head`, `log-level`, `duties`, `validators`, and `version`
all accept `--json` to print a JSON-serialized version of the parsed response
instead of the table. This is
not a raw passthrough of the wire response - e.g. `peers --json` includes a
`protocol` field that's derived locally, not sent by the API.

### Versions

`tekops --version` reports the `tekops` build itself, which is a different
question from `tekops version` (the running Teku's version). `tekops about`
prints the same build version alongside the project link, and takes no flags.

### Timeouts and TLS

Every network command gives up after 10 seconds rather than waiting forever
on a node that accepts the connection but never answers.

`tekops` is built without a TLS backend, so `--api-url`, `--bn-metric-url`
and `--vc-metric-url` must be `http://` URLs. It is meant to run on the node
against its own local endpoints, and dropping TLS removes `rustls` and `ring`
(and all C compilation) from the build, cutting the binary roughly in half.
An `https://` URL fails immediately with `cannot make HTTPS request because
no TLS backend is configured` rather than doing anything surprising.
