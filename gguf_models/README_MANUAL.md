# GPT-OSS-20B 手動GGUF変換

依存関係の問題を回避して、手動でGGUF変換を実行するためのパッケージです。

## 📁 ファイル構成

```
gguf_models/
├── manual_conversion/          # 変換用モデルファイル
│   ├── config.json
│   ├── tokenizer.json
│   ├── model-00001-of-00002.safetensors
│   └── model-00002-of-00002.safetensors
├── convert_to_gguf.bat         # Windows変換スクリプト
├── convert_to_gguf.sh          # macOS/Linux変換スクリプト
└── README_MANUAL.md            # このファイル
```

## 🚀 Windows での使用方法

### 1. 前提条件
- Python 3.8以上
- Git
- 60GB以上の空き容量

### 2. 実行
```cmd
# 変換スクリプトをダブルクリック、または
convert_to_gguf.bat
```

### 3. 必要に応じて手動インストール
```cmd
pip install torch transformers numpy huggingface-hub
```

## 🐧 macOS/Linux での使用方法

### 1. 前提条件
- Python 3.8以上
- Git
- 60GB以上の空き容量

### 2. 実行
```bash
chmod +x convert_to_gguf.sh
./convert_to_gguf.sh
```

## 📊 生成される変換結果

| ファイル名 | 量子化 | サイズ(概算) | 用途 |
|-----------|--------|--------------|------|
| gpt-oss-20b-f16.gguf | f16 | ~38GB | 最高品質 |
| gpt-oss-20b-q5_0.gguf | q5_0 | ~13GB | バランス |
| gpt-oss-20b-q4_0.gguf | q4_0 | ~11GB | 軽量・高速 |

## 🧪 推論テスト

### Windows
```cmd
# llama.cppをビルド (オプション)
cd llama.cpp
mkdir build
cd build
cmake .. -DLLAMA_CUBLAS=ON
cmake --build . --config Release

# 推論実行
main.exe -m ../gpt-oss-20b-q4_0.gguf -p "こんにちは、私は" -n 100
```

### macOS/Linux
```bash
# llama.cppをビルド
cd llama.cpp
make

# 推論実行
./main -m ../gpt-oss-20b-q4_0.gguf -p "こんにちは、私は" -n 100
```

## 🔧 トラブルシューティング

### 「Unknown architecture」エラー
- llama.cppを最新版に更新してください
```bash
cd llama.cpp
git pull origin master
```

### メモリ不足エラー
- q4_0など軽い量子化を使用
- スワップメモリを増やす

### 変換が途中で止まる
- ディスク容量を確認
- 一度に一つの量子化形式のみ実行

## 💡 推奨環境

### Windows 64GB RAM + 8GB GPU
- 量子化: q4_0 または q5_0
- GPU使用: `--n-gpu-layers 20`
- CPU使用: `--threads 8`

### 推論設定例
```cmd
main.exe -m gpt-oss-20b-q4_0.gguf \
  -p "日本の首都は" \
  -n 100 \
  --n-gpu-layers 20 \
  --threads 8 \
  --temp 0.7
```
