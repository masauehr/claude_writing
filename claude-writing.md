# claude-writing — Claude Code を使った文章作成ノウハウ集

Claude Code CLI を使って、自分の言葉を活かしながら文章を書くための知識・ワークフロー・プロンプトを蓄積するプロジェクト。Note記事を主軸に、ブログ・報告書・SNSにも応用できる設計。

---

## 概要

| 項目 | 内容 |
|---|---|
| プロジェクトパス | `~/projects/claude_writing/` |
| 目的 | 人間主導・対話型で文章を書くワークフローの蓄積とNote記事の下書き管理 |
| 主役 | 書き手（自分）。Claudeは編集者・壁打ち相手 |
| 哲学 | AIに丸投げしない。体験・視点は必ず人間が書く |
| GitHub | https://github.com/masauehr/claude_writing |

> **`note_ghost`（旧`note_draft_bot`）との違い（2026-09-29更新）**
> `note_ghost` はREADME等から種データを拾い、Claude Codeを**ゴーストライター**に見立ててたたき台を書かせ、コメントで直しながら下書きを仕上げるワークショップ（[note-ghost.md](note-ghost.md)参照）。完成した下書きは`examples/`へ移してこちらに合流する。
> `claude_writing` はここでの本格的な執筆・11ステップのワークフロー・完成後の記事管理（`ARTICLES.md`）を担う。素材（何をやったか・何が起きたか）は必ず人間が持ち込む点が軸。

---

## フォルダ構成

```
claude_writing/
├── README.md        # 概要・クイックスタート
├── CLAUDE.md         # ライティングルール（スタイル・禁止表現・役割分担）
├── ARTICLES.md       # Note記事一覧・ステータス管理（2026-07-01 note_draft_botから移管）
├── workflow.md       # 11ステップの記事作成ワークフロー
├── prompts.md        # 用途別プロンプト集
├── prompts_reading_generic.md  # 図・資料を読ませるプロンプトの型（汎用）
├── prompts_weather_chart.md    # 天気図を読ませるプロンプト（天気図専用）
├── tips.md           # Claude Code特有のテクニック
└── examples/
    └── YYYYMMDD_媒体_テーマ.md  # 記事下書き（命名規則）
```

---

## 執筆フロー

1. `workflow.md` のステップ1〜3（テーマ・読者・ゴール）を埋める
2. `prompts.md` の構成設計プロンプトで見出しを出させる
3. 人間が見出しを取捨選択し、要点をメモ
4. 執筆プロンプトで下書き生成、体験談を挿入
5. 推敲プロンプトで改善
6. タイトル・タグを決めて完成、`ARTICLES.md` のステータスとNote URLを更新

---

## 沿革

2026-07-01、`note_draft_bot`（旧`note_articles`）に混在していた「人間が対話しながら書いたNote下書き」（`drafts/01`・`02`、`ARTICLES.md`）をこちらに統合。`note_draft_bot`はGAS自動生成の仕組みに純化した。

2026-09-29、`note_draft_bot`がGAS+Google スプレッドシートの仕組みを廃止し、Claude Codeをゴーストライターに見立てて下書きを仕上げる方式に転換。同日、プロジェクト名も`note_ghost`に変更（フォルダ名・GitHubリポジトリ名とも）。完成した下書きは本プロジェクトの`examples/`へ移す運用で連携する（詳しくは[note-ghost.md](note-ghost.md)）。

2026-10-16、`weather_chart_vlm`（天気図をVLMに読ませて解説）の誤読対策から、他のチャットAIにも貼り付けて使えるプロンプトを抽出して追加。コードの共通部品にはせず（プロジェクト間の相互依存を避けるため）、文章として持つ。
- `prompts_reading_generic.md`: 図・資料を読ませる汎用の型（先に列挙させる／まとめない／位置は目印との関係で書かせる／書いてあるものだけ書く／拡大画像を渡す／時点を追跡する、など）と、天気図での悪い例→良い例。
- `prompts_weather_chart.md`: 気象庁の天気図・予想図・衛星画像向けの完成版プロンプト（低気圧・前線の列挙、海域名・風・雨の用語規則、予想図での低気圧の追跡）と使い方・限界。
