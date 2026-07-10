# MESH2 Streetlights GeoJSON

CSV「MESH2 - 街灯座標.csv」から変換した街灯座標のGeoJSONデータです。

- データ: `streetlights.geojson`
- 形式: GeoJSON FeatureCollection
- 件数: 66 points
- 座標順: `[longitude, latitude]`

元CSVは68行ありましたが、座標が確認できなかった2行は除外しています。

## Night brightness GeoJSON

追加で、夜間明るさログ2件もGeoJSON化しています。

- `text-2573dd47592e-1.geojson`: 802 point features
- `night-brightness-2026-07-10.geojson`: 911 point features

各Featureのgeometryに座標、propertiesに `time`, `accuracy`, `brightness`, `level`, `light_sensor` を入れています。

GitHub表示・軽量利用向けに、同じデータをMultiPoint形式にした軽量版もあります。

- `text-2573dd47592e-1.compact.geojson`
- `night-brightness-2026-07-10.compact.geojson`
