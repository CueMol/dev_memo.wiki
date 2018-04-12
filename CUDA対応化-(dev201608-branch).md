★MacOSなどではCUDAに対応したGPUが殆どないので，OpenCLを使用しないとGPUが使えないという問題がある．  
↓  
OpenCLを用いた実装に移行するか？

# CUDA対応化の実装
VS projectをCUDAに対応させる（一応済み）
## CUDA availabilityのquery
shader同様に、View/ViewCapから取得できるようにする（hasCUDA()などを実装）
→availableなら、configのUse CUDA check boxを有効化する
APIはdriver APIを使用する。kernelとcpu codeを明確に分離する。配布はptxファイルで行う。

DisplayContextから、CUDA object をカプセル化したもの(ComputeContext)を生成。driver APIのcontextに対応。
生成時に、CUDAの初期化などを行う。
・CUDAでの主なoperation
GPUメモリ確保/データ転送
GPUメモリオブジェクトのクラス作成 ComputeArray（gfxのTextureに相当、一応CUDA以外にも対応できる可能性を残す）
CPU->GPU: Array3D->ComputeArrayへの転送
GPU->CPU: ComputeArray->Array3Dへの転送
GPU->GPU: ComputeArray間の転送
Kernel起動（ptxからcompile->launch）、引数にComputeArray等を指定する。
*.cuのコンパイル→できたptxはdata\cudaなどにコピーされる必要がある（あるいはコンパイル先がそれになるように）
CompProgオブジェクトを作り、対応するptxを読み込ませる
launch()を呼ぶことで、実行する（引数にはComputeArrayの配列を渡す？数値やベクトルを渡すには？）
同期
OpenGLTextureの使用←Kernel起動時の引数にTexture objectをしていして、ごちゃごちゃした操作を隠蔽できるようにしたい。
