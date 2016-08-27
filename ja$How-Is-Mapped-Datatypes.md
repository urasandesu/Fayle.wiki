# 型、どう Datatypes として表現するの？ってテスト
[この辺](http://sdl.ist.osaka-u.ac.jp/pman/pman3.cgi?MODE=list;MENU=simple;FROM=year;SEARCH=;LOGIC=and;SORT=y_t_descend;PTYPE=all;LANG=ja)の論文を参考に（サンプル コードはビルドできないので、観点をいただく感じで）。必要な処理は以下の通りらしい：

1. [型から型の構造を表す Datatypes を取得する](#get_datatypes_structure)
  1. [1 次元配列](#get_szarray_datatypes_structure)
  2. [多次元配列](#get_array_datatypes_structure)
  3. [ジェネリック](#get_generic_datatypes_structure)
2. [型から型を表す Datatypes を取得する](#get_datatypes_type)
3. [SSA 形式な変数名を生成する](#make_variable_name)
4. [SSA 形式な変数群から最新の変数名を取得する](#get_latest_variable_name)
5. [インスタンスからポインタを取得する](#get_instance_pointer)



## <a name="get_datatypes_structure"> 型から型の構造を表す Datatypes を取得する
基本構造は以下のように：

```lisp
; 宣言
<DatatypesSentence>         ::= <TypeDefinitionSentence> | <TSZArraySentence> | <TypeSentence>
<TypeDefinitionSentence>    ::= (declare-datatypes () ((<TypeNameSymbol> <NullConstructorSymbol> <ConstructorSymbol>)))
<NullConstructorSymbol>     ::= null<TypeNameSymbol>
<ConstructorSymbol>         ::= (<TypeNameSymbol> <PointerAccessorSymbol> <TypeAccessorSymbol> <AccessorSymbol>*)
<PointerAccessorSymbol>     ::= (pointer<TypeNameSymbol> Int)
<TypeAccessorSymbol>        ::= (type<TypeNameSymbol> Type)
<AccessorSymbol>            ::= (<FieldNameSymbol><TypeNameSymbol> <SortSymbol>)
<SortSymbol>                ::= <SortNameSymbol> | (<SortNameSymbol> <SortNameSymbol>*)

; null
<NullConstruction>          ::= <NullConstructorSymbol>

; null の制約
<Assertion>                 ::= (assert (= a <NullConstruction>))

; 新しいインスタンス
<Construction>              ::= (<TypeNameSymbol> <PointerConstruction> <TypeConstruction> <AccessorConstruction>*)
<PointerConstruction>       ::= <PointerSequence>
<AccessorConstruction>      ::= <SortConstruction>

; 新しいインスタンスの制約
<Assertion>                 ::= (assert (= a <Construction>))

; ポインタの実行
<PointerInvocation>         ::= (pointer<TypeNameSymbol> a)

; ポインタの実行の制約
<Assertion>                 ::= (assert (= b <PointerInvocation>))

; 型の実行
<TypeInvocation>            ::= (type<TypeNameSymbol> a)

; 型の実行の制約
<Assertion>                 ::= (assert (= b <TypeInvocation>))

; アクセッサの実行
<AccessorInvocation>        ::= (<FieldNameSymbol><TypeNameSymbol> a)

; アクセッサの実行の制約
<Assertion>                 ::= (assert (= b <AccessorInvocation>))

; ソート
<Sort>                      ::= <SortSymbol>

```
* `Type`  
後述の「[型から型を表す Datatypes を取得する](#get_datatypes_type)」を参照。
* `<TypeNameSymbol>`  
型を一意に識別する名前。[Prig で生成してる識別子生成ロジック](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet#-prig-typeprig-type-introducer)が使えそう。例えば、`int` は `SystemInt32`、`string` は `SystemString` とかになる。
* `<FieldNameSymbol>`  
フィールド名。
* `<SortNameSymbol>`  
`<TypeNameSymbol>` もしくは Z3 でサポートしている標準ソート（`Int` とか `String` とか）。

例えば、
```cs
// クラス
public class MyInteger
{
    int m_value;
    // ・・・あとはメソッド・・・
}

// 処理
var a = new MyInteger();
a.m_value = 42;
var b = a.m_value;
```

のようなクラス・処理があった場合、Datatypes・制約は、
```lisp
; クラス
(declare-datatypes () ((MyInteger nullMyInteger (MyInteger (pointerMyInteger Int) (typeMyInteger Type) (m_valueMyInteger Int)))))

; 処理
(assert (= a (MyInteger 0 (Type 0) 0)))
(assert (= temp1 (MyInteger (pointerMyInteger a) (typeMyInteger a) 42)))
(assert (= b (m_valueMyInteger temp1)))
```

が生成される。


### <a name="get_szarray_datatypes_structure"> 1 次元配列
基本構造は以下のように（通常型と同じ定義は省略）：

```lisp
; 宣言
<TSZArraySentence>          ::= <SZArraySentence>
<SZArraySentence>           ::= (declare-datatypes (T) ((<TypeNameSymbol> <NullConstructorSymbol> <ConstructorSymbol>)))
<ConstructorSymbol>         ::= (<TypeNameSymbol> <PointerAccessorSymbol> <TypeAccessorSymbol> <AccessorSymbol>)
<AccessorSymbol>            ::= (value<TypeNameSymbol> <SortSymbol>)
<SortSymbol>                ::= <SortNameSymbol> | (<SortNameSymbol> <SortNameSymbol>*)

; 新しいインスタンス
<Construction>              ::= (<TypeNameSymbol> <PointerConstruction> <TypeConstruction> <AccessorConstruction>)
<PointerConstruction>       ::= <PointerSequence>
<AccessorConstruction>      ::= <SortConstruction>

; アクセッサの実行
<AccessorInvocation>        ::= (value<TypeNameSymbol> a)

; アクセッサの実行の制約
<Assertion>                 ::= (assert (= b <AccessorInvocation>))

```
* `<TypeNameSymbol>`  
`SZArray` 固定。

`Seq` だと `null` が表せれないので、`SZArray` で包むイメージ。例えば、`int[]` は `(SZArray SystemInt32)`、`string` は `(SZArray SystemString)` とかになる。


### <a name="get_array_datatypes_structure"> 多次元配列
考え中。。。


### <a name="get_generic_datatypes_structure"> ジェネリック
考え中。。。



## <a name="get_datatypes_type"> 型から型を表す Datatypes を取得する
基本構造は以下のように：

```lisp
<TypeSentence>              ::= (declare-datatypes () ((Type nullType (Type (pointerType Int) (typeType Type)))))
```
`as` 演算が出てくる時に利用する。詳細は[継承が絡む式、どう制約として表現するの？ってテスト](https://github.com/urasandesu/Fayle/wiki/ja$Inheritance#%E7%B6%99%E6%89%BF%E3%81%8C%E7%B5%A1%E3%82%80%E5%BC%8F%E3%81%A9%E3%81%86%E5%88%B6%E7%B4%84%E3%81%A8%E3%81%97%E3%81%A6%E8%A1%A8%E7%8F%BE%E3%81%99%E3%82%8B%E3%81%AE%E3%81%A3%E3%81%A6%E3%83%86%E3%82%B9%E3%83%88)を参照。



## <a name="make_variable_name"> SSA 形式な変数名を生成する
方針としては、以下のような感じで：

* メソッド内でのみ有効な変数（ローカル変数、パラメータ）については、`ICSharpCode.Decompiler.FlowAnalysis` が付与してるスタック変数名（tempX）をそのまま使う。
* メソッド外でも有効な変数（フィールド）については、対象のフィールドを含むインスタンスを格納する変数を `this + <バージョン>` とし、[最新の変数名を取得する](#get_latest_variable_name)時に計算する。
* 共通の方針として、ストア系の命令（`stfld` とか `stloc` とか）では、SMT-LIB 標準形式へのエンコードをしない（スタック変数が評価スタックが増える毎に生成される仕様のため）。



## <a name="get_latest_variable_name"> SSA 形式な変数群から最新の変数名を取得する
大まかな流れは以下：

1. SMT-LIB 標準形式に変換時、現在処理中のコンテキストにアクセスできるようにする。
2. ストア系の命令で、現在処理中のコンテキストに、ストア対象とスタック変数を紐付けし、保存する。
3. ロード系の命令で、ロード対象がスタック変数に紐付けられていないかを、現在処理中のコンテキストに問い合わせる。なお、同じ 1 つ目のローカル変数でも、現在解析中のメソッドとは別のインスタンス メソッドの呼び出しにより、内部で `stfld` されて状態が変わっていることがある。従って、検索処理は、以下の通り再帰的に紐付きを検索しなければならない： 
  1. ローカル変数と紐付いているスタック変数を検索する。
  2. スタック変数に紐付いているインスタンス変数を検索する。

例えば、
```
IL_0000: temp1 = newobj instance void HowDoesPexWork.StateRelation3/MyInteger::.ctor()
IL_0005: stloc.0(temp1)
IL_0006: temp2 = ldloc.0
IL_0007: temp3 = ldarg.0
; MyInteger::Set(int32)
IL_0008: callvirt instance void HowDoesPexWork.StateRelation3/MyInteger::Set(int32) (temp2, temp3)
IL_0008: IL_0000: temp1 = ldarg.0
IL_0008: IL_0001: temp2 = ldarg.1
IL_0008: IL_0002: stfld int32 HowDoesPexWork.StateRelation3/MyInteger::m_value (temp1, temp2)
IL_0008: IL_0007: ret
IL_000d: temp4 = ldloc.0
```

があった場合、

1. `IL_0005: stloc.0(temp1)` で、ローカル変数 0 と `temp1` を紐付け。
2. `IL_0006: temp2 = ldloc.0` でローカル変数 0 に紐付いているスタック変数を検索→`temp1` が見つかる。さらに `temp1` に紐付いているインスタンス変数を検索→なし。従って、これは `IL_0006: temp2 = temp1` と同義。
3. `IL_0008: IL_0002: stfld int32 HowDoesPexWork.StateRelation3/MyInteger::m_value (temp1, temp2)` で、`temp1` と `this1` を紐付け。
4. `IL_0008: callvirt instance void HowDoesPexWork.StateRelation3/MyInteger::Set(int32) (temp2, temp3)` は別メソッド呼び出しなので、この制約を取り込む際に引数を紐付け（現在のメソッドの `temp2` と別メソッドの引数 0）。
5. `IL_000d: temp4 = ldloc.0` で、ローカル変数 0 に紐付いているスタック変数を検索→`temp1` が見つかる。さらに `temp1` に紐付いているインスタンス変数を検索→現在のメソッドの `temp2` →別メソッドの引数 0→別メソッドの `temp1`→別メソッドの `this1` が見つかる。従って、これは `IL_000d: temp4 = 別メソッドの this1` と同義。

と計算が進むため、制約は、

```lisp
(assert (= temp1 (MyInteger 0 0)))
(assert (= temp2 temp1))
(assert (= temp3 arg_0))
; MyInteger::Set(int32)
(assert (= MyInteger_Set_arg_0 temp2))
(assert (= MyInteger_Set_arg_1 temp3))
(assert (= MyInteger_Set_temp1 MyInteger_Set_arg_0))
(assert (= MyInteger_Set_temp2 MyInteger_Set_arg_1))
(assert (= MyInteger_Set_this1 (MyInteger (pointer MyInteger_Set_temp1) MyInteger_Set_temp2)))
(assert (= temp4 MyInteger_Set_this1))
```

となる（※完全版は[こちら](https://github.com/urasandesu/Fayle/wiki/ja$Parameterized-Unit-Testing$State-Relation#staterelation-3)を参照）。



## <a name="get_instance_pointer"> インスタンスからポインタを取得する
[上記](#get_datatypes_structure)の `<PointerAccessorSymbol>` で定義したポインタへのアクセッサを使って表現する。

例えば、
```cs
public static void Foo(MyList l1, MyList l2)
{
    if (l1 == l2)
        throw new Exception("reference comparison!");
}
```

のような参照の比較であれば、IL 上、
```
IL_0001: temp1 = ldarg.0
IL_0002: temp2 = ldarg.1
IL_0003: temp3 = ceq(temp1, temp2)
IL_0005: temp4 = ldc.i4.0
IL_0006: temp5 = ceq(temp3, temp4)
IL_0008: stloc.0(temp5)
IL_0009: temp6 = ldloc.0
IL_000a: brtrue.s IL_0017 (temp6)
```

となるため、
```lisp
(assert (= temp1 arg_0))
(assert (= temp2 arg_1))
(assert (= temp3 (= (pointerMyList temp1) (pointerMyList temp2))))
(assert (= temp4 false))
(assert (= temp5 (= temp3 temp4)))
(assert (= temp6 temp5))
(assert temp6)
```

のように制約が書ける。

