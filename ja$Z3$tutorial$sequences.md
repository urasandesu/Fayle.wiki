# Strings and Sequences in Z3
[RiSE4fun にある Z3 のガイド](http://rise4fun.com/Z3/tutorial/sequences)の適当日本語訳。

1. [Introduction](#introduction)
2. [Strings](#strings)
3. [Sequences](#sequences)
4. [Regular Expressions](#regular_expressions)
5. [tutorials](#tutorials)



## <a name="introduction"> Introduction
このセクションでは、文字列、シーケンス、および正規表現の Z3 での取り扱いを説明しています。Z3 は、文字列、シーケンス、および正規表現を使用する制約上で、充足可能性をチェックするための文字列定数と専用のソルバーを使用するビルトインサポートを提供しています。（現在の）専用ソルバーは、式の自明でないクラスに対する充足可能性を確立することを可能としますが、決定処理からかけ離れていることに注意してください：Z3 は（完全な手続きが存在するにもかかわらず）、不完全なヒューリスティック ソルバーを使用して文字列の等価性だけを解き、長さとシーケンス（と正規表現）の完全な組み合わせは、どのみち決定可能にはなりません。Z3 では、文字列はシーケンスの特殊なケースであり、[現在は SMT-LIB におけるシーケンス上の旧案](http://research.microsoft.com/en-us/people/nbjorner/smtlibstr.pdf)として記載されています。文字列や正規表現の形式は、[CVC4](http://cvc4.cs.nyu.edu/wiki/Strings) のものと最も互換性があります。[Z3Str2](https://sites.google.com/site/z3strsolver/download)は、2013 年以降、別のディストリビューションとして利用されていることに注意してください。これは、文字列の等式を解決するための剪定効果的な探索空間を提供するアルゴリズムが含まれています。文字列は、8 ビットのビットベクトルのシーケンスです。また、Z3 は、任意の種類のシーケンスにわたる制約を許可しています。



## <a name="strings"> Strings
### 組み込みの型と定数
名前 `String` は、文字列ソートのための組み込みの名前です。なお、文字列リテラルは、引用符で区切られたリテラルとして直接入力できます。次の例では、`a` と `b` の連結文字列と "abc" の後 `b` が続く連結文字列が等しいものがあるかどうかを尋ねています：
```lisp
(declare-const a String)
(declare-const b String)
(assert (= (str.++ b a) (str.++ "abc" b)))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun b () String
;     "")
;   (define-fun a () String
;     "abc")
; )
```


### 文字列リテラル
Z3 は、SMT-LIB 2.5 の文字列リテラルの提案フォーマットに従っています。従って、文字列は二重引用符で囲まれています。文字列リテラル内の二つ隣接する二重引用符のシーケンスは、二重引用符のエスケープシーケンスとして使用されます。ですから、例えば `"quote ""me"" on this"` は、文字列の `quote "me" on this` に相当します。他の文字は、文字列の一部として扱われます。例えば、文字列内の改行は、改行文字として扱われます。

非 ASCII 文字を表すため、Z3 は、`HH` が 8 ビット文字のエンコーディングである 2 つの 16 進数（文字は 0-9、a-f、A-F が利用可）シーケンス `\xHH` を扱います。また、以下のエスケープシーケンスは、それらの ASCII エスケープ エンコーディングに対応しています：
```
\a \b \f \n \r \t \v
```

他の文字と \ の組み合わせは、単に文字 \ として扱われることに注意してください。次の例では、改行文字を入力する 3 つの方法を示しています：
```lisp
(define-const a String "\x0a")
(define-const b String 
"
")
(define-const c String "\n")
(simplify (= a b))
(simplify (= a c))
(simplify (str.++ a b c))

; Result ---
; true
; true
; "\n\n\n"
```


### 操作
利用可能な文字列操作の概要から始めてみましょう：

| 操作                             | 説明                                                       | 
|--------------------------------|----------------------------------------------------------| 
| `(str.++ a b c)`               | 1つまたは複数の文字列の文字列の連結。                                      | 
| `(str.len s)`                  | 文字列の長さ。整数を返します。                                          | 
| `(str.substr s offset length)` | `offset` で `s` の部分文字列を取得します。                             | 
| `(str.indexof s sub)`          | `s` がある `sub` の最初の位置を取得します。存在しない場合は -1 を返します。            | 
| `(str.indexof s sub offset)`   | `offset` 後、`s` がある `sub` の最初の位置を取得します。存在しない場合は -1 を返します。 | 
| `(str.at s offset)`            | `s` の `offset` 位置での長さ 1 のサブストリングです。                      | 
| `(str.contains s sub)`         | サブストリング `sub` に `s` が含まれているかどうかを判定します。                   | 
| `(str.prefixof pre s)`         | `pre` が `s` のプレフィックスかどうかを判定します。                          | 
| `(str.suffixof suf s)`         | `suf` が `s` のサフィックスかどうかを判定します。                           | 
| `(str.replace s src dst)`      | `s` の最初の `src` を `dst` で置き換えます。                          | 
| `(str.to.int s)`               | 文字列 `s` でエンコードされた数字を取得します（基本的な書き換えのみ）。                   | 
| `(int.to.str i)`               | 数字 `i` でエンコードされた文字列を取得します（基本的な書き換えのみ）。                   | 

`(str.indexof s offset)` は、`(str.indexof s offset 0)` の短縮形であることに注意してください。

一部の操作は、特定の引数で未定義の振る舞いを持ちます。例えば、`(str.at s i)` は、負または `(- (str.len s) 1)` を超えてのいずれかのインデックスの制約を受けつけません。また、`(str.substr s offset length)` は、`offset` が `s` における位置の範囲外、`length` が負数、もしくは `offset+length` が `s` の長さを超えている場合に未定義となります。


### 例
基本的な文字列操作です：
```lisp
(simplify (str.++ (str.at "abc" 1) (str.at "abc" 0)))
(simplify (str.indexof "abcabc" "a"))
(simplify (str.indexof "abcabc" "a" 1))
(simplify (str.substr "xxabcyy" 2 3))

; Result ---
; "ba"
; 0
; 3
; "abc"
```

文字列は、2 種類の文字を重複させられません：
```lisp
(declare-const a String)
(assert (= (str.++ a "b") (str.++ "a" a)))
(check-sat)

; Result ---
; unsat
```

文字列 `a`、`b`、`c` は、自明ではない重複を持ちます：
```lisp
(declare-const a String)
(declare-const b String)
(declare-const c String)
(assert (= (str.++ a b) "abcd"))
(assert (= (str.++ b c) "cdef"))
(assert (not (= b "")))
(check-sat)

; Result ---
; sat
```

`a` への長さがせいぜい 2 の解があります：
```lisp
(declare-const a String)
(declare-const b String)
(assert (= (str.++ "abc" a) (str.++ b "cef")))
(assert (<= (str.len a) 2))
(check-sat)

; Result ---
; sat
```

`a` への `"a"` のシーケンスではない解があります：
```lisp
(declare-const a String)
(declare-const b String)
(declare-const c String)
(assert (= (str.++ a "ab" b) (str.++ b "ba" c)))
(assert (= c (str.++ a b)))
(assert (not (= (str.++ a "a") (str.++ "a" a))))
(check-sat)
(get-model)

; sat
; (model 
;   (define-fun b () String
;     "")
;   (define-fun a () String
;     "b")
;   (define-fun c () String
;     "b")
; )
```

含む、は推移的です：
```lisp
(declare-const a String)
(declare-const b String)
(declare-const c String)
(assert (str.contains a b))
(assert (str.contains b c))
(assert (not (str.contains a c)))
(check-sat)

; Result ---
; unsat
```

しかし、封じ込めは線形順序ではありません：
```lisp
(declare-const a String)
(declare-const b String)
(declare-const c String)
(assert (str.contains a b))
(assert (str.contains a c))
(assert (not (str.contains b c)))
(assert (not (str.contains c b)))
(check-sat)
(get-model)

; Result ---
; sat
; (model 
;   (define-fun b () String
;     "!1!")
;   (define-fun a () String
;     "!0!!1!")
;   (define-fun c () String
;     "!0!")
; )
```

任意の文字列は、`a` にその長さを足したプレフィックスとサフィックスに等しいです：
```lisp
(declare-const a String)
(declare-const b String)
(declare-const c String)
(assert (str.prefixof b a))
(assert (str.suffixof c a))
(assert (= (str.len a) (+ (str.len b) (str.len c))))
(assert (not (= a (str.++ b c))))
(check-sat)

; Result ---
; unsat
```



## <a name="sequences"> Sequences
ソート コンストラクタ `Seq` は、任意の基本的なソートとして、シーケンスを作成するために使用することができます。例えば、`(Seq Int)` は整数のシーケンス、`(Seq (_ BitVec 8))` は `String` の定義です。


### 操作
ほとんどの文字列操作は、シーケンスのものと対応しています。単位シーケンスと、基本的なソートとして空のシーケンスを作成するための操作があります：

| 操作                              | 説明                                                       | 
|---------------------------------|----------------------------------------------------------| 
| `(seq.unit elem)`               | 単一要素 `elem` のシーケンス。                                      | 
| `(as seq.empty (Seq Int))`      | 整数の空のシーケンス。                                              | 
| `(seq.++ a b c)`                | 1 つ以上のシーケンスの連結。                                          | 
| `(seq.len s)`                   | シーケンスの長さ。整数を返します。                                        | 
| `(seq.extract s offset length)` | `offset` で `s` のサブシーケンスを取得します。                           | 
| `(seq.indexof s sub)`           | `s` がある `sub` の最初の位置を取得します。存在しない場合は -1 を返します。            | 
| `(seq.indexof s sub offset)`    | `offset` 後、`s` がある `sub` の最初の位置を取得します。存在しない場合は -1 を返します。 | 
| `(seq.at s offset)`             | `s` の `offset` 位置での長さ 1 のサブシーケンスです。                      | 
| `(seq.contains s sub)`          | サブシーケンス `sub` に `s` が含まれているかどうかを判定します。                   | 
| `(seq.prefixof pre s)`          | `pre` が `s` のプレフィックスかどうかを判定します。                          | 
| `(seq.suffixof suf s)`          | `suf` が `s` のサフィックスかどうかを判定します。                           | 
| `(seq.replace s src dst)`       | `s` の最初の `src` を `dst` で置き換えます。                          | 


### 例
位置 8 またはそれ以降に `b` を挿入しますが、文字列の長さは 10 以上の時、その結果の文字列は同じ長さであり、位置 8 と位置 9 の文字のいずれも変更されません：
```lisp
(declare-const s (Seq Int))
(declare-const t (Seq Int))
(declare-const j Int)
(declare-const b Int)

(assert (<= 10 (seq.len s)))
(assert (<= 8 j))
(assert (< j (seq.len s)))
(assert (= t (seq.++ (seq.extract s 0 j) (seq.unit b) (seq.extract s (+ j 1) (- (seq.len s) j 1)))))
(push)
(assert (not (= (seq.unit b) (seq.at t j))))
(check-sat)
(pop)
(push)
(assert (not (= (seq.len s) (seq.len t))))
(check-sat)
(pop)
(push)
(assert (not (= (seq.at s 8) (seq.at t 8))))
(assert (not (= (seq.at s 9) (seq.at t 9))))
(check-sat)
(pop)

; Result ---
; unsat
; unsat
; unsat
```



## <a name="regular_expressions"> Regular Expressions
ソート コンストラクタ `RegEx` は、引数として、シーケンス型を取ります。文字列のための正規表現の集合は、`(RegEx String)` のようになります。


### 操作
| 操作                      | 説明                                        | 
|-------------------------|-------------------------------------------| 
| `(str.to.re s)`         | `s` を受理する正規表現に文字列を変換します。                  | 
| `(str.in.re s r)`       | 文字列 `s` は `r` によって生成された言語であるかどうかを判定します。   | 
| `re.allchar`            | 全ての文字を受理する正規表現です。                         | 
| `re.nostr`              | 全ての文字を拒否する正規表現です。                         | 
| `(re.range ch1 ch2)`    | `ch1` と `ch2` の文字範囲です。                    | 
| `(re.++ r1 r2 r3)`      | 正規表現の連結です。                                | 
| `(re.* r)`              | クリーネ閉包です。                                 | 
| `(re.+ r)`              | クリーネ プラスです。                               | 
| `(re.opt r)`            | ゼロまたは 1 回の `r` の使用です。                     | 
| `((_ re.loop lo hi) r)` | `lo` から `hi` までの `r` の繰り返しです。             | 
| `(re.union r1 r2)`      | 正規表現の論理和です。                               | 
| `(re.inter r1 r2)`      | 正規表現の論理積です。                               | 
| `(seq.to.re s)`         | `s` を受理する正規表現にシーケンスを変換します。                | 
| `(seq.in.re s r)`       | シーケンス `s` は `r` によって生成された言語であるかどうかを判定します。 | 
| `(as re.all R)`         | すべてのシーケンスを受理するソート `R` の正規表現です。            | 
| `(as re.empty R)`       | すべてのシーケンスを拒否するソート `R` の正規表現です。            | 

`re.range` 演算子は、各一文字で表された二つの文字を期待します。例えば、`(str.range "a" "\xff")` は文字列の有効は範囲であり、`(str.range "aa" "")` はいずれの指定範囲にも関連付けられていないものになります。

CVC4 のフォーマットとの互換性を追加するために、Z3 は `(re.loop r lo hi)` の形の表現も受理します。Z3 は、`lo` と `hi` が整数の時に限り、これらの項を意味のあるものとして理解します。


### 正規表現の期待すること・しないこと
Z3 は、非決定性有限オートマトンに正規表現を変換し、それが制約を満たすよう、シンボリック文字列およびシーケンス上でメンバーシップの制約を拡張します。このアプローチは、多くのメンバーシップと非メンバーシップの制約に対し動作しますが、完全な処理ではありません（そして、シンボリック文字列上に他の制約がある場合には、さらに完全さは弱まります）。また、正規表現は、シンボリックなシーケンスを処理しません（非正規言語を表現することができるためです）。したがって、`(str.to.re s)` の文字列 `s` は、文字列リテラルでなければなりません。正規表現上、等式で式を書くことができますが、Z3 が何もしないという機会は、理解しがたいものになります。そのため、今のところ、`(str.in.re s r)` 形式の制約での正規表現だけを使用するようにしてください。


### 例
長さ 2 の `a` 文字列は、最大 3 回繰り返し、最大長は 6 です：
```lisp
(declare-const a String)
(push)
(set-info :status sat)
(assert (str.in.re a ((_ re.loop 1 3) (str.to.re "ab"))))
(assert (= (str.len a) 6))
(check-sat)
(get-model)
(pop)

(push)
(set-info :status unsat)
(assert (str.in.re a ((_ re.loop 1 3) (str.to.re "ab"))))
(assert (> (str.len a) 6))
(check-sat)
(pop)

; Result ---
; sat
; (model 
;   (define-fun a () String
;     "ababab")
; )
; unsat
```




## <a name="tutorials"> tutorials
* [strategies](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$strategies)
* [fixedpoints](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$fixedpoints)
* [sequences](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$sequences)
* [guide](https://github.com/urasandesu/Fayle/wiki/ja$Z3$tutorial$guide)





---
