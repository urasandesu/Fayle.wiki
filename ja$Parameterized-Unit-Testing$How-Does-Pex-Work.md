# Parameterized Unit Testing / How Does Pex Work
[How Does Pex Work](http://www.pexforfun.com/Page.aspx#46837aed-b255-4008-918a-c5cb318093f4/3fb3105f-905b-4b5d-a368-d1924a9d1e71) にあるサンプルをエンコードしてみるテスト。



## HiddenBug
[HiddenBug](http://www.pexforfun.com/default.aspx?language=CSharp&code=ZQFdj09rwzAMxe%2f5FK89lPQSuv8bIbuMbZcOAoXtUHpwEzUxc_xgy0nT0e__JGQbzCAs6feQ9LyTusCmc0xVHPixepOZNc4cOErpGL1YUVFr7Gcc1H6vZIZMCeeQWlP0CF8BMAHHgvuvMTJH6k8nRaHUvN2hWY4ygG03ZYA8IGwwS6C9UlgspvbwmmhNuuASj1j9I9vVDkmCi8ur65vbu%2fuH1fKXcmlNC00tno8Z1SyNDuelzHPS2PtiNl%2fGo%2faMg9RCqb9THNvBeJ0hQe9501V70xt6F8pT9EqcCi6fjM7lMHMzisNpGNADZxRFH1YyraWmsM5_NgVDnL8B) のサンプル：
```cs
using System;
using Microsoft.Pex.Framework;
public class Program {
  public static void Puzzle(int[] v) {
    try {
      if (v != null &&
          v.Length > 0 &&
          v[0] == 1234567890)
        throw new Exception("hidden bug!");
    } finally {
      string pc = PexSymbolicValue.GetPathConditionString();
      Console.WriteLine(pc);
    }
  }
}
```

| v  |  Output/Exception  |  Error Message                                                 |              | 
|----|--------------------|----------------------------------------------------------------|--------------| 
| OK |  null              | return v == (int[])null;                                       |              | 
| OK |  {}                | return v != (int[])null && v.Length < 1;                       |              | 
| OK |  {0}               | return v != (int[])null && 0 < v.Length && v[0] != 1234567890; |              | 
| NG |  {1234567890}      |  Exception                                                     |  hidden bug! | 

考えてみた宣言と結果のモデルが[こちら](http://rise4fun.com/Z3/GqMp)：
```lisp
(declare-datatypes () ((SystemInt32Array null (SystemInt32Array (pointer Int) (value (Seq Int))))))

(declare-const v0 SystemInt32Array)
(assert (= v0 null))

(declare-const v1 SystemInt32Array)
(assert (not (= v1 null)))
(assert (not (> (seq.len (value v1)) 0)))

(declare-const v2 SystemInt32Array)
(assert (not (= v2 null)))
(assert (> (seq.len (value v2)) 0))
(assert (not (= (seq.at (value v2) 0) (seq.unit 1234567890))))

(declare-const v3 SystemInt32Array)
(assert (not (= v3 null)))
(assert (> (seq.len (value v3)) 0))
(assert (= (seq.at (value v3) 0) (seq.unit 1234567890)))

(check-sat)
(get-model)
```

```lisp
sat
(model 
  (define-fun v2 () SystemInt32Array
    (SystemInt32Array 9 (seq.unit 11)))
  (define-fun v0 () SystemInt32Array
    null)
  (define-fun v3 () SystemInt32Array
    (SystemInt32Array 7 (seq.unit 1234567890)))
  (define-fun v1 () SystemInt32Array
    (SystemInt32Array 5 (as seq.empty (Seq Int))))
)
```

_2016/05/18 工事中_