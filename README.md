# Unsloth Studio & Ollama + Qwen4 on Kaggle

Run the exact [Unsloth Studio](https://unsloth.ai) web interface **or** an authenticated Ollama API server with **Qwen4-35B-A3B** (`hf.co/unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M`) on Kaggle's free **GPU T4 x2** sessions, exposed through a Cloudflare Tunnel with an **8-hour keep-alive loop** (preventing the 40-minute Kaggle idle timeout).

## Exact Model Name

- **Default Qwen4 model:** `hf.co/unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M`
- **Alternative abliterated Qwen4:** `hf.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF:Q4_K_M`

## Notebooks

- **`unsloth_studio_kaggle.ipynb`** — Runs the exact Unsloth Studio web interface on port `8899` (Kaggle's Jupyter uses `8888`) with Cloudflare Tunnel, URL/Model/API Key summary, first-login password, and the 8-hour keep-alive loop.
- **`qwen3_8_27b_heretic_abliterated_kaggle_ollama.ipynb`** — Runs Ollama + `hf.co/unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M` (64K context across 2× T4 GPUs) behind a local authenticated API key proxy (`127.0.0.1:11435` → `127.0.0.1:11434`), Cloudflare Tunnel, and the 8-hour keep-alive loop.

## Secrets & API Keys (Optional)

Add secrets under **Kaggle → Add-ons → Secrets** (or local `.env` — see `.env.example`):

| Secret Name | Purpose |
|---|---|
| `CLOUDFLARE_TUNNEL_TOKEN` | Cloudflare Tunnel token for a persistent named tunnel *(falls back to Quick Tunnel if unset)* |
| `CLOUDFLARE_API_KEY` | Fallback secret name if your tunnel token is stored here |
| `CLOUDFLARE_PUBLIC_URL` | Optional custom hostname URL (e.g. `https://llm.example.com`) |
| `OLLAMA_API_KEY` / `API_KEY` | Fixed Bearer API key for the Ollama auth proxy *(auto-generates `sk-...` per session if unset)* |
| `STUDIO_API_KEY` / `API_KEY` | Fixed session API key printed by Unsloth Studio notebook *(auto-generates `sk-...` per session if unset)* |

> **Security:** Never commit real keys or tokens to Git. `.gitignore` excludes `.env` files.

## What Gets Printed

Both notebooks print a ready-to-copy block after starting the tunnel and at the start of the 8-hour keep-alive cell:

- **URL / OpenAI Base URL:** `https://...` and `https://.../v1`
- **Model Name:** `hf.co/unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M`
- **API Key:** your secret key or the generated `sk-...` session key

For **Unsloth Studio**, you can also manage Studio API keys directly in the web UI under **Settings → API Keys**.

## Notes

- Run the final **Keep the server alive** cell (`HOURS = 8`, up to `12` on Kaggle) to prevent the 40-minute idle timeout, auto-restart the server if it stops, and print a heartbeat every 30 minutes.
- In `qwen3_8_27b_heretic_abliterated_kaggle_ollama.ipynb`, all requests through the Cloudflare URL must include `Authorization: Bearer <API_KEY>` (or `x-api-key: <API_KEY>`).
- If a model runs out of memory on 2× T4, try a smaller quant (e.g., `UD-IQ3_S`) or lower context length.
