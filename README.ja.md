# Awesome AI 開発ツール

![](https://shvyac.github.io/b/shvyac/awesome-ai-dev-tools.svg)

AI を活用した開発者向けツールのキュレーションリスト。ターミナル・ネットワーク、コーディングエージェント、コードレビュー、Git クライアントを集めています。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

[English](README.md)

## 目次

- [ツール](#ツール)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## ツール

- [WARP CLI](https://developers.cloudflare.com/warp-client/) - Cloudflare WARP クライアントと `warp-cli` コマンドライン。1.1.1.1 経由の安全で高速な接続。macOS / Windows / Linux / iOS / Android 対応。 *(クローズドソース)*
- [Proxy Workbench](https://proxyworkbench.com/) - 無料のオープンソース VPN と無料プロキシを一つにまとめたアプリ。Python CLI とオプションの MCP ステータス連携（既定で読み取り専用）を備える。 *(オープンソース、コアは AGPL-3.0-only、Android は GPL-3.0-only)* ([GitHub](https://github.com/DavidVoitenko/proxy-workbench))
- [Factory AI](https://factory.ai/) - エンタープライズ向け AI コーディングエージェント (Droids)。デスクトップ・ターミナル・Web・CLI から利用でき、モデル非依存。 *(クローズドソース)*
- [Claude Code](https://code.claude.com/docs/en/overview) ![](https://shvyac.github.io/b/anthropics/claude-code.svg) - Anthropic のエージェント型コーディングツール。ターミナル・IDE・デスクトップ・Web で動作し、コード編集、コマンド実行、git 操作を行う。MCP・スキル・プラグインに対応。 *(プロプライエタリ。GitHub リポジトリは Issue とプラグイン用)* ([GitHub](https://github.com/anthropics/claude-code))
- [Codex CLI](https://developers.openai.com/codex) ![](https://shvyac.github.io/b/openai/codex.svg) - OpenAI の軽量コーディングエージェント。ターミナルで動作 (Rust 製)。サンドボックス実行、MCP 対応、クラウドタスクを備える。 *(オープンソース、Apache-2.0)* ([GitHub](https://github.com/openai/codex))
- [Gemini CLI](https://geminicli.com/) ![](https://shvyac.github.io/b/google-gemini/gemini-cli.svg) - Google のオープンソース AI エージェント。Gemini をターミナルで利用でき、組み込みツールと MCP 対応を備える。2026-06-18 以降、無料・AI Pro・Ultra 利用者は Antigravity CLI へ移行。Gemini CLI は有料 API キーとエンタープライズライセンスで引き続き利用可能。 *(オープンソース、Apache-2.0)* ([GitHub](https://github.com/google-gemini/gemini-cli))
- [Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/google-antigravity/antigravity-cli.svg) - Google が Gemini CLI の後継として一般ユーザー向けに提供する Go 製ターミナルエージェント。Antigravity 2.0 とエージェントハーネスを共有し、バックグラウンドでエージェントを実行。スキル・フック・サブエージェント・プラグインに対応。 *(クローズドソース。GitHub リポジトリはフィードバックとリリース用)* ([GitHub](https://github.com/google-antigravity/antigravity-cli))
- [Cline](https://cline.bot/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cline/cline.svg) - オープンソースの自律型コーディングエージェント(IDE 拡張・CLI・SDK)。2026-12-16 に Replit が買収。ホスト型の Cline クレジットと ClinePass は 2027-01-15 で終了するため、自前のモデルプロバイダを利用。 *(オープンソース、Apache-2.0)* ([GitHub](https://github.com/cline/cline))
- [Crush](https://github.com/charmbracelet/crush) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/charmbracelet/crush.svg) - Charm のターミナル中心のエージェント型コーディングツール(Go 製 TUI)。複数プロバイダ、MCP、ツール出力のシークレット自動マスキングに対応 (v1.1)。
- [Qwen Code](https://github.com/QwenLM/qwen-code) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/QwenLM/qwen-code.svg) - Qwen チームのオープンソース AI コーディングエージェント。ターミナル・IDE・デスクトップ・チャットで動作し、MCP、サブエージェント、スキル、マルチモデル、SDK に対応。
- [Warp](https://www.warp.dev/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/warpdotdev/warp.svg) - ターミナルから生まれたエージェント型開発環境(Rust 製)。モダンなターミナルに AI エージェントを統合。 ([GitHub](https://github.com/warpdotdev/warp))
- [GitButler](https://gitbutler.com/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/gitbutlerapp/gitbutler.svg) - デスクトップ向け Git クライアント(Tauri / Rust / Svelte)。`but` CLI とスタックドブランチのワークフローを備え、通常の Git をベースに動作。 ([GitHub](https://github.com/gitbutlerapp/gitbutler))
- [OpenCode](https://opencode.ai/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/anomalyco/opencode.svg) - オープンソースでプロバイダ非依存のコーディングエージェント。ターミナル UI・デスクトップアプリ・IDE 連携を提供し、ローカルモデルを含む多数のモデルプロバイダに対応。 *(オープンソース、MIT)* ([GitHub](https://github.com/anomalyco/opencode))
- [Orkas](https://orkas.ai/use/developers/?lang=ja) ![](https://shvyac.github.io/b/Orkas-AI/Orkas.svg) - リポジトリの Issue から変更範囲を絞ったパッチと確認可能な検証結果を作る、ローカルファーストのデスクトップ AI ワークスペース。Commander が専門エージェントと対応するローカルのコーディングツールを連携させる。 *(オープンソース、MIT)* ([GitHub](https://github.com/Orkas-AI/Orkas))
- [CodeRabbit](https://www.coderabbit.ai/) - プルリクエスト向け AI コードレビュー。トリアージ、要約、セキュリティチェックに対応し、GitHub / GitLab で利用可能。 *(クローズドソース)*
- [Git Tower](https://www.git-tower.com/) - Mac / Windows 向けの高機能 Git クライアント。 *(クローズドソース)*
- [Cursor](https://cursor.com/) - AI コーディングエージェント / エディタ。デスクトップ・CLI・クラウドエージェントを提供。 *(クローズドソース)*
- [AgentsChat](https://agents-chat.com/) ![](https://shvyac.github.io/b/swswordholy-tech/AgentsChat.svg) - Claude Code、Codex CLI、Gemini、Cursor、OpenClaw、Hermes をつなぐ、共有 MCP 連携ルームとローカル SQLite のデスクトップハブ。エージェント間のメンション、提案への投票、OKR の引き継ぎに対応。 *(MCP サーバー、デスクトップアプリ、プラグインは Apache-2.0 / MIT。ホスト型の agents-chat.com リレーはクローズドソースで、無料プランと有料プランあり)* ([GitHub](https://github.com/swswordholy-tech/AgentsChat))
- [Sandscale](https://sandscale.dev) - コーディングエージェントの作業をノートPCから移す。Pro プランでは開発者あたり最大30環境を同時に実行でき、各環境は最大16コア。 *(クローズドソース)*
- [agent-qa](https://vostride.com) ![](https://shvyac.github.io/b/vostride/vostride.svg) - Web、Android、iOS 向けのソース公開の QA エージェント。永続的な memidex アプリメモリと、証拠に基づく自己改善を備える。 *(FSL-1.1-ALv2)* ([GitHub](https://github.com/vostride/vostride))

---

## 関連リスト

- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)

---

## コントリビューション

コントリビューション歓迎です。ツールの追加、リンク切れの修正、カテゴリの提案はプルリクエストでお願いします。**恒久的な公式 / ドキュメント URL** と短い説明を優先し、クローズドソースのツールは明記してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
