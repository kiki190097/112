---
title: Humanlike Chat
colorFrom: indigo
colorTo: pink
sdk: static
app_file: index.html
pinned: false
fullWidth: true
short_description: Chat with the hosted Humanlike model.
models:
  - LessThanThreeAI/Gemma-4-31B-Humanlike-Chat-GGUF
  - LessThanThreeAI/Gemma-4-31B-Humanlike-Chat
  - LessThanThreeAI/Gemma-4-31B-Humanlike-Chat-FP8
  - LessThanThreeAI/Gemma-4-31B-Humanlike-Chat-GPTQ-Int4
---

# 112

This repository is the source of truth for the [Humanlike Chat](https://huggingface.co/spaces/kiki190097/Humanlike-Chat) Hugging Face Space. Pushes to `main` are mirrored to the Space by [`.github/workflows/sync-to-hub.yml`](.github/workflows/sync-to-hub.yml).

## Sync setup

1. Create a Hugging Face [access token](https://huggingface.co/settings/tokens) with write permission to `kiki190097/Humanlike-Chat` (a fine-grained token scoped to that Space is best).
2. In this GitHub repository, go to **Settings → Secrets and variables → Actions → New repository secret**, name it `HF_TOKEN`, and paste the token.
3. Push to `main`, or run the workflow manually from the **Actions** tab.

The sync mirrors files from this repository to the Space and removes Space files that no longer exist here, so keep all Space files in this repo. `.github/` and `.git/` are excluded from the sync.

---

# Humanlike Chat

Static chat client for the hosted OpenAI-compatible endpoint at `https://api.lessthanthreeai.com/v1`.

- Model: `gemma-4-31b-humanlike-chat`
- No API key required
- Optional system prompt for a persona, setting, or relationship, kept in the browser between reloads
- Thinking: off (default), low, medium, or high
- One conversation per page load; refreshing starts a new session
- Requests send only `model`, `messages`, `stream`, `max_tokens`, and `chat_template_kwargs`, so the endpoint defaults match the deployment gate

The service runs on scale-to-zero capacity. The first message after an idle period can take a few minutes while a worker starts, and the request stays connected while that happens. Later messages are fast until the worker shuts down after five idle minutes.
