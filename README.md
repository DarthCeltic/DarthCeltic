# Ryan J. Gurganious

**AI systems engineer · North Carolina · Open to remote roles**

I build tools that check AI-generated work. In Determinex, a candidate program can compile and still fail when a test checks its output. In MathCase, you can change one input, rerun the checker and see exactly why the answer changed. I’m interested in AI evaluation, developer tools and ML infrastructure.

[Portfolio](https://darthceltic.github.io/) · [LinkedIn](https://www.linkedin.com/in/ryan-gurganious/) · [Email](mailto:darthceltic1985@gmail.com)

**Current work · December 2026:** MathCase has a live demo, public MCP and Lean replay path, and recent product work. Determinex has a runnable offline verifier; ARGUS documents provenance and failures in a scroll CT workflow.

## Work other people have reviewed

- **RISC-V model porting.** I won Most Validated Model Ports at AIFoundry × OpenHW CORE-ET with 16 variants across 15 model families on ET-SoC1 hardware. Separately, AIFoundry’s final tally placed my Llama 3.2 1B decode result fifth at 13.68 tok/s. I used AI to break the kernel into pieces so I could test individual changes with microbenchmarks. One merged YOLO change let the compiler allocate the accumulator registers. The organizers recorded a 2.86-second board run. [Organizer recap](https://blog.aifoundry.org/p/the-people-the-drama-the-kernels) · [Merged kernel change](https://github.com/aifoundry-org/hf-hackathon/pull/61)
- **Research software reliability.** A 118 MB scroll segment downloaded successfully with curl, but VC3D reported it missing. I separated slow transfers from stalled ones and fixed how the agent bridge selects a volume. The Vesuvius Challenge awarded the fixes an August Progress Prize. [Transfer fix and review](https://github.com/ScrollPrize/villa/pull/1440) · [Volume fix](https://github.com/ScrollPrize/villa/pull/1439) · [Official results](https://scrollprize.org/winners)
- **AI engineering awards.** AMD named team DarthCeltic an Excellent Award recipient in its Agentic AI track. I also shared a September Vesuvius Progress Prize for single-pass Hecate inference. On one retained CT field, the paired-output run took 35% less time and matched every tested output pixel and voxel across three pairs. [AMD results](https://www.amd.com/en/developer/resources/technical-articles/2026/lessons-from-the-amd-devmaster-hackathon.html) · [Hecate measurements](https://huggingface.co/scrollprize/hecate/discussions/1) · [Prize listing](https://scrollprize.org/winners)

My upstream work includes 12 merged pull requests across the AIFoundry hackathon and ScrollPrize Villa repositories, covering code, tests, CI and documentation. [AIFoundry merges](https://github.com/aifoundry-org/hf-hackathon/pulls?q=is%3Apr+is%3Amerged+author%3ADarthCeltic) · [Villa merges](https://github.com/ScrollPrize/villa/pulls?q=is%3Apr+is%3Amerged+author%3ADarthCeltic)

## Projects you can try

| Project | What to look at |
| --- | --- |
| **Determinex** | Run `python verify.py` from the checkout. The offline check accepts a working program, rejects a wrong answer and catches a damaged reference. The fixtures show exactly what the check covers. [Source and demo](https://github.com/DarthCeltic/Determinex#run-the-offline-verification) |
| **MathCase** | Change one input in the [live demo](https://darthceltic.github.io/mathcase/), rerun the exact-arithmetic checker and see the verdict change. For formal proof work, the repository also provides a Lean replay of a bounded Collatz descent result. [MCP example](https://github.com/DarthCeltic/MathCase/blob/main/docs/hosted-mcp.md) · [Lean statement and replay](https://github.com/DarthCeltic/MathCase/tree/main/reproduction/collatz-parity-envelopes-2026-11-v1) |
| **ARGUS** | Inspect how a scroll CT workflow tracks its inputs, distinguishes simulated data from inference and records failure. A local MCP connector lets an assistant inspect state and propose a plan for the operator. [Workbench and offline demo](https://github.com/DarthCeltic/argus) · [Connector](https://github.com/DarthCeltic/argus/blob/main/argus/connect/mcp_server.py) |

## Earlier career

I spent 17 years at the Social Security Administration in claims adjudication, staff training and labor leadership. That experience shapes the question I ask of every automated decision I work on. What evidence can someone inspect when a result looks wrong?
