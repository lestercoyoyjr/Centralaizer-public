# Capturing Claude Desktop & claude.ai conversations

Unlike Claude Code (hooks + clean `.jsonl` transcripts) and Cursor (SQLite), the Claude **Desktop
app** has no hooks and stores chats in a Chromium **IndexedDB** as binary (Blink SSV) blobs — there is
no clean local transcript. Two complementary paths cover it:

## 1. Desktop app → `session_hook.py --sweep-desktop` (best-effort, built-in)

Runs on the 15-min scheduler tick. Scrapes the per-conversation **summaries** claude.ai caches locally
in `~/Library/Application Support/Claude/IndexedDB/...` and posts them to the hub as agent
`claude-desktop`. Content-hash gated (only posts when the gist set changes), stdlib-only, no new deps.

**Known ceiling (by design):**
- Only **locally-cached** (recent) conversations are reachable — cloud-only history is not.
- It's a **heuristic byte-scan** of an undocumented store. If a Claude Desktop update changes the
  format, it **fails LOUDLY** (a `[desktop] WARNING: N conversation keys but 0 gists extracted` line in
  `~/.localmem/hub.err.log`) instead of silently capturing nothing — that's the signal to update it.
- Upgrade path if it rots: a real Chromium IndexedDB + SSV reader (`ccl_chromium_reader`, GitHub-only).

## 2. claude.ai in a browser → the browser extension (robust)

If you use **claude.ai in Chrome/Edge** (not the Desktop app), the `browser-extension/` MV3 extension
already targets `claude.ai` (and ChatGPT, Gemini, etc.) and reads the **rendered page** — no fragile
store parsing. Its **Remember** button (and auto-capture toggle) writes the conversation to the hub.
Load it once: `chrome://extensions` → Developer mode → **Load unpacked** → `browser-extension/`.

This is the durable option; the `--sweep-desktop` scrape is the stopgap for the Electron Desktop app,
which the extension can't reach.
