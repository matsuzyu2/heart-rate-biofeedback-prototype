# 心拍数バイオフィードバックプロトタイプ

これはPolarセンサーを使用した心拍数バイオフィードバックのプロトタイプアプリケーションです。ユーザーが心拍数をコントロールするのを助けるために、リアルタイムの心拍数モニタリングとオーディオフィードバックを提供します。

## 機能

- Polarセンサーを介したリアルタイム心拍数モニタリング
- 心拍数レベルに基づくオーディオフィードバック
- セッションロギングとデータ分析
- 設定可能なフィードバックモード

## インストール

1. リポジトリをクローンする:
   ```
   git clone <repository-url>
   cd heart-rate-biofeedback-prototype
   ```

2. 仮想環境を作成する:
   ```
   python -m venv venv
   source venv/bin/activate  # Windowsの場合: venv\Scripts\activate
   ```

3. 依存関係をインストールする:
   ```
   pip install -r requirements.txt
   ```

## 設定

Polarセンサーを使用するには、configファイルにPolarのデバイスIDを登録する必要があります。`src/config/sensor_config.py` を編集して、デバイスIDを設定してください。

## 使用方法

メインアプリケーションを実行する:
```
python src/main.py --mode increase
```

利用可能なモード: increase, decrease など (詳細はconfigを確認)

## プロジェクト構造

- `src/`: ソースコード
  - `config/`: 設定ファイル
  - `feedback/`: オーディオフィードバックモジュール
  - `processing/`: データ処理
  - `sensor/`: Polarセンサーインターフェース
  - `session/`: セッション管理
- `tests/`: ユニットテスト
- `assets/`: オーディオファイル
- `logs/`: セッションログ

## ライセンス

詳細はLICENSEファイルを参照してください。