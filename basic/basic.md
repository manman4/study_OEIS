# basic

## 二項係数

#### よく使うもの　（簡単すぎるがよく使う変形）

binomial(n+k+1,k)/(n+k+1) = (1/(n+1)) * binomial(n+k,k)

binomial(n,k)/(k+1)! = (1/(n+1)) * binomial(n+1,n-k)/k!

binomial(r,k) = (-1)^k * binomial(k-r-1,k)

注意：　r < 0 の場合は、binomial(r,k) = binomial(r,r-k) は必ずしも成り立たない。

（k < 0 なら binomial(r,k) = 0 とする従来の扱いでの話。たとえば binomial(-1,-1) = 0 ≠ binomial(-1,0) = 1。PARI 2.17 以降は Loeb の拡張により、整数 r ならつねに成り立つ。下の「注意」を参照）


```PARI
-4 | 1 -4 10 -20
-3 | 1 -3  6 -10
-2 | 1 -2  3  -4
-1 | 1 -1  1  -1
 0 | 1  0  0   0
 1 | 1  1  0   0
 2 | 1  2  1   0
 3 | 1  3  3   1
```

（参考）　コンピュータの数学　P.161


### 負の二項係数

#### よく使うもの

(-4)^n * binomial(-1/2,n) = binomial(2*n,n)

(-4)^n * binomial(-3/2,n) = (2n+1) * binomial(2*n,n)

(-4)^n * binomial(1/2,n) = binomial(2*n,n) / (1-2n)

binomial(-k,n-k) = (-1)^(n-k) * binomial(n-1,n-k)　（n >= k >= 1）

#### あまり見かけないもの

binomial(-k,-n) = (-1)^(n-k) * binomial(n-1,k-1)　（n, k >= 1）

PARI 2.17 以降の Loeb の拡張で成り立つ。k < 0 なら 0 とする従来の扱いでは、左辺はつねに 0。

Cf. https://oeis.org/wiki/User:Peter_Luschny/ExtensionsOfTheBinomial

#### 注意

"pari-2.17.3/NEW"　で　以下のように変化した

```
  188 1) Output changes:
  189   - specify how Vec(v, n) truncates v when #v > |n|. Changes previous
  190     behaviour when n < 0: Vec([1,2,3], -2) -> [2,3]  (was [1,2])
  191     Same for Vecrev, Vecsmall, Col, and Colrev.
  192 
  193   - changed qfbred to use the same (standard) normalization as qfbredsl2 in
  194     all cases (was different for real forms)
  195 
  196   - binomial(negative t_INT, t_INT): use D. Loeb's definition which ensures
  197     (a + b)^n = sum_{k >= 0} binomial(n, k) a^(n-k) b^k for all complex
  198     numbers a, b, n with |b| < |a|. Beware that this extension is
  199     incompatible with the other traditional extension binomial(n, k) := 0
  200     if k < 0.
  201 
  202   - printf: numerical conversions now also apply (recursively) to complex
  203     numbers
```


## 形式的べき級数(FPS)

競プロではFPSで通じている。

とりあえず、この記事を理解すべき。　https://trap.jp/post/1657/

以下が特に大事

母関数を 1−ax−bx^2 +⋯ で割ることは、もらう DP A[n] += A[n - 1] * a + A[n - 2] * b + … を計算することに対応する。

実装例

https://manchanr6.blogspot.com/2023/10/231001.html

より詳しくはこちらで議論（実装）する予定

https://github.com/manman4/study_OEIS/tree/main/linear
