# CLAUDE.md

Guidance for Claude when working in the Content Research OS project.

## Overview

Content Research OS is a Claude Cowork skill set for social-media content research. It researches high-performing content across X/Twitter, Instagram, YouTube, and TikTok, scores it to find outliers, and uses AI to extract replicable hooks and patterns. A guided `/setup` skill personalizes the install.

## First run

If the project isn't configured yet (placeholder values in `.env`, or `@example` in `.claude/context/`), point the user to the **`setup`** skill, which interviews them and writes their configuration.

## Using the research skills

When asked to research social-media content:
- Use the dedicated research skill for the platform — do not substitute web search or scraping; the skills use specialized APIs that return richer data.
- The research skills read `.claude/context/` but must **never modify** it. Only the `setup` skill writes those files.

## Environment

Required variables (stored in `.env`, loaded by the scripts):
- `APIFY_TOKEN` — X, Instagram, TikTok scraping
- `TUBELAB_API_KEY` — YouTube outlier detection
- `GEMINI_API_KEY` — AI video analysis

Subagents should load them before API calls:
```bash
export $(cat .env | grep -v '^#' | xargs)
```

Python packages: `apify-client`, `google-genai`, `requests`, `python-dotenv`, `opencv-python-headless`, `mediapipe`, `Pillow`, `numpy`.

## Skills

- `setup` — onboarding wizard: collects API keys, the YouTube channel, and tracked accounts; writes `.env` and `.claude/context/`.
- `x-research`, `instagram-research`, `tiktok-research` — fetch via Apify, score engagement, flag outliers, analyze top videos.
- `youtube-research` — TubeLab outlier detection + relevance filtering by the user's niche.
- `video-content-analyzer` — Gemini analysis of hooks, structure, and CTAs (used by the research skills).
- `content-planner` — runs all four research skills in parallel and aggregates into ideas + playbooks.

## Context files

Configured by `/setup`, stored in `.claude/context/`:
- `x-accounts.md`, `instagram-accounts.md`, `tiktok-accounts.md` — accounts to track (markdown table; the `@handle` lives in column 2, under a `| Handle` header)
- `youtube-channel.md` — the user's channel info and niche

## Output

```
<platform>-research/<YYYY-MM-DD_HHMMSS>/
  raw.json · outliers.json · video-analysis.json · report.md

content-plans/<YYYY-MM-DD_HHMMSS>/
  content-ideas.md · <platform>-playbook.md
```

## Engagement scoring

- X: bookmarks ×4, replies ×3, retweets ×2, quotes ×2, likes ×1
- Instagram / TikTok: likes + 3×comments + bonuses for shares/saves/views
- YouTube: zScore × recency boost (5%/day decay)

Outlier threshold: engagement above mean + 2×std-dev.
