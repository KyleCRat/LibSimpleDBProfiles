# LibSimpleDBProfiles

LibSimpleDBProfiles is an embedded World of Warcraft profile manager built on
`LibSimpleDB-2.0`. It provides one stable active database, permanent
identity-backed profiles, user-created profiles, lifecycle callbacks,
administration for offline characters, and staged consumer payload migrations.

The current API family is `LibSimpleDBProfiles-1.0`. It targets WoW Interface
`120100` and Lua 5.1.

## Status

Release `1.1.1` uses LibStub implementation minor `3` in the existing
`LibSimpleDBProfiles-1.0` family and requires `LibSimpleDB` `2.0.0` or newer
within its `LibSimpleDB-2.0` family. This maintenance release standardizes
formatting and contributor tooling without changing profile behavior or stored
data. See the changelog before updating a consumer's package pin.

## Embed And Create

Load LibStub, LibSimpleDB, and this library in order:

```text
Libs\LibStub\LibStub.lua
Libs\LibSimpleDB-2.0\embed.xml
Libs\LibSimpleDBProfiles-1.0\embed.xml
```

Pass an account-wide SavedVariables table owned by the consumer addon:

```toc
## SavedVariables: MyAddonDB
```

```lua
local addonName = ...
local Profiles = LibStub("LibSimpleDBProfiles-1.0")

MyAddonDB = MyAddonDB or {}

local manager = Profiles:New(addonName, MyAddonDB, {
    enabled = true,
    display = {
        scale = 1,
    },
})

local db = manager:GetActiveDB()
```

The returned LibSimpleDB object remains stable when profiles change. Consumers
read and write settings directly through that object.

## Profile Model

Permanent profiles are Character, Specialization, Class, Realm, Faction, and
Global. They use canonical nonlocalized identity keys and cannot be renamed or
deleted. User profiles use normalized, case-sensitive UTF-8 names with no
library-level length limit.

By default, when a character has no stored selection, the manager chooses the
first non-empty profile in this order:

```text
Character > Specialization > Class > Realm > Faction > Global
```

The manager saves this choice once. If a missing specialization or realm ID
could affect the result, the database opens on the best available profile
while the manager retries during login. The first-time choice settles by
world entry.

Characters on realmless clients such as WoW Forever keep their selections by
player GUID. Realm profiles use the reported realm ID or the last known ID for
that character. Characters with neither can use the other profile types.

Consumers can instead pass `initialProfile = "global"` (or another permanent
profile type) in the constructor options. `"mostSpecific"` is the default.
The option applies only to characters without a valid saved selection and
never overrides a later user choice. An explicit `"spec"` or `"realm"` uses
Global if its ID is still unavailable at world entry.

```lua
manager:SetProfile({ kind = "permanent", profile = "spec" })
manager:SetProfile({ kind = "user", name = "Raid" })
```

Selecting a valid missing user profile creates and selects it atomically.

See [API.md](API.md) for the complete contract.

## Reading The Source

The implementation uses three identity terms consistently:

- `profileRef` is selectable and relative to a character, such as `spec`.
- `profileID` is exact, such as specialization `262`.
- `payload` is the consumer-owned raw overrides table for one exact profile.

`embed.xml` is also the implementation reading order:

| Files | Responsibility |
|---|---|
| `LibSimpleDBProfiles-1.0.lua` | Reserve the LibStub minor, preserve prototypes, and initialize weak live-object registries. |
| `Internal/Util.lua` through `Internal/Descriptors.lua` | Define shared values, identity resolution, storage normalization, migrations, and detached public snapshots. |
| `Manager.lua` and `Operations.lua` | Construct managers, bind the stable LibSimpleDB object, select profiles, and perform ordinary mutations. |
| `Admin.lua` and `Events.lua` | Provide exact-ID/offline administration and follow explicitly selected specialization profiles. |
| `Library.lua` | Publish the public library only after every preceding module loaded successfully. |

## Tests

Run from the repository root with Lua 5.1 and the sibling LibSimpleDB checkout:

```powershell
lua.exe tests/run.lua
```

The suite covers manager operations, exact administration IDs, offline
characters, payload migrations, callback ordering, storage corruption, and
mixed LibStub load orders.
