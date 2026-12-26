# 気象庁 MSM / GSM 予報図（配信用データ）

ビューア: https://michan06.github.io/nowcast/index_jma_forecast.html

このリポジトリには、上のビューアが読み込む予報図の画像（WebP）と、その一覧（`output/manifest.json`）、
地点ごとの値（`output/points.json`。MSM は1時間ごと、GSM は6時間ごと）だけが入っています。
1時間ごとに自動で上書きされ、履歴は残しません（いつも最新の1回分だけ）。

- 初期時刻: 2026/12/27(日) 03:00 JST（日本詳細・MSM） / 2026/12/26(土) 21:00 JST（日本近辺・全球・GSM）
- 作成: 2026/12/27(日) 08:00 JST

## 出典・ライセンス

- 気象データ: 気象庁 メソモデル（MSM 5km）・全球モデル（GSM 0.5°）の数値予報データ。
  [Open-Meteo](https://open-meteo.com/) が [AWS Open Data](https://registry.opendata.aws/open-meteo/) で配布しているものを使い、
  このリポジトリの図はそれを**加工して作成**したものです。データのライセンスは [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
  （[Open-Meteo のライセンス](https://open-meteo.com/en/license)）。
- 地図の海岸線・国境: [Natural Earth](https://www.naturalearthdata.com/)（パブリックドメイン）。
- このリポジトリの画像と manifest.json も [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) で使えます。
  使うときは「気象庁 MSM/GSM（Open-Meteo, CC BY 4.0）を加工して作成」のように出典を書いてください。

## ご注意

数値予報モデルの計算結果をそのまま図にしたもので、気象庁が発表する予報・警報ではありません。
防災や外出の判断には、気象庁の発表する最新の情報を使ってください。
