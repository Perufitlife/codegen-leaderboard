# Vibe-Code Quality Leaderboard

Public ranking of AI codegen tools (Cursor, v0, Bolt, Lovable, Claude Code, Trae, Replit, Base44, +) by average security findings per app.

Live: https://perufitlife.github.io/codegen-leaderboard/

## Why

Every codegen tool benchmarks itself on UI screenshots and time-to-MVP. Nobody benchmarks them on what ships to prod. The leaderboard scores them on the one thing that actually matters once an app is live: does the data leak through anonymous API calls.

## Methodology

- 30 public github repos per tool, identified by tool-specific fingerprints.
- `supabase-security --discover` v0.4.2 + 16-table-name probe per repo.
- Tabulated: % apps with CRITICAL leak, avg findings per app, `USING (true)` rate.
- No real project URLs published. Anonymized methodology only.

## How to update

- Re-scan monthly.
- Tool maker thinks their grade is wrong? Email hello@rotatepilot.com with repo list, we rescan.
- Want a new tool added? 30+ public repos discoverable + email request.

## License

MIT for the methodology + scanner. Dataset shared as anonymized aggregate only.
