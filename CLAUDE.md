# CLAUDE.md — lightspeed-astro

This file provides guidance for AI assistants working in this repository.

## Project Overview

`lightspeed-astro` is a Rust library (crate) that implements the **Lightspeed protocol** for astronomical device communication. It wraps auto-generated Protocol Buffer (gRPC) code from a git submodule and adds a custom property-management layer with permission controls and JSON serialization.

- **Crate name:** `lightspeed_astro` (note: underscore in lib name, hyphen in package name)
- **Version:** 0.8.1
- **Edition:** Rust 2021
- **License:** MIT
- **Upstream protocol repo:** https://github.com/devDucks/lightspeed/

## Repository Structure

```
lightspeed-astro/
├── Cargo.toml          # Package manifest, dependencies
├── build.rs            # Build script: compiles .proto files via tonic-build
├── README.md           # Brief project description
├── CLAUDE.md           # This file
├── .gitmodules         # Git submodule config pointing to the lightspeed protocol repo
└── src/
    ├── lib.rs          # Main library: module declarations + properties module
    └── lightspeed/     # Git submodule — contains .proto files (may be empty if not initialized)
        └── protocol/
            ├── server.proto
            └── devices/
                └── device.proto
```

## Tech Stack

| Concern | Tool |
|---|---|
| Language | Rust 2021 edition |
| gRPC framework | `tonic` 0.9 |
| Protobuf runtime | `prost` 0.11 + `protobuf` 3.1 |
| Serialization | `serde` 1.0 + `serde_json` 1.0 |
| Build-time proto codegen | `tonic-build` 0.9 + `protoc-bin-vendored` 3 |
| Testing | Rust built-in `#[test]` |

## Build System

### Build Script (`build.rs`)

The build script uses `tonic-build` to compile `.proto` files into Rust code at build time:

- **Client code generation is disabled** (`build_client(false)`) — this crate is server/library-only.
- A file descriptor set is written to `$OUT_DIR/lightspeed.bin` for runtime reflection.
- Proto sources compiled:
  - `src/lightspeed/protocol/server.proto`
  - `src/lightspeed/protocol/devices/device.proto`
- Proto include root: `src/lightspeed/`

### Git Submodule

The `.proto` files live in the `src/lightspeed/` git submodule (upstream: `devDucks/lightspeed`). If the submodule is empty, the build will fail. Always initialize it before building:

```bash
git submodule update --init --recursive
```

### Common Commands

```bash
# Build the library
cargo build

# Run all tests
cargo test

# Build with release optimizations
cargo build --release

# Check without building artifacts
cargo check

# Run clippy lints
cargo clippy

# Format code
cargo fmt

# Format check (CI-style)
cargo fmt -- --check
```

## Module Structure

All modules in `src/lib.rs` except `properties` are **auto-generated** from `.proto` files and included via `include!` macros pointing into `$OUT_DIR`. Do not edit generated code directly.

| Module | Source | Description |
|---|---|---|
| `props` | auto-generated | Protocol Buffer property messages |
| `devices` | auto-generated | Device-related messages |
| `devices::actions` | auto-generated | Device action messages |
| `request` | auto-generated | gRPC request message types |
| `response` | auto-generated | gRPC response message types |
| `server` | auto-generated | gRPC server definitions |
| `proto` | auto-generated | Binary file descriptor set (`FD_DESCRIPTOR_SET`) for runtime reflection |
| `properties` | `src/lib.rs` (hand-written) | Custom property types with permissions and serialization |

## The `properties` Module

This is the only hand-written module. It provides type-safe device property wrappers.

### Key Types

**`Permission` (enum)**
```rust
pub enum Permission {
    ReadOnly = 0,
    ReadWrite,
}
```
Serializes/deserializes as string variants (`"ReadOnly"`, `"ReadWrite"`).

**`PermissionError` (enum)**
```rust
pub enum PermissionError {
    CannotUpdateReadOnlyProp,
}
```
Returned when attempting to write a `ReadOnly` property.

**`Property<T>` (generic struct)**
```rust
pub struct Property<T> {
    val: T,             // serialized as "value"
    permission: Permission,
    range: Option<Range<T>>,  // optional min/max bounds
}
```
- `Property::new(value, permission, range: Option<(T, T)>)` — constructor
- `Property::value() -> &T` — read current value
- `Property::update(value: T) -> Result<(), PermissionError>` — write value (respects permission)

`Range<T>` is private; pass range as `Some((min, max))` to the constructor.

**`BoolProperty` (struct)**
```rust
pub struct BoolProperty {
    value: bool,
    permission: Permission,
}
```
- `BoolProperty::new(value, permission)` — constructor
- `BoolProperty::update() -> Result<(), PermissionError>` — **toggles** the boolean (no value argument)

### JSON Serialization

Properties serialize to JSON via serde. Examples:

```json
// Property<i32> without range
{"value":5,"permission":"ReadOnly","range":null}

// Property<i32> with range
{"value":5,"permission":"ReadOnly","range":{"min":1,"max":100}}

// BoolProperty
{"value":true,"permission":"ReadOnly"}
```

Note: `Property` uses `#[serde(deny_unknown_fields)]` and renames `val` to `"value"` in JSON.

## Code Conventions

### Naming
- **Types/Enums:** `PascalCase` (e.g., `Permission`, `BoolProperty`, `Property`)
- **Functions/methods/fields:** `snake_case` (e.g., `new()`, `update()`, `val`, `permission`)
- **Modules:** `snake_case` (e.g., `properties`, `unit_tests`, `serialization_tests`)

### Derive Macros
Types consistently derive a full set of traits:
```rust
#[derive(Clone, Copy, Debug, Deserialize, Eq, Hash, Ord, PartialEq, PartialOrd, Serialize)]
```
Add all applicable derives when creating new types, to match codebase consistency.

### Error Handling
- Internal errors use custom enums (e.g., `PermissionError`)
- Methods that can fail return `Result<T, PermissionError>`
- Build script uses `Box<dyn std::error::Error>` for build-time errors

### Constructor Pattern
All types use an explicit `new()` constructor rather than struct literals from the outside (fields are private or the struct is non-exhaustive in intent).

## Testing

Tests are colocated in `src/lib.rs` inside the `properties` module using `#[cfg(test)]`. There are two submodules:

- `unit_tests` — Tests permission enforcement, initialization, and value access
- `serialization_tests` — Tests JSON serialization output using `serde_json::to_string`

### Test Conventions
- Tests returning `Result<(), String>` use `Ok(())` / `Err(String::from("..."))` for assertions about expected failure paths
- Simple value assertions use `assert_eq!`
- Test names follow `test_<type>_<scenario>` naming pattern
- Tests access private fields directly (they live inside the module)

```bash
# Run only unit tests
cargo test unit_tests

# Run only serialization tests
cargo test serialization_tests

# Run a specific test
cargo test test_bool_prop_initialization
```

## Development Workflow

### Versioning
The project follows semantic versioning. The version is in `Cargo.toml`. When preparing a release:
1. Update `version` in `Cargo.toml`
2. Update the `src/lightspeed` submodule if the protocol changed (`git submodule update --remote`)
3. Commit with a message like `Prepare for release x.y.z`

### Submodule Updates
When the upstream lightspeed protocol changes:
```bash
git submodule update --remote src/lightspeed
git add src/lightspeed
git commit -m "Pull lightspeed submodule"
```

### Adding New Property Types
When adding a new property type to the `properties` module:
1. Model it similarly to `Property<T>` or `BoolProperty`
2. Derive the full set of traits: `Clone, Copy, Debug, Deserialize, Eq, Hash, Ord, PartialEq, PartialOrd, Serialize`
3. Implement `new()`, `value()`, and `update()` methods with permission checking
4. Add both unit tests and serialization tests in `#[cfg(test)]` submodules

### Modifying Proto Files
The `.proto` files are managed in the upstream `src/lightspeed` submodule. To make protocol changes:
1. Make changes in the submodule repository
2. Update the submodule reference here
3. Rebuild to regenerate Rust code (`cargo build`)

## Important Constraints

- **Do not edit auto-generated code** in the `include!` blocks — regenerate it by running `cargo build` after updating `.proto` files.
- **Do not generate client code** — `build_client(false)` is intentional; this crate is a server/library.
- **The `src/lightspeed/` directory must be populated** before building. Run `git submodule update --init --recursive` if it appears empty.
- **No CI/CD is currently configured** in this repository. Tests must be run locally with `cargo test`.
