# basalt-model

`basalt-model` is a single-file bash CLI for fetching and managing model
packs for [Basalt](https://basaltllm.com), a local inference engine for
large language models.

Basalt runs `.basalt` model packs — quantized weight files of tens to
hundreds of gigabytes — published as Hugging Face repos. This tool
discovers them live from the
[jesdga](https://huggingface.co/jesdga) organisation, downloads them into
a stable local data home, and keeps them current when they change
upstream:

```console
$ basalt-model list
...
qwen4-35b-a3b                                    Qwen4-35B-A3B-Basalt
       57.6GiB  Qwen4-35B-A3B-MXFP8.basalt
✓      32.0GiB  Qwen4-35B-A3B-NVFP4.basalt
...

$ basalt-model get qwen4      # download a model's default pack
$ basalt-model update         # refresh installed packs changed upstream
```

The five commands (`basalt-model --help` for full usage):

| Command | What it does |
|---|---|
| `list` | every org model with pack sizes (repos carrying no `.basalt` files are hidden); installed packs marked ✓ current, ↑ update available, ! size differs |
| `files <model>` | the `.basalt` files in one repo, with sizes |
| `get <model>` | download a pack — by slug, bare filename, `--file`, or `--repo` for community packs |
| `update` | re-download every installed pack whose content changed on Hugging Face |
| `clean` | remove orphaned partial-download files left by hard-killed downloads; files an active download holds are kept (`--force` to override) |

Packs land in `~/.local/share/basalt/models/` (override with
`BASALT_MODELS_DIR`). Basalt's server config refers to them with relative
paths — `models/...` — which keep resolving across engine upgrades; see
[Relationship to the Basalt engine](#relationship-to-the-basalt-engine).
The tool itself runs on bash 5+ with `curl`, `jq`, and the `hf` CLI
([dependencies](#dependencies)).

The rest of this README covers the parts that are *not* obvious from the
tool itself: how freshness is really decided, why nothing is ever deleted
before a re-download, and how to test all of it without moving tens of
gigabytes.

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

## Partial downloads and `clean`

An interrupted download never leaves a half-written pack: `hf` writes to a
temp file and moves it into `models/` only after the full transfer, so the
pack either appears complete or not at all. What *can* survive an
interruption is the temp file itself — a graceful Ctrl-C removes it, but a
hard kill (SIGKILL, power loss) leaves a `*.incomplete` orphan in the
download cache under `models/.cache/`.

Those orphans are never resumed: every download attempt uses a
process-unique temp name (huggingface_hub PR #4228), so a leftover partial
file is pure dead weight that re-running `get` ignores. `basalt-model
clean` removes them, reporting the bytes freed. It never touches a file a
running download holds open — it checks `/proc` for open fds on each
candidate, with a one-minute recency net as a second safety net — and
`--force` overrides that protection.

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