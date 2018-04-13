Mapのisosurface renderingをより高精度に行うことを考える。

# データの補間
Mapのデータは基本的にvoxelで表された離散データであるため、より高精度にrenderingするためには結局のところ補間が必要である。
現在の実装ではgrid point間の値の推定は線形補間により行なっているが、これをより高次の補間にすることで、時間がかかりながらもより高精度の表示を可能にすることを考える。

3次B-spline補間を行うことを考える。データ点を（なるべく）通るような係数をデータから求める。
逆空間データにフィルタをかけることで、直接的にspline coeffを算出可能。

DensityMap objectが、HKLListデータを持っているので（持ってない場合はFFTで計算させる）、そこからspline coeffを計算。

1. HKLListを得る（ない場合はinv FFT計算）
1. フィルターをかけてFFT計算→B-spline coeffに
1. ある点(fx,fy,fz)が与えられた時に、その点のdensity値を返す関数を実装

# Contour linesの表示法
MapMeshRendererに実装する。
実装が面倒なので、DisplayList(or file)に対してrenderingする場合の実装のみ行う。

## 第１ステップ
まずは、Marching planesの実装で、crossing point計算を線形補間を使わないようにして見る。

getCrossVal(d0, d1, isoval)が現在の実装。（単に比例点を返している）

v0 (rho(v0)=d0となる点)、v1 (rho(v1)=d1となる点)を結ぶ線上で、rho(x)=isovalとなるような点xを求める。（d0<isoval<d1の条件下でも解は複数ありうるが、v0/v1いずれかに近い方の解を求めれば良い（複数回crossする場合は当面無視）

求根法は、二分法でもよいが、rho(x)は微分（drho(x)/dx)が計算できるので、Newton法を使えば良い。

## 第２ステップ
次のステップとしては、線分の分割と分割点xの最適化(rho(x)=isolevを満たすようにする)を行う実装。
線分の端点v1, v2がrho(v1)=rho(v2)=isolevを満たしているならば、（上記１の実装で満たされるはず）
中間点v (=t v1 + (1-t) v2; 0<t<=1)に於いては、もちろんrho(v)!=isolevではあるけども、rho(v)〜isolevであるだろう（多分）。

vを動かしてrho(v)=isolevを満たすようにしたいが、今回はvはどちらの方向に動かしてもOK

ただし、|v0-v|~|v1-v|は満たしたい→v0/v1の二等分面上をサーチすれば良いのでは？

rho(v)=isolev自体は曲面を形成するので、平面上で解を求めると、解は曲線になり、一般に一意の解は求まらない。第１ステップ同様に線上をサーチさせなければ単一点の解にはならない。



