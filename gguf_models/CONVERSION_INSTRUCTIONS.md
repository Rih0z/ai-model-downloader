# GPT-OSS-20B GGUF変換手順

## 1. llama.cppの準備

### クローン
```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
```

### ビルド (オプション)
```bash
make  # CPU版
# または
make LLAMA_CUBLAS=1  # CUDA版
```

## 2. 変換実行

```bash
# 基本変換 (q4_0量子化)
python convert.py ../gguf_models/conversion_temp --outfile ../gguf_models/gpt-oss-20b-q4_0.gguf --outtype q4_0

# その他の量子化オプション
python convert.py ../gguf_models/conversion_temp --outfile ../gguf_models/gpt-oss-20b-q5_0.gguf --outtype q5_0
python convert.py ../gguf_models/conversion_temp --outfile ../gguf_models/gpt-oss-20b-f16.gguf --outtype f16
```

## 3. 推論テスト

```bash
# llama.cppで直接テスト
./main -m ../gguf_models/gpt-oss-20b-q4_0.gguf -p "こんにちは、私は" -n 50

# またはPythonで
python ../gguf_models/windows_inference_sample.py
```

## ファイルサイズ予想

| 量子化 | ファイルサイズ | 品質 |
|--------|---------------|------|
| q4_0   | ~11GB         | 良い |
| q5_0   | ~13GB         | 高い |
| q8_0   | ~20GB         | 非常に高い |
| f16    | ~38GB         | 最高 |

## トラブルシューティング

### "Unknown architecture" エラー
- GPT-OSS は新しいアーキテクチャのため、最新のllama.cppが必要
- `git pull origin master` で最新版に更新

### メモリ不足エラー  
- より軽い量子化 (q4_0) を使用
- `--low-vram` オプションを追加

### 推論が遅い
- GPU使用: `--n-gpu-layers 20`
- スレッド数調整: `--threads 8`
