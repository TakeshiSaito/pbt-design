# pbt-design

仕様から、テストコードを書く前にレビューできるプロパティベーステスト（PBT）の設計を作成する Agent Skill です。各テストケースを、仕様上の要件、想定不具合、入力の生成戦略、観測結果を判定するオラクルに結び付けます。純粋関数、グラフ編集、状態を持つシステム、シーンなど外部の状態を変更するツールに使えます。

## 使い方

[`skills/pbt-design`](skills/pbt-design/) ディレクトリ全体を、利用するエージェントのスキルディレクトリにコピーします。Codex でプロジェクト単位に使う場合は、そのプロジェクトの `.agents/skills/pbt-design/` に配置し、プロジェクト内でセッションを開始します。 [Codex のスキル設定](https://developers.openai.com/codex/skills)

> $pbt-design を使い、spec.md の受け入れ条件からテストを設計してください。プロパティ × 生成戦略のマトリックス、実装から独立したオラクル、未検証範囲を示し、設計までで終了してください。

実装まで進める場合は、エージェントが提示した設計をレビューして承認します。すでに承認済みの設計があれば、実装の依頼と一緒に渡せます。設計手順は言語やテストフレームワークに依存しません。Python では、実装指針を使って設計を Hypothesis と pytest に対応付けられます。

## 構成

| 資料 | 内容 |
| --- | --- |
| [スキルの入口](skills/pbt-design/SKILL.md) | モード、設計手順、参照資料 |
| [プロパティパターン集](skills/pbt-design/references/property-patterns.md) | 11パターンの適用条件、発見するための問い、具体例、不適切な適用例 |
| [生成戦略パターン集](skills/pbt-design/references/strategy-patterns.md) | 入力の分割、グラフの構築、状態を持つ操作列の生成、想定不具合を引き起こす条件 |
| [オラクルパターン集](skills/pbt-design/references/oracle-patterns.md) | 実装から独立した判定方法と、各方法が見逃し得る不具合 |
| [設計ワークシート](skills/pbt-design/references/test-design-worksheet.md) と [品質レビューチェックリスト](skills/pbt-design/references/quality-review.md) | レビュー用の設計書、仕様との対応関係、不具合を検出できるかの確認 |
| [Hypothesis・pytest 実装指針](skills/pbt-design/references/hypothesis-pytest.md) | テスト実装、縮小、再現、状態分離 |
| 設計例 | [純粋関数](skills/pbt-design/references/examples/pure-function.md)、[グラフ変換](skills/pbt-design/references/examples/graph-transformation.md)、[状態を持つシステム](skills/pbt-design/references/examples/stateful-system.md)、[Houdini](skills/pbt-design/references/examples/houdini.md) |
| [出典と設計上の位置づけ](skills/pbt-design/references/sources.md) | 原著論文、公式ドキュメント、このスキル独自の設計上の取り決め |
| [評価シナリオ](evals/scenarios.md) | 再利用できるプロンプト、採点基準、改訂前後の比較手順 |

## pbt-readability

[`skills/pbt-readability`](skills/pbt-readability/) は、プロパティベーステストのコードを、読んだ人に入力の条件と期待する結果が伝わる形で書く・直す・レビューするスキルです。何を確かめるかは `pbt-design` で設計し、そのコードの読みやすさを `pbt-readability` で整えます。どちらも、ディレクトリ単体でコピーして使えます。

> $pbt-readability を使って、tests/test_orders_properties.py を読みやすさの観点でレビューしてください。

評価シナリオは [evals/pbt-readability-scenarios.md](evals/pbt-readability-scenarios.md) にあります。

## スキルの保守

`SKILL.md` には検証対象を問わず使う手順を置きます。特定のフレームワークや分野に固有の詳細は、参照資料にまとめて入口からリンクします。変更時はプルリクエストに、変更の理由、影響を受けるシナリオ、確認方法を記録します。評価プロンプトと採点基準は、改訂前後で比較できるように管理します。

参照 CLI が利用できる場合は `skills-ref validate skills/pbt-design` で形式を検証し、影響を受ける[評価シナリオ](evals/scenarios.md)でスキルの出力を確認します。 [Agent Skills の仕様とバリデーター](https://agentskills.io/specification)

## ライセンス

[MIT License](LICENSE) で公開しています。
