<p align="center">
<img width="512" height="512" alt="DarthCeltic Logo" src="https://github.com/user-attachments/assets/1522ccab-f3a4-4b18-b10b-9a2f795654f3" />

# Ryan J. Gurganious

**AI systems engineer | Agentic AI · ML infrastructure · Edge AI/RISC-V · Research software**

I build AI and research software whose results can be checked by compilers, tests, hardware, and reproducible evidence. **Open to engineering opportunities** in AI systems, ML infrastructure, inference, edge AI, and research software.

*Nov 2026: MathCase is public — a provenance-first formal mathematics system (Lean 4). ARGUS is public. Core work: Determinex, correctness infrastructure for AI-assisted engineering.*

[Portfolio](https://darthceltic.github.io/) · [LinkedIn](https://www.linkedin.com/in/ryan-gurganious/) · [Email](mailto:darthceltic1985@gmail.com)

## Awards

- **Winner, Most Validated Model Ports** — AIFoundry × OpenHW CORE-ET Hackathon, 2026: 16 model variants across 15 families. Also placed **5th** for Llama 3.2 1B at 13.68 tok/s on ET-SoC1. [Organizer recap](https://blog.aifoundry.org/p/the-people-the-drama-the-kernels).
- **Excellent Award, Agentic AI track** — AMD AI DevMaster, 2026. [AMD recap](https://www.amd.com/en/developer/resources/technical-articles/2026/lessons-from-the-amd-devmaster-hackathon.html).
- **$250 Progress Prize** — Vesuvius Challenge, 2026, for VC3D agent-bridge fixes. [Official results](https://scrollprize.org/winners).

## Selected work

- **[Determinex](https://darthceltic.github.io/determinex/)** — Open-source, local-first coding agent that uses compiler and test-suite results as correctness oracles. [AGPL-3.0-or-later](https://github.com/DarthCeltic/Determinex/blob/main/LICENSE).
- **[MathCase](https://darthceltic.github.io/mathcase/)** — Provenance-first system for proposing, verifying (Lean 4 kernel plus axiom audit), and explaining mathematical proofs, with every result preserved in an independently reviewable dossier. Public since Oct 30, 2026. [Repo](https://github.com/DarthCeltic/MathCase) · [Apache-2.0](https://github.com/DarthCeltic/MathCase/blob/main/LICENSE).
- **[ARGUS](https://darthceltic.github.io/argus/)** — Provenance-aware workbench for Herculaneum CT research workflows, including data, geometry, rendering, and reproducibility tools.
- **[Herculaneum Scroll Tools](https://github.com/DarthCeltic/herculaneum-scroll-tools)** — Tools for dual-energy ink-contrast analysis and cross-scan registration.

## Selected upstream contributions

- **AIFoundry/OpenHW:** [YOLO register-allocation improvement (#61)](https://github.com/aifoundry-org/hf-hackathon/pull/61), plus [Q8_0 kernel optimizations (#115)](https://github.com/aifoundry-org/hf-hackathon/pull/115) and [(#155)](https://github.com/aifoundry-org/hf-hackathon/pull/155).
- **ScrollPrize/Villa:** [Resolve the active volume's Lasagna dataset (#1439)](https://github.com/ScrollPrize/villa/pull/1439), [handle stalled large HTTP transfers (#1440)](https://github.com/ScrollPrize/villa/pull/1440), and [add ARGUS to community projects (#1896)](https://github.com/ScrollPrize/villa/pull/1896). For #1440, I rebuilt the low-speed transfer path after maintainer review of the original 118 MB/30-second-timeout failure; it merged Sep 1, 2026. #1896 is the merged ScrollPrize community-project listing for ARGUS.

## What MathCase has verified

- **Lean / Collatz:** a bounded result covering **7,507,638 of 8,388,608** residue classes: at most 14 odd inputs in the first **23 accelerated** steps imply a drop by at most **37 ordinary** steps; this is not a convergence proof or a novelty claim.
- **Weak Schur:** a DRAT-verified anchor showing that any coloring of `1..208` that avoids monochromatic sums of two distinct numbers must change at least one of 65 specified positions in the known 207-coloring; this is not a minimality claim and does not settle 208.
- **Erdős–Straus:** an exact finite replay of Dahan's published Theorem 3.9 on **1,000,000** eligible primes, with zero row failures and an independent audit; this is not an asymptotic theorem.

The MathCase repository keeps the source, limits, and replay commands beside each result. The site explains what was checked and what remains open.

- **Hecate contribution:** a bounded optimization contribution to someone else's model measured median process time from **17.84 s to 11.59 s (35% lower)** while matching all tested pixels and voxels across three paired runs. The upstream PR is open, not merged; this is not ownership of the model or a whole-scroll accuracy claim.

## Technical focus

Agent verification · model/runtime integration · inference performance · RISC-V/VPU optimization · scientific computing · CT-volume workflows · reproducible research software

## Earlier career

Before moving into software and AI systems work, I spent 17 years at the Social Security Administration in claims adjudication, staff training, and labor leadership—work grounded in evidence, privacy, and high-consequence service delivery.
