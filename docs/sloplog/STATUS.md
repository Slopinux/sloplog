# sloplog status

Only verified facts, current state only: replace outdated text, do not add a log
(AGENTS.md §2). The daemon that writes the journal has [its own](https://github.com/Slopinux/sloplogd/blob/main/docs/sloplogd/STATUS.md). Older
evidence: [STATUS-ARCHIVE.md](https://github.com/Slopinux/slopinux/blob/main/docs/STATUS-ARCHIVE.md).

## In progress

| Agent / model | Since | Task |
|---|---|---|

## State

### sloplog

- **State:** SYSTEM-TESTED
- **Implemented:** reads the journal from `sloplogd`: `-u`, `-i`, `-n`, and `-f`, which asks only for what is newer; shows the counters of what was lost; escapes everything in a message that could control a terminal or pass for another record
- **Missing:** output for programs, a time range, structured priorities, independent review
- **Builds:** ok 2026-12-26 (ELF audit); package `sloplog` with `bin/sloplog`
- **Tests:** host `sloplog-test` 55 checks PASS 2026-12-26, 5 of them with the kept answers of `sloplogd` (D-266), and the boot test `tests/sloplog/boot.sl` (`make run-tests`) PASS 2026-12-27; in Slopinux/slopinux, with the same sources: `journal-chain-test` with `sloplogd` and `slopinit`'s forwarder, and in QEMU `run-test-slopinit` and `run-test-stage6-system`
- **Known problems:** a failed connection names `/run/slop/logq.sock` also when `SLOPLOG_SOCKET_DIR` names another directory, which only tests do

## Known issues

None recorded besides *Known problems* above.

## Next tasks

1. The first release from this repository, 0.1.1: an owner sets the tag, signs the package and publishes it.
   0.1.0 was made in Slopinux/slopinux.
2. In Slopinux/slopinux, use the published package and remove the copy of these files
   ([the steps](https://github.com/Slopinux/slopinux/blob/main/docs/DECENTRALIZATION.md#moving-a-component), D-273).
