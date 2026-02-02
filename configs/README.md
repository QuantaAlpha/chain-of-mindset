# Configuration Guide

This directory contains example configuration files. Copy them and remove the `.example` suffix to use.

## Quick Start

```bash
# Copy example configs
cp meta_llm_config.example.json meta_llm_config.json
cp gate_config.example.json gate_config.json
cp mindset_llm_config.example.json mindset_llm_config.json
cp image_config.example.json image_config.json  # Optional, for image generation
```

Then edit each file and replace `YOUR_API_KEY_HERE` with your actual API key.

## Configuration Files

| File | Purpose | Required |
|------|---------|----------|
| `meta_llm_config.json` | Meta-reasoning orchestrator (main loop) | ✅ Yes |
| `gate_config.json` | Context gate (information filtering) | ✅ Yes |
| `mindset_llm_config.json` | Mindset experts (Algorithmic, Divergent, etc.) | ✅ Yes |
| `image_config.json` | Image generation (for Spatial mindset) | ❌ Optional |

## Supported Providers

### OpenAI
```json
{
    "client_type": "openai",
    "model": "gpt-4o",
    "api_key": "sk-...",
    "base_url": "https://api.openai.com/v1"
}
```

### Azure OpenAI
```json
{
    "client_type": "azure",
    "model": "gpt-4o",
    "api_key": "...",
    "base_url": "https://YOUR_RESOURCE.openai.azure.com/",
    "api_version": "2024-02-15-preview"
}
```

### OpenRouter (Multiple Providers)
```json
{
    "client_type": "openai",
    "model": "anthropic/claude-3.5-sonnet",
    "api_key": "sk-or-v1-...",
    "base_url": "https://openrouter.ai/api/v1"
}
```

### Local vLLM / Ollama
```json
{
    "client_type": "openai",
    "model": "Qwen3-VL-32B-Instruct",
    "api_key": "EMPTY",
    "base_url": "http://localhost:8000/v1"
}
```

## Configuration Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `client_type` | API client type (`openai`, `azure`) | `openai` |
| `model` | Model name | - |
| `api_key` | API key | - |
| `base_url` | API endpoint | - |
| `temperature` | Sampling temperature | `0.7` |
| `max_tokens` | Max tokens per response | `8192` |
| `timeout` | Request timeout (seconds) | `180` |
| `stop_strategy` | Stop token handling (`native`, `manual`) | `native` |
| `max_turns` | Max conversation turns | `40` |
