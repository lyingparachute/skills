---
name: research
description: "Use when the user wants a topic researched against primary sources, docs or API facts gathered into a Markdown file, or reading work handed to a background agent."
---

Before deep research, check the `nlm-skill` "Existing notebooks" table; a notebook answer points to sources, and primary-source checks still apply.

Spin up a **background agent** to do the research, so you keep working while it reads. Start it with a fresh context window.

Its job:

1. Investigate the question against **primary sources** - official docs, source code, specs, first-party APIs - not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Return the findings in its final reply, citing each claim's source. It writes no file.

When it returns, you write its findings to a single Markdown file where the repo already keeps such notes; match the existing convention, and if there is none, put it somewhere sensible and say where.
