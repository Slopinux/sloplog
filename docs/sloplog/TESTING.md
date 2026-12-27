# sloplog tests

Shared rules, deadlines and quality gates: [TESTING.md](https://github.com/Slopinux/slopinux/blob/main/docs/TESTING.md).

- `make sloplog-test` (part of `make check`) — `tests/sloplog/test_sloplog.py` runs the program with a
  socket of the test in the place of `sloplogd`'s, and compares every byte that it asks and prints:
  the question for each option; answers as they were sent when the test was written, also with fewer and
  with more fields, which every later version must understand (D-266); messages with control
  characters, line breaks, non-ASCII bytes, no byte and 4096 bytes; the users that are shown; `-f` over
  seven questions, with a restart of `sloplogd`; and twelve answers that are broken, after which it must
  end with an error. Wrong arguments and no `sloplogd` too.
- `make run-tests` boots Slopinux in QEMU and runs `tests/sloplog/boot.sl`: root
  reads what the script itself printed, also with `-f`, and without `sloplogd` the status is 1. In
  Slopinux/slopinux `make run-test-sdk` runs it.

## Suites that stay in Slopinux/slopinux

They run it with programs of other components. Until the images there take the published `sloplog` package,
they build the copy of these files in that repository, which nobody edits any more. **So no test there sees a
change that is made here.** Before the release of a changed program, run `journal-chain-test` in a checkout of
Slopinux/slopinux with `sloplog/` and `tests/sloplog/` from here copied over its own.

| Suite | Needs |
|---|---|
| `journal-chain-test`, `journal-chain-test-ubsan` | `sloplogd` and `slopinit`'s `logfwd-test` (D-273) |
| the journal checks of `run-test-slopinit` and its variants | `slopinit` and its selftest |
| the login, Stage 6 and Stage 10 suites | the images |
| `sloplog-test-slopcc`, `journal-chain-test-slopcc`, `journal-chain-test-ubsan-slopcc` | `slopcc` |
