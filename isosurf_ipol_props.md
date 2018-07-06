# isosurf_ipol renderer(isosurfの補間表示)のプロパティーについて

## メッシュ生成関連
※数値の単位は，（angstromなど絶対尺度でなく）グリッド長=1とする相対スケールになっている．
* meshmode: marchcube=marching cubes, iso_mesh=marching cubes後に等方的最適化, ada_mesh=marching cubes後に適応的最適化
* ada_scl: ada_mesh時のみ有効・曲率とmesh edge長のスケール．小さくするほど分割が細かくなり時間がかかる．default = 0.5
* len_min: ada_mesh時のみ有効・mesh edge長の最小値．default= 0.1
* len_max: iso_mesh時は，edge長はすべて大体この長さに．ada_mesh時は，mesh edge長の最大値．default== 1.2
* projvert: Mesh生成後に，vertexの位置を，isosurface上にnewton法を用いてprojectするかどうか．trueにしたほうがより正確なsurfaceになるが，場合によっては解が求まらずmeshがおかしくなる可能性がある．default = false

## 描画関連
* drawmode: meshの描画法．fill/line/point/fill_lineが指定可能．
* width: line/point/fill_line指定時の線・点のサイズ（px）
* bndry_rng: Molによるcarvingを行う際に有効．表示する範囲を決めるために使う原子からの距離．この距離より遠い部分は，表示groupに入っていても表示されなくなる．default = 5.0
* bndry_rng2: Molによるcarvingを行う際に有効．表示するgroupを決めるのに使う判定値．default=3.0だが，0.5くらいで十分．（この値より遠い部分が表示されなくなるというわけではない）
* bndry_molname: Molによるcarvingを行う場合の，分子名を指定．これを指定することで，carving自体が有効になる．
* bndry_sel: Molによるcarvingを行う場合の，分子の選択を指定．

## 着色関連
※今の実装は場当たり的なものなので，今後変更する予定．特に，carvingのmol指定とcoloringのmol指定が同じプロパティーbndry_molnameでやるようになっており，個別にon/offや別分子指定ができないのは不便なので変える予定．
* line_color: drawmode=fill_line時のみ有効．mesh線の色. default=rgb(0,0,0)
* defaultcolor: Molによるcoloringを行う際に有効. coloringで色が決まらなかった際のdefault色
* coloring: Molによるcoloringを行う際に有効.(現実装では，bndry_molnameが指定されるとcoloringが使えるようになるという変な仕様なので，変更予定)


