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
1. 同じcoeffを用いて、ある点(fx,fy,fz)が与えられた時に、その点のgradient (vector)を返す関数を実装

# Contour linesの表示法
MapMeshRendererに実装する。
実装が面倒なので、DisplayList(or file)に対してrenderingする場合の実装のみ行う。

## 第１ステップ
まずは、Marching planesの実装で、crossing point計算を線形補間を使わないようにして見る。

getCrossVal(d0, d1, isoval)が現在の実装。（単に比例点を返している）

v0 (rho(v0)=d0となる点)、v1 (rho(v1)=d1となる点)を結ぶ線上で、rho(x)=isovalとなるような点xを求める。（d0<isoval<d1の条件下でも解は複数ありうるが、v0/v1いずれかに近い方の解を求めれば良い（複数回crossする場合は当面無視）

求根法は、二分法でもよいが、rho(x)は微分（drho(x)/dx)が計算できるので、Newton法を使えば良い。

### 実際の実装
getCrossVal(d0, d1, isoval)の返却値（単に比例点を返している）をinitial estimateとしてNewton法を行っても、結構のケースで解が求まらなかった。
原理上の制約として解との間に極値があったりすると、それだけでダメになるから。
よりロバストな方法（実際は二分法を使用）でより良いestimateを得てから、Newton法を行うことで一応ほとんど収束しない問題は回避できた。
具体的には、Newton法を行って解が出なかった場合、Bisectionで1段階解の範囲を狭めて、再度Newton法を行う、という手順を反復した。

Bisectionでなく、False positionを用いることで、より収束が速くなる可能性がある（実際、第1段階のestimateはFalse positionになっている。）


## 第２ステップ
次のステップとしては、線分の分割と分割点xの最適化(rho(x)=isolevを満たすようにする)を行う実装。

v1, v2はcontour (等高線)を計算する面内（これは例えばz=整数、x,y任意、のような軸に直交する面内）に存在する。

線分の端点v1, v2がrho(v1)=rho(v2)=isolevを満たしているならば、（上記１の実装で満たされるはず）
中間点v (=t v1 + (1-t) v2; 0<t<=1)に於いては、もちろんrho(v)!=isolevではあるけども、rho(v)〜isolevであるだろう（多分）。

vを動かしてrho(v)=isolevを満たすようにしたいが、今回はvはどちらの方向に動かしてもOK

ただし、|v0-v|~|v1-v|は満たしたい→v0/v1の二等分線上をサーチすれば良いのでは？（vは等高線が収まる面内に制限されるため、v0/v1から等距離の点集合は線になる）。この線上をニュートン法によりvを更新して第１ステップ同様に線上をサーチさせなければ解がもとまる。

与えられたcriteriaを満たすまで線分を分割して終了。分割数が細かくなればなるほど、rho(v)-isolevの初期誤差は小さくなるので、解の収束は速くなるはず。

線分方向の単位ベクトルと、ある点でのgradient vectorから、微分値を求める←chain ruleにより、線の関数とrho(v)の合成微分を計算する。

# Surface meshの表示方法
Implicit functionの表示方法として研究されている方法は、多数あり、大体以下のようなカテゴリーに分けられる模様。
1. * Marching cubesなどで荒く作ったmeshを精密化するもの
1. * 表面を覆うように辿って順繰りにmeshを作っていくもの
1. * その他（未調査）

まずは、1.の方法から実装を検討する。
## 実装その1

MapIpolSurf1Rendererとして実装。

その前に、Marching cubesを実直に実装すると、vertexのduplicateが大量に生じて閉じたmeshにならないので、（メモリを無駄遣いしてでもよいから）vertex/edgeの縮退がない形でmeshを生成するようにした。後々のmesh操作のやりやすさを考えて、CGAL::Surface_meshを使いそれにstoreするようにした。（スピードはまあまあ高速の模様。）


