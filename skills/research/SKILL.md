---
name: research
description: Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
---

Do the research in the current session. Use a **background agent** when the question needs a lot of reading and you have other work to do while it reads.

The job:

1. Investigate the question against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Write the findings to a single Markdown file, citing each claim's source.
3. Save it to the consuming repo's docs, where the repo already keeps such notes; match the existing convention (e.g. `docs/research/` or the repo's report convention), and if there is none, default to `docs/research/` and say where.

The research is done when each part of the question has an answer with its primary source, or is marked "not found" with the sources you checked.
