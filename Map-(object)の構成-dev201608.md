# Map object (DensityMap)側の実装
Density mapに複数型データタイプを持たせられるようにする
* ByteMap (8UI)→表示用・最終出力として．OpenGL textureとしても保持（CUDAからアクセスできるように）
* FloatMap (32F)→解析用・中間出力．(refinementやfittingをやる場合は，FloatMapが必要になる)
* ~~RecipArray (32Fx2)→逆空間データ．(index->s.f.形式ではなく、FFT直前の、scaled 3D arrayとして持つ。(scaleはcell volume))
MTZから作ると，RecpiArrayを元データとして持つようになる．MRC mapから作った場合でも，rfftして，RecipArrayを作るようにしたほうが，sharpeningがやりやすい．~~
* HKLList →逆空間データ．(index->s.f.形式)こちらのほうが，分解能内のデータのみ保持でき，mtzから来たデータならmissingデータを保持しなくてよいので容量的に効率が良い（かも？）ただindex分だけ容量が増えるという問題もあるが．．．
↑以上実装済み

特に，colormapとして用いる（それ自体を表示するものではない）マップの場合は，aliasing問題なども考慮すると，floatとして保持したほうが良い．

## Serialization (★未実装)
DensityMapをQDF streamにserialize/deserializeする場合，ByteMapしか保存されないという問題がある．

FloatMapがある場合はFloatMapのみを（bytemapはそこから生成可），HKLListがある場合はHKLListのみを（float/bytemapはそこから生成可）保存する．

## Density mapに対するfilter機能
★この実装は煩雑になるだけであまりメリットがなさそうなのでpendingに．

Filter objectを作る
filterはchain状にできるようにする？
recip --> [sharpening] --> [FFT] --> float real --> [8UI norm] --> byte real (--> rendering)
など．
ただ，パフォーマンスを考えるとあまり細分化しないほうが良い．

## xformMatのサポート
object levelで座標変換を考慮した実装にする．
重ねあわせを可能にする．

## マップのsharpening/blurring
### CPUを使用した実装
BSharpToolというクラスに実装済み．

### CUDAを使用した実装
CudaBSharpToolというクラスに実装済み．
Mapに実と逆と両方を持たせて，逆にexpを乗算してFFT→rendererが描画，という流れ．

↓以下は面倒なのでやらなかった．
> Map配列（実or逆）ともにCPU上にあるが，GPU上にあるかを透過的に扱えるクラスを設計する
> 現在，LByteArrayというnumpyやscript側からも扱える配列クラスがあるから，これを拡張する形で設計実装すればよい？
> LByteArray間の操作として，FFT, sをrpening, 8UI化（最大値・最小値計算問題）などの操作を実装する
> (CUDAの場合はkernelを起動→GPU上のarrayが生成される・CPU上にはデータが無い状態・必要に応じてCPU側にdownloadしてくる)

8UI化の書き出し先が，OpenGL textureになる（CUDA/OpenGL interop）

### Preview
Previewについては、RecipArray/FloatMapをもとに、ByteMapを書き換えて（GPUの場合はTexture）objectChangedをbroadcastする
→renderer側が更新され、previewになる。
