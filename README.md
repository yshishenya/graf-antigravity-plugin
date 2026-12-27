# GRAF — Google Antigravity Plugin

Official read-only MCP plugin for **GRAF** ([rec.2brain.pro](https://rec.2brain.pro)) — a meeting capture and transcription workspace for macOS and Windows (plus browser uploads) that turns calls into structured summaries and speaker-attributed transcripts.

## Included Components

- **Remote MCP Server (`graf`):** `https://rec.2brain.pro/mcp` (Streamable HTTP, OAuth 2.1 with PKCE, strictly read-only).
- **Skills:**
  - `meeting-summary` — pull published meeting summaries, decisions, action items, owners, and direct GRAF links.
  - `search-decisions` — search across accessible transcripts and summaries for exact speaker quotes and millisecond timestamps.

## Included Tools (Strictly Read-Only)

- `graf_status` — verify connected workspace and available meeting materials.
- `graf_list_meetings` — browse and filter meetings by title or date range.
- `graf_get_meeting` — inspect meeting metadata, speakers, and summary/transcript readiness.
- `graf_get_summary` — read published meeting summaries.
- `graf_get_transcript` — read paginated transcripts with speaker labels and timestamps.
- `graf_search` — full-text search across summaries and transcripts in English and Russian.

## Privacy & Participant Notice

- Meeting capture is performed separately in the GRAF desktop app with an explicit in-app recording notice, participant consent requirement (Terms of Service, Section 5), and persistent visible recording indicator.
- All MCP tools in this plugin are strictly read-only. Raw audio files are never exposed over MCP.
- Access can be revoked at any time in GRAF Settings → AI Agents.

## Links

- [GRAF Website](https://rec.2brain.pro)
- [MCP Setup Guide](https://rec.2brain.pro/help/mcp)
- [Privacy Policy](https://rec.2brain.pro/privacy#privacy-ai-agents)
- [Terms of Service](https://rec.2brain.pro/terms)
- Support: support@2brain.pro
