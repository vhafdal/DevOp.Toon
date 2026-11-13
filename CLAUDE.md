@AGENTS.md

# Claude Code notes

`AGENTS.md` (imported above) is the canonical guide. This file adds only what is specific to Claude Code.

## Subagents (`.claude/agents/`)

- `toon-scout` — read-only search: "where is X", "does a test for Y exist", how an option or
  protocol version flows through encode and decode. Use it instead of a general-purpose agent.
- `toon-build` — one focused `dotnet build` or filtered `dotnet test`; returns the verdict, not the log.
- `toon-reviewer` — adversarial review of a finished change before merge (wire-format
  regressions, silent data loss in round trips, unverified claims). Never edits.

## Context economy

Send build and test output to a file under the ignored `artifacts/` directory and grep it
(`error|Passed!|Failed!`) instead of reading whole logs. Build or test the one project you changed.

## Architecture map (`src/DevOp.Toon/Internal/`)

Encode (`Internal/Encode/`):
- `NativeNormalize` — reflects CLR values into `NativeNode` trees (`NativeNodes`), honouring
  `ToonPropertyNameAttribute`; caches property metadata.
- `ClrEncodePlan` (`ClrEncodePlanCache`, `ClrObjectPlan`) — cached per-type plans; `ClrObjectArrayFastEncoder`
  uses them for the uniform object-array fast path.
- `NativeEncoders` (with `NativePrimitives`, `NativeFolding`) — v3/legacy writer for primitives, objects, arrays, key folding.
- `V4Encoder`, `V4ClrEncoder` — official 4.x and custom 4.4 writers for nodes and CLR objects.
- `LineWriter`, `CompactBufferWriter` — output writers; `ByteSequenceText` — byte-array text forms;
  `ResolvedEncodeOptions` — the immutable resolved form of `ToonEncodeOptions`.

Decode (`Internal/Decode/`):
- `Scanner` (`ScanResult`, `LineCursor`) — splits text into parsed lines.
- `Parser` (`ArrayHeaderInfo`, `ArrayHeaderParseResult`) — headers, keys and values for v3/legacy.
- `NativeDecoders` — builds the node tree; `NativePathExpansion` — dotted-key path expansion.
- `TypedDecoder`, `DirectMaterializer`, `NativeTypedMaterializer` — typed CLR materialization.
- `V4Decoder`, `V4SourceLine`, `V4Materialization`, `V4ProtocolDetector` — 4.x decoding,
  typed materialization and `Auto` version detection.
- `Validation` (`ResolvedDecodeOptions`) — structural and strict-mode checks.

Shared (`Internal/Shared/`): `FloatUtils`, `NumericUtils`, `LiteralUtils`, `StringUtils`,
`JsonTextConverter`, `ToonNodeConverter`, `ValidationShared`.

```bash
./specgen.sh   # Linux/macOS
./specgen.ps1  # Windows
```

### Local Cross-Repo Development

Debug builds swap NuGet references for local project references via env vars:

| Variable | Points to |
|---|---|
| `DEVOP_TOON_CORE_CSPROJ` | `DevOp.Toon.Core/DevOp.Toon.Core.csproj` |

Set the variable before running `dotnet build -c Debug`. Release builds always use NuGet.

## Architecture

### Public API (`src/DevOp.Toon/`)

- `ToonEncoder` — static entry point; uses `ToonEncodeOptions`. Default options: columnar layout, comma delimiter, key folding off, nulls/empties ignored.
- `ToonDecoder` — static entry point; uses `ToonDecodeOptions`.
- `ToonService` / `IToonService` — wraps both encoders with shared `ToonServiceOptions`; registered via `AddToon(...)` DI extension.
- `ToonNode` — the untyped node graph returned by schema-free decoding.
- `Options/` — `ToonEncodeOptions`, `ToonDecodeOptions`, `ToonServiceOptions`.

### Internal Encoding Pipeline (`Internal/Encode/`)

1. `NativeNormalize` — reflects CLR types, applies `ToonPropertyNameAttribute`, caches property metadata.
2. `ClrEncodePlanCache` / `ClrEncodePlan` — builds and caches per-type reflection plans for the columnar fast path. Returns `null` for non-plain-object types.
3. `NativeEncoders` — writes primitives and collections.
4. `NativeNodes` — encodes `ToonNode` graphs.
5. `LineWriter` / `CompactBufferWriter` — output writers for indented and compact modes.
6. `ClrObjectArrayFastEncoder` — fast path for uniform object arrays using the cached plan.

### Internal Decoding Pipeline (`Internal/Decode/`)

1. `Scanner` — tokenizes raw TOON text into lines/tokens.
2. `Parser` — produces `ArrayHeaderInfo` / `ArrayHeaderParseResult` and drives the decode tree.
3. `TypedDecoder` — reconstructs strongly typed CLR objects.
4. `NativeDecoders` — converts individual TOON tokens to BCL types.
5. `NativeTypedMaterializer` / `DirectMaterializer` — materialize nodes into typed instances.
6. `NativePathExpansion` — expands dot-notation and bracket-notation path keys.
7. `Validation` — enforces structural rules during decode.

### Shared Utilities (`Internal/Shared/`)

`FloatUtils`, `NumericUtils`, `LiteralUtils`, `StringUtils`, `JsonTextConverter`, `ToonNodeConverter`, `ValidationShared`.

### Test Host (`src/DevOp.Toon.API.TestHost/`)

Minimal ASP.NET Core host for integration and profiling scenarios. Not shipped as a package.

### Test Layout (`tests/DevOp.Toon.Tests/`)

- `ManualTests/` — hand-written tests for regressions, options, service integration, and BCL scalar round-trips.
- `GeneratedTests/Encode/` — spec-derived encode fixtures: `Primitives`, `Objects`, `ArraysPrimitive`, `ArraysTabular`, `ArraysNested`, `ArraysObjects`, `KeyFolding`, `Delimiters`, `Whitespace`, `LegacyEncodeOptions`.
- `GeneratedTests/Decode/` — spec-derived decode fixtures: matching categories plus `PathExpansion`, `ValidationErrors`, `IndentationErrors`, `RootForm`, `BlankLines`, `Numbers`.

Coverage target: 85%+ line coverage on `DevOp.Toon`.

### Target Frameworks

Library targets `netstandard2.0`, `net8.0`, `net9.0`, `net10.0`. Tests run on `net8.0;net9.0;net10.0` in CI; locally also `net481` on Windows. Controlled by `Directory.Build.props`.

## Before Committing

Follow the full workflow defined in `AGENTS.md`.

### Key Responsibilities

- Inspect staged changes before committing (`git diff --staged`)
- Identify whether any **packable projects** (`.csproj` with `PackageId`) are affected
- Update `PackageReleaseNotes` in all relevant projects **if the change impacts package consumers**
- Keep release notes aligned with the actual change (no vague or invented entries)
- Stage updated `.csproj` files before committing

### Commit Message

- Use **Conventional Commit format** (`feat:`, `fix:`, `perf:`, `docs:`, etc.)
- Always reflect the **intent of the change**, not just modified files
- Include a **descriptive body** for non-trivial changes
- Base the message strictly on the staged diff

### DevOp.Toon Specific

- If encode/decode behavior changes:
  - Run `./specgen.sh`
  - Stage any regenerated tests or artifacts

### Signing

- Assembly signing uses `DevOp.snk`
- Do not modify or replace this file
---

## TOON workspace context

*Moved here on 2026-09-07 from `~/Projects/CLAUDE.md`, which sat one directory above every repo in
`~/Projects` and was therefore auto-loaded into all 21 of them — including the 16 with nothing to do with
TOON (mail, nexus, devop-shared…), each paying ~1,200 tokens of it on every session. It belongs in the
TOON repos and now lives in each of the four.*

This repository is one of four related .NET repositories for **TOON** (Token-Oriented Object Notation),
a token-efficient alternative to JSON. They form a dependency chain:

```
DevOp.Toon.Core  →  DevOp.Toon  →  DevOp.Toon.API
DevOp.Toon.Core  +  DevOp.Toon  →  DevOp.Toon.Client
```

- **`DevOp.Toon.Core`** — Lightweight contracts package: `ToonPropertyNameAttribute`, shared enums (`ToonDelimiter`, `ToonKeyFolding`, `ToonPathExpansion`, `ToonObjectArrayLayout`). Targets `netstandard2.0`, `net8.0`, `net9.0`, `net10.0`.
- **`DevOp.Toon`** — Core runtime: `ToonEncoder`, `ToonDecoder`, `ToonService`/`IToonService`, DI registration via `AddToon(...)`, JSON interop. Targets the same frameworks.
- **`DevOp.Toon.API`** — ASP.NET Core MVC input/output formatters for `text/toon` and `application/toon` media types. Targets `net8.0` and `net10.0`.
- **`DevOp.Toon.Client`** — Typed HTTP client: `IToonClient`, `ToonClientOptions`, `AddToonClient(...)`. Calls TOON-first APIs with automatic TOON encoding, TOON/JSON response negotiation, and per-request `X-Toon-Option-*` override headers. Targets `netstandard2.0`, `net8.0`, `net9.0`, `net10.0`.

### Local cross-repo development (Debug builds)

Debug builds can substitute NuGet packages with local project references using environment variables:

| Variable | Points to |
|---|---|
| `DEVOP_TOON_CORE_CSPROJ` | `DevOp.Toon.Core/DevOp.Toon.Core.csproj` |
| `DEVOP_TOON_CSPROJ` | `DevOp.Toon/src/DevOp.Toon/DevOp.Toon.csproj` |
| `DEVOP_TOON_API_CSPROJ` | `DevOp.Toon.API/src/DevOp.Toon.API/DevOp.Toon.API.csproj` |

Set the relevant env vars before `dotnet build -c Debug`. Release builds always use NuGet. Do not
hardcode paths. Note these are commonly left exported in a shell; they are inert in repos that do not
reference the TOON packages, so their presence says nothing about the current build.

### Documentation

Maintain project and process documentation in Markdown files inside the repositories:
- package-facing setup in `README.md`
- deeper notes in `Documentation/`
- DocMost-ready page trees and copy in `Documentation/DocMost/` where present

Do not update Confluence as part of normal work. If a documentation change should also appear on the
DocMost site, update the Markdown source first and call out the pages or spaces that need manual syncing.
