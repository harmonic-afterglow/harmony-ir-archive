# Harmony IR archive — Logitech's raw device data

Everything Logitech's Harmony service knew about **278,220 devices**: each device's
resolved profile, its features, its commands, and all **684** of Logitech's IR protocol
definitions. These are the service's own responses, exactly as they came off the wire on
**2026-09-02**, before anyone reshaped them - and, for the 1,984 devices of ids 220,001 to
222,000 that the first crawl skipped, on **2026-11-10**.

This is a mirror, kept by [Afterglow](https://github.com/harmonic-afterglow/afterglow) so the
data cannot disappear with one account. It was captured and first published by
**pickysysadmin** as the
[`raw-2026-09-02` release](https://github.com/pickysysadmin/logitech-harmony-ir-archive/releases/tag/raw-2026-09-02)
of [logitech-harmony-ir-archive](https://github.com/pickysysadmin/logitech-harmony-ir-archive);
this copy follows its
[`20261110` release](https://github.com/pickysysadmin/logitech-harmony-ir-archive/releases/tag/20261110),
the same files with those 1,984 devices added, every earlier line unchanged. The project
also publishes a curated, easier-to-use tree built from the same captures. The
capture is dedicated to the public domain (CC0, see `LICENSE`), and so is this copy.

## What is here

| file | what |
|---|---|
| `device_features/device_features_raw.part-NN.jsonl.gz` | `SimpleRestSaveDeviceAndFeatures` for every device, one JSON object a line, in the capture's order, split into parts |
| `device_features/parts.json` | each part's lines, first and last device id, and the checksum of its contents |
| `catalog_raw.jsonl.gz` | `GetGlobalDevices`: one catalogue row per device |
| `AllProtocols.json.gz` | all 684 IR protocol definitions |
| `RAW-SCHEMA.md` | what every field is, and what is already known about them (pickysysadmin's) |
| `SHA256SUMS.original` | the checksums of the three files as published in release `20261110` |
| `reassemble.py` | checks the parts, and rebuilds the single file if you want it |
| `split.py` | how the parts were made from the published file |

The device features file is 331 MB compressed, more than git hosting takes as one file, so
it is split - at line boundaries, so each part is valid JSON lines on its own. Read the
parts in order and you have read the capture; nothing needs joining first:

```sh
zcat device_features/*.jsonl.gz | head -1 | python3 -m json.tool
python3 reassemble.py                                    # check every part
python3 reassemble.py device_features_raw.jsonl.gz       # one file, as published
```

The rebuilt file's *contents* are byte for byte the original's (`parts.json` records the
checksum of the whole uncompressed capture); its gzip wrapper differs, so compare
uncompressed: `zcat device_features_raw.jsonl.gz | sha256sum`.

Read `RAW-SCHEMA.md` before parsing. Two things worth knowing up front:

- An action list's `Order` field is authoritative, not its position in the array.
- An input's `IsOnline` marks the inputs a device can only switch to once its apps are up -
  in practice Netflix, on 8,334 of the 8,335 devices that have one - and `PowerFeature`'s
  `ConnectedAppPowerOnDelay` is how long after power-on that takes.

## The static API

`build_api.py` turns the capture into small files, so an application can look up one
device without fetching everything; they are in `docs/api/v1/` and published with GitHub
Pages at <https://harmonic-afterglow.github.io/harmony-ir-archive/api/v1/>. Each is found by
its address alone - see `manifest.json` and `build_api.py` for the layout. The
manifest's `build` changes whenever any other file does: fetch the manifest afresh and
the rest can be cached by it. Records keep
Logitech's field names and values, without nulls, the service's bookkeeping, or fields the
schema notes find duplicated or constant; a device also carries the few fields only its
catalogue row has (`catalog`), and every feature of a kind it has, as a list.

The capture holds key codes, not waveforms - Logitech's remotes rendered them. So that a
command can be sent without rendering it first, each infrared command also carries
`pronto` (and `prontoRepeat`): Pronto Hex from pickysysadmin's curated tree, also CC0,
matched by device, name and key code; `build_api.py --pronto-from <that tree>` adds them.
Rebuilding gives the same bytes.

`build_index.py`, run after `build_api.py`, adds the way back: which command sets send a
code, and which models use a set. A code is keyed by its Pronto's first frame read as a
header, bits in one of two shapes and a trailer - its header's first mark in classes of
250 us, how many bits, their value (`"36-32-20df10ef"`) - so a code recorded off a remote,
which names no protocol, finds its sets too. A frame of another shape - bits split by a
longer space (Samsung's 36-bit), bi-phase (RC6), four space lengths (XMP) - is keyed by its
(mark, space) pairs as ranks of their kinds, `"g18-38-2221..."`; the `g` leaves every
earlier key as it was. `codes/<sha1(key)[:2]>.json.gz` holds key ->
`[codeset, command name]`, `codeset_devices/<codeset[:3]>.json.gz` codeset -> `[id,
manufacturer, model, type]`; the manifest's `code_key` is the version of the key's rules,
which Afterglow's `ir_recognise.fingerprint` shares.

The capture itself does not change: it is a record of what the service answered on one day.
