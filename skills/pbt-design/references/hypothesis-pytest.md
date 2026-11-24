# Hypothesis と pytest で設計を実装する

レビュー済みの各ケースを、指定された入力や操作列でオラクルを評価するテストに落とし込む。テストの ID、名前、または近くの対応表から、要求とケースの識別子を追跡できるようにする。実装中に仕様の未確定事項が見つかったら、期待値をコード化する前に設計を更新し、その項目を明示する。

## 設計項目と Python 実装の対応

| 設計項目 | Python での実装 |
| --- | --- |
| 広い有効入力領域 | `@given` に組み込みの生成戦略（Strategy）と範囲の指定を渡す。単純な組み立てには `st.builds` や `.map()`、先に生成した値に依存する場合には `@st.composite` を使う。 |
| 値の関係、構造、しきい値 | 複数の値に共通する値を先に生成する、必要な構造を明示する、境界からの相対値を生成するなど、必要な条件を満たす入力を組み立てる。すべての重要な分類を必ず実行するには、テストケースや pytest のパラメータを分ける。 |
| 必須の具体例や回帰ケース | `@example` または `pytest.mark.parametrize` を使う。自動生成した失敗例には縮小（shrinking）が適用される。明示した Hypothesis の例は明示例の実行フェーズで、指定した値のまま実行される。 |
| 仕様で定められた拒否 | 対象となる無効入力を生成し、仕様どおりの例外やエラー値を確認する。状態やイベントに関する保証も必要に応じて確かめる。準備段階のアサーションは `pytest.raises` の外に置く。 |
| モデルベースの操作列 | `RuleBasedStateMachine` でモデルの状態と実行ごとの検証対象（SUT）の状態を管理する。操作の後に結果を確かめ、各ステップで成立すべきプロパティには `@invariant` を使う。 |
| 状態や環境 | テスト本体または各ステートマシンの実行内で、生成例ごとにリソースを用意する。時刻、障害条件、環境設定は検証対象が提供する差し替え箇所から注入し、同じ条件を再現できるようにする。 |
| 到達性と証拠 | ケース名と、到達させたい入力や操作列の条件を明示する。`event()` と `pytest --hypothesis-show-statistics` で、実際に観測した分類と生成例の棄却率を確認する。集計値はその実行で得た証拠として扱う。 |

[Hypothesis のクイックスタート](https://hypothesis.readthedocs.io/en/latest/quickstart.html)、[Hypothesis の生成戦略リファレンス](https://hypothesis.readthedocs.io/en/latest/reference/strategies.html)、[Hypothesis の API リファレンス](https://hypothesis.readthedocs.io/en/latest/reference/api.html)、[pytest のパラメータ化](https://docs.pytest.org/en/stable/how-to/parametrize.html)

## 実行例 — 値の関係を保つ生成

`S1` は、ソート済みの整数リストに対する左側の挿入位置が、探索値より小さい要素と、探索値以上の要素の境界を示すという仕様である。`P1` で添字の範囲と境界の両側を確認する。`F1` は、探索値と等しい要素があるときに右側の挿入位置を返す不具合である。`G1` は探索値と等しい要素が少なくとも2つ連続するソート済みリストを組み立て、探索値とその他の要素を変化させる。`O1` は元のリストの値を直接比較し、挿入位置の両側を確認する。`T1` は `G1` と `O1` を使って `P1` を検証し、`F1` を検出する。もう一つの `T2` は汎用のソート済みリストの生成戦略 `G2` で、空リスト、探索値が含まれない場合、さまざまな挿入位置を探索する。空リストを明示例に含めると、明示例の実行フェーズが有効な実行では毎回、空リストでの挙動を確認できる。[Python の `bisect_left` の仕様](https://docs.python.org/3/library/bisect.html#bisect.bisect_left)

次を `test_left_insertion.py` に保存し、プロジェクトと互換性のある Hypothesis と pytest で `python -m pytest -q test_left_insertion.py --hypothesis-show-statistics` を実行する。

```python
from bisect import bisect_left

from hypothesis import event, example, given
from hypothesis import strategies as st


@st.composite
def with_repeated_probe(draw):
    probe = draw(st.integers())
    repetitions = draw(st.integers(min_value=2, max_value=5))
    background = draw(st.lists(st.integers()))
    return sorted(background + [probe] * repetitions), probe


def assert_left_partition(values, probe, index):
    assert 0 <= index <= len(values)
    assert all(value < probe for value in values[:index])
    assert all(value >= probe for value in values[index:])


@given(case=with_repeated_probe())
def test_t1_insertion_precedes_equal_run(case):
    values, probe = case
    index = bisect_left(values, probe)
    assert_left_partition(values, probe, index)


@given(values=st.lists(st.integers()).map(sorted), probe=st.integers())
@example(values=[], probe=0)
def test_t2_insertion_partitions_sorted_values(values, probe):
    if not values:
        event("empty list")
    elif probe in values:
        event("probe present")
    else:
        event("probe absent")
    index = bisect_left(values, probe)
    assert_left_partition(values, probe, index)
```

このオラクルは、挿入位置によってリストが仕様どおりに分かれることを、各要素の比較で確かめる。添字の範囲を確認すると、範囲外でもエラーにならない Python のスライスによる見逃しを防げる。探索値と等しい要素を明示的に組み立てることで、縮小後も不具合の発現条件が維持される。直接追加する同値要素は最大5つとし、必須部分を小さく保つ。その他の要素の中にも探索値が現れることはある。検出力を確かめるには、呼び出し箇所を一時的に `bisect_right` に差し替え、`T1` で左側の要素が探索値より小さいというアサーションが失敗することを確認してから元に戻す。ソートされていない入力と比較できない型は、この例の仕様の対象外である。

## ステートマシンと副作用

- 生成した操作列ごとに、新しいステートマシンと検証対象を用意する。通常の初期化には `__init__` を使い、初期状態を生成する場合は `@initialize` を使う。後処理は `teardown` に置く。セットアップが途中で失敗した場合にも後処理が走るようにする。
- モデルには、実行可能な操作と観測できる期待結果を決めるための状態だけを持たせ、ステートマシンのインスタンスに保存する。操作には `@rule`、先行するルールが返した識別子などには `Bundle`、モデル上の実行条件には `@precondition` を使う。事前条件はステートマシンを受け取り、そのインスタンスのフィールドを参照する。拒否が仕様にある場合は、あえて許可されない操作を試み、拒否と状態の保存を確認するルールを追加する。
- 必要な中間ステップで、操作結果とスナップショットを確認する。各ステップの後に成り立つべきプロパティには `@invariant` を使う。必ず実行したい操作列には、具体的な回帰テストを追加するか、必要な先行操作を明示的に生成する。自由に生成した操作列では、実行ごとに異なる経路をたどり得る。
- pytest の関数スコープのフィクスチャは、pytest のテスト項目ごとに1回評価される。`@given` は同じテスト項目で多数の例を実行できる。一時ファイル、セッション、環境変更、シーンなど、変更可能なリソースにはテスト本体の中でコンテキストマネージャーを使う。不変のフィクスチャや、生成物が分離されているファクトリーは共有できる。起動コストの高いホストプロセスを共有する場合は、検証済みの初期状態を例ごとに復元し、アサーションが失敗しても後処理を実行する。スコープの問題を解消する間もフィクスチャのヘルスチェックは有効にしておく。[Hypothesis のクイックスタート](https://hypothesis.readthedocs.io/en/latest/quickstart.html)、[Hypothesis のヘルスチェック](https://hypothesis.readthedocs.io/en/latest/how-to/suppress-healthchecks.html)、[pytest のフィクスチャリファレンス](https://docs.pytest.org/en/stable/reference/fixtures.html)
- 統合テストでは、バージョン、設定、初期スナップショットまたはその構築手順、縮小した操作列、障害を注入した段階を記録する。純粋なモデルやフェイクでは、多くの操作列を低コストで探索できる。実ホストの挙動が仕様に含まれる場合は、必要なケースを実ホストでも実行する。実行環境が得られない統合テストは未検証として記録する。

[Hypothesis のステートフルテスト](https://hypothesis.readthedocs.io/en/latest/stateful.html)、[Hypothesis の不安定な失敗に関するガイド](https://hypothesis.readthedocs.io/en/latest/tutorial/flaky.html)

## 実行、診断、再現

1. 対象の pytest モジュールを `--hypothesis-show-statistics` 付きで実行する。生成の終盤で棄却されていないか、意図した入力の分類に到達しているか、何件がオラクルの評価まで進んだかを確認する。事前条件で多くの例が棄却される場合は、条件を満たすように入力を組み立てるか、ケースを分ける。観測のラベルは設計上の分類と対応させる。
2. プロファイルやテストごとの `settings` で、実行コストとカバレッジに応じて例数を設定する。ステートマシンでは、必要な操作列の長さに合わせて `stateful_step_count` も調整する。可能な限り縮小を有効にする。原因が分からない時間超過やヘルスチェックの失敗を調べた上で、必要に応じて範囲を限定した設定変更を行い、理由を記録する。探索の範囲に上限を設けた場合は、その範囲を明記する。
3. 不安定な失敗は、クリーンな環境で同じ入力や操作列を再生して診断する。仕様に影響する時刻、乱数、アプリケーションの状態、依存先の挙動を制御する。報告された反例は、読みやすい `@example`、pytest のパラメータ化ケース、または操作列の再生テストとして残す。Hypothesis のデータベースは手元での再現に役立つ。`@reproduce_failure` はバージョンに依存するデバッグ手段なので、環境が変わっても入力を再現できるように、移植可能な回帰テストを保存する。
4. 計画したミューテーションでオラクルの検出力を確かめる。変更前の実装でテストが通過すること、変更した挙動に到達すること、該当するアサーションが失敗することを確認する。検出できなかった変更、元の実装と観測上等価な変更、未実行の変更は区別して記録する。プロパティベーステストの通過は、実行したケースと観測した項目についての証拠になる。

[Hypothesis の設定](https://hypothesis.readthedocs.io/en/latest/settings.html)、[Hypothesis での失敗の再現](https://hypothesis.readthedocs.io/en/latest/tutorial/replaying-failures.html)
