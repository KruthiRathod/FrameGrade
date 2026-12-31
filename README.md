# FrameGrade v0.1.0

Read-only color metadata inspection and .cube LUT integrity checks. It reports what FFprobe actually exposes and flags missing/inconsistent values; it never guesses missing input color spaces, applies LUTs, transforms pixels, changes tags, or writes to source media.

## Run

Python 3.10+; install FFmpeg/ffprobe for the media inspector. The .cube checker has no extra runtime dependencies. From the source directory:

```sh
python -m framegrade --version
python -m framegrade media "/media/clip.mov"
python -m framegrade media "/media/clip.mov" --json "/reports/clip.json" --csv "/reports/clip.csv"
python -m framegrade cube "/luts/look.cube"
python -m framegrade cube "/luts/look.cube" --expected-sha256 SHA256_FROM_TRUSTED_SOURCE
```

Windows example:

```powershell
py -m framegrade media "D:\Footage\clip.mov" --json "D:\Reports\clip.json"
py -m framegrade cube "D:\LUTs\look.cube"
```

Optional `--ffprobe` selects a trusted installed FFprobe binary. `--sample-packets 0` turns frame sampling off; default samples initial 32 packets (max 500). `--timeout` bounds each probe invocation, default 60 seconds. JSON printed to stdout; optional JSON/CSV outputs never replace existing files. Choose distinct output paths and existing output parent folders.

- 0: LUT passes structural/checksum checks; or media has no flagged issues.
- 2: LUT invalid or media requires review (missing/inconsistent/advisory fields or source changed).
- 1: fatal input/probe/output error. 130: interrupted.

## Media inspection

Per video stream:

- Color matrix, transfer, primaries and range; unknown or unspecified tag values become null and are reported as missing.
- Pixel format, codec, dimensions and explicit reported raw/coded sample depths when present; pixel-format component depths are drawn from FFprobe's pixel-format descriptors, never guessed from format names. Bits per pixel differs from bits per component.
- PQ/HLG transfer signaling, reported stream/initial-frame HDR-associated side data (mastering display, content light, HDR dynamic, Dolby Vision etc.), reported stream/container tags.
- Explicit known stream/frame value disagreements, conflicting sampled values and selected metadata advisories. Advisories are review hints, not proof that an image is wrong.

This does not measure actual colorimetry, validate mastering displays, inspect every decoded frame, guarantee HDR delivery, verify file bit integrity, recommend a particular grade, or perform a conversion. Absence of side data in a bounded initial packet sample is not proof of absence in the entire stream.

Regular local file inputs only. File protocol and common media/container demuxers are allowlisted; playlists, network protocols and unsupported demuxers are not processed. Source paths with symlinks/reparse points are refused. Use trusted media and an up-to-date FFmpeg; this is not a hostile-file sandbox. Source size/timestamps/identity are checked before and after inspection but a concurrently modified source is not an atomic snapshot.

## LUT inspection

Supports text UTF-8 .cube 1D (size 2–65,536), 3D (size 2–256), combined shaper+3D where all size/domain headers precede the 1D then 3D sample rows, TITLE, DOMAIN_MIN/MAX and per-LUT INPUT_RANGE. Comments and blank lines are allowed; strict numeric triples; non-finite values, unknown/duplicate directives, ambiguous mixed domain conventions, invalid domains and row-count mismatches are flagged. Numeric outputs beyond 0–1 are counted but not assumed invalid.

Computes full-file SHA-256 and optionally verifies against a separately trusted checksum. It can only establish structural integrity and hash agreement, not that the LUT's mathematical mapping, color science, licensing or subjective look are correct. An interleaved/nonstandard .cube flavor may be reported as unsupported rather than guessed.

Output files use no-clobber publication, with exclusive-write fallback for filesystems without hard links; an abrupt interruption during fallback can leave a partial report. CSV prefixes formula-like values to avoid spreadsheet interpretation; JSON retains raw values.

## Tests

```sh
python -m unittest discover -s tests -v
```

Python tests cover LUT checks, metadata interpretation, local actual FFmpeg synthetic media, no-overwrite and the CLI entry point. Synthetic media tests skip when FFmpeg is unavailable or the required encoder isn't available. Hosted Windows/Linux CI is configured; Windows/macOS and actual production footage have not been locally certified. Initial functional CLI release; no GUI or installer.

Copyright retained by the project owner. No redistribution license is granted by repository visibility.
