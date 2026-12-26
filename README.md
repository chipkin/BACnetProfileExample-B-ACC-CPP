# BACnet B-ACC (Access Control Controller) - C++ example

> **Blocked Example.** The CAS BACnet Stack cannot yet do what a B-ACC is for -
> authentication and authorization for physical access, configured through the
> device's Access Credential and Access Rights objects and reported as access
> events (ANSI/ASHRAE 135-2024 Annex L.6.2). Two parts of the stack are missing
> from its public API. Chipkin has not yet added these to the public API;
> contact Chipkin if you need B-ACC.
>
> - **Stack #2150** - the properties that carry the authorization data cannot be
>   served: an Access Credential's `Authentication_Factors` and
>   `Assigned_Access_Rights`, an Access Rights object's `Positive_Access_Rules`
>   and `Negative_Access_Rules`, and an Access Point's `Access_Doors` (each reads
>   as an empty list the example cannot fill). So another device cannot read or
>   configure who may pass where, and DS-ACUC-B and DS-ACSC-B cannot be claimed.
> - **Stack #2044** - nothing on the public API generates an ACCESS_EVENT
>   notification, so AE-AC-B cannot be claimed.
>
> Stack 6.1.2 improved access control inside the stack (a faulted Access Point
> denies access, and Access Points adjust an Access Zone's occupancy), but that
> is the stack's internal access engine, which the public API does not reach,
> so this example cannot use it.
>
> What it does today: a discoverable BACnet/IP device with the access object
> family (door, credential reader, access point, zone, credential, rights), a
> Schedule that unlocks its door, COV, DeviceCommunicationControl, time
> synchronization and ReinitializeDevice, plus backup/restore. It makes **no**
> grant/deny decision.

A tutorial example showing how to implement as much of the BACnet **B-ACC
(Access Control Controller)** device profile as the
[CAS BACnet Stack](https://store.chipkin.com/services/stacks/bacnet-stack)
supports today, in C++. It serves the access-control object family over
**BACnet/IP (UDP 47808)**: doors, credential readers, access points, zones,
credentials and rights, read and written by a management station, and a door
that follows a schedule.

**[Download a prebuilt binary](https://github.com/chipkin/BACnetProfileExample-B-ACC-CPP/releases)**
(Windows and Linux x64) - or build it yourself, see [Build](#build) below.

- **[TUTORIAL.md](TUTORIAL.md)** - how to extend this example and how to review
  it for conformance. Read it when you start turning this into your own device.
- **[docs/PICS.md](docs/PICS.md)** - the Protocol Implementation Conformance
  Statement: every object, every property, and who answers it.

> **Versions:** this document describes **example v1.2.0**, built and verified
> against **CAS BACnet Stack 6.4.0** (`6.x` @ `1cafa459b`), at
> **Protocol_Revision 30**, with the vendored `common/` helper at **v3.7.0**.
> Running the example prints all three - if what it prints disagrees with this
> line, trust the program and check `CHANGELOG.md`.

## What is the B-ACC (Access Control Controller) profile?

**B-ACC**, defined in Annex L.6.2 of ANSI/ASHRAE 135-2024, "performs
authentication and authorization for physical access. It supports the
modification of its Access Credential and Access Rights objects by another
device." It also lets another device modify its Access Point and Access Zone
objects, generates access events and directs them to recipients, and schedules
values. This example does not perform the access control itself (see the
Blocked Example note above).

More: [the B-ACC profile](https://bacnetstack.com/documentation/profiles/b-acc/) on
bacnetstack.com, and [all the profiles](https://bacnetstack.com/profiles/).

## The device this example creates

| Object | Name | Notes |
|---|---|---|
| Device 389009 | Chipkin Example B-ACC | `--deviceID` and `--deviceName` override |
| Analog Input 1 | Bronze | REAL, degrees Celsius; read-only; COV-subscribable (COV_Increment 1.0) |
| Binary Input 1 | Emerald | active/inactive; read-only |
| Multi-State Input 1 | Hot Pink | state 1..3; read-only |
| Access Door 1 | Cobalt | BACnetDoorValue; commandable (lock/unlock); SCHED-I-B target |
| Credential Data Input 1 | Flax | AuthenticationFactor; Update_Time COV-subscribable |
| Access Point 1 | Copper | Access_Event writable (stands in for a credential read); Authorization_Mode writable, stored, gates nothing |
| Access Zone 1 | Ebony | Occupancy_State |
| Access Credential 1 | Coral | Credential_Status |
| Access Rights 1 | Cyan | Enable; Global_Identifier writable |
| Event Log 1 | Beige | beyond the profile; logs nothing: no event notification is ever generated (TODO.md #1) |
| Schedule 1 | Saffron | writes Cobalt at priority 12 |
| Calendar 1 | Cream | held by the stack; Date_List: December 25 |
| File 1 | Ivory | stream access, backup/restore payload (beyond the profile) |
| Notification Class 1 | Crimson | would route Copper's access events; Recipient_List writable |
| Network Port 1 | Vermilion | BACnet/IP |

## The scenario: a management station configures the access objects, and a schedule unlocks the door

A management station reads and writes this controller's access objects, and
the controller's own schedule locks and unlocks its door:

1. **A client discovers it (DM-DDB-B)** and reads every object; the access
   objects answer with the values `main.cpp` holds.
2. **A management station commands the door (DS-WP-B).** WriteProperty
   Access Door 1 "Cobalt" `Present_Value` to `unlock` at a priority:
   `Lock_Status` follows. A relinquish (a write of NULL) returns it to
   `Relinquish_Default` (`lock`).
3. **The schedule unlocks the door (SCHED-I-B).** Schedule 1 "Saffron" unlocks
   Cobalt on weekday mornings, and keeps it locked on every date in Calendar 1
   "Cream".
4. **A management station watches a value (DS-COV-B).** SubscribeCOV to Analog
   Input 1 "Bronze" or to Credential Data Input 1 "Flax"'s `Update_Time`; each
   change sends a COV notification.
5. **A management station sets an identifier or a mode (DS-WP-B).** It writes
   `Global_Identifier` on Coral, Cyan and Ebony, and `Authorization_Mode` on
   Copper; each reads back what was written.

**When it fails**, the client gets an Error: a door value other than lock,
unlock, pulse-unlock or extended-pulse-unlock, or an `Authorization_Mode` other
than `authorize` or `denyAll`, answers `value-out-of-range`; a write to a
property this example does not make writable answers `write-access-denied`.

### What is simulated

None of the simulation is BACnet code:

- **The sensor values.** Analog Input 1 "Bronze" is moved by the up/down arrow
  keys; the other inputs are constants.
- **The credential read.** Credential Data Input 1 "Flax" always holds the same
  four-octet demo badge. A WriteProperty to Access Point 1 "Copper"'s
  `Access_Event` stands in for a door's credential read; it changes the
  property only.
- **The device clock.** `Local_Date` / `Local_Time` are the host's clock plus an
  offset that TimeSynchronization sets.

### Scheduling (SCHED-I-B)

Schedule 1 "Saffron" writes Access Door 1 "Cobalt"'s `Present_Value` at
priority 12: `unlock` every weekday at 08:00, `lock` (`Schedule_Default`) the
rest of the time, and one exception that refers to Calendar 1 "Cream": on every
date in Cream's `Date_List` (December 25) the door stays locked all day. Cream
is held by the stack (`BACnetStack_AddCalendarObject`), so the stack serves its
`Date_List` and works out its `Present_Value`; change the holidays by changing
the Calendar, not the Schedule. The stack's schedule engine evaluates against
the Device's `Local_Date` / `Local_Time`, which `main.cpp` serves from its device
clock, so a TimeSynchronization moves the schedule too (DM-TS-B, DM-UTC-B).

More: [SCHED-I-B](https://bacnetstack.com/documentation/bibbs/sched-i-b/) and
[the device clock](https://bacnetstack.com/documentation/platforms/time/) on
bacnetstack.com.

### Communication control, restart, backup and restore (DM-DCC-B, DM-RD-B, DM-BR-B)

DeviceCommunicationControl and ReinitializeDevice share one password check
(`CASExampleHelper::PasswordMatches()`), set with `--dcc-password`; empty by
default, which accepts any request. The stack runs the enable/disable state
machine. A ReinitializeDevice COLDSTART or WARMSTART is accepted, then carried out about a
second later by the main loop, so the SimpleACK reaches the client first.

Backup and restore (DM-BR-B) is beyond the B-ACC profile; this example has it
anyway. It is the stack's own engine: ReinitializeDevice `startBackup` /
`endBackup` / `startRestore` / `endRestore` / `abortRestore` are accepted, and
File 1 "Ivory" carries the payload through AtomicReadFile and AtomicWriteFile.

More: [DeviceCommunicationControl](https://bacnetstack.com/documentation/using-the-stack/device-communication-control/)
and [ReinitializeDevice](https://bacnetstack.com/documentation/using-the-stack/reinitialize-device/)
on bacnetstack.com.

## What this example supports

The example implements as much of the B-ACC profile as the CAS BACnet Stack's
public API supports today. `docs/PICS.md` lists every BIBB, every service,
every object and every property - the table below is the summary. The first
part is the B-ACC profile (the Annex L.6 table); the last two rows are beyond
it.

### BIBBs (BACnet Interoperability Building Blocks)

| BIBB | Description | Supported |
|------|-------------|:---------:|
| [DS-RP-B](https://bacnetstack.com/documentation/bibbs/ds-rp-b/), [DS-RPM-B](https://bacnetstack.com/documentation/bibbs/ds-rpm-b/) | ReadProperty / ReadPropertyMultiple | ✅ |
| [DS-WP-B](https://bacnetstack.com/documentation/bibbs/ds-wp-b/), [DS-WPM-B](https://bacnetstack.com/documentation/bibbs/ds-wpm-b/) | WriteProperty / WritePropertyMultiple | ✅ |
| [DS-COV-B](https://bacnetstack.com/documentation/bibbs/ds-cov-b/) | SubscribeCOV (Bronze's Present_Value, Flax's Update_Time) | ✅ |
| [DS-ACUC-B](https://bacnetstack.com/documentation/bibbs/ds-acuc-b/) | Access Control User Configuration - B (K.1.34: read/write the standard properties of Access Rights, Access User, Access Credential) | ❌ blocked on stack #2150 |
| [DS-ACSC-B](https://bacnetstack.com/documentation/bibbs/ds-acsc-b/) | Access Control Site Configuration - B (K.1.36: read/write the standard properties of Access Point, Access Zone, Access Door, Credential Data Input) | ❌ blocked on stack #2150 (Access Point) |
| [AE-AC-B](https://bacnetstack.com/documentation/bibbs/ae-ac-b/) | Alarm and Event Management - Access Control - B (K.2.32: generate ACCESS_EVENT notifications) | ❌ blocked on stack #2044 |
| [AE-ACK-B](https://bacnetstack.com/documentation/bibbs/ae-ack-b/), [AE-INFO-B](https://bacnetstack.com/documentation/bibbs/ae-info-b/) | Accept AcknowledgeAlarm, answer GetEventInformation | ✅ |
| [SCHED-I-B](https://bacnetstack.com/documentation/bibbs/sched-i-b/) | Scheduling - Internal - B (Saffron unlocks Cobalt on a schedule) | ✅ |
| [DM-DDB-A](https://bacnetstack.com/documentation/bibbs/dm-ddb-a/), [DM-DDB-B](https://bacnetstack.com/documentation/bibbs/dm-ddb-b/), [DM-DOB-B](https://bacnetstack.com/documentation/bibbs/dm-dob-b/) | Who-Is/I-Am (answer + initiate), Who-Has/I-Have | ✅ |
| [DM-DCC-B](https://bacnetstack.com/documentation/bibbs/dm-dcc-b/) | DeviceCommunicationControl | ✅ |
| [DM-TS-B](https://bacnetstack.com/documentation/bibbs/dm-ts-b/), [DM-UTC-B](https://bacnetstack.com/documentation/bibbs/dm-utc-b/) | TimeSynchronization / UTCTimeSynchronization (the profile needs one of the two) | ✅ |
| [DM-RD-B](https://bacnetstack.com/documentation/bibbs/dm-rd-b/) | ReinitializeDevice (also drives the backup/restore state machine) | ✅ |
| [DM-BR-B](https://bacnetstack.com/documentation/bibbs/dm-br-b/) | Backup and Restore (Ivory carries the payload) - **beyond the B-ACC profile** (a B-AACC BIBB) | ✅ extra |
| [AE-EL-I-B](https://bacnetstack.com/documentation/bibbs/ae-el-i-b/) | Event Log - Internal - B (K.2.21: collect event notifications in an internal buffer) - **beyond the B-ACC profile** (a B-AACC BIBB) | not claimed: Beige logs nothing, because no notification is generated |

**AE-AC-B is not claimed.** Nothing on the public API can generate an
`accessEvent`-typed notification, and the stack refuses the generic
change-of-state algorithm on an Access Point, so no notification of any kind is
produced. Access Point 1 ("Copper")'s `Access_Event` property is real and
writable. See `TODO.md` #1.

**DS-ACUC-B and DS-ACSC-B are not claimed.** K.1.34 and K.1.36 define them as
answering reads and writes of the standard properties of the access objects,
which stack #2150 prevents. See `TODO.md` #2.

### Services and objects

`docs/PICS.md` section 4 lists every service this device executes and
initiates; section 6 lists every object type and instance this device creates.

## Requires the CAS BACnet Stack (licensed product)

This example **builds against the CAS BACnet Stack, which is a commercial Chipkin
product** - it is not free or open source, and there is no public/trial build.
The stack is referenced here as the **private** git submodule
`submodules/cas-bacnet-stack`; you can only fetch and build it once you have a
CAS BACnet Stack license and access to that repository.

**To get the CAS BACnet Stack (and access to build this example), contact
Chipkin:** <https://store.chipkin.com/services/stacks/bacnet-stack> or
sales@chipkin.com.

You do not need a stack licence to *read* this example, or to run a
[prebuilt release binary](https://github.com/chipkin/BACnetProfileExample-B-ACC-CPP/releases).
The licence is what lets you *build* it - that is the part the stack submodule
gates.

## What's in this repository

This is a **self-contained** project. It ships:

- `main.cpp` - the example device.
- `common/` - the shared helper (UDP, callbacks, CLI, keyboard) vendored in.
- `CMakeLists.txt` - the build, the same on Windows, Linux, and macOS.
- `docs/PICS.md` - the conformance statement.
- `docs/objects.json` - source for `docs/PICS.md`'s generated object tables.
- `TODO.md` - what B-ACC requires that this example does not yet do, and why.
- `tests/` - the [Wire Tests](#wire-tests), and `wiretest/`, the shared Python
  harness they are written against (vendored, like `common/`).
- `submodules/cas-bacnet-stack/` - the **CAS BACnet Stack as a git submodule**
  (private; requires a license - see above). Its sources are compiled into the
  executable, so there is no library or DLL to build, ship, or install.

## Prerequisites

- A C++17 compiler (MSVC, GCC, or Clang).
- CMake >= 3.15.
- Git (to fetch the stack submodule).

### Windows

- **C++ compiler** - install
  [Visual Studio Community](https://visualstudio.microsoft.com/downloads/)
  (free) and select the **"Desktop development with C++"** workload.
- **CMake** - from <https://cmake.org/download/>, or `winget install Kitware.CMake`.

### Linux / macOS

- Debian/Ubuntu: `sudo apt install build-essential cmake git`
- macOS: `xcode-select --install` and `brew install cmake`

## Build

CMake only, and the same two commands on every platform:

```bash
git clone --recursive https://github.com/chipkin/BACnetProfileExample-B-ACC-CPP.git
cd BACnetProfileExample-B-ACC-CPP

cmake -B build -S .
cmake --build build --config Release
```

Already cloned without `--recursive`? Run `git submodule update --init --recursive`
first - the build needs the stack submodule.

> **The first build takes a few minutes** - it compiles the entire CAS BACnet
> Stack (~600 source files) into the executable. Rebuilds after that are
> incremental and take seconds.

If your CAS BACnet Stack lives somewhere other than the bundled submodule, point
CMake at it: `cmake -B build -S . -D CAS_STACK_DIR=/path/to/cas-bacnet-stack`.

More: [Building the examples](https://bacnetstack.com/documentation/getting-started/building-the-examples/)
and [stack presets](https://bacnetstack.com/documentation/configuration/presets/)
on bacnetstack.com. This example builds with the stack's default options. For a
smaller build, the `STACK_OPTION_PROFILE_B_ACC` preset turns on the services
B-ACC requires and the Schedule and access object types, but not the Access
Door, so add `STACK_OPTION_OBJECT_TYPE_ACCESS_DOOR`. The preset also leaves out
what this example has beyond the profile: add backup and restore
(`STACK_OPTION_DM_BR_BACKUP_AND_RESTORE`) and the Event Log, Calendar and File
objects (`STACK_OPTION_OBJECT_TYPE_EVENT_LOG`, `_CALENDAR`, `_FILE`), and
choose its other object types (Analog, Binary and Multi-State Input, Network
Port) yourself.

## Run

```bash
# Linux / macOS
./build/BACnetExampleBACC --port 47821

# Windows
.\build\Release\BACnetExampleBACC.exe --port 47821
```

Expected output (`--port 47821` here is just an example port that won't
collide with another instance on the same host; the default is 47808):

```
BACnet Access Control Controller (B-ACC) Example - C++ v1.2.0
CAS BACnet Stack version: 6.4.0.0
Common helper (common/) version: 3.7.0
FYI: Listening for BACnet/IP on UDP port 47821 (Network Port 1).
TX 21 bytes to 192.168.3.255:47821 (broadcast) (Network Port 1) - Unconfirmed: I-Am
TX 8 bytes to 192.168.3.255:47821 (broadcast) (Network Port 1) - Unconfirmed: Who-Is
FYI: Device 389009 ("Chipkin Example B-ACC") ready. Vendor ID 389. Press 'h' for help.
```

Inside the Schedule's weekday window you will also see
`WriteProperty: Access Door 1 (Cobalt) <- unlock(1) @ priority 12` - Saffron
unlocking the door.

The two `TX` lines are the start-up I-Am and Who-Is the device broadcasts to
announce itself; they go to the local subnet broadcast address (computed from
the Network Port's interface). As clients talk to the device you'll see
`RX ... bytes from ...` and `TX ... bytes to ...` lines showing the traffic.

> **Red `Error:` lines at start-up are expected and are not your bug** - the
> stack's own debug logging shared by every example in this series (the device
> hearing its own broadcast I-Am, a one-time BACnet/SC UUID notice).
> [TUTORIAL.md](TUTORIAL.md#troubleshooting) explains both. More: [Troubleshooting](https://bacnetstack.com/documentation/getting-started/troubleshooting/)
> and [debug logging](https://bacnetstack.com/documentation/using-the-stack/debug-logging/)
> on bacnetstack.com.

### Command-line options

| Option | Default | Meaning |
|--------|---------|---------|
| `--port <n>` | `47808` | UDP port to listen on (BACnet/IP). |
| `--deviceID <n>` | `389009` | The device's BACnet instance number (BACnet requires this to be configurable). |
| `--deviceName <text>` | `Chipkin Example B-ACC` | The Device object's `Object_Name`, 1..255 bytes, no control characters. It must be unique across the BACnet internetwork, so give every unit its own (BACnet requires it to be configurable, like the instance). An invalid value prints a warning and keeps the default. |
| `--dcc-password <string>` | none | Require this password on DeviceCommunicationControl and ReinitializeDevice. Prints a `FYI: ... require a password` line at start-up (never the password). |
| `--xml` | off | Print every received and sent BACnet message as an indented XML block instead of a one-line summary (very verbose; for protocol debugging). |
| `--help`, `-h` | - | Show usage and exit. |
| `--version` | - | Print the example, stack, and `common/` helper versions, then exit. |

### Interactive commands

While the example runs, these keys are available:

| Key | Action |
|-----|--------|
| `h` | Show the version information and this command list. |
| `q` | Quit. |
| up arrow | Increase Analog Input 1 (`Bronze`) by 1.1 (also feeds its COV subscribers). |
| down arrow | Decrease Analog Input 1 (`Bronze`) by 1.1 (also feeds its COV subscribers). |

## Verify

Use a BACnet client such as the
[**CAS BACnet Explorer**](https://store.chipkin.com/products/tools/cas-bacnet-explorer):

1. **Discover** - send a **Who-Is**. The device replies with **I-Am** from
   instance **389009** (vendor **389**). It also broadcasts an I-Am at
   start-up.
2. **Browse the object model** - the device shows sixteen objects (see
   [The device this example creates](#the-device-this-example-creates)).
   Reading the Device's `Object_List` returns all of them.
3. **Read the Device** - ReadProperty `389009` -> `Object_Name` returns
   `"Chipkin Example B-ACC"`; `Protocol_Revision` returns `30`.
4. **Read the access objects** - Cobalt's `Present_Value` returns `lock` (or
   `unlock` inside Saffron's weekday window); Flax's `Present_Value` returns
   the four-octet demo badge and `Update_Time` 08:00:00; Copper's
   `Access_Event` returns `none` and `Authorization_Mode` `authorize`; Ebony's
   `Occupancy_State` returns `normal`; Coral's `Credential_Status` returns
   `active`; Cyan's `Enable` returns `true`; Beige's `Record_Count` returns `0`.
5. **Door command** - WriteProperty Cobalt's `Present_Value` to `unlock`(1) at
   priority 8: SimpleACK, then `Present_Value` reads `unlock` and `Lock_Status`
   `unlocked`. Write NULL at priority 8: it falls back to `Relinquish_Default`
   (`lock`), unless Saffron holds the door open at priority 12.
6. **Schedule and calendar** - Cream's `Date_List` returns one entry, December
   25 of any year; Saffron's `Exception_Schedule` refers to Cream.
7. **COV** - SubscribeCOV to Bronze's `Present_Value`, then press the up arrow:
   a COV notification arrives.
8. **Backup** - ReinitializeDevice `startBackup`: SimpleACK, and the Device's
   `Backup_And_Restore_State` reads `performing-a-backup`; ReinitializeDevice
   `endBackup`: SimpleACK, and it reads `idle` again.
9. **Confirm the documented gaps stay gaps** - a ReadProperty of Coral's
   `Authentication_Factors` returns an empty list, and a WriteProperty to
   Copper's `Access_Event` is accepted and reads back, but no event
   notification follows (TODO.md #1 and #2).

For a property-by-property review against the conformance statement, and the
full Troubleshooting table, see [TUTORIAL.md](TUTORIAL.md).

## Wire Tests

The **Wire Tests** are the checks above, automated: Python scripts that start the
example and act as a BACnet client, talking to it over BACnet/IP (UDP) from
outside, as a real controller would. Here the client discovers the device -
Who-Is, the Device's `Object_List`, then for every object its `Property_List`
and a ReadProperty of every property it lists. Every read must come back as a
value, except the Event Log's `Log_Buffer`, which the standard makes
ReadRange-only. The five properties of stack #2150 are checked as known gaps and
do not fail the run: they read as empty lists, so each prints `[GAP CLOSED]`.
Python 3 standard library only:

```bash
python3 tests/run_wire_tests.py --exe build/BACnetExampleBACC          # Linux/macOS
python tests\run_wire_tests.py --exe build\Release\BACnetExampleBACC.exe   # Windows
```

| Script | What it proves |
|---|---|
| `discovery_test.py` | Every listed property of every object reads as a value; SubscribeCOV accepts an 8-hour lifetime and refuses a longer one; a door pulse is relinquished after `Door_Pulse_Time` |
| `recipient_list_test.py` | Notification Class 1's `Recipient_List` is writable and reads back what was written |
| `dcc_test.py` | `--dcc-password` guards DeviceCommunicationControl and ReinitializeDevice: a wrong or missing password is refused, the right one accepted; DISABLE_INITIATION keeps the device answering |

It ends with `ALL WIRE TESTS PASSED` (exit 0). CI runs it on Linux after the
smoke test. [tests/README.md](tests/README.md) says what each check proves. It
does not test the access control itself: the example cannot perform it (see
the Blocked Example note at the top).

## The BACnet profile example series

<!-- PROFILE-TABLE:BEGIN (the same table is in every example repository: change them all together) -->
There is one example repository per standardized device profile in ASHRAE 135-2024 Annex L. An example marked ⛔ is blocked: the stack cannot yet perform that profile's function through its public API, and the example's README says what it does today. Pick the profile your device claims, then the language you build in. "Ask" means the example hasn't been built yet for that language - [contact Chipkin](https://store.chipkin.com/contact-us) if you need one.

### Controllers (Annex L.4)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-SS**](https://bacnetstack.com/documentation/profiles/b-ss/) Smart Sensor | [B-SS-CPP](https://github.com/chipkin/BACnetProfileExample-B-SS-CPP) | [B-SS-Node](https://github.com/chipkin/BACnetProfileExample-B-SS-Node) | [B-SS-CS](https://github.com/chipkin/BACnetProfileExample-B-SS-CS) | [B-SS-Rust](https://github.com/chipkin/BACnetProfileExample-B-SS-Rust) | [B-SS-Python](https://github.com/chipkin/BACnetProfileExample-B-SS-Python) | [B-SS-Go](https://github.com/chipkin/BACnetProfileExample-B-SS-Go) |
| [**B-SA**](https://bacnetstack.com/documentation/profiles/b-sa/) Smart Actuator | [B-SA-CPP](https://github.com/chipkin/BACnetProfileExample-B-SA-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ASC**](https://bacnetstack.com/documentation/profiles/b-asc/) Application Specific Controller | [B-ASC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ASC-CPP) | [B-ASC-Node](https://github.com/chipkin/BACnetProfileExample-B-ASC-Node) | [B-ASC-CS](https://github.com/chipkin/BACnetProfileExample-B-ASC-CS) | Ask | [B-ASC-Python](https://github.com/chipkin/BACnetProfileExample-B-ASC-Python) | Ask |
| [**B-AAC**](https://bacnetstack.com/documentation/profiles/b-aac/) Advanced Application Controller | [B-AAC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AAC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-BC**](https://bacnetstack.com/documentation/profiles/b-bc/) Building Controller | [B-BC-CPP](https://github.com/chipkin/BACnetProfileExample-B-BC-CPP) | Ask | [B-BC-CS](https://github.com/chipkin/BACnetProfileExample-B-BC-CS) | Ask | [B-BC-Python](https://github.com/chipkin/BACnetProfileExample-B-BC-Python) | Ask |

### Life safety controllers (Annex L.5)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-LSC**](https://bacnetstack.com/documentation/profiles/b-lsc/) Life Safety Controller | [B-LSC-CPP](https://github.com/chipkin/BACnetProfileExample-B-LSC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ALSC**](https://bacnetstack.com/documentation/profiles/b-alsc/) Advanced Life Safety Controller | [B-ALSC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ALSC-CPP) | Ask | Ask | Ask | Ask | Ask |

### Access control controllers (Annex L.6)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-ACC**](https://bacnetstack.com/documentation/profiles/b-acc/) Access Control Controller | [B-ACC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACC-CPP) ⛔ blocked on stack #2150, #2044 | Ask | Ask | Ask | Ask | Ask |
| [**B-AACC**](https://bacnetstack.com/documentation/profiles/b-aacc/) Advanced Access Control Controller | [B-AACC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AACC-CPP) ⛔ blocked on stack #2150, #2044 | Ask | Ask | Ask | Ask | Ask |

### Lighting controllers (Annex L.11)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-LD**](https://bacnetstack.com/documentation/profiles/b-ld/) Lighting Device | [B-LD-CPP](https://github.com/chipkin/BACnetProfileExample-B-LD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-LS**](https://bacnetstack.com/documentation/profiles/b-ls/) Lighting Supervisor | [B-LS-CPP](https://github.com/chipkin/BACnetProfileExample-B-LS-CPP) | Ask | Ask | Ask | Ask | Ask |

### Elevator controllers (Annex L.13)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-EM**](https://bacnetstack.com/documentation/profiles/b-em/) Elevator Monitor | [B-EM-CPP](https://github.com/chipkin/BACnetProfileExample-B-EM-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-EC**](https://bacnetstack.com/documentation/profiles/b-ec/) Elevator Controller | [B-EC-CPP](https://github.com/chipkin/BACnetProfileExample-B-EC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-AEC**](https://bacnetstack.com/documentation/profiles/b-aec/) Advanced Elevator Controller | [B-AEC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AEC-CPP) | Ask | Ask | Ask | Ask | Ask |

### Authentication and authorization (Annex L.14)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-AS**](https://bacnetstack.com/documentation/profiles/b-as/) Authorization Server | [B-AS-CPP](https://github.com/chipkin/BACnetProfileExample-B-AS-CPP) ⛔ blocked on stack #2043 | Ask | Ask | Ask | Ask | Ask |

### Miscellaneous (Annex L.7, combinable with any one family)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-BBMD**](https://bacnetstack.com/documentation/profiles/b-bbmd/) Broadcast Management Device | [B-BBMD-CPP](https://github.com/chipkin/BACnetProfileExample-B-BBMD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ACDC**](https://bacnetstack.com/documentation/profiles/b-acdc/) Access Control Door Controller | [B-ACDC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACDC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ACCR**](https://bacnetstack.com/documentation/profiles/b-accr/) Access Control Credential Reader | [B-ACCR-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACCR-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-RTR**](https://bacnetstack.com/documentation/profiles/b-rtr/) Router | [B-RTR-CPP](https://github.com/chipkin/BACnetProfileExample-B-RTR-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-GW**](https://bacnetstack.com/documentation/profiles/b-gw/) Gateway | [B-GW-CPP](https://github.com/chipkin/BACnetProfileExample-B-GW-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-DAP**](https://bacnetstack.com/documentation/profiles/b-dap/) Device Address Proxy | [B-DAP-CPP](https://github.com/chipkin/BACnetProfileExample-B-DAP-CPP) ⛔ blocked on stack #2032 | Ask | Ask | Ask | Ask | Ask |
| [**B-SCHUB**](https://bacnetstack.com/documentation/profiles/b-schub/) BACnet/SC Hub | [B-SCHUB-CPP](https://github.com/chipkin/BACnetProfileExample-B-SCHUB-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-GENERAL**](https://bacnetstack.com/documentation/profiles/b-general/) General device (Annex L.8) | *(satisfied by every example above)* | — | — | — | — | — |

### Operator interfaces and workstations (Annex L.1–L.3, L.9–L.10, L.12)

Client-side profiles.

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-OD**](https://bacnetstack.com/documentation/profiles/b-od/) Operator Display | [B-OD-CPP](https://github.com/chipkin/BACnetProfileExample-B-OD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-OWS**](https://bacnetstack.com/documentation/profiles/b-ows/) Operator Workstation | planned | — | — | — | — | — |
| [**B-AWS**](https://bacnetstack.com/documentation/profiles/b-aws/) Advanced Operator Workstation | planned | — | — | — | — | — |
| [**B-XAWS**](https://bacnetstack.com/documentation/profiles/b-xaws/) Extended Advanced Operator Workstation | planned | — | — | — | — | — |
| [**B-LSAP**](https://bacnetstack.com/documentation/profiles/b-lsap/) Life Safety Annunciator Panel | planned | — | — | — | — | — |
| [**B-LSWS**](https://bacnetstack.com/documentation/profiles/b-lsws/) Life Safety Workstation | planned | — | — | — | — | — |
| [**B-ALSWS**](https://bacnetstack.com/documentation/profiles/b-alsws/) Advanced Life Safety Workstation | planned | — | — | — | — | — |
| [**B-ACSD**](https://bacnetstack.com/documentation/profiles/b-acsd/) Access Control Security Display | planned | — | — | — | — | — |
| [**B-ACWS**](https://bacnetstack.com/documentation/profiles/b-acws/) Access Control Workstation | planned | — | — | — | — | — |
| [**B-AACWS**](https://bacnetstack.com/documentation/profiles/b-aacws/) Advanced Access Control Workstation | planned | — | — | — | — | — |
| [**B-LOD**](https://bacnetstack.com/documentation/profiles/b-lod/) Lighting Operator Display | planned | — | — | — | — | — |
| [**B-ALWS**](https://bacnetstack.com/documentation/profiles/b-alws/) Advanced Lighting Workstation | planned | — | — | — | — | — |
| [**B-LCS**](https://bacnetstack.com/documentation/profiles/b-lcs/) Lighting Control Station | planned | — | — | — | — | — |
| [**B-ALCS**](https://bacnetstack.com/documentation/profiles/b-alcs/) Advanced Lighting Control Station | planned | — | — | — | — | — |
| [**B-ED**](https://bacnetstack.com/documentation/profiles/b-ed/) Elevator Display | planned | — | — | — | — | — |
| [**B-EWS**](https://bacnetstack.com/documentation/profiles/b-ews/) Elevator Workstation | planned | — | — | — | — | — |
| [**B-AEWS**](https://bacnetstack.com/documentation/profiles/b-aews/) Advanced Elevator Workstation | planned | — | — | — | — | — |

⛔ = Blocked Example (blocked on the named stack gap). "Ask" = not yet built for that language; contact Chipkin if you need it. Profile definitions: ANSI/ASHRAE 135-2024 Annex L, and each profile's page on <https://bacnetstack.com/profiles/>. BIBB definitions: Annex K. Get the stack: <https://store.chipkin.com/services/stacks/bacnet-stack>.
<!-- PROFILE-TABLE:END -->

## References

- **ANSI/ASHRAE Standard 135** (BACnet) - the protocol standard. Object model
  (Clause 12), services (Clause 15), BACnet/IP (Annex J), access control
  controller profiles (Annex L.6). Purchase / preview via the
  [ASHRAE store](https://www.ashrae.org/technical-resources/standards-and-guidelines).
- **What is BACnet?** - the BACnet primer:
  <https://bacnetstack.com/documentation/getting-started/bacnet-primer/>.
- **CAS BACnet Stack documentation** - <https://bacnetstack.com/documentation/>.
- **CAS BACnet Stack** - product page:
  <https://store.chipkin.com/services/stacks/bacnet-stack>.
- **CAS BACnet Explorer** - client for testing this device:
  <https://store.chipkin.com/products/tools/cas-bacnet-explorer>.
- **Shared helper used by this example** - [`common/README.md`](common/README.md).

See also [TUTORIAL.md](TUTORIAL.md), [docs/PICS.md](docs/PICS.md),
[TODO.md](TODO.md) and [CHANGELOG.md](CHANGELOG.md).
