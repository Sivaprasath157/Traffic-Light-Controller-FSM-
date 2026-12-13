# FSM Project: Week 1

Week 1 covers two tasks:

1. **Task 1**: State diagrams, state tables, Moore and Mealy machines
2. **Task 2**: Two-road junction traffic controller (states, state diagram with conditions, Moore or Mealy choice, timer lengths)

All diagrams and tables below are written directly in this file. The `.docx` files in the repo are optional extra copies.

---

# Task 1: State Diagram, State Table, Moore and Mealy

A **finite state machine (FSM)** is a sequential circuit that is always in exactly one of a finite number of **states**. On every clock pulse it looks at the input and moves to the next state.

- **State diagram**: circles are states, arrows are transitions, and the label on each arrow shows the input (and the output, for a Mealy machine) that causes the transition.
- **State table**: the same information in table form, with one row per present state and columns for the next state and the output.

## 1.1 Notation

| Symbol | Meaning |
|--------|---------|
| Circle | A state of the machine |
| Arrow between circles | A transition (move to the next state on a clock pulse) |
| Arrow from `start` | The reset (initial) state |
| Loop on a circle | Transition back to the same state |
| X, Z | X = input, Z = output |

## 1.2 Example 1: Parity detector (even or odd number of 1s)

The machine has two states and starts in `EVEN`. Every input 1 toggles the state and every input 0 keeps it. The output Z is 1 whenever an odd number of 1s has been received.

```mermaid
stateDiagram-v2
    direction LR
    state "EVEN (Z=0)" as EVEN
    state "ODD (Z=1)" as ODD
    [*] --> EVEN
    EVEN --> EVEN: X=0
    EVEN --> ODD: X=1
    ODD --> ODD: X=0
    ODD --> EVEN: X=1
```

| Present state | Next state (X = 0) | Next state (X = 1) | Output Z |
|---------------|--------------------|--------------------|----------|
| `EVEN` | `EVEN` | `ODD` | 0 |
| `ODD` | `ODD` | `EVEN` | 1 |

**How to convert a state diagram into a state table**

1. List every state in the *Present state* column.
2. For each state and input value, follow the arrow and write its target in the *Next state* column.
3. Write the output: from the state itself (Moore) or from the arrow label (Mealy).

## 1.3 Moore machine

In a **Moore machine** the output depends **only on the present state**: `Z = f(Q)`. The output is written **inside the state circle** and the arrows carry only the input value.

- The output changes only when the state changes, so it is stable for the whole clock period.
- It usually needs more states than the equivalent Mealy machine.
- The output appears one clock pulse later than in a Mealy machine for the same input.

### Example 2: Moore sequence detector for 101 (overlapping)

One serial input X and one output Z. Z becomes 1 when the last three inputs received are `1-0-1`. Overlapping is allowed, so the final 1 of one pattern can be the first 1 of the next.

- `S0`: nothing useful received yet (reset state)
- `S1`: last input was 1
- `S2`: last two inputs were 1-0
- `S3`: last three inputs were 1-0-1, so Z = 1

```mermaid
stateDiagram-v2
    direction LR
    state "S0 (Z=0)" as S0
    state "S1 (Z=0)" as S1
    state "S2 (Z=0)" as S2
    state "S3 (Z=1)" as S3
    [*] --> S0
    S0 --> S0: 0
    S0 --> S1: 1
    S1 --> S1: 1
    S1 --> S2: 0
    S2 --> S0: 0
    S2 --> S3: 1
    S3 --> S2: 0
    S3 --> S1: 1
```

| Present state | Next state (X = 0) | Next state (X = 1) | Output Z |
|---------------|--------------------|--------------------|----------|
| `S0` | `S0` | `S1` | 0 |
| `S1` | `S2` | `S1` | 0 |
| `S2` | `S0` | `S3` | 0 |
| `S3` | `S2` | `S1` | 1 |

**Sample run, X = 1 0 1 1 0 1 0 1**

| Clock | t0 | t1 | t2 | t3 | t4 | t5 | t6 | t7 | t8 |
|-------|----|----|----|----|----|----|----|----|----|
| Input X | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 1 | - |
| Present state | S0 | S1 | S2 | S3 | S1 | S2 | S3 | S2 | S3 |
| Output Z | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 |

## 1.4 Mealy machine

In a **Mealy machine** the output depends on the **present state and the present input**: `Z = f(Q, X)`. The output is written on the **arrows** as `X / Z` and the state circles contain only the state name.

- The output can change as soon as the input changes, without waiting for the clock.
- It usually needs fewer states than the equivalent Moore machine.

### Example 3: Mealy sequence detector for 101 (overlapping)

The same detector as a Mealy machine. Only three states are needed, because the output 1 is produced on the arrow that receives the final 1 of the pattern.

- `S0`: nothing useful received yet (reset state)
- `S1`: last input was 1
- `S2`: last two inputs were 1-0, so an input 1 now gives Z = 1

Arrow labels are `X / Z`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0
    S0 --> S0: 0 / 0
    S0 --> S1: 1 / 0
    S1 --> S1: 1 / 0
    S1 --> S2: 0 / 0
    S2 --> S0: 0 / 0
    S2 --> S1: 1 / 1
```

| Present state | Next state (X = 0) | Next state (X = 1) | Output Z (X = 0) | Output Z (X = 1) |
|---------------|--------------------|--------------------|------------------|------------------|
| `S0` | `S0` | `S1` | 0 | 0 |
| `S1` | `S2` | `S1` | 0 | 0 |
| `S2` | `S0` | `S1` | 0 | 1 |

**Sample run, X = 1 0 1 1 0 1 0 1**

| Clock | t0 | t1 | t2 | t3 | t4 | t5 | t6 | t7 |
|-------|----|----|----|----|----|----|----|----|
| Input X | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| Present state | S0 | S1 | S2 | S1 | S1 | S2 | S1 | S2 |
| Output Z | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 |

## 1.5 Moore vs Mealy

| Feature | Moore machine | Mealy machine |
|---------|---------------|---------------|
| Output depends on | Present state only | Present state and present input |
| Output equation | `Z = f(Q)` | `Z = f(Q, X)` |
| Output written on | Inside the state circle | On the transition arrow (`X / Z`) |
| Number of states | More | Fewer |
| Output timing | One clock later, changes only at clock edges | Same clock period, can change when the input changes |
| Glitches on output | Unlikely | Possible if the input is not stable |
| 101 detector (above) | 4 states | 3 states |

**When to use which**

- Choose **Moore** when a clean, glitch-free output that changes only at the clock edge matters more than the number of states.
- Choose **Mealy** when you want a faster response to the input or a smaller state diagram.
- Any Moore machine can be converted to an equivalent Mealy machine and the other way round. Only the output timing and the number of states differ.

---

# Task 2: Two-Road Junction Traffic Controller

## 2.1 Problem and assumptions

A junction is formed by two roads: **Road A** (main road) and **Road B** (side road). Each road has a red, a yellow and a green light. A synchronous controller, driven by a clock and a timer, decides which road gets the green light.

- Fixed-time operation: the lights change only when the timer expires (no vehicle sensors).
- The two roads never have a green light at the same time.
- Every green is followed by a yellow before the road turns red.
- Road A is the main road, so it gets the longer green time.
- The clock is taken as **1 Hz**, so 1 clock cycle = 1 second. For any other clock, cycles = seconds x clock frequency.

**Inputs and outputs**

| Signal | Type | Meaning |
|--------|------|---------|
| `Clock` | Input | Synchronous clock. The state can change only at its active edge |
| `Reset` | Input | Forces the controller into state `S0` |
| `T` | Input | Timer-expired flag. `T = 1` in the last clock cycle of the present state, otherwise `T = 0` |
| `RA`, `YA`, `GA` | Output | Red, yellow and green lights of Road A |
| `RB`, `YB`, `GB` | Output | Red, yellow and green lights of Road B |

## 2.2 List of states

The junction passes through four distinct light combinations, so the machine needs four states (two flip-flops). `S0` is the reset state.

| State | Road A | Road B | Meaning |
|-------|--------|--------|---------|
| `S0` | GREEN | RED | Road A traffic moves, Road B waits |
| `S1` | YELLOW | RED | Road A is warned to stop, Road B still waits |
| `S2` | RED | GREEN | Road B traffic moves, Road A waits |
| `S3` | RED | YELLOW | Road B is warned to stop, Road A still waits |

## 2.3 State diagram with conditions

Each arrow is labelled with the timer flag `T`:

- `T = 0`: the timer is still counting, so the controller **stays** in the same state (loop).
- `T = 1`: the timer has expired, so the controller **moves to the next state** and the timer restarts from 0.

```mermaid
stateDiagram-v2
    state "S0 (A: GREEN, B: RED)" as S0
    state "S1 (A: YELLOW, B: RED)" as S1
    state "S2 (A: RED, B: GREEN)" as S2
    state "S3 (A: RED, B: YELLOW)" as S3
    [*] --> S0: Reset
    S0 --> S0: T=0
    S0 --> S1: T=1
    S1 --> S1: T=0
    S1 --> S2: T=1
    S2 --> S2: T=0
    S2 --> S3: T=1
    S3 --> S3: T=0
    S3 --> S0: T=1
```

The cycle runs `S0 -> S1 -> S2 -> S3 -> S0`.

**State table with outputs**

| Present state | Next state (T = 0) | Next state (T = 1) | RA YA GA | RB YB GB |
|---------------|--------------------|--------------------|----------|----------|
| `S0` | `S0` | `S1` | 0 0 1 | 1 0 0 |
| `S1` | `S1` | `S2` | 0 1 0 | 1 0 0 |
| `S2` | `S2` | `S3` | 1 0 0 | 0 0 1 |
| `S3` | `S3` | `S0` | 1 0 0 | 0 1 0 |

**Output equations (read directly from the table)**

| Road A | Road B |
|--------|--------|
| `GA = S0` | `GB = S2` |
| `YA = S1` | `YB = S3` |
| `RA = S2 + S3` | `RB = S0 + S1` |

Only one of `GA` and `GB` can be 1 in any state, so the two roads can never be green together.

## 2.4 Moore or Mealy?

**Choice: Moore machine.** The traffic lights are decided by the phase the junction is in, not by the input, so `Z = f(Q)`.

| No. | Reason |
|-----|--------|
| 1 | **Outputs depend only on the state.** Each phase (`S0` to `S3`) has one fixed light pattern, which is exactly what a Moore machine describes. |
| 2 | **Glitch-free lights.** A Mealy output also depends on the input `T`. A glitch or late change in `T` could flicker a lamp or show a wrong light for a moment. Moore outputs change only at the clock edge and stay stable for the whole clock period. |
| 3 | **Safety is easy to check.** Only four light patterns exist and none of them shows green to both roads. Checking the state table proves the junction can never give a conflicting green. |
| 4 | **No saving from Mealy.** A Mealy design would still need the same four states, because the four phases show different lights. The usual advantage of fewer states does not apply here. |
| 5 | **The one-clock delay does not matter.** A Moore output reacts one clock later than a Mealy output, but the lights change every few tens of cycles, so this delay has no effect. |

| Point | Moore (chosen) | Mealy |
|-------|----------------|-------|
| Light output depends on | Present state only | Present state and input `T` |
| Number of states here | 4 | 4 (no saving) |
| Risk of glitch on lights | Very low | Possible if `T` is not clean |
| Output timing | Changes at clock edge | Can change as soon as `T` changes |

## 2.5 Timer lengths in clock cycles

The timer is a counter that counts clock cycles and is cleared whenever the state changes. A state that must last **N** cycles uses a timer that counts 0, 1, ... N-1, and `T = 1` when the count equals **N - 1**. At the next clock edge the controller moves on, so the state lasts exactly N cycles.

**Yellow time.** Yellow must give a driver time to react and then stop: `y = t + v / (2a)`. With reaction time t = 1 s, approach speed v = 50 km/h = 13.9 m/s and comfortable deceleration a = 3 m/s^2:

`y = 1 + 13.9 / (2 x 3) = 3.3 s`, rounded up to **4 cycles**.

**Green time.**

- Road A (main road): **30 cycles**, because it has heavier traffic.
- Road B (side road): **20 cycles**, because it has lighter traffic. This is still above the usual minimum green of about 10 cycles, so the queue can clear.

| State | Lights | Duration N (cycles) | Terminal count (N - 1) | `T = 1` when count = | Cycles used in one round |
|-------|--------|---------------------|------------------------|----------------------|--------------------------|
| `S0` | A green, B red | 30 | 29 | 29 | 0 to 29 |
| `S1` | A yellow, B red | 4 | 3 | 3 | 30 to 33 |
| `S2` | A red, B green | 20 | 19 | 19 | 34 to 53 |
| `S3` | A red, B yellow | 4 | 3 | 3 | 54 to 57 |
| **Total** | One full cycle | **58** | - | - | - |

**Timing over one full cycle of 58 clock cycles**

| Road | 0 to 29 (`S0`) | 30 to 33 (`S1`) | 34 to 53 (`S2`) | 54 to 57 (`S3`) |
|------|----------------|-----------------|-----------------|-----------------|
| Road A | GREEN (30) | YELLOW (4) | RED (20) | RED (4) |
| Road B | RED (30) | RED (4) | GREEN (20) | YELLOW (4) |

**Checks on the result**

- Road A is green for 30 of 58 cycles and Road B for 20 of 58, so the main road gets the larger share.
- At every instant at most one road is green or yellow, so there is no conflicting green.
- The longest count is 29, so a **5-bit counter** (0 to 31) is enough for the timer.
- At a different clock frequency, multiply every N by the clock frequency in Hz. For example, a 10 Hz clock gives 300, 40, 200 and 40 cycles.

## 2.6 Design summary

| Item | Decision |
|------|----------|
| Machine type | Moore |
| States / flip-flops | 4 states (`S0` to `S3`), 2 flip-flops |
| Condition used | `T = 1` (timer expired) moves to the next state, `T = 0` stays |
| Timer lengths | `S0` = 30, `S1` = 4, `S2` = 20, `S3` = 4 clock cycles |
| Timer hardware | 5-bit counter, cleared on every state change |
| Full cycle | 58 clock cycles |
