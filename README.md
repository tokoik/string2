# string2

## 1. 概要

ゴムシミュレータ（第2回）の完成版プログラムです。テクスチャバッファオブジェクト (TBO) を共有メモリとして利用し、ラスタライザを停止させた Transform Feedback (TFB) により、質点・バネ・ダンパモデルおよび重力による物理シミュレーションを GPU 上で実行します。

本プログラムは、以下のブログ記事の解説のために提供されています。

- [ひものシミュレーション 3](https://tokoik.github.io/blog/2011/12/07/seminar.html)


## 動作環境

- CMake 3.22 以上
- C++17 に対応した C++ コンパイラ (MSVC, GCC, Clang など)
- OpenGL 3.1 以上 (テクスチャバッファオブジェクトおよび `glCopyBufferSubData()` をサポートする GPU)
- 依存ライブラリ: GLEW, FreeGLUT (CMake の FetchContent により自動取得されます)

## ビルド手順

### Windows (Visual Studio)

```powershell
cmake -B build
cmake --build build --config Release
```

### Linux / macOS

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## 起動方法

ビルド完了後、実行ファイルと同じディレクトリに必要なシェーダファイル（`point.vert`, `point.frag`, `force.vert`）が自動的にコピーされます。

### Windows

```powershell
.\build\Release\string2.exe
```

### Linux / macOS

```bash
./build/string2
```

## 操作方法

- **マウス左ドラッグ**: 点の選択および位置の移動
- **Space キー**: 物理シミュレーション（アニメーション）の開始 / 停止の切り替え
- **q / Q / Esc**: プログラムの終了

## プログラムの解説

1. **テクスチャバッファオブジェクトによるデータ共有**:
   - `PointBuffer` クラスにおいて、VBO の内容を `glCopyBufferSubData()` によりテクスチャバッファオブジェクトにコピーし、バーテックスシェーダ（`force.vert`）内で `texelFetch()` を使って隣接質点の座標を参照できるようにします。
2. **Transform Feedback による位置の更新**:
   - ラスタライザを `GL_RASTERIZER_DISCARD` で無効化し、フックの法則および重力による力の計算結果を直接 VBO へ書き戻します。
3. **固定点と操作性の管理**:
   - 頂点座標の同次座標 $w$ 要素を活用して固定点（両端やドラッグ中の点）と可動点を識別し、安定したドラッグ操作とシミュレーションを実現しています。
