# test*.gp の公式の証明

このフォルダの gp ファイルは、和の公式と、母関数（test_exp_3.gp では関数方程式）から直接計算した値を比べている。和の公式は test.gp・test_exp.gp・test_exp_2.gp では `a(...)`、test_exp_3.gp では `b(...)` である。ここでは、各和の公式が直接計算の値に等しいことを証明する。

| ファイル | 内容 | 節 |
| ----- | ----- | ----- |
| [test.gp](test.gp) | $`[x^n]\,F(x)^n`$ | 2 |
| [test_exp.gp](test_exp.gp) | $`\frac1x\,\mathrm{Series\_Reversion}(x\,g(x))`$ | 3 |
| [test_exp_2.gp](test_exp_2.gp) | e.g.f. $`\frac1x\,\mathrm{Series\_Reversion}\bigl(\frac{(s+t)x}{s\,e^{(s+t)x}+t}\bigr)`$ | 4 |
| [test_exp_3.gp](test_exp_3.gp) | e.g.f. $`A=\exp(q\,x\,A^{s/q}P(xA^{r/q})^t)\,P(xA^{r/q})^{qu}`$ | 5 |

## 1. 記号と補題

- $`[x^m]G`$ は $`G`$ の $`x^m`$ の係数を表す。
- 二項係数は、任意の整数 $`a`$ と整数 $`k\ge0`$ に対して $`\binom{a}{k}=\frac{a(a-1)\cdots(a-k+1)}{k!}`$ とする（$`a<0`$ でもこの多項式の値）。PARI の `binomial(a, k)` も $`k\ge0`$ ではこの値になる。
- gp の公式では、`binomial` の第2引数はいつも 0 以上である（`k`、`n-s*k`（$`k\le\lfloor n/s\rfloor`$）、`n-k`（$`k\le n`$）など）。第2引数が負のときの値は PARI のバージョンによって異なる（たとえば 2.17 では Loeb の拡張が使われ、$`k\le n<0`$ なら `binomial(n, k)` は `binomial(n, n-k)` に等しく 0 でない。例：`binomial(-2, -2) = 1`）が、ここでは使われないので結果に影響しない（バージョンによる違いは [basic.md](../basic/basic.md#注意) を参照）。
- $`s\ge1`$ とする。

**補題 1**（二項級数）任意の整数 $`a`$ に対し

```math
(1+y)^a=\sum_{k\ge0}\binom{a}{k}y^k,\qquad (1-y)^{-a}=\sum_{k\ge0}\binom{a+k-1}{k}y^k,\qquad (-1)^k\binom{a+k-1}{k}=\binom{-a}{k}.
```

特に $`[x^j](1+x)^c=\binom{c}{j}`$、$`[x^j](1-x)^{-c}=\binom{c+j-1}{j}`$。

**補題 2**（3項の展開）任意の整数 $`a`$ に対し

```math
\begin{aligned}
(1-x+x^s)^{a}&=\sum_{k\ge0}\binom{a}{k}x^{sk}(1-x)^{a-k},\\
(1-x+x^s)^{-a}&=\sum_{k\ge0}(-1)^k\binom{a+k-1}{k}x^{sk}(1-x)^{-a-k},\\
(1-x-x^s)^{-a}&=\sum_{k\ge0}\binom{a+k-1}{k}x^{sk}(1-x)^{-a-k},\\
(1+x+x^s)^{a}&=\sum_{k\ge0}\binom{a}{k}x^{sk}(1+x)^{a-k}.
\end{aligned}
```

証明：$`1-x+x^s=(1-x)(1+y)`$、$`1-x-x^s=(1-x)(1-y)`$（$`y=\frac{x^s}{1-x}`$）、$`1+x+x^s=(1+x)(1+\frac{x^s}{1+x})`$ と分けて補題 1 を使う。$`\frac{x^s}{1\mp x}`$ は $`x^s`$ で割り切れる（$`s\ge1`$）ので、$`k`$ についての和は形式的べき級数として意味をもつ。

**補題 3**（ラグランジュの反転公式）$`\varphi(0)\ne0`$ のとき、$`B=x\,\varphi(B)`$ をみたすべき級数 $`B`$ について $`[x^m]B=\frac1m[y^{m-1}]\varphi(y)^m`$。

系：$`g(0)=1`$ とし、$`B=\mathrm{Series\_Reversion}(x\,g(x))`$ とする。$`B\,g(B)=x`$、すなわち $`B=x/g(B)`$ なので

```math
[x^n]\frac{B}{x}=[x^{n+1}]B=\frac{1}{n+1}[y^n]\,g(y)^{-(n+1)}.
```

## 2. test.gp

test_exp.gp でも使うので、一般に $`c_F(N,m)=[x^m]F(x)^N`$ を求める。和はすべて $`k=0,\ldots,\lfloor m/s\rfloor`$ でとる（$`k>m/s`$ では $`x^{sk}`$ が $`x^m`$ より高次なので寄与しない）。このため、二項係数の第2引数 $`m-sk`$ は 0 以上になる。

各 $`F`$ について、$`F^N`$ を補題 1・2 で展開し、$`x^{sk}`$ を除いた残りの $`x^{m-sk}`$ の係数を補題 1 でとる。

**(1)** $`F=\dfrac{1}{(1-x)^u(1-x+x^s)^t}`$（Cf. [A372462](https://oeis.org/A372462)）

```math
F^N=\sum_k(-1)^k\binom{tN+k-1}{k}x^{sk}(1-x)^{-(t+u)N-k},\qquad
c_F(N,m)=\sum_k(-1)^k\binom{tN+k-1}{k}\binom{(t+u)N+k+m-sk-1}{m-sk}.
```

**(2)** $`F=\dfrac{1}{(1-x)^u(1-x-x^s)^t}`$（Cf. [A372233](https://oeis.org/A372233)）

```math
F^N=\sum_k\binom{tN+k-1}{k}x^{sk}(1-x)^{-(t+u)N-k},\qquad
c_F(N,m)=\sum_k\binom{tN+k-1}{k}\binom{(t+u)N+k+m-sk-1}{m-sk}.
```

**(3)** $`F=\dfrac{(1-x+x^s)^t}{(1-x)^u}`$

```math
F^N=\sum_k\binom{tN}{k}x^{sk}(1-x)^{-(u-t)N-k},\qquad
c_F(N,m)=\sum_k\binom{tN}{k}\binom{(u-t)N+k+m-sk-1}{m-sk}.
```

**(4)** $`F=\dfrac{(1-x)^u}{(1-x-x^s)^t}`$

```math
F^N=\sum_k\binom{tN+k-1}{k}x^{sk}(1-x)^{-(t-u)N-k},\qquad
c_F(N,m)=\sum_k\binom{tN+k-1}{k}\binom{(t-u)N+k+m-sk-1}{m-sk}.
```

**(5)** $`F=(1+x)^u(1+x+x^s)^t`$

```math
F^N=\sum_k\binom{tN}{k}x^{sk}(1+x)^{(t+u)N-k},\qquad
c_F(N,m)=\sum_k\binom{tN}{k}\binom{(t+u)N-k}{m-sk}.
```

**(6)** $`F=\dfrac{1}{(1-x)^u(1-x^s)^t}`$（Cf. [A370274](https://oeis.org/A370274)）

```math
F^N=\sum_k\binom{tN+k-1}{k}x^{sk}(1-x)^{-uN},\qquad
c_F(N,m)=\sum_k\binom{tN+k-1}{k}\binom{uN+m-sk-1}{m-sk}.
```

**(7)** $`F=\dfrac{(1+x^s)^t}{(1-x)^u}`$（Cf. [A370244](https://oeis.org/A370244)）

```math
F^N=\sum_k\binom{tN}{k}x^{sk}(1-x)^{-uN},\qquad
c_F(N,m)=\sum_k\binom{tN}{k}\binom{uN+m-sk-1}{m-sk}.
```

**(8)** $`F=\dfrac{(1+x)^u}{(1-x^s)^t}`$（Cf. [A370214](https://oeis.org/A370214)）

```math
F^N=\sum_k\binom{tN+k-1}{k}x^{sk}(1+x)^{uN},\qquad
c_F(N,m)=\sum_k\binom{tN+k-1}{k}\binom{uN}{m-sk}.
```

**(9)** $`F=(1+x)^u(1+x^s)^t`$（Cf. [A370194](https://oeis.org/A370194)）

```math
F^N=\sum_k\binom{tN}{k}x^{sk}(1+x)^{uN},\qquad
c_F(N,m)=\sum_k\binom{tN}{k}\binom{uN}{m-sk}.
```

test.gp の `a(n)` は $`c_F(n,n)`$ である。$`N=m=n`$ とおくと

```math
(t+u)n+k+n-sk-1=(t+u+1)n-(s-1)k-1,\qquad un+n-sk-1=(u+1)n-sk-1
```

などとなり、9 個とも gp の `a(n)` に一致する。

- (3) は (1) で $`t\to-t`$ としたもの（補題 1 の $`(-1)^k\binom{-tN+k-1}{k}=\binom{tN}{k}`$ による）。(4) は (2) で $`u\to-u`$ としたもの。gp のコメント「実質的に同じ」はこのこと。

## 3. test_exp.gp

各ブロックは $`\frac1x\,\mathrm{Series\_Reversion}(x\,g(x))`$ で、どれも $`g(0)=1`$。補題 3 の系より

```math
a(n)=\frac{1}{n+1}[y^n]\,g(y)^{-(n+1)}=\frac{c_F(n+1,\,n)}{n+1},\qquad F=\frac1g.
```

$`F=1/g`$ は、それぞれ 2 節の同じ番号の $`F`$ になる。

| # | $`x\,g(x)`$ | Cf. |
| ----- | ----- | ----- |
| (1) | $`x(1-x)^u(1-x+x^s)^t`$ | [A368969](https://oeis.org/A368969) |
| (2) | $`x(1-x)^u(1-x-x^s)^t`$ | [A368961](https://oeis.org/A368961) |
| (3) | $`x(1-x)^u/(1-x+x^s)^t`$ | [A369229](https://oeis.org/A369229) |
| (4) | $`x(1-x-x^s)^t/(1-x)^u`$ | [A369486](https://oeis.org/A369486) |
| (5) | $`x/\bigl((1+x)^u(1+x+x^s)^t\bigr)`$ | [A369477](https://oeis.org/A369477) |
| (6) | $`x(1-x)^u(1-x^s)^t`$ | [A369296](https://oeis.org/A369296) |
| (7) | $`x(1-x)^u/(1+x^s)^t`$ | [A369262](https://oeis.org/A369262) |
| (8) | $`x(1-x^s)^t/(1+x)^u`$ | [A369399](https://oeis.org/A369399) |
| (9) | $`x/\bigl((1+x)^u(1+x^s)^t\bigr)`$ | [A369440](https://oeis.org/A369440) |

（gp の `x/(1-x)^u*(1-x-x^s)^t` は PARI では $`x(1-x-x^s)^t/(1-x)^u`$ と解釈される。(8) も同様。）

$`N=n+1,\ m=n`$ とおくと

```math
(t+u)(n+1)+k+n-sk-1=(t+u+1)(n+1)-(s-1)k-2,\qquad u(n+1)+n-sk-1=(u+1)(n+1)-sk-2
```

などとなり、9 個とも gp の `a(n)` に一致する。証明は $`t,u`$ の符号によらないので、(2) で gp のループが $`t\ge0`$ だけでも、公式は $`t<0`$ でも成り立つ。

## 4. test_exp_2.gp

$`s+t\ne0`$ とし、$`c=s+t`$、$`g(x)=\dfrac{c}{s\,e^{cx}+t}`$ とおく。$`g(0)=1`$ なので補題 3 の系より

```math
[x^n]\frac{B}{x}=\frac{1}{n+1}[y^n]\Bigl(\frac{s\,e^{cy}+t}{c}\Bigr)^{n+1}
=\frac{1}{(n+1)c^{n+1}}\sum_{k=0}^{n+1}\binom{n+1}{k}s^kt^{n+1-k}\,[y^n]e^{kcy}.
```

$`[y^n]e^{kcy}=\frac{(kc)^n}{n!}`$ なので

```math
a(n)=n!\,[x^n]\frac{B}{x}=\frac{1}{(s+t)(n+1)}\sum_{k=0}^{n+1}\binom{n+1}{k}s^kt^{n+1-k}k^n.
```

ここで $`0^0=1`$（PARI でも `0^0 = 1`）。Cf. [A371005](https://oeis.org/A371005)（$`s=2,t=-1`$）、[A371006](https://oeis.org/A371006)（$`s=3,t=-2`$）、[A371007](https://oeis.org/A371007)（$`s=3,t=-1`$）、[A371008](https://oeis.org/A371008)（$`s=-2,t=3`$）、[A371009](https://oeis.org/A371009)（$`s=-1,t=3`$）。

## 5. test_exp_3.gp

2 つのブロックをまとめて扱う。

**定理** $`P(y)=1+y`$ または $`P(y)=\frac{1}{1-y}`$ とする。整数 $`q\ge1`$、$`r,s\ge0`$、$`t,u`$ に対し、$`A(0)=1`$ で

```math
A=\exp\bigl(q\,x\,A^{s/q}P(xA^{r/q})^t\bigr)\,P(xA^{r/q})^{qu}
```

をみたすべき級数 $`A`$ について

```math
n!\,[x^n]A=q\,n!\sum_{k=0}^{n}\frac{\alpha^{k-1}}{k!}\,[y^{n-k}]P(y)^{\beta},\qquad
\alpha=rn+(s-r)k+q,\quad \beta=run+((s-r)u+t)k+qu.
```

- $`P=1+y`$ のとき $`[y^{j}]P^\beta=\binom{\beta}{j}`$ で、1 つ目のブロックの `b` になる。
- $`P=\frac1{1-y}`$ のとき $`[y^{j}]P^\beta=\binom{\beta+j-1}{j}`$ で、$`\beta+(n-k)-1=(ru+1)n+((s-r)u+t-1)k+qu-1`$ より 2 つ目のブロックの `b` になる。

**解の存在と gp の反復**　右辺では $`A`$ がいつも $`x`$ と掛け合わされて現れる（$`x\,A^{s/q}`$、$`xA^{r/q}`$）。そのため、$`A\equiv A'\pmod{x^m}`$（$`m\ge1`$）なら、右辺どうしは $`\pmod{x^{m+1}}`$ で一致する。よって $`A(0)=1`$ をみたす解はただ一つ存在し、gp の `a` のように $`A=1`$ から右辺への代入を $`n`$ 回くり返すと、$`x^n`$ の係数まで正しい $`A`$ が得られる。

**証明**

(i) 書き直し。$`C=A^{1/q}`$（定数項 1 の $`q`$ 乗根）とおくと

```math
C=\exp\bigl(x\,C^sP(xC^r)^t\bigr)\,P(xC^r)^u.
```

$`a=x\,C^sP(xC^r)^t`$、$`b=x\,C^r`$ とおくと $`C=e^aP(b)^u`$ なので

```math
a=x\,e^{sa}P(b)^{su+t},\qquad b=x\,e^{ra}P(b)^{ru},\qquad A=C^q=e^{qa}P(b)^{qu}.
```

(ii) 多変数のラグランジュの反転公式（Lagrange–Good）。変数 $`x_1,x_2`$ を用意し

```math
a=x_1f_1(a,b),\quad b=x_2f_2(a,b),\qquad f_1(y_1,y_2)=e^{sy_1}P(y_2)^{su+t},\quad f_2(y_1,y_2)=e^{ry_1}P(y_2)^{ru}
```

を考える（$`f_1(0,0)=f_2(0,0)=1`$）。$`H=e^{qy_1}P(y_2)^{qu}`$ に対し

```math
[x_1^{k}x_2^{j}]\,H(a,b)=[y_1^{k}y_2^{j}]\,H\,f_1^{k}f_2^{j}\,\Delta,\qquad
\Delta=\det\Bigl(\delta_{il}-y_l\frac{\partial\log f_i}{\partial y_l}\Bigr)_{i,l=1,2}.
```

この連立方程式の解（定数項 0 のべき級数）はただ一つで、$`x_1=x_2=x`$ とおいたものは (i) の連立方程式をみたす。(i) の連立方程式の解も同じ理由でただ一つなので、これは (i) の $`a,b`$ に一致する。よって $`[x^n]A=\sum_{k+j=n}[x_1^kx_2^j]H(a,b)`$。

(iii) 計算。$`j=n-k`$ とすると

```math
H\,f_1^{k}f_2^{j}=e^{\alpha y_1}P(y_2)^{\beta},\qquad \alpha=q+sk+rj,\quad \beta=qu+(su+t)k+ruj
```

で、これは定理の $`\alpha,\beta`$ と同じ。$`Y=y_2P'(y_2)/P(y_2)`$ とおくと

```math
\Delta=(1-sy_1)(1-ruY)-(su+t)Y\cdot ry_1=1-sy_1-ruY-rt\,y_1Y.
```

(iv) 補題。$`G`$ を $`y`$ のべき級数とすると $`[y^m]\,y\,G'(y)=m\,[y^m]G`$。$`G=e^{\alpha y}`$、$`G=P(y)^\beta`$ にあてはめると

```math
\alpha\,[y_1^k]\,y_1e^{\alpha y_1}=k\,[y_1^k]e^{\alpha y_1},\qquad
\beta\,[y_2^j]\,Y\,P(y_2)^\beta=j\,[y_2^j]P(y_2)^\beta.
```

$`e=[y_1^k]e^{\alpha y_1}=\alpha^k/k!`$、$`p=[y_2^j]P(y_2)^\beta`$、$`L=[y_1^ky_2^j]\,e^{\alpha y_1}P(y_2)^\beta\Delta`$ とおくと

```math
\alpha\beta\,L=e\,p\,(\alpha\beta-sk\beta-ruj\,\alpha-rt\,kj).
```

(v) 右辺の括弧を計算する。$`\alpha-sk=q+rj`$ なので

```math
\alpha\beta-sk\beta-ruj\,\alpha-rt\,kj
=q\beta+rj\bigl(\beta-u(q+sk+rj)-tk\bigr)=q\beta+rj\cdot0=q\beta.
```

よって $`\alpha\beta L=q\beta\,e\,p`$。$`n,k,q,r,s`$ を固定すると、$`L,\beta,p`$ は $`u,t`$ の多項式で、$`\beta`$ は（$`u`$ の係数が $`\alpha\ne0`$ なので）0 でない多項式。また $`\alpha\ge q\ge1`$。したがって

```math
L=\frac{q}{\alpha}\,e\,p=q\,\frac{\alpha^{k-1}}{k!}\,[y^{n-k}]P(y)^\beta.
```

$`k=0,\ldots,n`$ について足して $`n!`$ をかければ定理を得る。∎

参考：I. J. Good, Generalizations to several variables of Lagrange's expansion, with applications to stochastic processes, Proc. Cambridge Philos. Soc. 56 (1960), 367–380.

## 6. 数値での確認（2026-12-26）

4 本の gp をそのまま PARI/GP 2.17.3 で実行し、次の範囲のすべての組で `a` と `b` が一致した（出力は `done` のみ）。

| ファイル | 範囲 |
| ----- | ----- |
| [test.gp](test.gp) | $`1\le s\le10`$、$`-10\le t\le10`$、$`-20\le u\le20`$、$`0\le n\le20`$ |
| [test_exp.gp](test_exp.gp) | 同上（(2) だけ $`0\le t\le10`$） |
| [test_exp_2.gp](test_exp_2.gp) | $`-10\le s,t\le10`$（$`s+t\ne0`$）、$`0\le n\le20`$ |
| [test_exp_3.gp](test_exp_3.gp) | $`1\le q\le4`$、$`0\le r,s\le3`$、$`-5\le t,u\le5`$、$`0\le n\le15`$ |

- 同じ範囲で、`binomial` の第2引数が負になる呼び出しがないことも確かめた（`binomial` を「第2引数が負ならエラー」とする関数に置き換えて実行）。したがって、第2引数が負のときの PARI のバージョンによる違いは結果に影響しない。
- 2 節の $`c_F(N,m)`$ は、gp が試す $`N=m`$、$`N=m+1`$ 以外も含めて $`-3\le N\le6`$、$`0\le m\le12`$（$`1\le s\le5`$、$`-4\le t,u\le4`$）で確かめた。
- 5 節 (iv)・(v) の項ごとの等式 $`L=q\,\alpha^{k-1}/k!\cdot p`$ も、両方の $`P`$ について $`n\le8`$ で確かめた。
- 5 節 (ii)〜(v) の結果 $`[x_1^kx_2^j]\,H(a,b)=q\,\alpha^{k-1}/k!\cdot[y^j]P(y)^\beta`$ も、$`x_1,x_2`$ の連立方程式を反復で直接解いて確かめた（両方の $`P`$、$`1\le q\le3`$、$`0\le r,s\le2`$、$`-2\le t,u\le2`$、$`k+j\le6`$）。Good の公式の当てはめ方（行列式の向きを含む）も、これで独立に確かめられる。
