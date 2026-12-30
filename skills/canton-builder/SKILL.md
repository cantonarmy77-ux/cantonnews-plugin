---
name: canton-builder
description: Find developer guidance for building on the Canton Network. Use when someone wants to start building on Canton, write or test Daml, set up AI coding tools for Canton, run a validator, or find Canton engineering jobs and grants coverage.
---

# Building on Canton

1. Call `search_cantonnews` with `types: ["guide", "learn"]` and the task in plain words.
2. Read the guide with `get_article`. Long guides return the ids of their sections, so open the section that fits. Keep code blocks exactly as written.
3. Link the guide, and the official documentation it points to. If the two disagree, the official documentation wins.
4. For AI coding tools, read `/build/guides/build-with-ai` first. It covers the Canton Docs server and the Daml skill, and the checks to run on generated code.

Say which steps come from the guide and which are your own suggestion. Generated Daml must be compiled and tested before anyone relies on it.

For work in the ecosystem, use `find_canton_jobs`. It lists open roles only, with the employer and the application link.
