# GSN77-4bit-Processor

here it is a very simple 4bit processor in simulation.
It started as an effort to learn digital circuits and CPU architecture, and grew into a complete processor with its own clock, one-hot sequencing, memory, and a matrix ctrl.

You shoul not consider it as a practical tool or Project Rather It is what came out of trying to understand how a CPU works by building one.

---

## Overview

| Item | Detail |
|------|--------|
| Data width | 4 bits |
| Design tool | Proteus |
| Memory | 10 bytes |
| Program counter | 7-stage ring counter (one-hot) |
| Timing | 7-stage ring counter (one-hot) |
| Control | Matrix controller |
| Clock | Custom-built, no prebuilt IC |

## Architecture

The processor consist following blocks:

- Clock (an Astable one)
- Ring counter (timing)
- Program counter
- Memory (10 bytes)
- Matrix controller
- Registers

![Top-level schematic](images/top-level.png)

---

## Clock

The clock is built entirely from simple circuit components. No prebuilt clock or timer IC (such as a 555) is used.

**Design:** [Describe the circuit: which components it uses, how the oscillation is produced, and how the frequency is set.]

**Frequency:** [value or range]

**Why build it:** [e.g. to understand where the clock signal actually comes from, and to keep every part of the processor designed from basic components.]

![Clock schematic](images/clock.png)

---

## Ring Counter (Timing)

A 7-stage ring counter provides the processor's timing states.

- **Initial state:** one-hot. Exactly one stage is high at reset, and that single high bit moves one stage per clock pulse.
- **Register type:** shift register with its last output fed back to its first input. The state is read in parallel from every stage (serial in, parallel out, with feedback).
- **Why a ring counter:** each stage output is already a timing signal for one state, so no decoder is needed. The controller uses the outputs directly.

---

## Program Counter

The program counter is **not** a binary counter. It is a second 7-stage ring counter.

- **Register type:** shift register with feedback, read in parallel from each stage (serial in, parallel out).
- **Encoding:** one-hot. The position of the single high bit is the current program step.
- **Why not binary:** a binary counter's output has to be decoded before it can select an address or instruction. The one-hot outputs of a ring counter select directly, so the decoder is not needed. This simplifies the circuit and reduces propagation delay.

---

## Memory

10 bytes of memory holding the program and data.

[Describe how it is built and addressed: ROM/RAM, how the program counter's one-hot lines select a location, and how data is read out.]

---

## Matrix Controller

The matrix controller generates the control signals for each instruction and timing state.

[Describe how it works: the inputs (timing state from the ring counter, instruction/opcode), the matrix structure, and the control signals it produces.]

---

## Registers

[List each remaining register, its purpose, and its type (e.g. parallel in/parallel out, serial in/parallel out).]

| Register | Purpose | Type |
|----------|---------|------|
| [name] | [purpose] | [PIPO / SIPO / SISO / PISO] |

---

## Instruction Set

| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| [ ] | [ ] | [ ] |

---

## Running the Project

**Requirements:** Proteus [version]

1. Clone the repository.
2. Load each asset in `assets/` in Proteus as project clip.
3. Test Each One individualy

---

## Project Structure

```
.
├── assets/
├── main/
├── images/
└── README.md
```

---

## What I Learned

[Short, personal notes: what was hard, what surprised you, what you would change.]

## License

[License]
