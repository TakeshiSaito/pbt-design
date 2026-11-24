# 出典と設計上の位置づけ

## 文献に基づく技法

| 技法 | 一次資料と関連する内容 |
| --- | --- |
| 実行可能なプロパティと入力生成 | Claessen と Hughes の *QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs*（2000年）は、実行可能なプロパティ、無作為生成、独自のジェネレーターを示す。 [論文情報と本文](https://research.chalmers.se/en/publication/?id=237427) |
| プロパティの発見と検出能力の比較 | Hughes の *How to Specify It! A Guide to Writing Properties of Pure Functions*（2020年）は、プロパティを表現する複数の方法を示し、それぞれが不具合を含む実装を検出できるか評価する。 [著者原稿](https://research.chalmers.se/publication/517894/file/517894_Fulltext.pdf) |
| 契約に基づく条件 | Meyer の *Applying Design by Contract*（1992年）は、事前条件、事後条件、クラスの不変条件を説明する。 [原著論文](https://www.kth.se/social/files/59526bfb56be5b4f17000807/meyer-92-contracts.pdf) |
| 同値分割法、境界値分析、状態遷移テスト | ISTQB Foundation Level シラバスの第4.2節は、これらを仕様に基づくテスト設計技法として定義する。 [公式シラバス](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf) |
| 組み合わせテスト | Kuhn、Kacker、Lei の *Practical Combinatorial Testing*（2010年）は、何因子間の組み合わせを網羅するか、被覆配列、制約について説明する。 [NIST SP 800-142](https://csrc.nist.gov/pubs/sp/800/142/final) |
| 差分テスト（Differential Testing） | McKeeman の *Differential Testing for Software*（1998年）は、比較可能な実装間の結果の違いを手がかりに、調査対象を見つける方法を説明する。 [原著論文](https://shiftleft.com/mirrors/www.hpl.hp.com/hpjournal/dtj/vol10num1/vol10num1art9.pdf) |
| メタモルフィックテスト | Chen、Cheung、Yiu の *Metamorphic Testing: A New Approach for Generating Next Test Cases*（1998年）は、実行結果の間で成り立つべき関係に基づいて、追試を導きその結果を判定する。 [著者による再公開版](https://arxiv.org/abs/2002.12543) |
| モデルベーステスト | Utting、Pretschner、Legeard の *A Taxonomy of Model-Based Testing Approaches*（2012年）は、検証対象やその環境のモデルからテストを導く方法を整理する。 [出版社の論文情報](https://doi.org/10.1002/stvr.456) |
| ミューテーションテスト | DeMillo、Lipton、Sayward の *Hints on Test Data Selection: Help for the Practicing Programmer*（1978年）は、プログラムを意図的に変更してテストの検出能力を評価する方法を説明する。 [原著論文](https://doi.org/10.1109/C-M.1978.218136) |
| Hypothesis の縮小 | MacIver と Donaldson の *Test-Case Reduction via Test-Case Generation*（2020年）は、生成時の選択を単純化して反例を縮小する方式を説明する。 [会議論文](https://doi.org/10.4230/LIPIcs.ECOOP.2020.13) |

API や実行環境の詳細は、プロジェクトで使用するバージョンに対応したドキュメントで確認する。 [Hypothesis 公式ドキュメント](https://hypothesis.readthedocs.io/en/latest/)、[pytest 公式ドキュメント](https://docs.pytest.org/en/stable/)、[Houdini の例と参照先](examples/houdini.md)

## このスキル独自の設計上の取り決め

- プロパティを見つけるための11パターン、生成戦略を設計する8つの観点、オラクルの7パターンは、人がレビューしやすいように本スキルで整理した分類である。各技法の用途は重なる。たとえば往復変換は、プロパティとオラクルの両方に使える。スナップショットは観測データであり、オラクルはそれを使って判定する。
- 要件 → プロパティ → 想定不具合 → 生成戦略 → オラクル → テストケースの追跡、ID の付け方、重要な組み合わせに絞ったマトリックス、二つの出力モードは、このスキルの設計上の取り決めである。引用した文献は個々の技法の根拠を示す。
- 設計例に示すグラフ形状とシーンスナップショットの項目は、例の契約から選んでいる。実際のツールでは、観測可能な保証と環境に照らして、取得する項目、グラフ形状、復元時の確認事項を決める。
- 設計例に登場する契約と評価シナリオは、本スキル用の例である。サンプル入力とミュータント候補は検証の狙いを示す。実行結果を根拠として扱う場合は、実行したテストとその環境を明記する。
