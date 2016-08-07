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
<TypeDefinitionSentence>    ::= (declare-datatypes () ((<TypeSortSentence> <NullConstructorSentence> <ConstructorSentence>)))
<TypeSortSentence>          ::= <TypeNameSymbol>
<NullConstructorSentence>   ::= null<TypeNameSymbol>
<ConstructorSentence>       ::= (<TypeNameSymbol> <PointerAccessorSentence> <TypeAccessorSentence> <AccessorSentence>*)
<PointerAccessorSentence>   ::= (pointer<TypeNameSymbol> Int)
<TypeAccessorSentence>      ::= (type<TypeNameSymbol> Type)
<AccessorSentence>          ::= (<FieldNameSymbol><TypeNameSymbol> <SortSentence>)
<SortSentence>              ::= <SortNameSymbol> | (<SortNameSymbol> <SortNameSymbol>*)
```
* `Type`  
後述の「[型から型を表す Datatypes を取得する](#get_datatypes_type)」を参照。
* `<TypeNameSymbol>`  
型を一意に識別する名前。[Prig で生成してる識別子生成ロジック](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet#-prig-typeprig-type-introducer)が使えそう。例えば、`int` は `SystemInt32`、`string` は `SystemString` とかになる。
* `<FieldNameSymbol>`  
フィールド名。
* `<SortNameSymbol>`  
`<TypeNameSymbol>` もしくは Z3 でサポートしている標準ソート（`Int` とか `String` とか）。


## <a name="get_szarray_datatypes_structure"> 1 次元配列
基本構造は以下のように（通常型と同じ定義は省略）：

```lisp
<SZArraySentence>           ::= (declare-datatypes (T) ((SZArray nullSZArray (SZArray (pointerSZArray Int) (typeSZArray Type) (valueSZArray (Seq T))))))
```
`Seq` だと `null` が表せれないので、`SZArray` で包む。例えば、`int[]` は `(SZArray SystemInt32)`、`string` は `(SZArray SystemString)` とかになる。


## <a name="get_array_datatypes_structure"> 多次元配列
考え中。。。


## <a name="get_generic_datatypes_structure"> ジェネリック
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

1. SMT-LIB 標準形式に変換時、現在処理中のコンテキスト（`SmtFormContext`）にアクセスできるようにする。
2. ストア系の命令で、現在処理中のコンテキストに、ストア対象とスタック変数を紐付けし、保存する。例えば、`stloc.0(temp1)` があったら、`temp1` と 1 つ目のローカル変数を紐づける。また、`stfld int32 HowDoesPexWork.StateRelation3/MyInteger::m_value (temp1, temp2)` があったら、`temp1` と `thisX` を紐付ける。  
**TODO:** メソッドの外側はどうやって追跡する？
3. ロード系の命令で、ロード対象がスタック変数に紐付けられていないかを、現在処理中のコンテキストに問い合わせる。例えば、`temp2 = ldloc.0` があったら、1 つ目のローカル変数にスタック変数が紐付けられていないかを問い合わせる。上記 2. の処理後であれば、`temp1` が紐付いているので、`(assert (= temp2 temp1))` の制約にできる。また、同じ 1 つ目のローカル変数でも、インスタンス メソッドの呼び出しにより、内部で `stfld` されていることがある。あいうえお



## <a name="get_instance_pointer"> インスタンスからポインタを取得する
あいうえお

_2016/08/07 工事中_