# 型、どう Datatypes として表現するの？ってテスト
[この辺](http://sdl.ist.osaka-u.ac.jp/pman/pman3.cgi?MODE=list;MENU=simple;FROM=year;SEARCH=;LOGIC=and;SORT=y_t_descend;PTYPE=all;LANG=ja)の論文を参考に（サンプル コードはビルドできないので、観点をいただく感じで）。必要な処理は以下の通りらしい：

1. [型から型の構造を表す Datatypes を取得する](#get_datatypes_structure)
  1. [宣言](#datatypes_declaration)
  2. [null](#null_construction)
  3. [新しいインスタンス](#construction)
  4. [ポインタの実行](#pointer_invocation)
  5. [型の実行](#type_invocation)
  6. [アクセッサの実行](#accessor_invocation)
2. [型から型を表す Datatypes を取得する](#get_datatypes_type)
3. [SSA 形式な変数名を生成する](#make_variable_name)
4. [SSA 形式な変数群から最新の変数名を取得する](#get_latest_variable_name)
5. [インスタンスからポインタを取得する](#get_instance_pointer)



## <a name="get_datatypes_structure"> 型から型の構造を表す Datatypes を取得する
基本構造は以下のように：


### <a name="datatypes_declaration"> 宣言
#### DatatypesSentence
```lisp
<DatatypesSentence>             ::= <DotNetTypeSentence> | <EmptySentence> | <SmtLibTypeSentence> | <TypeSentence>
<DatatypesSentence.str>         ::= (declare-datatypes <GenericParametersSymbol.str> ((<TypeNameSymbol.str> <NullConstructorSymbol.str> <ConstructorSymbol.str>)))

```

#### DotNetTypeSentence
```lisp
<DotNetTypeSentence>            ::= <BooleanSentence> | <CharSentence> | <ByteSentence> | <SByteSentence> | <Int16Sentence> | <UInt16Sentence> | 
                                    <Int32Sentence> | <UInt32Sentence> | <Int64Sentence> | <UInt64Sentence> | <SingleSentence> | <DoubleSentence> | 
                                    <IntPtrSentence> | <UIntPtrSentence> | <TypeDefinitionSentence> | <TypeSpecificationSentence> | <NStringSentence> | <ObjectSentence>
<DotNetTypeSentence.str>        ::= ; 各タイプの内容を参照

```

#### EmptySentence
```lisp
<EmptySentence>                 ::= <EmptySentence>
<EmptySentence.str>             ::= ; ブランク。

```

#### SmtLibTypeSentence
```lisp
<SmtLibTypeSentence>            ::= <BoolSentence> | <IntSentence> | <RealSentence> | <StringSentence> | <SeqSentence>
<SmtLibTypeSentence.str>        ::= ; 全てブランク（SMT-LIB 標準のソートを表すため、改めて Datatypes を宣言する必要がない）。

```

#### TypeSentence
```lisp
<TypeSentence>                  ::= <TypeSentence>
<TypeSentence.str>              ::= ; 下記「型から型を表す Datatypes を取得する」を参照。

```

#### プリミティブな .NET 型（TypeDefinitionSentence/TypeSpecificationSentence 以外の DotNetTypeSentence）
本来は `(declare-datatypes <GenericParametersSymbol.str> ((<TypeNameSymbol.str> <NullConstructorSymbol.str> <ConstructorSymbol.str>)))` で与えられるが、これらの型の SMT-LIB 標準形式文字列は一意に定まるため、以下はその具体的な値を記載。
```lisp
<BooleanSentence>               ::= <BooleanSentence>
<BooleanSentence.str>           ::= (declare-datatypes () ((Boolean (Boolean (pointerBoolean Int) (typeBoolean Type) (valueBoolean Bool)))))

<CharSentence>                  ::= <CharSentence>
<CharSentence.str>              ::= (declare-datatypes () ((Char (Char (pointerChar Int) (typeChar Type) (valueChar Int)))))
                                    ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<ByteSentence>                  ::= <ByteSentence>
<ByteSentence.str>              ::= (declare-datatypes () ((Byte (Byte (pointerByte Int) (typeByte Type) (valueByte Int)))))
                                    ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<SByteSentence>                 ::= <SByteSentence>
<SByteSentence.str>             ::= (declare-datatypes () ((SByte (SByte (pointerSByte Int) (typeSByte Type) (valueSByte Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<Int16Sentence>                 ::= <Int16Sentence>
<Int16Sentence.str>             ::= (declare-datatypes () ((Int16 (Int16 (pointerInt16 Int) (typeInt16 Type) (valueInt16 Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<UInt16Sentence>                ::= <UInt16Sentence>
<UInt16Sentence.str>            ::= (declare-datatypes () ((UInt16 (UInt16 (pointerUInt16 Int) (typeUInt16 Type) (valueUInt16 Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<Int32Sentence>                 ::= <Int32Sentence>
<Int32Sentence.str>             ::= (declare-datatypes () ((Int32 (Int32 (pointerInt32 Int) (typeInt32 Type) (valueInt32 Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<UInt32Sentence>                ::= <UInt32Sentence>
<UInt32Sentence.str>            ::= (declare-datatypes () ((UInt32 (UInt32 (pointerUInt32 Int) (typeUInt32 Type) (valueUInt32 Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<Int64Sentence>                 ::= <Int64Sentence>
<Int64Sentence.str>             ::= (declare-datatypes () ((Int64 (Int64 (pointerInt64 Int) (typeInt64 Type) (valueInt64 Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<UInt64Sentence>                ::= <UInt64Sentence>
<UInt64Sentence.str>            ::= (declare-datatypes () ((UInt64 (UInt64 (pointerUInt64 Int) (typeUInt64 Type) (valueUInt64 Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<SingleSentence>                ::= <SingleSentence>
<SingleSentence.str>            ::= (declare-datatypes () ((Single (Single (pointerSingle Int) (typeSingle Type) (valueSingle Real)))))
                                   ; Z3 の Real は数学的実数を表すため、最終的に範囲に収まるような制約の追加が必要。

<DoubleSentence>                ::= <DoubleSentence>
<DoubleSentence.str>            ::= (declare-datatypes () ((Double (Double (pointerDouble Int) (typeDouble Type) (valueDouble Real)))))
                                   ; Z3 の Real は数学的実数を表すため、最終的に範囲に収まるような制約の追加が必要。

<IntPtrSentence>                ::= <IntPtrSentence>
<IntPtrSentence.str>            ::= (declare-datatypes () ((IntPtr (IntPtr (pointerIntPtr Int) (typeIntPtr Type) (valueIntPtr Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<UIntPtrSentence>               ::= <UIntPtrSentence>
<UIntPtrSentence.str>           ::= (declare-datatypes () ((UIntPtr (UIntPtr (pointerUIntPtr Int) (typeUIntPtr Type) (valueUIntPtr Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<UIntPtrSentence>               ::= <UIntPtrSentence>
<UIntPtrSentence.str>           ::= (declare-datatypes () ((UIntPtr (UIntPtr (pointerUIntPtr Int) (typeUIntPtr Type) (valueUIntPtr Int)))))
                                   ; Z3 の Int は数学的整数を表すため、最終的に範囲に収まるような制約の追加が必要。

<NStringSentence>               ::= <NStringSentence>
<NStringSentence.str>           ::= (declare-datatypes () ((NString nullNString (NString (pointerNString Int) (typeNString Type) (valueNString String)))))

<ObjectSentence>                ::= <ObjectSentence>
<ObjectSentence.str>            ::= (declare-datatypes () ((Object nullObject (Object (pointerObject Int) (typeObject Type)))))

```

#### TypeDefinitionSentence
```lisp
<TypeDefinitionSentence>        ::= <ValueTypeSentence> | <ClassSentence>
<TypeDefinitionSentence.str>    ::= ; <DatatypesSentence> と同じなため、以下省略。

<ValueTypeSentence>             ::= <ValueTypeSentence>

<ClassSentence>                 ::= <ClassSentence>

```

#### TypeSpecificationSentence
```lisp
<TypeSpecificationSentence>     ::= <SZArraySentence> | <GenericInstSentence>
<TypeSpecificationSentence.str> ::= ; 各タイプの内容を参照

```

#### SZArraySentence
```lisp
<SZArraySentence>               ::= <SZArraySentence>
<SZArraySentence.str>           ::= (declare-datatypes (T) ((ArrayType nullArrayType (ArrayType (pointerArrayType Int) (typeArrayType Type) (valueArrayType (Seq T))))))
                                    (define-sort <TypeNameSymbol.str> <GenericParametersSymbol.str> (ArrayType <elemental TypeNameSymbol.str>))
                                    ; "elemental TypeNameSymbol.str" は配列の要素に当たるもの。

```

#### GenericInstSentence
```lisp
<GenericInstSentence>           ::= <GenericInstSentence>
<GenericInstSentence.str>       ::= (declare-datatypes <GenericParametersSymbol.str> ((<generic type definition TypeNameSymbol.str> <NullConstructorSymbol.str>? <ConstructorSymbol.str>)))
                                    (define-sort <TypeNameSymbol.str> <GenericParametersSymbol.str> (<generic type definition TypeNameSymbol.str> <generic parameter TypeNameSymbol.str>))
                                    ; ジェネリック型の定義になる型がクラスか構造体かで null を持つかどうかが決まる。
                                    ; "generic type definition TypeNameSymbol.str" はジェネリック型の定義。
                                    ; "generic parameter TypeNameSymbol.str" はジェネリック型のインスタンス化に必要なパラメータ。

```

#### 各 Symbol
```lisp
<GenericParametersSymbol>       ::= <GenericParametersSymbol>
<GenericParametersSymbol.str>   ::= (<SortNameSymbol.str>*)

<TypeNameSymbol>                ::= <EmptyTypeNameSymbol> | <TypeDefinitionNameSymbol> | <ArrayTypeNameSymbol> | <TypeTypeNameSymbol>
<TypeNameSymbol.str>            ::= ; 実際の型に依存。

<TypeDefinitionNameSymbol>      ::= <TypeDefinitionNameSymbol>
<TypeDefinitionNameSymbol.str>  ::= ; 型を一意に識別する名前。下記 NOTE 参照。

<ArrayTypeNameSymbol>           ::= <ArrayTypeNameSymbol>
<ArrayTypeNameSymbol.str>       ::= ArrayType   ; <SZArraySentence> の時に利用。System.Array と区別。

<TypeTypeNameSymbol>            ::= <TypeTypeNameSymbol>
<TypeTypeNameSymbol.str>        ::= Type        ; <TypeSentence> の時に利用。System.Type と区別。

<NullConstructorSymbol>         ::= <NullConstructorSymbol> | <NonNullConstructorSymbol>
<NullConstructorSymbol.str>     ::= null<TypeNameSymbol.str>

<NonNullConstructorSymbol>      ::= <NonNullConstructorSymbol>
<NonNullConstructorSymbol.str>  ::= ; ブランク

<ConstructorSymbol>             ::= <ConstructorSymbol> | <NonConstructorSymbol>
<ConstructorSymbol.str>         ::= (<TypeNameSymbol.str> <PointerAccessorSymbol.str> <TypeAccessorSymbol.str> <AccessorSymbol.str>*)

<NonConstructorSymbol>          ::= <NonConstructorSymbol>
<NonConstructorSymbol.str>      ::= ; ブランク

<PointerAccessorSymbol>         ::= <PointerAccessorSymbol>
<PointerAccessorSymbol.str>     ::= (pointer<TypeNameSymbol.str> Int)

<TypeAccessorSymbol>            ::= <TypeAccessorSymbol>
<TypeAccessorSymbol.str>        ::= (type<TypeNameSymbol.str> Type)

<AccessorSymbol>                ::= <AccessorSymbol>
<AccessorSymbol.str>            ::= (<AccessorNameSymbol.str><TypeNameSymbol.str> <SortSymbol.str>)

<AccessorNameSymbol>            ::= <FieldNameSymbol> | <ValueNameSymbol>
<AccessorNameSymbol.str>        ::= ; 実際の型に依存。

<FieldNameSymbol>               ::= <FieldNameSymbol>
<FieldNameSymbol.str>           ::= ; フィールド名。

<ValueNameSymbol>               ::= <ValueNameSymbol>
<ValueNameSymbol.str>           ::= value

<SortSymbol>                    ::= <SortSymbol> | <SmtLibSortSymbol>
<SortSymbol.str>                ::= <SortNameSymbol.str> | (<SortNameSymbol.str> <SortNameSymbol.str>*)

<SortNameSymbol>                ::= <SortNameSymbol>
<SortNameSymbol.str>            ::= ; 指定された文字列（例．"T" や <TypeNameSymbol.str>）。

<SmtLibSortSymbol>              ::= <IntSymbol> | <RealSymbol> | <BoolSymbol> | <SeqSymbol> | <StringSymbol>
<SmtLibSortSymbol.str>          ::= ; 実際の型に依存。

<IntSymbol>                     ::= <IntSymbol>
<IntSymbol.str>                 ::= Int

<RealSymbol>                    ::= <RealSymbol>
<RealSymbol.str>                ::= Real

<BoolSymbol>                    ::= <BoolSymbol>
<BoolSymbol.str>                ::= Bool

<SeqSymbol>                     ::= <SeqSymbol>
<SeqSymbol.str>                 ::= (Seq <SortNameSymbol.str>*) ; <SortNameSymbol> は、<GenericParametersSymbol> として持ってるやつ。

<StringSymbol>                  ::= <StringSymbol>
<StringSymbol.str>              ::= String

<TypeSymbol>                    ::= <TypeSymbol>
<TypeSymbol.str>                ::= Type

```
**NOTE**: 
* `Type` って？  
後述の「[型から型を表す Datatypes を取得する](#get_datatypes_type)」を参照。
* `<ValueTypeSentence>` にも null コンストラクタ必要？  
これがないと、その型自身をメンバーに持つようなコンポジットな型が定義できないので（Z3 の仕様）。ただし、SMT-LIB 標準型を表す `<SmtLibTypeSentence>` はコンポジットな構造になることはあり得ず、制約の簡易化のため null コンストラクタを生成しない。
* `<TypeDefinitionNameSymbol.str>` の生成方法  
型を一意に識別する名前。[Prig で生成してる識別子生成ロジック](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet#-prig-typeprig-type-introducer)が使えそう。例えば、`int` は `Int32`、`int[]` は `Int32Array` とかになる。
* `<AccessorSymbol>` の `<SortSymbol>` ってなんの型を指すの？  
フィールドであれば、そのフィールドの型。`<SmtLibTypeSentence>` であれば SMT-LIB 標準形式の各ソート。なお、後述の制約記述のため、`<SmtLibTypeSentence>` 以外の `<AccessorSymbol>` オブジェクトは、対象の型の `<DatatypesSentence>` 丸ごと抱えるイメージ。
* SMT-LIB 標準型と名前が被ってる場合？  
随時、プレフィックスとして `N` を付ける。`string` だったら `NString`。`Array` だったら `NArray` みたいな感じで。


例えば、
```cs
// 標準型 string
・・・

// 標準型 int
・・・

// 標準型の配列 int[]
・・・

// カスタム構造体 MyInteger
public struct MyInteger
{
    int m_value;
    // ・・・あとはメソッド・・・
}

// カスタム クラス MyString
public class MyString
{
    string m_data;
    // ・・・あとはメソッド・・・
}

```

を Datatypes に変換した場合、
```lisp
; 標準型 string
; 依存する型として <TypeSentence> を持つ、<SmtLibClassSentence> として表される（以下、基本的に、依存する型として <TypeSentence> は持つため省略）。
(declare-datatypes () ((NString nullNString (NString (pointerNString Int) (typeNString Type) (valueNString String)))))

; 標準型 int
; <SmtLibValueSentence> として表される。上記 NOTE の通り、null コンストラクタを持たないことがポイント。
(declare-datatypes () ((Int32 (Int32 (pointerInt32 Int) (typeInt32 Type) (valueInt32 Int)))))

; 標準型の配列 int[]
; <SZArraySentence> として表される。
(declare-datatypes () ((Int32 (Int32 (pointerInt32 Int) (typeInt32 Type) (valueInt32 Int)))))
(declare-datatypes (T) ((ArrayType nullArrayType (ArrayType (pointerArrayType Int) (typeArrayType Type) (valueArrayType (Seq T))))))
(define-sort Int32Array () (ArrayType Int32))

; カスタム構造体 MyInteger
; <ValueTypeSentence> として表される。
(declare-datatypes () ((MyInteger nullMyInteger (MyInteger (pointerMyInteger Int32) (typeMyInteger Type) (m_valueMyInteger Int32)))))

; カスタム クラス MyString
; <ClassSentence> として表される。
(declare-datatypes () ((MyString nullMyString (MyString (pointerMyString Int32) (typeMyString Type) (m_valueMyString NString)))))

```

が生成される。


### <a name="null_construction"> null
```lisp
<NullConstruction.str>          ::= <NullConstructorSymbol.str>
; ValueTypeSentence の場合
<NullConstruction.str>          ::= <Construction.str>  ; 全て初期値で
; IntSentence の場合
<NullConstruction.str>          ::= 0
; RealSentence の場合
<NullConstruction.str>          ::= 0.0
; BoolSentence の場合
<NullConstruction.str>          ::= false
; SeqSentence の場合
<NullConstruction.str>          ::= (as seq.empty (Seq <SortNameSymbol.str>*))  ; <SortNameSymbol> は、<GenericParametersSymbol> として持ってるやつ。

```

null を使った制約の例：
```lisp
; 標準型 string
(assert (= s nullNString))

; 標準型 int
(assert (= i (Int32 0 (Type 0) 0)))

; 標準型の配列 int[]
(assert (= ii nullArrayType))   ; 配列になると値型じゃなくなるよ！っていうのと、
                                ; TypeSpec なので定義側の <TypeNameSymbol.str> を使うよ！ってのに注意。

; カスタム構造体 MyInteger
(assert (= mi nullMyInteger))

; カスタム クラス MyString
(assert (= ms nullMyString))

```


### <a name="construction"> 新しいインスタンス
```lisp
<Construction.str>              ::= (<TypeNameSymbol.str> <PointerConstruction.str> <TypeConstruction.str> <AccessorConstruction.str>*)
<PointerConstruction.str>       ::= ; 現在の処理で対象のオブジェクトを一意にするシーケンス。
<AccessorConstruction.str>      ::= ; 各 <AccessorSymbol> の型の <Construction.str>。
; IntSentence の場合
<AccessorConstruction.str>      ::= N   ; N は任意の整数値。
; RealSentence の場合
<AccessorConstruction.str>      ::= R   ; R は任意の実数値。
; BoolSentence の場合
<AccessorConstruction.str>      ::= B   ; B は false or true。
; SeqSentence の場合
<AccessorConstruction.str>      ::= (as seq.empty (Seq <SortNameSymbol.str>*))
; StringSentence の場合
<AccessorConstruction.str>      ::= S   ; S は任意の文字列。

```

新しいインスタンスを使った制約の例：
```lisp
; 標準型 string
(assert (= s (NString 0 (Type 0) "hoge")))

; 標準型 int
(assert (= i (Int32 0 (Type 1) 42)))

; 標準型の配列 int[]
(assert (= ii (ArrayType 0 (Type 2) (as seq.empty (Seq Int32)))))   ; TypeSpec なので（以下略）

; カスタム構造体 MyInteger
(assert (= mi (MyInteger 0 (Type 3) (Int32 1 (Type 1) 42))))

; カスタム クラス MyString
(assert (= ms (MyString 0 (Type 4) (Int32 2 (Type 1) "hoge"))))

```


### <a name="pointer_invocation"> ポインタの実行
```lisp
<PointerInvocation.str>         ::= (pointer<TypeNameSymbol> a)

```

ポインタの実行を使った制約の例：
```lisp
; 標準型 string
(assert (or (and (= s1 nullNString) (= s2 nullNString)) 
  (=> (not (or (= s1 nullNString) (= s2 nullNString))) (= (pointerNString s1) (pointerNString s2)))))

; 標準型 int
(assert (and (= (pointerInt32 i1) (pointerInt32 i2))))

; 標準型の配列 int[]
(assert (or (and (= ii1 nullArrayType) (= ii2 nullArrayType)) 
  (=> (not (or (= ii1 nullArrayType) (= ii2 nullArrayType))) (= (pointerArrayType ii1) (pointerArrayType ii2)))))  ; TypeSpec なので（以下略）

; カスタム構造体 MyInteger
(assert (and (not (or (= mi1 nullMyInteger) (= mi2 nullMyInteger))) (= (pointerMyInteger mi1) (pointerMyInteger mi2))))

; カスタム クラス MyString
(assert (or (and (= ms1 nullMyString) (= ms2 nullMyString)) 
  (=> (not (or (= ms1 nullMyString) (= ms2 nullMyString))) (= (pointerMyString ms1) (pointerMyString ms2)))))

```
**NOTE**: 
* 参照型と値型とで制約を切り替えることが必要。  
参照型は両方 null になっても等しいものとして判定できるため、制約にその条件も足しておく。


### <a name="type_invocation"> 型の実行
```lisp
<TypeInvocation.str>            ::= (type<TypeNameSymbol> a)

```

型の実行を使った制約の例：
```lisp
; 標準型 string
(assert (or (and (= s1 nullNString) (= s2 nullNString)) 
  (=> (not (or (= s1 nullNString) (= s2 nullNString))) (= (typeNString s1) (typeNString s2)))))

; 標準型 int
(assert (= (typeInt32 i1) (typeInt32 i2)))

; 標準型の配列 int[]
(assert (or (and (= ii1 nullArrayType) (= ii2 nullArrayType)) 
  (=> (not (or (= ii1 nullArrayType) (= ii2 nullArrayType))) (= (typeArrayType ii1) (typeArrayType ii2)))))   ; TypeSpec なので（以下略）

; カスタム構造体 MyInteger
(assert (and (not (or (= mi1 nullMyInteger) (= mi2 nullMyInteger))) (= (typeMyInteger mi1) (typeMyInteger mi2))))

; カスタム クラス MyString
(assert (or (and (= ms1 nullMyString) (= ms2 nullMyString)) 
  (=> (not (or (= ms1 nullMyString) (= ms2 nullMyString))) (= (typeMyString ms1) (typeMyString ms2)))))

```
**NOTE**: 
* ポインタの実行に必要な考慮に＋α。  
型を実行して制約をかける場合は、型が null にならないよう制約をかけることを忘れずに（参照型であっても、型が null になることはありえないため、ここはかっちり制約をかけてしまって OK）。


### <a name="accessor_invocation"> アクセッサの実行
```lisp
<AccessorInvocation.str>        ::= (<AccessorNameSymbol.str><TypeNameSymbol.str> a)

```

アクセッサの実行を使った制約の例：
```lisp
; 標準型 string
(assert (=> (not (= s nullNString)) (= (valueNString s) "hoge")))

; 標準型 int
(assert (= (valueInt32 i) 42))

; 標準型の配列 int[]
(assert (=> (not (= ii nullArrayType)) (= (valueArrayType ii) (seq.unit 42)))) ; TypeSpec なので（以下略）

; カスタム構造体 MyInteger
(assert (and (not (= mi nullMyInteger)) (= (valueMyInteger mi) 42)))

; カスタム クラス MyString
(assert (=> (not (= ms nullMyString)) (= (m_valueMyString ms) "hoge")))

```
**NOTE**: 
* ポインタの実行時と同様、制約の切り替えが必要。  
参照型が null になった場合は unsat になるんじゃなくて、単に条件を満たさなくなるだけになるように制約を組む（そうしないと、例外発生パスを表現できない）。



## <a name="get_datatypes_type"> 型から型を表す Datatypes を取得する
基本構造は以下のように：
```lisp
(declare-datatypes () ((Type (Type (pointerType Int)))))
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
(assert (= temp3 (or (and (= temp1 nullMyList) (= temp2 nullMyList)) 
  (=> (not (or (= temp1 nullMyList) (= temp2 nullMyList))) (= (pointerMyList temp1) (pointerMyList temp2))))))
(assert (= temp4 false))
(assert (= temp5 (= temp3 temp4)))
(assert (= temp6 temp5))
(assert temp6)
```

のように制約が書ける。
