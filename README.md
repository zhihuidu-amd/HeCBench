# Model-Ready Autoscaling for LLM Serving

This repository contains the PR branch `feat/readiness-stages-endpoint` for 
[vllm-project/vllm](https://github.com/vllm-project/vllm).

## Files Changed

- `vllm/entrypoints/serve/instrumentator/health.py` — adds `/readiness/stages` endpoint
- `docs/source/features/readiness_stages.md` — documentation

## Full Controller Implementation

See: https://github.com/AMD-AIOSS/model-ready-autoscaling-llm

## Paper

"Minimizing Elasticity Loss in LLM Serving with Readiness-Stage and Downscale Policy", HiPC 2026
