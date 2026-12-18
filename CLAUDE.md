# CLAUDE

このリポジトリの親ルール正本は `projects_management` にある。

作業開始前に必ず次を確認すること。

確認順序:

1. `projects_management` の管理サイトを開き、「継承ガイド」を確認する
2. `projects_management/rules/rule-inheritance-standard.md` を読む
3. `projects_management/rules/project-registry-standard.md` を読む
4. このリポジトリ固有の `rules/` と `doc/specifications/project-rule-inheritance.md` を読む

管理サイトが見られない場合のみ、下記のリポジトリ文書を正本として読むこと。

- `projects_management/doc/specifications/repository-specification.md`
- `projects_management/rules/deploy-standard.md`
- `projects_management/rules/web-portal-standard.md`
- `projects_management/rules/project-registry-standard.md`
- `projects_management/rules/rule-inheritance-standard.md`
- `projects_management/rules/mcp-service-standard.md`

AI エージェントは以下を守ること。

- まず親仕様と親ルールを読む
- このリポジトリ固有の追加ルールだけを `rules/` に置く
- 親ルールと矛盾する独自ルールを作らない
- 例外事項がある場合は `doc/specifications/project-rule-inheritance.md` に記録する

<!-- pm-inherit: services v3 -->
## 社内サービスの利用 (MCP / API)

社内の共有サービス (メール送信、AI 相談、組織情報など) は、API に加えて MCP で提供する。
AI エージェントは、自作する前に `projects_management/doc/services/mcp-catalog.md` を確認し、
該当するサービスがあれば MCP で利用する (接続先はカタログに記載)。
MCP が未配備の場合と、プログラムから定型的に呼び出す場合は API を使う。
送信や更新など、確認が必要な操作は、実行前に利用者の確認を取る。
このリポジトリが API を他へ提供する場合は `projects_management/rules/mcp-service-standard.md` に従い、MCP も用意する。

## プルリクエストのレビューと承認

main へは PR で入れる。承認とマージは `projects_management/rules/pr-review-standard.md` に従う。

- 作成者とは別のエージェントにレビューさせ、結果を PR のコメントに残す (Claude Code では `.claude/agents/pr-reviewer.md`)
- 管理者の承認を得てから、作成者がマージする。承認のない PR はマージしない
- レビュー結果、PR の説明とコメント、管理者への報告は日本語で書く
<!-- /pm-inherit: services -->
