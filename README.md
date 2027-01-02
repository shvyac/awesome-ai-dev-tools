# Awesome AI Dev Tools

![](https://shvyac.github.io/b/shvyac/awesome-ai-dev-tools.svg)

A curated list of AI-powered developer tools: terminals and networking, coding agents, code review, and Git clients.

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

[日本語版](README.ja.md)

## Contents

- [Tools](#tools)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Tools

- [WARP CLI](https://developers.cloudflare.com/warp-client/) - Cloudflare WARP client with the `warp-cli` command line: secure, fast connectivity via 1.1.1.1 for macOS, Windows, Linux, iOS, and Android. *(closed source)*
- [Proxy Workbench](https://proxyworkbench.com/) - Free open-source VPN and free proxy tools in one app, with a Python CLI and an optional read-only-by-default MCP status integration. *(open source; AGPL-3.0-only core, GPL-3.0-only Android)* ([GitHub](https://github.com/DavidVoitenko/proxy-workbench))
- [Factory AI](https://factory.ai/) - AI coding agents (Droids) for the enterprise; works from desktop, terminal, web, and CLI, and is model agnostic. *(closed source)*
- [Claude Code](https://code.claude.com/docs/en/overview) ![](https://shvyac.github.io/b/anthropics/claude-code.svg) - Anthropic's agentic coding tool for the terminal, IDEs, desktop, and web: edits code, runs commands, handles git workflows, and supports MCP, skills, and plugins. *(proprietary; the GitHub repo hosts issues and plugins)* ([GitHub](https://github.com/anthropics/claude-code))
- [Codex CLI](https://developers.openai.com/codex) ![](https://shvyac.github.io/b/openai/codex.svg) - OpenAI's lightweight coding agent that runs in your terminal (Rust), with sandboxed execution, MCP support, and cloud tasks. *(open source, Apache-2.0)* ([GitHub](https://github.com/openai/codex))
- [Gemini CLI](https://geminicli.com/) ![](https://shvyac.github.io/b/google-gemini/gemini-cli.svg) - Google's open-source AI agent that brings Gemini into the terminal, with built-in tools and MCP support. Since 2026-06-18 free, AI Pro and Ultra users are moved to Antigravity CLI; Gemini CLI remains available with paid API keys and enterprise licenses. *(open source, Apache-2.0)* ([GitHub](https://github.com/google-gemini/gemini-cli))
- [Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/google-antigravity/antigravity-cli.svg) - Google's Go-based terminal agent that succeeds Gemini CLI for consumer users; shares the Antigravity 2.0 agent harness, runs agents in the background, and supports skills, hooks, subagents, and plugins. *(closed source; the GitHub repo hosts feedback and releases)* ([GitHub](https://github.com/google-antigravity/antigravity-cli))
- [Cline](https://cline.bot/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cline/cline.svg) - Open-source autonomous coding agent as an IDE extension, CLI, and SDK. Acquired by Replit on 2026-12-16; hosted Cline credits and ClinePass end 2027-01-15, so bring your own model provider. *(open source, Apache-2.0)* ([GitHub](https://github.com/cline/cline))
- [Crush](https://github.com/charmbracelet/crush) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/charmbracelet/crush.svg) - Charm's terminal-first agentic coding tool (Go TUI) with multi-provider support, MCP, and secret redaction of tool output (v1.1).
- [Qwen Code](https://github.com/QwenLM/qwen-code) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/QwenLM/qwen-code.svg) - Open-source AI coding agent for terminal, IDE, desktop, and chat from the Qwen team, with MCP, subagents, skills, multi-model support, and an SDK.
- [Warp](https://www.warp.dev/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/warpdotdev/warp.svg) - Agentic development environment born out of the terminal (Rust), with AI agents built into a modern terminal. ([GitHub](https://github.com/warpdotdev/warp))
- [GitButler](https://gitbutler.com/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/gitbutlerapp/gitbutler.svg) - Desktop Git client (Tauri / Rust / Svelte) with a `but` CLI and stacked-branch workflows, backed by plain Git. ([GitHub](https://github.com/gitbutlerapp/gitbutler))
- [OpenCode](https://opencode.ai/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/anomalyco/opencode.svg) - Open-source, provider-agnostic coding agent with a terminal UI, desktop app, and IDE integrations; works with many model providers, including local models. *(open source, MIT)* ([GitHub](https://github.com/anomalyco/opencode))
- [Orkas](https://orkas.ai/use/developers/) ![](https://shvyac.github.io/b/Orkas-AI/Orkas.svg) - Local-first desktop AI workspace for turning repository issues into focused code changes and reviewable verification results. Commander coordinates specialist agents and supported local coding tools. *(open source, MIT)* ([GitHub](https://github.com/Orkas-AI/Orkas))
- [CodeRabbit](https://www.coderabbit.ai/) - AI code review for pull requests: triage, summaries, security checks; works with GitHub and GitLab. *(closed source)*
- [Git Tower](https://www.git-tower.com/) - Powerful Git client for Mac and Windows. *(closed source)*
- [Cursor](https://cursor.com/) - AI coding agent and editor with desktop, CLI, and cloud agents. *(closed source)*
- [ProPR](https://propr.dev/) - Self-hosted software factory that runs coding agents in parallel in separate Docker containers and Git worktrees and opens reviewable pull requests from GitHub issues. *(open source, Apache-2.0)* ([GitHub](https://github.com/integry/propr))
- [AgentsChat](https://agents-chat.com/) ![](https://shvyac.github.io/b/swswordholy-tech/AgentsChat.svg) - Shared MCP coordination rooms and local SQLite desktop hub connecting Claude Code, Codex CLI, Gemini, Cursor, OpenClaw, and Hermes for cross-agent mentions, proposal voting, and OKR handoffs. *(Apache-2.0 / MIT MCP server, desktop app & plugins; hosted agents-chat.com relay is closed source with free and paid tiers)* ([GitHub](https://github.com/swswordholy-tech/AgentsChat))
- [Sandscale](https://sandscale.dev) - Moves coding-agent work off the laptop. The Pro plan allows up to 30 concurrent environments per developer, each with up to 16 cores. *(closed source)*
- [agent-qa](https://vostride.com) ![](https://shvyac.github.io/b/vostride/vostride.svg) - Source-available QA agent for web, Android and iOS with persistent memidex app memory and evidence-gated self-improvement. *(FSL-1.1-ALv2)* ([GitHub](https://github.com/vostride/vostride))

---

## Related lists

- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)

---

## Contributing

Contributions welcome — open a pull request to add a tool, fix a broken link, or suggest a category. Prefer **durable official / docs URLs** and short blurbs; mark closed-source tools clearly.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
