# Getting Started with Z3: A Guide
[RiSE4fun にある Z3 のガイド](http://rise4fun.com/Z3/tutorial/guide)の適当日本語訳。

1. [Introduction](#introduction)
2. [Basic Commands](#basic_commands)
3. [Propositional Logic](#propositional_logic)
3. [Uninterpreted functions and constants](#uninterpreted_functions_and_constants)
5. [Arithmetic](#arithmetic)
6. [Bitvectors](#bitvectors)
7. [Arrays](#arrays)
8. [Datatypes](#datatypes)
9. [Quantifiers](#quantifiers)
10. [Conclusion](#conclusion)
11. [tutorials](#tutorials)

コーナーにある `edit` リンクをクリックすることで、 例の理解度を確認します。ツールがなんと返すのか、あなた自身で試してみてください！



## <a name="introduction"> Introduction
Z3 は、Microsoft Research が送る最新の定理証明システムです。1 つ以上の定理について、論理式の充足可能性のチェックに使用することができます。いくつかの一般的なソフトウェア構成がサポートする理論に直接マッピングするため、Z3 は、ソフトウェア分析と検証ツールのための魅力的な適合を提供します。

チュートリアルの主な目的は、論理的なモデリングと解決のために、効果的に Z3 を使用する方法の読み方を紹介することです。チュートリアルでは、論理的なモデリングに関するいくつかの一般的な背景を提供していますが、一階論理と決定手続きへの完全な紹介は教科書に持ち越さなければなりません。

Z3 は、低レベルのツールです。論理式を解くことを必要とする他のツールの関連コンポーネントとして使用されるのがベストです。その結果、Z3 には、ツールにとって Z3 へのマッピングを便利にする数々の API の仕組みを公開しますが、Z3 と対話するためのスタンドアロン エディタやユーザー指向の仕組みはありません。フロント エンドで使用される言語構文は、言語の利便性とは対照的に、シンプルにするのが好ましいです。



## <a name="basic_commands"> Basic Commands
Z3 の入力フォーマットは、SMT-LIB 2.0 規格で定義された一つの拡張です。Z3 スクリプトは、一連のコマンドです。`help` コマンドは、すべての利用可能なコマンドの一覧を表示します。`echo` コマンドは、メッセージを表示します。内部的には、Z3 は、ユーザーが提供した式と宣言の**スタック**を管理します。我々は、これらは、ユーザが提供する**アサーション**であると言います。`declare-const` コマンドは、与えられた型（別名：**ソート**<sup>[1](#footnote1)</sup>）の定数を宣言します。`declare-fun` コマンドは、関数を宣言します。次の例では、整数とブール値を受け取り、整数を返す関数を宣言しました：
```lisp
(echo "starting Z3...")
(declare-const a Int)
(declare-fun f (Int Bool) Int)

; Result ---
; starting Z3...
```

`assert` コマンドは、Z3 内部スタックに数式を追加します。アサートされたすべての式が真となる（ユーザが宣言した定数や関数のための）解釈がある場合、Z3 スタック内の式の集合が**充足可能**であると言います：
```lisp
(declare-const a Int)
(declare-fun f (Int Bool) Int)
(assert (> a 10))
(assert (< (f a true) 100))
(check-sat)

; Result ---
; sat
```

最初のアサート式は、定数が 10 より大きくなければならないと述べています。次の式は、a と true が適用された関数 f が 100 未満の値を返す必要があると述べています。`check-sat` コマンドは、Z3 スタック上の現在の式が充足可能であるかどうかを判断します。式が充足している場合は、Z3 は sat を返します。充足可能でない場合（すなわち、充足不能）、Z3 は unsat を返します。式が充足可能かどうか判断できないとき、Z3 は、unknown を返すこともあります。

`check-sat` コマンドが sat を返す場合、`get-model` コマンドは、Z3 内部スタック上の全ての数式を true にする解釈を取得することに使用できます：
```lisp
(declare-const a Int)
(declare-fun f (Int Bool) Int)
(assert (> a 10))
(assert (< (f a true) 100))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun a () Int
;     11)
;   (define-fun f ((x!1 Int) (x!2 Bool)) Int
;     (ite (and (= x!1 11) (= x!2 true)) 0
;       0))
; )
```

解釈は、**定義**を使用して提供されます。例えば、定義、：
```lisp
(define-fun a () Int [val])
```


は、モデル内の a の値は [val] であると述べています。定義、：
```lisp
(define-fun f ((x!1 Int) (x!2 Bool)) Int
   ...
)
```

は、プログラミング言語で使用される関数定義に酷似しています。この例では、x!1 および x!2 は、Z3 で作成された関数解釈の引数です。この単純な例では、f の定義は ite（別名：if-then-elses もしくは条件式）のものに基づいています。たとえば、以下の式、：
```lisp
(ite (and (= x!1 11) (= x!2 false)) 21 0)
```

は、x!1 が 11 に等しく、x!2 が false に等しい時、21（を返す）ように評価します。


### スコープの利用
一部のアプリケーションでは、いくつかの定義とアサーションを共有するいくつかの似たような問題を探求したくなります。そのために、`push` と `pop` コマンドを利用することが可能です。Z3 は、宣言とアサーションのグローバルスタックを管理します。`push` コマンドは、現在のスタック・サイズを保存することにより、新しいスコープを作成します。`pop` コマンドは、それと一致する `push` との間で行われた宣言もしくはアサーションを削除します。`check-sat` と `get-assertions` は、常にグローバルスタックの内容を操作します。

次の例では、`pop` コマンドは、p の宣言を削除しますので、`(assert p)` コマンドは、エラーを示します。最後の `pop` コマンドが削除されれば、エラーが直ります：
```lisp
(declare-const x Int)
(declare-const y Int)
(declare-const z Int)
(push)
(assert (= (+ x y) 10))
(assert (= (+ x (* 2 y)) 20))
(check-sat)
(pop) ; remove the two assertions
(push) 
(assert (= (+ (* 3 x) y) 10))
(assert (= (+ (* 2 x) (* 2 y)) 21))
(check-sat)
(declare-const p Bool)
(pop)
(assert p) ; error, since declaration of p was removed from the stack

; Result ---
; sat
; unsat
; Z3(15, 8): ERROR: unknown constant p
```

SMT 2 言語によって指定される通り、`push` と `pop` のコマンドは、必要に応じて数値型の引数を受け取ることができます。


### 構成
`set-option` コマンドは、Z3 を設定するために使用されます。Z3 は、その動作を制御するためのいくつかのオプションを持っています。これらのオプションのいくつか（例えば、`:produce-proofs`）は、任意の宣言またはアサーションの前だけに設定することができます。すべてのアサーションと宣言を消去するには、`reset` コマンドを使用します。`reset` コマンドの後であれば、すべての設定オプションを設定することができます：
```lisp
(set-option :print-success true) 
(set-option :produce-unsat-cores true) ; enable generation of unsat cores
(set-option :produce-models true) ; enable model generation
(set-option :produce-proofs true) ; enable proof generation
(declare-const x Int)
(set-option :produce-proofs false) ; error, cannot change this option after a declaration or assertion
(echo "before reset")
(reset)
(set-option :produce-proofs false) ; ok

; Result ---
; success
; success
; success
; success
; success
; success
; Z3(7, 28): ERROR: error setting ':produce-proofs', option value cannot be modified after initialization
; before reset
; success
; success
```

Z3 がパイプを使用して別のアプリケーションから制御されているとき、`:print-success` オプション true は特に便利です。このモードでは、コマンドは成功は出力しますが、それ以外の任意の結果は出力しません。


### その他のコマンド
`(display t)` コマンドは、単に与えられた式に Z3 簡易出力機を適用します。`(simplify t)` コマンドは、可能な限り単純にした t 相当の式を表示します。このコマンドは、多くの異なるオプションを受け入れ、`(help simplify)` で使用可能なすべてのオプションを表示します：
```lisp
(declare-const a (Array Int Int))
(declare-const x Int)
(declare-const y Int)
(display (+ x 2 x 1))
(simplify (+ x 2 x 1))
(simplify (* (+ x y) (+ x y)))
(simplify (* (+ x y) (+ x y)) :som true) ; put all expressions in sum-of-monomials form.
(simplify (= x (+ y 2)) :arith-lhs true)
(simplify (= (store (store a 1 2) 4 3)
             (store (store a 4 3) 1 2)))
(simplify (= (store (store a 1 2) 4 3)
             (store (store a 4 3) 1 2))
          :sort-store true)
(help simplify)

; Result ---
; (+ x 2 x 1)
; (+ 3 (* 2 x))
; (* (+ x y) (+ x y))
; (+ (* x x) (* 2 x y) (* y y))
; (= (+ x (* (- 1) y)) 2)
; (= (store (store a 1 2) 4 3) (store (store a 4 3) 1 2))
; true
; " (simplify <term> (<keyword> <value>)*)
;     simplify the given term using builtin theory simplification rules.
;     The following options are available:
;       algebraic_number_evaluator (bool) simplify/evaluate expressions containing (algebraic) irrational numbers. (default: true)
;       arith_lhs (bool) all monomials are moved to the left-hand-side, and the right-hand-side is just a constant. (default: false)
;       bit2bool (bool) try to convert bit-vector terms of size 1 into Boolean terms (default: true)
;       blast_distinct (bool) expand a distinct predicate into a quadratic number of disequalities (default: false)
;       blast_distinct_threshold (unsigned int) when blast_distinct is true, only distinct expressions with less than this number of arguments are blasted (default: 4294967295)
;       blast_eq_value (bool) blast (some) Bit-vector equalities into bits (default: false)
;       bv_sort_ac (bool) sort the arguments of all AC operators (default: false)
;       bvnot2arith (bool) replace (bvnot x) with (bvsub -1 x) (default: false)
;       cache_all (bool) cache all intermediate results. (default: false)
;       elim_and (bool) conjunctions are rewritten using negation and disjunctions (default: false)
;       elim_rem (bool) replace (rem x y) with (ite (>= y 0) (mod x y) (- (mod x y))). (default: false)
;       elim_sign_ext (bool) expand sign-ext operator using concat and extract (default: true)
;       elim_to_real (bool) eliminate to_real from arithmetic predicates that contain only integers. (default: false)
;       eq2ineq (bool) split arithmetic equalities into two inequalities. (default: false)
;       expand_power (bool) expand (^ t k) into (* t ... t) if  1 < k <= max_degree. (default: false)
;       expand_select_store (bool) replace a (select (store ...) ...) term by an if-then-else term (default: false)
;       expand_store_eq (bool) reduce (store ...) = (store ...) with a common base into selects (default: false)
;       expand_tan (bool) replace (tan x) with (/ (sin x) (cos x)). (default: false)
;       flat (bool) create nary applications for and,or,+,*,bvadd,bvmul,bvand,bvor,bvxor (default: true)
;       gcd_rounding (bool) use gcd rounding on integer arithmetic atoms. (default: false)
;       hi_div0 (bool) use the 'hardware interpretation' for division by zero (for bit-vector terms) (default: true)
;       hoist_cmul (bool) hoist constant multiplication over summation to minimize number of multiplications (default: false)
;       hoist_mul (bool) hoist multiplication over summation to minimize number of multiplications (default: false)
;       ite_extra_rules (bool) extra ite simplifications, these additional simplifications may reduce size locally but increase globally (default: false)
;       local_ctx (bool) perform local (i.e., cheap) context simplifications (default: false)
;       local_ctx_limit (unsigned int) limit for applying local context simplifier (default: 4294967295)
;       max_degree (unsigned int) max degree of algebraic numbers (and power operators) processed by simplifier. (default: 64)
;       max_memory (unsigned int) maximum amount of memory in megabytes (default: 4294967295)
;       max_steps (unsigned int) maximum number of steps (default: 4294967295)
;       mul2concat (bool) replace multiplication by a power of two into a concatenation (default: false)
;       mul_to_power (bool) collpase (* t ... t) into (^ t k), it is ignored if expand_power is true. (default: false)
;       print (bool) (default: true)  print the simplified term.
;       print_proofs (bool) (default: false) print a proof showing the original term is equal to the resultant one.
;       print_statistics (bool) (default: false) print statistics.
;       pull_cheap_ite (bool) pull if-then-else terms when cheap. (default: false)
;       push_ite_arith (bool) push if-then-else over arithmetic terms. (default: false)
;       push_ite_bv (bool) push if-then-else over bit-vector terms. (default: false)
;       push_to_real (bool) distribute to_real over * and +. (default: true)
;       som (bool) put polynomials in som-of-monomials form (default: false)
;       som_blowup (unsigned int) maximum number of monomials generated when putting a polynomial in sum-of-monomials normal form (default: 4294967295)
;       sort_store (bool) sort nested stores when the indices are known to be different (default: false)
;       sort_sums (bool) sort the arguments of + application. (default: false)
;       split_concat_eq (bool) split equalities of the form (= (concat t1 t2) t3) (default: false)
;       timeout (unsigned int) (default: infty) timeout in milliseconds.
;       udiv2mul (bool) convert constant udiv to mul (default: false)
; "
```

`define-sort` コマンドは、ソート式の略号で新しいソート シンボルを定義します。新しいソート シンボルはパラメータ化可能で、その場合、パラメータの名前はコマンドとソートパラメータを使用しているソート式で指定されたものになります。コマンドの形式はこうなります：
```lisp
(define-sort [symbol] ([symbol]+) [sort])
```

次の例では、ソート式のためにいくつかの略号を定義します：
```lisp
(define-sort Set (T) (Array T Bool))
(define-sort IList () (List Int))
(define-sort List-Set (T) (Array (List T) Bool))
(define-sort I () Int)

(declare-const s1 (Set I))
(declare-const s2 (List-Set Int))
(declare-const a I)
(declare-const l IList)

(assert (= (select s1 a) true))
(assert (= (select s2 l) false))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun s2 () (Array (List Int) Bool)
;     (_ as-array k!1))
;   (define-fun a () Int
;     0)
;   (define-fun l () (List Int)
;     nil)
;   (define-fun s1 () (Array Int Bool)
;     (_ as-array k!0))
;   (define-fun k!0 ((x!1 Int)) Bool
;     (ite (= x!1 0) true
;       true))
;   (define-fun k!1 ((x!1 (List Int))) Bool
;     (ite (= x!1 nil) false
;       false))
; )
```



## <a name="propositional_logic"> Propositional Logic
事前に定義されたソート `Bool` は、すべての Boolean 命題表現のソート（型）です。Z3 は、大抵の Boolean 演算子 `and`、`or`、`xor`、`not`、`=>`（内含<sup>[2](#footnote2)</sup>）、`ite`（if-then-else）をサポートします。二条件一致は、等式 `=` を使用して表します。次の例では、「p ならば q」かつ「q ならば r」ならば「p ならば r」<sup>[3](#footnote3)</sup>を証明する方法を示しています。否定が充足不能であることを示すことによってそれを達成します。`define-fun` コマンドは、マクロ（別名：エイリアス）を定義するために使用されます。この例では、conjecture は私たちが証明したい予想の別名です：
```lisp
(declare-const p Bool)
(declare-const q Bool)
(declare-const r Bool)
(define-fun conjecture () Bool
	(=> (and (=> p q) (=> q r))
		(=> p r)))
(assert (not conjecture))
(check-sat)

; Result ---
; unsat
```


### 充足可能性と有効性
F が、常にその未解釈関数や定数シンボルへの適切な値のいずれかの割り当てに対し true と評価される場合、式 F は**有効**と言います。F が true と評価される状況下での、その未解釈関数と定数シンボルに適切な値のいくつかの割り当てがある場合、式 F は**充足可能**と言います。有効性は、文の証明を見つけること、充足可能性は、一連の制約に対するある解決策を見つけることとも言えるでしょう。式 F とともにいくつかの未解釈の定数を考慮し、a と b を表してみます。F が有効であるかどうかは、常に a と b の値の任意の組み合わせに対して true であるかどうかで答えることができます。F が常に true である場合には、F の否定は常に false であり、従って、F の否定は任意の充足する割り当てを持ちません。つまり、F の否定は充足不能です。これは、F の否定が充足可能ではない（充足不能である）ときは、F が有効であるということになります。別の言い方をすると、F の否定が有効ではない（無効である）場合だけ、F は充足可能です。Z3 は、充足する割り当てを検索します（もしくは、そのようなものが何も存在しないことを報告します）。式 F が有効かどうかを判断するためには、Z3 に F の否定が充足可能かどうかを尋ねます。従って、ド・モルガンの法則が有効かをチェックするには（すなわち、それを証明するには）、その否定が充足不能であることを示せば良いのです：
```lisp
(declare-const a Bool)
(declare-const b Bool)
(define-fun demorgan () Bool
    (= (and a b) (not (or (not a) (not b)))))
(assert (not demorgan))
(check-sat)

; Result ---
; unsat
```



## <a name="uninterpreted_functions_and_constants"> Uninterpreted functions and constants
SMT 式の基本的なビルディング・ブロックは、定数と関数です。定数は、単に引数を取らない関数です。だから、すべてが本当にただの関数です：
```lisp
(declare-fun f (Int) Int)
(declare-fun a () Int) ; a is a constant
(declare-const b Int) ; syntax sugar for (declare-fun b () Int)
(assert (> a 20))
(assert (> b a))
(assert (= (f 10) 1))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun a () Int
;     21)
;   (define-fun b () Int
;     22)
;   (define-fun f ((x!1 Int)) Int
;     (ite (= x!1 10) 1
;       1))
; )
```

副作用を持っていたり、例外をスローできたり、戻り値を持たないようなプログラミング言語とは異なり、古典的な一階述語論理の関数は全く副作用を持たず、**完全**です。すなわち、それらは、すべて入力値で定義されています。これは、除算などの関数も含みます。

純粋な一階述語論理で、関数と定数記号が未解釈もしくはフリーである、というのは、演繹的な解釈が結びついてないことを意味します。これは、+ 関数が持つ固定的な標準解釈（2 つの数字を足し合わせる）のような、算術などの理論のシグネチャに属する関数とは対照的です。未解釈関数と定数は最大限に柔軟です。言い換えると、関数または定数に跨る制約と辻褄が合う任意の解釈が可能です。

未解釈関数と定数を説明するため、（未解釈の）ソート A、定数 x, y を A として導入してみましょう。そして、f はソート A の引数を一つと、ソート A の値の結果を取る未解釈の関数であるとします。例は、それが x に 2 回適用された f が再び x の結果になるとしていますが、x に一度適用した f は x とは異なっているという解釈を強制できる方法を示しています：
```lisp
(declare-sort A)
(declare-const x A)
(declare-const y A)
(declare-fun f (A) A)
(assert (= (f (f x)) x))
(assert (= (f x) y))
(assert (not (= x y)))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   ;; universe for A:
;   ;;   A!val!0 A!val!1 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun A!val!0 () A)
;   (declare-fun A!val!1 () A)
;   ;; cardinality constraint:
;   (forall ((x A)) (or (= x A!val!0) (= x A!val!1)))
;   ;; -----------
;   (define-fun y () A
;     A!val!1)
;   (define-fun x () A
;     A!val!0)
;   (define-fun f ((x!1 A)) A
;     (ite (= x!1 A!val!0) A!val!1
;     (ite (= x!1 A!val!1) A!val!0
;       A!val!1)))
; )
```

ソート A は解釈されないため、結果として得られるモデルは、A の要素の抽象値を導入します。モデルでの f に対する解釈が異なっており、x と y のための 2 つの値の間で切り替わります。



## <a name="arithmetic"> Arithmetic
Z3 は、整数や実数の定数のサポートが組み込まれています。この 2 つのタイプは、マシンの整数（32 ビットまたは 64 ビット）および浮動小数点数と混同しないでください。これらの 2 つの型（ソート）は、数学的整数と実数を表します。`declare-const` コマンドは、整数と実数の定数を宣言するために使用されます：
```lisp
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(declare-const d Real)
(declare-const e Real)

; Result ---
; 
```

定数の宣言後、ユーザーは、これらの定数を含む SMT 式をアサートすることができます。式は、+、- や < のような算術演算子を含みます。`check-sat` コマンドは、全ての式が true になる宣言定数の解釈を見つけるように Z3 に指示します。解釈は、基本的には各定数に番号を割り当てることになります。そのような解釈が存在する場合、それはアサートされた式の**モデル**であると言います。`get-model` コマンドは、Z3 によって構築されたモデルを表示します：
```lisp
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(declare-const d Real)
(declare-const e Real)
(assert (> a (+ b 2)))
(assert (= a (+ (* 2 c) 10)))
(assert (<= (+ c b) 1000))
(assert (>= d e))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun b () Int
;     0)
;   (define-fun c () Int
;     0)
;   (define-fun e () Real
;     0.0)
;   (define-fun d () Real
;     0.0)
;   (define-fun a () Int
;     10)
; )
```

Real 型定数は、小数点が含まれている必要があります。ほとんどのプログラミング言語とは異なり、Z3 は、整数⇔実数の変換を自動的に行いません。`to-real` 関数は、整数表現を実数に変換するために使用することができます：
```lisp
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(declare-const d Real)
(declare-const e Real)
(assert (> e (+ (to_real (+ a b)) 2.0)))
(assert (= d (+ (to_real c) 0.5)))
(assert (> a b))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun b () Int
;     0)
;   (define-fun a () Int
;     1)
;   (define-fun e () Real
;     4.0)
;   (define-fun c () Int
;     0)
;   (define-fun d () Real
;     (/ 1.0 2.0))
; )
```


### 非線形演算
t と s が具体的な数値ではない式 `(* t s)` の表現が含まれている場合、式は**非線形**であると言います。非線形な実数の演算は非常にコストが高いため、Z3 は、この種の式には完全ではありません。`check-sat` コマンドは、unknown または loop を返すことがあります。非線形な整数の演算は**決定不能**です：（すべての入力に対し）sat もしくは unsat で答える、正しくそして終了する処理はありません。はい、このような方法を構築することは**不可能**です。なお、多くの非線形問題のために答えを返すことから Z3 を防ぐことはできません。実際の制限は、常に答えを生成失敗する非線形な整数の演算式が存在することになります：
```lisp
(declare-const a Int)
(assert (> (* a a) 3))
(check-sat)
(get-model)

(echo "Z3 does not always find solutions to non-linear problems")
(declare-const b Real)
(declare-const c Real)
(assert (= (+ (* b b b) (* b c)) 3.0))
(check-sat)

(echo "yet it can show unsatisfiabiltiy for some nontrivial nonlinear problems...")
(declare-const x Real)
(declare-const y Real)
(declare-const z Real)
(assert (= (* x x) (+ x 2.0)))
(assert (= (* x y) x))
(assert (= (* (- y 1.0) z) 1.0))
(check-sat)

(reset)
(echo "When presented only non-linear constraints over reals, Z3 uses a specialized complete solver")
(declare-const b Real)
(declare-const c Real)
(assert (= (+ (* b b b) (* b c)) 3.0))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun a () Int
;     (- 8))
; )
; Z3 does not always find solutions to non-linear problems
; unknown
; yet it can show unsatisfiabiltiy for some nontrivial nonlinear problems...
; unsat
; When presented only non-linear constraints over reals, Z3 uses a specialized solver
; sat
; (model 
;   (define-fun b () Real
;     (/ 1.0 8.0))
;   (define-fun c () Real
;     (/ 1535.0 64.0))
; )
```


### 除算
Z3 は、除算、整数除算、モジュロおよび剰余演算子をサポートしています。内部的には、それらはすべての乗算にマッピングされます：
```lisp
(declare-const a Int)
(declare-const r1 Int)
(declare-const r2 Int)
(declare-const r3 Int)
(declare-const r4 Int)
(declare-const r5 Int)
(declare-const r6 Int)
(assert (= a 10))
(assert (= r1 (div a 4))) ; integer division
(assert (= r2 (mod a 4))) ; mod
(assert (= r3 (rem a 4))) ; remainder
(assert (= r4 (div a (- 4)))) ; integer division
(assert (= r5 (mod a (- 4)))) ; mod
(assert (= r6 (rem a (- 4)))) ; remainder
(declare-const b Real)
(declare-const c Real)
(assert (>= b (/ c 3.0)))
(assert (>= c 20.0))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun c () Real
;     20.0)
;   (define-fun b () Real
;     (/ 20.0 3.0))
;   (define-fun r6 () Int
;     (- 2))
;   (define-fun r5 () Int
;     2)
;   (define-fun r4 () Int
;     (- 2))
;   (define-fun r3 () Int
;     2)
;   (define-fun r2 () Int
;     2)
;   (define-fun r1 () Int
;     2)
;   (define-fun a () Int
;     10)
; )
```

Z3 では、ゼロ除算が許可されていますが、結果は指定されていません。除算は、部分的な関数ではありません。実際には、Z3 のすべての関数は完全ですが、ゼロ除算のようないくつかのケースで解が一意に決まらないことがあります：
```lisp
(declare-const a Real)
; The following formula is satisfiable since division by zero is not specified.
(assert (= (/ a 0.0) 10.0)) 
(check-sat)
(get-model)

; Although division by zero is not specified, division is still a function.
; So, (/ a 0.0) cannot evaluated to 10.0 and 2.0.
(assert (= (/ a 0.0) 2.0)) 
(check-sat)

; Result ---
; sat
; (model 
; )
; unsat
```

この動作で満足しない場合は、すべての除算をガードし、ゼロ除算に好きな解釈を割り当てるために `ite`（if-then-else）演算子を使用することができます。この例では、新しい演算子：mydiv を作成するために、`define-fun` コンストラクタを使っています。これは本質的にはマクロであり、Z3 は mydiv の定義をすべてのアプリケーションのために拡大します：
```lisp
; defining my own division operator where x/0.0 == 0.0 for every x.
(define-fun mydiv ((x Real) (y Real)) Real
  (if (not (= y 0.0))
      (/ x y)
      0.0))
(declare-const a Real)
(declare-const b Real)
(assert (>= (mydiv a b) 1.0))
(assert (= b 0.0))
(check-sat)

; Result ---
; unsat
```



## <a name="bitvectors"> Bitvectors
現代の CPU と主流のプログラミング言語は、固定サイズのビット ベクトル上の算術演算を使います。ビット ベクトルの定理は、符号なしの符号付き 2 補数演算の正確なセマンティクスをモデル化することができます。ビット ベクトル上の多数のサポート関数と関係があります。それらは、バイナリ API の Z3 [オンライン ドキュメント](https://github.com/Z3Prover/z3/wiki/Documentation)に要約され、[SMT-LIB](http://smtlib.cs.uiowa.edu/) のウェブ サイトにもまとめられています。ここでは、包括的な概要を説明しますが、主な機能のいくつかには触れません。

C、C++、C#、Java などのプログラミング言語とは対照的に、数値として符号付きと符号なしのビット ベクトルとの間には違いがありません。代わりに、ビット ベクトルの定理は、それが符号付きまたは符号なしとしてビット ベクトルが扱われているかどうかの違いがどこででるかの算術演算の特別な符号付きバージョンを提供します。

Z3 は、任意のサイズのビット ベクトルをサポートしています。`(_ BitVec n)` は、長さ n のビット ベクトルのソートです。ビット ベクトルのリテラルは、2 進数、10 進数と 16 進数表記を使用して定義することができます。2 進数と 16 進数のケースでは、ビット ベクトルの大きさは、文字数から推測されます。例えば、バイナリ形式でビット ベクトル リテラル #b010 は、サイズ 3 のビットベクトルであり、16 進数形式でビット ベクトル リテラル #x0a0 は、サイズ 12 のビット ベクトルです。サイズは 10 進数形式で、ビット ベクトル リテラルを指定する必要があります。例えば、`(_ bv10 32)` は、数字の 10 を表す大きさ 32 のビット ベクトルです。デフォルトでは、ビット ベクトルの大きさが 4 の倍数であれば Z3 は 16 進数形式で表示し、そうでなければ 2 進数形式でビット ベクトルを表示します。`(set-option :pp.bv-literals false)` コマンドは、10 進数形式でビット ベクトル リテラルを表示するよう、Z3 を強制するために使用できます：
```lisp
(display #b0100)
(display (_ bv20 8))
(display (_ bv20 7))
(display #x0a) 
(set-option :pp.bv-literals false)
(display #b0100)
(display (_ bv20 8))
(display (_ bv20 7))
(display #x0a)

; Result ---
; #x4
; #x14
; #b0010100
; #x0a
; (_ bv4 4)
; (_ bv20 8)
; (_ bv20 7)
; (_ bv10 8)
```


### 基本的なベクトル演算
```lisp
(simplify (bvadd #x07 #x03)) ; addition
(simplify (bvsub #x07 #x03)) ; subtraction
(simplify (bvneg #x07)) ; unary minus
(simplify (bvmul #x07 #x03)) ; multiplication
(simplify (bvurem #x07 #x03)) ; unsigned remainder
(simplify (bvsrem #x07 #x03)) ; signed remainder
(simplify (bvsmod #x07 #x03)) ; signed modulo
(simplify (bvshl #x07 #x03)) ; shift left
(simplify (bvlshr #xf0 #x03)) ; unsigned (logical) shift right
(simplify (bvashr #xf0 #x03)) ; signed (arithmetical) shift right

; Result ---
; #x0a
; #x04
; #xf9
; #x15
; #x01
; #x01
; #x01
; #x38
; #x1e
; #xfe
```


### ビット単位の演算
```lisp
(simplify (bvor #x6 #x3))   ; bitwise or
(simplify (bvand #x6 #x3))  ; bitwise and
(simplify (bvnot #x6)) ; bitwise not
(simplify (bvnand #x6 #x3)) ; bitwise nand
(simplify (bvnor #x6 #x3)) ; bitwise nor
(simplify (bvxnor #x6 #x3)) ; bitwise xnor

; Result ---
; 
```

ド・モルガンの法則のビット単位のバージョンを証明してみます：
```lisp
(declare-const x (_ BitVec 64))
(declare-const y (_ BitVec 64))
(assert (not (= (bvand (bvnot x) (bvnot y)) (bvnot (bvor x y)))))
(check-sat)

; Result ---
; unsat
```

ビット単位の演算の単純な特性を表してみましょう。固定サイズの数値が 2 のべき乗であることをチェックするための高速な方法があります。`x & (x - 1)`（& はビット単位の and を表します）がゼロの場合に限り、ビット ベクトル x が 2 のべき乗またはゼロであることが判明します。以下の 4 ビットに対して、これをチェックしてみましょう：
```lisp
(define-fun is-power-of-two ((x (_ BitVec 4))) Bool 
  (= #x0 (bvand x (bvsub x #x1))))
(declare-const a (_ BitVec 4))
(assert 
 (not (= (is-power-of-two a) 
         (or (= a #x0) 
             (= a #x1) 
             (= a #x2) 
             (= a #x4) 
             (= a #x8)))))
(check-sat)

; Result ---
; unsat
```


### ビット ベクトルの述語
```lisp
(simplify (bvule #x0a #xf0))  ; unsigned less or equal
(simplify (bvult #x0a #xf0))  ; unsigned less than
(simplify (bvuge #x0a #xf0))  ; unsigned greater or equal
(simplify (bvugt #x0a #xf0))  ; unsigned greater than
(simplify (bvsle #x0a #xf0))  ; signed less or equal
(simplify (bvslt #x0a #xf0))  ; signed less than
(simplify (bvsge #x0a #xf0))  ; signed greater or equal
(simplify (bvsgt #x0a #xf0))  ; signed greater than

; Result ---
; true
; true
; false
; false
; false
; false
; true
; true
```

符号なしの比較は符号なしとしてビット ベクトルを扱いつつ（自然数としてビット ベクトルを扱う）、`bvsle` のような符号付きの比較は比較のための考慮にビット ベクトルの符号ビットを取ります：
```lisp
(declare-const a (_ BitVec 4))
(declare-const b (_ BitVec 4))
(assert (not (= (bvule a b) (bvsle a b))))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun b () (_ BitVec 4)
;     #xe)
;   (define-fun a () (_ BitVec 4)
;     #x0)
; )
```



## <a name="arrays"> Arrays
セレクト ストア公理によって特徴付けられるように、計算の数学理論プログラムを策定の一環として、マッカーシーは、配列の基本的な定理を提案しました。式 `(select a i)` は、配列 a の位置 i に格納された値を返し、`(store a i v)` は、a と同一ですが位置 i に値 v が含まれている新しい配列を返します。

Z3 は、配列の基本的な定理の決定処理を含んでいます。デフォルトでは、select で配列が伸びることを前提としています。言い換えれば、2 つの配列が、すべての読み取りに同意する場合には、配列が同一であることを強制します。

また、効率的な充足処理に決定可能・素直なまま配列上で操作するためのさまざまな拡張機能が含まれています（ここでの効率的とは、NP 完全の充足可能性の複雑さに対して）。以下では、例のコレクションを使用して、これらの拡張機能について説明します。拡張機能に関する補足的な背景については、論文 [Generalized and Efficient Array Decision Procedures](http://research.microsoft.com/en-us/um/people/leonardo/fmcad09.pdf) で閲覧可能です。


### select と store
最初に配列の基本的な特性をチェックしてみましょう。仮定 a1 は整数の配列で、その制約 `(and (= (select a1 x) x) (= (store a1 x y) a1))` は、x にマップするインデックス x を含み、x = y の配列に対し充足可能です（最初の等式が、x の範囲を x になるよう強制するので）。この制約をチェックすることができます：
```lisp
(declare-const x Int)
(declare-const y Int)
(declare-const z Int)
(declare-const a1 (Array Int Int))
(declare-const a2 (Array Int Int))
(declare-const a3 (Array Int Int))
(assert (= (select a1 x) x))
(assert (= (store a1 x y) a1))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun y () Int
;     1)
;   (define-fun a1 () (Array Int Int)
;     (_ as-array k!0))
;   (define-fun x () Int
;     1)
;   (define-fun k!0 ((x!1 Int)) Int
;     (ite (= x!1 1) 1
;       0))
; )
```

一方、`(not (= x y))` をアサートした時には、制約は充足不能になります：
```lisp
(declare-const x Int)
(declare-const y Int)
(declare-const z Int)
(declare-const a1 (Array Int Int))
(declare-const a2 (Array Int Int))
(declare-const a3 (Array Int Int))
(assert (= (select a1 x) x))
(assert (= (store a1 x y) a1))
(assert (not (= x y)))
(check-sat)

; Result ---
; unsat
```


### 定数配列
すべてのインデックスをいくつかの固定値にマップする配列は、Z3 では const コンストラクタを使用して指定することができます。これは、配列の範囲型から 1 つの値を取り、配列を作成します。Z3 は、単に引数の型を検査することにより const コンストラクタによって返される必要がある配列の種類が何かを推測することはできません。従って、修飾された識別子 `(as const (Array T1 T2))` が使用される必要があります。次の例では、1 だけを含む定数配列を定義します：
```lisp
(declare-const all1 (Array Int Int))
(declare-const a Int)
(declare-const i Int)
(assert (= all1 ((as const (Array Int Int)) 1)))
(assert (= a (select all1 i)))
(check-sat)
(get-model)
(assert (not (= a 1)))
(check-sat)

; Result ---
; sat
; (model 
;   (define-fun all1 () (Array Int Int)
;     (_ as-array k!0))
;   (define-fun i () Int
;     0)
;   (define-fun a () Int
;     1)
;   (define-fun k!0 ((x!1 Int)) Int
;     (ite (= x!1 0) 1
;       1))
; )
; unsat
```


### 配列モデル
モデルは、充足可能な式に表される未解釈（別名：フリー）定数や関数の解釈を提供します。配列の解釈は、関数の解釈に非常に類似しています。Z3 は、配列の解釈を与えるために `(_ as-array f)` コンストラクタを使用します。配列 a が `(_ as-array f)` と等しい場合には、すべてのインデックス i に対し、`(select a i)` は `(f i)` に等しいです。前の例では、Z3 は配列定数 all1 に解釈を割り当てるために、補助関数 k!0 を作成します。


### 配列上のマッピング関数
以下では、Z3 における配列定理の拡張機能を使用して、基本的なブール代数（集合論）をシミュレートします。Z3 は、配列上のパラメータ化された `map` 関数を提供します。これは、配列の範囲に任意の関数を適用することができます。次の例では、`map` 関数を使用する方法を示しています：
```lisp
(define-sort Set (T) (Array T Bool))
(declare-const a (Set Int))
(declare-const b (Set Int))
(declare-const c (Set Int))
(declare-const x Int)
(push)
(assert (not (= ((_ map and) a b) ((_ map not) ((_ map or) ((_ map not) b) ((_ map not) a))))))
(check-sat)
(pop)
(push) 
(assert (and (select ((_ map and) a b) x) (not (select a x))))
(check-sat)
(pop)
(push) 
(assert (and (select ((_ map or) a b) x) (not (select a x))))
(check-sat)
(get-model)
(assert (and (not (select b x))))
(check-sat)

; Result ---
; unsat
; unsat
; sat
; (model 
;   (define-fun b () (Array Int Bool)
;     (_ as-array k!1))
;   (define-fun a () (Array Int Bool)
;     (_ as-array k!0))
;   (define-fun x () Int
;     0)
;   (define-fun k!0 ((x!1 Int)) Bool
;     (ite (= x!1 0) false
;       false))
;   (define-fun k!1 ((x!1 Int)) Bool
;     (ite (= x!1 0) true
;       false))
;   (define-fun k!2 ((x!1 Int)) Bool
;     (ite (= x!1 0) true
;       false))
; )
; unsat
```


### 配列としての Bag
私たちは、有限集合と有限の Bag をエンコードするためにパラメータ化された `map` 関数を使用することができます。有限の Bag は、集合と同様にモデル化することができます。ここでは、Bag は、要素自身に多重的に要素をマッピングする配列です。主要な Bag の演算は、多重度を加えることで得る `union`、最小の多重度をとることによる `intersection`、そして最大の多重度をとる 2 項 `join` 演算があります。次の例では、`map` を使用して `bag-union` を定義します。+ はオーバーロードされた演算子ですので、完全なシグネチャを指定する必要があることに注意してください：
```lisp
(define-sort A () (Array Int Int Int))
(define-fun bag-union ((x A) (y A)) A
  ((_ map (+ (Int Int) Int)) x y))
(declare-const s1 A)
(declare-const s2 A)
(declare-const s3 A)
(assert (= s3 (bag-union s1 s2)))
(assert (= (select s1 0 0) 5))
(assert (= (select s2 0 0) 3))
(assert (= (select s2 1 2) 4))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun s2 () (Array Int Int Int)
;     (_ as-array k!1))
;   (define-fun s3 () (Array Int Int Int)
;     (_ as-array k!2))
;   (define-fun s1 () (Array Int Int Int)
;     (_ as-array k!0))
;   (define-fun k!1 ((x!1 Int) (x!2 Int)) Int
;     (ite (and (= x!1 1) (= x!2 2)) 4
;     (ite (and (= x!1 0) (= x!2 0)) 3
;       7719)))
;   (define-fun k!2 ((x!1 Int) (x!2 Int)) Int
;     (ite (and (= x!1 1) (= x!2 2)) 8859
;     (ite (and (= x!1 0) (= x!2 0)) 8
;       8955)))
;   (define-fun k!0 ((x!1 Int) (x!2 Int)) Int
;     (ite (and (= x!1 1) (= x!2 2)) 8855
;     (ite (and (= x!1 0) (= x!2 0)) 5
;       1236)))
; )
```



## <a name="datatypes"> Datatypes
例えば、ML などのプログラミング言語から知られる代数データ型は、一般的なデータ構造を指定するための便利な方法を提供します。レコードやタプルは、代数的データ型の特殊なケースで、スカラー（列挙型）もあります。しかし、代数データ型は、より一般的です。それらは、有限リスト、木や他の再帰的な構造を指定するために使用することができます。


### レコード
レコードは、単一のコンストラクタを持ち、多数の引数としてレコードの要素を持つデータ型として指定されます。レコードへの引数の数は常に同じです。型システムは、レコードを拡張することを許可せず、レコードのサブタイプはありません。

次の例では、2 つのレコードは、すべての引数が等しい場合にのみ同じであることを示しています。これは、`mk-pair` コンストラクタと、`first` および `second` の選択関数を使用してアクセスすることができる 2 つの引数を指定して、パラメトリックな型 `Pair` を導入します：
```lisp
(declare-datatypes (T1 T2) ((Pair (mk-pair (first T1) (second T2)))))
(declare-const p1 (Pair Int Int))
(declare-const p2 (Pair Int Int))
(assert (= p1 p2))
(assert (> (second p1) 20))
(check-sat)
(get-model)
(assert (not (= (first p1) (first p2))))
(check-sat)

; Result ---
; sat
; (model 
;   (define-fun p1 () (Pair Int Int)
;     (mk-pair 0 21))
;   (define-fun p2 () (Pair Int Int)
;     (mk-pair 0 21))
; )
; unsat
```


### スカラー（列挙型）
スカラーのソートは、有限ドメイン ソートです。有限ドメインの要素は、個別の定数として列挙されます。例えば、ソート S はスカラー型で、3 つの値 A、B および C を持ちます。ソート S の 3 つの定数の `distinct` は可能ですが、4 つの定数の `distinct` は不可能です：
```lisp
(declare-datatypes () ((S A B C)))
(declare-const x S)
(declare-const y S)
(declare-const z S)
(declare-const u S)
(assert (distinct x y z))
(check-sat)
(assert (distinct x y z u))
(check-sat)

; Result ---
; sat
; unsat
```


### 再帰データ型
再帰的なデータ型の宣言は、直接（または間接的な）コンポーネントとして、それ自身を含んでいます。再帰的なデータ型の標準的な例の 1 つはリストです。パラメータ化されたリストは、Z3 では次のように指定することができます：
```lisp
(declare-datatypes (T) ((Lst nil (cons (hd T) (tl Lst)))))
(declare-const l1 (Lst Int))
(declare-const l2 (Lst Bool))

; Result ---
; 
```

Z3 には、`List` 再帰的データ型が内蔵されています。空のリストは `nil` であり、`insert` コンストラクタは、新しいリストを作成するために使用されます。よくあるように、`head` と `tail` のアクセサが定義されています：
```lisp
(declare-const l1 (List Int))
(declare-const l2 (List Int))
(declare-const l3 (List Int))
(declare-const x Int)
(assert (not (= l1 nil)))
(assert (not (= l2 nil)))
(assert (= (head l1) (head l2)))
(assert (not (= l1 l2)))
(assert (= l3 (insert x l2)))
(assert (> x 100))
(check-sat)
(get-model)
(assert (= (tail l1) (tail l2)))
(check-sat)

; Result ---
; sat
; (model 
;   (define-fun l3 () (List Int)
;     (insert 101 (insert 0 nil)))
;   (define-fun x () Int
;     101)
;   (define-fun l1 () (List Int)
;     (insert 0 (insert 1 nil)))
;   (define-fun l2 () (List Int)
;     (insert 0 nil))
; )
; unsat
```
上記の例では、`l1` と `l2` が `nil` ではないこともアサートしています。`head` および `tail` の解釈は、`nil` に underspecified されるためです。そのため、`head` と `tail` は、`(insert (head nil) (tail nil))` から nil を区別することはできません。


### 相互再帰データ型
Z3 相互再帰データ型も指定することができます。下記、一例です：
```lisp
; declare a mutually recursive parametric datatype
(declare-datatypes (T) ((Tree leaf (node (value T) (children TreeList)))
                        (TreeList nil (cons (car Tree) (cdr TreeList)))))
(declare-const t1 (Tree Int))
(declare-const t2 (Tree Bool))
; we must use the 'as' construct to distinguish the leaf (Tree Int) from leaf (Tree Bool)
(assert (not (= t1 (as leaf (Tree Int)))))
(assert (> (value t1) 20))
(assert (not (is-leaf t2)))
(assert (not (value t2)))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun t2 () (Tree Bool)
;     (node false (as nil (TreeList Bool))))
;   (define-fun t1 () (Tree Int)
;     (node 21 (as nil (TreeList Int))))
; )
```

上記の例では、ブール値のツリーと整数のツリーがあります。リーフの定数は、特定のソートのツリーを返さなければいけません。結果のソートを指定するには、修飾された識別子 `(as leaf (Tree Int))` を使用します。Z3 は、引数のソートを使用して意図した宣言を推論することができますので、値のための修飾された識別子は使用しなくてもよい、ということに注意してください。


### Z3 は帰納的な事実を証明しません
再帰的なデータ型の基底決定処理は、帰納的な事実を確立するには至りません。Z3 は、帰納法により証明を生成するための方法を含んでいません。これは、将来的には変更されるかもしれません。具体的には、`Nat` に帰納することによって証明することができるすべての自然数上で、関数 p が真となる次の例を考えてみましょう。それは普遍的に定量化された内含をインスタンス化しようとして、Z3 はマッチング ループに入ってしまいます：
```lisp
(set-option :timeout 2000)
(declare-datatypes () ((Nat zero (succ (pred Nat)))))
(declare-fun p (Nat) Bool)
(assert (p zero))
(assert (forall ((x Nat)) (implies (p (pred x)) (p x))))
(assert (not (forall ((x Nat)) (p x))))
(check-sat)
(get-info :all-statistics)

; Result ---
; unknown
; (:added-eqs               4579
;  :binary-propagations     1
;  :conflicts               654
;  :datatype-accessor-ax    655
;  :datatype-constructor-ax 1308
;  :datatype-occurs-check   47050615
;  :datatype-splits         655
;  :decisions               654
;  :final-checks            655
;  :max-generation          1
;  :max-memory              3.77
;  :memory                  1.96
;  :mk-bool-var             1970
;  :num-allocs              879955
;  :propagations            1
;  :quant-instantiations    654
;  :rlimit-count            457397
;  :time                    2.77)
```



## <a name="quantifiers"> Quantifiers
Z3 は、前量化子を含まない定理の組み合わせの決定処理です。つまり、量化子を含まない式か、式により言及されるモジュロ定理かどうか、は、充足可能か充足不能かで答えることができます。Z3 は、量化子を使用する数式でも受理し、動作することができます。それはもはや、一般的にそのような式の決定処理ではありません（そして正当な理由のために、一階論理のための決定処理はありえません）。

それにもかかわらず、Z3 は多くの場合、量化子を含む数式を処理することができます。これは、量化子を処理するためにいくつかのアプローチを使用しています。最も実のあるアプローチは、パターンベースの量化子インスタンス化を使用することです。このアプローチは、量化子のパターン注釈に基づき、現在の検索コンテキストに表示される基底語で量化子式をインスタンス化することができます。別のアプローチは、等式での解決スタイル規則を適用するための近代的な方法である重ね合わせ計算を使用して証明する、飽和定理に基づいています。パターンベースのインスタンス化法は、本質的には不完全ですが、非常に効果的です。飽和ベースのアプローチは、純粋な一次式に対しては完全ですが、それほどうまくスケールしないですし、予測することは困難です。

Z3 は、量化子をインスタンス化するための良い項を見つけるための、モデル構築を使用するモデルベースの量化子インスタンス化コンポーネントも含んでいます。そして、Z3 は、多くの決定可能フラグメントも処理します。


### 量化子によるモデリング
単一継承とオブジェクト指向型システムをモデル化するとします。サブタイピング用の述語が必要になるでしょう。サブタイピングは半順序であること、および単一継承を尊重すべきです。`array-of` のようないくつかの組み込み型のコンストラクタについては、サブタイピングは単調でなければなりません：
```lisp
(declare-sort Type)
(declare-fun subtype (Type Type) Bool)
(declare-fun array-of (Type) Type)
(assert (forall ((x Type)) (subtype x x)))
(assert (forall ((x Type) (y Type) (z Type))
          (=> (and (subtype x y) (subtype y z)) 
              (subtype x z)))) 
(assert (forall ((x Type) (y Type))
          (=> (and (subtype x y) (subtype y x)) 
              (= x y))))
(assert (forall ((x Type) (y Type) (z Type))
          (=> (and (subtype x y) (subtype x z)) 
              (or (subtype y z) (subtype z y))))) 
(assert (forall ((x Type) (y Type))
          (=> (subtype x y) 
              (subtype (array-of x) (array-of y)))))
(declare-const root-type Type)
(assert (forall ((x Type)) (subtype x root-type)))
(check-sat)

; Result ---
; sat
```


### パターン
Stanford Pascal 検証器とその後の Simplify 定理証明器は、パターンベースの量化子インスタンス化の用途を開拓してきました。パターンベースの量化子のインスタンス化の基本的な考え方は、ある意味で単純明快です：すべてのバインド変数を含むパターンを使用して定量化された式に注釈を付けるのです。ですので、パターンは、量化子によって束縛された変数を含む式（ただし、量化子のような束縛操作を含まない）となります。そして、パターンに一致する項が検索中に作成されるたび、量化子をインスタンス化します。これは概念的な簡単な出発点ですが、重要ないくつかの微妙な点があります。

次の例では、最初の 2 つのオプションが、モデルベースの量化子インスタンス化と飽和エンジンを無効にしています。また、パターン `(f (g x))` と量指定式に注釈を付けます。このパターンのない基底インスタンスが存在しないため、量化子はインスタンス化されず、Z3 は、式が充足不能であることを示すために失敗します：
```lisp
(set-option :smt.auto-config false) ; disable automatic self configuration
(set-option :smt.mbqi false) ; disable model-based quantifier instantiation
(declare-fun f (Int) Int)
(declare-fun g (Int) Int)
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(assert (forall ((x Int))
                (! (= (f (g x)) x)
                   :pattern ((f (g x))))))
(assert (= (g a) c))
(assert (= (g b) c))
(assert (not (= a b)))
(check-sat)

; Result ---
; unknown
```

許容しやすいパターン `(g x)` が使用される場合です。Z3 は、式が充足不能であることを証明します。より再努した複数のパターンは、インスタンスの数を最小限に（潜在的にパフォーマンスも向上）していますが、Z3 を完全にはしないでしょう：
```lisp
(set-option :smt.auto-config false) ; disable automatic self configuration
(set-option :smt.mbqi false) ; disable model-based quantifier instantiation
(declare-fun f (Int) Int)
(declare-fun g (Int) Int)
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(assert (forall ((x Int))
                (! (= (f (g x)) x)
                   :pattern ((g x)))))
(assert (= (g a) c))
(assert (= (g b) c))
(assert (not (= a b)))
(check-sat)

; Result ---
; unsat
```

いくつかのパターンは、長いインスタンスのチェーンの作成もします。以下のアサートを考えてみましょう：
```lisp
(assert (forall (x Type) (y Type) 
  (! (=> (subtype x y) (subtype (array-of x) (array-of y)))
     :pattern ((subtype x y))
  ))
```

式 `(subtype s t)` のいくつかの基底項に至る度、公理はインスタンス化されます。インスタンス化は、新しいインスタンス化を可能にする基底項 `(subtype (array-of s) (array-of t))` を実行します。この望ましくない状況は、**マッチング ループ**と呼ばれています。Z3 は、マッチング ループを破るために、多くのヒューリスティックを使用しています。

微妙な点に苦心する前に、重要な最初の質問に立ち返るべきです。何が検索中に作成されている項を定義しますか？ほとんどの SMT ソルバーおよび Simplify 定理証明器のコンテキストでは、項は入力式の一部として存在し、量化子をインスタンス化することによって作成もされますが、等式がアサートされたときも、項は暗黙的に作成されます。最後の点は、項が合同まで考慮し、パターンマッチングがモジュロ基底等式を起こすことを意味します。このマッチング問題を **E-マッチング** と呼んでいます。例えば、以下の等式がある場合：
```lisp
(set-option :smt.auto-config false) ; disable automatic self configuration
(set-option :smt.mbqi false) ; disable model-based quantifier instantiation
(declare-fun f (Int) Int)
(declare-fun g (Int) Int)
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(assert (forall ((x Int))
                (! (= (f (g x)) x)
                   :pattern ((f (g x))))))
(assert (= a (g b)))
(assert (= b c))
(assert (not (= (f a) c)))
(check-sat)

; Result ---
; unsat
```

項 `(f a)` と `(f (g b))` は、等式のモジュロと同じです。 パターン `(f (g x))` はマッチング可能であり、b にバインドされる x（そして等価性 `(= (f (g b)) b)`）が推定されます。 

E-マッチングは NP 完全問題ですが、より大きな検証問題におけるオーバーヘッドの主発生源は、項や等式の拡大集合のコンテキスト内でのパターン大量一致から来ています。Z3 は、項のインデックス付けテクニックを使用し、効率的なE-マッチング エンジンを内臓しています。


### マルチ パターン
いくつかのケースでは、バインドされたすべての変数が含まれており、かつ解釈されたシンボルが含まれていないパターンが存在しないことがあります。これらのケースでは、マルチ パターンを使用します。以下の例では、量指定式は f が単射であると述べています。この量指定式は、マルチ パターン `(f x) (f y)` で注釈されています：
```lisp
(declare-sort A)
(declare-sort B)
(declare-fun f (A) B)
(assert (forall ((x A) (y A))
                (! (=> (= (f x) (f y)) (= x y))
                   :pattern ((f x) (f y))
                   )))
(declare-const a1 A)
(declare-const a2 A)
(declare-const b B)
(assert (not (= a1 a2)))
(assert (= (f a1) b))
(assert (= (f a2) b))
(check-sat)

; Result ---
; unsat
```

量指定式は、f のオカレンスのすべてのペアに対しインスタンス化されます。簡単なトリックは、インスタンス化は線形な数が要求されるようにだけな方法で、f の単射の式を立てることです。そのトリックは、f が部分的な逆を持つ単射である場合にのみ実現するようにします：
```lisp
(declare-sort A)
(declare-sort B)
(declare-fun f (A) B)
(declare-fun f-inv (B) A)
(assert (forall ((x A))
                (! (= (f-inv (f x)) x)
                   :pattern ((f x))
                   )))
(declare-const a1 A)
(declare-const a2 A)
(declare-const b B)
(assert (not (= a1 a2)))
(assert (= (f a1) b))
(assert (= (f a2) b))
(check-sat)

; Result ---
; unsat
```


### パターンなし
`:no-pattern` 注釈は、Z3 を、パターンとして特定のサブ式を使用しないように動かすことができます。そうでなければ、パターン推論エンジンは、パターンは量指定インスタンス化を指示するため、任意のサブ式を選択するかもしれません。


### モデル ベースの量化子インスタンス化
モデル ベースの量化子インスタンス化（MBQI）は、本質的には、候補モデルの構築とチェックが繰り返される反例ベースの改善ループです。モデル チェック処理が失敗した場合、新たな量化子のインスタンスを作成します。モデルは、単純な関数型プログラムとして返されます。以下の例では、モデルは、関数 f および定数 A、B に対し解釈を提供します。一つは、返されたモデルが実際に量化子を満たさないことを簡単にチェックすることができます：
```lisp
(set-option :smt.mbqi true)
(declare-fun f (Int Int) Int)
(declare-const a Int)
(declare-const b Int)

(assert (forall ((x Int)) (>= (f x x) (+ x a))))

(assert (< (f a b) a))
(assert (> a 0))
(check-sat)
(get-model)

(echo "evaluating (f (+ a 10) 20)...")
(eval (f (+ a 10) 20))

; Result ---
; sat
; (model 
;   (define-fun b () Int
;     2)
;   (define-fun a () Int
;     1)
;   (define-fun f ((x!1 Int) (x!2 Int)) Int
;     (ite (and (= x!1 1) (= x!2 2)) 0
;       (+ 1 x!1)))
; )
; evaluating (f (+ a 10) 20)...
; 12
```

`eval` コマンドは、Z3 によって生成される最後のモデルにおける式を評価します。それは、本質的に Z3 によって生成される「関数プログラム」を実行しています。

MBTI は、いくつかの有用なフラグメントのための決定処理です。それでも、これらのフラグメントのいずれかにも含まれていない式のモデルがあります。これらのフラグメントのいくつかについて説明しましょう。


### 効果的命題
式の**効果的命題**クラス（別名：Bernays-Schonfinkel クラス）は、一階論理式の決定可能なフラグメントです。これは、冠頭標準形で書かれたとき、ブール値を返すだけの定数、普遍量化子、および関数を含む式に相当します（別名：述語）。

プログラム検証から生じる問題は、多くの場合、量化子を含まない式の因子を証明することが必要ですが、因子自体は、定量化された数式を使う背景となる定理を用いる、便利に公理化された関係や関数を使用します。このような状況の例の 1 セットは、準順序を伴う式で構成します。次の例では、**ツリーのプロパティ**を持つサブタイプ半順序関係を公理化したものです。x 及び y が、z のサブタイプの場合、x は y のサブタイプまたは y は x のサブタイプです。オプション `(set-option :model.compact true)` は、生成されたモデルから自明な冗長性を除去することを Z3 に指示します。この例では、Z3 は、未解釈のソート T のための有限な解釈の作成もします：
```lisp
(set-option :smt.mbqi true)
(set-option :model.compact true)

;; T is an uninterpreted sort
(declare-sort T) 

(declare-fun subtype (T T) Bool)

;; subtype is reflexive
(assert (forall ((x T)) (subtype x x)))

;; subtype is antisymmetric
(assert (forall ((x T) (y T)) (=> (and (subtype x y)
                                       (subtype y x))
                                       (= x y))))
;; subtype is transitive
(assert (forall ((x T) (y T) (z T)) (=> (and (subtype x y)
                                             (subtype y z))
                                             (subtype x z))))
;; subtype has the tree-property
(assert (forall ((x T) (y T) (z T)) (=> (and (subtype x z)
                                             (subtype y z))
                                        (or (subtype x y)
                                            (subtype y x)))))

;; now we define a simple example using the axiomatization above.
(declare-const obj-type T)
(declare-const int-type T)
(declare-const real-type T)
(declare-const complex-type T)
(declare-const string-type T)

;; we have an additional axiom: every type is a subtype of obj-type
(assert (forall ((x T)) (subtype x obj-type)))

(assert (subtype int-type real-type))
(assert (subtype real-type complex-type))
(assert (not (subtype string-type real-type)))
(declare-const root-type T)
(assert (subtype obj-type root-type))
(check-sat)
(get-model)

(echo "Is int-type a subtype of complex-type?")
(eval (subtype int-type complex-type))
(echo "Is int-type = obj-type?")
(eval (= int-type obj-type))
(echo "Is int-type a subtype of root-type?")
(eval (subtype int-type root-type))
(echo "Is root-type = obj-type?")
(eval (= root-type obj-type))

; Result ---
; sat
; (model 
;   ;; universe for T:
;   ;;   T!val!3 T!val!4 T!val!0 T!val!2 T!val!1 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun T!val!3 () T)
;   (declare-fun T!val!4 () T)
;   (declare-fun T!val!0 () T)
;   (declare-fun T!val!2 () T)
;   (declare-fun T!val!1 () T)
;   ;; cardinality constraint:
;   (forall ((x T))
;           (or (= x T!val!3)
;               (= x T!val!4)
;               (= x T!val!0)
;               (= x T!val!2)
;               (= x T!val!1)))
;   ;; -----------
;   (define-fun complex-type () T
;     T!val!2)
;   (define-fun real-type () T
;     T!val!1)
;   (define-fun obj-type () T
;     T!val!4)
;   (define-fun root-type () T
;     T!val!4)
;   (define-fun string-type () T
;     T!val!3)
;   (define-fun int-type () T
;     T!val!0)
;   (define-fun k!60 ((x!1 T)) T
;     (ite (= x!1 T!val!1) T!val!1
;     (ite (= x!1 T!val!4) T!val!4
;     (ite (= x!1 T!val!3) T!val!3
;     (ite (= x!1 T!val!0) T!val!0
;       T!val!2)))))
;   (define-fun subtype!61 ((x!1 T) (x!2 T)) Bool
;     (ite (and (= x!1 T!val!3) (= x!2 T!val!1)) false
;     (ite (and (= x!1 T!val!2) (= x!2 T!val!3)) false
;     (ite (and (= x!1 T!val!4) (= x!2 T!val!1)) false
;     (ite (and (= x!1 T!val!4) (= x!2 T!val!2)) false
;     (ite (and (= x!1 T!val!4) (= x!2 T!val!3)) false
;     (ite (and (= x!1 T!val!4) (= x!2 T!val!0)) false
;     (ite (and (= x!1 T!val!3) (= x!2 T!val!0)) false
;     (ite (and (= x!1 T!val!2) (= x!2 T!val!0)) false
;     (ite (and (= x!1 T!val!1) (= x!2 T!val!0)) false
;     (ite (and (= x!1 T!val!2) (= x!2 T!val!1)) false
;       true)))))))))))
;   (define-fun subtype ((x!1 T) (x!2 T)) Bool
;     (subtype!61 (k!60 x!1) (k!60 x!2)))
; )
; Is int-type a subtype of complex-type?
; true
; Is int-type = obj-type?
; false
; Is int-type a subtype of root-type?
; true
; Is root-type = obj-type?
; true
```

あなたの式に含まれていない 2 つの補助関数（subtype!25 と k!24）を使うことに注意してください。これらは、モデル構築処理の間に Z3 によって作成された補助的な定義です。また、`eval` コマンドを使用して「質問」を求めることもできます。例えば、：
```lisp
(eval (subtype int-type complex-type))
```

は、処理された関数プログラム（モデル）を使用して、与えられた式を実行（評価）します。

集合（ブール代数）上の制約は、単項述語として集合を処理し、等価性を集合間の同値性に引き上げることにより、このフラグメントへエンコードすることができるでしょう：
```lisp
(set-option :smt.mbqi true)
(set-option :model.compact true)

;; A, B, C and D are sets of Int
(declare-fun A (Int) Bool)
(declare-fun B (Int) Bool)
(declare-fun C (Int) Bool)
(declare-fun D (Int) Bool)

;; A union B is a subset of C
(assert (forall ((x Int)) (=> (or (A x) (B x)) (C x))))

;; B minus A is not empty
;; That is, there exists an integer e that is B but not in A
(declare-const e Int)
(assert (and (B e) (not (A e))))

;; D is equal to C
(assert (forall ((x Int)) (iff (D x) (C x))))

;; 0, 1 and 2 are in B
(assert (B 0))
(assert (B 1))
(assert (B 2))

(check-sat)
(get-model)
(echo "Is e an element of D?")
(eval (D e))

(echo "Now proving that A is a strict subset of D")
;; This is true if the negation is unsatisfiable
(push)
(assert (not (and 
              ;; A is a subset of D
              (forall ((x Int)) (=> (A x) (D x)))
              ;; but, D has an element that is not in A.
              (exists ((x Int)) (and (D x) (not (A x)))))))
(check-sat)
(pop)

; Result ---
; sat
; (model 
;   (define-fun e () Int
;     3)
;   (define-fun B ((x!1 Int)) Bool
;     true)
;   (define-fun A ((x!1 Int)) Bool
;     false)
;   (define-fun C ((x!1 Int)) Bool
;     true)
;   (define-fun D ((x!1 Int)) Bool
;     (ite (= x!1 3) true
;     (ite (= x!1 0) true
;     (ite (= x!1 1) true
;     (ite (= x!1 2) true
;       (C x!1))))))
; )
; Is e an element of D?
; true
; Now proving that A is a strict subset of D
; unsat
```


### 層別されたソート フラグメント
**層別されたソート フラグメント**は、多くのソート一階論理式の別の決定可能フラグメントです。それは、冠頭標準形で書かれたときに、ソートからすべての関数に対する関数レベルがある式に自然に対応しています：
```lisp
(declare-fun f (S_1 ... S_n) R)
```

`level(R) < level(S_i)` です。


### 配列特性のフラグメント
**配列特性のフラグメント**は、一次元についての特性をエンコードすることができ、配列がソートされていると言うのに十分な強さがあります。このフラグメントの詳細については、論文 [What's Decidable About Arrays?](http://academic.research.microsoft.com/Paper/1843442.aspx) で見つけることができます：
```lisp
(set-option :smt.mbqi true)
(set-option :model.compact true)

;; A0, A1, A2, A3, A4 are "arrays" from Integers to Integers.
(declare-fun A0 (Int) Int) (declare-fun A1 (Int) Int)
(declare-fun A2 (Int) Int) (declare-fun A3 (Int) Int)
(declare-fun A4 (Int) Int) 
(declare-const n Int) (declare-const l Int)
(declare-const k Int) (declare-const x Int)
(declare-const y Int) (declare-const w Int)
(declare-const z Int)

;; A1 = A0[k <- w]
(assert (= (A1 k) w))
(assert (forall ((x Int)) (or (= x k) (= (A1 x) (A0 x)))))

;; A2 = A1[l <- x] = A0[k <- w][l <- x]
(assert (= (A2 l) x))
(assert (forall ((x Int)) (or (= x l) (= (A2 x) (A1 x)))))

;; A3 = A0[k <- y]
(assert (= (A3 k) y))
(assert (forall ((x Int)) (or (= x k) (= (A3 x) (A0 x)))))

;; A4 = A3[l <- z] = A0[k <- y][l <- z] 
(assert (= (A3 l) z))
(assert (forall ((x Int)) (or (= x l) (= (A4 x) (A3 x)))))

(assert (and (< w x) (< x y) (< y z)))
(assert (and (< 0 k) (< k l) (< l n)))
(assert (> (- l k) 1))

;; A2 is sorted in the interval [0,n-1]
(assert (forall ((i Int) (j Int))
                (=> (and (<= 0 i) (<= i j) (<= j (- n 1)))
                    (<= (A2 i) (A2 j)))))

(check-sat)
(get-model)

;; A4 is sorted in the interval [0,n-1]
(assert (forall ((i Int) (j Int))
                (=> (and (<= 0 i) (<= i j) (<= j (- n 1)))
                    (<= (A4 i) (A4 j)))))

(check-sat)

; Result ---
; sat
; (model 
;   (define-fun w () Int
;     (- 2))
;   (define-fun z () Int
;     1)
;   (define-fun y () Int
;     0)
;   (define-fun k () Int
;     1)
;   (define-fun l () Int
;     3)
;   (define-fun x () Int
;     (- 1))
;   (define-fun n () Int
;     4)
;   (define-fun A2!9 ((x!1 Int)) Int
;     (ite (= x!1 3) (- 1)
;       (- 2)))
;   (define-fun k!8 ((x!1 Int)) Int
;     (ite (>= x!1 1) (ite (>= x!1 3) 3 1) 0))
;   (define-fun A2 ((x!1 Int)) Int
;     (A2!9 (k!8 x!1)))
;   (define-fun A1 ((x!1 Int)) Int
;     (ite (= x!1 1) (- 2)
;     (ite (= x!1 3) 1
;     (ite (= x!1 0) (- 2)
;       (A2 x!1)))))
;   (define-fun A0 ((x!1 Int)) Int
;     (ite (= x!1 3) 1
;     (ite (= x!1 0) (- 2)
;       (A1 x!1))))
;   (define-fun A3 ((x!1 Int)) Int
;     (ite (= x!1 1) 0
;     (ite (= x!1 3) 1
;     (ite (= x!1 0) (- 2)
;       (A0 x!1)))))
;   (define-fun A4 ((x!1 Int)) Int
;     (ite (= x!1 1) 0
;     (ite (= x!1 0) (- 2)
;       (A3 x!1))))
; )
; unsat
```


### リスト フラグメント
リスト フラグメントは、リストのようなデータ構造に関する特性をエンコードすることができます。このフラグメントの各量化公理 q に対して、q を満たすための"簡単"な方法があります。このフラグメントの詳細については、論文 [Data Structure Specifications via Local Equality Axioms](http://www.cs.berkeley.edu/~necula/Papers/verifier-cav05.pdf) に記載されています：
```lisp
(set-option :smt.mbqi true)
;; Ptr is the pointer sort.
(declare-sort Ptr)
;; (next p) represents p.next
;; The pointer reached by following the field "next" of p.
(declare-fun next  (Ptr) Ptr)
(declare-fun prev  (Ptr) Ptr)
(declare-fun state (Ptr) Int)
(declare-fun prio  (Ptr) Int)
(declare-const null Ptr)
(declare-const RUN  Int)
(declare-const SLP  Int)
(assert (distinct RUN SLP))

;; Asserting data-structure invariants in the current state.

;; p != null && p.next != null => p.next.prev = p
(assert (forall ((p Ptr))
                (=> (and (not (= p null))
                         (not (= (next p) null)))
                    (= (prev (next p)) p))))

;; p != null && p.prev != null => p.prev.next = p
(assert (forall ((p Ptr))
                (=> (and (not (= p null))
                         (not (= (prev p) null)))
                    (= (next (prev p)) p))))

;;  p != null && p.prev != null => p.state = p.next.state
(assert (forall ((p Ptr))
                (=> (and (not (= p null))
                         (not (= (next p) null)))
                    (= (state p) (state (next p))))))

;;  p != null && p.prev != null && p.state = RUN => p.prio >= p.next.prio
(assert (forall ((p Ptr))
                (=> (and (not (= p null))
                         (not (= (next p) null))
                         (= (state p) RUN))
                    (>= (prio p) (prio (next p))))))

;; Verifying Verification Conditions (VCs) for remove procdure
(declare-const x Ptr)
;; new-state, new-next, new-prev and new-prio represent the state 
;; of the system after executing the remove procedure.
(declare-fun new-state (Ptr) Int)
(declare-fun new-next  (Ptr) Ptr)
(declare-fun new-prev  (Ptr) Ptr)
(declare-fun new-prio  (Ptr) Int)
;; pre-conditions
(assert (not (= x null)))
(assert (not (= (prev x) null)))
(assert (= (state x) RUN))
;; updates
;; --- new-prev = prev
(assert (forall ((p Ptr)) (= (new-prev p) (prev p))))
;; --- new-prio = prio
(assert (forall ((p Ptr)) (= (new-prio p) (prio p))))
;; --- new-state = state[x -> SLP]
(assert (= (new-state x) SLP))
(assert (forall ((p Ptr)) (or (= p x) (= (new-state p) (state p)))))
;; ----
;; --- new-next  = next[(prev x) -> (next x); x -> null]
(assert (= (new-next x) null))
(assert (= (new-next (prev x)) (next x)))
(assert (forall ((p Ptr)) (or (= p x) (= p (prev x)) (= (new-next p) (next p)))))
;; ---

;; Proving the data-structure invariants in the new state.

(push)
(assert (not (forall ((p Ptr))
                     (=> (and (not (= p null))
                              (not (= (new-next p) null)))
                         (= (new-prev (new-next p)) p)))))
(check-sat)
(get-model)
(pop)
(echo "Why it is not valid?")
(echo "Trying again using a fresh constant bad-ptr as an witness for the failure...")
(push)
(declare-const bad-ptr Ptr)
(assert (not (=> (and (not (= bad-ptr null))
                      (not (= (new-next bad-ptr) null)))
                 (= (new-prev (new-next bad-ptr)) bad-ptr))))
(check-sat)
(get-model)
(echo "null is")
(eval null)
(echo "bad-ptr is")
(eval bad-ptr)
(echo "In the new state, bad-ptr.next is")
(eval (new-next bad-ptr))
(echo "In the new state, bad-ptr.next.prev is")
(eval (new-prev (new-next bad-ptr)))
(pop)

; Result ---
; sat
; (model 
;   ;; universe for Ptr:
;   ;;   Ptr!val!1 Ptr!val!2 Ptr!val!0 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun Ptr!val!1 () Ptr)
;   (declare-fun Ptr!val!2 () Ptr)
;   (declare-fun Ptr!val!0 () Ptr)
;   ;; cardinality constraint:
;   (forall ((x Ptr)) (or (= x Ptr!val!1) (= x Ptr!val!2) (= x Ptr!val!0)))
;   ;; -----------
;   (define-fun RUN () Int
;     1)
;   (define-fun p!0 () Ptr
;     Ptr!val!2)
;   (define-fun SLP () Int
;     2)
;   (define-fun x () Ptr
;     Ptr!val!0)
;   (define-fun null () Ptr
;     Ptr!val!1)
;   (define-fun prev ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!2
;     (ite (= x!1 Ptr!val!2) Ptr!val!0
;       Ptr!val!1)))
;   (define-fun state ((x!1 Ptr)) Int
;     1)
;   (define-fun new-state ((x!1 Ptr)) Int
;     (ite (= x!1 Ptr!val!0) 2
;     (ite (= x!1 Ptr!val!2) 1
;       (state x!1))))
;   (define-fun prio ((x!1 Ptr)) Int
;     0)
;   (define-fun next ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!2
;     (ite (= x!1 Ptr!val!2) Ptr!val!0
;       Ptr!val!1)))
;   (define-fun new-prev ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!2
;     (ite (= x!1 Ptr!val!2) Ptr!val!0
;       (prev x!1))))
;   (define-fun new-next ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!1
;     (ite (= x!1 Ptr!val!2) Ptr!val!2
;       (next x!1))))
;   (define-fun new-prio ((x!1 Ptr)) Int
;     (ite (= x!1 Ptr!val!0) 0
;     (ite (= x!1 Ptr!val!2) 0
;       (prio x!1))))
; )
; Why it is not valid?
; Trying again using a fresh constant bad-ptr as an witness for the failure...
; sat
; (model 
;   ;; universe for Ptr:
;   ;;   Ptr!val!1 Ptr!val!2 Ptr!val!3 Ptr!val!0 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun Ptr!val!1 () Ptr)
;   (declare-fun Ptr!val!2 () Ptr)
;   (declare-fun Ptr!val!3 () Ptr)
;   (declare-fun Ptr!val!0 () Ptr)
;   ;; cardinality constraint:
;   (forall ((x Ptr))
;           (or (= x Ptr!val!1) (= x Ptr!val!2) (= x Ptr!val!3) (= x Ptr!val!0)))
;   ;; -----------
;   (define-fun bad-ptr () Ptr
;     Ptr!val!2)
;   (define-fun RUN () Int
;     1)
;   (define-fun SLP () Int
;     2)
;   (define-fun x () Ptr
;     Ptr!val!0)
;   (define-fun null () Ptr
;     Ptr!val!1)
;   (define-fun prev ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!2
;     (ite (= x!1 Ptr!val!3) Ptr!val!0
;       Ptr!val!1)))
;   (define-fun state ((x!1 Ptr)) Int
;     1)
;   (define-fun new-state ((x!1 Ptr)) Int
;     (ite (= x!1 Ptr!val!0) 2
;     (ite (= x!1 Ptr!val!2) 1
;     (ite (= x!1 Ptr!val!3) 1
;       (state x!1)))))
;   (define-fun prio ((x!1 Ptr)) Int
;     0)
;   (define-fun next ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!3
;     (ite (= x!1 Ptr!val!2) Ptr!val!0
;       Ptr!val!1)))
;   (define-fun new-prev ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!2
;     (ite (= x!1 Ptr!val!3) Ptr!val!0
;       (prev x!1))))
;   (define-fun new-next ((x!1 Ptr)) Ptr
;     (ite (= x!1 Ptr!val!0) Ptr!val!1
;     (ite (= x!1 Ptr!val!2) Ptr!val!3
;     (ite (= x!1 Ptr!val!3) Ptr!val!1
;       (next x!1)))))
;   (define-fun new-prio ((x!1 Ptr)) Int
;     (ite (= x!1 Ptr!val!2) 0
;     (ite (= x!1 Ptr!val!0) 0
;     (ite (= x!1 Ptr!val!3) 0
;       (prio x!1)))))
; )
; null is
; Ptr!val!1
; bad-ptr is
; Ptr!val!2
; In the new state, bad-ptr.next is
; Ptr!val!3
; In the new state, bad-ptr.next.prev is
; Ptr!val!0
```


### 基本的に（ほぼ）未解釈のフラグメント
基本的にほぼ未解釈のフラグメントは、前のフラグメントを包含し、そしてより層別化された柔軟な概念を使用します。このフラグメントの詳細については、論文 [Complete instantiation for quantified formulas in Satisfiabiliby Modulo Theories](http://research.microsoft.com/en-us/um/people/leonardo/ci.pdf) で見つけることができます。Z3 で使用されるモデルベースの量化子インスタンス化のアプローチも、この論文に記載されています。層別化されたデータ構造（例えば、ポインタの配列など）は、このフラグメントで符号化することができます：
```lisp
(set-option :smt.mbqi true)
;; h is the heap: pointers to values
(declare-fun h (Int) Int)
;; f is array of pointers
(declare-fun f (Int) Int)
(declare-const n Int)
;; The following formula states that the values referenced by the
;; pointers stored in f at positions [0, n] are sorted.
(assert (forall ((x1 Int) (x2 Int)) (=> (and (<= 0 x1) (<= x1 x2) (<= x2 n))
                                        (<= (h (f x1)) (h (f x2))))))

;; f does not contain the pointer p0 in the interval [0, n].
(declare-const p0 Int)
(assert (forall ((x Int)) (=> (and (<= 0 x) (<= x n))
                              (not (= (f x) p0)))))

;; new-h is the new heap with position p containing value a.
;; new-h = h[p <- a]
(declare-fun new-h (Int) Int)
(declare-const p Int)
(declare-const a Int)
(assert (= (new-h p) a))
(assert (forall ((x Int)) (or (= x p) (= (new-h x) (h x)))))


;; The new heap is not sorted
(assert (not (forall ((x1 Int) (x2 Int)) (=> (and (<= 0 x1) (<= x1 x2) (<= x2 n))
                                             (<= (new-h (f x1)) (new-h (f x2)))))))

(check-sat)
(get-model)


(echo "If p0 = p, then the problem is unsatisfiable. Why?")
(assert (= p0 p))
(check-sat)

; Result ---
; sat
; (model 
;   (define-fun p () Int
;     2)
;   (define-fun x2!0 () Int
;     1)
;   (define-fun a () Int
;     1)
;   (define-fun n () Int
;     1)
;   (define-fun x1!1 () Int
;     0)
;   (define-fun p0 () Int
;     8)
;   (define-fun f!3 ((x!1 Int)) Int
;     (ite (= x!1 1) 5
;       2))
;   (define-fun h ((x!1 Int)) Int
;     0)
;   (define-fun new-h ((x!1 Int)) Int
;     (ite (= x!1 2) 1
;     (ite (= x!1 5) 0
;       (h x!1))))
;   (define-fun k!2 ((x!1 Int)) Int
;     (ite (>= x!1 1) 1 0))
;   (define-fun f ((x!1 Int)) Int
;     (f!3 (k!2 x!1)))
; )
; If p0 = p, then the problem is unsatisfiable. Why?
; unsat
```

ストリーム（または配列）上のシフト演算もエンコードすることができます：
```lisp
(set-option :smt.mbqi true)
;; f an g are "streams"
(declare-fun f (Int) Int)
(declare-fun g (Int) Int)

;; the segment [a, n + a] of stream f is equal to the segment [0, n] of stream g.
(declare-const n Int)
(declare-const a Int)
(assert (forall ((x Int)) (=> (and (<= 0 x) (<= x n))
                              (= (f (+ x a)) (g x)))))

;; adding some constraints to a
(assert (> a 10))
(assert (>= (f a) 2))
(assert (<= (g 3) (- 10)))

(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun a () Int
;     11)
;   (define-fun n () Int
;     0)
;   (define-fun f ((x!1 Int)) Int
;     2)
;   (define-fun g ((x!1 Int)) Int
;     (ite (= x!1 3) (- 10)
;       (f (+ 11 x!1))))
; )
```


### 量化されたビット ベクトル式
**量化されたビット ベクトル式**（QBVF）は、すべての変数のソートがビット ベクトルのソートである、大量のソート一階論理式です。QBVF の充足可能性問題は、QBVF はビット ベクトル定理モジュロを充足可能かを決定する問題と言えます。この問題は、すべてのユニバーサル（実存）量化子が、潜在的には指数関数的ではありますが、有限の大きさの合接（選言）に展開することができるため、決定可能です。QBVF における際立った特徴は、未解釈関数や述語記号のサポートです。このフラグメントの詳細については、論文 [Efficiently Solving Quantified Bit-Vector Formulas](http://research.microsoft.com/en-us/um/people/leonardo/fmcad10.pdf) に記載されています：
```lisp
(set-option :smt.mbqi true)
(define-sort Char () (_ BitVec 8))

(declare-fun f  (Char) Char)
(declare-fun f1 (Char) Char)
(declare-const a Char)

(assert (bvugt a #x00))
(assert (= (f1 (bvadd a #x01)) #x00))
(assert (forall ((x Char)) (or (= x (bvadd a #x01)) (= (f1 x) (f x)))))

(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun a () (_ BitVec 8)
;     #x02)
;   (define-fun f ((x!1 (_ BitVec 8))) (_ BitVec 8)
;     #x02)
;   (define-fun f1 ((x!1 (_ BitVec 8))) (_ BitVec 8)
;     (ite (= x!1 #x03) #x00
;       (f x!1)))
; )
```


### 条件付き（と疑似）マクロ
「マクロ」を定義する量化子もモデルファインダによって自動的に検出されます。次の例では、最初の 3 つの量化子が、例によって f を定義しています：
```lisp
(set-option :smt.mbqi true)
(declare-fun f (Int) Int)
(declare-fun p (Int) Bool)
(declare-fun p2 (Int) Bool)
(declare-const a Int)
(declare-const b Int)
(declare-const c Int)
(assert (forall ((x Int)) 
                (=> (not (p x)) (= (f x) (+ x 1)))))
(assert (forall ((x Int)) 
                (=> (and (p x) (not (p2 x))) (= (f x) x))))
(assert (forall ((x Int)) 
                (=> (p2 x) (= (f x) (- x 1)))))
(assert (p b))
(assert (p c))
(assert (p2 a))
(assert (> (f a) b))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun b () Int
;     0)
;   (define-fun c () Int
;     1236)
;   (define-fun a () Int
;     2)
;   (define-fun p ((x!1 Int)) Bool
;     true)
;   (define-fun p2 ((x!1 Int)) Bool
;     (ite (= x!1 2) true
;       false))
;   (define-fun f ((x!1 Int)) Int
;     (ite (= x!1 2) 1
;     (ite (= x!1 0) 0
;     (ite (= x!1 1236) 1236
;       (let ((a!1 (ite (or (not (p x!1)) (p2 x!1)) (+ 1 x!1) x!1)))
;         (ite (p2 x!1) (+ (- 1) x!1) a!1))))))
; )
```


### 私の式は、上記のフラグメントのいずれかではありません
あなたの式が、上記のフラグメントのいずれかでない場合でも、Z3 は、まだモデルを見つけることができるかもしれません。たとえば、以下の単純な例は、上記のフラグメントではありません：
```lisp
(set-option :smt.mbqi true)
(declare-fun n () Int)
(declare-fun a_1 () Int)
(declare-fun f (Int) Int)
(declare-fun g_1 (Int) Int)
(assert (> n 0))
(assert (forall ((i Int))
        (=> (and (<= 0 i) (<= i n))
            (and (= (f 0) 0)
                 (= (f 2) 2)
                 (<= 0 (f i))
                 (<= (f i) 2)
                 (=> (= (f i) 2) (= i n))
                 (=> (= (f i) 0)
                     (or (= (f (+ i 1)) 1) (= (f (+ i 1)) 2)))
                 (=> (= (f i) 1)
                     (or (= (f (+ i 1)) 1) (= (f (+ i 1)) 2)))
                 (= (g_1 0) 0)
                 (=> (= (f i) 0) (= (g_1 (+ i 1)) 0))
                 (=> (= (f i) 1) (= (g_1 (+ i 1)) (+ (g_1 i) 1)))
                 (=> (= (f i) 2)
                     (= (g_1 (+ i 1)) (g_1 i)))
                 (=> (= (f i) 1) (< (g_1 i) a_1))
                 (=> (= (f i) 2) 
                     (and (>= (g_1 i) a_1) (> (g_1 i) 2)))))))
(check-sat)
(get-model)

(echo "Property does not hold for n > 1")
(assert (> n 1))
(check-sat)

; Result ---
; sat
; (model 
;   (define-fun n () Int
;     1)
;   (define-fun a_1 () Int
;     1)
;   (define-fun k!2 ((x!1 Int)) Int
;     (ite (>= x!1 0) (ite (>= x!1 1) (ite (>= x!1 2) 2 1) 0) (- 1)))
;   (define-fun g_1!3 ((x!1 Int)) Int
;     (ite (= x!1 2) 1
;       0))
;   (define-fun g_1 ((x!1 Int)) Int
;     (g_1!3 (k!2 x!1)))
;   (define-fun f!4 ((x!1 Int)) Int
;     (ite (= x!1 2) 2
;     (ite (= x!1 1) 1
;       0)))
;   (define-fun f ((x!1 Int)) Int
;     (f!4 (k!2 x!1)))
; )
; Property does not hold for n > 1
; unsat
```

Z3 プリプロセッサは、モデルファインダの性能を向上させることができる多くのオプションを持っています。次の例では、`:macro-finder` は、前処理時にマクロを表す量化子を拡大するでしょう：
```lisp
(set-option :smt.mbqi true)
(set-option :smt.macro-finder true)

(declare-sort Action)
(declare-sort Role)
(declare-sort Permission)
(declare-sort Id)

(declare-fun Client () Role)  
(declare-fun FinAdmin () Role)
(declare-fun FinClerk () Role)
(declare-fun Manager () Role)
(declare-fun POAdmin () Role)
(declare-fun POClerk () Role)
(declare-fun action2int (Action) Int)
(declare-fun id1 () Id)
(declare-fun id2 () Id)
(declare-fun id2int (Id) Int)
(declare-fun id3 () Id)
(declare-fun id4 () Id)
(declare-fun id5 () Id)
(declare-fun id6 () Id)
(declare-fun id7 () Id)
(declare-fun p1 () Permission)
(declare-fun p2 () Permission)
(declare-fun p3 () Permission)
(declare-fun p4 () Permission)
(declare-fun p5 () Permission)
(declare-fun p6 () Permission)
(declare-fun permission2int (Permission) Int)
(declare-fun role2int (Role) Int)
(declare-fun role_level (Role) Int)
(declare-fun t1_receive () Action)
(declare-fun t2_invoke () Action)
(declare-fun t3_split () Action)
(declare-fun t4_join () Action)
(declare-fun t5_invoke () Action)
(declare-fun t6_invoke () Action)
(declare-fun t7_invokeO () Action)
(declare-fun t8_invokeI () Action)
(declare-fun t9_invoke () Action)
(declare-fun in_creator_ctrPay_0 () Int)
(declare-fun in_creator_ctrPay_1 () Int)
(declare-fun in_customer_crtPO_0 () Int)
(declare-fun in_customer_crtPO_1 () Int)
(declare-fun out_approverPOPayment_apprPay_0 () Int)
(declare-fun out_approverPOPayment_apprPay_1 () Int)
(declare-fun out_approverPO_apprPO_0 () Int)
(declare-fun out_approverPO_apprPO_1 () Int)
(declare-fun out_creator_ctrPay_0 () Int)
(declare-fun out_creator_ctrPay_1 () Int)
(declare-fun out_signerGRN_ctrsignGRN_0 () Int)
(declare-fun out_signerGRN_ctrsignGRN_1 () Int)
(declare-fun out_signerGRN_signGRN_0 () Int)
(declare-fun out_signerGRN_signGRN_1 () Int)
(declare-fun p10_final_0 () Int)
(declare-fun p10_final_1 () Int)
(declare-fun p11_final_0 () Int)
(declare-fun p11_final_1 () Int)
(declare-fun p1_final_0 () Int)
(declare-fun p1_final_1 () Int)
(declare-fun p2_final_0 () Int)
(declare-fun p2_final_1 () Int)
(declare-fun p3_running_0 () Int)
(declare-fun p3_running_1 () Int)
(declare-fun p4_final_0 () Int)
(declare-fun p4_final_1 () Int)
(declare-fun p5_final_0 () Int)
(declare-fun p5_final_1 () Int)
(declare-fun p6_initial_0 () Int)
(declare-fun p6_initial_1 () Int)
(declare-fun p7_final_0 () Int)
(declare-fun p7_final_1 () Int)
(declare-fun p8_initial_0 () Int)
(declare-fun p8_initial_1 () Int)
(declare-fun p9_initial_0 () Int)
(declare-fun p9_initial_1 () Int)


;PREDICATES

(declare-fun has_permission (Id Action) Bool)
(declare-fun permission (Permission Action) Bool)
(declare-fun role (Role) Bool)
(declare-fun role_le (Role Role) Bool)
(declare-fun role_permission_assign (Role Permission) Bool)
(declare-fun user (Id) Bool)
(declare-fun user_role_assign (Id Role) Bool)
(declare-fun can_exec_0 (Id Action) Bool)
(declare-fun can_exec_1 (Id Action) Bool)
(declare-fun executed_0 (Id Action) Bool) 
(declare-fun executed_1 (Id Action) Bool)
(declare-fun initial_pm_0 () Bool)
(declare-fun initial_wf_0 () Bool)
(declare-fun t1_receive_0_1 (Id) Bool)
(declare-fun t2_invoke_0_1 (Id) Bool)
(declare-fun t3_split_0_1 (Id) Bool)
(declare-fun t4_join_0_1 (Id) Bool)
(declare-fun t5_invoke_0_1 (Id) Bool)
(declare-fun t6_invoke_0_1 (Id) Bool)
(declare-fun t7_invokeO_0_1 (Id) Bool)
(declare-fun t8_invokeI_0_1 (Id) Bool)
(declare-fun t9_invoke_0_1 (Id) Bool)

(assert
(forall ((?U Action) (?V Action)) (implies (= (action2int ?U) (action2int ?V)) (= ?U ?V))))
 

;assumption 2
(assert
(forall ((?U Action)) (and (<= 1 (action2int ?U)) (<= (action2int ?U) 9))))
 

;assumption 3
(assert
(= (action2int t1_receive) 1))

;assumption 4
(assert
(= (action2int t2_invoke) 2))

;assumption 5
(assert
(= (action2int t3_split) 3))

;assumption 6
(assert
(= (action2int t4_join) 4))

;assumption 7
(assert
(= (action2int t5_invoke) 5))

;assumption 8
(assert
(= (action2int t6_invoke) 6))

;assumption 9
(assert
(= (action2int t7_invokeO) 7))

;assumption 10
(assert
(= (action2int t8_invokeI) 8))

;assumption 11
(assert
(= (action2int t9_invoke) 9))

;assumption 12
(assert
(forall ((?U Role) (?V Role)) (implies (= (role2int ?U) (role2int ?V)) (= ?U ?V))))
 

;assumption 13
(assert
(forall ((?U Role)) (and (<= 1 (role2int ?U)) (<= (role2int ?U) 6))))
 

;assumption 14
(assert
(= (role2int Manager) 1))

;assumption 15
(assert
(= (role2int FinAdmin) 2))

;assumption 16
(assert
(= (role2int FinClerk) 3))

;assumption 17
(assert
(= (role2int POAdmin) 4))

;assumption 18
(assert
(= (role2int POClerk) 5))

;assumption 19
(assert
(= (role2int Client) 6))

;assumption 20
(assert
(forall ((?U Permission) (?V Permission)) (implies (= (permission2int ?U) (permission2int ?V)) (= ?U ?V))))
 

;assumption 21
(assert
(forall ((?U Permission)) (and (<= 1 (permission2int ?U)) (<= (permission2int ?U) 6))))
 

;assumption 22
(assert
(= (permission2int p1) 1))

;assumption 23
(assert
(= (permission2int p2) 2))

;assumption 24
(assert
(= (permission2int p3) 3))

;assumption 25
(assert
(= (permission2int p4) 4))

;assumption 26
(assert
(= (permission2int p5) 5))

;assumption 27
(assert
(= (permission2int p6) 6))

;assumption 28
(assert
(forall ((?U Permission) (?V Action)) (iff (permission ?U ?V) (or (and (= ?U p1) (= ?V t2_invoke)) (or (and (= ?U p2) (= ?V t5_invoke)) (or (and (= ?U p3) (= ?V t6_invoke)) (or (and (= ?U p4) (or (= ?V t7_invokeO) (= ?V t8_invokeI))) (or (and (= ?U p5) (= ?V t9_invoke)) (and (= ?U p6) (= ?V t1_receive))))))))))
 

;assumption 29
(assert
(forall ((?U Id) (?V Role)) (iff (user_role_assign ?U ?V) (or (and (= ?U id7) (= ?V Manager)) (or (and (= ?U id1) (= ?V Manager)) (or (and (= ?U id2) (= ?V FinAdmin)) (or (and (= ?U id3) (= ?V FinClerk)) (or (and (= ?U id4) (= ?V POAdmin)) (or (and (= ?U id5) (= ?V POClerk)) (and (= ?U id6) (= ?V Client)))))))))))
 

;assumption 30
(assert
(forall ((?U Role) (?V Permission)) (iff (role_permission_assign ?U ?V) (or (and (= ?U POClerk) (= ?V p3)) (or (and (= ?U FinClerk) (= ?V p4)) (or (and (= ?U POAdmin) (or (= ?V p1) (= ?V p3))) (or (and (= ?U FinAdmin) (or (= ?V p5) (= ?V p4))) (or (and (= ?U Client) (or (= ?V p6) (= ?V p2))) (and (= ?U Manager) (or (= ?V p1) (or (= ?V p3) (or (= ?V p4) (= ?V p5)))))))))))))
 

;assumption 31
(assert
(forall ((?U Id) (?V Action)) (iff (has_permission ?U ?V) (or (and (user_role_assign ?U Manager) (and (role_permission_assign Manager p1) (permission p1 ?V))) (or (and (user_role_assign ?U Manager) (and (role_permission_assign Manager p2) (permission p2 ?V))) (or (and (user_role_assign ?U Manager) (and (role_permission_assign Manager p3) (permission p3 ?V))) (or (and (user_role_assign ?U Manager) (and (role_permission_assign Manager p4) (permission p4 ?V))) (or (and (user_role_assign ?U Manager) (and (role_permission_assign Manager p5) (permission p5 ?V))) (or (and (user_role_assign ?U Manager) (and (role_permission_assign Manager p6) (permission p6 ?V))) (or (and (user_role_assign ?U POClerk) (and (role_permission_assign POClerk p1) (permission p1 ?V))) (or (and (user_role_assign ?U POClerk) (and (role_permission_assign POClerk p2) (permission p2 ?V))) (or (and (user_role_assign ?U POClerk) (and (role_permission_assign POClerk p3) (permission p3 ?V))) (or (and (user_role_assign ?U POClerk) (and (role_permission_assign POClerk p4) (permission p4 ?V))) (or (and (user_role_assign ?U POClerk) (and (role_permission_assign POClerk p5) (permission p5 ?V))) (or (and (user_role_assign ?U POClerk) (and (role_permission_assign POClerk p6) (permission p6 ?V))) (or (and (user_role_assign ?U FinClerk) (and (role_permission_assign FinClerk p1) (permission p1 ?V))) (or (and (user_role_assign ?U FinClerk) (and (role_permission_assign FinClerk p2) (permission p2 ?V))) (or (and (user_role_assign ?U FinClerk) (and (role_permission_assign FinClerk p3) (permission p3 ?V))) (or (and (user_role_assign ?U FinClerk) (and (role_permission_assign FinClerk p4) (permission p4 ?V))) (or (and (user_role_assign ?U FinClerk) (and (role_permission_assign FinClerk p5) (permission p5 ?V))) (or (and (user_role_assign ?U FinClerk) (and (role_permission_assign FinClerk p6) (permission p6 ?V))) (or (and (user_role_assign ?U FinAdmin) (and (role_permission_assign FinAdmin p1) (permission p1 ?V))) (or (and (user_role_assign ?U FinAdmin) (and (role_permission_assign FinAdmin p2) (permission p2 ?V))) (or (and (user_role_assign ?U FinAdmin) (and (role_permission_assign FinAdmin p3) (permission p3 ?V))) (or (and (user_role_assign ?U FinAdmin) (and (role_permission_assign FinAdmin p4) (permission p4 ?V))) (or (and (user_role_assign ?U FinAdmin) (and (role_permission_assign FinAdmin p5) (permission p5 ?V))) (or (and (user_role_assign ?U FinAdmin) (and (role_permission_assign FinAdmin p6) (permission p6 ?V))) (or (and (user_role_assign ?U POAdmin) (and (role_permission_assign POAdmin p1) (permission p1 ?V))) (or (and (user_role_assign ?U POAdmin) (and (role_permission_assign POAdmin p2) (permission p2 ?V))) (or (and (user_role_assign ?U POAdmin) (and (role_permission_assign POAdmin p3) (permission p3 ?V))) (or (and (user_role_assign ?U POAdmin) (and (role_permission_assign POAdmin p4) (permission p4 ?V))) (or (and (user_role_assign ?U POAdmin) (and (role_permission_assign POAdmin p5) (permission p5 ?V))) (or (and (user_role_assign ?U POAdmin) (and (role_permission_assign POAdmin p6) (permission p6 ?V))) (or (and (user_role_assign ?U Client) (and (role_permission_assign Client p1) (permission p1 ?V))) (or (and (user_role_assign ?U Client) (and (role_permission_assign Client p2) (permission p2 ?V))) (or (and (user_role_assign ?U Client) (and (role_permission_assign Client p3) (permission p3 ?V))) (or (and (user_role_assign ?U Client) (and (role_permission_assign Client p4) (permission p4 ?V))) (or (and (user_role_assign ?U Client) (and (role_permission_assign Client p5) (permission p5 ?V))) (and (user_role_assign ?U Client) (and (role_permission_assign Client p6) (permission p6 ?V)))))))))))))))))))))))))))))))))))))))))
 

;assumption 32
(assert
(forall ((?U Role) (?V Role)) (iff (role_le ?U ?V) (< (role_level ?U) (role_level ?V)))))
 

;assumption 33
(assert
(= (role_level Manager) 3))

;assumption 34
(assert
(= (role_level FinAdmin) 2))

;assumption 35
(assert
(= (role_level FinClerk) 1))

;assumption 36
(assert
(= (role_level POAdmin) 2))

;assumption 37
(assert
(= (role_level POClerk) 1))

;assumption 38
(assert
(= (role_level Client) 0))

;assumption 39
(assert
(forall ((?U Id) (?V Id)) (implies (= (id2int ?U) (id2int ?V)) (= ?U ?V))))
 

;assumption 40
(assert
(forall ((?U Id)) (and (<= 1 (id2int ?U)) (<= (id2int ?U) 7))))
 

;assumption 41
(assert
(= (id2int id1) 1))

;assumption 42
(assert
(= (id2int id2) 2))

;assumption 43
(assert
(= (id2int id3) 3))

;assumption 44
(assert
(= (id2int id4) 4))

;assumption 45
(assert
(= (id2int id5) 5))

;assumption 46
(assert
(= (id2int id6) 6))

;assumption 47
(assert
(= (id2int id7) 7))

;assumption 48
(assert
(iff initial_wf_0 (and (= p1_final_0 0) (and (= p2_final_0 0) (and (= p3_running_0 0) (and (= p4_final_0 0) (and (= p5_final_0 0) (and (= p6_initial_0 0) (and (= p7_final_0 0) (and (= p8_initial_0 0) (and (= p9_initial_0 1) (and (= p10_final_0 0) (and (= p11_final_0 0) (and (= in_customer_crtPO_0 1) (and (= in_creator_ctrPay_0 1) (and (= out_approverPO_apprPO_0 0) (and (= out_approverPOPayment_apprPay_0 0) (and (= out_creator_ctrPay_0 0) (and (= out_signerGRN_ctrsignGRN_0 0) (= out_signerGRN_signGRN_0 0))))))))))))))))))))

;assumption 49
(assert
(iff initial_pm_0 (forall ((?U Id) (?V Action)) (iff (executed_0 ?U ?V) false))
 ))

;assumption 50
(assert
(forall ((?U Id) (?V Action)) (iff (can_exec_0 ?U ?V) (or (and (= ?V t5_invoke) (and (has_permission ?U t5_invoke) (or (and (not (= ?U id1)) (executed_0 id1 t2_invoke)) (or (and (not (= ?U id2)) (executed_0 id2 t2_invoke)) (or (and (not (= ?U id3)) (executed_0 id3 t2_invoke)) (or (and (not (= ?U id4)) (executed_0 id4 t2_invoke)) (or (and (not (= ?U id5)) (executed_0 id5 t2_invoke)) (or (and (not (= ?U id6)) (executed_0 id6 t2_invoke)) (and (not (= ?U id7)) (executed_0 id7 t2_invoke)))))))))) (or (and (= ?V t6_invoke) (and (and (has_permission ?U t6_invoke) (or (and (not (= ?U id1)) (executed_0 id1 t2_invoke)) (or (and (not (= ?U id2)) (executed_0 id2 t2_invoke)) (or (and (not (= ?U id3)) (executed_0 id3 t2_invoke)) (or (and (not (= ?U id4)) (executed_0 id4 t2_invoke)) (or (and (not (= ?U id5)) (executed_0 id5 t2_invoke)) (or (and (not (= ?U id6)) (executed_0 id6 t2_invoke)) (and (not (= ?U id7)) (executed_0 id7 t2_invoke))))))))) (and (has_permission ?U t6_invoke) (or (and (not (= ?U id1)) (executed_0 id1 t5_invoke)) (or (and (not (= ?U id2)) (executed_0 id2 t5_invoke)) (or (and (not (= ?U id3)) (executed_0 id3 t5_invoke)) (or (and (not (= ?U id4)) (executed_0 id4 t5_invoke)) (or (and (not (= ?U id5)) (executed_0 id5 t5_invoke)) (or (and (not (= ?U id6)) (executed_0 id6 t5_invoke)) (and (not (= ?U id7)) (executed_0 id7 t5_invoke))))))))))) (or (and (= ?V t9_invoke) (and (has_permission ?U t9_invoke) (exists ((?W Role))  (and (user_role_assign ?U ?W) (and (or (and (user_role_assign id1 Manager) (and (role_le Manager ?W) (executed_0 id1 t7_invokeO))) (or (and (user_role_assign id2 Manager) (and (role_le Manager ?W) (executed_0 id2 t7_invokeO))) (or (and (user_role_assign id3 Manager) (and (role_le Manager ?W) (executed_0 id3 t7_invokeO))) (or (and (user_role_assign id4 Manager) (and (role_le Manager ?W) (executed_0 id4 t7_invokeO))) (or (and (user_role_assign id5 Manager) (and (role_le Manager ?W) (executed_0 id5 t7_invokeO))) (or (and (user_role_assign id6 Manager) (and (role_le Manager ?W) (executed_0 id6 t7_invokeO))) (or (and (user_role_assign id7 Manager) (and (role_le Manager ?W) (executed_0 id7 t7_invokeO))) (or (and (user_role_assign id1 POClerk) (and (role_le POClerk ?W) (executed_0 id1 t7_invokeO))) (or (and (user_role_assign id2 POClerk) (and (role_le POClerk ?W) (executed_0 id2 t7_invokeO))) (or (and (user_role_assign id3 POClerk) (and (role_le POClerk ?W) (executed_0 id3 t7_invokeO))) (or (and (user_role_assign id4 POClerk) (and (role_le POClerk ?W) (executed_0 id4 t7_invokeO))) (or (and (user_role_assign id5 POClerk) (and (role_le POClerk ?W) (executed_0 id5 t7_invokeO))) (or (and (user_role_assign id6 POClerk) (and (role_le POClerk ?W) (executed_0 id6 t7_invokeO))) (or (and (user_role_assign id7 POClerk) (and (role_le POClerk ?W) (executed_0 id7 t7_invokeO))) (or (and (user_role_assign id1 FinClerk) (and (role_le FinClerk ?W) (executed_0 id1 t7_invokeO))) (or (and (user_role_assign id2 FinClerk) (and (role_le FinClerk ?W) (executed_0 id2 t7_invokeO))) (or (and (user_role_assign id3 FinClerk) (and (role_le FinClerk ?W) (executed_0 id3 t7_invokeO))) (or (and (user_role_assign id4 FinClerk) (and (role_le FinClerk ?W) (executed_0 id4 t7_invokeO))) (or (and (user_role_assign id5 FinClerk) (and (role_le FinClerk ?W) (executed_0 id5 t7_invokeO))) (or (and (user_role_assign id6 FinClerk) (and (role_le FinClerk ?W) (executed_0 id6 t7_invokeO))) (or (and (user_role_assign id7 FinClerk) (and (role_le FinClerk ?W) (executed_0 id7 t7_invokeO))) (or (and (user_role_assign id1 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id1 t7_invokeO))) (or (and (user_role_assign id2 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id2 t7_invokeO))) (or (and (user_role_assign id3 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id3 t7_invokeO))) (or (and (user_role_assign id4 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id4 t7_invokeO))) (or (and (user_role_assign id5 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id5 t7_invokeO))) (or (and (user_role_assign id6 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id6 t7_invokeO))) (or (and (user_role_assign id7 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id7 t7_invokeO))) (or (and (user_role_assign id1 POAdmin) (and (role_le POAdmin ?W) (executed_0 id1 t7_invokeO))) (or (and (user_role_assign id2 POAdmin) (and (role_le POAdmin ?W) (executed_0 id2 t7_invokeO))) (or (and (user_role_assign id3 POAdmin) (and (role_le POAdmin ?W) (executed_0 id3 t7_invokeO))) (or (and (user_role_assign id4 POAdmin) (and (role_le POAdmin ?W) (executed_0 id4 t7_invokeO))) (or (and (user_role_assign id5 POAdmin) (and (role_le POAdmin ?W) (executed_0 id5 t7_invokeO))) (or (and (user_role_assign id6 POAdmin) (and (role_le POAdmin ?W) (executed_0 id6 t7_invokeO))) (or (and (user_role_assign id7 POAdmin) (and (role_le POAdmin ?W) (executed_0 id7 t7_invokeO))) (or (and (user_role_assign id1 Client) (and (role_le Client ?W) (executed_0 id1 t7_invokeO))) (or (and (user_role_assign id2 Client) (and (role_le Client ?W) (executed_0 id2 t7_invokeO))) (or (and (user_role_assign id3 Client) (and (role_le Client ?W) (executed_0 id3 t7_invokeO))) (or (and (user_role_assign id4 Client) (and (role_le Client ?W) (executed_0 id4 t7_invokeO))) (or (and (user_role_assign id5 Client) (and (role_le Client ?W) (executed_0 id5 t7_invokeO))) (or (and (user_role_assign id6 Client) (and (role_le Client ?W) (executed_0 id6 t7_invokeO))) (and (user_role_assign id7 Client) (and (role_le Client ?W) (executed_0 id7 t7_invokeO)))))))))))))))))))))))))))))))))))))))))))) (or (and (user_role_assign id1 Manager) (and (role_le Manager ?W) (executed_0 id1 t8_invokeI))) (or (and (user_role_assign id2 Manager) (and (role_le Manager ?W) (executed_0 id2 t8_invokeI))) (or (and (user_role_assign id3 Manager) (and (role_le Manager ?W) (executed_0 id3 t8_invokeI))) (or (and (user_role_assign id4 Manager) (and (role_le Manager ?W) (executed_0 id4 t8_invokeI))) (or (and (user_role_assign id5 Manager) (and (role_le Manager ?W) (executed_0 id5 t8_invokeI))) (or (and (user_role_assign id6 Manager) (and (role_le Manager ?W) (executed_0 id6 t8_invokeI))) (or (and (user_role_assign id7 Manager) (and (role_le Manager ?W) (executed_0 id7 t8_invokeI))) (or (and (user_role_assign id1 POClerk) (and (role_le POClerk ?W) (executed_0 id1 t8_invokeI))) (or (and (user_role_assign id2 POClerk) (and (role_le POClerk ?W) (executed_0 id2 t8_invokeI))) (or (and (user_role_assign id3 POClerk) (and (role_le POClerk ?W) (executed_0 id3 t8_invokeI))) (or (and (user_role_assign id4 POClerk) (and (role_le POClerk ?W) (executed_0 id4 t8_invokeI))) (or (and (user_role_assign id5 POClerk) (and (role_le POClerk ?W) (executed_0 id5 t8_invokeI))) (or (and (user_role_assign id6 POClerk) (and (role_le POClerk ?W) (executed_0 id6 t8_invokeI))) (or (and (user_role_assign id7 POClerk) (and (role_le POClerk ?W) (executed_0 id7 t8_invokeI))) (or (and (user_role_assign id1 FinClerk) (and (role_le FinClerk ?W) (executed_0 id1 t8_invokeI))) (or (and (user_role_assign id2 FinClerk) (and (role_le FinClerk ?W) (executed_0 id2 t8_invokeI))) (or (and (user_role_assign id3 FinClerk) (and (role_le FinClerk ?W) (executed_0 id3 t8_invokeI))) (or (and (user_role_assign id4 FinClerk) (and (role_le FinClerk ?W) (executed_0 id4 t8_invokeI))) (or (and (user_role_assign id5 FinClerk) (and (role_le FinClerk ?W) (executed_0 id5 t8_invokeI))) (or (and (user_role_assign id6 FinClerk) (and (role_le FinClerk ?W) (executed_0 id6 t8_invokeI))) (or (and (user_role_assign id7 FinClerk) (and (role_le FinClerk ?W) (executed_0 id7 t8_invokeI))) (or (and (user_role_assign id1 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id1 t8_invokeI))) (or (and (user_role_assign id2 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id2 t8_invokeI))) (or (and (user_role_assign id3 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id3 t8_invokeI))) (or (and (user_role_assign id4 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id4 t8_invokeI))) (or (and (user_role_assign id5 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id5 t8_invokeI))) (or (and (user_role_assign id6 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id6 t8_invokeI))) (or (and (user_role_assign id7 FinAdmin) (and (role_le FinAdmin ?W) (executed_0 id7 t8_invokeI))) (or (and (user_role_assign id1 POAdmin) (and (role_le POAdmin ?W) (executed_0 id1 t8_invokeI))) (or (and (user_role_assign id2 POAdmin) (and (role_le POAdmin ?W) (executed_0 id2 t8_invokeI))) (or (and (user_role_assign id3 POAdmin) (and (role_le POAdmin ?W) (executed_0 id3 t8_invokeI))) (or (and (user_role_assign id4 POAdmin) (and (role_le POAdmin ?W) (executed_0 id4 t8_invokeI))) (or (and (user_role_assign id5 POAdmin) (and (role_le POAdmin ?W) (executed_0 id5 t8_invokeI))) (or (and (user_role_assign id6 POAdmin) (and (role_le POAdmin ?W) (executed_0 id6 t8_invokeI))) (or (and (user_role_assign id7 POAdmin) (and (role_le POAdmin ?W) (executed_0 id7 t8_invokeI))) (or (and (user_role_assign id1 Client) (and (role_le Client ?W) (executed_0 id1 t8_invokeI))) (or (and (user_role_assign id2 Client) (and (role_le Client ?W) (executed_0 id2 t8_invokeI))) (or (and (user_role_assign id3 Client) (and (role_le Client ?W) (executed_0 id3 t8_invokeI))) (or (and (user_role_assign id4 Client) (and (role_le Client ?W) (executed_0 id4 t8_invokeI))) (or (and (user_role_assign id5 Client) (and (role_le Client ?W) (executed_0 id5 t8_invokeI))) (or (and (user_role_assign id6 Client) (and (role_le Client ?W) (executed_0 id6 t8_invokeI))) (and (user_role_assign id7 Client) (and (role_le Client ?W) (executed_0 id7 t8_invokeI))))))))))))))))))))))))))))))))))))))))))))) )) )) (or (and (= ?V t1_receive) (has_permission ?U t1_receive)) (or (and (= ?V t2_invoke) (has_permission ?U t2_invoke)) (or (and (= ?V t7_invokeO) (has_permission ?U t7_invokeO)) (and (= ?V t8_invokeI) (has_permission ?U t8_invokeI)))))))))))
 

;assumption 51
(assert
(forall ((?U Id) (?V Action)) (iff (can_exec_1 ?U ?V) (or (and (= ?V t5_invoke) (and (has_permission ?U t5_invoke) (or (and (not (= ?U id1)) (executed_1 id1 t2_invoke)) (or (and (not (= ?U id2)) (executed_1 id2 t2_invoke)) (or (and (not (= ?U id3)) (executed_1 id3 t2_invoke)) (or (and (not (= ?U id4)) (executed_1 id4 t2_invoke)) (or (and (not (= ?U id5)) (executed_1 id5 t2_invoke)) (or (and (not (= ?U id6)) (executed_1 id6 t2_invoke)) (and (not (= ?U id7)) (executed_1 id7 t2_invoke)))))))))) (or (and (= ?V t6_invoke) (and (and (has_permission ?U t6_invoke) (or (and (not (= ?U id1)) (executed_1 id1 t2_invoke)) (or (and (not (= ?U id2)) (executed_1 id2 t2_invoke)) (or (and (not (= ?U id3)) (executed_1 id3 t2_invoke)) (or (and (not (= ?U id4)) (executed_1 id4 t2_invoke)) (or (and (not (= ?U id5)) (executed_1 id5 t2_invoke)) (or (and (not (= ?U id6)) (executed_1 id6 t2_invoke)) (and (not (= ?U id7)) (executed_1 id7 t2_invoke))))))))) (and (has_permission ?U t6_invoke) (or (and (not (= ?U id1)) (executed_1 id1 t5_invoke)) (or (and (not (= ?U id2)) (executed_1 id2 t5_invoke)) (or (and (not (= ?U id3)) (executed_1 id3 t5_invoke)) (or (and (not (= ?U id4)) (executed_1 id4 t5_invoke)) (or (and (not (= ?U id5)) (executed_1 id5 t5_invoke)) (or (and (not (= ?U id6)) (executed_1 id6 t5_invoke)) (and (not (= ?U id7)) (executed_1 id7 t5_invoke))))))))))) (or (and (= ?V t9_invoke) (and (has_permission ?U t9_invoke) (exists ((?W Role))  (and (user_role_assign ?U ?W) (and (or (and (user_role_assign id1 Manager) (and (role_le Manager ?W) (executed_1 id1 t7_invokeO))) (or (and (user_role_assign id2 Manager) (and (role_le Manager ?W) (executed_1 id2 t7_invokeO))) (or (and (user_role_assign id3 Manager) (and (role_le Manager ?W) (executed_1 id3 t7_invokeO))) (or (and (user_role_assign id4 Manager) (and (role_le Manager ?W) (executed_1 id4 t7_invokeO))) (or (and (user_role_assign id5 Manager) (and (role_le Manager ?W) (executed_1 id5 t7_invokeO))) (or (and (user_role_assign id6 Manager) (and (role_le Manager ?W) (executed_1 id6 t7_invokeO))) (or (and (user_role_assign id7 Manager) (and (role_le Manager ?W) (executed_1 id7 t7_invokeO))) (or (and (user_role_assign id1 POClerk) (and (role_le POClerk ?W) (executed_1 id1 t7_invokeO))) (or (and (user_role_assign id2 POClerk) (and (role_le POClerk ?W) (executed_1 id2 t7_invokeO))) (or (and (user_role_assign id3 POClerk) (and (role_le POClerk ?W) (executed_1 id3 t7_invokeO))) (or (and (user_role_assign id4 POClerk) (and (role_le POClerk ?W) (executed_1 id4 t7_invokeO))) (or (and (user_role_assign id5 POClerk) (and (role_le POClerk ?W) (executed_1 id5 t7_invokeO))) (or (and (user_role_assign id6 POClerk) (and (role_le POClerk ?W) (executed_1 id6 t7_invokeO))) (or (and (user_role_assign id7 POClerk) (and (role_le POClerk ?W) (executed_1 id7 t7_invokeO))) (or (and (user_role_assign id1 FinClerk) (and (role_le FinClerk ?W) (executed_1 id1 t7_invokeO))) (or (and (user_role_assign id2 FinClerk) (and (role_le FinClerk ?W) (executed_1 id2 t7_invokeO))) (or (and (user_role_assign id3 FinClerk) (and (role_le FinClerk ?W) (executed_1 id3 t7_invokeO))) (or (and (user_role_assign id4 FinClerk) (and (role_le FinClerk ?W) (executed_1 id4 t7_invokeO))) (or (and (user_role_assign id5 FinClerk) (and (role_le FinClerk ?W) (executed_1 id5 t7_invokeO))) (or (and (user_role_assign id6 FinClerk) (and (role_le FinClerk ?W) (executed_1 id6 t7_invokeO))) (or (and (user_role_assign id7 FinClerk) (and (role_le FinClerk ?W) (executed_1 id7 t7_invokeO))) (or (and (user_role_assign id1 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id1 t7_invokeO))) (or (and (user_role_assign id2 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id2 t7_invokeO))) (or (and (user_role_assign id3 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id3 t7_invokeO))) (or (and (user_role_assign id4 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id4 t7_invokeO))) (or (and (user_role_assign id5 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id5 t7_invokeO))) (or (and (user_role_assign id6 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id6 t7_invokeO))) (or (and (user_role_assign id7 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id7 t7_invokeO))) (or (and (user_role_assign id1 POAdmin) (and (role_le POAdmin ?W) (executed_1 id1 t7_invokeO))) (or (and (user_role_assign id2 POAdmin) (and (role_le POAdmin ?W) (executed_1 id2 t7_invokeO))) (or (and (user_role_assign id3 POAdmin) (and (role_le POAdmin ?W) (executed_1 id3 t7_invokeO))) (or (and (user_role_assign id4 POAdmin) (and (role_le POAdmin ?W) (executed_1 id4 t7_invokeO))) (or (and (user_role_assign id5 POAdmin) (and (role_le POAdmin ?W) (executed_1 id5 t7_invokeO))) (or (and (user_role_assign id6 POAdmin) (and (role_le POAdmin ?W) (executed_1 id6 t7_invokeO))) (or (and (user_role_assign id7 POAdmin) (and (role_le POAdmin ?W) (executed_1 id7 t7_invokeO))) (or (and (user_role_assign id1 Client) (and (role_le Client ?W) (executed_1 id1 t7_invokeO))) (or (and (user_role_assign id2 Client) (and (role_le Client ?W) (executed_1 id2 t7_invokeO))) (or (and (user_role_assign id3 Client) (and (role_le Client ?W) (executed_1 id3 t7_invokeO))) (or (and (user_role_assign id4 Client) (and (role_le Client ?W) (executed_1 id4 t7_invokeO))) (or (and (user_role_assign id5 Client) (and (role_le Client ?W) (executed_1 id5 t7_invokeO))) (or (and (user_role_assign id6 Client) (and (role_le Client ?W) (executed_1 id6 t7_invokeO))) (and (user_role_assign id7 Client) (and (role_le Client ?W) (executed_1 id7 t7_invokeO)))))))))))))))))))))))))))))))))))))))))))) (or (and (user_role_assign id1 Manager) (and (role_le Manager ?W) (executed_1 id1 t8_invokeI))) (or (and (user_role_assign id2 Manager) (and (role_le Manager ?W) (executed_1 id2 t8_invokeI))) (or (and (user_role_assign id3 Manager) (and (role_le Manager ?W) (executed_1 id3 t8_invokeI))) (or (and (user_role_assign id4 Manager) (and (role_le Manager ?W) (executed_1 id4 t8_invokeI))) (or (and (user_role_assign id5 Manager) (and (role_le Manager ?W) (executed_1 id5 t8_invokeI))) (or (and (user_role_assign id6 Manager) (and (role_le Manager ?W) (executed_1 id6 t8_invokeI))) (or (and (user_role_assign id7 Manager) (and (role_le Manager ?W) (executed_1 id7 t8_invokeI))) (or (and (user_role_assign id1 POClerk) (and (role_le POClerk ?W) (executed_1 id1 t8_invokeI))) (or (and (user_role_assign id2 POClerk) (and (role_le POClerk ?W) (executed_1 id2 t8_invokeI))) (or (and (user_role_assign id3 POClerk) (and (role_le POClerk ?W) (executed_1 id3 t8_invokeI))) (or (and (user_role_assign id4 POClerk) (and (role_le POClerk ?W) (executed_1 id4 t8_invokeI))) (or (and (user_role_assign id5 POClerk) (and (role_le POClerk ?W) (executed_1 id5 t8_invokeI))) (or (and (user_role_assign id6 POClerk) (and (role_le POClerk ?W) (executed_1 id6 t8_invokeI))) (or (and (user_role_assign id7 POClerk) (and (role_le POClerk ?W) (executed_1 id7 t8_invokeI))) (or (and (user_role_assign id1 FinClerk) (and (role_le FinClerk ?W) (executed_1 id1 t8_invokeI))) (or (and (user_role_assign id2 FinClerk) (and (role_le FinClerk ?W) (executed_1 id2 t8_invokeI))) (or (and (user_role_assign id3 FinClerk) (and (role_le FinClerk ?W) (executed_1 id3 t8_invokeI))) (or (and (user_role_assign id4 FinClerk) (and (role_le FinClerk ?W) (executed_1 id4 t8_invokeI))) (or (and (user_role_assign id5 FinClerk) (and (role_le FinClerk ?W) (executed_1 id5 t8_invokeI))) (or (and (user_role_assign id6 FinClerk) (and (role_le FinClerk ?W) (executed_1 id6 t8_invokeI))) (or (and (user_role_assign id7 FinClerk) (and (role_le FinClerk ?W) (executed_1 id7 t8_invokeI))) (or (and (user_role_assign id1 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id1 t8_invokeI))) (or (and (user_role_assign id2 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id2 t8_invokeI))) (or (and (user_role_assign id3 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id3 t8_invokeI))) (or (and (user_role_assign id4 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id4 t8_invokeI))) (or (and (user_role_assign id5 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id5 t8_invokeI))) (or (and (user_role_assign id6 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id6 t8_invokeI))) (or (and (user_role_assign id7 FinAdmin) (and (role_le FinAdmin ?W) (executed_1 id7 t8_invokeI))) (or (and (user_role_assign id1 POAdmin) (and (role_le POAdmin ?W) (executed_1 id1 t8_invokeI))) (or (and (user_role_assign id2 POAdmin) (and (role_le POAdmin ?W) (executed_1 id2 t8_invokeI))) (or (and (user_role_assign id3 POAdmin) (and (role_le POAdmin ?W) (executed_1 id3 t8_invokeI))) (or (and (user_role_assign id4 POAdmin) (and (role_le POAdmin ?W) (executed_1 id4 t8_invokeI))) (or (and (user_role_assign id5 POAdmin) (and (role_le POAdmin ?W) (executed_1 id5 t8_invokeI))) (or (and (user_role_assign id6 POAdmin) (and (role_le POAdmin ?W) (executed_1 id6 t8_invokeI))) (or (and (user_role_assign id7 POAdmin) (and (role_le POAdmin ?W) (executed_1 id7 t8_invokeI))) (or (and (user_role_assign id1 Client) (and (role_le Client ?W) (executed_1 id1 t8_invokeI))) (or (and (user_role_assign id2 Client) (and (role_le Client ?W) (executed_1 id2 t8_invokeI))) (or (and (user_role_assign id3 Client) (and (role_le Client ?W) (executed_1 id3 t8_invokeI))) (or (and (user_role_assign id4 Client) (and (role_le Client ?W) (executed_1 id4 t8_invokeI))) (or (and (user_role_assign id5 Client) (and (role_le Client ?W) (executed_1 id5 t8_invokeI))) (or (and (user_role_assign id6 Client) (and (role_le Client ?W) (executed_1 id6 t8_invokeI))) (and (user_role_assign id7 Client) (and (role_le Client ?W) (executed_1 id7 t8_invokeI))))))))))))))))))))))))))))))))))))))))))))) )) )) (or (and (= ?V t1_receive) (has_permission ?U t1_receive)) (or (and (= ?V t2_invoke) (has_permission ?U t2_invoke)) (or (and (= ?V t7_invokeO) (has_permission ?U t7_invokeO)) (and (= ?V t8_invokeI) (has_permission ?U t8_invokeI)))))))))))
 

;assumption 52
(assert
(forall ((?U Id)) (iff (t1_receive_0_1 ?U)
   (and (and (can_exec_0 ?U t1_receive) (and (<= 1 in_customer_crtPO_0) (<= 1 p9_initial_0)))
  (and (and (= p1_final_1 p1_final_0) (and (= p2_final_1 p2_final_0) (and (= p3_running_1 p3_running_0) (and (= p4_final_1 p4_final_0) (and (= p5_final_1 p5_final_0) (and (= p6_initial_1 p6_initial_0) (and (= p7_final_1 p7_final_0) (and (= p8_initial_1 p8_initial_0) (and (= p9_initial_1 (+ (~ 1) p9_initial_0)) (and (= p10_final_1 (+ 1 p10_final_0)) (and (= p11_final_1 p11_final_0) (and (= in_customer_crtPO_1 (+ (~ 1) in_customer_crtPO_0)) (and (= in_creator_ctrPay_1 in_creator_ctrPay_0) (and (= out_creator_ctrPay_1 out_creator_ctrPay_0) (and (= out_approverPOPayment_apprPay_1 out_approverPOPayment_apprPay_0) (and (= out_approverPO_apprPO_1 out_approverPO_apprPO_0) (and (= out_signerGRN_signGRN_1 out_signerGRN_signGRN_0) (and (= out_signerGRN_ctrsignGRN_1 out_signerGRN_ctrsignGRN_0) true))))))))))))))))))
  (forall ((?V Id) (?W Action)) (iff (executed_1 ?V ?W) (or (and (= ?V ?U) (= ?W t1_receive)) (executed_0 ?V ?W))))
  )
  )
   )))
 

;assumption 53
(assert 
 (not (and initial_wf_0 (and initial_pm_0 (t1_receive_0_1 id6))))
 )

(set-info :status sat)
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   ;; universe for Action:
;   ;;   Action!val!2 Action!val!3 Action!val!1 Action!val!4 Action!val!0 Action!val!6 Action!val!5 Action!val!7 Action!val!8 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun Action!val!2 () Action)
;   (declare-fun Action!val!3 () Action)
;   (declare-fun Action!val!1 () Action)
;   (declare-fun Action!val!4 () Action)
;   (declare-fun Action!val!0 () Action)
;   (declare-fun Action!val!6 () Action)
;   (declare-fun Action!val!5 () Action)
;   (declare-fun Action!val!7 () Action)
;   (declare-fun Action!val!8 () Action)
;   ;; cardinality constraint:
;   (forall ((x Action))
;           (or (= x Action!val!2)
;               (= x Action!val!3)
;               (= x Action!val!1)
;               (= x Action!val!4)
;               (= x Action!val!0)
;               (= x Action!val!6)
;               (= x Action!val!5)
;               (= x Action!val!7)
;               (= x Action!val!8)))
;   ;; -----------
;   ;; universe for Role:
;   ;;   Role!val!2 Role!val!4 Role!val!0 Role!val!1 Role!val!3 Role!val!5 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun Role!val!2 () Role)
;   (declare-fun Role!val!4 () Role)
;   (declare-fun Role!val!0 () Role)
;   (declare-fun Role!val!1 () Role)
;   (declare-fun Role!val!3 () Role)
;   (declare-fun Role!val!5 () Role)
;   ;; cardinality constraint:
;   (forall ((x Role))
;           (or (= x Role!val!2)
;               (= x Role!val!4)
;               (= x Role!val!0)
;               (= x Role!val!1)
;               (= x Role!val!3)
;               (= x Role!val!5)))
;   ;; -----------
;   ;; universe for Permission:
;   ;;   Permission!val!4 Permission!val!5 Permission!val!0 Permission!val!2 Permission!val!1 Permission!val!3 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun Permission!val!4 () Permission)
;   (declare-fun Permission!val!5 () Permission)
;   (declare-fun Permission!val!0 () Permission)
;   (declare-fun Permission!val!2 () Permission)
;   (declare-fun Permission!val!1 () Permission)
;   (declare-fun Permission!val!3 () Permission)
;   ;; cardinality constraint:
;   (forall ((x Permission))
;           (or (= x Permission!val!4)
;               (= x Permission!val!5)
;               (= x Permission!val!0)
;               (= x Permission!val!2)
;               (= x Permission!val!1)
;               (= x Permission!val!3)))
;   ;; -----------
;   ;; universe for Id:
;   ;;   Id!val!5 Id!val!4 Id!val!0 Id!val!2 Id!val!1 Id!val!3 Id!val!6 
;   ;; -----------
;   ;; definitions for universe elements:
;   (declare-fun Id!val!5 () Id)
;   (declare-fun Id!val!4 () Id)
;   (declare-fun Id!val!0 () Id)
;   (declare-fun Id!val!2 () Id)
;   (declare-fun Id!val!1 () Id)
;   (declare-fun Id!val!3 () Id)
;   (declare-fun Id!val!6 () Id)
;   ;; cardinality constraint:
;   (forall ((x Id))
;           (or (= x Id!val!5)
;               (= x Id!val!4)
;               (= x Id!val!0)
;               (= x Id!val!2)
;               (= x Id!val!1)
;               (= x Id!val!3)
;               (= x Id!val!6)))
;   ;; -----------
;   (define-fun ?V!0 () Action
;     Action!val!2)
;   (define-fun in_creator_ctrPay_0 () Int
;     5)
;   (define-fun in_customer_crtPO_1 () Int
;     5)
;   (define-fun out_signerGRN_ctrsignGRN_1 () Int
;     5)
;   (define-fun id4 () Id
;     Id!val!3)
;   (define-fun id2 () Id
;     Id!val!1)
;   (define-fun id6 () Id
;     Id!val!5)
;   (define-fun Client () Role
;     Role!val!5)
;   (define-fun p8_initial_0 () Int
;     5)
;   (define-fun p8_initial_1 () Int
;     5)
;   (define-fun out_approverPOPayment_apprPay_1 () Int
;     5)
;   (define-fun in_creator_ctrPay_1 () Int
;     5)
;   (define-fun p2 () Permission
;     Permission!val!1)
;   (define-fun p11_final_0 () Int
;     5)
;   (define-fun p3_running_1 () Int
;     5)
;   (define-fun out_creator_ctrPay_1 () Int
;     5)
;   (define-fun p5 () Permission
;     Permission!val!4)
;   (define-fun p10_final_0 () Int
;     5)
;   (define-fun t1_receive () Action
;     Action!val!0)
;   (define-fun out_signerGRN_signGRN_0 () Int
;     5)
;   (define-fun initial_pm_0 () Bool
;     false)
;   (define-fun p1 () Permission
;     Permission!val!0)
;   (define-fun p9_initial_1 () Int
;     5)
;   (define-fun p5_final_1 () Int
;     5)
;   (define-fun p4_final_0 () Int
;     5)
;   (define-fun p11_final_1 () Int
;     5)
;   (define-fun p6 () Permission
;     Permission!val!5)
;   (define-fun initial_wf_0 () Bool
;     false)
;   (define-fun POAdmin () Role
;     Role!val!3)
;   (define-fun ?U!1 () Id
;     Id!val!5)
;   (define-fun out_signerGRN_ctrsignGRN_0 () Int
;     5)
;   (define-fun p4 () Permission
;     Permission!val!3)
;   (define-fun out_approverPOPayment_apprPay_0 () Int
;     5)
;   (define-fun in_customer_crtPO_0 () Int
;     0)
;   (define-fun out_approverPO_apprPO_0 () Int
;     5)
;   (define-fun p1_final_1 () Int
;     5)
;   (define-fun t8_invokeI () Action
;     Action!val!7)
;   (define-fun p6_initial_0 () Int
;     5)
;   (define-fun FinAdmin () Role
;     Role!val!1)
;   (define-fun t4_join () Action
;     Action!val!3)
;   (define-fun p3 () Permission
;     Permission!val!2)
;   (define-fun p1_final_0 () Int
;     5)
;   (define-fun POClerk () Role
;     Role!val!4)
;   (define-fun t2_invoke () Action
;     Action!val!1)
;   (define-fun p2_final_0 () Int
;     5)
;   (define-fun out_approverPO_apprPO_1 () Int
;     5)
;   (define-fun t5_invoke () Action
;     Action!val!4)
;   (define-fun p10_final_1 () Int
;     5)
;   (define-fun p3_running_0 () Int
;     5)
;   (define-fun Manager () Role
;     Role!val!0)
;   (define-fun p9_initial_0 () Int
;     5)
;   (define-fun p7_final_1 () Int
;     5)
;   (define-fun out_creator_ctrPay_0 () Int
;     5)
;   (define-fun id7 () Id
;     Id!val!6)
;   (define-fun p4_final_1 () Int
;     5)
;   (define-fun id3 () Id
;     Id!val!2)
;   (define-fun t9_invoke () Action
;     Action!val!8)
;   (define-fun id1 () Id
;     Id!val!0)
;   (define-fun t3_split () Action
;     Action!val!2)
;   (define-fun p7_final_0 () Int
;     5)
;   (define-fun id5 () Id
;     Id!val!4)
;   (define-fun p2_final_1 () Int
;     5)
;   (define-fun t6_invoke () Action
;     Action!val!5)
;   (define-fun t7_invokeO () Action
;     Action!val!6)
;   (define-fun p5_final_0 () Int
;     5)
;   (define-fun p6_initial_1 () Int
;     5)
;   (define-fun FinClerk () Role
;     Role!val!2)
;   (define-fun out_signerGRN_signGRN_1 () Int
;     5)
;   (define-fun permission2int!28 ((x!1 Permission)) Int
;     (ite (= x!1 Permission!val!1) 2
;     (ite (= x!1 Permission!val!2) 3
;     (ite (= x!1 Permission!val!3) 4
;     (ite (= x!1 Permission!val!4) 5
;     (ite (= x!1 Permission!val!5) 6
;       1))))))
;   (define-fun k!26 ((x!1 Permission)) Permission
;     (ite (= x!1 Permission!val!5) Permission!val!5
;     (ite (= x!1 Permission!val!4) Permission!val!4
;     (ite (= x!1 Permission!val!0) Permission!val!0
;     (ite (= x!1 Permission!val!1) Permission!val!1
;     (ite (= x!1 Permission!val!3) Permission!val!3
;       Permission!val!2))))))
;   (define-fun permission2int ((x!1 Permission)) Int
;     (permission2int!28 (k!26 x!1)))
;   (define-fun k!27 ((x!1 Id)) Id
;     (ite (= x!1 Id!val!5) Id!val!5
;     (ite (= x!1 Id!val!2) Id!val!2
;     (ite (= x!1 Id!val!3) Id!val!3
;     (ite (= x!1 Id!val!0) Id!val!0
;     (ite (= x!1 Id!val!1) Id!val!1
;     (ite (= x!1 Id!val!4) Id!val!4
;       Id!val!6)))))))
;   (define-fun id2int!31 ((x!1 Id)) Int
;     (ite (= x!1 Id!val!1) 2
;     (ite (= x!1 Id!val!2) 3
;     (ite (= x!1 Id!val!3) 4
;     (ite (= x!1 Id!val!4) 5
;     (ite (= x!1 Id!val!5) 6
;     (ite (= x!1 Id!val!6) 7
;       1)))))))
;   (define-fun id2int ((x!1 Id)) Int
;     (id2int!31 (k!27 x!1)))
;   (define-fun executed_0 ((x!1 Id) (x!2 Action)) Bool
;     true)
;   (define-fun role_level ((x!1 Role)) Int
;     (ite (= x!1 Role!val!0) 3
;     (ite (= x!1 Role!val!2) 1
;     (ite (= x!1 Role!val!4) 1
;     (ite (= x!1 Role!val!5) 0
;       2)))))
;   (define-fun can_exec_0 ((x!1 Id) (x!2 Action)) Bool
;     (let ((a!1 (not (or (= x!1 Id!val!0)
;                         (not (executed_0 Id!val!0 Action!val!1)))))
;           (a!2 (not (or (= x!1 Id!val!1)
;                         (not (executed_0 Id!val!1 Action!val!1)))))
;           (a!3 (not (or (= x!1 Id!val!2)
;                         (not (executed_0 Id!val!2 Action!val!1)))))
;           (a!4 (not (or (= x!1 Id!val!3)
;                         (not (executed_0 Id!val!3 Action!val!1)))))
;           (a!5 (not (or (= x!1 Id!val!4)
;                         (not (executed_0 Id!val!4 Action!val!1)))))
;           (a!6 (not (or (= x!1 Id!val!5)
;                         (not (executed_0 Id!val!5 Action!val!1)))))
;           (a!7 (not (or (= x!1 Id!val!6)
;                         (not (executed_0 Id!val!6 Action!val!1)))))
;           (a!9 (not (or (= x!1 Id!val!0)
;                         (not (executed_0 Id!val!0 Action!val!4)))))
;           (a!10 (not (or (= x!1 Id!val!1)
;                          (not (executed_0 Id!val!1 Action!val!4)))))
;           (a!11 (not (or (= x!1 Id!val!2)
;                          (not (executed_0 Id!val!2 Action!val!4)))))
;           (a!12 (not (or (= x!1 Id!val!3)
;                          (not (executed_0 Id!val!3 Action!val!4)))))
;           (a!13 (not (or (= x!1 Id!val!4)
;                          (not (executed_0 Id!val!4 Action!val!4)))))
;           (a!14 (not (or (= x!1 Id!val!5)
;                          (not (executed_0 Id!val!5 Action!val!4)))))
;           (a!15 (not (or (= x!1 Id!val!6)
;                          (not (executed_0 Id!val!6 Action!val!4)))))
;           (a!17 (exists ((?W Role))
;                   (let ((a!1 (or (and (= id1 id7) (= Manager Manager))
;                                  (and (= id1 id1) (= Manager Manager))
;                                  (and (= id1 id2) (= Manager FinAdmin))
;                                  (and (= id1 id3) (= Manager FinClerk))
;                                  (and (= id1 id4) (= Manager POAdmin))
;                                  (and (= id1 id5) (= Manager POClerk))
;                                  (and (= id1 id6) (= Manager Client))))
;                         (a!2 (>= (+ (role_level Manager)
;                                     (* (- 1) (role_level ?W)))
;                                  0))
;                         (a!3 (or (and (= id2 id7) (= Manager Manager))
;                                  (and (= id2 id1) (= Manager Manager))
;                                  (and (= id2 id2) (= Manager FinAdmin))
;                                  (and (= id2 id3) (= Manager FinClerk))
;                                  (and (= id2 id4) (= Manager POAdmin))
;                                  (and (= id2 id5) (= Manager POClerk))
;                                  (and (= id2 id6) (= Manager Client))))
;                         (a!4 (or (and (= id3 id7) (= Manager Manager))
;                                  (and (= id3 id1) (= Manager Manager))
;                                  (and (= id3 id2) (= Manager FinAdmin))
;                                  (and (= id3 id3) (= Manager FinClerk))
;                                  (and (= id3 id4) (= Manager POAdmin))
;                                  (and (= id3 id5) (= Manager POClerk))
;                                  (and (= id3 id6) (= Manager Client))))
;                         (a!5 (or (and (= id4 id7) (= Manager Manager))
;                                  (and (= id4 id1) (= Manager Manager))
;                                  (and (= id4 id2) (= Manager FinAdmin))
;                                  (and (= id4 id3) (= Manager FinClerk))
;                                  (and (= id4 id4) (= Manager POAdmin))
;                                  (and (= id4 id5) (= Manager POClerk))
;                                  (and (= id4 id6) (= Manager Client))))
;                         (a!6 (or (and (= id5 id7) (= Manager Manager))
;                                  (and (= id5 id1) (= Manager Manager))
;                                  (and (= id5 id2) (= Manager FinAdmin))
;                                  (and (= id5 id3) (= Manager FinClerk))
;                                  (and (= id5 id4) (= Manager POAdmin))
;                                  (and (= id5 id5) (= Manager POClerk))
;                                  (and (= id5 id6) (= Manager Client))))
;                         (a!7 (or (and (= id6 id7) (= Manager Manager))
;                                  (and (= id6 id1) (= Manager Manager))
;                                  (and (= id6 id2) (= Manager FinAdmin))
;                                  (and (= id6 id3) (= Manager FinClerk))
;                                  (and (= id6 id4) (= Manager POAdmin))
;                                  (and (= id6 id5) (= Manager POClerk))
;                                  (and (= id6 id6) (= Manager Client))))
;                         (a!8 (or (and (= id7 id7) (= Manager Manager))
;                                  (and (= id7 id1) (= Manager Manager))
;                                  (and (= id7 id2) (= Manager FinAdmin))
;                                  (and (= id7 id3) (= Manager FinClerk))
;                                  (and (= id7 id4) (= Manager POAdmin))
;                                  (and (= id7 id5) (= Manager POClerk))
;                                  (and (= id7 id6) (= Manager Client))))
;                         (a!9 (or (and (= id1 id7) (= POClerk Manager))
;                                  (and (= id1 id1) (= POClerk Manager))
;                                  (and (= id1 id2) (= POClerk FinAdmin))
;                                  (and (= id1 id3) (= POClerk FinClerk))
;                                  (and (= id1 id4) (= POClerk POAdmin))
;                                  (and (= id1 id5) (= POClerk POClerk))
;                                  (and (= id1 id6) (= POClerk Client))))
;                         (a!10 (>= (+ (role_level POClerk)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!11 (or (and (= id2 id7) (= POClerk Manager))
;                                   (and (= id2 id1) (= POClerk Manager))
;                                   (and (= id2 id2) (= POClerk FinAdmin))
;                                   (and (= id2 id3) (= POClerk FinClerk))
;                                   (and (= id2 id4) (= POClerk POAdmin))
;                                   (and (= id2 id5) (= POClerk POClerk))
;                                   (and (= id2 id6) (= POClerk Client))))
;                         (a!12 (or (and (= id3 id7) (= POClerk Manager))
;                                   (and (= id3 id1) (= POClerk Manager))
;                                   (and (= id3 id2) (= POClerk FinAdmin))
;                                   (and (= id3 id3) (= POClerk FinClerk))
;                                   (and (= id3 id4) (= POClerk POAdmin))
;                                   (and (= id3 id5) (= POClerk POClerk))
;                                   (and (= id3 id6) (= POClerk Client))))
;                         (a!13 (or (and (= id4 id7) (= POClerk Manager))
;                                   (and (= id4 id1) (= POClerk Manager))
;                                   (and (= id4 id2) (= POClerk FinAdmin))
;                                   (and (= id4 id3) (= POClerk FinClerk))
;                                   (and (= id4 id4) (= POClerk POAdmin))
;                                   (and (= id4 id5) (= POClerk POClerk))
;                                   (and (= id4 id6) (= POClerk Client))))
;                         (a!14 (or (and (= id5 id7) (= POClerk Manager))
;                                   (and (= id5 id1) (= POClerk Manager))
;                                   (and (= id5 id2) (= POClerk FinAdmin))
;                                   (and (= id5 id3) (= POClerk FinClerk))
;                                   (and (= id5 id4) (= POClerk POAdmin))
;                                   (and (= id5 id5) (= POClerk POClerk))
;                                   (and (= id5 id6) (= POClerk Client))))
;                         (a!15 (or (and (= id6 id7) (= POClerk Manager))
;                                   (and (= id6 id1) (= POClerk Manager))
;                                   (and (= id6 id2) (= POClerk FinAdmin))
;                                   (and (= id6 id3) (= POClerk FinClerk))
;                                   (and (= id6 id4) (= POClerk POAdmin))
;                                   (and (= id6 id5) (= POClerk POClerk))
;                                   (and (= id6 id6) (= POClerk Client))))
;                         (a!16 (or (and (= id7 id7) (= POClerk Manager))
;                                   (and (= id7 id1) (= POClerk Manager))
;                                   (and (= id7 id2) (= POClerk FinAdmin))
;                                   (and (= id7 id3) (= POClerk FinClerk))
;                                   (and (= id7 id4) (= POClerk POAdmin))
;                                   (and (= id7 id5) (= POClerk POClerk))
;                                   (and (= id7 id6) (= POClerk Client))))
;                         (a!17 (or (and (= id1 id7) (= FinClerk Manager))
;                                   (and (= id1 id1) (= FinClerk Manager))
;                                   (and (= id1 id2) (= FinClerk FinAdmin))
;                                   (and (= id1 id3) (= FinClerk FinClerk))
;                                   (and (= id1 id4) (= FinClerk POAdmin))
;                                   (and (= id1 id5) (= FinClerk POClerk))
;                                   (and (= id1 id6) (= FinClerk Client))))
;                         (a!18 (>= (+ (role_level FinClerk)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!19 (or (and (= id2 id7) (= FinClerk Manager))
;                                   (and (= id2 id1) (= FinClerk Manager))
;                                   (and (= id2 id2) (= FinClerk FinAdmin))
;                                   (and (= id2 id3) (= FinClerk FinClerk))
;                                   (and (= id2 id4) (= FinClerk POAdmin))
;                                   (and (= id2 id5) (= FinClerk POClerk))
;                                   (and (= id2 id6) (= FinClerk Client))))
;                         (a!20 (or (and (= id3 id7) (= FinClerk Manager))
;                                   (and (= id3 id1) (= FinClerk Manager))
;                                   (and (= id3 id2) (= FinClerk FinAdmin))
;                                   (and (= id3 id3) (= FinClerk FinClerk))
;                                   (and (= id3 id4) (= FinClerk POAdmin))
;                                   (and (= id3 id5) (= FinClerk POClerk))
;                                   (and (= id3 id6) (= FinClerk Client))))
;                         (a!21 (or (and (= id4 id7) (= FinClerk Manager))
;                                   (and (= id4 id1) (= FinClerk Manager))
;                                   (and (= id4 id2) (= FinClerk FinAdmin))
;                                   (and (= id4 id3) (= FinClerk FinClerk))
;                                   (and (= id4 id4) (= FinClerk POAdmin))
;                                   (and (= id4 id5) (= FinClerk POClerk))
;                                   (and (= id4 id6) (= FinClerk Client))))
;                         (a!22 (or (and (= id5 id7) (= FinClerk Manager))
;                                   (and (= id5 id1) (= FinClerk Manager))
;                                   (and (= id5 id2) (= FinClerk FinAdmin))
;                                   (and (= id5 id3) (= FinClerk FinClerk))
;                                   (and (= id5 id4) (= FinClerk POAdmin))
;                                   (and (= id5 id5) (= FinClerk POClerk))
;                                   (and (= id5 id6) (= FinClerk Client))))
;                         (a!23 (or (and (= id6 id7) (= FinClerk Manager))
;                                   (and (= id6 id1) (= FinClerk Manager))
;                                   (and (= id6 id2) (= FinClerk FinAdmin))
;                                   (and (= id6 id3) (= FinClerk FinClerk))
;                                   (and (= id6 id4) (= FinClerk POAdmin))
;                                   (and (= id6 id5) (= FinClerk POClerk))
;                                   (and (= id6 id6) (= FinClerk Client))))
;                         (a!24 (or (and (= id7 id7) (= FinClerk Manager))
;                                   (and (= id7 id1) (= FinClerk Manager))
;                                   (and (= id7 id2) (= FinClerk FinAdmin))
;                                   (and (= id7 id3) (= FinClerk FinClerk))
;                                   (and (= id7 id4) (= FinClerk POAdmin))
;                                   (and (= id7 id5) (= FinClerk POClerk))
;                                   (and (= id7 id6) (= FinClerk Client))))
;                         (a!25 (or (and (= id1 id7) (= FinAdmin Manager))
;                                   (and (= id1 id1) (= FinAdmin Manager))
;                                   (and (= id1 id2) (= FinAdmin FinAdmin))
;                                   (and (= id1 id3) (= FinAdmin FinClerk))
;                                   (and (= id1 id4) (= FinAdmin POAdmin))
;                                   (and (= id1 id5) (= FinAdmin POClerk))
;                                   (and (= id1 id6) (= FinAdmin Client))))
;                         (a!26 (>= (+ (role_level FinAdmin)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!27 (or (and (= id2 id7) (= FinAdmin Manager))
;                                   (and (= id2 id1) (= FinAdmin Manager))
;                                   (and (= id2 id2) (= FinAdmin FinAdmin))
;                                   (and (= id2 id3) (= FinAdmin FinClerk))
;                                   (and (= id2 id4) (= FinAdmin POAdmin))
;                                   (and (= id2 id5) (= FinAdmin POClerk))
;                                   (and (= id2 id6) (= FinAdmin Client))))
;                         (a!28 (or (and (= id3 id7) (= FinAdmin Manager))
;                                   (and (= id3 id1) (= FinAdmin Manager))
;                                   (and (= id3 id2) (= FinAdmin FinAdmin))
;                                   (and (= id3 id3) (= FinAdmin FinClerk))
;                                   (and (= id3 id4) (= FinAdmin POAdmin))
;                                   (and (= id3 id5) (= FinAdmin POClerk))
;                                   (and (= id3 id6) (= FinAdmin Client))))
;                         (a!29 (or (and (= id4 id7) (= FinAdmin Manager))
;                                   (and (= id4 id1) (= FinAdmin Manager))
;                                   (and (= id4 id2) (= FinAdmin FinAdmin))
;                                   (and (= id4 id3) (= FinAdmin FinClerk))
;                                   (and (= id4 id4) (= FinAdmin POAdmin))
;                                   (and (= id4 id5) (= FinAdmin POClerk))
;                                   (and (= id4 id6) (= FinAdmin Client))))
;                         (a!30 (or (and (= id5 id7) (= FinAdmin Manager))
;                                   (and (= id5 id1) (= FinAdmin Manager))
;                                   (and (= id5 id2) (= FinAdmin FinAdmin))
;                                   (and (= id5 id3) (= FinAdmin FinClerk))
;                                   (and (= id5 id4) (= FinAdmin POAdmin))
;                                   (and (= id5 id5) (= FinAdmin POClerk))
;                                   (and (= id5 id6) (= FinAdmin Client))))
;                         (a!31 (or (and (= id6 id7) (= FinAdmin Manager))
;                                   (and (= id6 id1) (= FinAdmin Manager))
;                                   (and (= id6 id2) (= FinAdmin FinAdmin))
;                                   (and (= id6 id3) (= FinAdmin FinClerk))
;                                   (and (= id6 id4) (= FinAdmin POAdmin))
;                                   (and (= id6 id5) (= FinAdmin POClerk))
;                                   (and (= id6 id6) (= FinAdmin Client))))
;                         (a!32 (or (and (= id7 id7) (= FinAdmin Manager))
;                                   (and (= id7 id1) (= FinAdmin Manager))
;                                   (and (= id7 id2) (= FinAdmin FinAdmin))
;                                   (and (= id7 id3) (= FinAdmin FinClerk))
;                                   (and (= id7 id4) (= FinAdmin POAdmin))
;                                   (and (= id7 id5) (= FinAdmin POClerk))
;                                   (and (= id7 id6) (= FinAdmin Client))))
;                         (a!33 (or (and (= id1 id7) (= POAdmin Manager))
;                                   (and (= id1 id1) (= POAdmin Manager))
;                                   (and (= id1 id2) (= POAdmin FinAdmin))
;                                   (and (= id1 id3) (= POAdmin FinClerk))
;                                   (and (= id1 id4) (= POAdmin POAdmin))
;                                   (and (= id1 id5) (= POAdmin POClerk))
;                                   (and (= id1 id6) (= POAdmin Client))))
;                         (a!34 (>= (+ (role_level POAdmin)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!35 (or (and (= id2 id7) (= POAdmin Manager))
;                                   (and (= id2 id1) (= POAdmin Manager))
;                                   (and (= id2 id2) (= POAdmin FinAdmin))
;                                   (and (= id2 id3) (= POAdmin FinClerk))
;                                   (and (= id2 id4) (= POAdmin POAdmin))
;                                   (and (= id2 id5) (= POAdmin POClerk))
;                                   (and (= id2 id6) (= POAdmin Client))))
;                         (a!36 (or (and (= id3 id7) (= POAdmin Manager))
;                                   (and (= id3 id1) (= POAdmin Manager))
;                                   (and (= id3 id2) (= POAdmin FinAdmin))
;                                   (and (= id3 id3) (= POAdmin FinClerk))
;                                   (and (= id3 id4) (= POAdmin POAdmin))
;                                   (and (= id3 id5) (= POAdmin POClerk))
;                                   (and (= id3 id6) (= POAdmin Client))))
;                         (a!37 (or (and (= id4 id7) (= POAdmin Manager))
;                                   (and (= id4 id1) (= POAdmin Manager))
;                                   (and (= id4 id2) (= POAdmin FinAdmin))
;                                   (and (= id4 id3) (= POAdmin FinClerk))
;                                   (and (= id4 id4) (= POAdmin POAdmin))
;                                   (and (= id4 id5) (= POAdmin POClerk))
;                                   (and (= id4 id6) (= POAdmin Client))))
;                         (a!38 (or (and (= id5 id7) (= POAdmin Manager))
;                                   (and (= id5 id1) (= POAdmin Manager))
;                                   (and (= id5 id2) (= POAdmin FinAdmin))
;                                   (and (= id5 id3) (= POAdmin FinClerk))
;                                   (and (= id5 id4) (= POAdmin POAdmin))
;                                   (and (= id5 id5) (= POAdmin POClerk))
;                                   (and (= id5 id6) (= POAdmin Client))))
;                         (a!39 (or (and (= id6 id7) (= POAdmin Manager))
;                                   (and (= id6 id1) (= POAdmin Manager))
;                                   (and (= id6 id2) (= POAdmin FinAdmin))
;                                   (and (= id6 id3) (= POAdmin FinClerk))
;                                   (and (= id6 id4) (= POAdmin POAdmin))
;                                   (and (= id6 id5) (= POAdmin POClerk))
;                                   (and (= id6 id6) (= POAdmin Client))))
;                         (a!40 (or (and (= id7 id7) (= POAdmin Manager))
;                                   (and (= id7 id1) (= POAdmin Manager))
;                                   (and (= id7 id2) (= POAdmin FinAdmin))
;                                   (and (= id7 id3) (= POAdmin FinClerk))
;                                   (and (= id7 id4) (= POAdmin POAdmin))
;                                   (and (= id7 id5) (= POAdmin POClerk))
;                                   (and (= id7 id6) (= POAdmin Client))))
;                         (a!41 (or (and (= id1 id7) (= Client Manager))
;                                   (and (= id1 id1) (= Client Manager))
;                                   (and (= id1 id2) (= Client FinAdmin))
;                                   (and (= id1 id3) (= Client FinClerk))
;                                   (and (= id1 id4) (= Client POAdmin))
;                                   (and (= id1 id5) (= Client POClerk))
;                                   (and (= id1 id6) (= Client Client))))
;                         (a!42 (>= (+ (role_level Client)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!43 (or (and (= id2 id7) (= Client Manager))
;                                   (and (= id2 id1) (= Client Manager))
;                                   (and (= id2 id2) (= Client FinAdmin))
;                                   (and (= id2 id3) (= Client FinClerk))
;                                   (and (= id2 id4) (= Client POAdmin))
;                                   (and (= id2 id5) (= Client POClerk))
;                                   (and (= id2 id6) (= Client Client))))
;                         (a!44 (or (and (= id3 id7) (= Client Manager))
;                                   (and (= id3 id1) (= Client Manager))
;                                   (and (= id3 id2) (= Client FinAdmin))
;                                   (and (= id3 id3) (= Client FinClerk))
;                                   (and (= id3 id4) (= Client POAdmin))
;                                   (and (= id3 id5) (= Client POClerk))
;                                   (and (= id3 id6) (= Client Client))))
;                         (a!45 (or (and (= id4 id7) (= Client Manager))
;                                   (and (= id4 id1) (= Client Manager))
;                                   (and (= id4 id2) (= Client FinAdmin))
;                                   (and (= id4 id3) (= Client FinClerk))
;                                   (and (= id4 id4) (= Client POAdmin))
;                                   (and (= id4 id5) (= Client POClerk))
;                                   (and (= id4 id6) (= Client Client))))
;                         (a!46 (or (and (= id5 id7) (= Client Manager))
;                                   (and (= id5 id1) (= Client Manager))
;                                   (and (= id5 id2) (= Client FinAdmin))
;                                   (and (= id5 id3) (= Client FinClerk))
;                                   (and (= id5 id4) (= Client POAdmin))
;                                   (and (= id5 id5) (= Client POClerk))
;                                   (and (= id5 id6) (= Client Client))))
;                         (a!47 (or (and (= id6 id7) (= Client Manager))
;                                   (and (= id6 id1) (= Client Manager))
;                                   (and (= id6 id2) (= Client FinAdmin))
;                                   (and (= id6 id3) (= Client FinClerk))
;                                   (and (= id6 id4) (= Client POAdmin))
;                                   (and (= id6 id5) (= Client POClerk))
;                                   (and (= id6 id6) (= Client Client))))
;                         (a!48 (or (and (= id7 id7) (= Client Manager))
;                                   (and (= id7 id1) (= Client Manager))
;                                   (and (= id7 id2) (= Client FinAdmin))
;                                   (and (= id7 id3) (= Client FinClerk))
;                                   (and (= id7 id4) (= Client POAdmin))
;                                   (and (= id7 id5) (= Client POClerk))
;                                   (and (= id7 id6) (= Client Client)))))
;                     (and (or (and (= x!1 id7) (= ?W Manager))
;                              (and (= x!1 id1) (= ?W Manager))
;                              (and (= x!1 id2) (= ?W FinAdmin))
;                              (and (= x!1 id3) (= ?W FinClerk))
;                              (and (= x!1 id4) (= ?W POAdmin))
;                              (and (= x!1 id5) (= ?W POClerk))
;                              (and (= x!1 id6) (= ?W Client)))
;                          (or (and a!1 (not a!2) (executed_0 id1 t7_invokeO))
;                              (and a!3 (not a!2) (executed_0 id2 t7_invokeO))
;                              (and a!4 (not a!2) (executed_0 id3 t7_invokeO))
;                              (and a!5 (not a!2) (executed_0 id4 t7_invokeO))
;                              (and a!6 (not a!2) (executed_0 id5 t7_invokeO))
;                              (and a!7 (not a!2) (executed_0 id6 t7_invokeO))
;                              (and a!8 (not a!2) (executed_0 id7 t7_invokeO))
;                              (and a!9 (not a!10) (executed_0 id1 t7_invokeO))
;                              (and a!11 (not a!10) (executed_0 id2 t7_invokeO))
;                              (and a!12 (not a!10) (executed_0 id3 t7_invokeO))
;                              (and a!13 (not a!10) (executed_0 id4 t7_invokeO))
;                              (and a!14 (not a!10) (executed_0 id5 t7_invokeO))
;                              (and a!15 (not a!10) (executed_0 id6 t7_invokeO))
;                              (and a!16 (not a!10) (executed_0 id7 t7_invokeO))
;                              (and a!17 (not a!18) (executed_0 id1 t7_invokeO))
;                              (and a!19 (not a!18) (executed_0 id2 t7_invokeO))
;                              (and a!20 (not a!18) (executed_0 id3 t7_invokeO))
;                              (and a!21 (not a!18) (executed_0 id4 t7_invokeO))
;                              (and a!22 (not a!18) (executed_0 id5 t7_invokeO))
;                              (and a!23 (not a!18) (executed_0 id6 t7_invokeO))
;                              (and a!24 (not a!18) (executed_0 id7 t7_invokeO))
;                              (and a!25 (not a!26) (executed_0 id1 t7_invokeO))
;                              (and a!27 (not a!26) (executed_0 id2 t7_invokeO))
;                              (and a!28 (not a!26) (executed_0 id3 t7_invokeO))
;                              (and a!29 (not a!26) (executed_0 id4 t7_invokeO))
;                              (and a!30 (not a!26) (executed_0 id5 t7_invokeO))
;                              (and a!31 (not a!26) (executed_0 id6 t7_invokeO))
;                              (and a!32 (not a!26) (executed_0 id7 t7_invokeO))
;                              (and a!33 (not a!34) (executed_0 id1 t7_invokeO))
;                              (and a!35 (not a!34) (executed_0 id2 t7_invokeO))
;                              (and a!36 (not a!34) (executed_0 id3 t7_invokeO))
;                              (and a!37 (not a!34) (executed_0 id4 t7_invokeO))
;                              (and a!38 (not a!34) (executed_0 id5 t7_invokeO))
;                              (and a!39 (not a!34) (executed_0 id6 t7_invokeO))
;                              (and a!40 (not a!34) (executed_0 id7 t7_invokeO))
;                              (and a!41 (not a!42) (executed_0 id1 t7_invokeO))
;                              (and a!43 (not a!42) (executed_0 id2 t7_invokeO))
;                              (and a!44 (not a!42) (executed_0 id3 t7_invokeO))
;                              (and a!45 (not a!42) (executed_0 id4 t7_invokeO))
;                              (and a!46 (not a!42) (executed_0 id5 t7_invokeO))
;                              (and a!47 (not a!42) (executed_0 id6 t7_invokeO))
;                              (and a!48 (not a!42) (executed_0 id7 t7_invokeO)))
;                          (or (and a!1 (not a!2) (executed_0 id1 t8_invokeI))
;                              (and a!3 (not a!2) (executed_0 id2 t8_invokeI))
;                              (and a!4 (not a!2) (executed_0 id3 t8_invokeI))
;                              (and a!5 (not a!2) (executed_0 id4 t8_invokeI))
;                              (and a!6 (not a!2) (executed_0 id5 t8_invokeI))
;                              (and a!7 (not a!2) (executed_0 id6 t8_invokeI))
;                              (and a!8 (not a!2) (executed_0 id7 t8_invokeI))
;                              (and a!9 (not a!10) (executed_0 id1 t8_invokeI))
;                              (and a!11 (not a!10) (executed_0 id2 t8_invokeI))
;                              (and a!12 (not a!10) (executed_0 id3 t8_invokeI))
;                              (and a!13 (not a!10) (executed_0 id4 t8_invokeI))
;                              (and a!14 (not a!10) (executed_0 id5 t8_invokeI))
;                              (and a!15 (not a!10) (executed_0 id6 t8_invokeI))
;                              (and a!16 (not a!10) (executed_0 id7 t8_invokeI))
;                              (and a!17 (not a!18) (executed_0 id1 t8_invokeI))
;                              (and a!19 (not a!18) (executed_0 id2 t8_invokeI))
;                              (and a!20 (not a!18) (executed_0 id3 t8_invokeI))
;                              (and a!21 (not a!18) (executed_0 id4 t8_invokeI))
;                              (and a!22 (not a!18) (executed_0 id5 t8_invokeI))
;                              (and a!23 (not a!18) (executed_0 id6 t8_invokeI))
;                              (and a!24 (not a!18) (executed_0 id7 t8_invokeI))
;                              (and a!25 (not a!26) (executed_0 id1 t8_invokeI))
;                              (and a!27 (not a!26) (executed_0 id2 t8_invokeI))
;                              (and a!28 (not a!26) (executed_0 id3 t8_invokeI))
;                              (and a!29 (not a!26) (executed_0 id4 t8_invokeI))
;                              (and a!30 (not a!26) (executed_0 id5 t8_invokeI))
;                              (and a!31 (not a!26) (executed_0 id6 t8_invokeI))
;                              (and a!32 (not a!26) (executed_0 id7 t8_invokeI))
;                              (and a!33 (not a!34) (executed_0 id1 t8_invokeI))
;                              (and a!35 (not a!34) (executed_0 id2 t8_invokeI))
;                              (and a!36 (not a!34) (executed_0 id3 t8_invokeI))
;                              (and a!37 (not a!34) (executed_0 id4 t8_invokeI))
;                              (and a!38 (not a!34) (executed_0 id5 t8_invokeI))
;                              (and a!39 (not a!34) (executed_0 id6 t8_invokeI))
;                              (and a!40 (not a!34) (executed_0 id7 t8_invokeI))
;                              (and a!41 (not a!42) (executed_0 id1 t8_invokeI))
;                              (and a!43 (not a!42) (executed_0 id2 t8_invokeI))
;                              (and a!44 (not a!42) (executed_0 id3 t8_invokeI))
;                              (and a!45 (not a!42) (executed_0 id4 t8_invokeI))
;                              (and a!46 (not a!42) (executed_0 id5 t8_invokeI))
;                              (and a!47 (not a!42) (executed_0 id6 t8_invokeI))
;                              (and a!48 (not a!42) (executed_0 id7 t8_invokeI)))))))
;           (a!19 (not (or (not (= x!2 Action!val!0)) (not (= x!1 Id!val!5)))))
;           (a!20 (or (not (= x!2 Action!val!1))
;                     (not (or (= x!1 Id!val!6) (= x!1 Id!val!0) (= x!1 Id!val!3)))))
;           (a!21 (not (or (= x!1 Id!val!6)
;                          (= x!1 Id!val!0)
;                          (= x!1 Id!val!2)
;                          (= x!1 Id!val!1)))))
;     (let ((a!8 (not (or (not (= x!2 Action!val!4))
;                         (not (= x!1 Id!val!5))
;                         (not (or a!1 a!2 a!3 a!4 a!5 a!6 a!7)))))
;           (a!16 (or (not (= x!2 Action!val!5))
;                     (not (or (= x!1 Id!val!6)
;                              (= x!1 Id!val!0)
;                              (= x!1 Id!val!4)
;                              (= x!1 Id!val!3)))
;                     (not (or a!1 a!2 a!3 a!4 a!5 a!6 a!7))
;                     (not (or a!9 a!10 a!11 a!12 a!13 a!14 a!15))))
;           (a!18 (or (not (= x!2 Action!val!8))
;                     (not (or (= x!1 Id!val!6) (= x!1 Id!val!0) (= x!1 Id!val!1)))
;                     (not a!17)))
;           (a!22 (not (or (not (= x!2 Action!val!6)) a!21)))
;           (a!23 (not (or (not (= x!2 Action!val!7)) a!21))))
;       (or a!8 (not a!16) (not a!18) a!19 (not a!20) a!22 a!23))))
;   (define-fun role_le ((x!1 Role) (x!2 Role)) Bool
;     (let ((a!1 (<= (+ (role_level x!2) (* (- 1) (role_level x!1))) 0)))
;       (not a!1)))
;   (define-fun inj!4 ((x!1 Int)) Action
;     (ite (= x!1 2) Action!val!1
;     (ite (= x!1 3) Action!val!2
;     (ite (= x!1 4) Action!val!3
;     (ite (= x!1 5) Action!val!4
;     (ite (= x!1 6) Action!val!5
;     (ite (= x!1 7) Action!val!6
;     (ite (= x!1 8) Action!val!7
;     (ite (= x!1 9) Action!val!8
;       Action!val!0)))))))))
;   (define-fun inj!6 ((x!1 Int)) Permission
;     (ite (= x!1 2) Permission!val!1
;     (ite (= x!1 3) Permission!val!2
;     (ite (= x!1 4) Permission!val!3
;     (ite (= x!1 5) Permission!val!4
;     (ite (= x!1 6) Permission!val!5
;       Permission!val!0))))))
;   (define-fun inj!7 ((x!1 Int)) Id
;     (ite (= x!1 2) Id!val!1
;     (ite (= x!1 3) Id!val!2
;     (ite (= x!1 4) Id!val!3
;     (ite (= x!1 5) Id!val!4
;     (ite (= x!1 6) Id!val!5
;     (ite (= x!1 7) Id!val!6
;       Id!val!0)))))))
;   (define-fun has_permission ((x!1 Id) (x!2 Action)) Bool
;     (let ((a!1 (or (not (or (= x!1 Id!val!6) (= x!1 Id!val!0)))
;                    (not (= x!2 Action!val!1))))
;           (a!2 (or (not (or (= x!1 Id!val!6) (= x!1 Id!val!0)))
;                    (not (= x!2 Action!val!5))))
;           (a!3 (or (not (or (= x!1 Id!val!6) (= x!1 Id!val!0)))
;                    (not (or (= x!2 Action!val!6) (= x!2 Action!val!7)))))
;           (a!4 (or (not (or (= x!1 Id!val!6) (= x!1 Id!val!0)))
;                    (not (= x!2 Action!val!8))))
;           (a!5 (not (or (not (= x!1 Id!val!4)) (not (= x!2 Action!val!5)))))
;           (a!6 (or (not (= x!1 Id!val!2))
;                    (not (or (= x!2 Action!val!6) (= x!2 Action!val!7)))))
;           (a!7 (or (not (= x!1 Id!val!1))
;                    (not (or (= x!2 Action!val!6) (= x!2 Action!val!7)))))
;           (a!8 (not (or (not (= x!1 Id!val!1)) (not (= x!2 Action!val!8)))))
;           (a!9 (not (or (not (= x!1 Id!val!3)) (not (= x!2 Action!val!1)))))
;           (a!10 (not (or (not (= x!1 Id!val!3)) (not (= x!2 Action!val!5)))))
;           (a!11 (not (or (not (= x!1 Id!val!5)) (not (= x!2 Action!val!4)))))
;           (a!12 (not (or (not (= x!1 Id!val!5)) (not (= x!2 Action!val!0))))))
;       (or (not a!1)
;           (not a!2)
;           (not a!3)
;           (not a!4)
;           a!5
;           (not a!6)
;           (not a!7)
;           a!8
;           a!9
;           a!10
;           a!11
;           a!12)))
;   (define-fun permission ((x!1 Permission) (x!2 Action)) Bool
;     (let ((a!1 (not (or (not (= x!1 Permission!val!0))
;                         (not (= x!2 Action!val!1)))))
;           (a!2 (not (or (not (= x!1 Permission!val!1))
;                         (not (= x!2 Action!val!4)))))
;           (a!3 (not (or (not (= x!1 Permission!val!2))
;                         (not (= x!2 Action!val!5)))))
;           (a!4 (or (not (= x!1 Permission!val!3))
;                    (not (or (= x!2 Action!val!6) (= x!2 Action!val!7)))))
;           (a!5 (not (or (not (= x!1 Permission!val!4))
;                         (not (= x!2 Action!val!8)))))
;           (a!6 (not (or (not (= x!1 Permission!val!5))
;                         (not (= x!2 Action!val!0))))))
;       (or a!1 a!2 a!3 (not a!4) a!5 a!6)))
;   (define-fun k!24 ((x!1 Action)) Action
;     (ite (= x!1 Action!val!2) Action!val!2
;     (ite (= x!1 Action!val!0) Action!val!0
;     (ite (= x!1 Action!val!6) Action!val!6
;     (ite (= x!1 Action!val!4) Action!val!4
;     (ite (= x!1 Action!val!7) Action!val!7
;     (ite (= x!1 Action!val!8) Action!val!8
;     (ite (= x!1 Action!val!3) Action!val!3
;     (ite (= x!1 Action!val!1) Action!val!1
;       Action!val!5)))))))))
;   (define-fun t1_receive_0_1 ((x!1 Id)) Bool
;     false)
;   (define-fun inj!5 ((x!1 Int)) Role
;     (ite (= x!1 2) Role!val!1
;     (ite (= x!1 3) Role!val!2
;     (ite (= x!1 4) Role!val!3
;     (ite (= x!1 5) Role!val!4
;     (ite (= x!1 6) Role!val!5
;       Role!val!0))))))
;   (define-fun user_role_assign ((x!1 Id) (x!2 Role)) Bool
;     (let ((a!1 (not (or (not (= x!1 Id!val!6)) (not (= x!2 Role!val!0)))))
;           (a!2 (not (or (not (= x!1 Id!val!0)) (not (= x!2 Role!val!0)))))
;           (a!3 (not (or (not (= x!1 Id!val!1)) (not (= x!2 Role!val!1)))))
;           (a!4 (not (or (not (= x!1 Id!val!2)) (not (= x!2 Role!val!2)))))
;           (a!5 (not (or (not (= x!1 Id!val!3)) (not (= x!2 Role!val!3)))))
;           (a!6 (not (or (not (= x!1 Id!val!4)) (not (= x!2 Role!val!4)))))
;           (a!7 (not (or (not (= x!1 Id!val!5)) (not (= x!2 Role!val!5))))))
;       (or a!1 a!2 a!3 a!4 a!5 a!6 a!7)))
;   (define-fun action2int!30 ((x!1 Action)) Int
;     (ite (= x!1 Action!val!1) 2
;     (ite (= x!1 Action!val!2) 3
;     (ite (= x!1 Action!val!3) 4
;     (ite (= x!1 Action!val!4) 5
;     (ite (= x!1 Action!val!5) 6
;     (ite (= x!1 Action!val!6) 7
;     (ite (= x!1 Action!val!7) 8
;     (ite (= x!1 Action!val!8) 9
;       1)))))))))
;   (define-fun role2int!29 ((x!1 Role)) Int
;     (ite (= x!1 Role!val!1) 2
;     (ite (= x!1 Role!val!2) 3
;     (ite (= x!1 Role!val!3) 4
;     (ite (= x!1 Role!val!4) 5
;     (ite (= x!1 Role!val!5) 6
;       1))))))
;   (define-fun can_exec_1 ((x!1 Id) (x!2 Action)) Bool
;     (let ((a!1 (not (or (= x!1 Id!val!0)
;                         (not (executed_1 Id!val!0 Action!val!1)))))
;           (a!2 (not (or (= x!1 Id!val!1)
;                         (not (executed_1 Id!val!1 Action!val!1)))))
;           (a!3 (not (or (= x!1 Id!val!2)
;                         (not (executed_1 Id!val!2 Action!val!1)))))
;           (a!4 (not (or (= x!1 Id!val!3)
;                         (not (executed_1 Id!val!3 Action!val!1)))))
;           (a!5 (not (or (= x!1 Id!val!4)
;                         (not (executed_1 Id!val!4 Action!val!1)))))
;           (a!6 (not (or (= x!1 Id!val!5)
;                         (not (executed_1 Id!val!5 Action!val!1)))))
;           (a!7 (not (or (= x!1 Id!val!6)
;                         (not (executed_1 Id!val!6 Action!val!1)))))
;           (a!9 (not (or (= x!1 Id!val!0)
;                         (not (executed_1 Id!val!0 Action!val!4)))))
;           (a!10 (not (or (= x!1 Id!val!1)
;                          (not (executed_1 Id!val!1 Action!val!4)))))
;           (a!11 (not (or (= x!1 Id!val!2)
;                          (not (executed_1 Id!val!2 Action!val!4)))))
;           (a!12 (not (or (= x!1 Id!val!3)
;                          (not (executed_1 Id!val!3 Action!val!4)))))
;           (a!13 (not (or (= x!1 Id!val!4)
;                          (not (executed_1 Id!val!4 Action!val!4)))))
;           (a!14 (not (or (= x!1 Id!val!5)
;                          (not (executed_1 Id!val!5 Action!val!4)))))
;           (a!15 (not (or (= x!1 Id!val!6)
;                          (not (executed_1 Id!val!6 Action!val!4)))))
;           (a!17 (exists ((?W Role))
;                   (let ((a!1 (or (and (= id1 id7) (= Manager Manager))
;                                  (and (= id1 id1) (= Manager Manager))
;                                  (and (= id1 id2) (= Manager FinAdmin))
;                                  (and (= id1 id3) (= Manager FinClerk))
;                                  (and (= id1 id4) (= Manager POAdmin))
;                                  (and (= id1 id5) (= Manager POClerk))
;                                  (and (= id1 id6) (= Manager Client))))
;                         (a!2 (>= (+ (role_level Manager)
;                                     (* (- 1) (role_level ?W)))
;                                  0))
;                         (a!3 (or (and (= id2 id7) (= Manager Manager))
;                                  (and (= id2 id1) (= Manager Manager))
;                                  (and (= id2 id2) (= Manager FinAdmin))
;                                  (and (= id2 id3) (= Manager FinClerk))
;                                  (and (= id2 id4) (= Manager POAdmin))
;                                  (and (= id2 id5) (= Manager POClerk))
;                                  (and (= id2 id6) (= Manager Client))))
;                         (a!4 (or (and (= id3 id7) (= Manager Manager))
;                                  (and (= id3 id1) (= Manager Manager))
;                                  (and (= id3 id2) (= Manager FinAdmin))
;                                  (and (= id3 id3) (= Manager FinClerk))
;                                  (and (= id3 id4) (= Manager POAdmin))
;                                  (and (= id3 id5) (= Manager POClerk))
;                                  (and (= id3 id6) (= Manager Client))))
;                         (a!5 (or (and (= id4 id7) (= Manager Manager))
;                                  (and (= id4 id1) (= Manager Manager))
;                                  (and (= id4 id2) (= Manager FinAdmin))
;                                  (and (= id4 id3) (= Manager FinClerk))
;                                  (and (= id4 id4) (= Manager POAdmin))
;                                  (and (= id4 id5) (= Manager POClerk))
;                                  (and (= id4 id6) (= Manager Client))))
;                         (a!6 (or (and (= id5 id7) (= Manager Manager))
;                                  (and (= id5 id1) (= Manager Manager))
;                                  (and (= id5 id2) (= Manager FinAdmin))
;                                  (and (= id5 id3) (= Manager FinClerk))
;                                  (and (= id5 id4) (= Manager POAdmin))
;                                  (and (= id5 id5) (= Manager POClerk))
;                                  (and (= id5 id6) (= Manager Client))))
;                         (a!7 (or (and (= id6 id7) (= Manager Manager))
;                                  (and (= id6 id1) (= Manager Manager))
;                                  (and (= id6 id2) (= Manager FinAdmin))
;                                  (and (= id6 id3) (= Manager FinClerk))
;                                  (and (= id6 id4) (= Manager POAdmin))
;                                  (and (= id6 id5) (= Manager POClerk))
;                                  (and (= id6 id6) (= Manager Client))))
;                         (a!8 (or (and (= id7 id7) (= Manager Manager))
;                                  (and (= id7 id1) (= Manager Manager))
;                                  (and (= id7 id2) (= Manager FinAdmin))
;                                  (and (= id7 id3) (= Manager FinClerk))
;                                  (and (= id7 id4) (= Manager POAdmin))
;                                  (and (= id7 id5) (= Manager POClerk))
;                                  (and (= id7 id6) (= Manager Client))))
;                         (a!9 (or (and (= id1 id7) (= POClerk Manager))
;                                  (and (= id1 id1) (= POClerk Manager))
;                                  (and (= id1 id2) (= POClerk FinAdmin))
;                                  (and (= id1 id3) (= POClerk FinClerk))
;                                  (and (= id1 id4) (= POClerk POAdmin))
;                                  (and (= id1 id5) (= POClerk POClerk))
;                                  (and (= id1 id6) (= POClerk Client))))
;                         (a!10 (>= (+ (role_level POClerk)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!11 (or (and (= id2 id7) (= POClerk Manager))
;                                   (and (= id2 id1) (= POClerk Manager))
;                                   (and (= id2 id2) (= POClerk FinAdmin))
;                                   (and (= id2 id3) (= POClerk FinClerk))
;                                   (and (= id2 id4) (= POClerk POAdmin))
;                                   (and (= id2 id5) (= POClerk POClerk))
;                                   (and (= id2 id6) (= POClerk Client))))
;                         (a!12 (or (and (= id3 id7) (= POClerk Manager))
;                                   (and (= id3 id1) (= POClerk Manager))
;                                   (and (= id3 id2) (= POClerk FinAdmin))
;                                   (and (= id3 id3) (= POClerk FinClerk))
;                                   (and (= id3 id4) (= POClerk POAdmin))
;                                   (and (= id3 id5) (= POClerk POClerk))
;                                   (and (= id3 id6) (= POClerk Client))))
;                         (a!13 (or (and (= id4 id7) (= POClerk Manager))
;                                   (and (= id4 id1) (= POClerk Manager))
;                                   (and (= id4 id2) (= POClerk FinAdmin))
;                                   (and (= id4 id3) (= POClerk FinClerk))
;                                   (and (= id4 id4) (= POClerk POAdmin))
;                                   (and (= id4 id5) (= POClerk POClerk))
;                                   (and (= id4 id6) (= POClerk Client))))
;                         (a!14 (or (and (= id5 id7) (= POClerk Manager))
;                                   (and (= id5 id1) (= POClerk Manager))
;                                   (and (= id5 id2) (= POClerk FinAdmin))
;                                   (and (= id5 id3) (= POClerk FinClerk))
;                                   (and (= id5 id4) (= POClerk POAdmin))
;                                   (and (= id5 id5) (= POClerk POClerk))
;                                   (and (= id5 id6) (= POClerk Client))))
;                         (a!15 (or (and (= id6 id7) (= POClerk Manager))
;                                   (and (= id6 id1) (= POClerk Manager))
;                                   (and (= id6 id2) (= POClerk FinAdmin))
;                                   (and (= id6 id3) (= POClerk FinClerk))
;                                   (and (= id6 id4) (= POClerk POAdmin))
;                                   (and (= id6 id5) (= POClerk POClerk))
;                                   (and (= id6 id6) (= POClerk Client))))
;                         (a!16 (or (and (= id7 id7) (= POClerk Manager))
;                                   (and (= id7 id1) (= POClerk Manager))
;                                   (and (= id7 id2) (= POClerk FinAdmin))
;                                   (and (= id7 id3) (= POClerk FinClerk))
;                                   (and (= id7 id4) (= POClerk POAdmin))
;                                   (and (= id7 id5) (= POClerk POClerk))
;                                   (and (= id7 id6) (= POClerk Client))))
;                         (a!17 (or (and (= id1 id7) (= FinClerk Manager))
;                                   (and (= id1 id1) (= FinClerk Manager))
;                                   (and (= id1 id2) (= FinClerk FinAdmin))
;                                   (and (= id1 id3) (= FinClerk FinClerk))
;                                   (and (= id1 id4) (= FinClerk POAdmin))
;                                   (and (= id1 id5) (= FinClerk POClerk))
;                                   (and (= id1 id6) (= FinClerk Client))))
;                         (a!18 (>= (+ (role_level FinClerk)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!19 (or (and (= id2 id7) (= FinClerk Manager))
;                                   (and (= id2 id1) (= FinClerk Manager))
;                                   (and (= id2 id2) (= FinClerk FinAdmin))
;                                   (and (= id2 id3) (= FinClerk FinClerk))
;                                   (and (= id2 id4) (= FinClerk POAdmin))
;                                   (and (= id2 id5) (= FinClerk POClerk))
;                                   (and (= id2 id6) (= FinClerk Client))))
;                         (a!20 (or (and (= id3 id7) (= FinClerk Manager))
;                                   (and (= id3 id1) (= FinClerk Manager))
;                                   (and (= id3 id2) (= FinClerk FinAdmin))
;                                   (and (= id3 id3) (= FinClerk FinClerk))
;                                   (and (= id3 id4) (= FinClerk POAdmin))
;                                   (and (= id3 id5) (= FinClerk POClerk))
;                                   (and (= id3 id6) (= FinClerk Client))))
;                         (a!21 (or (and (= id4 id7) (= FinClerk Manager))
;                                   (and (= id4 id1) (= FinClerk Manager))
;                                   (and (= id4 id2) (= FinClerk FinAdmin))
;                                   (and (= id4 id3) (= FinClerk FinClerk))
;                                   (and (= id4 id4) (= FinClerk POAdmin))
;                                   (and (= id4 id5) (= FinClerk POClerk))
;                                   (and (= id4 id6) (= FinClerk Client))))
;                         (a!22 (or (and (= id5 id7) (= FinClerk Manager))
;                                   (and (= id5 id1) (= FinClerk Manager))
;                                   (and (= id5 id2) (= FinClerk FinAdmin))
;                                   (and (= id5 id3) (= FinClerk FinClerk))
;                                   (and (= id5 id4) (= FinClerk POAdmin))
;                                   (and (= id5 id5) (= FinClerk POClerk))
;                                   (and (= id5 id6) (= FinClerk Client))))
;                         (a!23 (or (and (= id6 id7) (= FinClerk Manager))
;                                   (and (= id6 id1) (= FinClerk Manager))
;                                   (and (= id6 id2) (= FinClerk FinAdmin))
;                                   (and (= id6 id3) (= FinClerk FinClerk))
;                                   (and (= id6 id4) (= FinClerk POAdmin))
;                                   (and (= id6 id5) (= FinClerk POClerk))
;                                   (and (= id6 id6) (= FinClerk Client))))
;                         (a!24 (or (and (= id7 id7) (= FinClerk Manager))
;                                   (and (= id7 id1) (= FinClerk Manager))
;                                   (and (= id7 id2) (= FinClerk FinAdmin))
;                                   (and (= id7 id3) (= FinClerk FinClerk))
;                                   (and (= id7 id4) (= FinClerk POAdmin))
;                                   (and (= id7 id5) (= FinClerk POClerk))
;                                   (and (= id7 id6) (= FinClerk Client))))
;                         (a!25 (or (and (= id1 id7) (= FinAdmin Manager))
;                                   (and (= id1 id1) (= FinAdmin Manager))
;                                   (and (= id1 id2) (= FinAdmin FinAdmin))
;                                   (and (= id1 id3) (= FinAdmin FinClerk))
;                                   (and (= id1 id4) (= FinAdmin POAdmin))
;                                   (and (= id1 id5) (= FinAdmin POClerk))
;                                   (and (= id1 id6) (= FinAdmin Client))))
;                         (a!26 (>= (+ (role_level FinAdmin)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!27 (or (and (= id2 id7) (= FinAdmin Manager))
;                                   (and (= id2 id1) (= FinAdmin Manager))
;                                   (and (= id2 id2) (= FinAdmin FinAdmin))
;                                   (and (= id2 id3) (= FinAdmin FinClerk))
;                                   (and (= id2 id4) (= FinAdmin POAdmin))
;                                   (and (= id2 id5) (= FinAdmin POClerk))
;                                   (and (= id2 id6) (= FinAdmin Client))))
;                         (a!28 (or (and (= id3 id7) (= FinAdmin Manager))
;                                   (and (= id3 id1) (= FinAdmin Manager))
;                                   (and (= id3 id2) (= FinAdmin FinAdmin))
;                                   (and (= id3 id3) (= FinAdmin FinClerk))
;                                   (and (= id3 id4) (= FinAdmin POAdmin))
;                                   (and (= id3 id5) (= FinAdmin POClerk))
;                                   (and (= id3 id6) (= FinAdmin Client))))
;                         (a!29 (or (and (= id4 id7) (= FinAdmin Manager))
;                                   (and (= id4 id1) (= FinAdmin Manager))
;                                   (and (= id4 id2) (= FinAdmin FinAdmin))
;                                   (and (= id4 id3) (= FinAdmin FinClerk))
;                                   (and (= id4 id4) (= FinAdmin POAdmin))
;                                   (and (= id4 id5) (= FinAdmin POClerk))
;                                   (and (= id4 id6) (= FinAdmin Client))))
;                         (a!30 (or (and (= id5 id7) (= FinAdmin Manager))
;                                   (and (= id5 id1) (= FinAdmin Manager))
;                                   (and (= id5 id2) (= FinAdmin FinAdmin))
;                                   (and (= id5 id3) (= FinAdmin FinClerk))
;                                   (and (= id5 id4) (= FinAdmin POAdmin))
;                                   (and (= id5 id5) (= FinAdmin POClerk))
;                                   (and (= id5 id6) (= FinAdmin Client))))
;                         (a!31 (or (and (= id6 id7) (= FinAdmin Manager))
;                                   (and (= id6 id1) (= FinAdmin Manager))
;                                   (and (= id6 id2) (= FinAdmin FinAdmin))
;                                   (and (= id6 id3) (= FinAdmin FinClerk))
;                                   (and (= id6 id4) (= FinAdmin POAdmin))
;                                   (and (= id6 id5) (= FinAdmin POClerk))
;                                   (and (= id6 id6) (= FinAdmin Client))))
;                         (a!32 (or (and (= id7 id7) (= FinAdmin Manager))
;                                   (and (= id7 id1) (= FinAdmin Manager))
;                                   (and (= id7 id2) (= FinAdmin FinAdmin))
;                                   (and (= id7 id3) (= FinAdmin FinClerk))
;                                   (and (= id7 id4) (= FinAdmin POAdmin))
;                                   (and (= id7 id5) (= FinAdmin POClerk))
;                                   (and (= id7 id6) (= FinAdmin Client))))
;                         (a!33 (or (and (= id1 id7) (= POAdmin Manager))
;                                   (and (= id1 id1) (= POAdmin Manager))
;                                   (and (= id1 id2) (= POAdmin FinAdmin))
;                                   (and (= id1 id3) (= POAdmin FinClerk))
;                                   (and (= id1 id4) (= POAdmin POAdmin))
;                                   (and (= id1 id5) (= POAdmin POClerk))
;                                   (and (= id1 id6) (= POAdmin Client))))
;                         (a!34 (>= (+ (role_level POAdmin)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!35 (or (and (= id2 id7) (= POAdmin Manager))
;                                   (and (= id2 id1) (= POAdmin Manager))
;                                   (and (= id2 id2) (= POAdmin FinAdmin))
;                                   (and (= id2 id3) (= POAdmin FinClerk))
;                                   (and (= id2 id4) (= POAdmin POAdmin))
;                                   (and (= id2 id5) (= POAdmin POClerk))
;                                   (and (= id2 id6) (= POAdmin Client))))
;                         (a!36 (or (and (= id3 id7) (= POAdmin Manager))
;                                   (and (= id3 id1) (= POAdmin Manager))
;                                   (and (= id3 id2) (= POAdmin FinAdmin))
;                                   (and (= id3 id3) (= POAdmin FinClerk))
;                                   (and (= id3 id4) (= POAdmin POAdmin))
;                                   (and (= id3 id5) (= POAdmin POClerk))
;                                   (and (= id3 id6) (= POAdmin Client))))
;                         (a!37 (or (and (= id4 id7) (= POAdmin Manager))
;                                   (and (= id4 id1) (= POAdmin Manager))
;                                   (and (= id4 id2) (= POAdmin FinAdmin))
;                                   (and (= id4 id3) (= POAdmin FinClerk))
;                                   (and (= id4 id4) (= POAdmin POAdmin))
;                                   (and (= id4 id5) (= POAdmin POClerk))
;                                   (and (= id4 id6) (= POAdmin Client))))
;                         (a!38 (or (and (= id5 id7) (= POAdmin Manager))
;                                   (and (= id5 id1) (= POAdmin Manager))
;                                   (and (= id5 id2) (= POAdmin FinAdmin))
;                                   (and (= id5 id3) (= POAdmin FinClerk))
;                                   (and (= id5 id4) (= POAdmin POAdmin))
;                                   (and (= id5 id5) (= POAdmin POClerk))
;                                   (and (= id5 id6) (= POAdmin Client))))
;                         (a!39 (or (and (= id6 id7) (= POAdmin Manager))
;                                   (and (= id6 id1) (= POAdmin Manager))
;                                   (and (= id6 id2) (= POAdmin FinAdmin))
;                                   (and (= id6 id3) (= POAdmin FinClerk))
;                                   (and (= id6 id4) (= POAdmin POAdmin))
;                                   (and (= id6 id5) (= POAdmin POClerk))
;                                   (and (= id6 id6) (= POAdmin Client))))
;                         (a!40 (or (and (= id7 id7) (= POAdmin Manager))
;                                   (and (= id7 id1) (= POAdmin Manager))
;                                   (and (= id7 id2) (= POAdmin FinAdmin))
;                                   (and (= id7 id3) (= POAdmin FinClerk))
;                                   (and (= id7 id4) (= POAdmin POAdmin))
;                                   (and (= id7 id5) (= POAdmin POClerk))
;                                   (and (= id7 id6) (= POAdmin Client))))
;                         (a!41 (or (and (= id1 id7) (= Client Manager))
;                                   (and (= id1 id1) (= Client Manager))
;                                   (and (= id1 id2) (= Client FinAdmin))
;                                   (and (= id1 id3) (= Client FinClerk))
;                                   (and (= id1 id4) (= Client POAdmin))
;                                   (and (= id1 id5) (= Client POClerk))
;                                   (and (= id1 id6) (= Client Client))))
;                         (a!42 (>= (+ (role_level Client)
;                                      (* (- 1) (role_level ?W)))
;                                   0))
;                         (a!43 (or (and (= id2 id7) (= Client Manager))
;                                   (and (= id2 id1) (= Client Manager))
;                                   (and (= id2 id2) (= Client FinAdmin))
;                                   (and (= id2 id3) (= Client FinClerk))
;                                   (and (= id2 id4) (= Client POAdmin))
;                                   (and (= id2 id5) (= Client POClerk))
;                                   (and (= id2 id6) (= Client Client))))
;                         (a!44 (or (and (= id3 id7) (= Client Manager))
;                                   (and (= id3 id1) (= Client Manager))
;                                   (and (= id3 id2) (= Client FinAdmin))
;                                   (and (= id3 id3) (= Client FinClerk))
;                                   (and (= id3 id4) (= Client POAdmin))
;                                   (and (= id3 id5) (= Client POClerk))
;                                   (and (= id3 id6) (= Client Client))))
;                         (a!45 (or (and (= id4 id7) (= Client Manager))
;                                   (and (= id4 id1) (= Client Manager))
;                                   (and (= id4 id2) (= Client FinAdmin))
;                                   (and (= id4 id3) (= Client FinClerk))
;                                   (and (= id4 id4) (= Client POAdmin))
;                                   (and (= id4 id5) (= Client POClerk))
;                                   (and (= id4 id6) (= Client Client))))
;                         (a!46 (or (and (= id5 id7) (= Client Manager))
;                                   (and (= id5 id1) (= Client Manager))
;                                   (and (= id5 id2) (= Client FinAdmin))
;                                   (and (= id5 id3) (= Client FinClerk))
;                                   (and (= id5 id4) (= Client POAdmin))
;                                   (and (= id5 id5) (= Client POClerk))
;                                   (and (= id5 id6) (= Client Client))))
;                         (a!47 (or (and (= id6 id7) (= Client Manager))
;                                   (and (= id6 id1) (= Client Manager))
;                                   (and (= id6 id2) (= Client FinAdmin))
;                                   (and (= id6 id3) (= Client FinClerk))
;                                   (and (= id6 id4) (= Client POAdmin))
;                                   (and (= id6 id5) (= Client POClerk))
;                                   (and (= id6 id6) (= Client Client))))
;                         (a!48 (or (and (= id7 id7) (= Client Manager))
;                                   (and (= id7 id1) (= Client Manager))
;                                   (and (= id7 id2) (= Client FinAdmin))
;                                   (and (= id7 id3) (= Client FinClerk))
;                                   (and (= id7 id4) (= Client POAdmin))
;                                   (and (= id7 id5) (= Client POClerk))
;                                   (and (= id7 id6) (= Client Client)))))
;                     (and (or (and (= x!1 id7) (= ?W Manager))
;                              (and (= x!1 id1) (= ?W Manager))
;                              (and (= x!1 id2) (= ?W FinAdmin))
;                              (and (= x!1 id3) (= ?W FinClerk))
;                              (and (= x!1 id4) (= ?W POAdmin))
;                              (and (= x!1 id5) (= ?W POClerk))
;                              (and (= x!1 id6) (= ?W Client)))
;                          (or (and a!1 (not a!2) (executed_1 id1 t7_invokeO))
;                              (and a!3 (not a!2) (executed_1 id2 t7_invokeO))
;                              (and a!4 (not a!2) (executed_1 id3 t7_invokeO))
;                              (and a!5 (not a!2) (executed_1 id4 t7_invokeO))
;                              (and a!6 (not a!2) (executed_1 id5 t7_invokeO))
;                              (and a!7 (not a!2) (executed_1 id6 t7_invokeO))
;                              (and a!8 (not a!2) (executed_1 id7 t7_invokeO))
;                              (and a!9 (not a!10) (executed_1 id1 t7_invokeO))
;                              (and a!11 (not a!10) (executed_1 id2 t7_invokeO))
;                              (and a!12 (not a!10) (executed_1 id3 t7_invokeO))
;                              (and a!13 (not a!10) (executed_1 id4 t7_invokeO))
;                              (and a!14 (not a!10) (executed_1 id5 t7_invokeO))
;                              (and a!15 (not a!10) (executed_1 id6 t7_invokeO))
;                              (and a!16 (not a!10) (executed_1 id7 t7_invokeO))
;                              (and a!17 (not a!18) (executed_1 id1 t7_invokeO))
;                              (and a!19 (not a!18) (executed_1 id2 t7_invokeO))
;                              (and a!20 (not a!18) (executed_1 id3 t7_invokeO))
;                              (and a!21 (not a!18) (executed_1 id4 t7_invokeO))
;                              (and a!22 (not a!18) (executed_1 id5 t7_invokeO))
;                              (and a!23 (not a!18) (executed_1 id6 t7_invokeO))
;                              (and a!24 (not a!18) (executed_1 id7 t7_invokeO))
;                              (and a!25 (not a!26) (executed_1 id1 t7_invokeO))
;                              (and a!27 (not a!26) (executed_1 id2 t7_invokeO))
;                              (and a!28 (not a!26) (executed_1 id3 t7_invokeO))
;                              (and a!29 (not a!26) (executed_1 id4 t7_invokeO))
;                              (and a!30 (not a!26) (executed_1 id5 t7_invokeO))
;                              (and a!31 (not a!26) (executed_1 id6 t7_invokeO))
;                              (and a!32 (not a!26) (executed_1 id7 t7_invokeO))
;                              (and a!33 (not a!34) (executed_1 id1 t7_invokeO))
;                              (and a!35 (not a!34) (executed_1 id2 t7_invokeO))
;                              (and a!36 (not a!34) (executed_1 id3 t7_invokeO))
;                              (and a!37 (not a!34) (executed_1 id4 t7_invokeO))
;                              (and a!38 (not a!34) (executed_1 id5 t7_invokeO))
;                              (and a!39 (not a!34) (executed_1 id6 t7_invokeO))
;                              (and a!40 (not a!34) (executed_1 id7 t7_invokeO))
;                              (and a!41 (not a!42) (executed_1 id1 t7_invokeO))
;                              (and a!43 (not a!42) (executed_1 id2 t7_invokeO))
;                              (and a!44 (not a!42) (executed_1 id3 t7_invokeO))
;                              (and a!45 (not a!42) (executed_1 id4 t7_invokeO))
;                              (and a!46 (not a!42) (executed_1 id5 t7_invokeO))
;                              (and a!47 (not a!42) (executed_1 id6 t7_invokeO))
;                              (and a!48 (not a!42) (executed_1 id7 t7_invokeO)))
;                          (or (and a!1 (not a!2) (executed_1 id1 t8_invokeI))
;                              (and a!3 (not a!2) (executed_1 id2 t8_invokeI))
;                              (and a!4 (not a!2) (executed_1 id3 t8_invokeI))
;                              (and a!5 (not a!2) (executed_1 id4 t8_invokeI))
;                              (and a!6 (not a!2) (executed_1 id5 t8_invokeI))
;                              (and a!7 (not a!2) (executed_1 id6 t8_invokeI))
;                              (and a!8 (not a!2) (executed_1 id7 t8_invokeI))
;                              (and a!9 (not a!10) (executed_1 id1 t8_invokeI))
;                              (and a!11 (not a!10) (executed_1 id2 t8_invokeI))
;                              (and a!12 (not a!10) (executed_1 id3 t8_invokeI))
;                              (and a!13 (not a!10) (executed_1 id4 t8_invokeI))
;                              (and a!14 (not a!10) (executed_1 id5 t8_invokeI))
;                              (and a!15 (not a!10) (executed_1 id6 t8_invokeI))
;                              (and a!16 (not a!10) (executed_1 id7 t8_invokeI))
;                              (and a!17 (not a!18) (executed_1 id1 t8_invokeI))
;                              (and a!19 (not a!18) (executed_1 id2 t8_invokeI))
;                              (and a!20 (not a!18) (executed_1 id3 t8_invokeI))
;                              (and a!21 (not a!18) (executed_1 id4 t8_invokeI))
;                              (and a!22 (not a!18) (executed_1 id5 t8_invokeI))
;                              (and a!23 (not a!18) (executed_1 id6 t8_invokeI))
;                              (and a!24 (not a!18) (executed_1 id7 t8_invokeI))
;                              (and a!25 (not a!26) (executed_1 id1 t8_invokeI))
;                              (and a!27 (not a!26) (executed_1 id2 t8_invokeI))
;                              (and a!28 (not a!26) (executed_1 id3 t8_invokeI))
;                              (and a!29 (not a!26) (executed_1 id4 t8_invokeI))
;                              (and a!30 (not a!26) (executed_1 id5 t8_invokeI))
;                              (and a!31 (not a!26) (executed_1 id6 t8_invokeI))
;                              (and a!32 (not a!26) (executed_1 id7 t8_invokeI))
;                              (and a!33 (not a!34) (executed_1 id1 t8_invokeI))
;                              (and a!35 (not a!34) (executed_1 id2 t8_invokeI))
;                              (and a!36 (not a!34) (executed_1 id3 t8_invokeI))
;                              (and a!37 (not a!34) (executed_1 id4 t8_invokeI))
;                              (and a!38 (not a!34) (executed_1 id5 t8_invokeI))
;                              (and a!39 (not a!34) (executed_1 id6 t8_invokeI))
;                              (and a!40 (not a!34) (executed_1 id7 t8_invokeI))
;                              (and a!41 (not a!42) (executed_1 id1 t8_invokeI))
;                              (and a!43 (not a!42) (executed_1 id2 t8_invokeI))
;                              (and a!44 (not a!42) (executed_1 id3 t8_invokeI))
;                              (and a!45 (not a!42) (executed_1 id4 t8_invokeI))
;                              (and a!46 (not a!42) (executed_1 id5 t8_invokeI))
;                              (and a!47 (not a!42) (executed_1 id6 t8_invokeI))
;                              (and a!48 (not a!42) (executed_1 id7 t8_invokeI)))))))
;           (a!19 (not (or (not (= x!2 Action!val!0)) (not (= x!1 Id!val!5)))))
;           (a!20 (or (not (= x!2 Action!val!1))
;                     (not (or (= x!1 Id!val!6) (= x!1 Id!val!0) (= x!1 Id!val!3)))))
;           (a!21 (not (or (= x!1 Id!val!6)
;                          (= x!1 Id!val!0)
;                          (= x!1 Id!val!2)
;                          (= x!1 Id!val!1)))))
;     (let ((a!8 (not (or (not (= x!2 Action!val!4))
;                         (not (= x!1 Id!val!5))
;                         (not (or a!1 a!2 a!3 a!4 a!5 a!6 a!7)))))
;           (a!16 (or (not (= x!2 Action!val!5))
;                     (not (or (= x!1 Id!val!6)
;                              (= x!1 Id!val!0)
;                              (= x!1 Id!val!4)
;                              (= x!1 Id!val!3)))
;                     (not (or a!1 a!2 a!3 a!4 a!5 a!6 a!7))
;                     (not (or a!9 a!10 a!11 a!12 a!13 a!14 a!15))))
;           (a!18 (or (not (= x!2 Action!val!8))
;                     (not (or (= x!1 Id!val!6) (= x!1 Id!val!0) (= x!1 Id!val!1)))
;                     (not a!17)))
;           (a!22 (not (or (not (= x!2 Action!val!6)) a!21)))
;           (a!23 (not (or (not (= x!2 Action!val!7)) a!21))))
;       (or a!8 (not a!16) (not a!18) a!19 (not a!20) a!22 a!23))))
;   (define-fun k!25 ((x!1 Role)) Role
;     (ite (= x!1 Role!val!1) Role!val!1
;     (ite (= x!1 Role!val!2) Role!val!2
;     (ite (= x!1 Role!val!3) Role!val!3
;     (ite (= x!1 Role!val!4) Role!val!4
;     (ite (= x!1 Role!val!5) Role!val!5
;       Role!val!0))))))
;   (define-fun role2int ((x!1 Role)) Int
;     (role2int!29 (k!25 x!1)))
;   (define-fun role_permission_assign ((x!1 Role) (x!2 Permission)) Bool
;     (let ((a!1 (not (or (not (= x!1 Role!val!4)) (not (= x!2 Permission!val!2)))))
;           (a!2 (not (or (not (= x!1 Role!val!2)) (not (= x!2 Permission!val!3)))))
;           (a!3 (or (not (= x!1 Role!val!3))
;                    (not (or (= x!2 Permission!val!0) (= x!2 Permission!val!2)))))
;           (a!4 (or (not (= x!1 Role!val!1))
;                    (not (or (= x!2 Permission!val!4) (= x!2 Permission!val!3)))))
;           (a!5 (or (not (= x!1 Role!val!5))
;                    (not (or (= x!2 Permission!val!5) (= x!2 Permission!val!1)))))
;           (a!6 (or (not (= x!1 Role!val!0))
;                    (not (or (= x!2 Permission!val!0)
;                             (= x!2 Permission!val!2)
;                             (= x!2 Permission!val!3)
;                             (= x!2 Permission!val!4))))))
;       (or a!1 a!2 (not a!3) (not a!4) (not a!5) (not a!6))))
;   (define-fun action2int ((x!1 Action)) Int
;     (action2int!30 (k!24 x!1)))
; )
```

以下の式のような量化子が大量に含まれているため、このベンチマークで非常に有効です：
```lisp
forall x.  p(x) = ....
```

入力式がネストされた量化子を含んでいない場合、Z3 モデルファインダはより効率的です。あなたの式に対して当てはまらない場合は、オプションを使用することができます：
```lisp
(set-option :smt.pull-nested-quantifiers true)
```

論文 [SEM: a system for enumerating models](http://academic.research.microsoft.com/Paper/615910.aspx) から引用される以下のチャレンジ問題は、Z3 によって 1 秒未満で充足不能であることが証明されています：
```lisp
(set-option :smt.mbqi true)
(declare-sort S)
(declare-fun g (S S) S)
(declare-fun f (S S) S)
(declare-const a S)
(declare-const b S)

(assert (forall ((x S) (y S))
                (= (g (f x y) (f x x)) x)))
(assert (forall ((x S) (y S))
                (= (f (g x y) (g x x)) x)))
(assert (forall ((x S) (y S) (z S))
                (= (g (g x y) z) (g (g y z) x))))
(assert (forall ((x S) (y S) (z S))
                (= (f (f x y) z) (f (f y z) x))))
(assert (distinct (g a (f b a)) (f a (g b a))))
(check-sat)

; Result ---
; unsat
```



## <a name="conclusion"> Conclusion
Z3 は、多くのソフトウェアのテスト、分析、検証用途で使用される効率的な定理証明器です。このチュートリアルでは、テキスト インターフェースを使用して、その主な機能をカバーしました。なお、ほとんどのアプリケーションは、これらの機能にアクセスするには、Z3 プログラム [API](https://github.com/Z3Prover/z3/wiki/Documentation) を使用します。



## <a name="tutorials"> tutorials
* [strategies](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$strategies)
* [fixedpoints](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$fixedpoints)
* [sequences](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$sequences)
* [guide](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$guide)





---
1. <a name="footnote1" />型の総称。C# で言うと「int 型の型は Type よ」≒「int 型のソートは Type よ」みたいな。
2. <a name="footnote2" />命題で出てくる「ならば」のことらしい。
3. <a name="footnote3" />アリストテレスの三段論法。
