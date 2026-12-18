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
| 最終確認日 | 2026-12-18 (継承の節 v3、ブートローダー、タスク管理、本文書を追加) |
| 確認者 | Claude Code が作成。管理者の承認で確定する |
| 例外の有無 | あり (下記) |

## このプロジェクトの追加ルール

- なし (`rules/` は未作成)
- 追加するときは `rules/` 配下に、このプロジェクト固有のルールだけを置く
- 親ルールと矛盾する内容は定義しない

## 親ルールから継承する入口情報原則

- このプロジェクトは、親側へ詳細リンク一覧を手入力提出するのではなく、入口情報だけを提示する
- 少なくとも `project_key` と `metadata_url` を維持する
- 親側は `metadata_url` から関連リンク群を回収する

このプロジェクトは Web サイトを持たないため、下記の例外事項のとおり、現時点では入口情報を提示しない。
管理用サイトを用意したときから、この原則に従う。

## 例外事項

- 親ルール `project-registry-standard.md` と `web-portal-standard.md` のうち、サービスレジストリへの登録と入口情報 (`project_key` / `metadata_url`) の提示は、このプロジェクトでは例外とする
- 理由: M5Stack CoreS3 上で動くファームウェアで、Web サイトやサーバーを持たないため
- 影響範囲: pm-web の一覧と管理用サイトから、このプロジェクトへは辿れない
- 解消予定日: 未定 (管理用サイトを用意するかは管理者が判断する)

## 適用範囲外の親ルール

次の親ルールは、適用範囲にこのプロジェクトが入らないため適用しない (例外ではない)。

- `deploy-standard.md`: 適用範囲は DB-S01 (`192.168.1.64`) で稼働するサービス。このプロジェクトはサーバーへデプロイせず、PlatformIO で CoreS3 へ書き込むだけである

## AGENTS.md / CLAUDE.md のブートローダー

次のテンプレートの継承宣言の部分を継承の節 (`pm-inherit: services`) の前に、「タスク管理」の節を継承の節の後に置いている。

- `projects_management/doc/specifications/agents-bootstrap-template.md`
- `projects_management/doc/specifications/claude-bootstrap-template.md`

タスクはルートの `TASKS.md` で管理する (`task-file-standard.md`)。
`TASKS.md` の `project` は、上位ポータル (human_task_management) の Repository.id `cores3-neopixel-controler` に合わせている。
