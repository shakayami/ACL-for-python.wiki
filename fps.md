# fps
形式的べき級数ライブラリ
## 注意
現在ではmod 998244353のみに対応しています。適切なところを書き換えれば、NTT-friendlyな素数ならば対応できると思います。
## 初期化
```python
A=FPS([1,2,3,5,8])
```
とすると、A:=1+2x+3x^2+5x^3+8x^4という扱いになります。
## 基本的な演算子
```python
A=FPS([1,2,3])
B=FPS([4,5,6,7])
print(A)
print(B)
print(A+B)
print(A-B)
print(A*B)
print(A/B)
print(A>>1)
print(A<<1)
A+=B
A-=B
A*=B
A/=B
A<<=1
A>>=1
```
それぞれ全部定義されています。
## 微分・積分
```python
A=FPS([1,2,3])
print(A.diff())
#FPS([2,6])
print(A.integral())
#FPS([0,1,1,1])
```
微分と積分をします。有理数はmod 998244353で出力します。

注意：以下の提出リンク先のコードはライブラリが古いのでライブラリそのものはgithubの方からコピーすることを強く推奨します。
## log
https://judge.yosupo.jp/submission/50332

## exp
https://judge.yosupo.jp/submission/50333

## sqrt
https://judge.yosupo.jp/submission/50334

## pow
https://judge.yosupo.jp/submission/50336

## inv
https://judge.yosupo.jp/submission/50337

## Stirling Number of the First Kind
第一種スターリング数
FFTと分割統治を使う

https://judge.yosupo.jp/submission/50338

## Stirling Number of the Second Kind
第二種スターリング数

https://judge.yosupo.jp/submission/50339

## Bernoulli Number
ベルヌーイ数
母関数とinv of formal power seriesを使う

https://judge.yosupo.jp/submission/50341

## Partition Function
分割数
母関数のlogはO(NlogN)で求められるため、exp of formal power seriesで復元する

https://judge.yosupo.jp/submission/50342

## Polynomial Taylor Shift
https://judge.yosupo.jp/submission/50343

## #_p subset sum
分割数と似ている。少々ひねる必要がある。

https://judge.yosupo.jp/submission/50344

## 謝辞
実装するにあたって、以下のリンクを参考にしました。ありがとうございます！

https://ei1333.github.io/luzhiled/snippets/math/formal-power-series.html

~~ https://opt-cp.com/fps-implementation/ ~~
上記リンクはリンク切れしているので以下を参照
https://web.archive.org/web/20220813112322/https://opt-cp.com/fps-implementation/

