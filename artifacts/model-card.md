---
language:
- en
pipeline_tag: text-generation
datasets:
- roneneldan/TinyStories
tags:
- pytorch
- nanogpt
- transformer
- trained-from-scratch
---

# NanoGPT TinyStories 51M

A 51-million-parameter GPT-style language model trained from random initialization on TinyStories, reproducing the original NanoGPT training tutorial using Hugging Face Jobs.

## Model configuration

| Parameter | Value |
|---|---|
| Parameters | ~51M |
| Transformer layers | 8 |
| Attention heads | 8 |
| Embedding dimension | 512 |
| Context length | 512 |
| Vocabulary size | 50,257 |
| Tokenizer | GPT-2 |
| Framework | PyTorch |

## Training results

| Metric | Value |
|---|---|
| GPU | NVIDIA A100 80 GB |
| Training steps | 57,860 |
| Tokens processed | ~474 million |
| Training duration | 28m 41s |
| Total GPU job runtime | 31m 51s |
| Estimated compute cost | $1.33 |
| Last logged training loss | 1.258 |

## Reproduction and training evidence

- [GitHub repository](https://github.com/sevastopaul2047/nanogpt-jobs)
- [Training logs](https://github.com/sevastopaul2047/nanogpt-jobs/blob/master/artifacts/training.log)
- [Job metadata](https://github.com/sevastopaul2047/nanogpt-jobs/blob/master/artifacts/job.json)
- [Hugging Face training job](https://huggingface.co/jobs/sevastopaul2041/6b15b17c5f905d9800622ea9)

## Usage

```bash
git clone https://github.com/sevastopaul2047/nanogpt-jobs.git
cd nanogpt-jobs
hf download sevastopaul2041/nanogpt-tinystories-51m model.pt --local-dir out
uv run --with-requirements requirements.txt sample.py "Once upon a time"
```

The checkpoint requires the custom PyTorch architecture provided in the GitHub repository. It is not directly compatible with Transformers' `from_pretrained()`.

## Example generation

**Prompt:** In 2026, OpenAI released GPT-6, a model that

**Generated completion:** was very heavy. He was so proud of himself, he couldn't stop smiling. He knew he'd made the most amazing discovery ever!

## Limitations

The model is trained primarily to generate simple children's stories. It may produce repetition, grammatical errors, fictional claims and inconsistent narratives. No formal validation benchmark has been conducted.

## Attribution

This is an independent training reproduction of the [original NanoGPT Jobs implementation](https://github.com/scienceetonnante/nanogpt-jobs). The architecture and training algorithm remain unchanged.

Training dataset: [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories).