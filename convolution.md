# convolution
高速フーリエ変換(FFT)を使って畳み込みを高速で計算することが出来ます。

## 初期化
```python
CONV=FFT(mod)
```
modには素数が入ります。ただしどんな素数でもOKというわけではなく、
「(mod-1)が2でたくさん割れるような素数」が好まれて使われます。
例えばmodの例として有名なのは998244353です。

998244353=119 * 2^23 + 1と書けるため、この素数はFFTに適しています。
2で23回割り切れるため、この場合はAとBの畳み込みを計算するときに、リストの大きさがlen(A)+len(B)-1<=2^23以内ならば畳み込みを正常に計算することが出来ます。

例えば以下のように書きます
```python
CONV=FFT(998244353)
```

## 使用例
( https://atcoder.jp/contests/practice2/tasks/practice2_f )
```python
class FFT():
    # (中略)
N,M=map(int,input().split())
A=[int(i) for i in input().split()]
B=[int(i) for i in input().split()]
CONV=FFT(998244353)
print(*CONV.convolution(A,B))
```
