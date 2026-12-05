# PA2 — ETP-T: a Reliable Transport over UDP

**Team:** Jackson Boyett (Jackson-Boyett)(4200), Nicholas Liverett (nicholasliverett)(4200)
**Language:** Python
**Our profile:** one-way delay 25 ms, bottleneck rate 4000 kbit/s, queue 100 datagrams, seed 753102297
**Submitted commit:** 5aa4f70acdf8f6513f58820bb98e10e16d22467f

## Build and run

```
make build
./etpt-recv --port 7001 --out scratch/copy.bin                     # terminal 1
python3 ~/csc4200-course/project/pa2/etpt_relay.py --listen 7000 \
        --to 127.0.0.1:7001 --profile Jackson-Boyett                        # terminal 2
./etpt-send --host 127.0.0.1 --port 7000 --file scratch/small.bin --window 16   # terminal 3
```

Python 3.12.3

## What works and what does not

```
Execution: 30 / 30 points
Build and repository: 9 / 10
```

S01–S11, R01–R07, and E01 all pass. The missing point is commit history (3 commits, 2 days). The sweep was a full 72-run CSV taken dirty at `e0a4edc`; every file arrived intact. At W = 128 the window overruns the queue of 100 even at loss 0. That is Go-Back-N, not a failed test.

## Who did what

Jackson Boyett wrote `src/etpt.py` and `src/transport_etpt.py` (`e0a4edc`: checksum, window, timer, Go-Back-N, open and close). Nicholas Liverett ran the capture and the self-check, and wrote `evidence/ANALYSIS.md` and `AI_USE.md`.

## Files

| File | What it is |
|---|---|
| `src/etpt.py` | Header, checksum, encode, decode |
| `src/transport_etpt.py` | Handshake, window, timer, Go-Back-N, FIN |
| `src/transport.py` | Seam: imports `transport_etpt` |
| `src/etpt_send.py`, `src/etpt_recv.py` | Given bulk-transfer programs |
| `DESIGN.md` | Design |
| `AI_USE.md` | AI-use disclosure |
| `evidence/pa2-capture.pcap` | One transfer through the relay |
| `evidence/measurements.csv` | Full sweep |
| `evidence/throughput.svg` | Plot of that sweep |
| `evidence/ANALYSIS.md` | Analysis |

## Authorship statement

Each of us who signs below is an author of this submission. Except where this README or `AI_USE.md` says otherwise, we wrote, or rewrote and understand, every part of it — code, documents and evidence — and each of us can explain any line of it to the instructor or GTA. Each of us is responsible for its correctness, including any part a generative AI tool helped us produce. Our use of AI tools is disclosed in full in `AI_USE.md`. The capture and measurements in `evidence/` come from our own programs, run by us.

**Signed:** Jackson Boyett  **Date:** 12/4/2026

**Signed:** Nicholas Liverett  **Date:** 12/4/2026
