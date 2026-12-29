# sidtrace

`sidplayfp`, built from pinned upstream sources with a small patch that streams
a zstd-compressed CSV of every register-changing SID chip write, annotated with
cycles since boot, since the last NMI, since the last VIC (video) IRQ, and since
the last CIA (timer) IRQ.

The fork is a single patch on a pinned `libsidplayfp` release; the `sidplayfp`
frontend and `libresidfp` engine build unmodified. See [docs/design.md](docs/design.md).

## Build

```sh
docker build -t sidtrace .
```

## Use

```sh
# TUNE.sid in the current dir -> trace.csv.zst, 30 seconds of emulation
docker run --rm -v "$PWD:/work" sidtrace trace.csv.zst TUNE.sid -t30
```

`sidtrace OUTPUT.csv.zst TUNE.sid [sidplayfp args...]` renders the tune headlessly
and writes the trace. Equivalently, set `SIDTRACE` on a normal `sidplayfp` run:

```sh
docker run --rm -v "$PWD:/work" --entrypoint sidplayfp \
    -e SIDTRACE=/work/trace.csv.zst sidtrace -w/work/out.wav -t30 /work/TUNE.sid
```

Copyrighted C64 ROMs are not bundled; most PSID tunes play without them. Mount
your own and pass `--kernal/--basic/--chargen` if a tune needs them.

## Output

CSV columns: `cycle,cycle_since_nmi,cycle_since_video_irq,cycle_since_cia_irq,chip,reg,value`.
Unchanged writes are omitted. Interrupts are also rows, with empty `chip`/`reg`:
each raise (`value` = `nmi`, `video_irq` or `cia_irq`), each CPU entry into a
handler (`nmi_entry`, `video_irq_entry`, `cia_irq_entry` or `brk_entry`) and each
`rti`, so the handler executing every write can be rebuilt exactly. Full spec:
[docs/csv-format.md](docs/csv-format.md).

Traces are **deterministic**: the simulated power-on delay is pinned (not
randomized from wall-clock time), so a given tune renders to a byte-identical
trace every run, making it usable as a byte-exact oracle.

```python
import pandas as pd
df = pd.read_csv("trace.csv.zst")
```

## Docs

- [docs/design.md](docs/design.md) — how the fork is structured and maintained.
- [docs/csv-format.md](docs/csv-format.md) — trace column reference.
- [patches/](patches) — the upstream patches.
- [tools/make_test_sid.py](tools/make_test_sid.py) — generates the CI smoke-test tune.
- [tools/trace_hvsc.sh](tools/trace_hvsc.sh) — traces every HVSC subtune to its Songlengths length in parallel, writing `NAME.<subtune>.csv.zst` next to each tune.
