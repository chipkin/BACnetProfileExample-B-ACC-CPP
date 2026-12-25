# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 263 tests selected, was 250. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 105 PASS, 158 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.2.0] - 2026-12-09

### Added

- **`--dcc-password <string>`** sets the DeviceCommunicationControl and
  ReinitializeDevice password at start-up (default: none, any request is
  accepted); a start-up line says when one is required, never what it is.
- **`tests/dcc_test.py`**, a Wire Test for `--dcc-password`: a wrong or missing
  password is refused on DeviceCommunicationControl and ReinitializeDevice
  (SECURITY / PASSWORD_FAILURE), plain DISABLE is refused, and with
  DISABLE_INITIATION the device still answers reads and Who-Is.
- **`--deviceName <text>`** sets the Device's `Object_Name` at start-up, so
  each unit can have the unique name BACnet requires (cl. 12.1.1.4).
- **`--xml`** prints every received and sent BACnet message as XML.

### Changed

- The password check uses `CASExampleHelper::PasswordMatches()` instead of the
  example's own `PasswordAccepted()` and the `DCC_PASSWORD` constant.
- `--help` lists `--deviceName`, `--dcc-password` and `--xml`; README, AGENTS.md,
  PICS and `docs/objects.json` name them, and the README names `common/` 3.7.0.
- `tests/discovery_test.py` describes the three Network Port checks instead of
  citing tracker numbers.
- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- **Calendar 1 ("Cream") is held by the stack** (`BACnetStack_AddCalendarObject`)
  with one `Date_List` entry, December 25 of every year, and Schedule 1
  ("Saffron")'s exception refers to it, instead of a generic object with an
  empty `Date_List` and an inline 2026-12-25 date (#9).
- **README in the series order:** "What is the B-ACC profile?", the device,
  the scenario (with scheduling, and communication control, restart, backup
  and restore under it), what the example supports, and the rest. The Blocked
  Example note says Chipkin has not yet added the missing parts to the public
  API, instead of quoting an internal decision, and that the stack 6.1.2
  access-control fixes are in its internal engine, which the example cannot
  reach (#9). Verify is a list of steps with expected results (#9).
- **BIBB table checked against the B-ACC profile** (#9): DM-BR-B and AE-EL-I-B
  are marked beyond the profile, and the README's Build section says which
  options the `STACK_OPTION_PROFILE_B_ACC` preset does not turn on.
- **Links to the stack documentation on bacnetstack.com:** the profile and BIBB
  pages, building the examples and presets, troubleshooting and debug logging,
  the new-device checklist, object types, serving property values, the property
  callbacks, the Network Port, the `BACnetStack_Tick()` lifecycle, alarms, the
  device clock, DeviceCommunicationControl and ReinitializeDevice. The README's
  "What is BACnet?" now points to the BACnet primer.
- **The profile example table** links each profile to its bacnetstack.com page,
  and names the stack issues blocked examples wait on without linking them.
- **`main.cpp`:** the file header says in a few lines what the example models,
  that each access object is `BACnetStack_AddObject()` plus callbacks, and that
  no ACCESS_EVENT notification is generated. Sections are numbered 1 to 8 by
  what they do (the old 1, 2, 2a, 2b, 3), `main()` has the series' step
  markers, and the property callback section explains the `errorCode` argument
  itself instead of pointing to another repository (#9).
- **Plain words, no internal material:** history notes, the stack owner's
  ruling, internal stack file and test-tool names, references to files the
  reader does not have, private stack issue links and undefined terms ("Peer",
  "Profile Function", "Stack Pin") are gone from the code and docs. Where the
  code was copied from is in AGENTS.md. `docs/plan.md` (a stub) is removed.
- `wiretest/` (the series' shared test harness) updated from 0.6.0 to 0.7.0. It
  only adds helpers; the Wire Tests are unchanged.
- Each service is enabled with its own `BACnetStack_SetServiceEnabled` call and
  error message, as in the series template (B-SS-CPP), instead of a table and a
  loop.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`). The Wire Tests step is named "Wire Tests": it
  runs every script in `tests/`, not only discovery.
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- **SCHED-I-B was described as "Schedule/Calendar initiate"**; it is
  Scheduling - Internal - B (#9).
- **The Network Port's `APDU_Length` branch is removed**: the stack answers it
  for a BACnet/IP port. The TUTORIAL no longer says a forgotten `Object_Name`
  reads as "undefined"; it reads as "Object <type>,<instance>".
- The start-up Who-Is's return value is checked, and the Device's Description
  has a `static_assert` that keeps it within the stack's 255-octet limit.
- **A time sync now moves the clock the stack reads.** `SetSystemTime` sets
  common/'s device clock (`CASExampleHelper::SetClockOffsetSeconds`), which
  common/ hands the stack as its system time, and Local_Date / Local_Time are
  served from it (`GetDeviceTime()`). The example kept an offset of its own that
  only Local_Date / Local_Time used, so after a sync the stack's own time stamps
  and COV subscription lifetimes stayed on the host clock. (Schedules and
  Calendars already followed the sync: they read Local_Date / Local_Time.)
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).
- The VeriBACnet EPICS no longer gives Calendar 1's Date_List as empty: it holds
  December 25, added at start-up. It is "?" (checked by datatype), as in the
  other examples' EPICS.

## [1.1.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

This is still a **Blocked Example**, blocked on
[chipkin/cas-bacnet-stack#2150](https://github.com/chipkin/cas-bacnet-stack/issues/2150)
and [#2044](https://github.com/chipkin/cas-bacnet-stack/issues/2044). It makes
no grant or deny decision and generates no access-event notification.

### Changed

- **CAS BACnet Stack updated** to 6.x (`1e7dffe2b`). At this version the stack
  no longer gives the example an address for a broadcast it sends on its own,
  such as the I-Am that answers a Who-Is; the vendored helper chooses it (next
  item). An Access Credential's `Assigned_Access_Rights` and
  `Authentication_Factors`, an Access Rights object's `Positive_Access_Rules`
  and `Negative_Access_Rules`, and an Access Point's `Access_Doors` now read as
  an empty list instead of Error unknown-property; the example still cannot
  fill them (#2150).
- **Vendored `common/` updated to 3.6.1.** A broadcast the stack sends without
  a destination address (a network layer message, or an unconfirmed I-Am or
  I-Have) is broadcast on the subnet and also sent unicast to the last client
  heard from on another UDP port of the same host, so a tool running beside
  the example still hears the answer. Event notifications and BBMD-forwarded
  messages are not copied. See `common/CHANGELOG.md`.
- **VeriBACnet project** (`tests/veribacnet/`): the EPICS no longer gives a
  fixed state for Access Door 1, whose state follows the Schedule.
- **README**: the five authorization-data properties are described as they
  read at this stack version; the profile example table is the same in every
  example, with the five blocked examples marked with their open stack issue.
- **TODO.md** brought up to date for this version.

## [1.1.0] - 2026-10-27

This is a **Blocked Example**. The CAS BACnet Stack cannot yet perform the full
B-ACC Profile Function (ANSI/ASHRAE 135-2024 L.6.2) through its customer
interface. See the note at the top of the README.

- **Does today:** a discoverable BACnet/IP device with the access object family
  (door, credential reader, access point, zone, credential, rights). Its Schedule
  unlocks the door in a weekday window, and it supports COV,
  DeviceCommunicationControl, time synchronization, ReinitializeDevice and
  backup/restore.
- **Does not do today:** the authorization data (Access Credential, Access Rights
  and Access Point rule and door lists) cannot be served, and no access-event
  notification can be generated. It makes no grant or deny decision. The PICS
  therefore does not claim DS-ACUC-B, DS-ACSC-B, AE-AC-B or AE-EL-I-B.

Built on CAS BACnet Stack 6.x (`69b6249f`, 6.0.23).

### Added

- **Automated self-tests** under `tests/`: a discovery test that reads every
  property of every object, plus time-synchronization and recipient-list tests.
- **TUTORIAL.md** (extending the example, troubleshooting) and **docs/PICS.md**
  (Annex A style).

### Changed

- **Device renamed** from "Rainbow" to "Chipkin Example B-ACC" so examples on one
  network can be told apart. Object names such as "Bronze" are unchanged.
- **Build now compiles the stack source directly into the executable**:
  `cmake -B build -S .` then `cmake --build build --config Release` on every
  platform; the separate static-library step is gone.
- **Protocol_Revision is 30** and segmentation is `segmented-both`.
- **BIBB claims corrected** against Annex K: DS-ACUC-B and DS-ACSC-B (reading and
  writing the standard properties of the access objects) and AE-EL-I-B are no
  longer claimed. SCHED-I-B is listed as internal and Who-Is as sent at start-up.
- **Notification Class 1 `Recipient_List` is writable.** The default entry is the
  single local-broadcast recipient with Process Identifier 0 (cl. 12.21) and
  returns at restart.
- **Access Point 1 `Access_Event_Credential`** now reads as the "no credential"
  reference (cl. 12.31.30) instead of an error.

### Fixed

- **Access Door 1 now accepts pulse-unlock and extended-pulse-unlock** commands
  (cl. 12.26.16, 12.26.17) and relinquishes them after the pulse time. The door
  timings are now 3.0 s, 10.0 s and 3.0 s.
- **ReadRange is enabled.** It was listed in the PICS but rejected, so Event Log
  1's `Log_Buffer` could not be read (cl. 12.27.13).
- **TimeSynchronization and UTCTimeSynchronization set the device clock.**
  Previously they were acknowledged but ignored.
- **SubscribeCOV accepts lifetimes up to 8 hours** (was refused above 1 hour).
- **Analog Input 1 has `COV_Increment`** (1.0), as cl. 12.2 requires for COV.
- **Device `Local_Date` and `Local_Time` are served**, so Schedule 1 now evaluates
  and drives the door.
- **Credential Data Input 1 `Supported_Formats`** is served and lists
  simple-number32 (it previously listed an invalid format).
- **The Device `Description`** no longer reads as an empty string.
- **Application_Software_Version and Firmware_Revision** report the real build
  version and stack version instead of a fixed "1.0.0".
- **Requests no longer go unanswered on Windows** in rare timing cases (shared
  `common/` 3.4.1).
- **PICS** lists the COV notification services the device sends.

## [1.0.0] - 2026-09-15

### Added

- Initial **B-ACC (Access Control Controller)** profile example in C++, built on
  CAS BACnet Stack 6.x (`abd4cee1`, 6.0.21).
- Supports DS-RP-B, DS-RPM-B, DS-WP-B, DS-WPM-B, DS-COV-B, SCHED-I-B, DM-BR-B,
  DM-DDB-A/B, DM-DOB-B, DM-DCC-B, DM-TS-B, DM-UTC-B, DM-RD-B, AE-ACK-B and
  AE-INFO-B.
- Objects: base sensors, Access Door 1 "Cobalt", Credential Data Input 1 "Flax",
  Access Point 1 "Copper", Access Zone 1 "Ebony", Access Credential 1 "Coral",
  Access Rights 1 "Cyan", Event Log 1 "Beige", Schedule 1 "Saffron", Calendar 1
  "Cream", File 1 "Ivory", Notification Class 1 "Crimson", Network Port 1
  "Vermilion".

### Known gaps

- Access-event notifications (AE-AC-B) cannot be generated, and several
  constructed-type access-family properties (for example `Authentication_Factors`
  and the access rules) cannot be served.
- Calendar 1 `Date_List` cannot be populated.
- A WriteProperty to Access Point `Access_Event` and an AtomicReadFile during an
  active backup were not working; the Event Log object floods the console log.
