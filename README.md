# Agentic RTL-to-Layout Framework (Sky130)

A self-checking digital implementation flow, with a team of guarded AI agents on top, that takes RTL to a routed, timing-verified layout using Synopsys VCS and Design Compiler and Cadence Innovus on the open SkyWater 130 nm (Sky130) process.

The case study is an 8×8-bit, 4-stage pipelined multiplier. The agents never drive the EDA tools directly: they edit scripts, run one command, and read one results file, so every result is reproducible.

> **Code is available on request.** This repository describes the project. The source is not public because parts of the flow build on internal teaching material, and it runs on licensed EDA tools. To request access, see [Contact](#contact).

<!-- Optional: add a screenshot of the summary output or a short demo GIF here -->

## Why

A hand-run flow relies on a person watching the terminal and judging whether each step worked. An AI agent can't do that; it only sees exit codes and files. This project:

1. **Layer 1 – makes the flow self-checking.** One command runs every stage, every stage fails loudly, and one summary turns all the reports into 12 pass/fail gates.
2. **Layer 2 – adds a team of AI agents** (Claude Code subagents) that diagnose problems, change the design or the scripts, re-run the flow, and have their work checked by an independent agent, inside guardrails they can't switch off.

## How it works

```
            You: task in plain English
                       │
                       ▼
                  flow-lead              (diagnoses, delegates, edits nothing)
                       │
   ┌──────────────┬────┴─────────┬─────────────────┐
   ▼              ▼              ▼                 ▼
rtl-designer  synth-engineer  pnr-engineer   signoff-analyst
RTL + VCS     Design Compiler   Innovus      read-only: VERIFIED / REJECTED
   └──────────────┴──────┬───────┴─────────────────┘
                         ▼
        make all  →  make summary  →  summary.json (12 gates)
                         │
        guardrails: deny rules + hooks (locked spec, no constraint loosening)
```

The flow underneath:

```
RTL ──VCS──► RTL sim ──Design Compiler──► gate netlist ──VCS──► gate-level sim
                                                │
                                             Innovus
                                                ▼
                           routed layout + SDF ──VCS──► post-route sim (real delays)
```

All three simulations compare against the same expected answers from a C reference model.

## Three layers

| Layer | What it is | What it gives |
|---|---|---|
| **Layer 2 – guarded agents** | Five Claude Code agents, permission rules, hooks, project knowledge file | Changes the design and flow; another agent verifies it |
| **Layer 1 – self-checking flow** | Environment check, one-command Makefile, honest pass/fail, a summary script with 12 gates, stale-report detection, clock and SDF parameters | A machine can run the flow and know, reliably, whether it worked |
| **Foundation – tool scripts** | Design Compiler and Innovus scripts, simulation targets, reference model and testbench, from Brent Brisbois's Sky130 guides | Which tool commands to run, and in which order |

## The 12 gates

Every run ends in one summary. It passes only when all 12 gates pass; a missing or stale report is a FAIL, never a silent pass.

| Gate | Passes when |
|---|---|
| `sim_functional` | RTL output matches the reference model |
| `sim_structural` | Synthesized netlist matches the reference model |
| `sim_sdf` | Routed netlist with real delays matches the reference model |
| `synth_clean` | No synthesis errors |
| `synth_timing` | Synthesis slack ≥ 0 |
| `apr_clean` | No place-and-route errors |
| `apr_setup` | Post-route setup slack ≥ 0 |
| `apr_hold` | Post-route hold slack ≥ 0 |
| `apr_drv` | No design rule violations (max transition, max capacitance) |
| `not_stale` | No report is older than its inputs |
| `clock_period_ok` | The run used a period ≤ the 10 ns target |
| `period_consistent` | All stages used the same clock period |

## The agents

| Agent | Role | Can edit |
|---|---|---|
| `flow-lead` | Reads the task, diagnoses, delegates to one specialist at a time | Nothing |
| `rtl-designer` | RTL changes, checked against the reference in VCS | The RTL only |
| `synth-engineer` | Synthesis in Design Compiler | Synthesis scripts only |
| `pnr-engineer` | Place and route in Innovus | Layout scripts only |
| `signoff-analyst` | Re-checks every claim from the raw reports | Nothing (read-only) |

## Guardrails

| Layer | Stops |
|---|---|
| Project instructions | Most mistakes, through the model's judgment |
| Permission (deny) rules | Edits to the testbench, reference model, PDK, reports and the settings themselves, even if authorized in chat |
| Constraint hook (before each edit) | Loosening constraints: slower clock, I/O delays, false paths |
| Scope hook (per agent) | An agent editing outside its own files |
| Source check (after each command) | Deleted or modified source and reference files |
| Summary gates | Claiming a pass that isn't real |

Two design principles: **the AI never drives the EDA tools directly**, and **humans own the specification (reference model and testbench); agents own the implementation.**

## Results (multiplier, 10 ns clock, typical corner)

| | Manual flow | After the agents' fix |
|---|---|---|
| Setup slack (post-route) | +6.540 ns | +6.833 ns |
| Hold slack | +0.525 ns | +0.525 ns |
| Design rule violations | 2 (one inverter driving the reset logic to 62 gates) | 0 |
| Synthesis | 465 cells, 8,821 µm², +7.04 ns | unchanged |

- **Task 1 – fix the violations.** The agents diagnosed the overloaded reset net, added the standard repair step to the layout script (the tool inserted a buffer), re-ran the whole flow, and an independent agent verified the buffer in the final netlist. They also refused a shortcut that would have hidden the violation from the reports without fixing the chip.
- **Task 2 – clock-period sweep (5 ns to 1 ns).** Run unattended. Every period passed every gate, which the agents judged physically implausible. That led to two issues in the reference flow: the post-route simulation applied no delays (wrong SDF corner, now fixed), and about 0.2 ns of optimistic clock-latency credit (open).
- **Improvements to the manual flow:** eight in total, from an always-PASS simulation check to stale log handling. Each became a rule or an automatic check.

## Demo

A recorded demo shows three things: the flow catching an injected RTL bug by itself, the guardrails blocking a constraint change and a testbench edit, and the agents fixing the violation end to end with an independent VERIFIED verdict.

<!-- Optional: link the demo video here -->

## Limitations

- Stops at a routed, timing-verified layout: no fillers, DRC, LVS or GDSII export yet.
- Typical corner only; no slow or fast corner sign-off.
- One design so far.
- Sweep results at clock periods under about 1.5 ns are preliminary until the clock-latency issue is resolved.

## Roadmap

- Extend the flow to fillers, DRC, LVS and GDSII, with a physical-verification agent.
- Generalize to other designs through one design description file.
- Research questions: generality, architecture exploration beyond what the tools optimize, trust in unattended agents, multi-corner completeness, and learning from flow data.

## Tools

Synopsys VCS, Design Compiler and Library Compiler · Cadence Innovus 21.1 · Sky130 `sky130_scl_9T` standard cells (tt, 1.8 V, 25 °C) · Python · Claude Code

## Acknowledgments

- **Brent Brisbois** for the three Sky130 flow guides and the original scripts this work builds on.
- **Intelligent Edge Microsystems Lab (I-EML)**, Michigan State University.
- **MSU DECS** (Division of Engineering Computing Services) for the servers and EDA licenses.

## Contact

**Umar Ali Khan** · Intelligent Edge Microsystems Lab, Michigan State University
Email: khanumar@msu.edu

To request access to the code, email with your name, affiliation and intended use. Running the flow requires your own licenses for Synopsys VCS and Design Compiler and Cadence Innovus, and the Sky130 cell library.
