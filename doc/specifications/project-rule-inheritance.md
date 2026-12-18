# プロジェクトルール継承

`projects_management/doc/specifications/project-rule-inheritance-template.md` をもとに作成した。

## 概要

このプロジェクト (CoreS3-Neopixel-easy-control) は、`projects_management` を親ルール管理リポジトリとして参照し、
そのルールを前提として運用する。

## 親ルール参照先

- 親リポジトリ: `projects_management`
- 親仕様: `doc/specifications/repository-specification.md`
- 親ルール:
  - `rules/deploy-standard.md`
  - `rules/web-portal-standard.md`
  - `rules/project-registry-standard.md`
  - `rules/rule-inheritance-standard.md`
  - `rules/mcp-service-standard.md`
  - `rules/pr-review-standard.md` (継承の節 v3 で追加)
- タスク管理: `doc/specifications/task-file-standard.md`
- 利用できる社内サービス: `doc/services/mcp-catalog.md`

## このリポジトリの仕様書

`rule-inheritance-standard.md` 2 章の「同等のリポジトリ仕様書」は、ルートの `README.md` とする。
ハードウェア、機能仕様、UI レイアウト、ビルド方法を記載している。
README の末尾に、親ルールの継承を宣言する節を置いている。

## 継承確認記録

| 項目 | 内容 |
|------|------|
| 初回継承日 | 2026-12-10 (継承の節 v1 を CLAUDE.md / AGENTS.md に追加) |
| 最終確認日 | 2026-12-18 (外部プロジェクト登録標準の適用範囲の明記に合わせ、例外を適用範囲外へ移した) |
| 確認者 | Claude Code が作成。管理者の承認で確定する |
| 例外の有無 | あり (下の「例外事項」に記録) |
| 適用範囲外の親ルール | あり (下の「適用範囲外」に記録) |

## このプロジェクトの追加ルール

- なし (`rules/` は未作成)
- 追加するときは `rules/` 配下に、このプロジェクト固有のルールだけを置く
- 親ルールと矛盾する内容は定義しない

## 適用範囲外

親ルールが定める適用範囲に、このプロジェクトが入らないもの。例外ではないため、解消予定日は書かない。

- `rules/project-registry-standard.md`: Web サイトもサーバーも持たない (M5Stack CoreS3 で動くファームウェア。設定画面の扱いは登録標準の適用範囲により、機器に内蔵された設定画面は Web サイトに含めない。CoreS3 本体がサーバーに当たらないことは管理者の判断) ため、サービスレジストリへの登録と入口情報 (`project_key` / `metadata_url`) の提示は適用範囲外
- `rules/deploy-standard.md`: DB-S01 で稼働するサービスを持たないため適用範囲外。PlatformIO で CoreS3 へ書き込むだけである

後から Web サイトやサーバーで動くサービスを持ったときは、その時点で登録標準の対象になり、入口情報を提示する。

## 例外事項

- 親ルール `rules/web-portal-standard.md` のうち、各プロジェクトが DB-S01 上に専用ポートの Web ポータルを持つことは、このプロジェクトでは例外とする
- 理由: Web サイトもサーバーも持たないファームウェアのため。この標準には適用範囲の節がなく、適用範囲外とは書けない
- 影響範囲: pm-web から、このプロジェクトのポータルへは辿れない
- 解消予定日: `web-portal-standard.md` に適用範囲の節が加わったとき (projects_management の判断事項 J5)。そのとき「適用範囲外」へ移す

## AGENTS.md / CLAUDE.md のブートローダー

次のテンプレートの継承宣言の部分を継承の節 (`pm-inherit: services`) の前に、「タスク管理」の節を継承の節の後に置いている。

- `projects_management/doc/specifications/agents-bootstrap-template.md`
- `projects_management/doc/specifications/claude-bootstrap-template.md`

タスクはルートの `TASKS.md` で管理する (`task-file-standard.md`)。
`TASKS.md` の `project` は、上位ポータル (human_task_management) の Repository.id `cores3-neopixel-controler` に合わせている。
