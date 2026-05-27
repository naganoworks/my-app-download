# my-app-download

本リポジトリは、各種Windows向けツールの配布専用リポジトリです。  
ソースコードは含まず、実行ファイル（exe）のみをReleaseにて提供します。

---

## 📦 配布アプリ一覧

### ■ 帯広競馬データ取得ツール（obihiro_tool）

帯広競馬のレース結果データを取得・分析し、Excel に出力する Windows 向けツールです。

#### 主な機能

- 帯広競馬1～3着の馬番号と払い戻し金額データを Excel に出力  
  （レース結果データシート）

- 3連単馬番号並び順の回数データを Excel に出力  
  （3連単馬番回数データシート）

- 1～3着になった馬番号の回数データを Excel に出力  
  （1～3着の馬番回数データシート）

---

#### 作成背景

過去の帯広競馬データにおいて、特定の買い方に統計的な偏りがあるのかを検証する目的で開発しました。

---

#### 動作環境

- Windows 10 / 11

---

#### 使用方法

1. `obihiro_tool.exe` をダウンロード（Releases）
2. 起動
3. 開始日・終了日を選択
4. 「データ取得開始」を押下

---

#### 使用ライブラリ

- Python
- Tkinter
- tkcalendar
- pandas
- openpyxl

---

#### 開発・ビルド

本ツールはPythonで開発され、PyInstallerによりexe化されています。

```bash
pyinstaller --noconsole --onefile --clean --name "obihiro_tool" src\main.py
