### 参考
+
+
+

## SFINAE(Substitution Failure Is Not An Error)
+ 「置き換え失敗はエラーではない」という意味
+ テンプレート型の「置き換え失敗はエラーでない」を利用して, 静的なポリモーフィズムや関数のオーバーロードを実現する方法.
+ コンパイラは「置き換えに失敗」したら, そのテンプレート記述されたクラスや関数をスキップして別の候補を探す.

### 簡単なSFINAEの例
```
#include <iostream>
using namespace std;
struct widget 
{
  typedef int value_type;
};

template <typename T>
void something(typename T::value_type*)
{
  cout << "value_typeを持っている" << endl;
}

template <typename T>
void something(...)
{
  cout << "それ以外" << endl;
}

/* 実行 */
int main(int, char**)
{
  something<widget>(0); // value_typeを持っている
  something<int>(0);    // それ以外
  return 0;
}
```
+ `something<int>(0)`のコンパイル時に`void something<int>(int::value_type*)`のインスタンス化を試みたが, 置き換えに失敗してスキップしている.

### 注意事項
+ テンプレートクラス・テンプレート関数・テンプレートメソッドは, テンプレートされている文脈が正しい場合, コンパイル時にそれらのインスタンス(オブジェクト変数)を生成する



## 型特性メタ関数
+ 型特性(type traits)
+ 型の特徴(整数型,ポインタ型,参照型,クラス,継承関係,式の有効性)を判定したり, 型の特徴を操作するためのメタ関数

### 型Tが特定の型であるか否かの判別をする型特性メタ関数(例)
```
/* 型がvoid型であるかを判定する型特性メタ関数 */
// プライマリーテンプレートクラス
template <typename T>
struct is_void
{
  static const bool value {false};
};

// 完全特殊化テンプレートクラス
template<>
struct is_void<void>
{
  static const bool value {true};
};

/* 判定 */
#include <iostream>
using namespace std;

int main(int, char**)
{
  cout << boolalpha;
  cout << is_void<void>::value << endl;  // true
  cout << is_void<int>::value << endl;   // false
  cout << is_void<char*>::value << endl; // false
  return 0;
}
```

### 型Tが特定の型を持っているか否かを判定する型特性メタ関数(例)
```
/* 型Tが特定の型(T::iterator*)を持っているか否かを判定する型特性メタ関数 */
// T::iterator*を引数にもつテンプレート関数
template <typename T>
constexpr bool has_iterator_impl(typename T::iterator*)
{
  return true;
}

// T::Iterator*を引数に持たないテンプレート関数
template <typename T>
constexpr bool has_iterator_impl(...)
{
  return false;
}

// 判別用テンプレート関数
template <typename T>
constexpr bool has_iterator()
{
  return has_iterator_impl<T>(nullptr);
}

/* 判定 */
#include <vector>
int main(int, char**)
{
  static_assert(
    has_iterator<std::vector<int>>(),
    "vectorはiterator型を持っている");

  static_assert(
    has_iterator<int>(),
    "intはiterator型を持っていない");

  return 0;
}
```

### 標準C++ライブラリ準拠バージョンの型Tが特定の型を持っているか否かを判定する型特性メタ関数(例)
```
// 2種類のテンプレート関数が1つの構造体に集約して, メソッドに判別機能を持たせている
struct has_iterator_impl
{
  template <typename T>
  static std::true_type check(typename T::iterator*); // iterator型をもつメソッド

  template <typename T>
  static std::false_type check(...); // iterator型を持たないメソッド
};

// 判別用クラス
template <typename T>
struct has_iterator : public decltype(has_iterator_impl::check<T>(nullptr)) 
{}; // decletypeで一時変数から型を取得(std::true_type or std::false_type)

/* 判定 */
int main(int, char**)
{
  static_assert(
    has_iterator<std::vector<int>>(),
    "vectorはiterator型を持っている");

  static_assert(
    has_iterator<int>(),
    "intはiterator型を持っていない");

  return 0;
}

```

### 型がクラスであるかを判定する(例)
+ クラス型はメンバーのアドレスを持つ
+ クラス型のみに許された構文として`void T::*`(メンバ変数のポインタ)を使用しているが, 例えば, `void(T::*)()`(メソッド関数のポインタ)でもOK
```
// クラス判別用構造体
#include <type_traits>
struct is_class_impl
{
  template <typename T>
  static std::true_type check(void T::*);

  template <typename T>
  static std::false_type check(...);
};

// 判別用クラス
template <typename T>
struct is_class : public decltype(is_class_impl<T>::check(nullptr))
{};


/* 判定 */
struct X {};

int main(int, char**)
{
  static_cast(
    is_class<X>::value,
    "Xはクラス");

  static_cast(
    is_class<int>::value,
    "intはクラスでない");

  return 0;
}
```

### 特定の式が有効であるかを判定する(例)
+ 「式が有効」とは以下3つを満たすことをいう. 変数, 関数, 型を要素とした場合,  
1. 要素が見えている(存在する) @warning 見えているけど(Headerに宣言はある), 実体がない(Sourceに定義がない)場合, コンパイルは通るけど, リンクエラーになるので注意
2. 要素がクラスメンバの場合アクセス可能である
3. 要素が関数の場合, (オーバーロード解決の結果)呼び出し可能である
+ カンマ演算子(,)が左結合であることを利用する
```
/* 代入式の有効性をチェック */

// 代入可能か否かを判別する構造体
#include <type_traits>
#include <utility>
struct is_assignable_impl
{
  template <typename T>
  static auto check(T*) -> decltype(std::declval<T&>() = std::declval<const T&>(), std::true_type()); 
  // 式が有効ならば decltype(std::true_type())となり, checkの戻り値の型はstd::true_typeになる
  // 代入の是非は, `std::declval<T&>() = std::declval<const T&>()`で決まる.

  template <typename T>
  static auto check(...) -> std::false_type;
};

// 判別クラス
template <typename T>
struct is_assignable : public decltype(is_assignable_impl::check<T>(nullptr))
{};


/* 判別 */
struct A {};
struct B { B& operator(const B&) = delete; };

int main(int, char**)
{
  static_assert(is_assignable<A>::value, "Aは代入可能");  // true
  static_assert(is_assignable<B>::value, "Bは代入不可能"); // false
 
  return 0;
}

/* 加算式の有効性をチェック */
// 加算可能か否かを判別する構造体
struct is_addable_impl
{
  template <typename T, typename U>
  static auto check(T*, U*) -> decltype(std::declval<T>() + std::declval<U>(), std::true_type());
  // 加算の是非は, `std::declval<T>() + std::declval<U>()`で決まる

  template <typename T, typename U>
  static auto check(...) -> std::false_type;
};

// 判別用クラス
template <typename T, typename U>
struct is_addable : public decltype(is_addable_impl::check<T,U>(nullptr,nullptr))
{};

/* 判定 */
struct A 
{ 
  A operator+(const A& a, const A& b) 
  {  
    A c; c.x = a.x + b.x; return c; 
  }

  template <typename U>
  A operator+(const A& a, const &U b)
  {
    A c; c.x = a.x + b.x;
  }
 };
struct B {};

int main(int, char**)
{
  cout << boolalpha;
  cout << is_addable<A,A>::value << endl; // true
  cout << is_addable<B,B>::value << endl; // false
  cout << is_addable<A,B>::value << endl; // true
  cout << is_addable<B,A>::value << endl; // false;
  cout << is_addable<int,int>::value << endl; // true
  cout << is_addable<float,int>::value << endl; //true
  cout << is_addable<int,float>::value << endl; // true
  cout << is_addable<double,int>::value << endl; // true;
```