# TODO - known gaps

At v1.1.1, Stack Pin `6.x` @ `1e7dffe2b` (6.0.23). Item 2 was re-checked on the
wire at this pin on 2026-11-01, item 5 by the full VeriBACnet run of 2026-11-02
and item 1 in the stack's customer header (the access-event algorithm is still
test-tool only); item 1's wire behaviour was last checked on 2026-10-26 at
`69b6249f`, the rest on 2026-10-15 at `64b2cfac5`.

**This is a Blocked Example.** The B-ACC Profile Function (ANSI/ASHRAE
135-2024 L.6.2: "performs authentication and authorization for physical
access. It supports the modification of its Access Credential and Access
Rights objects by another device", with access-event notifications) needs
items 1 and 2, and both are stack gaps the owner ruled on 2026-10-15 are not
promoted to the customer interface for now (stack PR #3937, commit
`aeaa1a37e`). When either closes, re-check here first.

## 1. AE-AC-B: no customer-facing way to generate an ACCESS_EVENT notification

**Stack issue:** [chipkin/cas-bacnet-stack#2044](https://github.com/chipkin/cas-bacnet-stack/issues/2044) (open; not promoted).

At the pin, `BACnetStackTestTool_SetIntrinsicAccessEventAlgorithm` and
`BACnetStackTestTool_SetAccessEventContext` are declared only in
`CASBACnetStackTestToolDLL.h`; `CASBACnetStackDLL.h` has only the comment
recording that they were moved there. There is no generic "send this event
notification" export, and the generic substitute
`BACnetStack_SetIntrinsicChangeOfStateAlgorithmUnsigned` on Access Point 1
("Copper")'s `Access_Event` is rejected by the stack (found at 6.0.21 by calling
it):

```
::CASBACnetStack::BACnetDBDevice::EnableIntrinsicChangeOfStateAlgorithmUnsigned() ... Error:
intrinsic algorithm changeOfState is not supported by objectType=[33]
```

So nothing in this example generates an event notification of any kind.
`Access_Event` is a plain readable/writable property (the write is accepted and
reads back at this pin). #2044's design notes say the engine already builds for
customers and only the wrappers are test-tool; promotion is waiting on a
signature fix (no time-delay parameters for ACCESS_EVENT, cl. 13.3.12; the
credential belongs in the per-event context).

## 2. DS-ACUC-B / DS-ACSC-B: the authorization-data properties cannot be served

**Stack issue:** [chipkin/cas-bacnet-stack#2150](https://github.com/chipkin/cas-bacnet-stack/issues/2150) (open; not promoted; part A of [#2046](https://github.com/chipkin/cas-bacnet-stack/issues/2046)).

Five required properties carry the authorization data:

| Object | Property |
|---|---|
| Access Credential 1 "Coral" | `Assigned_Access_Rights` (256) |
| Access Credential 1 "Coral" | `Authentication_Factors` (257) |
| Access Point 1 "Copper" | `Access_Doors` (246) |
| Access Rights 1 "Cyan" | `Negative_Access_Rules` (288) |
| Access Rights 1 "Cyan" | `Positive_Access_Rules` (302) |

Up to `69b6249f` each answered Error property / unknown-property. At
`1e7dffe2b` the stack answers each with an empty list, so the discovery Wire
Test (Windows, 2026-11-01) prints `[GAP CLOSED]` for all five. That closes the
read error only: they are BACnetARRAYs of constructed types with no typed Get
callback on the customer interface, so the example still cannot put a
credential, a rule or a door in them. They are what says which
credential carries which factors and which rights, and which rules allow whom
through which point: without them another device cannot read or configure the
authorization data, which is the B-ACC Profile Function and the substance of
DS-ACUC-B (K.1.34) and DS-ACSC-B (K.1.36). The Wire Test still lists them as
known gaps; turning them into checked requirements waits on #2150, when they
can hold the example's own data.

At `64b2cfac5` Access Point `Access_Event_Credential` (249) also aborted (reason
other); at `69b6249f` it reads as "no credential" (an Access Credential reference,
instance 4194303: stack #4194), so it is no longer in the table.

(#2150's own table, from `b790b97dd`, lists whole-array reads of these as
VALUE_NOT_INITIALIZED; at `64b2cfac5` they answer UNKNOWN_PROPERTY. Same gap,
different error code.)

## 3. Calendar 1 ("Cream") still uses the generic object

Not a stack gap any more: stack #963 is closed, and the stack's Calendar engine
is on the customer interface at this pin (`BACnetStack_AddCalendarObject`,
`AddCalendarDateEntry`, `AddScheduleExceptionEventWithCalendarReference`). This
example still adds Cream with `BACnetStack_AddObject` and serves
`Present_Value` = false itself, and Saffron uses an inline exception date.
Moving Cream to the engine is example work for the Profile-functional rework.

## 4. Backup/restore payload round-trip not re-tested

At 6.0.21 an `AtomicReadFile` against File 1 ("Ivory") during an active backup
session aborted. Stack #2152 (closed) covered it with the `File_Size` defect;
`File_Size` now reads as a value. The full startBackup / AtomicReadFile /
endBackup and startRestore / AtomicWriteFile / endRestore cycle has not been
re-run at this pin.

## 5. Coverage gaps the test tool still reports

The full VeriBACnet run at this release (2026-11-02) has no FAIL. DS-ACUC-B,
DS-ACSC-B and AE-AC-B are not claimed, so their tests are not run. Two groups of
tests are skipped because the test tool has no trigger it can drive for them
yet; they are not example gaps: the WriteProperty tests that need a writable
REAL point, and DeviceCommunicationControl 9.24.1.x tests that need a
notification trigger.
