# OPNsense: configurable divert receive buffer for Suricata

Two small patches that came out of testing the Suricata 8.0.9 test package with
pf `divert-to` on OPNsense 26.7.11 (forum topic 53571, "[CALL FOR TESTING]
Suricata 8.0.9 and divert-to").

Prepared with the help of an AI assistant. Every figure below was measured on a
production home firewall on 2026-12-15.

## The problem

Suricata 8.0.9 adds `ipfw.buffer-size` (upstream commit 74313f6), which sets
`SO_RCVBUF` on each divert socket. The local OPNsense patch to
`src/source-ipfw.c` sets a fixed 512 KiB buffer *after* that call, so the
setting is read (`suricata --dump-config` shows it) but has no effect, and
nothing in the log says so.

512 KiB already fills on a single fast TCP flow: the kernel then drops the
packets that do not fit (`soroverflow_locked()` from `divert_packet()`).

## Measurements

OPNsense 26.7.11p1, FreeBSD 15.1-RELEASE-p8, 4 cores, `runmode: workers`,
four listeners on one divert port, 243,121 rules, `kern.ipc.maxsockbuf` 16 MiB.
One 10 s single-stream HTTPS download per row. Buffer, queue and overflows were
read with DTrace.

| Package              | buffer-size | Effective buffer | Queue peak | Overflows / 10 s | Download  |
|----------------------|-------------|-----------------:|-----------:|-----------------:|----------:|
| 8.0.8_1              | n/a         |          524,288 |    524,268 |            1,250 |  8.6 MB/s |
| 8.0.9 test           | unset       |          524,288 |    524,248 |              776 | 12.4 MB/s |
| 8.0.9 test           | 4mb         |          524,288 |    524,268 |            2,720 | 12.3 MB/s |
| 8.0.9 + ports patch  | 4mb         |        4,194,304 |  1,916,160 |                0 | 17.1 MB/s |
| 8.0.9 + ports patch  | 4mb (2nd)   |        4,194,304 |  1,871,600 |                0 | 18.5 MB/s |

Download rates are single runs over a VPN uplink and vary; the effective buffer
and the overflow count are the reliable signals. In every row the IPS still
blocked the test request (ET sid 2020235) and logged no new warnings.

## The patches

### `ports/` - honour a larger `ipfw.buffer-size`

`ports/patch-src_source-ipfw.c` replaces
`opnsense/suricata/files/patch-src_source-ipfw.c` in opnsense/ports (based on
commit b6732bd, "opnsense/suricata: update to 8.0.9").
`ports/suricata-rcvbuf-floor.diff` is the same change as a diff.

512 KiB becomes a floor instead of a fixed value: without the setting nothing
changes, a larger configured size is left alone, and a size the kernel refuses
still ends at 512 KiB rather than the 64 KiB kernel default.

Status: built in a FreeBSD 15.1-p8 VM from the ports tree with the options of
the shipped package (IPFW, NETMAP, NSS, PYTHON, VECTORSCAN) and validated on
the firewall (table above). Suricata unit tests were not run.

### `core/` - a field in the UI

`core/ids-divert-buffer-size.diff` is against opnsense/core as shipped in
26.7.11p1. It adds an optional "Receive buffer" field (kilobytes,
512 to 65536) next to "Listeners" in Intrusion Detection > Settings, shown in
divert mode, and writes `ipfw: buffer-size:` to `suricata.yaml` when it is set.

![Receive buffer field in the IDS settings](core/receive-buffer-field.png)

Status: applied on the same firewall. The field shows in advanced mode, the
model accepts only whole numbers from 512 to 65536 (511, 65537, 0, -1, `4mb`,
`4.5`, `1e4` and a value with an embedded newline are all refused with a
message that states the range), the template writes `buffer-size: 4096kb`, and
with the ports patch the effective buffer is 4,194,304 bytes with no overflows
under the same download. It depends on the ports patch: without it the field
does nothing.

Safety notes: the value reaches `suricata.yaml` only as digits, so it cannot
inject configuration. A larger buffer does not let traffic bypass inspection:
divert still fails closed and a full buffer still drops. The cost is kernel
memory, bounded per listener by the smaller of 8 times the buffer and
`kern.ipc.maxsockbuf`, and more queueing delay under overload.

Known limit, seen in use: the field accepts values the kernel refuses. The
kernel refuses a buffer above 8/9 of `kern.ipc.maxsockbuf` (upstream advises
at least twice the buffer size for that tunable). With the stock 16 MiB here,
anything above about 14563 KB fails. 65536 was saved from the UI and applied;
Suricata logged, once per listener,

    IPFW divert port 8000 (item 0): failed to set receive buffer to 67108864: No buffer space available

and, as the ports patch intends, every listener stayed at 524,288 bytes. The
traffic was unaffected, but the UI gave no hint. A later change should check
the value against `kern.ipc.maxsockbuf` on save, or at least lower the
maximum to what the running kernel allows.

## Current state of the test firewall

After the maintainer's reply in the forum topic (the changes are too big for a
stable release, and the fixed 512 KiB after the configured size is
intentional), the firewall went back to the plain 8.0.9 test package
(`opnsense-revert -z suricata`) and the stock IDS GUI files on 15 December
2026, and stays on it while it is monitored. Both changes here are kept for
reference only.

## How to apply

Both changes are local modifications: an OPNsense update of `suricata` or of
the core package replaces them. Each Suricata restart drops diverted traffic
until the rules are loaded.

### 1. Suricata package (ports patch)

Build on a FreeBSD host of the same release as the firewall (here a
15.1-RELEASE-p8 VM), not on the firewall itself:

```
git init /usr/ports && cd /usr/ports
git remote add origin https://github.com/opnsense/ports
git fetch --depth 1 origin b6732bd360593e1ba4393e8595fa74ceabddf9bc
git checkout FETCH_HEAD

# same options as the shipped package
printf 'DEFAULT_VERSIONS+=python=3.13\nopnsense_suricata_SET=NSS VECTORSCAN IPFW NETMAP PYTHON\n' >> /etc/make.conf

cd /usr/ports/opnsense/suricata
cp /path/to/ports/patch-src_source-ipfw.c files/patch-src_source-ipfw.c
make missing        # install what it lists with pkg, so only small ports build
make package        # result: work/pkg/suricata-8.0.9.pkg
```

On the firewall, keep the current package first, then install the new one:

```
pkg create -o /root suricata          # rollback copy
service suricata stop
pkg add -f /root/suricata-8.0.9.pkg   # the package built above
pkg lock -y suricata                  # optional: keep updates from replacing it
service suricata start
```

Back to the official package: `pkg unlock -y suricata`, then
`opnsense-revert suricata` (or `opnsense-revert -z suricata` for the test
build) and restart the service.

### 2. UI field (core diff)

On the firewall:

```
cd /usr/local
patch -p2 --dry-run < /path/to/core/ids-divert-buffer-size.diff
patch -p2 < /path/to/core/ids-divert-buffer-size.diff
```

Then open Services > Intrusion Detection > Administration, set "Receive
buffer" (for example 4096) and press Apply; this rewrites `suricata.yaml` and
restarts Suricata. Check with:

```
grep -A1 '^ipfw:' /usr/local/etc/suricata/suricata.yaml
```

Back to the shipped files: `patch -p2 -R` with the same diff, or
`opnsense-revert opnsense`.

The UI field has no effect without the patched Suricata package.

## Other results of the same test

- 81f3358 (reinject with the packet's own sockaddr): no regression. The bug it
  fixes only exists in `autofp`; this box runs `workers`.
- d00d87d (per-packet reinject errors are not fatal): no regression. Exit stats
  show the new counter at `send errors 0`; no error path was triggered.
- Start-up takes about 3.5 minutes with this rule set, and divert fails closed
  for that long on every restart.

Not tested: `autofp`, provoked reinject errors, IPv6 divert, netmap mode,
buffer sizes other than 4 MiB, runs longer than about an hour.

## License

The patches modify files of OPNsense (BSD 2-Clause) and Suricata (GPL-2.0) and
are offered under the license of the file each one changes.
