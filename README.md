# MESH2 Night Brightness Map

街灯座標と夜間の明るさログを地図上で確認できるWebアプリです。  
GeoJSON形式のデータをLeafletで読み込み、明るさの値に応じて地点の色を変えて表示します。

公開ページ: https://2541-mukainene.github.io/mesh2-streetlights-geojson/

## アプリの概要

このアプリでは、MESH2周辺の街灯データと夜間明るさログを重ねて表示できます。  
暗い地点ほど黒に近く、明るい地点ほど白に近い色で表示されるため、夜間の明るさの分布を直感的に確認できます。

## 主な機能

- 街灯座標を地図上に表示
- 夜間明るさログを地図上に表示
- 明るさごとの色分け表示
  - 0: 黒
  - 1〜20: 紫
  - 21〜60: 赤
  - 61〜120: 黄
  - 121以上: 白
- 地図レイヤーの表示・非表示切り替え
- 日本語 / 英語の表示切り替え
- 現在地表示
- 地点をクリックしたときの詳細情報表示
- 同一データの重複表示防止

## 実行方法・使い方

### ブラウザで見る

以下のURLにアクセスすると、そのまま地図を利用できます。

https://2541-mukainene.github.io/mesh2-streetlights-geojson/

### 使い方

1. 地図を開きます。
2. 左上の説明パネルで、明るさの色分けを確認できます。
3. 「現在地を表示」ボタンを押すと、ブラウザの位置情報許可を使って現在地を表示できます。
4. 「English」または「日本語」ボタンで表示言語を切り替えられます。
5. 右上のレイヤーコントロールで、明るさデータと街灯データの表示を切り替えられます。
6. 地図上の点をクリックすると、時刻・明るさ・精度などの情報を確認できます。

### ローカルで実行する場合

このリポジトリをダウンロードし、フォルダ内で簡易サーバーを起動します。

```bash
python3 -m http.server 8000
```

その後、ブラウザで以下を開きます。

```text
http://localhost:8000/
```

`index.html` を直接開くと、ブラウザの制限によりGeoJSONが読み込めない場合があります。ローカル確認時は簡易サーバー経由で開いてください。

## 使用データ

### 街灯データ

- 元データ: `MESH2 - 街灯座標.csv`
- 変換後: `streetlights.geojson`
- 形式: GeoJSON FeatureCollection
- 件数: 66 points
- 座標順: `[longitude, latitude]`

元CSVは68行ありましたが、座標が確認できなかった2行は除外しています。

### 夜間明るさログ

- `text-2573dd47592e-1.geojson`: 802 point features
- `night-brightness-2026-07-10.geojson`: 911 point features
- `night-brightness-2026-07-15.geojson`: 1,820 point features
- `night-brightness-2026-07-15-2.geojson`: 1,820 point features

`night-brightness-2026-07-15.geojson` と `night-brightness-2026-07-15-2.geojson` は、元CSVの内容が同一です。地図表示では同じ点を重複表示しないようにしています。

各Featureのgeometryに座標、propertiesに `time`, `accuracy`, `brightness`, `level`, `light_sensor` を入れています。

GitHub表示・軽量利用向けに、同じデータをMultiPoint形式にした軽量版もあります。

- `text-2573dd47592e-1.compact.geojson`
- `night-brightness-2026-07-10.compact.geojson`

## 使用技術・ライブラリ

- HTML
- CSS
- JavaScript
- GeoJSON
- Leaflet 1.9.4
- OpenStreetMap タイル
- GitHub Pages

## ライセンス・利用条件

- 地図ライブラリ: Leaflet
  - License: BSD 2-Clause License
  - https://github.com/Leaflet/Leaflet/blob/main/LICENSE
- 地図タイル: OpenStreetMap
  - © OpenStreetMap contributors
  - https://www.openstreetmap.org/copyright
- 本リポジトリ内の独自コード・変換データのライセンスは、現時点では明示していません。
  - 公開・再利用条件を明確にしたい場合は、別途 `LICENSE` ファイルを追加してください。

## ファイル構成

- `index.html`: 地図アプリ本体
- `streetlights.geojson`: 街灯座標データ
- `text-2573dd47592e-1.geojson`: 夜間明るさログ
- `night-brightness-2026-07-10.geojson`: 夜間明るさログ
- `night-brightness-2026-07-15.geojson`: 夜間明るさログ
- `night-brightness-2026-07-15-2.geojson`: 夜間明るさログ
- `*.compact.geojson`: 軽量表示・確認向けのMultiPoint版データ
