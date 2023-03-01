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


```


### C++標準(STL)版 enable_if
```

```