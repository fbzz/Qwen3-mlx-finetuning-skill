# MLX-LM Fine-Tuning Skill (Apple Silicon, Versioned)

## Purpose
Provide a precise, versioned guide for MLX-LM LoRA fine-tuning on Apple Silicon without overstating what is validated.

## Scope and Non-Scope

**Scope**
- MLX-LM LoRA/QLoRA fine-tuning on Apple Silicon.
- MLX-LM JSONL dataset formats (`chat`, `tools`, `completions`, `text`).
- Evaluation and failure analysis for structured outputs.

**Non-scope**
- Full-model fine-tuning beyond LoRA.
- Non-MLX training stacks (CUDA, TPU).
- RLHF, DPO, or reward modeling.

## Tested Environment

**Documented (required for publish):**
- **macOS:** <version>
- **Chip:** <Apple Silicon model>
- **RAM:** <GB>
- **Python:** <version>
- **mlx:** <version>
- **mlx-lm:** <version>
- **Model(s) validated:** <HF repo + revision>

If you cannot provide these, treat all recommendations as **heuristic**.

## When This Skill Is Appropriate

**Documented behavior**
- MLX-LM supports LoRA/QLoRA for specific model families. See the MLX-LM LoRA docs for the current list.

**Heuristic guidance**
- Use this skill if prompt engineering alone cannot achieve your quality or formatting targets.

## Model Paths

**Dense Qwen-family**
- **Documented:** Qwen2 is listed as supported for LoRA in MLX-LM. Qwen3 is not listed in the MLX-LM LoRA docs.
- **Heuristic:** Treat Qwen3 LoRA as experimental unless your pinned MLX-LM release explicitly lists Qwen3.

**MoE / larger Qwen-family**
- **Caveat:** MoE targeting can differ by architecture and is not documented for Qwen3 in MLX-LM. Do not assume module lists transfer from dense models.

## Data Formatting Rules

**Documented behavior** (MLX-LM LoRA docs)
- Datasets are JSONL. One JSON object per line.
- Supported formats: `chat`, `tools`, `completions`, `text`.
- `train.jsonl` is required for `--train`. `valid.jsonl` is optional. `test.jsonl` is required for `--test`.

### chat

```json
{"messages":[{"role":"system","content":"You are a helpful assistant."},{"role":"user","content":"Hello."},{"role":"assistant","content":"How can I help?"}]}
```

### tools

```json
{"messages":[{"role":"user","content":"What is the weather in San Francisco?"},{"role":"assistant","tool_calls":[{"id":"call_id","type":"function","function":{"name":"get_current_weather","arguments":"{\"location\": \"San Francisco, USA\", \"format\": \"celsius\"}"}}]}],"tools":[{"type":"function","function":{"name":"get_current_weather","description":"Get the current weather","parameters":{"type":"object","properties":{"location":{"type":"string","description":"The city and country, eg. San Francisco, USA"},"format":{"type":"string","enum":["celsius","fahrenheit"]}},"required":["location","format"]}}}]}
```

### completions

```json
{"prompt":"What is the capital of France?","completion":"Paris."}
```

### text

```json
{"text":"This is an example for the model."}
```

### When to use each

**Documented behavior**
- MLX-LM auto-detects format based on keys.

**Heuristic guidance**
- Use **chat** for instruction-following and structured outputs.
- Use **completions** for stable prompt-response pairs.
- Use **text** for raw continuation tasks.
- Use **tools** when you want the model to learn tool schemas and calls.

### Chat-template pitfalls

**Documented behavior**
- Hugging Face chat templates are applied for `chat`, `tools`, and `completions` when using HF datasets.

**Caveat**
- If a model requires a specific chat template and you bypass it, role formatting can break. Validate with a short inference test first.

## Prompt Masking

**Documented behavior**
- Default training computes loss for every token.
- `--mask-prompt` is supported only for `chat` and `completions` datasets.
- For `chat`, the final message is treated as the completion.

## Starter Configurations by Hardware Tier

**Heuristic guidance** (memory safety only)

### 32 GB
- Lower `max_seq_length` (1024 to 1536)
- Smaller LoRA `rank` (8 to 16)
- Fewer `num_layers` if needed (4 to 8)

### 48 GB
- `max_seq_length` 2048 is often feasible
- LoRA `rank` 16 to 32 if memory allows

### 64 GB+
- `max_seq_length` 2048 to 4096 if model supports it
- LoRA `rank` 32 if dataset is large and stable

## Recommended First-Run Defaults

**Documented behavior** (MLX-LM example config)
- `fine_tune_type: lora`
- `optimizer: adamw`

**Heuristic guidance**
- `batch_size: 1`
- `grad_accumulation_steps: 4`
- `iters: 200 to 500`
- `max_seq_length: 1024 to 2048`
- `grad_checkpoint: true` only if memory bound
- `mask_prompt: true` only for `chat` or `completions`

## Evaluation Protocol

**Documented behavior**
- `mlx_lm.lora --test` computes test-set perplexity.

**Heuristic guidance**
- For JSON outputs, track valid JSON rate and schema adherence.
- Track task metrics (accuracy/F1/recall) on a fixed validation set.
- Review a fixed failure set on every run.

## Common Failure Modes

**Heuristic guidance**
- Schema drift (missing keys, wrong types)
- Role confusion (assistant speaks as user)
- Overfitting (train loss down, validation quality flat or worse)
- Underfitting (both train and validation weak)

## Checklist Before Launching Training

**Documented behavior**
- `train.jsonl` must exist for `--train`.
- `valid.jsonl` enables validation loss.
- `test.jsonl` is required for `--test`.

**Heuristic guidance**
- Verify the model loads in MLX-LM with a short inference test.
- Record exact versions for reproducibility.
- Confirm dataset format matches the intended task.

## Minimal YAML Example (Illustrative)

```yaml
model: "mlx-community/Llama-3.2-1B-Instruct-bf16"
train: true
fine_tune_type: lora
optimizer: adamw
data: "mlx-community/WikiSQL"
seed: 0
num_layers: 16
batch_size: 4
iters: 1000
val_batches: 25
learning_rate: 1e-5
steps_per_report: 10
steps_per_eval: 200
grad_accumulation_steps: 1
resume_adapter_file: null
adapter_path: "adapters"
save_every: 100
test: false
test_batches: 100
max_seq_length: 2048
grad_checkpoint: false
lora_parameters:
  keys: ["self_attn.q_proj", "self_attn.v_proj"]
  rank: 8
  scale: 20.0
  dropout: 0.0
```

## Safer Memory-Constrained YAML Example (Illustrative)

```yaml
model: "mlx-community/Llama-3.2-1B-Instruct-bf16"
train: true
fine_tune_type: lora
optimizer: adamw
data: "mlx-community/WikiSQL"
seed: 0
num_layers: 4
batch_size: 1
iters: 600
val_batches: 10
learning_rate: 1e-5
steps_per_report: 20
steps_per_eval: 200
grad_accumulation_steps: 4
resume_adapter_file: null
adapter_path: "adapters"
save_every: 200
test: false
test_batches: 100
max_seq_length: 1024
grad_checkpoint: true
lora_parameters:
  keys: ["self_attn.q_proj", "self_attn.v_proj"]
  rank: 8
  scale: 20.0
  dropout: 0.0
```

## Do Not Assume

- That Qwen3 is supported for LoRA in your `mlx-lm` version.
- That chat format is always the correct dataset format.
- That `mask_prompt` applies to all dataset types.
- That a single learning rate works across datasets.
- That MoE target modules match dense model targets.

## What to Change First When You Run Out of Memory

**Documented behavior** (MLX-LM Memory Issues section)
1. Use QLoRA (quantized model)
2. Reduce `batch_size`
3. Reduce `num_layers`
4. Shorten examples or reduce `max_seq_length`
5. Enable `grad_checkpoint`
