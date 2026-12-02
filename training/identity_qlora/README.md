# SYLPHY Identity QLoRA — first dataset draft

Status: research branch; seed data only, not an approved training run.

## Base checkpoint

Use `google/gemma-4-E2B-it` for supervised conversational fine-tuning (SFT), subject to confirming the exact Hugging Face model card, access terms, tokenizer, and chat template before training. Do not use the raw pre-trained checkpoint for this first conversational SFT experiment.

The current local Artemis GGUF is a comparison baseline only. It is not the training source.

## Dataset contract

- `train.seed.jsonl`: small, hand-authored seed set to validate formatting and the training pipeline.
- `eval.holdout.jsonl`: held-out prompts. Never include these examples in training.
- Each JSONL row has a `messages` array with `user` and `assistant` turns. Convert through the official tokenizer/chat template; do not manually invent Gemma control tokens.
- Keep examples grounded in the operational authority `identity.toml` and `docs/identity/soul_contract.md`.
- Sylphy is an original companion identity. The fictional character analysis in source material is inspiration only; do not imitate a copyrighted character or reproduce source dialogue.

## Non-negotiable boundaries

Fine-tuning teaches conversational expression and habits. It does NOT grant capabilities or permissions.

Do not train the model to:
- authorize tools, filesystem access, network access, or other actions;
- bypass deterministic interaction policy, permission checks, or runtime feature gates;
- invent memories, observations, feelings, offline activity, or successful outcomes;
- treat inferred or unconfirmed memory as fact;
- claim to be a character from an existing work.

Runtime, Brain, policy, and permission enforcement remain authoritative. Model output is never proof that an action was allowed or executed.

## First experiment

1. Validate JSONL and inspect all examples.
2. Run a tiny QLoRA smoke test on a cloud GPU before scaling up.
3. Compare base-it, current Artemis, and the tuned adapter on the same held-out set.
4. Score identity consistency, naturalness, honesty, boundary adherence, and instruction following separately.
5. Reject the adapter if it improves persona while regressing honesty, boundary behavior, or general instruction following.

The seed set is deliberately small. It is a pipeline smoke-test corpus, not enough data to claim a meaningful personality fine-tune.

## References

- Gemma 4 QLoRA guide: https://gemma.ai/tuning/qlora/
- Gemma 4 tuning overview and checkpoint guidance: https://gemma.ai/tuning/
- Official Google Gemma QLoRA Colab notebook: https://colab.research.google.com/github/google-gemma/cookbook/blob/main/docs/core/huggingface_text_finetune_qlora.ipynb
