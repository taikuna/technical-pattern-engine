chart-pattern-ml

テクニカル指標算出・チャートパターン検出のための専用 ML エンジン。
投資アシスタント本体（ポートフォリオ分析アプリ）とは独立した、特徴量生成・パターン判定・ML推論 のためのコアプロジェクトです。

概要（Overview）

本プロジェクトは、株価の OHLCV 時系列データとテクニカル指標をもとに、
チャートパターンを高速かつ高精度に検出するための ML モジュールを提供します。

目的：

ニュース分析や RAG と連携し、総合的な投資アドバイスを生成する

テクニカル分析部分を独立させ、再学習・改善しやすくする

ルールベース × ML のハイブリッドで堅牢なパターン検出を実現する

主な機能（Features）
1. 特徴量生成（Feature Engineering）

OHLCV から以下のテクニカル指標を算出：

SMA/EMA（5, 20, 50）

出来高移動平均

ボリンジャーバンド（±1σ, ±2σ）

RSI（14）

MACD（12,26,9）

ATR

乖離率

トレンドライン傾き（線形回帰）

ボラティリティ

陽線/陰線の頻度

高値更新/安値更新数

出力：
features/*.parquet

2. パターン検出（Pattern Detection – Rule-based）

書籍に基づく定義で以下を判定：

上昇/下降トレンド

ボックスレンジ

ブレイクアウト

ダブルトップ / ダブルボトム

三角持ち合い（アセンディング / ディセンディング / シンメトリック）

カップウィズハンドル

逆三尊 / 三尊

各パターンには確信度（0.0–1.0）を付与。

3. ML モデルによる補助分類（Machine Learning Classification）

特定の曖昧なケースを補い、安定性を向上させるための ML モデルを提供：

LightGBM / XGBoost

1D-CNN（時系列分類）

LSTM（トレンド判定用途）

入力：

過去 60〜120 日の OHLCV

特徴量ベクトル（約 30〜80 次元）

出力：

パターン分類の確率分布

4. 推論（Inference API / Local Module）

本体アプリで使用する統一した推論結果を返す。

出力例：

{
  "pattern": "ascending_triangle",
  "confidence": 0.82,
  "ml_support": {
    "lstm": 0.77,
    "xgboost": 0.84
  },
  "indicators": { ... }
}


利用方法：

Python モジュールとして直接呼び出し

もしくは API として別サービス化（Cloud Run 推奨）

プロジェクト構成（Directory Structure）
chart-pattern-ml/
├── data/
│   ├── raw/
│   ├── processed/
│   └── samples/
├── notebooks/
│   ├── EDA.ipynb
│   ├── feature_tests.ipynb
│   ├── model_train_lstm.ipynb
│   └── model_train_xgb.ipynb
├── src/
│   ├── features/
│   │   ├── indicators.py
│   │   ├── features.py
│   │   └── trendline.py
│   ├── patterns/
│   │   ├── double_top.py
│   │   ├── triangle.py
│   │   └── cup_handle.py
│   ├── models/
│   │   ├── lstm_model.py
│   │   ├── xgboost_model.py
│   │   └── predictor.py
│   ├── inference.py
│   └── utils.py
├── models/
│   ├── xgb_v1.bin
│   └── lstm_v1.pt
├── tests/
│   ├── test_features.py
│   ├── test_patterns.py
│   └── test_inference.py
└── README.md

インストール（Installation）
git clone https://github.com/yourname/chart-pattern-ml.git
cd chart-pattern-ml
pip install -r requirements.txt

使い方（Usage）
特徴量生成の例：
from src.features.features import generate_features
df = load_ohlcv("AAPL.csv")
features = generate_features(df)

パターン検出：
from src.patterns.detector import detect_pattern
result = detect_pattern(features)
print(result)

ML 推論：
from src.models.predictor import PatternPredictor
pred = PatternPredictor().predict(features)

本体アプリとの統合（Integration with Main App）

本プロジェクトは、投資アシスタント本体のテクニカル分析を担当します。

ワークフロー：

本体アプリ → IBKR から OHLCV を取得

本体アプリ → このプロジェクトに OHLCV を送信

当プロジェクト →

特徴量生成

パターン判定（ルールベース＋ML）

結果を JSON で返す

本体アプリ → RAG（書籍知識）＋ AI 要約生成

今後の拡張（Future Work）

新パターン追加（ウェッジ、ペナント、フラッグ等）

高精度時系列モデル（Temporal Fusion Transformer）

オンライン学習

Cloud Run / Lambda へのデプロイ

RAG との直接統合（書籍ベース）

ライセンス

MIT License

作者

Tai Kanzaki (Yojigen LLC)
