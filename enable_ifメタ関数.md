### 参考


## enable_if
+ SFINAEを利用して任意のオーバーロードを呼び出すためのメタ関数
+ Boost版とSTL版の2種類がある
+ Boost版は高階メタ関数(メタ関数を引数に受け取るメタ関数)
+ STL版は通常のメタ関数
+ Boostのboost::enable_if_c と std::enable_if が同じ.
+ STL版std::enable_ifはboolのみを引数に取る方式.
+ Boost版にはboost::enable_ifとboost::disable_ifの2種類がある
+ STL版にはstd::disable_ifはない

### Boost版 enable_if
```
//#include <boost/utility/enable_if.hpp>
// プライマリーテンプレート
template <bool B, typename T = void>
struct enable_if_c
{
  typedef T type;
};

// 部分特殊化テンプレート
template <typename T>
struct enable_if_c<false, T>
{};

// 判別用クラス
template <typename Condition, typename T = void>
struct enable_if : public enable_if_c<Condition::value, T>
{};


/* Tがadd(U)を持っているか判別 */

struct had_add_member_impl
{
  template <typename T, typename U>
  static auto check(T*,U*) -> decltype(std::declval<T>().add(std::declval<U>()), std::true_type());

  template <typename T, typename U>
  static auto check(...) -> std::false_type;
};

template <typename T, typename U>
struct has_add_member : public decltype(has_add_member_impl::check<T,U>(nullptr,nullptr))
{};

// 関数テンプレートのoperator+
// 型Tがadd(U)メンバ関すを保つ場合だけ, インスタンス化される
template <typename T, typename U, typename enable_if<has_add_member<T,U>::check(nullptr,nullptr)>::type* = nullptr>
T operator+(const T& a, const T& b)
{
  return a.add(b);
}
```
+ enable_if_cは, テンプレートパラメータBがtrueの場合にのみ戻り値typeを定義している.
+ Bがfalseの場合, enable_if_cの戻り値typeを使おうとするとコンパイルエラーになる.
+ enable_if/enable_if_cは, 条件がtrueの場合, 戻り値であるtypeを返す. デフォルトでは, voidを返す.
+ Boost版の場合, Condition型にvalue変数が存在することが条件なので, 使い勝手が悪い.
+ 使い方 `template <typename ENTITY, boost::enable_if<is_class<ENTITY>>::type* = nullptr>`をテンプレート関数やテンプレートクラスにつける
+ ENTITYがクラス型の場合`boost::enable_if<is_class<ENTITY>>::type`は`void`型になる.
+ nullptrは型のみに代入できる構文をもつ

### 注意 C++11からC++14以降における変更点
+ `CLASS::type`を`CLASS_t`に変更可能(推奨)
+ `CLASS::value`を`CLASS_v`に変更可能(推奨)
+ コンパイル時の高階メタ関数による静的if文は使用しない(boost::enable_ifよりstd::enable_ifを使用しよう)

### C++標準(STL)版 enable_if
```
#include <type_traits> // std::enable_if

// クラス型を判別する構造体
struct is_class_impl
{
  template <typename T>
  static auto check(void (T::*)()) -> std::true_type;

  template <typename T>
  static auto check(...) -> std::false_type;
};

// クラス型を判別するクラス
template <typename T>
struct is_class : public decltype(is_class_impl::check<T>(nullptr))
{};

template <typename T>
constexpr bool is_class_v = is_class<T>::value; // std::true_type or std::false_typeのvalue


/* 判別 */

// オーバーロード対象のテンプレート関数
template <typename T, typename std::enable_if_t<is_class_v<T>>* = nullptr>
void check_class(T v) { std::cout << "クラスです << std::endl; }
template <typename T, typename std::enable_if_t<!is_class_v<T>>* = nullptr>
void check_class(T v) { std::cout << "クラスではない" << std::endl; }

struct X {};

int main(int, char**)
{
  int i(100);
  X x;
  check_class<int>(i); // クラスではない
  check_class<X>(x);   // クラスです
}

```


