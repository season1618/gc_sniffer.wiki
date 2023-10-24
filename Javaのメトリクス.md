## CYCLO
循環的複雑度(サイクロマチック複雑度)とは、メソッドにおける処理の分岐数。特定のトークンに応じて加算していけば計算できる。PMDでは基本的に

- 基準の複雑度1
- if, while, do, for, case, catch, throw, 三項演算子ごとに+1
- if, while, do, for, switch文/式の条件式内の&&, ||ごとに+1
- lambda式の子要素は考慮しない

となっている。条件式内の論理演算子ごとに加算するのはJavaの論理演算子が短絡評価されるため。

オプションとして論理演算子を無視するignoreBooleanPathsとassertを考慮するconsiderAssertがある。

## WMC(Weighted Method Count)
クラスに含まれるメソッドの重みの和。PMDでは循環的複雑度のコンストラクタを含めた和を用いる。

## ATFD(Access to Foreign Data)
クラスにおいて、外部クラスのフィールドへのアクセサによる間接アクセスを含めたアクセス数。外部のクラスへの依存の程度を表す。

PMDでは、フィールドは非staticなものに限定している。またアクセサの定義は

- getter: メソッド名がget, isで始まり、引数を取らないもの。
- setter: メソッド名がsetで始まり、引数を一つ以上取るもの。

となっている。

本来は意味解析をしてフィールドが属しているクラスを割り出すべきだが、面倒なのでオブジェクト名とフィールド名だけから判断している。staticなフィールドはクラス名から引くので、Javaの命名規則に従っている場合オブジェクト名はパスカルケースになる。

## TCC(Tight Class Cohesion)
クラス内のメソッド対の内、自クラス内の共通のフィールドにアクセスしているものの割合。データの参照がクラス内でどれだけ完結しているかを表す。PMDではコンストラクタは含めていないと思われる。

これもフィールド名のみから判断している。

## God Class
God Classとは、単独で様々な機能を担うクラス。オブジェクト指向設計では基本的に一つのクラスには一つの機能を割り当てた方が良い。具体的には

- ATFD > FEW: 外部のクラスへの依存が大きい。
- WMC >= VERY HIGH: 規模が大きく、複雑。
- TCC < 1/3: データの参照がクラス内で完結していない。

PMDではclassだけでなくenumも数える。閾値には規定でATFD > 5 && WMC >= 47 && TCC < 1/3を用いている。

## 参考
文献
- [Object-Oriented Metrics in Practice: Using Software Metrics to Characterize, Evaluate, and Improve the Design of Object-Oriented Systems](https://link.springer.com/book/10.1007/3-540-39538-5): 5章にGod Classの定義がある。
- [A Complexity Measure](http://www.literateprogramming.com/mccabe.pdf): 循環的複雑度が提案された論文。
- [JavaMetrics (PMD Java 7.0.0-rc4 API)](https://docs.pmd-code.org/apidocs/pmd-java/7.0.0-rc4/net/sourceforge/pmd/lang/java/metrics/JavaMetrics.html#CYCLO): PMDの循環的複雑度。

実装
- https://pmd.github.io/: Javaによる静的解析ツール。様々な言語で使える。
- https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/metrics/internal/
    - [CycloVisitor.java](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/metrics/internal/CycloVisitor.java)
    - [AtfdBaseVisitor.java](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/metrics/internal/AtfdBaseVisitor.java)
    - [JavaMetrics.java#L474](https://github.com/pmd/pmd/blob/20a7f612d849b4207cef8ff685153a53699c410f/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/metrics/JavaMetrics.java#L474)
    - [JavaMetrics.java#L479](https://github.com/pmd/pmd/blob/20a7f612d849b4207cef8ff685153a53699c410f/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/metrics/JavaMetrics.java#L479)