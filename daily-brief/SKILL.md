---
name: daily-brief
description: Prepare and deliver a daily morning briefing with weather for Bradenton, Florida, storm alerts, and major news headlines (emphasis on cybersecurity). Delivered via Discord at 7 AM Eastern.
version: 1.1.0
author: beircheart
metadata:
  hermes:
    tags: [briefing, weather, news, cybersecurity, morning, discord]
prerequisites:
  tools: [browser_navigate, browser_snapshot, terminal, execute_code, send_message]
---

# Daily Brief — Morning Intelligence Briefing

## Purpose
Produce a concise, actionable morning briefing for delivery via Discord. Focus on:
1. **Weather** — Bradenton, Florida conditions and forecast
2. **Severe Weather Alerts** — storms, hurricanes, watches/warnings
3. **Major News Headlines** — top stories worldwide
4. **Cybersecurity News** — breaches, vulnerabilities, threat intel
5. **AI News** — major model releases, policy, industry moves, research breakthroughs

## Preparation Workflow

**Critical:** Do NOT rely on `web_search` or `delegate_task` for this workflow. In practice, subagent web searches return empty tool traces, and Google blocks browser automation. Use the proven direct-source pipeline below.

### 1. Weather — Bradenton, FL
Navigate directly to the National Weather Service:
```
browser_navigate: https://forecast.weather.gov/MapClick.php?CityName=Bradenton&state=FL
```
Extract from the page:
- Current temperature, conditions, humidity, wind
- High/low for today and tonight
- 3-day outlook (today + next 2 days)
- **News Headlines** section on the page (often contains drought alerts, hurricane awareness notices, etc.)

### 2. Storm / Severe Weather Summary
Use terminal to fetch the raw Storm Prediction Center Day 1 outlook:
```bash
curl -s https://www.spc.noaa.gov/products/outlook/day1otlk.txt | head -40
```
Key lines to look for:
- `...NO SEVERE THUNDERSTORM AREAS FORECAST...` or risk categories (Marginal, Slight, Enhanced, Moderate, High)
- Synopsis mentioning Florida or the Southeast

Check for tropical activity:
```bash
curl -s https://www.nhc.noaa.gov/index-at.xml | head -20
```
If no `<item>` entries beyond the generic season description, there are no active cyclones.

### 3. Major News Headlines
Use `execute_code` with Python to parse RSS feeds. This is the most reliable method.

**Reliable sources that work (fallback order):**
- **BBC News:** `https://feeds.bbci.co.uk/news/rss.xml`
- **Guardian World:** `https://www.theguardian.com/world/rss`
- **Guardian US:** `https://www.theguardian.com/us-news/rss`
- **NPR:** `https://feeds.npr.org/1001/rss.xml`

**For each story, capture both the `<title>` and the `<link>` so you can include a clickable source hyperlink in the output.**

Extract 5–7 major headlines with one-sentence summaries. Focus on:
- Politics / Government
- Economics / Markets
- International events
- Science / Technology
- Health

### 4. Cybersecurity Headlines
Use `execute_code` with Python to parse cybersecurity RSS feeds:

**Reliable sources:**
- **TheHackerNews:** `https://feeds.feedburner.com/TheHackersNews`
- **ThreatPost:** `https://threatpost.com/feed/`

**For each story, capture both the `<title>` and the `<link>`.**

Extract 3–5 top stories with one-sentence summaries. Include:
- Actor / victim name (if known)
- Type of incident (breach, ransomware, vulnerability, APT)
- Impact scope (if reported)

### 5. AI News Headlines
Use `execute_code` with Python to parse AI-focused RSS feeds:

**Reliable sources:**
- **VentureBeat AI:** `https://venturebeat.com/category/ai/feed/`
- **Wired AI:** `https://www.wired.com/feed/tag/ai/latest/rss`
- **MIT Technology Review:** `https://www.technologyreview.com/feed/`

**For each story, capture both the `<title>` and the `<link>`.**

Extract 3–5 top AI stories with one-sentence summaries. Focus on:
- Major model releases or updates (OpenAI, Anthropic, Google, Meta, etc.)
- AI policy / regulation (government actions, EU AI Act, executive orders)
- Industry moves (executive departures, major funding, acquisitions)
- Research breakthroughs (new architectures, scientific discoveries using AI)
- Notable product launches or integrations

## Output Format

Compose the briefing in this exact format for Discord. Keep each summary to a single sentence.

```
🌅 **Daily Brief** — {Weekday, Month Day, Year}

🌤️ **Weather — Bradenton, FL**
Currently **{temp}°F** and {conditions}. Humidity {humidity}%, Wind {dir} at {speed}.
☀️ **Today:** {Forecast}, high near **{high}°F**.
🌙 **Tonight:** {Forecast}, low around **{low}°F**.
📅 **3-Day Outlook:**
• {Day 1}: {Brief forecast}
• {Day 2}: {Brief forecast}
• {Day 3}: {Brief forecast}

⚠️ **Alerts:** {List any active alerts from weather.gov News Headlines, or "None"}

⛈️ **Severe Weather Watch**
{SPC outlook summary. Any storm/tropical activity threatening Florida or the Gulf/Atlantic. If none: "The Storm Prediction Center forecasts no severe thunderstorms today. No tropical cyclones are active."}

📰 **Major Headlines**
• [{Headline 1}](<{URL 1}>) — {One-sentence summary}
• [{Headline 2}](<{URL 2}>) — {One-sentence summary}
...

🔒 **Cybersecurity Brief**
• [{Cyber headline 1}](<{URL 1}>) — {One-sentence summary}
• [{Cyber headline 2}](<{URL 2}>) — {One-sentence summary}
...

🤖 **AI News**
• [{AI headline 1}](<{URL 1}>) — {One-sentence summary}
• [{AI headline 2}](<{URL 2}>) — {One-sentence summary}
...

_— Prepared by Hermes | {Timestamp}_
```

## Pitfalls & Lessons Learned

1. **Do NOT use `delegate_task` for web research** — Subagents return empty tool traces and describe actions without returning actual data. Gather data directly.
2. **Do NOT rely on Google search** — Bot detection blocks browser automation. Use direct government sources (weather.gov, spc.noaa.gov) and RSS feeds instead.
3. **RSS feed availability varies** — AP News and BleepingComputer frequently return HTTP 403. Always query multiple RSS sources and gracefully handle failures.
4. **Use `execute_code` + Python for RSS** — `urllib.request` + `xml.etree.ElementTree` is the most reliable parser in this environment. No external dependencies needed.
5. **SPC text URL is stable** — `https://www.spc.noaa.gov/products/outlook/day1otlk.txt` always points to the latest Day 1 outlook.
6. **NHC XML check** — If `index-at.xml` contains only the generic season description with no `<item>` elements, there are no active Atlantic tropical cyclones.
7. **weather.gov "News Headlines"** — The local forecast page includes a News Headlines section that often contains non-warning alerts (drought statements, hurricane awareness events, river forecast upgrades). Don't skip it.
8. **Hyperlink formatting for Discord** — Use Discord markdown with angle brackets around the URL to suppress embeds: `[Headline Text](<URL>)`. Ensure you capture the `<link>` element from each RSS item, not just the `<title>`.

## Delivery

Send the composed message to Discord using the `send_message` tool. Default target is the user's home channel unless a specific target is provided.

## Schedule

This skill is designed to run via cron at **07:00 America/New_York (Eastern Time)** every day. The cron expression is `0 7 * * *`.

## Version History

- **1.3.0** — Added AI News section with VentureBeat AI, Wired AI, and MIT Technology Review RSS feeds.
- **1.2.0** — Added source hyperlinks for every news and cybersecurity story using Discord markdown `[Headline](<URL>)` with embed suppression.
- **1.1.0** — Replaced vague `web_search` instructions with proven direct-source pipeline (weather.gov, SPC text, NHC XML, RSS feeds). Added pitfalls section based on live test failures.
- **1.0.0** — Initial skill creation.
