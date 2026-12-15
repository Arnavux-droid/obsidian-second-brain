---
title: "Building this vault"
sources:
  - "[[wiki/sources/llm-wiki]]"
  - "[[wiki/sources/build-an-ai-second-brain-knowledge-base]]"
tags: [analysis, setup]
---
# Building this vault

## What the sources agree on

This vault should preserve source material in `raw/`, compile useful information into linked Markdown under `wiki/`, and use [[AGENTS]] as the maintenance schema. Each ingest updates the catalog and chronological log. [[wiki/sources/llm-wiki|LLM Wiki]]

Obsidian Web Clipper is a convenient way to add articles and YouTube transcripts to `raw/`. An agent processes those captures when asked; it is responsible for summaries, links, and ongoing maintenance. [[wiki/sources/build-an-ai-second-brain-knowledge-base|Build An AI Second Brain Knowledge Base]]

## Current design

The current vault follows the minimal LLM Wiki structure. CRM, journaling, scheduled automation, local search, and GitHub backup are possible additions, but no source establishes that they are necessary for the core system. This is an implementation choice based on the two sources.

## Next step

Add new material to `raw/`, then request ingestion. The agent should create only the pages that improve retrieval or understanding and should keep evidence linked to source summaries.
