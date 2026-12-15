---
title: "Build An AI Second Brain Knowledge Base (Step-By-Step)"
source_type: youtube
channel: "Matt Wolfe"
source: "[[raw/Build An AI Second Brain Knowledge Base (Step-By-Step)]]"
source_url: "https://www.youtube.com/watch?v=yke4fLQUsh4&t=600s"
published: 2026-05-06
captured: 2026-12-13
processed: 2026-12-13
raw_sha256: "0E7DA14F8FA39EF2181C2C239FB61532534C56122DD7D081E222B8EA074F9E9D"
tags: [source, youtube, second-brain]
---
# Build An AI Second Brain Knowledge Base

## Summary

Matt Wolfe shows a practical implementation of an AI-assisted personal knowledge system: Web Clipper captures articles and YouTube transcripts into `raw/`; an agent summarizes them, extracts entities and concepts, and cross-links the wiki; the user can then query the accumulated knowledge. [[raw/Build An AI Second Brain Knowledge Base (Step-By-Step)#The System Overview|1:17–5:59]]

The video treats the wiki, a CRM, and journaling as optional layers around a central knowledge base. It recommends adapting the system to the material a person actually wants to manage, such as study notes, workouts, or recipes. [[raw/Build An AI Second Brain Knowledge Base (Step-By-Step)#The System Overview|1:17–2:30]]

## Implementation points

- Obsidian is used to browse Markdown files; Web Clipper saves source content, including YouTube transcripts, into `raw/`. [[raw/Build An AI Second Brain Knowledge Base (Step-By-Step)#Tools Needed|8:52–9:20]]
- The video explicitly uses Karpathy's LLM Wiki as the foundation and adds personal CRM and journaling ideas. [[raw/Build An AI Second Brain Knowledge Base (Step-By-Step)#Karpathy LLM Wiki Concept|8:06–8:27]]
- The agent should process raw sources only when asked or scheduled; a clip arriving in `raw/` does not update the wiki by itself. [[raw/Build An AI Second Brain Knowledge Base (Step-By-Step)#The Buildout|14:12–15:04]]
- An optional automation can periodically process unprocessed raw sources. A private GitHub repository is suggested as a backup option. [[raw/Build An AI Second Brain Knowledge Base (Step-By-Step)#Automating The Wiki Linking|29:11–31:28]]

## Limitations

The CRM, journal, automation, and GitHub backup are examples from the video, not required parts of this vault. The video includes a sponsored segment about OpenClaw and Hostinger; it is not used as a source for this vault's architecture.

## Related

- [[wiki/concepts/ai-second-brain|AI second brain]]
- [[wiki/concepts/llm-wiki|LLM wiki]]
- [[wiki/entities/matt-wolfe|Matt Wolfe]]
- [[wiki/analyses/building-this-vault|Building this vault]]
