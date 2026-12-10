---
layout: page
title: "LiteLLM: Open-Source LLM Gateway"
description: Merged contributor. Python
year: 2026
img: assets/img/litellm_cover.png
importance: 0
category: software
github: https://github.com/BerriAI/litellm
---

[LiteLLM](https://github.com/BerriAI/litellm) is an open-source gateway that routes requests across LLM providers with load balancing, retries and failover. I contribute to its router reliability and observability.

### Merged
- [#32309](https://github.com/BerriAI/litellm/pull/32309): router failover, so session affinity yields to deployments that already failed the request.

### In progress
- [#56095](https://github.com/BerriAI/litellm/pull/56095): count a streamed response that ends without a terminal event as a failed attempt, so the router retries it (bug [#54595](https://github.com/BerriAI/litellm/issues/54595)).
- [#54601](https://github.com/BerriAI/litellm/pull/54601): stream mock responses and honor `mock_delay` on the Responses API, for realistic load and failover testing.
- [#54598](https://github.com/BerriAI/litellm/issues/54598): secret redaction for prompts and tool-call arguments in the Datadog logger.
- [#54597](https://github.com/BerriAI/litellm/issues/54597): request-scoped deployment avoidance that takes effect before session affinity.

[My LiteLLM pull requests](https://github.com/BerriAI/litellm/pulls?q=author%3Aaidanasingh)
