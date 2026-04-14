# MLX-LM Fine-Tuning Skill (Apple Silicon)

An LLM skill for making **disciplined, versioned decisions** when fine-tuning with **MLX-LM** on Apple Silicon. It emphasizes documented behavior, cautious heuristics, and reproducible evaluation instead of unverified hyperparameter advice.

The repository mirrors the structure of the XGBoost skill and is meant to be dropped into any LLM skill system.

## What this repository is for

Use this repository when you want an LLM to help with:

- deciding if fine-tuning is worth it;
- diagnosing underperformance (data, format, or evaluation issues);
- planning a small, effective tuning sequence;
- avoiding common MLX-LM fine-tuning mistakes;
- improving output format fidelity (JSON/schema tasks);
- choosing LoRA scope and training duration.

## Repository contents

```
.
├── SKILL.md      # The main MLX-LM fine-tuning skill file
└── README.md     # Repository explanation and usage guide
```

## How to use

Place `SKILL.md` into your skill system and invoke it when you want help with MLX-LM fine-tuning. Typical prompt:

```
Use the MLX-LM Fine-Tuning Skill.

Context:
- Task: JSON extraction
- Domain: support tickets
- Output format: strict JSON
- Data: 8,000 examples, average 700 tokens
- Hardware: Apple Silicon, 48 GB RAM
- Current issue: good accuracy but invalid JSON rate is too high

Please diagnose likely causes and propose the top 5 experiments in priority order.
```

## Philosophy

This skill enforces a simple hierarchy:

1. **Data quality and format correctness** first
2. **Evaluation and metrics** second
3. **Capacity and LoRA scope** third
4. **Learning dynamics and regularization** last

If the split or data is flawed, parameter tuning is wasted effort.

## Expected behavior from the LLM

When used correctly, the LLM should:

- ask the minimum clarifying questions (task, output, data, hardware);
- identify the most likely failure mode;
- recommend a short, high-leverage experiment plan;
- explain why each step proves or disproves a hypothesis.

## Why MLX specifically

MLX-LM runs efficiently on Apple Silicon and supports LoRA/QLoRA workflows. This skill treats MLX-LM as a practical, resource-aware fine-tuning stack and focuses on documented behaviors, with heuristics clearly labeled.
