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
まずは、Marching planesの実装で、crossing point計算を線形補間を使わないようにして見る。

getCrossVal(d0, d1, isoval)が現在の実装。（単に比例点を返している）

v0 (rho(v0)=d0となる点)、v1 (rho(v1)=d1となる点)を結ぶ線上で、rho(x)=isovalとなるような点xを求める。（d0<isoval<d1の条件下でも解は複数ありうるが、v0/v1いずれかに近い方の解を求めれば良い（複数回crossする場合は当面無視）

