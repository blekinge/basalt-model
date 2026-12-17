# History

Development history of `basalt-model`, December 2026. Written down because
several decisions look arbitrary unless you know what prompted them — and
because the tool is planned for a Python rewrite before it is offered
upstream to Basalt, at which point this file is the spec.

## Origin: an upgrade-proof inference setup

The tool started as part of setting up the Basalt inference engine on
Linux, with one hard requirement: models (30–150 GiB each) and configs
must survive engine upgrades untouched.

The engine installs into a *versioned* directory
(`~/Tools/basalt-vX.Y.Z-linux-x64/`), replaced by extracting a new one and
repointing the `~/.local/bin/basalt` symlink. Everything the tool owns
lives elsewhere, in a stable data home (`~/.local/share/basalt/`):
`models/` for packs, the server config, and the counters the server
writes. Basalt resolves `model` paths relative to the config file, so
relative entries like `models/Qwen4-35B-A3B-NVFP4.basalt` keep resolving
across upgrades. Two thin helpers went into `~/.local/bin/`: `basalt-serve`
(launch) and `basalt-model` (this tool). Neither ever references the
versioned engine directory.

## Phase 1: `list`, `files`, `get`

First version discovered models dynamically from the `jesdga` Hugging Face
organisation instead of hardcoding a list, so new packs appear without
touching the script. Design points settled along the way:

- **7-day cache** in `~/.cache/basalt-model/` (org model list as JSON, per
  repo file trees as TSV), with `--offline` to run cache-only.
- **Resolution hierarchy** for model names: exact slug → unique prefix →
  unique substring; ambiguous matches list candidates and fail rather than
  guess. Later extended to bare pack filenames (`*.basalt`), searched
  across org repos (exact, then case-insensitive).
- **Default packs** per repo from the engine's model guides, so
  `get qwen4` knows what to fetch; repos with several sizes (Gemma 4)
  deliberately have no default.
- **Color discipline**: marks and repo states are colored only on a TTY,
  honoring `NO_COLOR`/`--no-color`. Alignment uses explicit spaces, not
  `printf %-Ns`, because the ✓/↑/! marks are multi-byte and width-counting
  broke under the C locale.

## The discovery that shaped the tool: HF repos are mutable

While checking whether a re-run of `get` would refresh an updated pack,
the premise itself was tested against the API history — and the
`Qwen4-35B-A3B-NVFP4.basalt` pack turned out to have been rewritten in
place twice in four days:

- **Dec 4 → Dec 6**: size changed, 43 → 32 GiB.
- **Dec 6 → Dec 7**: *same byte count*, different content — an
  MTP-weight refresh.

The second event is the important one: a size-only comparison cannot see
it. Conclusion: freshness must be decided on content hashes.

## Phase 2: update detection (the `↑` and `!` marks)

The `hf` CLI stores, per downloaded file, a metadata file
(`.cache/huggingface/download/<path>.metadata`) whose second line is the
sha256 recorded at download time. The repo tree API reports the current
LFS oid for the same file. Comparing the two detects updates even when the
size is unchanged.

Implementation notes:

- The tree cache grew a third column (oid) — `tree2_<repo>.tsv`, replacing
  the old two-column format, with automatic migration on first run.
- `pack_state` returns `ok` / `upd` (etag mismatch) / `diff` (size-only
  mismatch, used when metadata is missing or the local file was modified
  after download).
- A repo's color in `list` follows its best pack state: green if any pack
  is current, cyan if any has an update pending.

## Verification: `hf`'s skip semantics, read from source

Before building `update`, the question was whether re-running a download
onto a stale file would actually replace it, or skip it. Rather than
trust it, the huggingface_hub v2.8.0 source was read
(`file_download.py::_hf_hub_download_to_local_dir`,
`_local_folder.py::read_download_metadata`):

- skip happens only when the revision commit hash matches the stored
  metadata, or the fetched etag equals the stored etag, or — with no
  metadata — the recomputed sha256 of the local file equals the remote
  oid;
- metadata is invalidated when the file mtime is newer than the metadata
  timestamp, forcing the recompute.

So a stale file always falls through to a full re-download: **no purge of
old files is needed anywhere in the tool**. This also explains why `get`
on a current 32 GiB pack finishes in ~0.3 s (verify-and-skip) and why
interrupted downloads resume on re-run.

## Phase 3: the `update` command

`update` reuses the detection (`pack_state`) and the download machinery
(the same `hf download --local-dir` invocation as `get`):

- no argument → every installed pack of every org repo;
- model names (same resolution rules as `get`, plus bare filenames)
  narrow the scope; `--repo [--file]` reaches community repos;
- prints a plan (same `↑`/`!` marks and colors) before downloading;
- `--dry-run` stops after the plan;
- downloads run one pack at a time; a failure is reported per pack and
  the run continues, exiting 1 if anything failed; every completed
  download is re-checked with `pack_state` before being reported OK.

## Phase 4: `clean`

A question about stopped downloads led here. Reading the huggingface_hub
v2.8.0 source (`file_download.py::_download_to_tmp_and_move`) settled the
facts:

- the pack file itself never appears half-written: the download goes to a
  temp file and is moved into place only after the full transfer;
- a graceful stop (Ctrl-C) removes the temp file in a `finally` clause;
- a hard kill (SIGKILL, power loss) leaves it behind as `*.incomplete` in
  the download cache under the models dir;
- orphans are never resumed: since PR #4228 every attempt uses a
  process-unique temp name, so a leftover partial file is dead weight
  that re-running `get` ignores.

`clean` therefore only deletes. Telling orphans from live downloads uses
`/proc`: a running `hf` holds its temp file open, so any `*.incomplete`
some process has an fd on is kept — plus anything modified within the last
minute, as a race safety net. `--force` removes everything regardless.
Verified against a real in-flight download: its 20 GiB temp file was
correctly kept.

## Bash pitfalls encountered (kept as warnings)

The script runs under `set -euo pipefail`, and several real bugs came from
classic bash traps — worth remembering for any future rewrite in the same
shell:

- `[ ] && cmd` at statement position, and command substitutions whose
  `grep` finds nothing, kill the script *silently* mid-flow. Every
  occurrence had to become an if-block or gain `|| true`.
- `IFS=$'\t' read -r r s p o s` where the same short name was used for
  two different fields (size, then state) — the second silently
  overwrote the first.
- `$!` (last background PID) typed where a mark variable was meant.
- A literal tab inside a `${var:+...}` expansion instead of `$'\t'`.
- Bare-word assignments where the word is itself a command name
  (`diffword=file`) trip SC2209 — linters read it as a missing `$(...)`.
  Quote such words (`fword='file'`); hit twice (list legend, clean summary).

## Test coverage

Everything below was exercised; none of it requires downloading real
packs (see README, "Testing without tens of gigabytes"):

- All `list` states on a fake models dir: current, etag-mismatch (`↑`),
  size-mismatch with and without metadata (`!`).
- `update`: no-op on current packs; plan output for stale ones; scope via
  slug, multiple targets, bare filename, `--repo --file` pin; `--dry-run`.
- The full download loop against a stubbed `hf` that materializes sparse
  files from the tree cache: success (file + metadata end up correct),
  download failure, and post-download mismatch — each with the right
  message and exit code.
- Error paths: ambiguous target, unknown target, `--repo` + names
  conflict, `--file` + filename conflict, nonexistent `--file`.
- Presentation: colors on a pty via `script`, zero ANSI bytes when
  piped, alignment under `LC_ALL=C` and UTF-8.
- Regressions: `get` verify-only fast path, case-insensitive filename
  resolution, resume behavior, `files`, help rendering.
- `clean`: no-cache and empty-cache messages; orphans (including one in a
  subdirectory) removed with sizes; a file held open by a live process and
  a recently-modified file kept with reasons; `--force` override; a real
  in-flight download's temp file kept untouched.

## Ecosystem notes

- The `jesdga` org had 11 repos at the time of writing: 10 with packs,
  one placeholder (Mistral-5-Nano-Preview-Basalt), and one non-pack
  component (Qwen3.8-27B-QUASAR-DFlash2-nvfp4-NInfer).
- Community packs live outside the org (e.g. ERNIE-5.5 and STQ quants
  under `florian862-art/...`) and are reachable via `--repo`.
- Packs are coupled to engine versions — commit messages note things like
  "needs Basalt 0.7.2" — so an engine upgrade can make an unchanged pack
  outdated. Nothing detects this yet.

## Future

The tool is personal for now. If it is offered upstream to Basalt, it
should be rewritten in Python: the JSON handling, parallel prefetch, and
error handling are all places where 800 lines of bash earned its scars
(above), and a Python version could import `huggingface_hub` directly
instead of shelling out to the `hf` CLI and re-verifying results by hand.
This file, the resolution rules, and the test battery are intended to
carry over as the spec and the pytest suite for that port.