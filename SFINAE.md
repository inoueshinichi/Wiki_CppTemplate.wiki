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
+ 型の特徴(整数型,ポインタ型,参照型,クラス,継承関係)などを判定したり, 型の特徴を操作するためのメタ関数

### 簡単な型特性メタ関数の例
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

// 判定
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