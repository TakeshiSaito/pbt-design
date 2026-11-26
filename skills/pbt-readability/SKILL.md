---
name: pbt-readability
description: プロパティベーステスト（PBT）のテストコードを、読んだ人に入力の条件と期待する結果が伝わる形で書く・直す・レビューする。生成戦略（Strategy）と `@given` の引数の名前、成功と失敗のテストの分け方、期待値を求めるヘルパー、変更前の状態の比べ方を扱う。「このプロパティテストを読みやすくして」「Hypothesis のテストをレビューして」「生成戦略や引数の名前をどう付ける？」と言われたとき、PBT のテストコードを書いた直後や書き直すときに使う。何を確かめるかの設計（プロパティ、故障モデル、生成戦略の到達性、オラクル）は pbt-design が担当する。
license: MIT
---

# プロパティベーステストを読みやすく書く

例を並べるテストでは、入力の値を読めば、どの場合を確かめているかが分かる。プロパティベーステストでは入力を生成するので、その値がコードに現れない。読み手に条件を伝えられるのは、テスト名、生成戦略（Strategy）の名前、`@given` の引数の名前だけになる。この3か所に入力の条件を書き、テスト本体には操作と期待する結果だけを残す。3か所のどれを読んでも同じ条件が分かれば、読み手は本体を追わずにテストの意図をつかめる。

このスキルが扱うのは読みやすさである。何を確かめるか、不具合を検出できるかは `pbt-design` スキルで設計する。

## 進め方

1. テストごとに「〈どんな入力〉に対して〈何が成り立つ〉」を一文で言う。既存のコードを直すときは、今のテストが何を主張しているかを先にこの形で書き出す。
2. 一文に「場合によって結果が変わる」が入るなら、条件ごとにテストを分ける。
3. 〈どんな入力〉を生成戦略と引数の名前にする。〈何が成り立つ〉をテスト名の結果とアサーションにする。テスト名はプロジェクトの命名規約に従う。
4. 下の観点で確認する。
5. 書き直したらテストを実行し、結果を報告する。エラーメッセージの照合をやめた、生成しなくなった入力があるなど、確かめる内容が変わった点も報告する。読み手が知らないうちに検証が弱くなるのを防ぐためである。

レビューだけを頼まれた場合は、該当する行、読み手が何を読み取れないか、直し方の例を示し、コードは変更しない。

## 観点

口座からの出金を例にする。金額が残高以下なら残高が減る。残高を超えたら失敗し、残高は変わらない。

```python
balances = st.integers(min_value=0, max_value=1000)
amounts = st.integers(min_value=1, max_value=2000)


def expected_balance(balance, amount):
    if amount > balance:
        return balance
    return balance - amount


@given(balance=balances, amount=amounts)
def test_withdraw(balance, amount):
    account = Account(balance)

    if amount > balance:
        with pytest.raises(InsufficientFunds):
            account.withdraw(amount)
    else:
        account.withdraw(amount)

    assert account.balance == expected_balance(balance, amount)
```

テスト名と `@given` の行からは、口座から出金することしか分からない。成功する条件と失敗する条件は、本体の分岐と `expected_balance` を読み終えるまで分からない。直した形は次のとおり。

```python
balances = st.integers(min_value=0, max_value=1000)
positive_amounts = st.integers(min_value=1, max_value=1000)


@given(amount=positive_amounts, remainder=balances)
def test_withdraw_within_the_balance_leaves_the_remainder(amount, remainder):
    account = Account(balance=amount + remainder)

    account.withdraw(amount)

    assert account.balance == remainder


@given(balance=balances, shortfall=positive_amounts)
def test_withdraw_more_than_the_balance_fails_and_keeps_the_balance(balance, shortfall):
    account = Account(balance)
    before = account.balance

    with pytest.raises(InsufficientFunds):
        account.withdraw(balance + shortfall)

    assert account.balance == before
```

### 条件ごとにテストを分ける

入力によって期待する結果が変わるなら、本体の `if/else` で振り分けず、結果ごとに別のテストにする。振り分けがあると、どの入力が成功しどの入力が失敗するかという仕様が、分岐の条件の中に隠れる。分けると、仕様がテスト名の一覧に並び、失敗したときもテスト名からどの条件が破れたかが分かる。

広く探索する生成戦略は、すべての入力で同じ結果が成り立つテスト（往復変換や不変条件など）に使う。入力の分類を記録するための `event()` の分岐は、期待する結果を変えないので残してよい。

### 生成戦略と引数の名前で条件を言う

`amounts` や `values` のような型だけを表す名前は、何が入り得るかを伝えない。テストが依存している条件を名前に入れる。

| 条件の種類 | 条件が読めない | 条件が読める |
| --- | --- | --- |
| 値の範囲 | `amount=amounts` | `amount=positive_amounts` |
| 値どうしの関係 | `balance=balances, amount=amounts` | `balance=balances, shortfall=positive_amounts` |
| 構造 | `values=st.lists(st.integers())` | `values=lists_with_a_duplicate()` |
| 状態 | `stack=stacks()` | `stack=full_stacks()` |

値どうしの関係が条件になるときは、関係そのものを引数にする。上の例では、残高を超える金額を `amount` として生成せず、不足分の `shortfall` を生成して、本体で `balance + shortfall` と組み立てている。引数の名前と組み立ての1行から、金額が必ず残高を超えることが読める。

### 名前が約束する条件は、組み立てて満たす

`lists_with_a_duplicate` という名前の生成戦略が重複のないリストも返すなら、名前が読み手を誤らせる。条件を満たす値は、偶然に任せたり `filter` や `assume` で残りを捨てたりせず、組み立てて作る。残高を超える金額は、`assume(amount > balance)` で絞り込む代わりに `balance + shortfall` で作る。構造の条件は、`@st.composite` で必要な部分を先に作る。

```python
@st.composite
def lists_with_a_duplicate(draw):
    values = draw(st.lists(st.integers(), min_size=1, unique=True))
    duplicated = draw(st.sampled_from(values))
    position = draw(st.integers(min_value=0, max_value=len(values)))
    return [*values[:position], duplicated, *values[position:]]
```

`assume` は、組み立てた後にまれに残る衝突を除く用途にとどめる。たとえば、新しく生成した名前がたまたま登録済みの名前と一致した場合である。`assume` の条件もテストの前提なので、本体の先頭に置く。実行時に `--hypothesis-show-statistics` で棄却の割合を確認する。

### 期待値を本番コードと同じ手順で求めない

`expected_balance` のように、入力から期待する値やエラーを計算するヘルパーは、検証対象と同じ判定の写しになりやすい。写しになると、仕様がヘルパーの中に隠れ、検証対象と同じ誤りをテストも持つ。

条件ごとにテストを分ければ、期待する結果は各テストに直接書ける。さらに、期待する結果を先に生成し、そこから入力を組み立てると、計算そのものが要らなくなる。上の例では、出金後に残るはずの `remainder` を生成し、残高を `amount + remainder` として作っている。

エラーメッセージを一字一句まで照合するかどうかは、メッセージが仕様かどうかで決める。仕様でなければ、例外の型と、変更が起きていないことを確かめる。

### 変更前の状態に名前を付ける

「失敗したら前の状態を保つ」と言うテストでは、操作の前に状態を取り、`before` のような名前を付けて、操作の後と比べる。上の例の `before = account.balance` がこれにあたる。セットアップで使った値を期待値にもう一度書くと、「前と同じ」という意図が読めない。セットアップが複数の手順になると、期待値の直し忘れも起きる。

### 何を比べているかが読めるアサーションにする

状態をヘルパーでタプルなどにまとめて一度に比べると、どの位置が何を表すかを読み手が覚えておく必要がある。

```python
assert balances_of(source, target) == (remainder, amount)
```

確かめる項目ごとに、属性の名前が見える形で比べる。

```python
assert source.balance == remainder
assert target.balance == amount
```

順序が仕様でないコレクションは、`set` や `sorted` を使って比べ、順序を問わないことをコードで示す。

## 設計のあるテストを直すとき

`pbt-design` の設計に基づくテストでは、ケース ID をプロジェクトの規約に合う場所（テスト名の接頭辞、または近くの対応表）に残す。ID は入力の条件を表さないので、名前の残りの部分と引数で条件を言う。

書き直しによって、生成される入力の範囲やオラクルが設計と変わる場合は、変えた点を示して設計に戻る。到達できる条件や検出力に疑問が出た場合も同じである。

## 出典

名前に条件を入れる、誤解されない名前にする、テストで大切な詳細を目立たせるという考え方は、Boswell と Foucher の *The Art of Readable Code*（2011年、邦訳『リーダブルコード』）の2章、3章、14章に基づく。生成戦略の API は、プロジェクトで使うバージョンの [Hypothesis の生成戦略リファレンス](https://hypothesis.readthedocs.io/en/latest/reference/strategies.html)で確認する。条件ごとの分け方と各観点の整理は、このスキルの取り決めである。
