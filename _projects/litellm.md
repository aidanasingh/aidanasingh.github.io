---
layout: page
title: "LiteLLM: Open-Source LLM Gateway"
description: Fixes that keep AI apps running when a model provider fails
year: 2026
img: assets/img/litellm_cover.png
importance: 0
category: software
github: https://github.com/BerriAI/litellm
---

[LiteLLM](https://github.com/BerriAI/litellm) is an open-source AI gateway with more than 60,000 GitHub stars. Teams put it between their applications and model providers like OpenAI, Anthropic and Amazon Bedrock, so that one provider's outage doesn't have to become their own. I work mainly on what happens when a provider fails.

### Sessions keep working when a provider goes down

LiteLLM can keep a user's session on one deployment of a model, such as Claude on Amazon Bedrock, and it can fail over to another, such as Claude directly from Anthropic, when the first one breaks. Used together, the two features conflicted. When a session's deployment went down, its requests could skip a healthy deployment of the same model and land on the last-resort backup, or fail if there wasn't one.

Now those requests go to the healthy deployment, and the session returns to its original one after it recovers. I [reported the bug](https://github.com/BerriAI/litellm/issues/32308) and wrote [the fix](https://github.com/BerriAI/litellm/pull/32309), which merged in October 2026 with follow-up commits from a LiteLLM maintainer.

### Streaming apps can be tested without a live model

Mock responses let teams load test an app without calling, or paying for, a real model. On OpenAI's Responses API, mocks ignored both streaming and simulated delay, so a streaming app tested through the gateway got an error instead of a realistic response.

Now mocks stream their text and wait like a real model would. I [reported the problem](https://github.com/BerriAI/litellm/issues/54596) and [proposed a fix](https://github.com/BerriAI/litellm/pull/54601). A maintainer used the same approach in [the version that merged](https://github.com/BerriAI/litellm/pull/60720) in December 2026, which credits me as co-author.

### Still in progress

- [A fix, open for review](https://github.com/BerriAI/litellm/pull/56095), for responses that get cut off mid-stream on the Anthropic-format API. The router counts them as successes today; counting them as failures lets it move traffic off a deployment that keeps breaking.
- [A proposal](https://github.com/BerriAI/litellm/issues/54598) to redact passwords and keys from prompts and tool calls before they are logged to Datadog.
- [A proposal](https://github.com/BerriAI/litellm/issues/54597) to let an app steer a retry away from the deployment that just gave it a bad response.

[All my LiteLLM pull requests](https://github.com/BerriAI/litellm/pulls?q=author%3Aaidanasingh)
