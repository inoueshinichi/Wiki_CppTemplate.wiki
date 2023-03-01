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
```
+ enable_if_cは, テンプレートパラメータBがtrueの場合にのみ戻り値typeを定義している.
+ Bがfalseの場合, enable_if_cの戻り値typeを使おうとするとコンパイルエラーになる.
+ enable_if/enable_if_cは, 条件がtrueの場合, 戻り値であるtypeを返す. デフォルトでは, voidを返す.
+ Boost版の場合, Condition型にvalue変数が存在することが条件なので, 使い勝手が悪い.
+ 使い方 `template <typename ENTITY, boost::enable_if<boost::is_class<ENTITY>>::type* = nullptr>`をテンプレート関数やテンプレートクラスにつける
+ ENTITYがクラス型の場合`boost::is_class<ENTITY>>::type`は`void`型になる.
+ nullptrは型のみに代入できる構文をもつ

### C++標準(STL)版 enable_if
```

```