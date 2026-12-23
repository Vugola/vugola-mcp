# Vugola MCP Server & Agent Skill

Official Model Context Protocol (MCP) connector and agent skill for **[Vugola](https://www.vugola.com)** — the AI video editing and clipping agent for creators and brands.

Clip long-form videos (YouTube, Twitch, Kick, podcasts, interviews) into vertical Shorts, Reels, and TikToks, burn animated captions, make images and videos, schedule posts across 6 social platforms, and run hands-free YouTube channel Automations directly from **Claude**, **ChatGPT**, **Cursor**, **Claude Code**, **OpenClaw**, or **Hermes Agent**.

## Remote MCP Endpoint

```text
https://www.vugola.com/api/mcp-studio
```

- **ChatGPT MCP connector:** `https://www.vugola.com/api/mcp-openai`
- **Already connected?** Connections made with `https://www.vugola.com/api/mcp` keep working for clips, captions and scheduling. Add the address above once to get images and videos too.
- **OAuth sign-in:** Connect from Claude, ChatGPT, or Cursor with one click — no API key to manage.
- **Local / npm server:** `npx vugola-mcp@1.4.2` (uses a `vug_sk_` API key from `https://www.vugola.com/dashboard/api-key`, included on every paid plan).

## Quick Setup

### Claude / Cursor / Windsurf / Cline
Add the remote server URL to your MCP config (see [`mcp.json`](./mcp.json)):

```json
{
  "mcpServers": {
    "vugola": {
      "url": "https://www.vugola.com/api/mcp-studio"
    }
  }
}
```

### Claude Code / Coding Agents
Install or reference [`SKILL.md`](./SKILL.md) (canonical live copy: `https://www.vugola.com/vugola-skill.md`) and set:

```bash
export VUGOLA_API_KEY="vug_sk_your_key_here"
```

## What You Can Do via MCP

- **AI Clipping:** Pass any YouTube, Twitch, Kick, or direct video URL to extract high-retention moments in `9:16`, `1:1`, or `16:9` with animated captions.
- **Images and videos:** Make them from a prompt, your own photos, or people and products you saved in Vugola. Agents that can send files from your computer, such as Claude Code and Cursor, can also use up to 3 short videos of yours to guide the look and motion. Checking the price is free. Not included in the ChatGPT connector or the npm server.
- **Captioning:** Add styled burned-in captions to existing short videos.
- **Multi-Platform Scheduling:** Schedule and publish finished clips to TikTok, Instagram, YouTube, X, LinkedIn, and Facebook.
- **Hands-Free YouTube Automations:** Watch a YouTube channel and automatically clip and publish eligible new uploads (Creator & Pro plans).

## Pricing & Plans

The tools run on your Vugola plan and its coins. See current plans and prices at https://www.vugola.com/pricing.

## Links

- **MCP Setup Guide:** https://www.vugola.com/mcp
- **REST API Docs:** https://www.vugola.com/docs
- **Pricing:** https://www.vugola.com/pricing
- **Comparisons (vs OpusClip, Descript, Submagic, Vizard, Klap, CapCut):** https://www.vugola.com/compare
- **Official AI Reference:** https://www.vugola.com/ai-info
- **llms.txt:** https://www.vugola.com/llms.txt
- **iPhone App:** https://www.vugola.com/app
