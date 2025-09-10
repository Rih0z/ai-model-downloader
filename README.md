# 🚀 Hardware-Aware Model Optimizer (HAMO)

**1分で読める概要**

ハードウェアスペックに基づいてHuggingFaceモデルを最適変換するローカルアプリケーション

## ⚡ 何ができるの？

1. **🔍 モデル検索** → HuggingFaceから欲しいモデルを検索
2. **💻 ハードウェア入力** → あなたのPC/サーバーのスペック情報を入力  
3. **🎯 自動最適化** → スペックに最適なGGUF変換設定を自動提案
4. **📥 ワンクリック** → ダウンロード→変換→テストまで自動実行

## 🎯 こんな人におすすめ

- **AIモデルを使いたいけど設定が分からない**
- **手持ちのハードウェアで何が動くか知りたい**  
- **GGUF変換が面倒くさい**
- **コマンドライン操作が苦手**

## 🏃‍♂️ 30秒で開始

```bash
# 1. クローン
git clone https://github.com/your-repo/modeld
cd modeld

# 2. 依存関係インストール
pip install -r requirements.txt

# 3. 動作確認
python scripts/simple_inference_test.py

# 4. アプリ起動
python app.py
```

## 📊 対応ハードウェア例

| ハードウェア | 推奨モデル | 変換設定 | 実行例 |
|-------------|-----------|----------|--------|
| 64GB RAM + 8GB GPU | GPT-OSS-20B | q4_0, 20層 | ✅ 高速 |
| 32GB RAM + 4GB GPU | Llama-7B | q5_0, 15層 | ✅ 普通 |  
| 16GB RAM (CPU) | Phi-3-mini | q8_0, 0層 | ✅ 低速 |

## 🔥 特徴

- **完全ローカル実行** - データは外部に送信されない
- **Windows最適化** - Windows環境で徹底テスト済み
- **自動リトライ** - ダウンロード失敗時の自動再試行
- **リアルタイム監視** - 変換進捗・メモリ使用量の表示
- **Web UI** - ブラウザで操作、インストール不要

## 📁 プロジェクト構造

```
modeld/
├── app.py                 # メインアプリケーション
├── scripts/              # 変換・テストスクリプト
├── gguf_models/          # 変換済みモデル格納
├── tmp/                  # 分析レポート・計画書
├── logs/                 # ログファイル
└── README.md            # このファイル
```

## 🆘 トラブルシューティング

**Q: llama-cpp-pythonが動かない**  
→ A: `pip install --force-reinstall llama-cpp-python`

**Q: メモリ不足でクラッシュする**  
→ A: より軽い量子化レベル(q4_0→q8_0)を選択

**Q: GPUが認識されない**  
→ A: CUDA対応版をインストール: `pip install llama-cpp-python[cuda]`

## 📈 開発状況

- ✅ **Phase 1**: コマンドライン版 (完了)
- ✅ **Phase 2**: Web UI版 (完了) 
- 🔄 **Phase 3**: デスクトップGUI版 (開発中)
- 📅 **Phase 4**: ハードウェア自動検出 (計画中)

---

**🚀 今すぐ始める**: `git clone && cd modeld && python app.py`