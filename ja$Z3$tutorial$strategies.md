# Strategies
[RiSE4fun にある Z3 のガイド](http://rise4fun.com/Z3/tutorial/strategies)の適当日本語訳。

1. [Introduction](#introduction)
2. [Tactics](#tactics)
3. [Probes](#probes)
4. [tutorials](#tutorials)

Z3 のような高性能ソルバーは、多くの密に統合された、アルゴリズム的な証明方法の手作りヒューリスティックの組み合わせを含んでいます。これらのヒューリスティックの組み合わせは、問題の既知のクラスのために高いレベルでチューンアップされる傾向にありますが、問題の新しいクラスに対しては、とても悪い結果を簡単にもたらすものでもあります。ソルバーが、科学や工学のさまざまな分野で実務の注目を得始めると、この問題はますます逼迫するものになります。多くの場合、ソルバーのヒューリスティック変更は、驚くべき違いをもたらします。

このチュートリアルでは、Z3 で利用可能な基本的なビルディング ブロックを使用して、カスタム戦略を作成する方法を示します。Z3 は、この[論文](http://research.microsoft.com/en-us/um/people/leonardo/strategy.pdf)で提案されたアイデアを実装しています。

フィードバック、コメントや訂正などは、leonardo@microsoft.com までお送りください。あなたの意見は非常に貴重です。



## <a name="introduction"> Introduction
Z3 は、"大きな"シンボリック推論ステップが**タクティク**として知られる関数として表され、タクティクが**タクティカル**コンビネータを使用して構成されているような推論エンジンを、編成するための方法論を実装しています。タクティクは、**ゴール**と呼ばれる式の集合を処理します。

タクティクがいくつかのゴール g に適用されたときは、4 つの異なる結果が有効になります。SMT 2.0 においては、ゴールはすべてのアサーションの合接です。タクティクは、G が充足可能（すなわち、実行可能）であることを示すことに成功、もしくは G が充足不能（すなわち、実行不可能）であることを示すことに成功、もしくはサブゴールの並びを生成、もしくは失敗です。サブゴール G1, ..., Gn の並びにゴール G を約すると、モデル変換の問題に直面します。**モデル コンバータ**は、いくつかのサブゴール Gi のためのモデルを使用して、G のためのモデルを構築します。次の例では、2 つの組み込みタクティク：`simplify` と `solve-eqs` で構成されるタクティクを実行するため、コマンド `apply` を使用します。タクティク `simplify` は、コマンド `simplify` で見つかったものと同等の変換を適用します。タクティク `solver-eqs` は、ガウスの消去法を使用して変数を除去します。実際には、`solve-eqs` は線形演算だけに限定されるものではありません。任意の変数を除去することもできます。そして、コンビネータ `then` は、`simplify` によって生成された各サブゴールへの `solve-eqs` と、入力ゴールへの `simplify` を適用します。この例では、サブゴールが 1 つだけ生成されます：
```lisp
(declare-const x Real)
(declare-const y Real)

(assert (> x 0.0))
(assert (> y 0.0))
(assert (= x (+ y 2.0)))

(apply (then simplify solve-eqs))

; Result ---
; (goals
; (goal
;   (not (<= y (- 2.0)))
;   (not (<= y 0.0))
;   :precision precise :depth 2)
; )
```

上記の例では、変数 x が除去され、得られたゴールには現れません。

Z3 では、**句**は、式 `(or f_1 ... f_n)` のいずれかの制約であると言います。タクティク `split-clause` は、入力ゴールで句 `(or f_1 ... f_n)` を選択し、それと n 個のサブゴールに分割します。1 つは各サブ式の f_i です：
```lisp
(declare-const x Real)
(declare-const y Real)

(assert (or (< x 0.0) (> x 0.0)))
(assert (= x (+ y 1.0)))
(assert (< y 0.0))

(apply split-clause)

; Result ---
; (goals
; (goal
;   (< x 0.0)
;   (= x (+ y 1.0))
;   (< y 0.0)
;   :precision precise :depth 1)
; (goal
;   (> x 0.0)
;   (= x (+ y 1.0))
;   (< y 0.0)
;   :precision precise :depth 1)
; )
```



## <a name="tactics"> Tactics
Z3 は、多くのビルトイン タクティクを装備しています。コマンド `(help-tactic)` は、すべてのビルトイン タクティクの短い説明を提供します：
```lisp
(help-tactic)

; Result ---
; 4000 行ぐらい出てくるので省略
```

Z3 は、以下のタクティク コンビネータ（別名：タクティカル）を装備しています：
* `(then t s)` は、`t` に入力ゴールと、`t` によって生成される全てのサブゴールに `s` を適用します。
* `(par-then t s)` は、`t` に入力ゴールと、`t` によって生成される全てのサブゴールに `s` を並列に適用します。
* `(or-else t s)` は、最初に与えられたゴールに `t` を適用し、それが失敗するのであれば、与えられたゴールに `s` が適用された結果を返します。
* `(par-or t s)` は、`t` と `s` を並列に、いずれかが成功するまで適用します。`t` と `s` が失敗した場合、タクティクは失敗します。
* `(repeat t) `。サブゴールが変更されなくなるまで、与えられたタクティクを適用し続けます。
* `(repeat t n) `。サブゴールが変更されなくなるもしくは反復回数が `n` より大きくなるまで、与えられたタクティクを適用し続けます。
* `(try-for t ms) `。入力ゴールにタクティク `t` を適用します。ただし、`ms` ミリ秒以内に処理が戻らなければ、それは失敗になります。
* `(using-params t params) `。与えられたパラメータを使い、与えられたタクティクを適用します。`(! t params)` は、`(using-params t params)` の省略形です。

コンビネータ `then`、`par-then`、`or-else` と `par-or` は、任意の数の引数を受け入れます。次の例では、これらのコンビネータを使用する方法を示します：
```lisp
(declare-const x Real)
(declare-const y Real)
(declare-const z Real)

(assert (or (= x 0.0) (= x 1.0)))
(assert (or (= y 0.0) (= y 1.0)))
(assert (or (= z 0.0) (= z 1.0)))
(assert (> (+ x y z) 2.0))

(echo "split all...")
(apply (repeat (or-else split-clause skip)))

(echo "split at most 2...")
(apply (repeat (or-else split-clause skip) 1))

(echo "split and solve-eqs...")
(apply (then (repeat (or-else split-clause skip)) solve-eqs))

; Result ---
; split all...
; (goals
; (goal
;   (= x 0.0)
;   (= y 0.0)
;   (= z 0.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; (goal
;   (= x 0.0)
;   (= y 0.0)
;   (= z 1.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; (goal
;   (= x 0.0)
;   (= y 1.0)
;   (= z 0.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; (goal
;   (= x 0.0)
;   (= y 1.0)
;   (= z 1.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; (goal
;   (= x 1.0)
;   (= y 0.0)
;   (= z 0.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; (goal
;   (= x 1.0)
;   (= y 0.0)
;   (= z 1.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; (goal
;   (= x 1.0)
;   (= y 1.0)
;   (= z 0.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; (goal
;   (= x 1.0)
;   (= y 1.0)
;   (= z 1.0)
;   (> (+ x y z) 2.0)
;   :precision precise :depth 3)
; )
; split at most 2...
; (goals
; (goal
;   (= x 0.0)
;   (= y 0.0)
;   (or (= z 0.0) (= z 1.0))
;   (> (+ x y z) 2.0)
;   :precision precise :depth 2)
; (goal
;   (= x 0.0)
;   (= y 1.0)
;   (or (= z 0.0) (= z 1.0))
;   (> (+ x y z) 2.0)
;   :precision precise :depth 2)
; (goal
;   (= x 1.0)
;   (= y 0.0)
;   (or (= z 0.0) (= z 1.0))
;   (> (+ x y z) 2.0)
;   :precision precise :depth 2)
; (goal
;   (= x 1.0)
;   (= y 1.0)
;   (or (= z 0.0) (= z 1.0))
;   (> (+ x y z) 2.0)
;   :precision precise :depth 2)
; )
; split and solve-eqs...
; (goals
; (goal
;   :precision precise :depth 4)
; )
```

最後の `apply` コマンドで、タクティク `solve-eqs` は、1 つのゴール以外を全て排出します。なお、このタクティクは、1 つのゴール：自明に充足可能な（すなわち、実現可能な）空のゴールを生成することに注意してください。

タクティクは、アサーションの集合が解を持つかどうか（すなわち、充足可能かどうか）を決定するために使用することができます。`check-sat-using` コマンドは、`check-sat` に似ていますが、現在のアサーションの集合を解決するための Z3 標準ソルバーの代わりに、与えられたタクティクを使用します。タクティクが空のゴールを生成する場合、`check-sat-using` は `sat` を返します。タクティクが、`False` を含む単一のゴールを生成する場合、`check-sat-using` は `unsat` を返します。それ以外の場合は、`unknown` を返します：
```lisp
(declare-const x (_ BitVec 16))
(declare-const y (_ BitVec 16))

(assert (= (bvor x y) (_ bv13 16)))
(assert (bvslt x y))

(check-sat-using (then simplify solve-eqs bit-blast sat))
(get-model)

; Result ---
; sat
; (model 
;   (define-fun y () (_ BitVec 16)
;     #x000d)
;   (define-fun x () (_ BitVec 16)
;     #x0000)
; )
```

上記の例で使用されたタクティクは、方程式の解法、ビットブラスト、および命題 SAT ソルバーを使用する基本的なビット ベクトル ソルバーを実装しています。

次の例では、小さなソルバーを設定するために、コンビネータ `using-params` を使用します。And-Inverted Graphs を用いたブール式圧縮タクティク `aig` を含みます：
```lisp
(declare-const x (_ BitVec 16))
(declare-const y (_ BitVec 16))

(assert (= (bvadd (bvmul (_ bv32 16) x) y) (_ bv13 16)))
(assert (bvslt (bvand x y) (_ bv10 16)))
(assert (bvsgt y (bvneg (_ bv100 16))))

(check-sat-using (then (using-params simplify :mul2concat true)
                       solve-eqs 
                       bit-blast 
                       aig
                       sat))
(get-model)
(get-value ((bvand x y)))

; Result ---
; sat
; (model 
;   (define-fun y () (_ BitVec 16)
;     #x200d)
;   (define-fun x () (_ BitVec 16)
;     #x0700)
; )
; (((bvand x y) #x0000))
```

タクティク `smt` は、タクティクとして Z3 の主ソルバーをラップします：
```lisp
(declare-const x Int)
(declare-const y Int)

(assert (> x (+ y 1)))

(check-sat-using smt)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun y () Int
;     (- 2))
;   (define-fun x () Int
;     0)
; )
```

さて、SAT を使用して整数演算のためのソルバーを実装する方法を見てみましょう。このソルバーは、すべての変数が下限と上限を持っている問題に対し完全です：
```lisp
(declare-const x Int)
(declare-const y Int)
(declare-const z Int)

(assert (and (> x 0) (< x 10)))
(assert (and (> y 0) (< y 10)))
(assert (and (> z 0) (< z 10)))
(assert (= (+ (* 3 y) (* 2 x)) z))

(check-sat-using (then (using-params simplify :arith-lhs true :som true)
                       normalize-bounds
                       lia2pb
                       pb2bv
                       bit-blast
                       sat))
(get-model)

(reset)

(declare-const x Int)
(declare-const y Int)
(declare-const z Int)

(assert (= (+ (* 3 y) (* 2 x)) z))

;; The next command will fail since x, y and z are not bounded.
(check-sat-using (then (using-params simplify :arith-lhs true :som true)
                       normalize-bounds
                       lia2pb
                       pb2bv
                       bit-blast
                       sat))
(get-info :reason-unknown)

; Result ---
; sat
; (model 
;   (define-fun z () Int
;     5)
;   (define-fun y () Int
;     1)
;   (define-fun x () Int
;     1)
; )
; unknown
; (:reason-unknown goal is in a fragment unsupported by pb2bv)
```

次の例では、並列にコンビネータ `par-or` を使用して異なるタクティクを実行する方法を示しています。また、異なるランダム シードを使用して、`smt` タクティクの異なるインスタンスを実行する方法を示しています：
```lisp
(declare-const x (_ BitVec 64))
(declare-const y (_ BitVec 64))
(declare-const z (_ BitVec 64))

(assert (bvsgt x (_ bv10 64)))
(assert (= x y))
(assert (= y (bvadd z z)))

(check-sat-using 
 (par-or
  ;; Strategy 1: use bit-blasting
  (then simplify bit-blast sat)
  ;; Strategy 2: use default solver
  smt))

(get-model)

(echo "using different random seeds...")

(check-sat-using
 (par-or
  ;; Strategy 1: using seed 1
  (using-params smt :random-seed 1)
  ;; Strategy 1: using seed 2
  (using-params smt :random-seed 2)
  ;; Strategy 1: using seed 3
  (using-params smt :random-seed 3)))

(get-model)

; Result ---
; sat
; (model 
;   (define-fun z () (_ BitVec 64)
;     #x0000000000000006)
;   (define-fun y () (_ BitVec 64)
;     #x000000000000000c)
;   (define-fun x () (_ BitVec 64)
;     #x000000000000000c)
; )
; using different random seeds...
; sat
; (model 
;   (define-fun z () (_ BitVec 64)
;     #x0000000000000006)
;   (define-fun y () (_ BitVec 64)
;     #x000000000000000c)
;   (define-fun x () (_ BitVec 64)
;     #x000000000000000c)
; )
```



## <a name="probes"> Probes
プローブ（別名：式計測）は、ゴールの上で評価されます。ブール式は関係演算子とブール結合子を使用して構築することができます。与えられたゴールは、条件 cond を満たしていない場合、タクティク `(fail-if cond)` は失敗します。多くの数値およびブール計測が、Z3 で利用可能です。`(help-tactic)` コマンドは、すべてのビルトイン プローブのリストを表示します：
```lisp
(help-tactic)

; Result ---
; 4000 行ぐらい出てくるので省略
```

次の例では、`fail-if` を使用して簡単なタクティクを構築します。また、`echo` は、プローブによって返された値を表示するために使用できることを示しています。`echo` タクティクは、主にデバッグ目的で使用されます：
```lisp
(declare-const x Real)
(declare-const y Real)
(declare-const z Real)

(push)
(assert (> (+ x y z) 0.0))

(apply (echo "num consts: " num-consts))

(apply (fail-if (> num-consts 2)))
(pop)

(echo "trying again...")
(assert (> (+ x y) 0.0))
(apply (fail-if (> num-consts 2)))

; Result ---
; 3
; num consts: (goals
; (goal
;   (> (+ x y z) 0.0)
;   :precision precise :depth 0)
; )
; (error "tactic failed: fail-if tactic")
; trying again...
; (goals
; (goal
;   (> (+ x y) 0.0)
;   :precision precise :depth 0)
; )
```

Z3 は、以下のようなショートカットがあるコンビネータ（タクティカル）`(if p t1 t2)` も提供しています：
```lisp
(or-else (then (fail-if (not p)) t1) t2)
```

コンビネータ `(when p t)` のショートカットは、次のとおりです：
```lisp
(if p t skip)
```

タクティク `skip` は、入力ゴールだけを返します。次の例では、`if` コンビネータを使用する方法を示します：
```lisp
(declare-const x Real)
(declare-const y Real)
(declare-const z Real)

(assert (>= (- (^ x 2.0) (^ y 2.0)) 0.0))

(apply (if (> num-consts 2) simplify factor))

(assert (>= (+ x x y z) 0.0))

(apply (if (> num-consts 2) simplify factor))

; Result ---
; (goals
; (goal
;   (<= (* (+ y (* (- 1.0) x)) (+ y x)) 0.0)
;   :precision precise :depth 1)
; )
; (goals
; (goal
;   (>= (+ (^ x 2.0) (* (- 1.0) (^ y 2.0))) 0.0)
;   (>= (+ (* 2.0 x) y z) 0.0)
;   :precision precise :depth 1)
; )
```



## <a name="tutorials"> tutorials
* [strategies](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$strategies)
* [fixedpoints](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$fixedpoints)
* [sequences](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$sequences)
* [guide](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$guide)





---
