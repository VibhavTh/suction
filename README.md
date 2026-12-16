# Suction

A place to empty your head. You write (or speak, paste, or photograph) whatever is on your mind, and Suction pulls it away and sorts it: each thought gets a topic and a kind, repeats merge and rise in priority, tasks land on a checklist, and Claude plans your day and answers questions about your notes.

**Status:** v1 runs as a Claude artifact that you install as a desktop app. A standalone app with its own storage is next (see [Roadmap](#roadmap-standalone-v2)).

**Name:** the project is now called Suction. The v1 app inside Claude is still titled **Siphon**, so the buttons, folders and file names below use that name, exactly as the app shows them.

## Install v1

You need the Claude desktop app, signed in to the account that owns the artifact. v1 is built for macOS; on Windows and Linux it installs the same way, with fewer desktop extras.

1. Open the artifact in the Claude desktop app: <https://claude.ai/artifact/VJ2go8phj3UNA1sRE24ePb>
2. Choose **Install as app** from the artifact's menu. You can also press **Install Siphon as a Mac app** in Siphon's own Settings (⚙, then Mac app).
3. Open Siphon from the Dock or Applications.
4. On first use, allow Claude when asked: it sorts new thoughts, breaks them into steps, plans your day and answers recall questions. Allow the microphone if you want to use Speak.
5. Optional desktop extras: in ⚙ Settings, under Mac app, press **Turn these on** for:
   - ⌥⇧Space, which opens Siphon's blank page from any app
   - a menu bar item
   - a notification when a thought keeps coming back

   **Keep a Markdown copy** writes `Siphon.md` and `siphon.json` to `~/Documents/Siphon` after every change.
6. Optional Gmail suggestions: in ⚙ Settings, turn on **Watch Gmail**. This needs the Gmail connector in claude.ai (Settings, Connectors). Siphon checks every 10 minutes while open and only suggests to-dos; nothing is added until you accept one.
7. Optional Crest tabs: when the Crest browser's MCP server is running on your Mac, a **Tab** button appears in the Write footer to save a tab with a one-line gist.

**Updates:** the installed app follows the artifact, so a new published version shows up on its own. Changes to the window itself (title bar, drag area) take effect after you quit Siphon (⌘Q) and reopen it.

**Sharing:** the artifact link opens only for its owner. v1 is single-user by design: its storage lets only the artifact's owner read and write. Multi-user support belongs to the standalone app.

## Using it

| Page | What it's for |
| --- | --- |
| **Write** (opens first) | A blank page. Write anything; Enter or ⌘↵ siphons it and Siphon splits it into separate thoughts. The footer has Speak, Scan (photos of paper notes), Paste (a ChatGPT or Claude chat, or an email) and Tab (Crest). |
| **To do** | A plain checklist of tasks, events and anything due or pinned, sorted by priority. Add a to-do at the bottom; checked items collapse into "done today". Links to the two pages below. |
| **Today's plan** | Claude's plan for the day: one focus line, Do now (with why, a first step and checkable steps), Quick wins, Not today, and Let go of. |
| **All thoughts** | Everything in detail: priority, full text, kind, topic, date, why it ranks where it does, next step, filters, topics and Gmail suggestions. |
| **Recall** | Instant word search, plus **Ask** for a plain-language answer drawn from your notes, with the notes it used. |

| Keys | Does |
| --- | --- |
| Enter or ⌘↵ | Siphon what you wrote |
| Shift+Enter | New line on the Write page |
| ⌥⇧Space | Open Siphon's blank page from any app (Mac app, once turned on) |
| ⌘1 to ⌘5 | Write, To do, Today's plan, All thoughts, Recall (Mac app) |
| ⌘K | Recall |
| / | Back to the Write page |
| Esc | Close the side panel |

### How it organizes

- **Sorting:** Claude gives each new thought a short title, a kind (task, idea, question, worry, event, note, reference), a topic, tags and a due date when one is implied. Without Claude, keyword rules take over.
- **Repeats:** if a new thought says the same thing as an existing one, it merges in as an echo instead of a duplicate, and its priority goes up. **Keep separate** in the notice undoes a merge.
- **Priority (0 to 100):** a base by kind, plus 18 for each new day a thought comes back, 5 for each extra repeat on the same day, a bonus as a due date nears or passes, 30 when pinned and 8 while steps are in progress. It loses up to 1.5 points a day while untouched, 30 at most.

## Use it from any Claude chat

`claude-skill/siphon/SKILL.md` (named after the v1 app) teaches Claude to add thoughts ("siphon this") and to search them ("what did I dump about the trip?") through the artifact's database. If you add that folder to Claude as a skill, any chat can use it. Without the skill, ⚙ Settings has **Copy instructions for Claude** to paste into a chat.

ChatGPT can't write to Suction directly. Paste a ChatGPT conversation into **Paste** on the Write page and Siphon pulls out your open loops.

## Your data

- Stored in the artifact's private database on your Claude account. The rules let only the artifact's owner read or write.
- Export from ⚙ Settings with **Copy all as JSON** or **Copy as Markdown**, or turn on the Markdown copy in the Mac app.
- Each thought is one document at `thoughts/<id>` with: `text`, `title`, `kind`, `topic`, `tags`, `status` (open, done, archived), `pinned`, `due`, `createdAt`, `updatedAt`, `touchedAt`, `doneAt`, `echoes` (each `{at, text, src}`), `steps` (each `{text, done, mins}`), `doneLooks`, `source`, `organized`, `lockKind`, `gmail`, `ref`. App state lives in `meta/settings`, `meta/gmail` and `meta/plan`.

## What's in this repo

| Path | What it is |
| --- | --- |
| `artifact/index.html` | Snapshot of the published v1 page (Dec 16, 2026). It needs Claude's artifact runtime (`window.claude`) for storage, Claude, dictation and connectors. Opened directly in a browser it still runs, but keeps thoughts in memory only and sorts by keywords. |
| `artifact/capabilities.json` | The capabilities the artifact declares: owner-only database, Claude with images, dictation, Gmail search, Crest tabs and the desktop app. |
| `claude-skill/siphon/SKILL.md` | The Claude skill for siphoning from and recalling in any chat. |

## Roadmap: standalone v2

The standalone app ships under the Suction name.

- **Shell:** Tauri 2, reusing most of the v1 HTML/JS interface, with native menus, global shortcuts and notifications. A native SwiftUI build is the alternative, at the cost of a rewrite.
- **Storage:** local-first SQLite on the device as the source of truth, synced to a free-tier hosted database for backup and other devices. Candidates: Supabase (Postgres with pgvector, auth, realtime) and Turso (libSQL, matching the local SQLite). Check current free-tier limits before choosing.
- **Search:** keep the hybrid approach: word matching plus vector embeddings stored with the notes.
- **AI:** the same prompts as v1, through the Anthropic API with your own key.
- **Integrations:** run Suction as an MCP server (`add_thought`, `search_thoughts`, `list_rising`, `complete_thought`) so Claude apps and other MCP clients can use it directly. Gmail push notifications replace polling.
- **Migration:** v1's **Copy all as JSON** export, or `~/Documents/Siphon/siphon.json`, becomes v2's import file.
