# tula — Roadmap

> **For a secondary agent picking this up cold.** Read this + `CLAUDE.md`
> (conventions) + `docs/adr/0001-tula-scope.md` (scope) + `STABILITY.md` (what a
> 1.x release may change). tula is the sovereign weight-file **codec** — not a
> store, not the importer, not a tensor lib (ADR 0001). The public surface and
> on-disk format v1 are **frozen** (ADR 0003): every 1.x MINOR below is
> **additive only** (new functions, new `TULA_ERR_*` / `TULA_DT_*` values, new
> sidecar conventions under an ADR); a layout change is v2.
>
> This file is **future work only**. What shipped is in
> [`CHANGELOG.md`](../../CHANGELOG.md), where things stand now in
> [`state.md`](state.md), and why in [`docs/adr/`](../adr/).

---

## Working agreement (read before touching code)

- **Build/test:** `make build` (link-check via `programs/smoke.cyr`), `make test`
  (globs `tests/tcyr/*.tcyr`), `make dist` (regenerate `dist/tula.cyr`).
  Cyrius pin lives in `cyrius.cyml` (`cyrius = "..."`) — the single source of truth.
- **Flat modules:** stdlib `include`s live **only** in `src/lib.cyr`; `src/*.cyr`
  domain modules are flat (no includes) so `cyrius distlib` concatenates a
  compile-clean `dist/tula.cyr`. New module → add to `src/lib.cyr` **and**
  `cyrius.cyml [lib].modules` (dependency order). The LSP will flag cross-module
  symbols as "undefined" in a standalone file — that's the flat-module pattern,
  resolved through `lib.cyr`; ignore it, the build is authoritative.
- **Definition of done, every bite:** `make test` green · `cyrius fmt <files>`
  clean (CI gate) · `cyrius lint` no `warn ` lines · `cyrius doc --check src/*.cyr`
  0 undocumented · `cyrius deny programs/smoke.cyr` clean · `make fuzz` PASS ·
  `make realmodels` and `make bigfile` PASS (CI gates, also on the
  `cross-target` runners) · `make verity` PASS or SKIP (CI's build job runs it
  on an fs-verity image) · `make dist` regenerated &
  committed (CI dist-sync gate) · CHANGELOG `[Unreleased]` updated. A speed change
  also gets a differential test against the old code and before/after
  `make bench` numbers in `docs/benchmarks.md`. A new public behaviour gets a
  cross-version byte diff showing every existing call's output is unchanged.
- **Do NOT** bump `VERSION` or `git` anything unless the maintainer asks — the
  maintainer cuts releases (bump VERSION → rename CHANGELOG `[Unreleased]` →
  `[x.y.z]` → tag). New work accretes under `[Unreleased]`.
- **`sigil` dep:** every build resolves git+tag, local and CI alike; the sigil tag
  must exist on GitHub. `path = "../sigil"` is read only in local mode
  (`CYRIUS_LOCAL=1` / `--local`), to build against a sigil working tree.
- **Cross-repo facts** (what a consumer pins, its toolchain) go stale. Read the
  other repo's `cyrius.cyml` at the moment you cite it, or leave the version out.

## Format invariants (don't break casually)

On-disk layout (all fields i64-aligned LE). Consumers depend on it; a change =
a format-version bump (`TULA_VERSION`) + reader back-compat consideration.

- **Header (64B):** `+0` magic `+8` version `+16` count `+24` manifest_off(=64)
  `+32` payload_off `+40` payload_len `+48` sig_off(0=unsigned) `+56` sig_len.
- **Entry (144B):** `+0` name[48] `+48` dtype `+56` ndim `+64` shape[8] `+128`
  data_off `+136` data_len.
- **Signature:** Ed25519 over content `[0..sig_off)`, appended at `sig_off`.
- **v1 conventions** (frozen as the layout is):
  - quantization scales as `"<name>.scale"` sidecar tensors (ADR 0002);
  - long names through the trailing `__tula.names__` table and 47-byte keys
    (ADR 0004);
  - the F32/F16/BF16 encodings and their rounding (ADR 0005);
  - file metadata through the `__tula.meta__` table, before the names table
    (ADR 0008);
  - the raw integer encodings and BOOL's 0/1 rule (ADR 0009);
  - the FP8 encodings and conversion semantics (ADR 0010), and INT4's nibble
    order, unused-nibble rule and quantization rule (ADR 0011);
  - UINT4's layout, its `.min` sidecar and Q4_1's rule (ADR 0015);
  - shard sets: a tensor-less manifest whose `tula.shards` key lists each
    shard's SHA-256, size and name (ADR 0014).

  A new convention (a reserved tensor, a naming rule) is a MINOR with its own
  ADR, and must stay readable by every older 1.x reader.

---

## How the work below is ordered

A released line takes patches only: fixes, with no new function, dtype or
convention. "Start here" can begin today, in that order. "Waiting" starts when its
gate is met (a consumer's need, a decision), not on a date. New dtype codes start at
16.

## Start here

### 1. Correct the texts on signing speed and binary size

**Wrong today.** Several files say sigil's SHA-512 runs at about 18 MB/s, so a 14 GB
checkpoint takes 25 minutes to sign and 13 to verify. sigil 3.14.0 made it several
times faster, and tula has built on sigil 3.14.10 since 1.13.1. `state.md` gives the
smoke binary as 603,872 B, most of it Unicode tables from sigil's bundle. Those are
gone too. Measured on 2026-12-22 on the reference machine (Ryzen 7 5800H, load
average under 3) with `make bench`, `make bigfile-signed` and `make build`:

| What | Text says | Measured |
|---|---:|---:|
| verify one signed file (16 MiB, and 2.36 GB) | 17–18 MB/s | 122–123 MB/s |
| sign and write 2.36 GB, with `fsync` | minutes | 39 s |
| `tula_set_open` on 8 shards of 16 MiB, 1 thread | 296 MB/s | 1,353 MB/s |
| `tula_set_open` on the same set, 8 threads | 1,156 MB/s | 8,906 MB/s |
| `tula_builder_set_shards` and signing, 8 threads | 734 MB/s | 7,144 MB/s |
| smoke binary (`CYRIUS_DCE=1`) | 603,872 B | 16,912 B |

A 14 GB checkpoint now takes about 4 minutes to sign and 2 to verify (computed from
the 2.36 GB run). Consumers size their load times from these texts, and the numbers
are the case for the next item, so they come first.

**First step.** Run the three commands once more, to have your own numbers beside
these. Then edit:

- `docs/benchmarks.md`: a new dated section naming the sigil version. Point to it from
  the table row "sigil SHA-512 (measured directly)", the paragraph "Signing and
  verifying big files is bound by sigil's SHA-512", and all of "1.11.0: shard sets"
  (four rows, and "17× faster per byte on one thread, and ~68× on eight", which is now
  about 11 and 72).
- `docs/api.md`: "about 18 MB/s today" under `tula_builder_write_file_signed`, and
  "1.2 GB/s at 8 threads here, against 17 MB/s" under the shard sets.
- `README.md`: the same pair of numbers in the 1.11.0 entry.
- `docs/development/state.md`: "~1.2 GB/s at 8 threads" in the 1.11.0 entry, the
  `make bigfile-signed` line, the "Smoke binary" paragraph, and "Next", which still
  calls both sigil issues open. sigil has closed and archived them.
- The comments on `make bigfile-signed` in `programs/bigfile.cyr` and at the top of the
  `Makefile`.
- `docs/adr/0014-shard-sets.md` and `docs/adr/0006-streaming-atomic-writes.md` are
  records, so add a dated note and leave the text. ADR 0014's decision still holds:
  SHA-256 checks the same bytes about 11 times faster than the signature does.

**Done when** no live document gives 17 to 19 MB/s as today's speed,
`docs/benchmarks.md` has the dated table, and `state.md`'s smoke size equals what
`make build` prints.

### 2. A shard set as the normal way to store a big model

**Wrong today.** Ed25519 hashes the whole file with SHA-512 on every load, on one
thread. For anukulana's converted TinyLlama (4,400,224,472 bytes) that is 44.6 s of
an 86 s load. SHA-256 of the same bytes, cut into pieces and hashed through
`_tula_hash_items`, takes 3.59 / 2.06 / 1.05 / 0.55 s on 1 / 2 / 4 / 8 threads. Both
were measured on 2026-12-22 on a busy machine, with SHA-NI; the hashing was timed
alone, without a real set of that size. A shard set (ADR 0014) already checks a model
that way: the signature covers a small manifest, and the manifest holds each shard's
SHA-256. But writing one means the caller splits the model by hand, and
`tula_set_open` always checks every shard.

**Approach.** Two additive functions. The format does not change.

- `tula_builder_write_sharded(b, dir, stem, byte_budget, sk, nthreads)`: split one
  builder on tensor boundaries, keep a tensor in the same shard as its `.scale` and
  `.min` sidecars, write the shards unsigned, then write the signed manifest with
  `tula_builder_set_shards`.
- A partial open: verify the manifest's signature, then hash and open only the
  shards the caller names. A pipeline-parallel rank reads only its own layers.

This is better than per-tensor digests, which need format v2, and better than a load
that trusts a pinned digest, which drops the signature.

**First step.** A pure planner in `src/shard.cyr`: tensor sizes and a byte budget in,
a shard number per tensor out. Test it in `tests/tcyr/` on a tensor larger than the
budget, on a tensor with a sidecar at a shard boundary, and on an empty builder.

**Decide in the ADR:**

- **Where the model's own metadata lives.** A manifest holds no tensors, and a
  shard's metadata is not merged into it. Keys such as anukulana's
  `anukulana.kind` must be repeated in the manifest, or be read from a shard after
  its digest has passed.
- **How many shards.** `_tula_hash_items` gives one shard to one thread, so a
  one-shard set gains from SHA-256 and not from threads.

**Needs, before sets become the normal form: ifran.** Its `store_add_policy` checks
the one file it is given with `tula_verify` (`_store_sigstat` in
`ifran/src/store.cyr`). Found by reading the code, not reproduced. A signed
manifest is an ordinary signed tula file with no tensors, so ifran would record
`verified`, and pass `--require-signed`, with no shard hashed or copied. ifran has to
open a manifest with `tula_set_open` or refuse it. The item is on ifran's roadmap.

**Done when:**

- every tensor read from the set is byte-identical to the single file's;
- a flipped byte, a missing shard and a shard listed twice are each refused;
- on the 4.4 GB model `tula_set_open` takes under 6 s on one thread, and under
  1.5 s on eight with the model split into at least eight shards;
- a partial open succeeds while a shard it was not asked for holds garbage, and a
  full open of the same set fails.

**Consumer:** anukulana. It can start without any of this, by putting a one-shard
set around the file it already writes (its roadmap has that item).

**Limit.** The gain depends on SHA-NI. sigil's software SHA-256 takes 0.732 ms per
64 KB, about 90 MB/s, which is no faster than its SHA-512. On such a CPU only the
threads help.

## Waiting

Each item says what it waits for and who would ask. None has a consumer today
unless one is named.

- **The remaining dtypes** (left out by ADRs 0009–0011). Waits for an importer that
  needs one; anukulana is the only importer.
  - **Zero points** (AWQ/GPTQ, `(q − z) × s`): a `.zero` sidecar of integer zero
    points beside UINT4's `.scale`. `.min` can't express them exactly, and they
    import losslessly as `I32` today (ADR 0015).
  - **5-bit codes** (Q5_0 / Q5_1), a dtype of their own. anukulana widens them to
    exact F32 today and has not asked.
  - **FP8 variants** (ADR 0010): saturating conversions (as their own helpers;
    the non-saturating ones are frozen) and the FNUZ variants (`E4M3FNUZ`,
    `E5M2FNUZ`, with their own bias and a single NaN).
  - **Unsigned 16/32/64-bit integers and element-read helpers** (ADR 0009).
  - **A 1-bit block type.** ggml has one now (`GGML_TYPE_Q1_0`, id 41), used by the
    Bonsai models. It is useful only if anukulana imports one and wants to keep it
    packed.
- **A parallel pack** (deferred by ADR 0012). INT8's per-tensor absmax needs a
  reduction across threads; the blockwise and float packs split as the unpacks do.
  Waits for a consumer whose profile shows packing.
- **A caller-owned worker pool**, reusing threads across calls. Waits for a profile
  where thread starts (~29 µs each) show up beside `tula_unpack_par`. If rosnet ever
  needs a pool, share one design instead of writing two.
- **A reflink snapshot for `tula_open_protected`.** Today it maps fs-verity files and
  copies anything else (ADR 0013). `FICLONE` into a nameless file in the same
  directory on btrfs/XFS, and `clonefile` on APFS, would be mapped and validated like
  the verity case, with no copy. Waits for a consumer whose files live on such a
  filesystem, and a CI volume to test it on. Neither this machine nor CI has one
  today.
- **Size caps.** `TULA_READ_MAX_BYTES` is 1 TiB. STABILITY allows raising it in a
  MINOR. Waits for a real model that needs it (about 500B parameters in BF16).
- **Locked deps.** Under git-first resolution `cyrius.lock` is reproducible, so it
  could be committed and CI could run `cyrius deps --locked`. Waits for the
  maintainer's decision; the file is gitignored today.
- **An x86_64 macOS CI leg.** Waits for GitHub's hosted Intel runners to be
  practical. The aarch64 Linux and arm64 macOS legs are hard gates.
- **Two CI confirmations.** That the fs-verity step runs instead of printing SKIP,
  and what `make realmodels` costs on the native arm64 runner for the sharded 70B
  set. Waits for someone to read the logs of a CI run; put the results in
  `state.md`.

## Looked at and not worth it

- **OpenSSF model signing as tula's signature** (looked at 2026-12-22). Its reference
  tool signs only with P-256, P-384 and P-521 keys and has no Ed25519 path. The form
  found on published models is keyless, which needs a Sigstore certificate, a
  transparency log and an online identity. Checking a publisher's signature on a
  downloaded model would be the importer's or the store's job, not the codec's.
  Open it again if the tool accepts Ed25519 keys, or if a consumer must verify such
  a signature. Sources: the
  [specification](https://raw.githubusercontent.com/ossf/model-signing-spec/main/README.md),
  the tool's
  [key code](https://github.com/sigstore/model-transparency/blob/main/src/model_signing/_signing/sign_ec_key.py),
  and a
  [published signature](https://huggingface.co/ibm-granite/granite-4.0-350m/resolve/main/model.sig).
- **Storage for MXFP4, NVFP4 and FP8 blocks.** They ship mostly on very large
  mixture-of-experts models that no consumer can load.
- **Storage for IQ1, IQ2 and IQ3 codes.** Their grids exist only as tables inside
  ggml, with no specification to implement from.
- **A Merkle tree inside one file.** A shard set gives the same partial and parallel
  check, in format v1.
- **A dtype for every new safetensors one.** safetensors added FP4 and FP6 codes in
  0.6.0 and FNUZ in 0.8.0 ([releases](https://github.com/huggingface/safetensors/releases)).
  tula adds a dtype when an importer has a file that needs it.
- **Two asks to sigil, both done upstream:** a faster SHA-512, and a bundle without
  the Unicode tables. What remains is the first item above.

## v2 — potential items

A format v2 (`TULA_VERSION = 2`) is one coordinated, announced bump for every
consumer (STABILITY.md), and only for what 1.x can't carry. v2 readers keep
reading v1. Candidates, each to be argued in an ADR before it's planned:

- **Per-tensor digests under the signature**: sign the header, manifest and a
  table of per-tensor hashes instead of the whole payload, so a reader verifies
  only the tensors it touches. A shard set already signs a small manifest and
  checks its shards in parallel, and the partial open above needs no v2 either. So
  this would only add a check finer than one shard, and no consumer needs that today.
- **Variable-length names in the manifest**, retiring the names table, but only
  if ADR 0004's table proves insufficient in practice.
- **Richer entries**: more than 8 dims, and per-tensor attributes (quantization
  scheme, block size, scale dtype) as fields instead of naming conventions
  (ADR 0002 sidecars).
- **Configurable payload alignment** (e.g. 64 B or 4 KiB, recorded in the
  header) for SIMD loads and direct-to-device / `O_DIRECT` reads. v1 aligns to 8.
- **A sorted manifest as an invariant**, so lookup is O(log n) with no index to
  build (ADR 0007 considered it and rejected it for v1).
- **First-class structures for today's conventions**: the names table, the
  metadata table (1.6) and scale sidecars become format fields rather than
  reserved tensors.

---

## Gates / relations

- **CPU-only, no GPU.** `sigil` is the one external (sovereign) dep.
- **Consumers:** `anukulana` and `ifran` pull `dist/tula.cyr` via `[deps.tula]`
  today. The control-plane checkpoint store is planned, and so is the model-load seam
  (hoosh holds it for now; murti is only its reserved name). `rupantara` does not use
  tula.
  Keep the format stable for them; v2 is a coordinated event.
- **The real-weights gate** is anukulana's: its `gpt2-tula` demo imports the
  real GPT-2 checkpoint, NF4-quantizes it, saves a signed tula file, reloads it
  and checks the result bit for bit, in its own CI. tula's CI can't run it
  without depending on its consumer, so `make realmodels` covers tula's side.
- **Cross-repo asks** (not tula code):
  - **Consumers** move onto the newer calls, as `examples/consumer.cyr` shows. On
    2026-12-22 anukulana used checked adds, strict reads, streamed writes, metadata
    and UINT4. Neither consumer used the long-name adds, the index,
    `tula_unpack_par`, `tula_open_protected` or shard sets.
  - **ifran** opens a shard manifest with `tula_set_open`, or refuses it (see the
    shard-set item).
- **Ecosystem context:** the AGNOS planning docs `type3-weight-import.md`
  (gap #1) + `software-port-path.md` (Tier A). tula is gap #1's format codec.

## Small corrections to make

- `README.md`, "Consumers (planned)": it lists `rupantara` and `anukulana` as planned.
  `anukulana` and `ifran` use tula today; `rupantara` never did. `STABILITY.md`
  ("Format-version changes are coordinated") and a comment in `cyrius.cyml` list
  `rupantara` too, and both leave out `ifran`.
- `docs/development/state.md`, "Version": it opens with "1.0.0 — API frozen". The
  release is 1.13.1; keep the freeze date as history.
- `docs/development/state.md`, "Next": it lists this roadmap by old release lines
  (1.12.x to 1.14.x). Point to "Start here" instead.
- `docs/adr/0015-uint4-with-min-sidecar.md` points to "roadmap 1.13.x" for a parallel
  form. That shipped as `tula_uint4_unpack_par` (ADR 0016); add a dated note.
