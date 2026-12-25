# Tessera-cnn

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![SystemVerilog](https://img.shields.io/badge/RTL-SystemVerilog-1f6feb)](rtl/core)
[![FPGA: Artix-7 35T](https://img.shields.io/badge/FPGA-Artix--7%2035T-e01f27)](fpga/xdc/a7_lite.xdc)
[![Vivado 2024.1](https://img.shields.io/badge/Vivado-2024.1-f5a800)](fpga/tcl/build.tcl)
[![Verification: cocotb and Verilator](https://img.shields.io/badge/verification-cocotb%20%2B%20Verilator-6f42c1)](#verification)

[![Bit-exact on board: 10,000 / 10,000](https://img.shields.io/badge/bit--exact%20on%20board-10%2C000%20%2F%2010%2C000-2ea44f)](results/P8_LUT_CUSTOM_ADDER_100MHz/board_10000.csv)
[![Throughput: 12.0 GOPS at 100 MHz](https://img.shields.io/badge/throughput-12.0%20GOPS%20%40%20100%20MHz-2ea44f)](#results)
[![DSP slices: 0](https://img.shields.io/badge/DSP%20slices-0-2ea44f)](results/P8_LUT_CUSTOM_ADDER_100MHz/util.rpt)

**An INT8 CNN accelerator in SystemVerilog (no HLS) that runs all of ResNet-8 on a small Artix-7 FPGA, using zero DSP slices and no external memory.**

On the board, the logits of all 10,000 CIFAR-10 test images match an integer Python golden model byte for byte.

| Measured on hardware | |
| --- | --- |
| Bit-exact images | **10,000 / 10,000** |
| Top-1 accuracy | **88.50%** (FP32 baseline: 88.72%) |
| Latency | **2.08 ms** per image, 208,052 cycles at 100 MHz, batch 1 |
| Throughput | **12.0 GOPS** effective out of 12.8 peak (**93.9%** MAC utilization) |
| Resources | 13,853 LUT (66.6%), 9,416 FF, 44 BRAM36, **0 DSP** |
| Timing | 100 MHz met after routing, WNS +0.367 ns, WHS +0.029 ns |

Target: MicroPhase A7-Lite 35T (`xc7a35tfgg484-2`), Vivado 2024.1. 1 MAC = 2 operations. The network is the ResNet-8 of the MLPerf Tiny image classification benchmark, trained here from scratch; this is not an MLPerf result.

## Highlights

- **Complete network on chip.** Nine convolutions, residual additions, global average pooling and the fully connected layer run on one datapath, driven by a 10-entry descriptor ROM. The host only quantizes the image and takes the argmax.
- **Custom radix-4 Booth multiplier.** 64 instances at 59 LUT each, tested on all 65,536 input pairs and benchmarked against the multiplier Vivado infers.
- **One arithmetic definition.** [`model/golden.py`](model/golden.py) defines every rounding and saturation step. RTL that differs by one LSB is treated as a bug.
- **Verified at seven levels,** from the Python model to the post-synthesis netlist and the board, with functional coverage and deliberate fault injection.
- **Predictable performance.** The address generator never inserts a bubble. The measured cycle count is identical in simulation and on the board, and 0.09% above the analytical count.

## Architecture

```mermaid
flowchart TB
    PC["Host PC<br/>host.py"] <-->|"UART 921,600 baud"| HIF["UART + host_if"]

    subgraph FPGA["xc7a35t, single 100 MHz clock domain"]
        HIF -->|"start, stop_after_op"| CTRL["controller<br/>10-op descriptor ROM"]
        HIF <-->|"image in, logits out"| ACT["act_mem<br/>3 banks, 2048 x 64 bit"]
        CTRL --> AGU["agu<br/>loop-nest address generator"]
        AGU -->|"read address"| ACT
        AGU -->|"read address"| WGT["wgt_mem<br/>one 64-bit ROM per lane"]
        AGU -->|"control tags"| PE["pe_array<br/>8 lanes"]
        ACT -->|"8 activations, broadcast"| PE
        WGT -->|"8 weights per lane"| PE
        QP["qparam_mem<br/>bias, M, n"] --> PE
        ACT -->|"residual word"| PE
        PE -->|"8 output bytes"| ACT
    end
```

The array is **output-stationary and vectorized over input channels**. Each cycle, one 64-bit word (8 input channels of one pixel) is broadcast to 8 lanes. Each lane multiplies it by its own 8 weights and accumulates one output channel, for 64 MACs per cycle. When a pixel is complete, the lane requantizes it, adds the residual, saturates, applies ReLU and writes it back.

Feature maps fit in BRAM, so there are no line buffers, and partial sums never leave the lane. Three activation banks rotate so that input, residual and output never compete for a port.

**More detail:** [lane pipeline, per-op schedule, exact arithmetic and RTL modules](docs/architecture.md)

## Verification

Every level from L1 up must match its reference exactly.

| Level | What is tested | Reference | Tool |
| --- | --- | --- | --- |
| L0 | Rounding, quantization, export format, Booth and AGU models | Exact rational and integer math | pytest |
| L1 | Multiplier: all 65,536 pairs, 6 configurations | `a * w` | cocotb + Verilator |
| L1 | `dot8`, `lane`, memories, UART: constrained random and corner cases | Python models, `golden.rq` | cocotb + Verilator |
| L2 | AGU: every tick of 10 ops, for P = 4, 8, 16 | [`agu_ref.py`](model/agu_ref.py) | cocotb + Verilator |
| L3 | Each op alone on the full core, for P = 4, 8, 16 | Golden output bank | cocotb + Verilator |
| L4 | Full network on 50 real images; all intermediate banks for 10 of them | Golden vectors | cocotb + Verilator, XSim (3 images) |
| L4 | UART protocol through the whole SoC | Golden, byte protocol | cocotb + Verilator |
| L5 | Post-synthesis netlist, 1 image | Golden logits | XSim |
| L6 | FPGA board, 10,000 images | Golden logits | [`host.py`](host/host.py) |

Assertions run in simulation, and functional coverage went from 77.8% to 100% of the 64 implemented bins after two directed tests. Faults were also injected on purpose, which exposed three weak spots in the tests themselves.

**More detail:** [assertions, coverage, fault injection and the bugs they found](docs/verification.md), including one that Verilator hid and only a 4-state simulator showed

## Results

The latency in the first table comes from an on-chip cycle counter and excludes the UART. Sending one image takes about 33 ms, so the serial link limits end-to-end speed. Inference uses no off-chip memory: 48 KB of activations and 77 KB of weights are on the chip. Vivado estimates 0.515 W in total without a switching activity file; power has not been measured.

Raw data: [per-image board log](results/P8_LUT_CUSTOM_ADDER_100MHz/board_10000.csv), [timing](results/P8_LUT_CUSTOM_ADDER_100MHz/timing_summary.rpt), [utilization](results/P8_LUT_CUSTOM_ADDER_100MHz/util_hier.rpt), [power](results/P8_LUT_CUSTOM_ADDER_100MHz/power.rpt).

### Where the LUTs go

| Block | LUT | Share |
| --- | ---: | ---: |
| Accumulators and requantization, 8 lanes | 8,016 | 57.9% |
| 64 Booth multipliers | 3,776 | 27.3% |
| Adder trees | 928 | 6.7% |
| Controller, AGU, memories, UART, other | 1,133 | 8.2% |
| **Total** | **13,853** | |

**The INT8 multipliers are not the main cost.** Requantization needs a 31 × 17-bit multiplication and variable shifts, and in LUTs that outweighs the whole dot product. Sizing its registers to proven bounds saved 177 LUT per lane (9.5%) with no change in output.

### Booth multiplier

![Dot diagram of the radix-4 Booth multiplier: four partial-product rows and one extra bit in column 6](docs/img/booth_dot_diagram.svg)

Booth recoding halves the partial products from 8 rows to 4. Negating a row needs a `+1`, which fits into the empty low slot of the next row. The last row has no row below it, so its `+1` becomes the extra bit `e`.

Pipelined, the multiplier takes **59 LUT and reaches 470 MHz** out of context, against 61 LUT and 220 MHz for Vivado's `a * w` in LUTs. Without pipelining, Vivado's version is smaller (61 against 67 LUT). At 100 MHz every variant has slack to spare, so the smallest one was chosen.

**More detail:** [multiplier study](results/mul8_ooc/README.md), [lane study](results/lane_ooc/README.md)

### Context: other ResNet-8 accelerators

| Design | Device | Clock | Images/s | kLUT | DSP | Top-1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **This work**, INT8 RTL | Artix-7 35T | 100 MHz | 481 | 13.9 | **0** | 88.5% |
| Vitis AI, INT8 [1] | Kria KV260 | 200 MHz | 4,458 | 25.6 | 110 | 89.2% |
| Dataflow HLS, INT8 [1] | Ultra96 | 214 MHz | 12,971 | 46.4 | 360 | 88.7% |
| Dataflow HLS, INT8 [1] | Kria KV260 | 274 MHz | 30,153 | 74.6 | 773 | 88.7% |

This is context, not a like-for-like ranking: the other designs use larger, newer UltraScale+ devices and hundreds of DSPs. They are much faster. This project explores what a small FPGA can do without DSPs.

[1] Figures as reported in [arXiv:2309.15631](https://arxiv.org/abs/2309.15631), Tables 3 and 4.

## Design decisions

| Decision | Benefit | Cost |
| --- | --- | --- |
| Multipliers and requantization in LUTs | All 90 DSPs stay free; the multiplier can be studied in a real system | Requantization takes 58% of the LUTs and limits scaling |
| Output-stationary dataflow, 8 channels per word | No line buffers or partial-sum memory; near-full utilization | Activations are re-read for each kernel position and output group |
| Weights and activations entirely on chip | No DRAM controller, deterministic latency | Network size is bounded by BRAM; new weights need a new bitstream |
| Zero-point fixed at 0 | No correction terms; padding is simply 0 | Half the INT8 range is unused after ReLU |
| Fixed latency, no handshakes in the datapath | Simple control that can be checked cycle by cycle | Every memory must respond in a fixed time |
| Power-of-two feature-map sizes | Addresses need only shifts and adds | Other sizes need padding or a new AGU |

**What limits the clock.** The worst path is the activation broadcast, from one register to the multipliers of all lanes. It has a single logic level, and 94% of its delay is routing. The next step for a faster clock is to replicate that register per lane, not to deepen the arithmetic pipeline.

**What limits the size.** Sixteen lanes would need about 27,000 LUT for the lanes alone, and the device has 20,800. Two lanes could share one requantizer, since every output pixel takes at least two cycles.

## Quick start

Simulation needs Linux, Python 3.10 and Verilator 5, but no board and no Vivado:

```bash
make venv        # create .venv and install dependencies
make export      # write ROM images and golden vectors (downloads CIFAR-10)
make test        # full regression, L0 to L4, 5 to 7 minutes
```

With Vivado 2024.1 and the board:

```bash
make bit         # bitstream and reports, about 4 minutes; then program the board
.venv/bin/python host/host.py classify test/test0_airplane.png    # any image, resized to 32x32
make board       # all 10,000 test images, about 6 minutes
```

**More detail:** [all Vivado flows, board setup and UART protocol](docs/getting_started.md)

## Repository structure

```text
rtl/          accelerator core (core/), UART and board top level (soc/)
model/        training, quantization, golden model, ROM export, reference models
tb/           unit (L1, L2), op (L3) and net (L4, L5, coverage) testbenches
host/         board driver and its tests
fpga/         constraints, build scripts, out-of-context harnesses
results/      Vivado reports, board logs, coverage reports
docs/         architecture, verification, getting started, coverage plan
```

## Limitations and next steps

- **One network, one hardware configuration.** Only ResNet-8 at P = 8 has run on the board. P = 4 and P = 16 pass simulation op by op, and P = 16 is not expected to fit. Feature maps must be square with power-of-two sizes, and depthwise convolution is not supported.
- **No DSP-based version yet,** so there is no measured LUT-versus-DSP comparison at accelerator level.

Next steps:

- [ ] Continuous integration for the Verilator and pytest regression
- [ ] Remaining coverage groups, and coverage for P = 4 and P = 16
- [ ] Broadcast register replication and an Fmax sweep of the full design
- [ ] Requantization shared between lanes or moved to DSPs, to fit more lanes

## License

[MIT](LICENSE)
