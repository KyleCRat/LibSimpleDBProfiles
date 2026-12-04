# Changelog

All notable changes to this project will be documented in this file.

## 1.1.2 - 2026-12-03

- Support characters on WoW Forever and other clients that omit realm information.
  Existing selections reopen by character GUID. Realm profiles use the character's
  last known realm ID when available.
- Use LibStub implementation minor 4 so this fix takes precedence over older
  embedded copies.

## 1.1.1 - 2026-10-27

- Standardize Lua formatting and add standalone StyLua/Selene checks for the
  library and tests. Profile selection, migrations, and stored data are unchanged.
- Publish LibStub implementation minor 3 within `LibSimpleDBProfiles-1.0`.

## 1.1.0 - 2026-09-19

- Add the `initialProfile` constructor option: keep `mostSpecific` as the
  compatible default, or choose any permanent profile type for characters
  without a valid saved selection. Preserve existing choices and handle
  delayed specialization identity without overwriting user selections.
- Publish LibStub implementation minor 2 in the existing
  `LibSimpleDBProfiles-1.0` family so newer embeds replace the 1.0.0
  implementation while preserving live manager and active-database identities.
- Add package metadata with a Markdown changelog and development-file exclusions.

## 1.0.0 - 2026-08-10

- Implement the initial `LibSimpleDBProfiles-1.0` family on
  `LibSimpleDB-2.0`.
- Add permanent and user profiles with one-time specificity selection and a
  stable active database.
- Add normalized multilingual user names, lifecycle callbacks, exact
  administration IDs, offline character management, and explicit reset versus
  forget behavior.
- Add stateless consumer Migration objects with staged version-step commits.
- Add mixed-embed compatible prototype upgrades and a Lua 5.1 test suite.
- Reconcile specialization identity after addon load so new characters can
  inherit existing Specialization profiles and stored Specialization selections
  survive reload without constructor failure.
