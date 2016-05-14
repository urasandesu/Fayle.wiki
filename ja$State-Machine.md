[Z3 4.3: get complete model - Stack Overflow](http://stackoverflow.com/questions/14524316/z3-4-3-get-complete-model) で話題に出てくる簡単なサンプルを理解する。

スレッドに出てくる permalink は全部動かないので、とりあえず動くようにしたものがこちら：
```lisp
(set-option :model_evaluator.completion true)

(declare-datatypes () ((Floor Ground First)))
(declare-datatypes () ((Elevator Elevator0 Elevator1 Elevator2)))
(declare-fun floor (Elevator) Floor)
(declare-datatypes () ((Action Action0 Action1)))
(declare-datatypes () ((Operation Up Down)))
(declare-fun op (Action) Operation)
(declare-sort Person 0)
(declare-fun subject (Action) Person)
(define-fun I ((x Elevator)) Bool
  (= Ground (floor x)))
(define-fun T1 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Up (op a)) (= Ground (floor x)) (= First (floor x1))))
(define-fun T2 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Down (op a)) (= First (floor x)) (= Ground (floor x1))))
(define-fun T ((a Action) (x Elevator) (x1 Elevator)) Bool
 (or (T1 a x x1) (T2 a x x1)))

(assert (I Elevator0))
(assert (T Action0 Elevator0 Elevator1))
(assert (T Action1 Elevator1 Elevator2))
(check-sat)
(eval (subject Action0) :completion true)
(get-model)

; Result ---
; sat
; Person!val!0
; (model 
;   (define-fun floor ((x!1 Elevator)) Floor
;     (ite (= x!1 Elevator0) Ground
;     (ite (= x!1 Elevator1) First
;     (ite (= x!1 Elevator2) Ground
;       Ground))))
;   (define-fun op ((x!1 Action)) Operation
;     (ite (= x!1 Action0) Up
;     (ite (= x!1 Action1) Down
;       Up)))
;   (define-fun subject ((x!1 Action)) Person
;     Person!val!0)
; )
```

コメントを入れてみる：
```lisp
(set-option :model_evaluator.completion true)

; 階
(declare-datatypes () ((Floor Ground First)))
; エレベーター状態。状態 0、状態 1、状態 2
(declare-datatypes () ((Elevator Elevator0 Elevator1 Elevator2)))
; エレベーターがいる階を返す関数
(declare-fun floor (Elevator) Floor)
; 操作状態。状態 0、状態 1
(declare-datatypes () ((Action Action0 Action1)))
; 操作
(declare-datatypes () ((Operation Up Down)))
; 行った操作を返す関数
(declare-fun op (Action) Operation)
; 人
(declare-sort Person 0)
; 行った操作の人を返す関数。
(declare-fun subject (Action) Person)
; I は Initialize の I っぽい。
(define-fun I ((x Elevator)) Bool
  (= Ground (floor x)))
; T は Transition の T っぽい。遷移 1。「上へまいりまーす」を表したもの。
(define-fun T1 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Up (op a)) (= Ground (floor x)) (= First (floor x1))))
; 遷移 2。「下へまいりまーす」を表したもの。
(define-fun T2 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Down (op a)) (= First (floor x)) (= Ground (floor x1))))
; 遷移全体。遷移は、遷移 1 もしくは 遷移 2 しか無いよ！って気持ち。
(define-fun T ((a Action) (x Elevator) (x1 Elevator)) Bool
  (or (T1 a x x1) (T2 a x x1)))

; エレベーター状態 0 は初期状態だよ。
(assert (I Elevator0))
; 操作状態が 状態 0 っていうのは、エレベーター状態を 状態 0 から 状態 1 にするものだよ。
(assert (T Action0 Elevator0 Elevator1))
; 操作状態が 状態 1 っていうのは、エレベーター状態を 状態 1 から 状態 2 にするものだよ。
(assert (T Action1 Elevator1 Elevator2))
(check-sat)
(eval (subject Action0) :completion true)
(get-model)
```


### ポイント？
* 状態マシンとして欲しいモデルを、「状態を渡すと結果を出力する関数」として宣言する（この例だと `floor`）。
* イベント変換はあってもなくてもいい。
* 初期状態を定義する。
* イベントが起こった時、どの状態からどの状態に遷移するかをアサートする。

もうちょっとスッキリさせたの：
```lisp
(declare-datatypes () ((Floor Ground First)))
(declare-datatypes () ((Elevator Elevator0 Elevator1)))
(declare-datatypes () ((Operation Up Down)))

(declare-fun floor (Elevator) Floor)

(define-fun I ((x Elevator)) Bool
  (= Ground (floor x)))
(define-fun T1 ((op Operation) (x Elevator) (x1 Elevator)) Bool
  (and (= Up op) (= Ground (floor x)) (= First (floor x1))))
(define-fun T2 ((op Operation) (x Elevator) (x1 Elevator)) Bool
  (and (= Down op) (= First (floor x)) (= Ground (floor x1))))
(define-fun T ((op Operation) (x Elevator) (x1 Elevator)) Bool
  (or (T1 op x x1) (T2 op x x1)))
(assert (I Elevator0))
(assert (T Up Elevator0 Elevator1))
(assert (T Down Elevator1 Elevator0))

(check-sat)
(get-model)
(exit)

; Result ---
; sat
; (model 
;   (define-fun floor ((x!1 Elevator)) Floor
;     (ite (= x!1 Elevator0) Ground
;     (ite (= x!1 Elevator1) First
;       Ground)))
; )

```

あれ？このモデルだと、状態にしか反応しないじゃん :scream:


### 付録 1: Person ソート、不要じゃね？
[1 つ目の回答の指摘](http://stackoverflow.com/a/14525498/1207904)にもあるけど本来は不要。Person ソートに関係しないところ抜き出したものが以下：
```lisp
(declare-datatypes () ((Floor Ground First)))
(declare-datatypes () ((Elevator Elevator0 Elevator1 Elevator2)))
(declare-fun floor (Elevator) Floor)
(declare-datatypes () ((Action Action0 Action1)))
(declare-datatypes () ((Operation Up Down)))
(declare-fun op (Action) Operation)
(define-fun I ((x Elevator)) Bool
  (= Ground (floor x)))
(define-fun T1 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Up (op a)) (= Ground (floor x)) (= First (floor x1))))
(define-fun T2 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Down (op a)) (= First (floor x)) (= Ground (floor x1))))
(define-fun T ((a Action) (x Elevator) (x1 Elevator)) Bool
  (or (T1 a x x1) (T2 a x x1)))

(assert (I Elevator0))
(assert (T Action0 Elevator0 Elevator1))
(assert (T Action1 Elevator1 Elevator2))
(check-sat)
(get-model)
(exit)

; Result ---
; sat
; (model 
;   (define-fun floor ((x!1 Elevator)) Floor
;     (ite (= x!1 Elevator0) Ground
;     (ite (= x!1 Elevator1) First
;     (ite (= x!1 Elevator2) Ground
;       Ground))))
;   (define-fun op ((x!1 Action)) Operation
;     (ite (= x!1 Action0) Up
;     (ite (= x!1 Action1) Down
;       Up)))
; )
```


### 付録 2: エレベーター状態、多すぎね？
状態 0 と 状態 2 が被ってるので、状態 2 が無くても充足可能。
```lisp
(declare-datatypes () ((Floor Ground First)))
(declare-datatypes () ((Elevator Elevator0 Elevator1)))
(declare-fun floor (Elevator) Floor)
(declare-datatypes () ((Action Action0 Action1)))
(declare-datatypes () ((Operation Up Down)))
(declare-fun op (Action) Operation)
(define-fun I ((x Elevator)) Bool
  (= Ground (floor x)))
(define-fun T1 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Up (op a)) (= Ground (floor x)) (= First (floor x1))))
(define-fun T2 ((a Action) (x Elevator) (x1 Elevator)) Bool
  (and (= Down (op a)) (= First (floor x)) (= Ground (floor x1))))
(define-fun T ((a Action) (x Elevator) (x1 Elevator)) Bool
  (or (T1 a x x1) (T2 a x x1)))

(assert (I Elevator0))
(assert (T Action0 Elevator0 Elevator1))
(assert (T Action1 Elevator1 Elevator0))
(check-sat)
(get-model)
(exit)

; Result ---
; sat
; (model 
;   (define-fun op ((x!1 Action)) Operation
;     (ite (= x!1 Action0) Up
;     (ite (= x!1 Action1) Down
;       Up)))
;   (define-fun floor ((x!1 Elevator)) Floor
;     (ite (= x!1 Elevator0) Ground
;     (ite (= x!1 Elevator1) First
;       Ground)))
; )
```

まあ、なんにせよおかしい :worried:

