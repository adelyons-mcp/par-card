# Par Card: Gemini CLI extension

Your golf rounds: scorecards hole by hole, scoring average, handicap trend, putts, fairways, greens and course history.

Ask Gemini CLI about your own [Par Card](https://mcp.adelyons.com/parcard) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/par-card
```

## Connect

1. In the Par Card app, open **Settings → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth parcard`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `list_rounds`, `round_detail`, `stats_summary`, `handicap_history`, `course_history`, `personal_records`, `my_profile`, `set_hole_stats`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/parcard/mcp`.
Step-by-step setup: https://mcp.adelyons.com/parcard#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
