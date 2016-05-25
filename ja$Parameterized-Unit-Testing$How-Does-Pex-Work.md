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

実際は、IL からこれを導く。IL に && や || なんてものはなく全部ブランチ命令なので、そこから処理の流れの解析（Flow Analysis）が必要。簡単にできるライブラリある？
* ある！[ILSpy Decompiler Engine](https://www.nuget.org/packages/ICSharpCode.Decompiler/) っていう、ILSpy の内部エンジン。`ICSharpCode.Decompiler.FlowAnalysis` 名前空間にある、`ControlFlowGraphBuilder` と `SsaFormBuilder` がエントリー ポイント。Z3 へのエンコーディングには `SsaFormBuilder` を利用する。

SSA ってなんぞ？
* [静的単一代入](https://ja.wikipedia.org/wiki/%E9%9D%99%E7%9A%84%E5%8D%98%E4%B8%80%E4%BB%A3%E5%85%A5)のこと。各変数が一度のみ代入されるように定義されたもの。コンパイラの最適化がやりやすくなるとともに、[SMT のアサーションへの変換がしやすくなる](http://ntddk.github.io/2014/09/12/symexec-intro/)。

HiddenBug の例を `SsaFormBuilder` 使って読み込む処理は以下：
```cs
var asmDef = AssemblyDefinition.ReadAssembly(@"...dll へのフルパス...");
var modDef = asmDef.MainModule;
var typeDef = modDef.Types.First(_ => _.Name == "HiddenBug");
var methDef = typeDef.Methods.First(_ => _.Name == "Puzzle");
var ssa = SsaFormBuilder.Build(methDef);
var graph = ssa.ExportBlockGraph();
graph.Save("hoge.gv");
```

[Graphviz](http://www.graphviz.org/) で読み込める dot 言語に出力できるので、それで結果を確認：

```dos
CMD C:\> dot hoge.gv -Tpng -o hoge.png
```

[[Images/JA$PAR_tilde_1/01.HiddenBugSSAForm.png]]

変換アルゴリズムはこんな感じ（名前空間ははしょってあるよ）：

1. `ReadOnlyCollection<SsaBlock> SsaForm.Blocks` フィールドを順に処理。対象の `SsaBlock` オブジェクトに紐づく変換スタックがあれば Shallow Copy する。なければ変換スタックを作成する。
2. `List<SsaBlock> SsaBlock.Successors` フィールドを順に処理。
3. `SsaBlock` オブジェクト毎に項もしくはアサーションに変換。
4. `SsaBlock` オブジェクトの最後の命令が終端命令もしくはブランチ命令であれば、アサーションに変換し、次の変換を変換スタックを 1 つ進めたところから行う（**NOTE:** <a name="br_taget" />ブランチ命令の飛び先に注意！次の `SsaBlock` に進むには、not 条件で結合しないとそのフローにはならないぞい）。
5. `SsaBlock` オブジェクトが `(ExceptionalExit)` だったら、
  1. `List<SsaBlock> SsaBlock.Predecessors` に 4. の `SsaBlock` オブジェクトが含まれていたら、そちらの変換スタックにそうならないためのアサーションを追加する。
  2. 3 で追加したアサーションの内、例外が発生する IL で追加したアサーションを、そうなるアサーションに入れ替える（IL によっては条件によって複数の例外が発生するため、それを網羅するように）。
6. `List<SsaBlock> SsaBlock.Successors` フィールドの要素（`SsaBlock` オブジェクト）をキーにそれまで作成した変換スタックにアクセスできるようにしておく。
7. 全て処理が終わったら、作成が終わった変換スタックを一通り見て、次の変換を変換スタックを 1 つ進めたところから行えるものと、例外が発生するものを抽出する（ここで、計算に不要な関数呼び出しは省く）。
8. 分岐を網羅するため、抽出した変換スタックにある `SsaBlock` オブジェクトが、他の変換スタックの `List<SsaBlock> SsaBlock.Predecessors` に含まれているかチェックする。含まれていれば何もしない；そうでなければ、ブランチ命令で足したアサーション（つまり、最後のアサーション）を逆転させたものを追加する。
9. 各条件の充足可能性をチェックし、sat になるものだけを使う。

上記 HiddenBug の結果の dot は以下のようになっている：
```dot
digraph G {
node [fontsize = 16];
0 [label="Block #0 (EntryPoint)",shape=box];
1 [label="Block #1 (RegularExit)",shape=box];
2 [label="Block #2 (ExceptionalExit)",shape=box];
3 [label="Block #3 (Normal)\nIL_0000: temp1 = ldarg.0\nIL_0001: brfalse.s IL_001e (temp1)",shape=box];
4 [label="Block #4 (Normal)\nIL_0003: temp2 = ldarg.0\nIL_0004: temp3 = ldlen(temp2)",shape=box];
5 [label="Block #5 (Normal)\nIL_0005: temp4 = conv.i4(temp3)\nIL_0006: temp5 = ldc.i4.0\nIL_0007: ble.s IL_001e (temp4, temp5)",shape=box];
6 [label="Block #6 (Normal)\nIL_0009: temp6 = ldarg.0\nIL_000a: temp7 = ldc.i4.0\nIL_000b: temp8 = ldelem.i4(temp6, temp7)",shape=box];
7 [label="Block #7 (Normal)\nIL_000c: temp9 = ldc.i4 1234567890 \nIL_0011: bne.un.s IL_001e (temp8, temp9)",shape=box];
8 [label="Block #8 (Normal)\nIL_0013: temp10 = ldstr \"hidden bug!\" \nIL_0018: temp11 = newobj instance void [mscorlib]System.Exception::.ctor(string) (temp10)",shape=box];
9 [label="Block #9 (Normal)\nIL_001d: throw(temp11)",shape=box];
10 [label="Block #10 (Normal)\nIL_001e: ret",shape=box];
0 -> 3 [];
3 -> 4 [];
3 -> 10 [];
4 -> 5 [];
4 -> 2 [];
5 -> 6 [];
5 -> 10 [];
6 -> 7 [];
6 -> 2 [];
7 -> 8 [];
7 -> 10 [];
8 -> 9 [];
8 -> 2 [];
9 -> 2 [];
10 -> 1 [];
}
```

上記 dot スクリプトと元の `SsaForm` を比べると、`->` の行 1 つ 1 つが `List<SsaBlock> SsaBlock.Successors` のパターン 1 つ 1 つになっていて、`->` の左辺が元の `SsaBlock` オブジェクト、右辺が `List<SsaBlock> SsaBlock.Successors` の要素の `SsaBlock` オブジェクト になってる。なので：
```dot
digraph G {
node [fontsize = 16];
// …略…
0 -> 3 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (= temp1 null))★
3 -> 4 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))
3 -> 10 []; // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (ret)
4 -> 5 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (<= temp4 temp5))★
4 -> 2 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp2 null))\n(ExceptionalExit)★
5 -> 6 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= (seq.at (value temp6) temp7) temp8))
5 -> 10 []; // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (ret)
6 -> 7 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= (seq.at (value temp6) temp7) temp8))\n(assert (not (= temp6 null)))\n(assert (< temp7 (seq.len (value temp6))))\n(assert (= temp9 (seq.unit 1234567890)))\n(assert (not (= temp8 temp9)))★
6 -> 2 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= temp6 null))\n(ExceptionalExit)★
            // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (not (= temp6 null)))\n(assert (not (< temp7 (seq.len (value temp6)))))\n(ExceptionalExit)★
7 -> 8 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= (seq.at (value temp6) temp7) temp8))\n(assert (not (= temp6 null)))\n(< temp7 (seq.len (value temp6)))\n(assert (= temp9 (seq.unit 1234567890)))\n(assert (= temp8 temp9)) : 
            //         (assert (= temp10 "hidden bug"))\n(assert (= (newobj SystemException temp10) temp11))
7 -> 10 []; // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= (seq.at (value temp6) temp7) temp8))\n(assert (not (= temp6 null)))\n(< temp7 (seq.len (value temp6)))\n(assert (= temp9 (seq.unit 1234567890)))\n(assert (= temp8 temp9)) : 
            //         (ret)
8 -> 9 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= (seq.at (value temp6) temp7) temp8))\n(assert (not (= temp6 null)))\n(< temp7 (seq.len (value temp6)))\n(assert (= temp9 (seq.unit 1234567890)))\n(assert (= temp8 temp9)) : 
            //         (assert (= temp10 "hidden bug"))\n(assert (= (newobj SystemException temp10) temp11))\n(throw temp11)
8 -> 2 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= (seq.at (value temp6) temp7) temp8))\n(assert (not (= temp6 null)))\n(< temp7 (seq.len (value temp6)))\n(assert (= temp9 (seq.unit 1234567890)))\n(assert (= temp8 temp9)) : 
            //         (assert (= temp10 "hidden bug"))\n(assert (= (newobj SystemException temp10) temp11))\n(ExceptionalExit)
9 -> 2 [];  // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (assert (= v temp6))\n(assert (= temp7 0))\n(assert (= (seq.at (value temp6) temp7) temp8))\n(assert (not (= temp6 null)))\n(< temp7 (seq.len (value temp6)))\n(assert (= temp9 (seq.unit 1234567890)))\n(assert (= temp8 temp9)) : 
            //         (assert (= temp10 "hidden bug"))\n(assert (= (newobj SystemException temp10) temp11))\n(throw temp11)\n(ExceptionalExit)
10 -> 1 []; // (EntryPoint) : 
            //   (assert (= v temp1))\n(assert (not (= temp1 null))) : 
            //     (assert (= v temp2))\n(assert (= temp3 (seq.len (value temp2))))\n(assert (not (= temp2 null)))\n(assert (= temp3 temp4))\n(assert (= temp5 0))\n(assert (not (<= temp4 temp5))) : 
            //       (ret)\n(RegularExit)
}
```

**NOTE:** 新しく登場する変数は、その前に `declare-const` してるものとする。

★マークが付いてる条件が、変換アルゴリズム 6. の抽出対象。それぞれ、  
0 -> 3 [];
```lisp
(assert (= v temp1))
(assert (= temp1 null))
```

4 -> 5 []; 
```lisp
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (<= temp4 temp5))
```

4 -> 2 []; 
```lisp
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp2 null))
```

6 -> 7 []; 
```lisp
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (= (seq.at (value temp6) temp7) temp8))
(assert (not (= temp6 null)))
(assert (< temp7 (seq.len (value temp6))))
(assert (= temp9 (seq.unit 1234567890)))
(assert (not (= temp8 temp9)))
```

6 -> 2 [];(1) 
```lisp
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (= temp6 null))
```

6 -> 2 [];(2) 
```lisp
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (not (= temp6 null)))
(assert (not (< temp7 (seq.len (value temp6)))))
```

んで、分岐網羅用の逆転追加：  
NOT 0 -> 3 []; 
```lisp
; NOT `0 -> 3 [];` は `4 -> 5 [];` に含まれてるので不要
```

NOT 4 -> 5 []; 
```lisp
; `NOT 4 -> 5 [];` は `6 -> 7 [];` に含まれてるので不要
```

NOT 6 -> 7 []; 
```lisp
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (= (seq.at (value temp6) temp7) temp8))
(assert (not (= temp6 null)))
(assert (< temp7 (seq.len (value temp6))))
(assert (= temp9 (seq.unit 1234567890)))
(assert (= temp8 temp9))
```

ぜーんぶまとめると、最終形は[こんな感じ](http://rise4fun.com/Z3/6UBg)になる：
```lisp
(declare-datatypes () ((SystemInt32Array null (SystemInt32Array (pointer Int) (value (Seq Int))))))

(push)
(echo "0 -> 3 [];")
(declare-const v SystemInt32Array)
(declare-const temp1 SystemInt32Array)
(assert (= v temp1))
(assert (= temp1 null))
(check-sat)
(get-model)
(pop)

(push)
(echo "4 -> 5 [];")
(declare-const v SystemInt32Array)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 SystemInt32Array)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 Int)
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (<= temp4 temp5))
(check-sat)
(get-model)
(pop)

(push)
(echo "4 -> 2 [];")
(declare-const v SystemInt32Array)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 SystemInt32Array)
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp2 null))
(check-sat)
(get-model)
(pop)

(push)
(echo "6 -> 7 [];")
(declare-const v SystemInt32Array)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 SystemInt32Array)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 Int)
(declare-const temp6 SystemInt32Array)
(declare-const temp7 Int)
(declare-const temp8 (Seq Int))
(declare-const temp9 (Seq Int))
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (= (seq.at (value temp6) temp7) temp8))
(assert (not (= temp6 null)))
(assert (< temp7 (seq.len (value temp6))))
(assert (= temp9 (seq.unit 1234567890)))
(assert (not (= temp8 temp9)))
(check-sat)
(get-model)
(pop)

(push)
(echo "6 -> 2 [];(1)")
(declare-const v SystemInt32Array)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 SystemInt32Array)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 Int)
(declare-const temp6 SystemInt32Array)
(declare-const temp7 Int)
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (= temp6 null))
(check-sat)
(get-model)
(pop)

(push)
(echo "6 -> 2 [];(2)")
(declare-const v SystemInt32Array)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 SystemInt32Array)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 Int)
(declare-const temp6 SystemInt32Array)
(declare-const temp7 Int)
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (not (= temp6 null)))
(assert (not (< temp7 (seq.len (value temp6)))))
(check-sat)
(get-model)
(pop)

(push)
(echo "NOT 6 -> 7 [];")
(declare-const v SystemInt32Array)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 SystemInt32Array)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 Int)
(declare-const temp6 SystemInt32Array)
(declare-const temp7 Int)
(declare-const temp8 (Seq Int))
(declare-const temp9 (Seq Int))
(assert (= v temp1))
(assert (not (= temp1 null)))
(assert (= v temp2))
(assert (= temp3 (seq.len (value temp2))))
(assert (not (= temp2 null)))
(assert (= temp3 temp4))
(assert (= temp5 0))
(assert (not (<= temp4 temp5)))
(assert (= v temp6))
(assert (= temp7 0))
(assert (= (seq.at (value temp6) temp7) temp8))
(assert (not (= temp6 null)))
(assert (< temp7 (seq.len (value temp6))))
(assert (= temp9 (seq.unit 1234567890)))
(assert (= temp8 temp9))
(check-sat)
(get-model)
(pop)
```

```lisp
0 -> 3 [];
sat
(model 
  (define-fun v () SystemInt32Array
    null)
  (define-fun temp1 () SystemInt32Array
    null)
)
4 -> 5 [];
sat
(model 
  (define-fun v () SystemInt32Array
    (SystemInt32Array 2 (as seq.empty (Seq Int))))
  (define-fun temp5 () Int
    0)
  (define-fun temp2 () SystemInt32Array
    (SystemInt32Array 2 (as seq.empty (Seq Int))))
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 2 (as seq.empty (Seq Int))))
  (define-fun temp4 () Int
    0)
  (define-fun temp3 () Int
    0)
)
4 -> 2 [];
unsat
Z3(43, 10): ERROR: model is not available
6 -> 7 [];
sat
(model 
  (define-fun temp9 () (Seq Int)
    (seq.unit 1234567890))
  (define-fun temp2 () SystemInt32Array
    (SystemInt32Array 5 (seq.unit 7)))
  (define-fun temp6 () SystemInt32Array
    (SystemInt32Array 5 (seq.unit 7)))
  (define-fun temp8 () (Seq Int)
    (seq.unit 7))
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 5 (seq.unit 7)))
  (define-fun temp4 () Int
    1)
  (define-fun temp7 () Int
    0)
  (define-fun v () SystemInt32Array
    (SystemInt32Array 5 (seq.unit 7)))
  (define-fun temp5 () Int
    0)
  (define-fun temp3 () Int
    1)
)
6 -> 2 [];(1)
unsat
Z3(99, 10): ERROR: model is not available
6 -> 2 [];(2)
unsat
Z3(125, 10): ERROR: model is not available
NOT 6 -> 7 [];
sat
(model 
  (define-fun temp9 () (Seq Int)
    (seq.unit 1234567890))
  (define-fun temp2 () SystemInt32Array
    (SystemInt32Array 7 (seq.unit 1234567890)))
  (define-fun temp6 () SystemInt32Array
    (SystemInt32Array 7 (seq.unit 1234567890)))
  (define-fun temp8 () (Seq Int)
    (seq.unit 1234567890))
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 7 (seq.unit 1234567890)))
  (define-fun temp4 () Int
    1)
  (define-fun temp7 () Int
    0)
  (define-fun v () SystemInt32Array
    (SystemInt32Array 7 (seq.unit 1234567890)))
  (define-fun temp5 () Int
    0)
  (define-fun temp3 () Int
    1)
)
```

`v` として得られたバリエーションだけ見ると以下の通り：
```lisp
0 -> 3 [];
(model 
  (define-fun v () SystemInt32Array
    null)
)
4 -> 5 [];
(model 
  (define-fun v () SystemInt32Array
    (SystemInt32Array 2 (as seq.empty (Seq Int))))
)
6 -> 7 [];
(model 
  (define-fun v () SystemInt32Array
    (SystemInt32Array 5 (seq.unit 7)))
)
NOT 6 -> 7 [];
(model 
  (define-fun v () SystemInt32Array
    (SystemInt32Array 7 (seq.unit 1234567890)))
)
```

やったぜ :satisfied:



## ArrayIndexing
[ArrayIndexing](http://www.pexforfun.com/default.aspx?language=CSharp&code=NQFFT8tqhEAQvPsVxZ5GEoQ9i6eQ5JKAICSHxcM427pNxhmZR1w37L9nFEMO3V1NFdVd0bMZ0Cw_0FhmcdveWTnrbR_Kmq7Fi5MjzdZ9ldkUO80KSkvvUTs7JAo%2fGbATPsiQxrflM_p4u2kSbMKphXxEAuB8UwPBLTsCuIeQJ25RVTjiAQmnfmzznU%2fqi7MzDM14viqaAlsjDl0cDnm5ae7o2Uit%2fz19cGuQSaFCytAsY2fTgx9SRypeKdQyXJ6sOfPq1WxisZsBifBWU%2fHpONAbGxKT_ruUrXX%2fBQ%3d%3d) のサンプル：
```cs
using System;
using Microsoft.Pex.Framework;
public class Program {
  public static void Puzzle(int[] a, int i) {
    try {
      if (a[i] == 1 + a[i + 1])
        throw new Exception("bug");
    } finally {
      string pc = PexSymbolicValue.GetPathConditionString();
      Console.WriteLine(pc);
    }
  }
}
```

| a  |  i          |  Output/Exception  |  Error Message                |                                                         | 
|----|-------------|--------------------|-------------------------------|---------------------------------------------------------| 
| NG |  null       |  0                 |  NullReferenceException       |  Object reference not set to an instance of an object.  | 
| NG |  {}         |  0                 |  IndexOutOfRangeException     |  Index was outside the bounds of the array.             | 
| NG |  {0}        |  0                 |  IndexOutOfRangeException     |  Index was outside the bounds of the array.             | 
| OK |  {0, 0}     |  0                 | return a != (int[])null &&... |                                                         | 
| NG |  {0, 1, 0}  |  1                 |  Exception                    |  bug                                                    | 

SSA 形式はこう：
```dot
digraph G {
node [fontsize = 16];
0 [label="Block #0 (EntryPoint)",shape=box];
1 [label="Block #1 (RegularExit)",shape=box];
2 [label="Block #2 (ExceptionalExit)",shape=box];
3 [label="Block #3 (Normal)\nIL_0000: temp1 = ldarg.0\nIL_0001: temp2 = ldarg.1\nIL_0002: temp3 = ldelem.i4(temp1, temp2)",shape=box];
4 [label="Block #4 (Normal)\nIL_0003: temp4 = ldc.i4.1\nIL_0004: temp5 = ldarg.0\nIL_0005: temp6 = ldarg.1\nIL_0006: temp7 = ldc.i4.1\nIL_0007: temp8 = add(temp6, temp7)\nIL_0008: temp9 = ldelem.i4(temp5, temp8)",shape=box];
5 [label="Block #5 (Normal)\nIL_0009: temp10 = add(temp4, temp9)\nIL_000a: bne.un.s IL_0017 (temp3, temp10)",shape=box];
6 [label="Block #6 (Normal)\nIL_000c: temp11 = ldstr \"bug\" \nIL_0011: temp12 = newobj instance void [mscorlib]System.Exception::.ctor(string) (temp11)",shape=box];
7 [label="Block #7 (Normal)\nIL_0016: throw(temp12)",shape=box];
8 [label="Block #8 (Normal)\nIL_0017: ret",shape=box];
0 -> 3 [];
3 -> 4 [];
3 -> 2 [];
4 -> 5 [];
4 -> 2 [];
5 -> 6 [];
5 -> 8 [];
6 -> 7 [];
6 -> 2 [];
7 -> 2 [];
8 -> 1 [];
}
```

アルゴリズムを適用した[結果をどどん](http://rise4fun.com/Z3/mslsF)：
```lisp
(declare-datatypes () ((SystemInt32Array null (SystemInt32Array (pointer Int) (value (Seq Int))))))

(push)
(echo "3 -> 2 [];(1)")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (= null temp1))
(check-sat)
(get-model)
(pop)

(push)
(echo "3 -> 2 [];(2)")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (not (= null temp1)))
(assert (< temp2 0))
(check-sat)
(get-model)
(pop)

(push)
(echo "3 -> 2 [];(3)")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (not (= null temp1)))
(assert (not (< temp2 0)))
(assert (<= (seq.len (value temp1)) temp2))
(check-sat)
(get-model)
(pop)

(push)
(echo "4 -> 5 [];")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 SystemInt32Array)
(declare-const temp6 Int)
(declare-const temp7 Int)
(declare-const temp8 Int)
(declare-const temp9 Int)
(declare-const temp10 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (= (seq.at (value temp1) temp2) (seq.unit temp3)))
(assert (not (= null temp1)))
(assert (not (< temp2 0)))
(assert (not (<= (seq.len (value temp1)) temp2)))
(assert (= 1 temp4))
(assert (= a temp5))
(assert (= i temp6))
(assert (= 1 temp7))
(assert (= (+ temp6 temp7) temp8))
(assert (= (seq.at (value temp5) temp8) (seq.unit temp9)))
(assert (not (= null temp5)))
(assert (not (< temp8 0)))
(assert (not (<= (seq.len (value temp5)) temp8)))
(assert (= (+ temp4 temp9) temp10))
(assert (not (= temp3 temp10)))
(check-sat)
(get-model)
(pop)

(push)
(echo "4 -> 2 [];(1)")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 SystemInt32Array)
(declare-const temp6 Int)
(declare-const temp7 Int)
(declare-const temp8 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (= (seq.at (value temp1) temp2) (seq.unit temp3)))
(assert (not (= null temp1)))
(assert (not (< temp2 0)))
(assert (not (<= (seq.len (value temp1)) temp2)))
(assert (= 1 temp4))
(assert (= a temp5))
(assert (= i temp6))
(assert (= 1 temp7))
(assert (= (+ temp6 temp7) temp8))
(assert (= temp5 null))
(check-sat)
(get-model)
(pop)

(push)
(echo "4 -> 2 [];(2)")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 SystemInt32Array)
(declare-const temp6 Int)
(declare-const temp7 Int)
(declare-const temp8 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (= (seq.at (value temp1) temp2) (seq.unit temp3)))
(assert (not (= null temp1)))
(assert (not (< temp2 0)))
(assert (not (<= (seq.len (value temp1)) temp2)))
(assert (= 1 temp4))
(assert (= a temp5))
(assert (= i temp6))
(assert (= 1 temp7))
(assert (= (+ temp6 temp7) temp8))
(assert (not (= temp5 null)))
(assert (< temp8 0))
(check-sat)
(get-model)
(pop)

(push)
(echo "4 -> 2 [];(3)")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 SystemInt32Array)
(declare-const temp6 Int)
(declare-const temp7 Int)
(declare-const temp8 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (= (seq.at (value temp1) temp2) (seq.unit temp3)))
(assert (not (= null temp1)))
(assert (not (< temp2 0)))
(assert (not (<= (seq.len (value temp1)) temp2)))
(assert (= 1 temp4))
(assert (= a temp5))
(assert (= i temp6))
(assert (= 1 temp7))
(assert (= (+ temp6 temp7) temp8))
(assert (not (= temp5 null)))
(assert (not (< temp8 0)))
(assert (<= (seq.len (value temp5)) temp8))
(check-sat)
(get-model)
(pop)

(push)
(echo "NOT 4 -> 5 [];")
(declare-const a SystemInt32Array)
(declare-const i Int)
(declare-const temp1 SystemInt32Array)
(declare-const temp2 Int)
(declare-const temp3 Int)
(declare-const temp4 Int)
(declare-const temp5 SystemInt32Array)
(declare-const temp6 Int)
(declare-const temp7 Int)
(declare-const temp8 Int)
(declare-const temp9 Int)
(declare-const temp10 Int)
(assert (= a temp1))
(assert (= i temp2))
(assert (= (seq.at (value temp1) temp2) (seq.unit temp3)))
(assert (not (= null temp1)))
(assert (not (< temp2 0)))
(assert (not (<= (seq.len (value temp1)) temp2)))
(assert (= 1 temp4))
(assert (= a temp5))
(assert (= i temp6))
(assert (= 1 temp7))
(assert (= (+ temp6 temp7) temp8))
(assert (= (seq.at (value temp5) temp8) (seq.unit temp9)))
(assert (not (= null temp5)))
(assert (not (< temp8 0)))
(assert (not (<= (seq.len (value temp5)) temp8)))
(assert (= (+ temp4 temp9) temp10))
(assert (= temp3 temp10))
(check-sat)
(get-model)
(pop)
```

```lisp
3 -> 2 [];(1)
sat
(model 
  (define-fun i () Int
    0)
  (define-fun temp2 () Int
    0)
  (define-fun a () SystemInt32Array
    null)
  (define-fun temp1 () SystemInt32Array
    null)
)
3 -> 2 [];(2)
sat
(model 
  (define-fun i () Int
    (- 1))
  (define-fun temp2 () Int
    (- 1))
  (define-fun a () SystemInt32Array
    (SystemInt32Array 0 (as seq.empty (Seq Int))))
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 0 (as seq.empty (Seq Int))))
)
3 -> 2 [];(3)
sat
(model 
  (define-fun i () Int
    0)
  (define-fun temp2 () Int
    0)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 2 (as seq.empty (Seq Int))))
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 2 (as seq.empty (Seq Int))))
)
4 -> 5 [];
sat
(model 
  (define-fun i () Int
    0)
  (define-fun temp6 () Int
    0)
  (define-fun temp9 () Int
    7719)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 15 (seq.++ (seq.unit 5) (seq.unit 7719))))
  (define-fun temp8 () Int
    1)
  (define-fun temp4 () Int
    1)
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 15 (seq.++ (seq.unit 5) (seq.unit 7719))))
  (define-fun temp2 () Int
    0)
  (define-fun temp7 () Int
    1)
  (define-fun temp10 () Int
    7720)
  (define-fun temp5 () SystemInt32Array
    (SystemInt32Array 15 (seq.++ (seq.unit 5) (seq.unit 7719))))
  (define-fun temp3 () Int
    5)
)
4 -> 2 [];(1)
unsat
Z3(105, 10): ERROR: model is not available
4 -> 2 [];(2)
unsat
Z3(134, 10): ERROR: model is not available
4 -> 2 [];(3)
sat
(model 
  (define-fun i () Int
    0)
  (define-fun temp6 () Int
    0)
  (define-fun temp2 () Int
    0)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 12 (seq.unit 3)))
  (define-fun temp8 () Int
    1)
  (define-fun temp4 () Int
    1)
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 12 (seq.unit 3)))
  (define-fun temp7 () Int
    1)
  (define-fun temp5 () SystemInt32Array
    (SystemInt32Array 12 (seq.unit 3)))
  (define-fun temp3 () Int
    3)
)
NOT 4 -> 5 [];
sat
(model 
  (define-fun i () Int
    0)
  (define-fun temp6 () Int
    0)
  (define-fun temp9 () Int
    2282)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 19 (seq.++ (seq.unit 2283) (seq.unit 2282))))
  (define-fun temp8 () Int
    1)
  (define-fun temp4 () Int
    1)
  (define-fun temp1 () SystemInt32Array
    (SystemInt32Array 19 (seq.++ (seq.unit 2283) (seq.unit 2282))))
  (define-fun temp2 () Int
    0)
  (define-fun temp7 () Int
    1)
  (define-fun temp10 () Int
    2283)
  (define-fun temp5 () SystemInt32Array
    (SystemInt32Array 19 (seq.++ (seq.unit 2283) (seq.unit 2282))))
  (define-fun temp3 () Int
    2283)
)
```

`a`、`i` として得られたバリエーションだけ見ると以下の通り：
```lisp
3 -> 2 [];(1)
(model 
  (define-fun i () Int
    0)
  (define-fun a () SystemInt32Array
    null)
)
3 -> 2 [];(2)
(model 
  (define-fun i () Int
    (- 1))
  (define-fun a () SystemInt32Array
    (SystemInt32Array 0 (as seq.empty (Seq Int))))
)
3 -> 2 [];(3)
(model 
  (define-fun i () Int
    0)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 2 (as seq.empty (Seq Int))))
)
4 -> 5 [];
(model 
  (define-fun i () Int
    0)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 15 (seq.++ (seq.unit 5) (seq.unit 7719))))
)
4 -> 2 [];(3)
(model 
  (define-fun i () Int
    0)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 12 (seq.unit 3)))
)
NOT 4 -> 5 [];
(model 
  (define-fun i () Int
    0)
  (define-fun a () SystemInt32Array
    (SystemInt32Array 19 (seq.++ (seq.unit 2283) (seq.unit 2282))))
)
```

Pex は負数の `IndexOutOfRangeException` 計算してないっぽい？まあ、とりあえず全パスは通せたぞい :satisfied:

_2016/05/25 工事中_