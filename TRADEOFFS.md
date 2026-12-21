# Trade-offs

The design decisions behind Suction, the thought-capture app (v1 shipped as the Siphon artifact). Each entry records what was chosen, what it cost and when to revisit it, so any one of them can be explained in under a minute.

## Index

| # | Decision | Area | Status |
|---|---|---|---|
| T1 | Ship v1 as a Claude artifact, not a native app | Product | Active for v1 |
| T2 | Match thoughts with keywords and a small model, no embeddings, in v1 | AI | Superseded by T7 |
| T3 | Blank canvas as the home page | UX | Active |
| T4 | Ask before merging similar thoughts | UX | Active |
| T5 | Tauri 2 with a Rust core for the standalone app | Architecture | Planned |
| T6 | One SQLite file for text, keywords and vectors | Data | Planned |
| T7 | On-device embeddings instead of an embeddings API | AI | Planned |
| T8 | Free language models instead of a paid API | AI | Planned |
| T9 | Reach Claude through an MCP server, not from inside the app | Integrations | Planned |
| T10 | Build dictation on Handy instead of from scratch | Capture | Planned |

Status values: **Planned** (decided, not built), **Active** (built and in use), **Superseded by Tn**.

## Commands

- **Claude Code:** `/tradeoff <the decision>` adds a new entry or updates an existing one. `/tradeoff-check` reviews the whole file and fixes format problems without touching anyone's reasoning.
- **Any other AI (Claude chat, ChatGPT, Cursor):** paste this, with your decision filled in:

  > Add a trade-off to TRADEOFFS.md for: <the decision>. Read the whole file first and follow its rules and template exactly. If the decision is already logged, update that entry instead of adding a new one. Ask me for any field you can't fill from what I've told you. Show me only the new or changed entry and its index row.

## Rules for adding an entry

These apply to people and AI assistants alike.

1. **One decision per entry.** If it's already logged, update that entry. If a new decision reverses an old one, set the old Status to `Superseded by Tn` and add a new entry. Never rewrite or delete old reasoning.
2. **Only real choices.** At least two options were actually considered. Bug fixes, renames and routine tasks don't belong here.
3. **Use the template exactly**, in its field order. Keep each field to 1 to 3 sentences and the whole entry under about 180 words.
4. **Every entry has a Cost.** If nothing got worse, it wasn't a trade-off.
5. **Facts over adjectives.** Use numbers (latency, limits, counts, prices) and real examples from this project. Don't invent numbers: write `TBD: <what to measure>` instead.
6. **Append, don't reshuffle.** A new entry takes the next number, goes at the end of Entries and gets its Index row in the same change. Don't reorder or renumber anything.
7. **Link the sources** a decision relied on (docs, pricing pages, issues) on the Sources line.
8. **Plain language.** Past tense for what was decided, no marketing words, no emoji.

## Template

```markdown
### Tn. Decision in a few words
**Date:** YYYY-MM-DD · **Area:** Product | UX | Architecture | Data | AI | Integrations | Capture · **Status:** Planned | Active | Superseded by Tn

- **Context:** the problem that forced a choice.
- **Options:** A, ...; B, ...; C, ...
- **Decision:** what was chosen.
- **Why:** the one to three reasons that decided it.
- **Cost:** what got worse or harder.
- **Revisit when:** the signal that would change the answer.
- **Interview line:** one sentence to say out loud.
- **Sources:** links, or "none".
```

## Entries

### T1. Ship v1 as a Claude artifact, not a native app
**Date:** 2026-12-08 · **Area:** Product · **Status:** Active for v1

- **Context:** I wanted to replace Notion for quick thoughts and test whether a "dump it and it sorts itself" habit would stick before building a real app.
- **Options:** A, a native Mac app from day one; B, a web app with its own backend; C, a Claude artifact installed as a Mac app.
- **Decision:** C. The artifact (Siphon) uses the platform's database, model calls, dictation, connectors and desktop install.
- **Why:** storage, AI and integrations came built in, so the first version shipped in days with no backend and no API bill.
- **Cost:** it runs only inside Claude, has no embeddings, and gives little control over the window (a drag strip once made the Mac app's header unclickable).
- **Revisit when:** the habit sticks and sorting hits the platform's limits, as both did by 2026-12-20 (T5 to T10).
- **Interview line:** I shipped the smallest thing that tested the habit, then planned a rebuild once real data showed where it broke.
- **Sources:** none.

### T2. Match thoughts with keywords and a small model, no embeddings, in v1
**Date:** 2026-12-08 · **Area:** AI · **Status:** Superseded by T7

- **Context:** each new thought had to be matched to earlier thoughts and to a topic.
- **Options:** A, embeddings from an API; B, BM25 keyword ranking plus a fast Claude model that reads the candidate topics; C, keyword ranking alone.
- **Decision:** B.
- **Why:** it needed no setup inside the artifact, and the model could pick among candidate topics by name.
- **Cost:** shared words beat meaning. A links-and-resources hub was filed under the Instagram Scraper topic, and one sentence was split into 4 thoughts across 3 topics.
- **Revisit when:** misfiles show up in real use. They did, so v2 matches on meaning with on-device embeddings (T7).
- **Interview line:** keyword search can't tell two projects apart when they share words, so the fix was meaning-based retrieval plus a human check.
- **Sources:** none.

### T3. Blank canvas as the home page
**Date:** 2026-12-16 · **Area:** UX · **Status:** Active

- **Context:** the first home screen was a dashboard, but capture is the action that happens most.
- **Options:** A, a dashboard with a capture box; B, a blank page with a small logo and the other pages in the header.
- **Decision:** B, with the to-do page cut down to a plain checklist that links to All thoughts and Plan my day.
- **Why:** it's the shortest path from opening the app to typing, and Enter or ⌘Enter files the thought.
- **Cost:** nothing shows status on open; tasks and the plan sit one click away.
- **Revisit when:** I open the app mainly to check tasks rather than to write.
- **Interview line:** I designed the screen around the most frequent action and moved everything else one click away.
- **Sources:** none.

### T4. Ask before merging similar thoughts
**Date:** 2026-12-20 · **Area:** UX · **Status:** Active

- **Context:** v1 merged a new thought into an old one when they looked alike, which could swallow a different idea.
- **Options:** A, auto-merge above a similarity threshold, with Undo; B, ask every time: Same, Related or Separate; C, don't detect repeats.
- **Decision:** B. Nothing merges without a Same answer, Related links both thoughts, and Separate is remembered so the pair is never asked about again.
- **Why:** a wrong merge loses an idea silently, while a question costs one click. Repeats also matter because they raise a thought's priority.
- **Cost:** more interruptions. The card can be put off with Later, which adds a pending queue.
- **Revisit when:** the answer log shows high-similarity pairs almost always get Same; then auto-merge above that score, with Undo.
- **Interview line:** when automation can destroy information, I turn it into a one-click human decision and log the answers to tune the threshold.
- **Sources:** none.

### T5. Tauri 2 with a Rust core for the standalone app
**Date:** 2026-12-20 · **Area:** Architecture · **Status:** Planned

- **Context:** v2 runs outside Claude and needs a global hotkey, a local database, a background organizer and an MCP server.
- **Options:** A, Electron; B, SwiftUI; C, Tauri 2 with a Rust core and a web interface.
- **Decision:** C.
- **Why:** v1's HTML views port over and the app stays small. The Rust core runs search, the organizer queue and the MCP server off the interface thread, and Tauri's global shortcut plugin covers macOS, Windows and Linux.
- **Cost:** two languages (Rust and TypeScript), plus a small Swift helper to reach Apple's Foundation Models (T8).
- **Revisit when:** the app stays Mac-only and the Swift helper keeps growing; then SwiftUI would be simpler.
- **Interview line:** I kept the web interface I'd already validated, put the heavy work in Rust, and accepted a Swift bridge for Apple's models.
- **Sources:** [Tauri global shortcut plugin](https://v2.tauri.app/plugin/global-shortcut/)

### T6. One SQLite file for text, keywords and vectors
**Date:** 2026-12-20 · **Area:** Data · **Status:** Planned

- **Context:** thoughts, links between them, a keyword index and embeddings have to stay in step and be easy to back up.
- **Options:** A, SQLite with FTS5 and sqlite-vec in one file; B, SQLite plus a separate vector store such as LanceDB; C, Postgres.
- **Decision:** A.
- **Why:** one file to back up and export. At personal scale (about 10,000 thoughts) exact vector search is fast, so no approximate index is needed.
- **Cost:** sqlite-vec is pre-1.0 and warns of breaking changes, so its version is pinned. It won't scale to millions of vectors without an index.
- **Revisit when:** search p95 passes 100 ms, or sync needs a server database.
- **Interview line:** I chose the boring single-file store because a personal app doesn't need a vector database.
- **Sources:** [sqlite-vec](https://github.com/asg017/sqlite-vec)

### T7. On-device embeddings instead of an embeddings API
**Date:** 2026-12-20 · **Area:** AI · **Status:** Planned

- **Context:** keyword matching misfiled ideas (T2), so matching had to work on meaning.
- **Options:** A, an embeddings API; B, a small model shipped in the app and run through ONNX Runtime: a MiniLM-class model, EmbeddingGemma (308M parameters) or jina-embeddings-v5-text-nano (239M).
- **Decision:** B, with the model picked by an eval set built from real misfiles.
- **Why:** it's free, offline and private, so search and the repeat check work with networking off.
- **Cost:** a bigger download, an evaluation step, and a background re-embed whenever the model changes.
- **Revisit when:** no on-device model reaches the 90% project-sorting target on the eval set.
- **Interview line:** embeddings fixed the meaning problem, and running them locally kept it free and private.
- **Sources:** [EmbeddingGemma announcement](https://developers.googleblog.com/en/introducing-embeddinggemma/)

### T8. Free language models instead of a paid API
**Date:** 2026-12-20 · **Area:** AI · **Status:** Planned

- **Context:** splitting dumps, titles, project sorting, plans and Ask need a language model, and I didn't want a per-token bill.
- **Options:** A, a paid API with my own key; B, embeddings only, no language model; C, free models: Apple's on-device model, then Apple's model on Private Cloud Compute, then an open 4B model, with free cloud tiers as an opt-in.
- **Decision:** C, behind one router that falls back to embeddings-only sorting when no model is available.
- **Why:** no API cost, and the default path never leaves the Mac.
- **Cost:** the on-device context is 4,096 tokens (8,192 on newer devices), so prompts carry only the top 10 candidates. Private Cloud Compute has a daily per-user limit and needs the App Store Small Business Program plus an entitlement.
- **Revisit when:** on-device sorting scores under 90% on the eval set, or the Private Cloud Compute entitlement isn't granted.
- **Interview line:** I designed for the cheapest model that passes the eval, with retrieval keeping prompts small.
- **Sources:** [Accessing Private Cloud Compute](https://developer.apple.com/private-cloud-compute), [WWDC26: Build with the new Apple Foundation Model on Private Cloud Compute](https://developer.apple.com/videos/play/wwdc2026/319/)

### T9. Reach Claude through an MCP server, not from inside the app
**Date:** 2026-12-20 · **Area:** Integrations · **Status:** Planned

- **Context:** I wanted Claude to read and write my thoughts on my Claude subscription, without API tokens.
- **Options:** A, call Claude from the app with an API key; B, sign in to the app with my Claude account; C, run an MCP server that Claude apps connect to.
- **Decision:** C: a local server for Claude Desktop first, and later a remote connector for other devices.
- **Why:** usage counts against my Claude plan, and B isn't allowed: Anthropic doesn't let third-party apps offer claude.ai login unless approved.
- **Cost:** Claude acts only when I ask in a chat, so it can't sort in the background. A remote connector needs a public HTTPS server on port 443.
- **Revisit when:** sync adds a hosted backend, which could also host the remote connector.
- **Interview line:** I exposed the app as a tool so the user's own Claude plan does the reasoning, instead of paying for tokens in the app.
- **Sources:** [Custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)

### T10. Build dictation on Handy instead of from scratch
**Date:** 2026-12-20 · **Area:** Capture · **Status:** Planned

- **Context:** I want Wispr Flow-style dictation (hold a key, speak, the text appears) without a subscription.
- **Options:** A, pay for Wispr Flow; B, build on Handy (MIT license, Tauri and Rust, offline Whisper and Parakeet models); C, build on VoiceInk (GPLv3, Swift); D, Apple's speech framework alone.
- **Decision:** B, reusing its recording, voice detection and transcription parts inside Suction.
- **Why:** it's the same stack as T5, works offline, and MIT allows reuse in any app. VoiceInk's GPLv3 would require Suction to be released under GPLv3 if its code were copied in and the app distributed.
- **Cost:** speech-model downloads, keeping up with upstream changes, and macOS permission prompts for the microphone and for pasting into other apps.
- **Revisit when:** Apple's built-in speech recognition is accurate enough for my voice, which would remove the model download.
- **Interview line:** I reused an MIT-licensed engine on the same stack, and checked the license before choosing it.
- **Sources:** [Handy](https://github.com/cjpais/Handy), [VoiceInk](https://github.com/Beingpax/VoiceInk)
