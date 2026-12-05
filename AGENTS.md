# AGENTS.md

Guidance for AI coding agents working in this repository. See
<https://agents.md/> for the format. Human contributors should read
[README.md](README.md) first, then [TUTORIAL.md](TUTORIAL.md).

## What this project is

A **tutorial** C++ example that implements **as much of** the BACnet **B-ACC
(Access Control Controller)** profile as the standard CAS BACnet Stack's
customer-facing API supports. It is one of a series - one git repo per BACnet
profile - seeded from B-LSC (Life Safety Controller) with the life-safety
objects/callbacks removed entirely and the access family added in their
place. Adds the access family (Access Door, Credential Data Input, Access
Point, Access Zone, Access Credential, Access Rights), an Event Log, a
Schedule and a stack-held Calendar, a File object, and Backup/Restore (the
Event Log and Backup/Restore are beyond the B-ACC profile). What B-ACC requires but
the stack's customer surface cannot yet do is documented in
[TODO.md](TODO.md) - keep that file honest and current; every entry there is
verified against the pinned stack source and/or the live wire, with a filed
`chipkin/cas-bacnet-stack` issue.

## Layout

This repository is self-contained:

- `main.cpp` - the example device.
- `common/` - the shared helper (vendored).
- `README.md` - what this example is. Keep it short and about THIS example only.
- `TUTORIAL.md` - how to extend and review the example. Long-form material that
  would bloat the README belongs here.
- `docs/PICS.md` - the Protocol Implementation Conformance Statement. Its
  objects-and-properties section is GENERATED from `docs/objects.json`; do not
  hand-edit between the `OBJECTS-PROPERTIES` markers.
- `docs/objects.json` - the input to that generator. Update it in the same change
  as any `main.cpp` change that adds an object or a `GetProperty*` branch.
- `TODO.md` - every known stack-API gap this example ran into, verified against
  the pinned commit and/or the wire, with filed stack issues. Keep it honest and
  current.
- `submodules/cas-bacnet-stack/` - the **CAS BACnet Stack** as a git submodule
  (private; compiled from source). After cloning, run
  `git submodule update --init --recursive`.

The `PROFILE-TABLE` block in README.md is also generated, from the example-series
repository's `docs/profile-table.md`. Edit it there, not here.

## Build

Plain CMake, identical on every platform, in the adapter's default SOURCE mode
(the stack's sources are compiled into the executable - no prebuilt library, no
DLL, no per-platform pre-step):

```bash
git submodule update --init --recursive   # once, if not cloned with --recursive
cmake -B build -S .
cmake --build build --config Release
```

The first build compiles the whole stack (~600 files) and takes a few minutes;
rebuilds after that are incremental and fast. Use `-D CAS_STACK_DIR=...` only if
your stack lives outside the bundled submodule. Do not reintroduce a link-mode
flag or a series-root build script into the documented build: a customer
downloads this repository on its own and must be able to build it with the two
commands above.

## Run

```bash
./build/BACnetExampleBACC [--port 47808] [--deviceID 389009] [--deviceName "Chipkin Example B-ACC"] [--dcc-password <string>] [--xml]   # Linux/macOS
.\build\Release\BACnetExampleBACC.exe [--port 47808] [--deviceID 389009] [--deviceName "Chipkin Example B-ACC"] [--dcc-password <string>] [--xml]   # Windows
```

Interactive keys while running: `h` help, `q` quit, up/down nudge Analog Input 1
(also feeds its COV subscribers).

## Conventions

- Device is named "Chipkin Example B-ACC"; objects use the series' colour names; vendor id 389.
- Implement the B-ACC services the stack supports; expose **every required
  property** of each object for Protocol_Revision 30. Anything B-ACC requires
  that is NOT implemented must be listed in [TODO.md](TODO.md) and the README.
- **Every access-family object uses the SAME generic pattern as every other
  object in this series** - `BACnetStack_AddObject` + this file's own Get/Set
  callbacks holding the state - NOT the stack's internal
  `BACnetStackAccessDoor`/`AccessPoint`/etc. engines, whose configuration
  surface (`AddAccessDoorObject`, `AddAccessPointObject`,
  `AddAccessCredentialObject`, `AddAccessRightsObject`, `AddAccessZoneObject`)
  is internal to `BACnetDBDevice` and is not exported through
  `CASBACnetStackDLL.h`. Re-verify this with a fresh
  `grep -n "DllExport.*Access" source/CASBACnetStackDLL.h` before assuming it
  has changed.
- **This is a Blocked Example (stack #2150, #2044)** - see TODO.md. Do not
  claim DS-ACUC-B, DS-ACSC-B or AE-AC-B until those close.
- **AE-AC-B has no working alarm-generation path at the pinned commit.**
  `SetIntrinsicAccessEventAlgorithm`/`SetAccessEventContext` are test-tool-only
  (`CASBACnetStackDLL.h`'s own "Sprint 75...PR #169" comment), and the generic
  `SetIntrinsicChangeOfStateAlgorithmUnsigned` substitute rejects
  `objectType=accessPoint` - confirmed by calling it against a running binary.
  Do not re-attempt either without first re-checking whether the stack has
  changed; see TODO.md #1 and the filed issue.
- DS-COV-B: `BACnetStack_SetPropertySubscribable` on the property, plus
  `SetCOVSettings`/`SetMaxActiveCOVSubscriptions`; `BACnetStack_UpdateValue`
  also feeds COV subscribers.
- Cobalt (Access Door) is **commandable**: store the 16-slot `Priority_Array`
  + `Relinquish_Default` in the app; let the stack resolve `Present_Value`.
- DeviceCommunicationControl (DM-DCC-B): the stack runs the enable/disable
  state machine; the callback just checks the password (`CASExampleHelper::PasswordMatches`
  against `--dcc-password`; ReinitializeDevice shares it) and logs.
- ReinitializeDevice (DM-RD-B **and** DM-BR-B): never restart inside the
  callback - record a deadline for COLDSTART/WARMSTART
  (`CASExampleHelper::RequestRestart`); for the five backup/restore states
  (2..6), just accept (return true) and let the stack's own backup/restore
  engine (driven by the four `RegisterCallbackPrepare/CompleteBackup/Restore`
  callbacks) do the work.
- Match the surrounding code style: `const`-correct parameters, check every
  stack return value, keep `main.cpp` linear and well-commented.
- **Never edit `common/` in this repo alone** - it is a vendored copy shared
  by every example in the series, with its own version (`COMMON_VERSION`) and
  changelog (`common/CHANGELOG.md`).

## How to verify a change

The Wire Tests in `tests/` automate the discovery half of this (README "Wire
Tests"): `python3 tests/run_wire_tests.py --exe build/BACnetExampleBACC`. Run them
after any change. Beyond them, verification is behavioural:

1. Build, then run one instance on a clear UDP port.
2. With a BACnet client (e.g. the CAS BACnet Explorer, or `bacpypes3`/`BAC0`),
   send **Who-Is** and confirm **I-Am** from the device instance.
3. **ReadProperty** every required property of every object and confirm the
   values; confirm `Protocol_Revision` is 30 and `Object_List` lists all
   objects. Expect the five TODO.md #2 properties (stack #2150) to read as
   empty lists.
4. **Door command**: WriteProperty Cobalt's `Present_Value` to `unlock`(1) at a
   priority; confirm `Lock_Status`/`Door_Status` follow; relinquish and
   confirm it falls back to `Relinquish_Default`.
5. **DM-BR-B**: ReinitializeDevice(startBackup) SimpleACKs;
   `Backup_And_Restore_State` reads `performing-abackup`;
   ReinitializeDevice(endBackup) SimpleACKs, state returns to `idle`. Repeat
   for startRestore/AtomicWriteFile/endRestore.
6. **SCHED-I-B**: confirm Saffron's weekday 08:00 transition (or the
   December 25 exception, from Calendar 1 Cream's Date_List) actually writes
   Cobalt at the configured priority.
7. **DS-COV-B**: SubscribeCOV to Bronze's `Present_Value` or Flax's
   `Update_Time`; change it and confirm a COV notification arrives.
8. **Device management**: ReinitializeDevice COLDSTART SimpleACKs, then the
   process actually restarts and re-announces with an I-Am; DCC
   `disable-initiation`/`enable` SimpleACK; TimeSynchronization accepted.
9. If you changed the objects or their properties, regenerate `docs/PICS.md`
   (`python tools/gen-objects-properties.py BACnetProfileExample-B-ACC-CPP` from
   the series root) and confirm no row comes out flagged with ⚠ that is not
   already one of TODO.md's documented gaps.

## Where the code came from

Copy-source bookkeeping, kept here rather than in the customer-facing files:
`main.cpp` was seeded from B-LSC-CPP with the life-safety objects removed (B-LSC
found that a Life Safety Point/Zone added with `BACnetStack_AddObject` cannot
serve its properties, stack #2036, and B-ACC does not need them); the Access
Door pattern is B-ACDC-CPP's, the Credential Data Input pattern B-ACCR-CPP's,
the Schedule and stack-held Calendar pattern B-AAC-CPP's (as B-ALSC-CPP uses
it); `tests/discovery_test.py` was copied from B-SS-CPP (`da3e96f`) and
`tests/recipient_list_test.py` from B-AACC-CPP.

## Releasing

Bump `APP_VERSION` in `main.cpp` and add an entry to [CHANGELOG.md](CHANGELOG.md),
then tag `vX.Y.Z`. The GitHub Actions workflow builds and publishes the release.

## License

The example source code is dedicated to the public domain under
[CC0-1.0](LICENSE). The CAS BACnet Stack is a separate, commercially licensed
product and is not covered by that dedication.
