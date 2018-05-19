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
A Survey on Implicit Surface Polygonization (B. R. de ARAUJO, et al, 2015)にかなり細かく網羅されているようだったので、それを参考に調べることに。
Implicit functionの表示方法として研究されている方法は、多数あり、大体以下のようなカテゴリーに分けられる模様。
1. Marching cubesなどで荒く作ったmeshを精密化するもの
1. 表面を覆うように辿って順繰りにmeshを作っていくもの
1. その他（要調査）

まずは、1.の方法から実装を検討する。
## 実装その1

MapIpolSurf1Rendererとして実装。

### 等間隔(isotropic) mesh
その前に、Marching cubesを実直に実装すると、vertexのduplicateが大量に生じて閉じたmeshにならないので、（メモリを無駄遣いしてでもよいから）vertex/edgeの縮退がない形でmeshを生成するようにした。

後々のmesh操作のやりやすさを考えて、CGAL::Surface_meshを使いそれにstoreするようにした。（スピードはまあまあ高速の模様。）

Meshのrefineとしては、まずはParticle systemを使うのが簡単そう（手元にあるコードも使えるように見えたので）だったのでそこから試し。Persson [2005]が良さそうに書いてあったので、まずはその実装を検討した。

しかし、実際論文を見てみると、二次元の(adaptiveな)ドロネー分割にフォーカスしてしまっており、（3次元空間に埋め込まれた2-manifoldとしての）surface meshについては、記述はあるものの、具体的な説明がなく、記述通りの実装というのは困難だった。
適当に解釈して実装。論文自体は（明示的な表記はないものの）結局は系全体の極小状態をsteepest descentを使って反復計算するような実装だったので、minimizationの部分はGSLを使うことに。
一方、vertex間の力については、論文では反発力だけを使っていたが、実装してみるとそれではmeshがぐちゃぐちゃになる。逆に、引力のみ生じさせて、平行距離をやや平均edge長より短めにして、isolevelへのquadratic拘束をかけて走らせると、まあまあmeshのqualityはMCのより改善した。論文と類似の方法で、isolevelへの拘束をやめて、Newton法でprojectionするようにしても、結局は引力を生じさせてrefineしないとうまくいかない。（二次元で境界部分が少ない場合は論文通りでもうまくいくのかもしれないが、surfaceの場合はすべての点が境界領域にあるので、うまくいかないのだろう。）

以上の方法で、isotropicなmeshはほぼうまくいくことが分かった。さらに、CGALのIncrementalRemesherを使ってvertexを増やしたうえで、さらにparticle refineをやると、大体きれいなmeshができることが分かった。これは、以下の繰り返しで行っている。（ただし、スピードに難点がある）
1. split edges (指定より長いedgeを検出して、Euler操作により分割)
1. collapse edges (指定より長いedgeを検出して、Euler操作によりvertexに変換(collapse)。ただしcollapse時に可能かどうか判定するなどそれ以外のこともやっているが未解読)
1. flip edges (頂点のvalenceが６になるようにEuler操作によりedgeをflip)
1. Laplacian smoothing (たぶん近隣vertexの重心にvertexを移動することでsmoothingしているのだろう。未解読）

オリジナルの実装は、上記以外にさらにsmoothingしたvertexをもとのsurfaceにprojectionする操作が入るが、今回はisolevelへの拘束等が入っているので削除した。


Minimizationについては，CGよりもSDの方が結局は収束が早い．また，GSLを使わない自前SDの方が速い・ロバストのように見える（計測はしていない）

WindowsでのGSLは，CMake対応化版を使った．https://github.com/ampl/gsl

### Meshingをadaptiveにする
やはりadaptiveにしてtriangle数を減らして、軽くしたいので、adaptiveにする方法を検討。

Adaptiveにする指標としては、curvatureに依存させるのが良さそう（Persson [2005]にもそのような記述はあるが、具体的な実装は未記述）。Curvatureの計算については、de Araujo[2015]に簡単な記述と、Schreiner and Scheidegger[2006]に詳しい記述があったので、それに従って、Hessian計算と対角化、kappa_max計算を実装した。

色付け表示をさせて、一応変にはなってないのを目視で確認するレベルのデバッグは行った。（なので本当に正しい曲率が計算できているかは未検証。。。）

curvatureからedge長に対応させる方法はいろいろ考えられてどうするのが良いのかは試行錯誤が必要で難しい。
いまのところは、maximum curvature cを以下の式でideal edge lengthに変換して、その値を目的値とすることにしている。
> IEL = clamp(scl/c, lmin, lmax)

ここで、以下はユーザーが与えるパラメータとした。
* scl: スケール値で小さくするとメッシュも全体的に細かくかつよりadaptiveになる。0.5くらいが適切か？0.3にするとかなり細かくなる。
* lmin: IELの最小値。ゼロにすると、無限に小さいedgeが許容されるようになり、よりadaptiveになる。（実際cが無限大すなわちscl/cがゼロになることはないので、この値をゼロにしても無限小edgeが生成されることは無いが、0.1程度にして小さすぎるedgeを抑制したほうが良いかも？）
* lmax: IELの最大値。平坦な部分のedgeをどこまで大きくするか。1.0~1.5くらいがよいのでは。（理屈上は平坦な部分はいくらでもedgeが大きくてもよいのかもしれないが、周囲との接続もあるので、上限を設定したほうが良い。）

IELを理想値としてenergy minimizationを行うように実装したが、ある程度は変化するものの、それほどmeshはadaptiveにならず、regularのままとどまる傾向がみられた。
Isolevelへの拘束が強いため、vertexがedge拘束を満たす方向へあまり自由に動けないのが原因なのかもしれない．
→検証としては，map高速を極端に弱めた場合のedge長の分布を見る．

実際やってみると，vertex位置がisosurfaceからdeviateしてしまうものの，edgeの長さは局率に応じたものへと変化しているように取れた．

Regular mesh状態から、refineのみを使ってadaptiveにするのでは、上記のように限界があるため、CGALのIncrement remesherを改造して、adaptiveに適用させるようにした。

具体的には、
* edge split/collapseにおける長いedge/短いedge判定個所を関数とし、edgeの中点におけるIELから長い短いを判定するように変えた。
* edge splitでは、splitしたうえでさらに長さ判定をやって長いものは長いリストに再度加えて、さらに分割するようになっているが、これをやるとIELが小さい場合無限に分割し始めるケースがあったため、再追加はコメントアウト。（アルゴリズム的には問題ないように思うが、なぜそういうことが起こるかは未検証）
* Laplacian smoothingなどはそのまま。

以上のremeshing + energy minimizationを反復で行うことで、かなりhigh qualityのmeshが生成できることが分かった。
* Radius ratioがほぼ0.99（ほとんどのメッシュが正三角形）
* 実際のedge lengthとIELが良い相関を示す

### 安定性の問題
以上の方法で、時間はかかるものの、高分解能の結晶構造のメッシュはある程度安定に生成できることが分かったが、
電顕のマップを与えると、特にenergy minimizationでのisosurfへの拘束と、isosurfへのprojectionがうまくいかない場合が結構起こることが分かった。

特に、鞍状のsurfaceの場合に、滑らかな面へと収束しない。

contour lineの表示ではそれほどおかしいことにはなっていないため、勾配の計算とNewton法がうまく収束していない可能性が考えられる。

noisyなマップでこのような問題が起こる可能性が考えられる。




