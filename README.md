# MESH2 Streetlights GeoJSON

CSV「MESH2 - 街灯座標.csv」から変換した街灯座標のGeoJSONデータです。

- データ: `streetlights.geojson`
- 形式: GeoJSON FeatureCollection
- 件数: 66 points
- 座標順: `[longitude, latitude]`

元CSVは68行ありましたが、座標が確認できなかった2行は除外しています。

## Night brightness GeoJSON

追加で、夜間明るさログもGeoJSON化しています。

- `text-2573dd47592e-1.geojson`: 802 point features
- `night-brightness-2026-07-10.geojson`: 911 point features
- `night-brightness-2026-07-15.geojson`: 1,820 point features
- `night-brightness-2026-07-15-2.geojson`: 1,820 point features

`night-brightness-2026-07-15.geojson` と `night-brightness-2026-07-15-2.geojson` は、元CSVの内容が同一です。地図表示では同じ点を重複表示しないようにしています。

各Featureのgeometryに座標、propertiesに `time`, `accuracy`, `brightness`, `level`, `light_sensor` を入れています。

GitHub表示・軽量利用向けに、同じデータをMultiPoint形式にした軽量版もあります。

- `text-2573dd47592e-1.compact.geojson`
- `night-brightness-2026-07-10.compact.geojson`

## Map

`index.html` で、街灯と夜間明るさログを地図表示できます。

明るさは以下の順で色分けしています。

- 0: 黒
- 1〜20: 紫
- 21〜60: 赤
- 61〜120: 黄
- 121以上: 白

GitHub Pagesを有効にすると、ブラウザで地図として表示できます。
