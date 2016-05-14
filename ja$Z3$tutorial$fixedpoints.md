# Fixed-points in Z3
[RiSE4fun にある Z3 のガイド](http://rise4fun.com/Z3/tutorial/fixedpoints)の適当日本語訳。

1. [Introduction](#introduction)
2. [Basic Datalog](#basic_datalog)
3. [Engine for Property Directed Reachability](#engine_for_property_directed_reachability)
4. [Traffic Jam](#traffic_jam)
5. [Syntax](#syntax)
6. [tutorials](#tutorials)

Z3 は、定点制約を持つ muZ と呼ばれる拡張機能を含んでいます。このチュートリアルでは、このエンジンの機能をデモするいくつかの例が含まれています。論文 [μZ - An Efficient Engine for Fixed-Points with Constraints. (CAV 2011)](http://research.microsoft.com/en-us/people/nbjorner/z3fix.pdf) と [Generalized Property Directed Reachability (SAT 2012)](http://research.microsoft.com/en-us/people/nbjorner/z3pdr.pdf) は、エンジンの主な機能のいくつかを説明します。コーナーにある `edit` リンクをクリックすることで、例の理解度を確認します。ツールがなんと返すのか、あなた自身で試してみてください！フィードバックやコメント、訂正などがあれば、nbjorner@microsoft.com へ情報をお送りください。



## <a name="introduction"> Introduction
このチュートリアルでは、Z3 で使用可能な定点ユーティリティの一部をカバーします。主な機能は、基本的な Datalog エンジン、関係代数と Property Directed Reachability アルゴリズムの一般化に基づいたエンジン、および [Duality](http://research.microsoft.com/en-us/projects/duality/default.aspx) エンジンです。



## <a name="basic_datalog"> Basic Datalog
デフォルトの定点エンジンは、ボトムアップの Datalog エンジンです。これは、有限の関係で動作し、有限の関係を表現するよくある方法のハッシュテーブルのような、有限のテーブル表現を使用します。


### 関係、ルールおよびクエリ
最初の例では、どのようにして関係、ルールを宣言し、クエリを呼び出すのかを示しています：
```lisp
(declare-rel a ())
(declare-rel b ())
(declare-rel c ())
(rule (=> b a))
(rule (=> c b))

(set-option :fixedpoint.engine datalog)
(query a)

(rule c)
(query a
 :print-answer true)

; Result ---
; unsat
```

例では、基本的なコンストラクタのいくつかを示しています。
```lisp
(declare-rel a ())
```

0 項の関係 `a` を宣言します。
```lisp
(rule (=> b a))
```

`a` は `b` から、次のルールを作成します。一般的には、複数の前提のルールと、式を使用する名前を作成することができます。
```lisp
(rule (=> (and b c) a) name)
```

名前は任意です。これは、導出した証明でルールを追跡するために使用されます。例を続けると、`b` が確立されていなければ、`a` は false になります。
```lisp
(query r)
```

関係 `a` を導出することができるかどうかを確認します。ルールは、`b` が確立されている場合 `a` になり、`c` が確立されている場合 `b` になる、ということを言っています。しかし、`c` を確立するものはなく、`b` もまた確立されていないので、`a` が導出させられることはありません。
```lisp
(rule c)
```

次に `a` が導出できるケースです。


### 引数との関係
関係は引数を取ることができます。グラフ内のエッジとパスを使用する引数を持つ関係を示してみましょう：
```lisp
(set-option :fixedpoint.engine datalog)
(define-sort s () (_ BitVec 3))
(declare-rel edge (s s))
(declare-rel path (s s))
(declare-var a s)
(declare-var b s)
(declare-var c s)

(rule (=> (edge a b) (path a b)))
(rule (=> (and (path a b) (path b c)) (path a c)))

(rule (edge #b001 #b010))
(rule (edge #b001 #b011))
(rule (edge #b010 #b100))

(declare-rel q1 ())
(declare-rel q2 ())
(declare-rel q3 (s))
(rule (=> (path #b001 #b100) q1))
(rule (=> (path #b011 #b100) q2))
(rule (=> (path #b001 b) (q3 b)))

(query q1)
(query q2)
(query q3 :print-answer true)

; Result ---
; sat
; unsat
; sat
; (or (= (:var 0) #b011) (= (:var 0) #b010) (= (:var 0) #b100))
```

例では、以下の宣言：
```lisp
(declare-var a s)
```
を `a` がルールに現れる変数として扱われる定点エンジンに命令するために使用しています。



## <a name="engine_for_property_directed_reachability"> Engine for Property Directed Reachability
定点のための異なる基礎となるエンジンは、Property Directed Reachability（PDR）のアルゴリズムに基づいています。PDR エンジンは、整数、実数と代数データ型上の関係に対し、デフォルトで使用されます。Z3 におけるバージョンは、算術演算的な Horn 句と、ブール定義域に適用されます。現在、エンジンはそこまでチューニングされていませんが、代数データ型とビットベクトルを使用する定義域で動作もします。PDR エンジンは、ソフトウェアのシンボリック モデル検査からの適用を対象としています。システムは、無限の状態であっても構いません。次の例は、どのようにソフトウェア モデル検査問題（安全特性の）が、Horn 句に埋め込まれ、PDR を使用して解決するのかを示しています：


### プロシージャ呼び出し
マッカーシーの 91 の関数が、再帰的に、自分自身を二回呼び出すプロシージャを示します。以下の Horn 句は、再帰関数をエンコードします：
```lisp
mc(x) = if x > 100 then x - 10 else mc(mc(x+11))
```

再帰的な処理をエンコードするための一般的なスキームは、各プロシージャの述語を作成し、述語に追加の出力変数を追加することです。本体内のプロシージャへのネストされた呼び出しは、関係の合接としてエンコードできます：
```lisp
(declare-rel mc (Int Int))
(declare-var n Int)
(declare-var m Int)
(declare-var p Int)

(rule (=> (> m 100) (mc m (- m 10))))
(rule (=> (and (<= m 100) (mc (+ m 11) p) (mc p n)) (mc m n)))

(declare-rel q1 (Int Int))
(rule (=> (and (mc m n) (< n 91)) (q1 m n))) 
(query q1 :print-certificate true)

(declare-rel q2 (Int Int))
(rule (=> (and (mc m n) (not (= n 91)) (<= m 101)) (q2 m n)))
(query q2 :print-certificate true)

(declare-rel q3 (Int Int))
(rule (=> (and (mc m n) (< n 92)) (q3 m n)))
(query q3 :print-certificate true)

; Result ---
; unsat
; (define-fun mc ((x!1 Int) (x!2 Int)) Bool
;   (>= x!2 91))
; 
; unsat
; (define-fun mc ((x!1 Int) (x!2 Int)) Bool
;   (let ((a!1 (or (<= x!2 91) (<= (+ x!2 (* (- 1) x!1)) (- 10)))))
;     (and (>= x!2 91) a!1)))
; 
; sat
; (and (not (<= 92 (:var 5)))
;      (mc (:var 4) (:var 5))
;      (= (:var 5) (+ (- 10) (:var 4)))
;      (not (<= (:var 4) 100)))
```

最初の 2 つのクエリは、充足不能です。PDR エンジンは充足不能の同じ証明を生成します。証明は、各再帰述語に対し帰納的に不変です。



## <a name="traffic_jam"> Traffic Jam
C# 上に .NET API を行使する自己完結型の例は、個別の[ダウンロード](http://research.microsoft.com/projects/z3/MuZTraffic.zip)として提供されています。



## <a name="syntax"> Syntax
三つの異なるテキスト ベースの入力形式が受け入れられます。


### 基本的な Datalog
サフィックスに `.datalog` を持つファイルは、BDDBDDB 形式を使用して解析されます。フォーマットは、BDDBDDB ツールでベンチマークを比較するために使用することができます。

BDDBDDB で使用される形式に準拠する基本的な Datalog フォーマットを説明するために、人為的なプログラムを使用してみます：
```lisp
Z 64

P0(x: Z) input
Gt0(x : Z, y : Z) input
R(x : Z) printtuples
S(x : Z) printtuples
Gt(x : Z, y : Z) printtuples
Gt(x,y) :- Gt0(x,y).
Gt(x,y) :- Gt(x,z), Gt(z,y).
R(x) :- Gt(x,_).
S(x) :- Gt(x,x0), Gt0(x,y), Gt0(y,z), P0(z).
Gt0("a","b").
Gt0("b","c").
Gt0("c","d").
Gt0("a1","b").
Gt0("b","a1").
Gt0("d","d1").
Gt0("d1","d").
P0("a1").
```


### SMT-LIB2 拡張
次のコマンドが、SMT-LIB2 の構文に追加されています：
* `(declare-var [var] [sort]) ` Horn 句で、普遍量化子を指定された変数を宣言します。
* `(declare-rel [relation-name] ([sorts])) ` 関係のシグネチャを宣言します。関係は未解釈です。
* `(rule [universal-horn-formula]) ` 普遍量化子を指定された Horn 句として、 ルールや因子をアサートします。
* `(query [relation-name]) ` クエリを問い合わせます。関係は、空にならないようにしてください。
* `(set-predicate-representation [function-name] [symbol]+) ` 述語の表現を指定します。


### SMT-LIB2 純正
プログラムの安全性に関する問題の多くは、（典型的には、算術の）純粋な Horn 句の充足可能性モジュロ定理に約すことができます。これらの問題は、SMT-LIB2 で直接表現可能です。SMT-LIB2 におけるホーン句リポジトリ<sup>[1](#footnote1)</sup>のベンチマークは、異なるベンチマークと同じベンチマークの異なるエンコーディングから採取された、10,000 以上のサンプルを含んでいます。内含である場合、アサーションは Horn です。言い換えれば、内含の先頭は解釈済みの関数だけを用いた式か、未解釈の述語ということになります。内含の本体は、未解釈の述語を積極的に発生させる否定標準形の式でもあります：
```lisp
(set-logic HORN)
(declare-fun mc (Int Int) Bool)

(assert (forall ((m Int)) (=> (> m 100) (mc m (- m 10)))))
(assert (forall ((m Int) (n Int) (p Int)) 
           (=> (and (<= m 100) (mc (+ m 11) p) (mc p n)) (mc m n))))

(assert (forall ((m Int) (n Int))
       (=> (and (mc m n) (<= m 101)) (= n 91))))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun mc ((x!1 Int) (x!2 Int)) Bool
;     (let ((a!1 (or (<= x!2 91) (<= (+ x!2 (* (- 1) x!1)) (- 10)))))
;       (and (>= x!2 91) a!1)))
; )
```

次の点に注意してください：
* 定点エンジンの使用を確定するために、`(set-logic HORN)` を指定します。
* 別々のクエリはありません。その代わり、クエリは未解釈の関係の正のオカレンスを持たない Horn 句に対応します。


### プログラム API
muZ とは、Python、C、OCaml、Java、および .NET から、プログラム API 経由で対話することができます。API は、ルールの追加やクエリの呼び出しをサポートしています：
* ルールを追加するには、`Z3_fixedpoint_add_rule` を呼び出してください。
* クエリを呼び出すには、`Z3_fixedpoint_query` を使用します。



## <a name="tutorials"> tutorials
* [strategies](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$strategies)
* [fixedpoints](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$fixedpoints)
* [sequences](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$sequences)
* [guide](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$guide)





---
1. <a name="footnote1" />リンク切れてる・・・orz 似た感じのに https://github.com/uuverifiers/eldarica がある。
