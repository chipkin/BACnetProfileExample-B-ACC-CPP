# TODO - known gaps

At v1.1.1, CAS BACnet Stack `6.x` @ `1e7dffe2b` (6.0.23). Re-check every entry
whenever the stack version changes.

**This is a Blocked Example.** What a B-ACC is for (ANSI/ASHRAE 135-2024
L.6.2: "performs authentication and authorization for physical access. It
supports the modification of its Access Credential and Access Rights objects by
another device", with access-event notifications) needs items 1 and 2. Both are
parts of the stack that are not on its public API yet; contact Chipkin if you
need B-ACC.

## 1. AE-AC-B: no public way to generate an ACCESS_EVENT notification

Tracked by the stack team as stack #2044.

The stack's access-event algorithm is not on the public API, there is no
generic "send this event notification" call, and the stack refuses the generic
change-of-state algorithm on Access Point 1 ("Copper")'s `Access_Event`:

```
intrinsic algorithm changeOfState is not supported by objectType=[33]
```

So nothing in this example generates an event notification of any kind.
`Access_Event` is a plain readable/writable property (a write is accepted and
reads back). Stack 6.1.2 improved the stack's internal access engine (a faulted
Access Point denies access, and Access Points adjust an Access Zone's
occupancy), but the public API does not reach that engine, so this example
cannot use it.

## 2. DS-ACUC-B / DS-ACSC-B: the authorization-data properties cannot be served

Tracked by the stack team as stack #2150.

Five required properties carry the authorization data:

| Object | Property |
|---|---|
| Access Credential 1 "Coral" | `Assigned_Access_Rights` (256) |
| Access Credential 1 "Coral" | `Authentication_Factors` (257) |
| Access Point 1 "Copper" | `Access_Doors` (246) |
| Access Rights 1 "Cyan" | `Negative_Access_Rules` (288) |
| Access Rights 1 "Cyan" | `Positive_Access_Rules` (302) |

The stack answers each with an empty list, so the discovery Wire Test prints
`[GAP CLOSED]` for all five. That closes the read error only: the public API
still has no typed Get callback for these constructed types, so the example
cannot put a credential, a rule or a door in them.

Access Point 1 `Access_Event_Credential` (249) reads as the "no credential"
reference (accessCredential, 4194303), and the Wire Test requires it to read as
a value.

They say which credential carries which factors and rights, and which rules
allow whom through which point. Without them another device cannot read or
configure the authorization data, which is what a B-ACC is for and the
substance of DS-ACUC-B (K.1.34) and DS-ACSC-B (K.1.36). The Wire Test still
lists them as known gaps; turning them into checked requirements waits on
stack #2150, when they can hold the example's own data.

## 3. Backup/restore payload round-trip not re-tested

Backup and restore (DM-BR-B) is beyond the B-ACC profile. At stack 6.0.21 an
`AtomicReadFile` against File 1 ("Ivory") during an active backup session
aborted. The stack fix for `File_Size` (stack #2152, closed) covered it, and
`File_Size` now reads as a value, but the full backup and restore cycle has not
been re-run with this stack version.
