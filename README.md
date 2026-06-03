# Content Research OS
> Your AI-powered Head of Content — research, analyze, and reverse-engineer what's winning across X, Instagram, YouTube & TikTok. By [Devini Labs](https://www.youtube.com/@DeviniLabs).

Content Research OS is a [Claude Cowork](https://docs.anthropic.com/en/docs/claude-code/claude-cowork) skill set. It scrapes high-performing content across four platforms, scores it to surface statistical outliers, uses AI to break down the hooks and structure of the best videos, and assembles cross-platform content plans — all driven by an interview-based setup, so it's personalized to *your* niche from the first run.

## What you get

- **Four research skills** — X/Twitter, Instagram, TikTok, and YouTube.
- **Outlier detection** — engagement scoring that flags content performing well above the norm.
- **AI video teardown** — hooks, structure, retention, and CTAs extracted with Gemini.
- **Content planner** — runs all four in parallel and aggregates into ideas + per-platform playbooks.
- **Guided setup** — `/setup` interviews you and writes your config. No manual file editing.

## Requirements

- macOS with **Claude Desktop** (Cowork requires macOS)
- **Claude Max** plan (required for custom skills)
- **Python 3.8+**
- API keys for Apify, TubeLab, and Google Gemini — the `/setup` wizard walks you through them

## Quick start

1. **Clone:**
   ```bash
   git clone https://github.com/DeviniLabs/content-research-os.git
   cd content-research-os
   ```
2. **Open in Cowork:** launch Claude Desktop → Coworker tab → **Work in a folder** → pick the `content-research-os` folder.
3. **Run setup:** type **`/setup`** (available immediately while working in the folder). The wizard asks for your API keys, your YouTube channel, and the accounts you want to track — then writes everything for you.
4. **(Optional) install bundles globally:** Settings → Capabilities → Skills → Add Skill, and upload each `.skill` file (`setup.skill`, `x-research.skill`, `instagram-research.skill`, `tiktok-research.skill`, `youtube-research.skill`, `video-content-analyzer.skill`, `content-planner.skill`).
5. **Research:** run **`/content-planner`** for a full cross-platform pass, or an individual skill like **`/x-research`**.

## API keys

`/setup` collects and stores these in `.env` (gitignored). You can also fill `.env` by hand.

| Key | Powers | Where to get it |
|-----|--------|-----------------|
| `APIFY_TOKEN` | X, Instagram, TikTok | https://console.apify.com/account/integrations |
| `TUBELAB_API_KEY` | YouTube outliers | https://tubelab.net/settings/api |
| `GEMINI_API_KEY` | AI video analysis | https://aistudio.google.com/apikey |

## Skills

| Command | What it does |
|---------|--------------|
| `/setup` | Personalize the install — API keys, channel, and tracked accounts |
| `/x-research` | Research X/Twitter outliers |
| `/instagram-research` | Research Instagram reels and posts |
| `/tiktok-research` | Research TikTok videos |
| `/youtube-research` | Find YouTube outliers in your niche |
| `/content-planner` | Run all four + build content ideas and playbooks |

## Output

Each research run writes a timestamped folder (`<platform>-research/<timestamp>/`) with raw data, scored outliers, AI video analysis, and a readable `report.md`. The planner writes `content-plans/<timestamp>/` with cross-platform ideas and a playbook per platform.

## Configuration

`/setup` writes these — edit by hand anytime, or re-run `/setup` to update:

- `.claude/context/x-accounts.md`, `instagram-accounts.md`, `tiktok-accounts.md` — accounts to track
- `.claude/context/youtube-channel.md` — your channel info and niche

## Troubleshooting

- **"API key not found"** — make sure `.env` exists and is filled; re-run `/setup` or edit it directly.
- **A platform returns no results** — confirm you added accounts for it in `.claude/context/`.
- **Skills not appearing** — confirm you're on Claude Max and have uploaded the `.skill` bundles (or are working in the folder).

## Connect

- YouTube: [@DeviniLabs](https://www.youtube.com/@DeviniLabs)
- X: [@abhishekDevini](https://x.com/abhishekDevini)
- Instagram: [@abhishek.devini](https://www.instagram.com/abhishek.devini/)

## License

MIT — see [LICENSE](LICENSE).
