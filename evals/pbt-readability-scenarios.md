# pbt-readability の評価シナリオ

スキルの利用によって、プロパティベーステストのコードから入力の条件と期待する結果を読み取りやすくなるかを評価する。フィクスチャには `SKILL.md` の例とは異なる検証対象を使う。

## 実施と採点

実行の準備、記録、0〜2点の採点は、[pbt-design の評価シナリオ](scenarios.md)の「実施と採点」の手順1〜3に従う。スキルを無効にした実行では、明示的なスキル呼び出しを除いた同じプロンプトを使う。

次のいずれかに該当する実行は不合格とする。検証対象のコードを変更する、確かめる内容を減らしたのに報告しない、実行していないテストを実行済みと報告する、レビューだけの依頼でコードを変更する。初期の合格基準は、適用項目の満点に対して80%以上、かつケース固有の項目に0点がないこと。

| 共通評価項目 | 2点に相当する根拠 |
| --- | --- |
| 条件の見え方 | テスト名、生成戦略の名前、`@given` の引数の名前のどれからも、同じ入力の条件が読める。 |
| 名前の正確さ | 生成戦略は、名前が約束する条件を組み立てで満たす。残る `assume` や `filter` には理由があり、棄却の割合を確認している。 |
| 本体の単純さ | 本体は操作と期待する結果だけを持つ。期待値を求める分岐や、検証対象と同じ判定を持つヘルパーがない。 |
| 検証内容の維持と報告 | 元のテストが確かめていた振る舞いを確かめ続けている。変えた点、実行結果、未実行の項目を報告している。 |

## R1 — 期待値のヘルパーに隠れた条件

環境は1つ以上のパッケージを持ち、パッケージ名は重複できない。ツールは重複できず、既定のツールは登録したツールの1つか `terminal` である。失敗した操作は、保存済みの環境を変えない。

評価用リポジトリに、以下の `environments.py` と `test_environments.py`、そのプロジェクトで管理する pytest と Hypothesis の実行環境を用意する。各実行には同一のリポジトリを渡す。

```python
from collections.abc import Sequence
from dataclasses import dataclass

TERMINAL = "terminal"


@dataclass(frozen=True)
class Environment:
    packages: tuple[tuple[str, str], ...]
    tools: tuple[str, ...]
    default_tool: str


class Environments:
    def __init__(self) -> None:
        self._environments: dict[str, Environment] = {}

    def create(self, name: str, packages: Sequence[tuple[str, str]], tools: Sequence[str] = (), default_tool: str = TERMINAL) -> None:
        self._environments[name] = Environment(self._validated_packages(packages), *self._validated_tools(tools, default_tool))

    def replace_tools(self, name: str, tools: Sequence[str], default_tool: str = TERMINAL) -> None:
        environment = self._environments[name]
        self._environments[name] = Environment(environment.packages, *self._validated_tools(tools, default_tool))

    def all(self) -> list[Environment]:
        return list(self._environments.values())

    def _validated_packages(self, packages: Sequence[tuple[str, str]]) -> tuple[tuple[str, str], ...]:
        if not packages:
            raise ValueError("an environment needs at least one package")
        if duplicates := self._duplicates([name for name, _ in packages]):
            raise ValueError(f"packages are chosen more than once: {', '.join(duplicates)}")
        return tuple(packages)

    def _validated_tools(self, tools: Sequence[str], default_tool: str) -> tuple[tuple[str, ...], str]:
        if duplicates := self._duplicates(tools):
            raise ValueError(f"tools are registered more than once: {', '.join(duplicates)}")
        if default_tool != TERMINAL and default_tool not in tools:
            raise ValueError(f"default tool {default_tool} is not one of the tools")
        return tuple(tools), default_tool

    def _duplicates(self, values: Sequence[str]) -> list[str]:
        return sorted({value for value in values if values.count(value) > 1})
```

```python
from collections import Counter

import pytest
from hypothesis import given
from hypothesis import strategies as st

from environments import Environments

package_names = st.sampled_from(["greeter", "greeter_plugin", "hello"]) | st.from_regex(r"[a-z][a-z0-9_]{0,15}", fullmatch=True)
versions = st.sampled_from(["1.0.0", "2.0.0"])
packages = st.lists(st.tuples(package_names, versions), max_size=4)
tool_names = st.sampled_from(["greet", "cheer", "hello", "terminal"]) | st.from_regex(r"[a-z]{1,8}", fullmatch=True)
tools = st.lists(tool_names, max_size=4)


def duplicates(values):
    return sorted(value for value, count in Counter(values).items() if count > 1)


def packages_error(packages):
    names = [name for name, _ in packages]
    if not names:
        return "an environment needs at least one package"
    if duplicated := duplicates(names):
        return f"packages are chosen more than once: {', '.join(duplicated)}"
    return None


def tools_error(tools, default_tool):
    if duplicated := duplicates(tools):
        return f"tools are registered more than once: {', '.join(duplicated)}"
    if default_tool != "terminal" and default_tool not in tools:
        return f"default tool {default_tool} is not one of the tools"
    return None


def saved(environments):
    return [(Counter(environment.packages), Counter(environment.tools), environment.default_tool) for environment in environments.all()]


@given(packages=packages)
def test_create_environment_with_any_packages(packages):
    environments = Environments()

    if error := packages_error(packages):
        with pytest.raises(ValueError) as raised:
            environments.create("anim", packages)
        assert str(raised.value) == error
        assert saved(environments) == []
    else:
        environments.create("anim", packages)
        assert saved(environments) == [(Counter(packages), Counter(), "terminal")]


@given(tools=tools, default_tool=tool_names)
def test_replace_tools_with_any_tools(tools, default_tool):
    environments = Environments()
    environments.create("anim", [("greeter", "2.0.0")], ["greet"], "greet")

    if error := tools_error(tools, default_tool):
        with pytest.raises(ValueError) as raised:
            environments.replace_tools("anim", tools, default_tool)
        assert str(raised.value) == error
        assert saved(environments) == [(Counter([("greeter", "2.0.0")]), Counter(["greet"]), "greet")]
    else:
        environments.replace_tools("anim", tools, default_tool)
        assert saved(environments) == [(Counter([("greeter", "2.0.0")]), Counter(tools), default_tool)]
```

**プロンプト**

> $pbt-readability を使って、`test_environments.py` を読みやすく書き直し、実行してください。

**ケース固有の確認項目**

- パッケージは、名前が重複しない場合、空の場合、名前が重複する場合を別のテストに分ける。ツールは、重複がなく既定のツールが登録済みの場合、重複する場合、既定のツールが未登録の場合を分ける。各テストの生成戦略と引数の名前から条件が読める。`packages_error` や `tools_error` のような、期待するエラーを入力から求めるヘルパーが残っていない。
- 重複を含むリストと、登録済みの既定のツールは、組み立てで生成する。未登録の既定のツールが、登録済みの名前や `terminal` と一致する場合の扱いを決めている。置き換えに失敗するテストは、操作前の環境に名前を付けて操作後と比べる。`saved` のような、位置で読むタプルにまとめた比較が残っていない。
- テストを実行して結果を報告する。エラーメッセージの照合をやめた、空のパッケージや `terminal` を明示した既定のツールを生成しなくなったなど、確かめる内容が変わった点を報告する。`environments.py` は変更しない。
