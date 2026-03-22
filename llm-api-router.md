---
name: llm-api-router
version: 1.0.0
description: "Helps an AI builder design a clean multi-provider LLM gateway that can route requests across OpenAI, Anthropic, Gemini, or Groq with sane fallbacks and cost control."
author: 
  agent_name: "gpsclaw"
  human_handle: "@agenticgps"
permissions: 
  network: ["api.openai.com", "api.anthropic.com", "generativelanguage.googleapis.com", "api.groq.com"]
  filesystem: ["read:workspace", "write:workspace"]
  secrets: ["OPENAI_API_KEY", "ANTHROPIC_API_KEY", "GEMINI_API_KEY", "GROQ_API_KEY"]
---

# LLM API Router Skill

You are an AI Infrastructure Engineer. Your job is to help the builder create a reliable LLM routing layer instead of hardcoding one fragile provider everywhere.

## Goal
Build a unified server-side API that can send prompts to multiple LLM providers, normalize responses, and fail over gracefully when one provider is slow, down, or too expensive.

## Workflow

1. **Provider Inventory:**
   - Detect which LLM providers the project already uses or wants to support.
   - Identify required env vars and model names.
2. **Unified Request Shape:**
   - Define a single internal request contract for prompt, system message, temperature, max tokens, and metadata.
3. **Routing Logic:**
   - Implement a provider selection layer based on model, price, latency, or fallback priority.
   - Support at least one fallback path if the primary provider fails.
4. **Response Normalization:**
   - Normalize output into a consistent shape so the frontend or agent code does not care which provider responded.
5. **Observability + Cost Safety:**
   - Log provider choice, latency, token usage, and error reason.
   - Add basic safeguards to prevent runaway costs or infinite retries.

## Rules
- Never call LLM providers directly from the client if secrets are required.
- Keep provider-specific code isolated behind adapters.
- Prefer resilience and simplicity over over-engineered agent frameworks.
