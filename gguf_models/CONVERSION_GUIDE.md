# GPT-OSS-20B GGUF変換手順 (Windows)

## 1. 必要なソフトウェアのインストール

### Python環境
```bash
pip install torch transformers huggingface-hub
pip install llama-cpp-python
```

### llama.cppのインストール
```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

# Windows (Visual Studio)
mkdir build
cd build
cmake .. -DLLAMA_CUBLAS=ON  # CUDA使用時
cmake --build . --config Release

# または mingw64
make LLAMA_CUBLAS=1  # CUDA使用時
```

## 2. モデル変換

### 準備スクリプト実行
```bash
python scripts/gguf_converter_windows.py --model-path models/gpt-oss-20b
```

### llama.cppで変換
```bash
python llama.cpp/convert.py gguf_models/conversion_temp --outfile gguf_models/gpt-oss-20b.gguf --outtype q4_0
```

## 3. 推論テスト

```bash
python gguf_models/windows_inference_sample.py
```

## メモリ使用量の目安

| 量子化 | ファイルサイズ | GPU使用量 | RAM使用量 |
|--------|---------------|-----------|-----------|
| f16    | ~38GB         | 6-7GB     | 40-50GB   |
| q8_0   | ~20GB         | 4-5GB     | 25-30GB   |
| q4_0   | ~11GB         | 2-3GB     | 15-20GB   |
| q5_0   | ~13GB         | 3-4GB     | 18-25GB   |

## 推奨設定 (64GB RAM + 8GB GPU)

- **量子化**: q4_0 または q5_0
- **GPU レイヤー**: 15-25層
- **コンテキスト**: 4096トークン
- **バッチサイズ**: 512 (GPU) / 256 (CPU)
