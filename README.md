# basalt-model

A single-file bash CLI for downloading and keeping [Basalt](https://github.com/blekinge)
model packs current from Hugging Face. Run `basalt-model --help` for usage;
this README covers the parts that are *not* obvious from the tool itself.

## The problem it solves

Hugging Face repos are mutable: a pack can be replaced in place without
changing its name — or even its size. This is not hypothetical. The
`jesdga/Qwen4-35B-A3B-Basalt` repo's NVFP4 pack was rewritten twice within
four days in December 2026:

- Dec 4 → Dec 6: the file changed size (43 → 32 GiB)
- Dec 6 → Dec 7: the file changed content with the *same byte count* (an
  MTP-weight refresh)

A tool that treats "file exists locally" as "up to date" would silently
serve stale weights in both cases. `basalt-model` therefore tracks
*content hashes*, not filenames or sizes.

## How freshness detection works

Three pieces fit together:

1. **What HF says now.** The repo tree API
   (`https://huggingface.co/api/models/<repo>/tree/main`) reports each
   file's size and, for LFS files, its current `lfs.oid` — the sha256 of
   the content. Results are cached 7 days in `~/.cache/basalt-model/` as
   three-column TSVs (`size<TAB>path<TAB>oid`); `--offline` uses the cache
   without network access.

2. **What was downloaded.** The `hf` CLI writes per-file metadata at
   download time to
   `<models-dir>/.cache/huggingface/download/<path>.metadata` — three
   lines: commit sha (40 hex), etag (64 hex; the sha256 for LFS files),
   and a unix timestamp.

3. **The comparison** (`pack_state` in the script): stored etag vs the
   repo's current LFS oid.
   - equal → `✓` current
   - different → `↑` update available (this catches same-size rewrites)
   - no metadata (e.g. a file placed there by hand) → size-only fallback:
     matching size → `✓`, otherwise `!` size differs

`list` shows these marks per pack; the repo's own color follows its best
pack state (green if any pack is current, cyan if any has an update).

## Why `update` never deletes anything first

`basalt-model update` re-runs the same `hf download --local-dir` that
`get` uses, with no purge of the stale file. That is safe because of the
`hf` CLI's skip semantics, verified against the huggingface_hub v2.8.0
source (`file_download.py::_hf_hub_download_to_local_dir`,
`_local_folder.py::read_download_metadata`):

- the download is skipped only when the stored etag matches the remote
  one, or — when metadata is missing — when the *recomputed* sha256 of
  the local file matches the remote oid;
- metadata is invalidated when the file's mtime is newer than the
  metadata timestamp, which forces the hash recompute.

So a stale local file always falls through to a full re-download, and a
current file is verified in a fraction of a second. Each refreshed pack
is re-checked after the download (`pack_state` again) before being
reported as done.

## Relationship to the Basalt engine

The Basalt engine installs into a *versioned* directory
(`~/Tools/basalt-vX.Y.Z-linux-x64/`), but model packs are huge and must
survive upgrades. This tool keeps everything in a stable data home:

```
~/.local/share/basalt/          BASALT_DATA_HOME
├── models/                     BASALT_MODELS_DIR — the packs
├── basalt-config.json          server config (paths are relative)
└── ...                         counters, capped variants
```

Basalt resolves `model` paths *relative to the config file*, so entries
like `models/Qwen4-35B-A3B-NVFP4.basalt` keep resolving no matter which
engine version is installed. After a download the tool prints the config
entry to paste. Nothing in this script references the versioned engine
directory; an upgrade is just "extract the new engine, repoint the
`basalt` symlink".

## Dependencies

- bash 5+, `curl`, `jq`
- the `hf` CLI (huggingface-hub ≥ 2.8); if `hf` is not on PATH the script
  falls back to `uv tool run --from huggingface-hub hf`

## Resolution rules (shared by `get` and `update`)

- A model name is matched against the org's repo slugs: exact match →
  unique prefix → unique substring. Ambiguous matches list the candidates
  and fail rather than guess.
- A bare `*.basalt` filename is searched across every org repo (exact,
  then case-insensitive) to find its repo.
- `--repo owner/name` reaches repos outside the default org — that is how
  community packs (e.g. ERNIE-5.5, STQ quants) are handled.
- `update` accepts the same selections, plus `--file` to pin a single
  pack inside a `--repo`, and `--dry-run` to print the plan only.

## Testing without downloading tens of gigabytes

The script was developed against a simulated environment; the same
techniques work for anyone modifying it:

- Point `BASALT_MODELS_DIR` at a fake directory and hand-craft
  `.cache/huggingface/download/<file>.metadata` files (a wrong 64-hex
  second line → `↑`; right etag but wrong file size → `!`) to exercise
  every state offline.
- Put a stub `hf` earlier on PATH that materializes a sparse file at the
  size/oid recorded in the tree cache and writes matching metadata —
  this tests the full `update` download loop without moving bytes.
- Colors are only emitted on a TTY: verify with `script -qec '<cmd>'
  /dev/null`, and verify the piped output contains zero ANSI bytes.
- Alignment uses explicit spaces rather than `printf %-Ns` because the
  ✓/↑/! marks are multi-byte; check under both `LC_ALL=C` and UTF-8.

## Known limitations

- **Engine-version coupling is not detected.** Packs are built against
  specific engine releases (their HF commit messages say things like
  "needs Basalt 0.7.2"). An engine upgrade can make an unchanged pack
  outdated; this tool cannot see that yet.
- The default-org list is hardcoded to `jesdga`; everything outside it is
  reachable but never auto-scanned.

See [HISTORY.md](HISTORY.md) for how the tool evolved and the decisions
behind it.