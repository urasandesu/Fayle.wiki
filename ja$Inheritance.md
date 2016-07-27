# 継承が絡む式、どう制約として表現するの？ってテスト
代表的なのは `as` 演算とか。ちなみに、[Pex は諦めてる問題](http://pexforfun.com/default.aspx?language=CSharp&code=zwAtjkEOgyAQRfec4utKz2BcNunSpAdokFKlQTAwoLXx7hV0MzOZ9_fPD16ZAY_vJzk1jM2h10pAaO49OmcHxyf8GHABT5yOFq16oQvbpmVl_48UhFhnHRC5w2gHiRYR3ON_zE0m6o0qk6KFCVrXeQvQ6OwCIxfcViFnUtZUZRIWZZ0ud3aUM1Iyu%2f5ciZQhTE9_6vY%2f)・・・orz
```cs
using System;

public class Program {
  public static void Puzzle(object v) {
    var hoge = v as Hoge;
    if (hoge != null)
      throw new Exception("hoge!");
  }

  class Hoge {
    public int m_a;
  }
}
```

| v     |  Output/Exception  | 
|-------|--------------------| 
|  null |                    | 

SSA はこう：
```dot
digraph G {
node [fontsize = 16];
0 [label="Block #0 (EntryPoint)",shape=box];
1 [label="Block #1 (RegularExit)",shape=box];
2 [label="Block #2 (ExceptionalExit)",shape=box];
3 [label="Block #3 (Normal)\nIL_0000: temp1 = ldarg.0\nIL_0001: temp2 = isinst HowDoesPexWork.Inheritance/Hoge (temp1)\nIL_0006: stloc.0(temp2)\nIL_0007: temp3 = ldloc.0\nIL_0008: brfalse.s IL_0015 (temp3)",shape=box];
4 [label="Block #4 (Normal)\nIL_000a: temp4 = ldstr \"hoge!\" \nIL_000f: temp5 = newobj instance void [mscorlib]System.Exception::.ctor(string) (temp4)",shape=box];
5 [label="Block #5 (Normal)\nIL_0014: throw(temp5)",shape=box];
6 [label="Block #6 (Normal)\nIL_0015: ret",shape=box];
0 -> 3 [];
3 -> 4 [];
3 -> 6 [];
4 -> 5 [];
4 -> 2 [];
5 -> 2 [];
6 -> 1 [];
}
```

[こんな感じ](http://rise4fun.com/Z3/oWHl)で：
```lisp
(declare-datatypes () ((Type nullType (Type (pointerType Int) (typeType Type)))))
(declare-datatypes () ((Object nullObject (Object (pointerObject Int) (typeObject Type)))))
(declare-datatypes () ((Hoge nullHoge (Hoge (pointerHoge Int) (typeHoge Type) (m_a Int)))))

(push)
(echo "1:")
(declare-const arg_0 Object)
(declare-const temp1 Object)
(declare-const temp2 Hoge)
(declare-const loc_0 Hoge)
(declare-const temp3 Hoge)
(assert (= temp1 arg_0))
(assert (not (= temp1 nullObject)))
(assert (not (= (typeObject temp1) nullType)))
(assert (= (typeHoge temp2) (typeObject temp1)))
(assert (= (pointerHoge temp2) (pointerObject temp1)))
(assert (= loc_0 temp2))
(assert (= temp3 loc_0))
(assert (= temp3 nullHoge))
(check-sat)
(get-model)
(pop)

(push)
(echo "2:")
(declare-const arg_0 Object)
(declare-const temp1 Object)
(declare-const temp2 Hoge)
(declare-const loc_0 Hoge)
(declare-const temp3 Hoge)
(assert (= temp1 arg_0))
(assert (not (= temp1 nullObject)))
(assert (not (= (typeObject temp1) nullType)))
(assert (= (typeHoge temp2) (typeObject temp1)))
(assert (= (pointerHoge temp2) (pointerObject temp1)))
(assert (= loc_0 temp2))
(assert (= temp3 loc_0))
(assert (not (= temp3 nullHoge)))
(check-sat)
(get-model)
(pop)

(push)
(echo "3:")
(declare-const arg_0 Object)
(declare-const temp1 Object)
(declare-const temp2 Hoge)
(declare-const loc_0 Hoge)
(declare-const temp3 Hoge)
(assert (= temp1 arg_0))
(assert (not (= (typeHoge temp2) (typeObject temp1))))
(assert (not (= (pointerHoge temp2) (pointerObject temp1))))
(assert (= loc_0 temp2))
(assert (= temp3 loc_0))
(assert (= temp3 nullHoge))
(check-sat)
(get-model)
(pop)

(push)
(echo "4:")
(declare-const arg_0 Object)
(declare-const temp1 Object)
(declare-const temp2 Hoge)
(declare-const loc_0 Hoge)
(declare-const temp3 Hoge)
(assert (= temp1 arg_0))
(assert (not (= (typeHoge temp2) (typeObject temp1))))
(assert (not (= (pointerHoge temp2) (pointerObject temp1))))
(assert (= loc_0 temp2))
(assert (= temp3 loc_0))
(assert (not (= temp3 nullHoge)))
(check-sat)
(get-model)
(pop)



; Result ---
; 1:
; sat
; (model 
;   (define-fun arg_0 () Object
;     (Object 0 (Type 1 nullType)))
;   (define-fun temp2 () Hoge
;     nullHoge)
;   (define-fun temp1 () Object
;     (Object 0 (Type 1 nullType)))
;   (define-fun loc_0 () Hoge
;     nullHoge)
;   (define-fun temp3 () Hoge
;     nullHoge)
; )
; 2:
; sat
; (model 
;   (define-fun arg_0 () Object
;     (Object 0 (Type 2 nullType)))
;   (define-fun temp2 () Hoge
;     (Hoge 0 (Type 2 nullType) 1))
;   (define-fun temp1 () Object
;     (Object 0 (Type 2 nullType)))
;   (define-fun loc_0 () Hoge
;     (Hoge 0 (Type 2 nullType) 1))
;   (define-fun temp3 () Hoge
;     (Hoge 0 (Type 2 nullType) 1))
; )
; 3:
; sat
; (model 
;   (define-fun arg_0 () Object
;     nullObject)
;   (define-fun temp2 () Hoge
;     nullHoge)
;   (define-fun temp1 () Object
;     nullObject)
;   (define-fun loc_0 () Hoge
;     nullHoge)
;   (define-fun temp3 () Hoge
;     nullHoge)
; )
; 4:
; sat
; (model 
;   (define-fun arg_0 () Object
;     nullObject)
;   (define-fun temp2 () Hoge
;     (Hoge 2 nullType 3))
;   (define-fun temp1 () Object
;     nullObject)
;   (define-fun loc_0 () Hoge
;     (Hoge 2 nullType 3))
;   (define-fun temp3 () Hoge
;     (Hoge 2 nullType 3))
; )
```

ポイントは、
* 型を表す Datatypes を追加（`Type`）
* 引数や変数を表す Datatypes に、この `Type` の値を持つ関数を追加（`typeObject` とか `typeHoge` とか）
* `as` は『「型が等しい」かつ「ポインタが等しい」』（`null` にはならないように！）って制約にエンコード。
* 加えて、`as` は [Predecessors](https://github.com/urasandesu/Fayle/blob/ja_spike-01/Urasandesu.Fayle/Domains/Blocks/SmtBlock.cs#L62) として辿ることができる通常命令として扱う。
* さらに、『「型が等しい」かつ「ポインタが等しい」』と『Not「型が等しい」かつ Not「ポインタが等しい」』の両方の命令を生成し、これらを区別するようにする。【設計メモ】識別子を [ScopedObject](https://github.com/urasandesu/Fayle/blob/ja_spike-01/Urasandesu.Fayle/Domains/Instructions/SmtDeclarationGroup.cs#L53) として扱うと良さげ？
* .NET のオブジェクトを取得する際は、ローカル変数も含めて [ConstInterp する](https://github.com/urasandesu/Fayle/blob/ja_spike-01/Urasandesu.Fayle/Domains/Services/FindingInterestingInputsService.cs#L75)。んで、『型とポインタが同じ→同じオブジェクトを参照』ってルールでデコードする（引数と同じオブジェクトを参照してるローカル変数を探し、それを引数とする）。
  * そうすると、今回の結果は、1: `new object()`、2: `new Hoge() { m_a = 1 }`、3, 4: `null` とかにデコードできる。

