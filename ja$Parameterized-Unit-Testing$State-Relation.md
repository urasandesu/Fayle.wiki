# Parameterized Unit Testing / State Relation
[State Relation](http://pexforfun.com/Page.aspx#46837aed-b255-4008-918a-c5cb318093f4/8c72ec26-d681-47e5-aa42-611ed6e047d8) にあるサンプルをエンコードしてみるテスト。  
ただし、素のままだと `PexAssert` みたいなの準備しなきゃいけなくなるから、ちょっと改変。



## StateRelation
[StateRelation](http://pexforfun.com/default.aspx?language=CSharp&code=IAJtUMFOhDAQvfMV457gwg8QD8aol92EhESPpsCwO7G0pB1gWcO%2f20IFox5K6bw3b9683pI6QzFZxjaL_n9eJ6qMtrrhNMdr_mxEi6M2H1nU9aWkCioprIXc6LOD4DMCCIBlwe4aNNWQ97ebxJgUw5AsJAA2U%2fgDOE1HsgzSf_5B4RgqcZIFhofSh7qOh61EDcRL_VErFqSsw5KAOfmL0eMi9XStsGPSKj4YlIKxvjsEkRkaUkLK3Yll47fuKufDLVxMbandNq9C9pi_IOeCL25eTV6wWMi7SQdYLTF9M8R4JIVxV31PivzZ01ljC3uvw3067Tst2ft3YC4B_s097tFkM7uyndO9af7ZWmotYUvnb79B7o3aZH7rzNH8BQ%3d%3d) のサンプル：
```cs
using System;
using System;
using Microsoft.Pex.Framework;
public class Program {
  public static void Puzzle(int v) {
    try {
      MyList list = new MyList();
      list.Add(v);
      if (list.Contains(v))
        throw new Exception("related!");
    } finally {
      string pc = PexSymbolicValue.GetPathConditionString();
      Console.WriteLine(pc);
    }
  }

  public class MyList {
    int m_item;
    public void Add(int item) {
      m_item = item;
    }
    public bool Contains(int item) {
      return m_item == item;
    }
  }
}
```

| v      |  Output/Exception  |  Error Message  |            | 
|--------|--------------------|-----------------|------------| 
|        |  0                 |  Exception      |  related!  | 
| Output |                    |                 |            | 

考えてみた宣言と結果のモデルが[こちら](http://rise4fun.com/Z3/x9vN)：
```lisp
(declare-datatypes () ((MyList null (MyList (pointer Int) (m_item Int)))))

(define-fun Add ((this MyList) (item Int)) MyList
  (MyList (pointer this) item))
(define-fun Contains ((this MyList) (item Int)) Bool
  (= (m_item this) item))

(push)
(echo "---")
(declare-const v Int)
(declare-const list MyList)
(declare-const temp1 MyList)
(assert (not (= list null)))
(assert (= (Add list v) temp1))
(assert (Contains temp1 v))
(check-sat)
(get-model)
(pop)

(push)
(echo "---")
(declare-const v Int)
(declare-const list MyList)
(declare-const temp1 MyList)
(assert (not (= list null)))
(assert (= (Add list v) temp1))
(assert (not (Contains temp1 v)))
(check-sat)
(get-model)
(pop)

; Result ---
; ---
; sat
; (model 
;   (define-fun v () Int
;     0)
;   (define-fun temp1 () MyList
;     (MyList 1 0))
;   (define-fun list () MyList
;     (MyList 1 2))
; )
; ---
; unsat
; Z3(29, 10): ERROR: model is not available
```

ポイントは、

* フィールドの表現
* インスタンス メソッドの表現（手動）


### フィールドの表現
Datatypes の関数としてエンコードすれば良さそう。


### インスタンス メソッドの表現（手動）
↑の、手動でモデル与えるときに考えたこと：

1. 第 1 引数に this を追加。これは IL 上でのインスタンス メソッドの表現と同じなので難しくはなさそう。
2. 副作用がある（フィールドの値を変化させる）場合、戻り値にフィールドを変化させた新しい Datatypes を返すパターンを追加する。同じインスタンスであることは、Datatypes の pointer 関数の値が同じことで表現。



## StateRelation 2
C# 部分は同じなので省略。

考えてみた宣言と結果のモデルが[こちら](http://rise4fun.com/Z3/3mu7)：
```lisp
(declare-datatypes () ((MyList null (MyList (pointer Int) (m_item Int)))))

(push)
(echo "---")
(declare-const v Int)
(declare-const list MyList)
(declare-const temp1 MyList)
(assert (not (= list null)))
; Add
(assert (= (MyList (pointer list) v) temp1))
; Contains
(assert (= (m_item temp1) v))
(check-sat)
(get-model)
(pop)

(push)
(echo "---")
(declare-const v Int)
(declare-const list MyList)
(declare-const temp1 MyList)
(assert (not (= list null)))
; Add
(assert (= (MyList (pointer list) v) temp1))
; Contains
(assert (not (= (m_item temp1) v)))
(check-sat)
(get-model)
(pop)

; Result ---
; ---
; sat
; (model 
;   (define-fun v () Int
;     0)
;   (define-fun temp1 () MyList
;     (MyList 1 0))
;   (define-fun list () MyList
;     (MyList 1 2))
; )
; ---
; unsat
; Z3(28, 10): ERROR: model is not available
```

ポイントは、

* インスタンス メソッドの表現（自動）


### インスタンス メソッドの表現（自動）
あれ？単に define-fun しないだけで、手動でやるときと考え方は同じっぽい？？



## StateRelation 3
[StateRelation](http://pexforfun.com/default.aspx?language=CSharp&code=TwJtkDFvgzAQhXd_xTWTWdg6pZ2qtIqUqEhE7VgZuCRWjU3tMwmp_O_1iRMiNQMy_L179%2ficFWoHRW8Jm3ni7nytRWW01VvKcjxmr4Y3eNDme560rpSigkpyayE3eucl_E0AomCJkz86LWrI3ekkkQlF0KWjCYBMH98A1v1SEe7QgIjnMyg8TPcsnUdrNGQFEuum2y2wi7K0K7R2s_fq3Sx_HJcbzR7TNDr94r3RhzF_caywJaEVmxmUnLB_mMXIAbZCcSmnjpZM4NFWvptHUfRNqf1%2ffnDpMHtDyjntX7SqRQgsRvPU2gtWS8w_jSBcCYWsrS6bkvBM3M5AJyLn%2fQFd89WFZeex6B7xBhYj2yCn18bR7%2fvezA2306XWEu7xupNmkJxR19Cnf6lDMvwB) のサンプル：
```cs
using System;
using System;
using Microsoft.Pex.Framework;
public class Program {
  public static void Puzzle(int v) {
    try {
      MyInteger integer = new MyInteger();
      integer.Set(v);
      if (integer.IsLessThanOrEqualTo(5))
        throw new Exception("related!");
    } finally {
      string pc = PexSymbolicValue.GetPathConditionString();
      Console.WriteLine(pc);
    }
  }

  public class MyInteger {
    int m_value;
    public void Set(int value) {
      m_value = value;
    }
    public bool IsLessThanOrEqualTo(int value) {
      return m_value <= value;
    }
  }
}
```

| v  |  Output/Exception  |  Error Message  |            | 
|----|--------------------|-----------------|------------| 
|    |  0                 |  Exception      |  related!  | 
|    |  6                 | return 5 < v;   |            | 

考えてみた宣言と結果のモデルが[こちら](http://rise4fun.com/Z3/8JQh)：
```lisp
(declare-datatypes () ((MyInteger null (MyInteger (pointer Int) (m_value Int)))))

(push)
(echo "---")
(declare-const v Int)
(declare-const integer MyInteger)
(declare-const value1 Int)
(declare-const temp1 MyInteger)
(declare-const value2 Int)
(assert (not (= integer null)))
; Set
(assert (= value1 v))
(assert (= (MyInteger (pointer integer) value1) temp1))
; IsLessThanOrEqualTo
(assert (= value2 5))
(assert (<= (m_value temp1) value2))
(check-sat)
(get-model)
(pop)

(push)
(echo "---")
(declare-const v Int)
(declare-const integer MyInteger)
(declare-const value1 Int)
(declare-const temp1 MyInteger)
(declare-const value2 Int)
(assert (not (= integer null)))
; Set
(assert (= value1 v))
(assert (= (MyInteger (pointer integer) value1) temp1))
; IsLessThanOrEqualTo
(assert (= value2 5))
(assert (not (<= (m_value temp1) value2)))
(check-sat)
(get-model)
(pop)

; Result ---
; ---
; sat
; (model 
;   (define-fun v () Int
;     0)
;   (define-fun value1 () Int
;     0)
;   (define-fun integer () MyInteger
;     (MyInteger 1 2))
;   (define-fun temp1 () MyInteger
;     (MyInteger 1 0))
;   (define-fun value2 () Int
;     5)
; )
; ---
; sat
; (model 
;   (define-fun v () Int
;     6)
;   (define-fun value1 () Int
;     6)
;   (define-fun integer () MyInteger
;     (MyInteger 0 1))
;   (define-fun temp1 () MyInteger
;     (MyInteger 0 6))
;   (define-fun value2 () Int
;     5)
; )
```



_2016/07/18 工事中_