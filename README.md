# Umang Agarwal

Software Development Engineer at Amazon India and independent AI safety researcher, working on how much code AI
models write, monitoring of AI agents, and model diffing. I'm also a fellow at AI Safety for Builders (Safety-Gap
project). Website: [demoiverrakada.github.io](https://demoiverrakada.github.io)

## Current work

- **[Do newer AI models write more code than needed?](https://github.com/demoiverrakada/code-quality-bigcodebench)**
  A script-only score of how much code models write on BigCodeBench's 1,140 Python tasks, compared with other models'
  passing answers to the same task. Across 114 published models, the ones that pass more tests tend to write more
  code; the 2026 models I ran (Claude Opus 5.5, gpt-6-luna) are back to about average.
- **[Do AI reviewers really judge independently?](https://github.com/demoiverrakada/collusion-flow-audit)** At Apart's
  AI Collusion Research Sprint I tested whether an AI loan reviewer told to judge independently is swayed by a
  colleague's note, and built a re-run check that caught all 6 swayed decisions (an AI monitor reading the
  transcript caught 1).
  [Apart report](https://apartresearch.com/project/crosschecking-ai-agents-decisions-did-they-depend-on-another-agents-work-7fqz)
- **[Model diffing under dilution](https://github.com/demoiverrakada/diffing-dilution):** four diffing tools on 12
  diluted Qwen3-1.7B fine-tunes; code and raw outputs.
- **Emotion probes as a deception signal (paused).** Reproduced Hollowell (2026)'s Gemma 2 emotion vectors exactly;
  the probes mostly mirror what the model's words already say. Details on my
  [website](https://demoiverrakada.github.io/#projects).

## Reproductions (paper + code)

- [Grokking](https://github.com/demoiverrakada/grokking-repro) (Nanda et al., 2023)
- [Refusal is mediated by a single direction](https://github.com/demoiverrakada/refusal-repro) (Arditi et al., 2024)
- [Toy models of superposition + SAEs](https://github.com/demoiverrakada/toy-models-of-superposition) (Elhage et al., 2022; Bricken et al., 2023)
- [Induction heads in GPT-2 small](https://github.com/demoiverrakada/mech-interp-induction-heads) (Olsson et al., 2022)

## Earlier work

- [VeriTraceMix](https://github.com/demoiverrakada/VeriTraceMix): ProVerif proofs of 14 security goals for the voting
  protocol behind the e-voting system used in IIT Delhi elections (about 3,000 voters, April 2026).
- [Finetune trace: behaviour or topic?](https://github.com/demoiverrakada/finetune-trace-behavior), my MATS 12.0
  application project (Sep 2026); main result negative.
- [Sandbagging evals](https://github.com/demoiverrakada/sandbagging-evals),
  [Blindfolded expert iteration](https://github.com/demoiverrakada/blindfolded-expert-iteration) (paused),
  [LLM fine-tuning lab](https://github.com/demoiverrakada/llm-finetuning-lab).

## Writing

Posts and write-ups: [demoiverrakada.github.io/writing](https://demoiverrakada.github.io/writing/)
