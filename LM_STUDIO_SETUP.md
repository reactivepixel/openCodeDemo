# LM Studio + OpenCode Setup Guide (Qwen3.5-0.8B)

Set up OpenCode to use a locally running Qwen3.5-0.8B model through LM Studio.

## Prerequisites

- [LM Studio](https://lmstudio.ai/) installed on your machine
- [OpenCode](https://opencode.ai/) installed (`curl -fsSL https://opencode.ai/install | bash`)

## Step-by-Step Setup

### 1. Download the Model in LM Studio

1. Open the **LM Studio** application.
2. Go to the **Discover** tab (magnifying glass icon).
3. Search for `Qwen3.5-0.8B-GGUF`.
4. Select `lmstudio-community/Qwen3.5-0.8B-GGUF` from the results.
5. Choose a quantization (e.g. `Q4_K_M`) and click **Download**.
6. Wait for the download to complete.

### 2. Load the Model and Start the Server

1. Go to the **Developer** tab (code brackets icon `<>`) in LM Studio.
2. In the model dropdown at the top, select the Qwen3.5-0.8B model you just downloaded.
3. The local server starts automatically on `http://localhost:1234`.
4. Verify the status bar shows **Server running** with the green indicator.

### 3. Create the OpenCode Config

In your project directory, create (or edit) an `opencode.json` file:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "lmstudio": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "LM Studio (local)",
      "options": {
        "baseURL": "http://127.0.0.1:1234/v1"
      },
      "models": {
        "lmstudio-community/Qwen3.5-0.8B-GGUF": {
          "name": "Qwen3.5-0.8B (local)",
          "limit": {
            "context": 32768,
            "output": 4096
          }
        }
      }
    }
  }
}
```

> The model ID in `models` must match the model identifier shown in LM Studio.
> Adjust `context` and `output` limits based on your available RAM.

### 4. Connect the Provider in OpenCode

1. Open your terminal in the project directory and run `opencode`.
2. Inside the OpenCode TUI, type:
   ```
   /connect
   ```
3. Scroll down and select **Other**.
4. Enter `lmstudio` as the provider ID (must match the key in your `opencode.json`).
5. When prompted for an API key, enter any placeholder value (e.g. `local`) -- LM Studio does not require authentication by default.

### 5. Select the Model

1. Inside the OpenCode TUI, type:
   ```
   /models
   ```
2. Select **Qwen3.5-0.8B (local)** from the list.
3. You are now using your local model. Start prompting.

## Verify It Works

Send a simple prompt in OpenCode like:

```
What is 2 + 2?
```

If you get a response, the setup is working. If you see a connection error, check that LM Studio's server is still running in the Developer tab.

## Troubleshooting

### Connection Refused

- Make sure LM Studio is open and the server is running in the **Developer** tab.
- Confirm the port matches -- LM Studio defaults to `1234`. Check the URL shown in LM Studio's Developer tab and update `baseURL` in `opencode.json` if different.

### Model Not Showing in /models

- The provider ID in `opencode.json` (`"lmstudio"`) must exactly match what you entered during `/connect`.
- Make sure your `opencode.json` is in the current project directory (or in `~/.config/opencode/opencode.json` for global config).

### Slow or No Response

- Qwen3.5-0.8B is a small model. Responses may be limited in quality but should be fast.
- If responses hang, check that the model is actually loaded in LM Studio (visible in the Developer tab dropdown).
- Try reducing `context` limit in your config if you are running low on RAM.

### LM Studio Port Conflict

If port `1234` is already in use, change the port in LM Studio's Developer tab settings, then update `baseURL` in `opencode.json` to match.

## Notes

- No API key or cloud account is needed. Everything runs locally.
- The model ID in `opencode.json` must match what LM Studio reports. Check the Developer tab for the exact identifier.
- For a more capable coding experience, consider a larger model like `Qwen3.5-9B-GGUF` if your hardware allows it.
