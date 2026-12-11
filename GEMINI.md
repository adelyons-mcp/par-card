# Par Card

The `parcard` MCP server (https://mcp.adelyons.com/parcard/mcp) reads the user's own Par Card data, read-only:
Your golf rounds: scorecards hole by hole, scoring average, handicap trend, putts, fairways, greens and course history.
Use its tools (`list_rounds`, `round_detail`, `stats_summary`, `handicap_history`, `course_history`, `personal_records`, `my_profile`, `set_hole_stats`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Par Card app (Settings → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/parcard.
