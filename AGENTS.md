# AGENTS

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
