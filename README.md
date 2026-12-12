<p align="center"><img src="https://raw.githubusercontent.com/celestia-island/celestia-island.github.io/main/res/logos/hifumi.webp" alt="Hifumi" width="180"/></p>

<h1 align="center">Hifumi</h1>

<div align="center">
<strong>Version your structs, migrate data</strong>
</div>

<div align="center">

[![License: SySL 1.0](https://img.shields.io/badge/license-SySL%201.0-blue)](LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/celestia-island/hifumi/test.yml)](https://github.com/celestia-island/hifumi/actions/workflows/test.yml)

</div>

hifumi is a serialization library that moves data between versions of the same struct. A `#[version]` attribute generates the older-version structs and the migrations that connect them, so a payload written by an older release still deserializes into today's type.

There is no separate schema language and no registry to run: the version chain lives next to the struct, the compiler checks it, and the same chain can be exported as a self-contained TypeScript migration runner. Adds, removes, renames and re-typed fields each become one `#[migration]` block per hop, and `back:` converters give that chain a reverse direction.

> Still in development, the API may change in the future.

## Features

### Version identity

A `#[version]` identity is **a string literal, compared verbatim**. It is not parsed, not normalised, and not ordered:

- `#[version("0.2")]` and `#[version("0.2.0")]` are **different identities**. Data written as `{"$version":"0.2.0", ...}` does not match a type declared `"0.2"` — it fails as an unknown variant (or is read leniently if the type carries `forward`).
- Bare `#[version]` takes `CARGO_PKG_VERSION` verbatim, i.e. the **full** `major.minor.patch`. Nothing is trimmed to `major.minor`, so a bare `#[version]` type and a hand-written `#[version("0.1")]` type are different identities even at the same release.
- Migration hops are `"from" => "to"` string pairs walked by **exact equality** back from the current version. **The chain assumes no ordering**: it is positional, not semantic, and it follows `to == current` backwards, so the step versions must actually join up. A hop that does not connect is not "out of order", it is unreachable — `"0.2"` with a `"0.1" => "9.9"` step has no `"9.9"` step at all, so `"0.1"` is simply not in the chain (`to_version_value("0.1")` reports `UnknownTarget`).
- **`hifumi::app` actions order differently and will not tolerate words.** `compare_versions` (used by `#[once(...)]`'s `from => since` bound) splits on `.` and, per segment, takes the **leading ASCII-digit run** and compares that as a number — everything after the digits is ignored, so `"0.5.2-beta" == "0.5.2"`. A segment with **no** leading digits yields `0`. So `"a"` and `"b"` both become `0` and compare `Equal`, which means an action bounded `"alpha" => "beta"` is never due. Numeric versions order fine (`"0.1"` vs `"9.9"` → `Less`); **use numeric identities if you gate `#[once]` on version strings.**
- The wire channel hashes `type_name@version` with FNV-1a, so an identity change is a wire-incompatible change.

**Recommendation:** use full semver strings (`"0.1.0"`, `"1.2.3"`) for new chains, so the identity keeps the compatibility shape the version number implies and stays comparable with `CARGO_PKG_VERSION`. Existing chains are under no obligation to change — their identities are already load-bearing in stored data, and rewriting them is a data migration, not a rename.

### Automatic Version Detection

You can use `#[version]` without arguments to automatically use `CARGO_PKG_VERSION`:

```rust
use hifumi::version;

#[version]  // Automatically uses CARGO_PKG_VERSION
#[derive(Debug, Clone, PartialEq)]
struct Config {
    // ...
}
```

### Field Attributes

`#[version]` writes the `Serialize`/`Deserialize` impls itself, so you cannot also `#[derive(Serialize)]` on the struct (E0119). Field-level `#[serde(...)]` attributes stay on your source struct and are forwarded by name to the hidden per-version structs (the public struct has them stripped, since only the generated representations are serialized), so `#[serde(default)]` works the way you expect:

```rust
use hifumi::version;

#[version("0.2")]
#[derive(Debug, Clone, PartialEq)]
struct Config {
    name: String,
    #[serde(default)]
    retries: u32,
}

// A payload missing `retries` now parses.
let config: Config = serde_json::from_str(r#"{"$version":"0.2","name":"a"}"#)?;
```

Forwarded attributes apply to the **plaintext** representation of each version (the one that carries the fields), which is also what `to_version_value` writes and what the wire channel encodes. Four rules are worth knowing:

- An attribute is forwarded to an older version only when that version's field is **the same field, still under the same name, with the same type** — and "the same field" is decided by **provenance**, not by the name: the macro walks the migration chain back from the current version and follows renames, so a name that was reused by a later `Add` is a different field and does not inherit. A field re-typed across a step (`n: i32 => n: String`) is likewise a different schema and does not inherit — otherwise `#[serde(default)]` would quietly turn a required old-version field into an optional one. Two properties of the type check are worth knowing: it compares against the **current** type for every older version (not hop by hop), and it compares type **text**, so a field unchanged for several versions stops inheriting the moment it changes type at any later hop, and `Vec<T>` written as `std::vec::Vec<T>` counts as a different type. *The type check* fails in the safe direction — a withheld attribute merely leaves the old field required. (That safety claim covers the type comparison only; name reuse is handled by the provenance walk. Its one residual: a hop that renames **overlapping** fields — a swap like `a => b, b => a` — cannot be written at all, because the inferred older struct collapses and the code fails to compile (`E0063`). Renaming two **disjoint** fields in one hop is fine and the walk handles it.)
- `#[serde(flatten)]` and `#[cfg]` on a field are **rejected with a compile error**, for two hifumi-specific reasons rather than serde limitations. Flatten captures a *dynamic* key set, while every per-version struct here is built from a static field list — so a flattened payload could not be carried through the migration chain or re-emitted for an older version. `cfg` would need the same cfg set reproduced on each generated per-version struct, which the macro cannot do.
- Attributes describe the **current** schema, and they are forwarded by name to the hidden per-version structs — so a `#[serde(rename)]` added later applies to **every** version the field keeps its name and type in, including ones already on disk. A payload written before the rename carries the old key, so that key is no longer **recognised**. If the field has no default the payload then fails to parse (usually `missing field`); **if the field also carries `#[serde(default)]` (or `default = "path"`) it parses fine and the old value is silently replaced by that default** — rename + default together discard old data without a word. Use `#[serde(alias = "old_key")]` alongside the rename when old payloads must keep loading; `alias` is a `serde` attribute, so it is forwarded the same way.
- **A converter beats `#[serde(default = "…")]`.** When a field is added by a step that declares a converter (`+ n: i32 { compute_it() }`), the migration uses the converter; a `#[serde(default = "f")]` on the same field only applies on the *current* version's own deserialization path. So the same logical "value absent" can yield the converter's value for an older payload and `f()` for a current one. That precedence is deliberate — an explicit converter should not be overridden by a fallback — but it is a real asymmetry, so prefer one mechanism per field.
- **One consequence for `specta`-derived TypeScript:** the `serde` attributes are removed from the public struct (only the generated per-version structs are serialized), so a `#[derive(Type)]` on your struct no longer sees `#[serde(rename = "...")]`. The exported TS key is then the Rust field name, not the JSON key. If you export types to TS, give the field the wire name directly, or account for the difference in the consumer.

Note that `#[version(.., forward)]` changes *which* payloads parse, not whether a payload is well-formed. Mechanically the fallback fires on **any** failed versioned decode (`Err(_)` in the generated `Deserialize`), then re-reads the payload as the current version: unknown fields are dropped and the version tag is ignored. For an **`Add`-only chain** that is observably the same as "only when the version cannot be resolved" — a payload naming a known version that fails that version's shape falls through to the current version's shape, which requires everything the known version did and more, so it fails the same way. It is **not** the same once any step lets an old payload match the current version's shape without matching its own: after `Remove` (`- c: i32`, an old payload omitting `c`), after a `Rename` (an old payload already carrying the new name, whether or not the target is required), or after a same-name re-type (`n: i32 => n: String`, an old payload whose `n` is already a string) — such a payload is **accepted** under `forward` (re-read as the current version) and rejected without it. A payload missing a field the current version still requires fails both ways. That is the one observable widening `forward` performs — if your chain removes, renames or re-types fields, a payload that already fits the new shape but not the old one is read as the current version instead of reported. Not tolerated either way: a wrong-typed known field reports `invalid type: string "not-an-int", expected i32` even under an unknown tag, and a field the current version requires still reports `missing field`. See [Forward Compatibility](#forward-compatibility).

### TypeScript Type Export (specta)

Hifumi supports [specta](https://github.com/specta-rs/specta) for TypeScript type generation:

```rust
use hifumi::version;
use specta::Type;

#[version("0.1")]
#[derive(Debug, Clone, PartialEq, Type)]  // Add Type derive
struct User {
    id: i32,
    name: String,
}

// Export to TypeScript
let ts = specta::ts::export::<User>(&Default::default())?;
```

### App-Version One-Time Actions

Besides migrating data structures, hifumi scaffolds actions that run **once** when the application itself upgrades across a version — repairs, preference rewrites, or anything that must happen exactly one time per profile:

```rust
use hifumi::app_migrations;

#[app_migrations]  // Current app version; defaults to CARGO_PKG_VERSION
mod app_migrations_registry {
    use anyhow::Result;
    use hifumi::app::AppMigrationContext;

    /// Runs once when an upgrade crosses into "0.5.2", from any older version.
    #[once("0.5.2")]
    fn rewrite_config(_ctx: &AppMigrationContext) -> Result<()> {
        // ...
        Ok(())
    }

    /// Only when upgrading from >= "0.5.0" across into "0.6.0".
    #[once("0.5.0" => "0.6.0")]
    fn repair_settings(_ctx: &AppMigrationContext) -> Result<()> {
        // ...
        Ok(())
    }

    /// Not executed locally: stays pending until an external runner (e.g. a
    /// WebView frontend) reports completion. Keep the body empty.
    #[once("0.5.2", delegate)]
    fn webview_side_action() {}
}
```

The macro appends a hidden `registry()` inside the module, returning an `AppMigrationSet`. Eligibility is "the upgrade crossed into the action's version": `previous < since <= current`, with `previous` read from a JSON-file ledger (`AppMigrationStore`). A fresh install (no previous version) never migrates; a `from` version adds an origin floor.

Successful actions are recorded in the ledger and never run again. A failing action is not recorded and retries on the next launch — keep actions idempotent. `delegate` actions are listed by `set.delegated_pending(&store)` for an external executor, which reports back via `set.mark_completed(&mut store, id)`.

```rust
let set = app_migrations_registry::registry();
let mut store = AppMigrationStore::load(config_dir.join("app-migrations.json"))?;
store.seed_last_run_version(previous_hint); // only fills a fresh ledger
let run = set.run_immediate(&mut store); // executes + records local actions
let pending = set.delegated_pending(&store); // hand to the external runner
```

### Downgrade Writes

Migrations can declare a reverse direction with `back:` converters; `to_version_value` then writes any older version of the struct as JSON (`$version` tag included). Adds, copies, and pure renames are reversible for free; removes and renames with converters need an explicit `back` expression:

```rust
use hifumi::version;

#[version("0.3")]
#[derive(Debug, Clone, PartialEq)]
#[migration("0.2" => "0.3" {
    - legacy: bool { back: level < 2 },
})]
struct Config {
    name: String,
    level: i32,
}

let older: serde_json::Value = current.to_version_value("0.2")?;
```

### Forward Compatibility

`#[version("0.2", forward)]` opts a type into two-stage deserialization: data written by a **newer** version (unknown `$version`, unknown fields dropped) parses leniently — the known fields are kept — instead of being rejected. For types you cannot redefine, wrap fields or containers in [`Forward<T>`](packages/types/src/forward.rs) to bypass per value.

### Registries with Compile-Time Policies

Collect versioned types into a registry and let the compiler prove each type satisfies the policy it is registered under — a non-reversible type in `policy: backward` is a compile error, not a runtime surprise. `policy: full` requires every registered type to be both reversible and forward:

```rust
mod registry {
    hifumi::registry! {
        policy: full {
            FullDoc,
            LenientDoc,
        }
    }
}

let spec = registry::spec(); // type name, version chain, reversible, forward
```

### Baselines & Chain Compaction

`#[version("0.3", baseline = "0.2")]` marks versions below the baseline as extinct: their structs, `From` impls, and downgrade steps are no longer generated, and their JSON deserializes as an unknown variant. `hifumi compact` rewrites the source file in place to drop extinct migrations while preserving bytes elsewhere:

```bash
hifumi compact -f src/models.rs -s Config --baseline "0.2" --write
```

### Binary Wire Channel

`hifumi::wire` frames values as `b"HIFU"` + a u32 hash of `type@version` + a postcard payload of the **final** struct (no per-version enum on the wire). The macro generates a `WireCodec` impl next to every versioned struct:

```rust
let frame: Vec<u8> = hifumi::wire::to_wire(&doc, &Doc::__HIFUMI_META)?;
let doc: Doc = hifumi::wire::from_wire(&frame, &Doc::__HIFUMI_META)?;
```

## Quick start

```rust
use hifumi::version;

#[version("0.2")]
#[derive(Debug, Clone, PartialEq)]
#[migration("0.1" => "0.2" {
    + (c: i32, d: i32) => e: String { (c + d).to_string() },
    - f: f32,
})]
struct Test {
    a: i32,
    b: i32,
    c: i32,
    d: i32,
    e: String,
}
```

## Status

Shipped:

- [x] Support `specta` for TypeScript type export.
- [x] Export a forward-only TypeScript migration runner from Rust `#[version]` chains (`hifumi export-ts`).
- [x] Support `yuuka` (via serde-based interop layer).
- [x] Version field can use crate version automatically.
- [x] Generate migration code automatically from the git history.
- [x] Scaffold app-version one-time actions (`#[app_migrations]` + `#[once]`).

## Yuuka Interoperability

Hifumi provides a serde-based interop layer with [yuuka](https://github.com/celestia-island/yuuka). Since yuuka uses procedural macros (`derive_struct!`) while hifumi uses attribute macros (`#[version]`), deep integration is challenging. Instead, we provide utility functions for converting between the two formats:

```rust
use yuuka::derive_struct;
use hifumi::version;
use hifumi_e2e::yuuka_interop::{yuuka_to_hifumi_with_version, hifumi_to_yuuka};

// Define a yuuka config structure
derive_struct!(
    #[derive(serde::Serialize, serde::Deserialize)]
    pub YuukaConfig {
        name: String,
        value: i32,
    }
);

// Define a versioned hifumi structure with the same fields
#[version("0.1")]
#[derive(Debug, Clone, PartialEq)]
struct HifumiConfig {
    name: String,
    value: i32,
}

// Convert yuuka -> hifumi
let yuuka_cfg = YuukaConfig { name: "test".into(), value: 42 };
let hifumi_cfg: HifumiConfig = yuuka_to_hifumi_with_version(&yuuka_cfg, "0.1")?;

// Convert hifumi -> yuuka
let back: YuukaConfig = hifumi_to_yuuka(&hifumi_cfg)?;
```

## CLI Tool

Install the CLI tool:

```bash
cargo install hifumi
```

### Analyze struct changes

```bash
hifumi analyze -f src/models.rs -s MyStruct --from HEAD~1 --to HEAD
```

### Generate migration code

```bash
hifumi generate -f src/models.rs -s MyStruct \
  --from-version "0.1" --to-version "0.2" \
  --from-commit HEAD~1 --to-commit HEAD
```

This will output migration code like:

```rust
#[migration("0.1" => "0.2" {
    + new_field: String,
    - old_field: i32,
    renamed_from => renamed_to: bool,
})]
```

### Export a TypeScript migration runner

`hifumi export-ts` reads every `#[version]` struct in a file and emits one self-contained forward-only TypeScript runner per struct (no dependencies). `migrate(doc, from, to)` upgrades a plain JSON object along the chain; downgrades throw. Ops with Rust converters, multi-source adds, type-crossing renames, and `PathBuf`-like types are refused loudly instead of exporting a lying runner:

```bash
hifumi export-ts -f src/models.rs --out migrations.ts
```

### Compact a version chain

Drops extinct migrations below a baseline from the source file in place (see [Baselines & Chain Compaction](#baselines--chain-compaction)):

```bash
hifumi compact -f src/models.rs -s Config --baseline "0.2" --write
```

## The name

Named after **Hifumi Ajitani** (阿慈谷 ヒフミ) of [Blue Archive](https://bluearchive.jp/): the field captain of the Make-Up Work Club, the one who takes a scattered, mismatched group and walks it forward one version at a time. Carrying old data into a shape that still makes sense is the whole job here.

## License

SySL-1.0 (Synthetic Source License). See [LICENSE](./LICENSE) or the [SySL website](https://sysl.celestia.world).
