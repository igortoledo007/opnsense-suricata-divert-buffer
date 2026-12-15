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

OPNsense 26.7.11_1, FreeBSD 15.1-RELEASE-p8, 4 cores, `runmode: workers`,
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
26.7.11_1. It adds an optional "Receive buffer" field (kilobytes,
512 to 65536) next to "Listeners" in Intrusion Detection > Settings, shown in
divert mode, and writes `ipfw: buffer-size:` to `suricata.yaml` when it is set.

![Receive buffer field in the IDS settings](core/receive-buffer-field.png)

(The screenshot predates the last change: the field no longer carries the
advanced marker next to its label.)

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

Note for the help text or a later change: the kernel refuses a buffer above
8/9 of `kern.ipc.maxsockbuf`, and upstream advises at least twice the buffer
size for that tunable.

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
