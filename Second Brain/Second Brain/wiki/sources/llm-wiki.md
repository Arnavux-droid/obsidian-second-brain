---
title: "LLM Wiki"
source_type: article
author: "Andrej Karpathy"
source: "[[raw/llm-wiki]]"
source_url: "https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f"
captured: 2026-12-13
processed: 2026-12-13
raw_sha256: "7B674F06FEC917235C1B94A64AED45DF1840E154837EB5E1810BBA195B5BBB28"
tags: [source, llm-wiki, knowledge-management]
---
# LLM Wiki

## Summary

Karpathy proposes a personal knowledge base that an LLM incrementally maintains instead of repeatedly rediscovering information from raw documents at question time. The result is a persistent, interlinked wiki whose summaries and cross-references compound as new sources are added. [[raw/llm-wiki|Source]]

The model has three layers: immutable raw material, an LLM-written wiki, and a schema file that tells the agent how to ingest sources, answer questions, and maintain the wiki. [[raw/llm-wiki#Architecture|Architecture]]

## Operating model

- **Ingest:** summarize a new source, update related pages, record conflicts, update the index, and log the change.
- **Query:** navigate from the index to relevant pages, synthesize an answer with citations, and save reusable answers back into the wiki.
- **Lint:** look for contradictions, stale claims, orphan pages, missing links, and evidence gaps. [[raw/llm-wiki#Operations|Operations]]

## Related

- [[wiki/concepts/llm-wiki|LLM wiki]]
- [[wiki/concepts/ai-second-brain|AI second brain]]
- [[wiki/entities/andrej-karpathy|Andrej Karpathy]]
- [[wiki/analyses/building-this-vault|Building this vault]]
