# ARTICLES.md — 記事一覧

最終更新: 2026-07-01（note_draft_botから移管。ファイルパスをexamples/配下に修正）

---

## 記事ステータス凡例

| 記号 | 意味 |
|---|---|
| 📝 | 草稿中 |
| 🔍 | レビュー待ち |
| ✅ | 投稿済み |
| 💡 | アイデアのみ（未着手） |

---

## 記事一覧

| No | タイトル | ファイル | ステータス | Note URL |
|---|---|---|---|---|
| 01 | Claude Codeで気象・電力・自動化まで——半年で十数本のツールを作った話 | [examples/20260416_note_claude_code_journey_published.md](examples/20260416_note_claude_code_journey_published.md) | ✅ 投稿済み | https://note.com/uehr/n/n95507edf686d |
| 01v2 | 還暦非エンジニアがClaude Codeで自動化してみたら、止まらなくなった（01の改稿版） | [examples/20260607_note_projects_v2.md](examples/20260607_note_projects_v2.md) | 📝 草稿中 | — |
| 02 | 気象庁APIをMCPサーバー化してClaude Codeから天気予報を取得する | [examples/20260701_note_jma_mcp.md](examples/20260701_note_jma_mcp.md) | 💡 アイデア | — |
| 03 | macOS launchd + Claude CLIで自動化エージェントを組む | — | 💡 アイデア | — |
| 04 | GitHub Actionsで毎朝天気予報を自動投稿する（jma_weather_report） | — | 💡 アイデア | — |
| 05 | ローカルLLM（Ollama）× MCPで自前AIエージェントを動かす | — | 💡 アイデア | — |
| 06 | RAGとMCPの違いを実装から理解する | — | 💡 アイデア | — |

---

## シリーズ構成案

**「Claude Codeで作ったもの全部話す」シリーズ**

1. 導入・全体像（→ 記事01）
2. 気象データ系（JMA App Suite / jma_mcp / jma_weather_report）
3. 自動化系（launchd + Claude CLI / Remote Trigger / GitHub Actions）
4. ローカルLLM・RAG系（local_agent / RAG_met）
5. データ分析系（okiden / stock_analysis）
