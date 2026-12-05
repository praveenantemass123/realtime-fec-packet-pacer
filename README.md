# Low-Latency Real-Time Streaming Transport (`realtime-fec-packet-pacer`)

[![C](https://img.shields.io/badge/C-Systems-A8B9CC?style=flat-square&logo=c&logoColor=black)](https://en.cppreference.com/w/c)
[![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)

A high-performance **C & Python real-time packet pacing and Forward Error Correction (FEC) transport system** engineered to eliminate burst-induced bufferbloat and meet strict sub-100ms playout deadlines under lossy network conditions.

---

## Key Results

| Metric | Baseline (Bursting) | Final (`19ms` Pacer + Modulo-35 FEC) |
| :--- | :---: | :---: |
| **Playout Delay** | `200ms` | **`70ms`** |
| **Deadline Miss Rate** | `9.60%` (Invalid) | **`0.13%` (VALID, <1% target)** |
| **Bandwidth Overhead** | `1.93x` | **`< 2.0x` (`1.99x` strict cap)** |

---

## Engineering Problem & Solution

1. **Root Cause — CPU Scheduling Bursts & Bufferbloat:**
   In WSL environments, `endpoints.py` occasionally stalls and wakes up generating bursts of up to **150 packets** simultaneously. Sending bursts directly into `relay.py` causes severe queueing delay (up to 3 seconds), blowing past tight playout deadlines.
2. **Smoothing Buffer + Precision Pacer (`sender.c`):**
   - Uses a **4MB socket buffer** to absorb 150-packet application bursts without dropping packets.
   - Employs `clock_gettime` and `usleep` to pace transmission into `relay.py` at **1 packet every 19ms**, preventing relay queue buildup.
3. **Modulo-35 Forward Error Correction (FEC):**
   - Applies FEC via `seq % 35 != 0` (~97% coverage), keeping bandwidth overhead under **2.0×** while recovering from the relay's 2% random packet drop rate.
4. **Zero-Jitter Receiver (`receiver.c`):**
   - Immediate forwarding + instant FEC recovery without an added jitter buffer, since upstream traffic is already smoothed.

---

## Repository Structure

```text
realtime-fec-packet-pacer/
├── sender.c        # 4MB burst buffer, 19ms precision pacer & Modulo-35 FEC
├── receiver.c      # Immediate forwarding & FEC packet recovery
├── Makefile        # Builds `sender` and `receiver` C binaries (-O2 -Wall)
├── endpoints.py    # Traffic generator / endpoint harness
├── relay.py        # Simulated lossy network relay
├── common.py       # Shared protocol utilities
├── run.py          # End-to-end execution runner
├── score.py        # Deadline miss & bandwidth overhead evaluator
├── NOTES.md        # Architecture & bufferbloat root-cause notes
├── RUNLOG.md       # Iterative experiment log (Run 1 → Run 4)
└── SUMMARY.html    # Run summary report
```

---

## Build & Run

```bash
# Build C sender and receiver binaries
make

# Run simulation / scoring harness
python3 run.py
python3 score.py
```
