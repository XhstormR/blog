---
title: LiteLLM
date: 2026-11-09T16:40:36+08:00
author: XhstormR
tags:
    -
---

<!--more-->

> https://github.com/BerriAI/litellm

## CLI

```yaml
# uv tool install 'litellm[proxy]' --with socksio --with prisma
# litellm --config config.yaml --host 127.0.0.1 --port 4000

model_list:
    - model_name: test-model
      litellm_params:
          model: openai/openai/gpt-5.5
          api_base: https://litellm.xxx.xxx.net
          api_key: sk-xxxxxx
          additional_drop_params: ["reasoning"]

litellm_settings:
    drop_params: True

general_settings:
    master_key: os.environ/LITELLM_API_KEY
    trusted_proxy_ranges: []
```

## Docker Compose

- https://github.com/BerriAI/litellm/blob/main/docker/docker-compose.quickstart.yml

## Reference

- https://github.com/cheaper-inference/OmniRoute
- https://github.com/yetone/magpie
