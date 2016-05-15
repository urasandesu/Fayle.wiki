[Building a Primitive State Machine in Haskell](http://daniel-levin.github.io/2015/01/19/primitive-state-machine-in-haskell.html) の例を、Z3 使って逆算してみる試み。
```lisp
(declare-datatypes () ((State S0 S1 S2)))

(declare-fun next (State String) State)
(define-fun transit ((cs State) (xs String) (ns State)) Bool
  (= (next cs xs) ns))
(assert (transit S0 "a" S1))
(assert (transit S0 "b" S2))
(assert (transit S1 "a" S2))
(assert (transit S1 "b" S0))
(assert (transit S2 "a" S0))
(assert (transit S2 "b" S2))

(declare-const xsn String)
(assert (< 0 (str.len xsn)))
(assert (not (str.in.re xsn (re.+ (re.range "a" "b")))))
(assert (forall ((cs State)) (transit cs xsn S0)))

(check-sat)
(get-model)

(eval (let ((xs (next S0 "a")))
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "a")))))))

(eval (let ((xs (next S0 "a")))
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "b"))) 
      (let ((xs (next xs "b"))) 
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "a")))))))))))))

(eval (let ((xs (next S0 "b")))
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "b"))) 
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "b"))) 
      (let ((xs (next xs "a"))) 
      (let ((xs (next xs "b"))) 
      (let ((xs (next xs "a"))))))))))))

; 本当は↓みたいにやりたいけどエラーになっちゃう。
; (define-fun str.lastsubstr ((xs String) (offset Int)) String
;   (str.substr xs offset (- (str.len xs) offset)))
; (define-fun-rec accepts ((s State) (xs String)) Bool
;   (ite (= (str.len xs) 1) (= (next s xs) S2)
;   (ite (= (str.len xs) 0) false
;   (accepts (next s (str.at xs 0)) (str.lastsubstr xs 1)))))
; (define-fun decide ((xs String)) Bool
;   (accepts S0 xs))
; 
; (eval (decide "aaa"))
; (eval (decide "aaaabbaaa"))
; (eval (decide "babababa"))

; Result ---
; sat
; (model 
;   (define-fun xsn () String
;     "\x00")
;   (define-fun next ((x!1 State) (x!2 String)) State
;     (ite (and (= x!1 S0) (= x!2 "a")) S1
;     (ite (and (= x!1 S0) (= x!2 "b")) S2
;     (ite (and (= x!1 S1) (= x!2 "a")) S2
;     (ite (and (= x!1 S2) (= x!2 "b")) S2
;       S0)))))
; )
; S0
; S2
; S0
```


### ポイント？
* Z3 は、2016/05/16 現在、再帰的な関数定義に完全に対応してない<sup>[1](#footnote1)</sup>。
* 量化子とか組み合わせてモデルを求めようにも、複雑なものだとすぐ計算時間が爆発しちゃう。ループみたいなのは経験的な方法で展開するしかない。





---
1. <a name="footnote1" />[support for smt-lib standard version 2.5 · Issue #352 · Z3Prover/z3](https://github.com/Z3Prover/z3/issues/352) とか参照。SMT-Lib 2.5 規格では定義されてるみたいなのでそのうち実装はされそう。ちなみに、コメントにある `define-rec-fun` と `define-rec-funs` は間違いで、正しくは `define-fun-rec` と `define-funs-rec`。また、使うと "WARNING: recursive functions are currently only partially supported: they are translated into recursive equations without special handling" の警告メッセージが出る。
