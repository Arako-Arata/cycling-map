# シェアサイクル空き状況ビューア  
**URL**: https://cycling-map-three.vercel.app/

## これはなに？
- ODPTを通じて公開されている[HELLO CYCLING](https://www.hellocycling.jp/)と[NOLL(旧: ドコモバイクシェア)](https://docomo-cycle.jp/)のGBFSデータを取得し，ポートの状況を地図上で確認できるWeb地図です。
- 2事業者のポートを同時に確認することができるため，アプリを切り替える必要がありません！
<br>

## できること
### ベースマップの切り替え
- 地理院地図 淡色地図とOpenStreetMapの2種類から選べます。
### 表示物の選択
- デフォルトで表示されている利用可能ポート，返却可能ポート，そしてズームアウト時に表示されるポートのヒートマップを非表示にすることができます。
### 利用可能，返却可能台数の表示
- そのポートで借りられる，および返せる車両台数を表示することができます。
### ポート位置，経路の検索
- GoogleのMaps URLsを使用し，選択したポートの場所と現在地からそのポートへの経路を調べることができます。

![ポート](./assets/Port.png)
### 最寄りポートの探索
- 位置情報をオンにすると，最も近い利用可能なHELLOCYCLINGのポートまで直線が描画されます。

![直線](./assets/Line.png)

---

## 制作の背景
- 「[位置エン本](https://www.shuwasystem.co.jp/book/9784798068923.html)」の演習を経て，興味のあるシェアサイクルとコラボレーションさせてみよう！ということで試作してみました。



## 技術スタック
| カテゴリ | 使用技術 |
| :--- | :--- |
| フロントエンド | HTML / CSS / JavaScript / Vite |
| 地図ライブラリ | MapLibre GL JS |
| バックエンド | Vercel Serverless Functions |

## 工夫したところ
- BFFによるデータ統合とキャッシュ制御: Vercel Serverless Functions上でステーション情報と空き状況のデータを結合してGeoJSON化しているほか，stale-while-revalidateを用いて負荷軽減を行っています。
- JSONの軽量化: GeoJSONのキーを短縮することで，全国約15,000ポートのデータサイズを3.9MBから3.6MBに削減しました。

## 改善したいところ
- サービスを問わず最寄りのポート直線を描画したい
<br>-> NOLLにも対応したいです。
- 相互乗り入れポートの重複表示を避けたい
<br>-> ナンバリングなど微妙な表記揺れに対応しつつ，ポップアップが被らないようにしたいです。

## 使用データ
- GBFS: <br>
[OpenStreet株式会社 / 公共交通オープンデータ協議会(HELLO CYCLING)](https://ckan.odpt.org/dataset/c_bikeshare_gbfs-openstreet)<br>
[株式会社ドコモ・バイクシェア / 公共交通オープンデータ協議会](https://ckan.odpt.org/ja/organization/d-bikeshare)
- OpenStreetMap: [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- 淡色地図: [国土地理院 地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)

## 参考書籍
井口 奏大 2023. 『[現場のプロがわかりやすく教える 位置情報エンジニア養成講座](https://www.shuwasystem.co.jp/book/9784798068923.html)』秀和システム.

## 免責事項
- 地図上に表示されるポートの空き状況は，実際の現地状況と異なる場合があります。
- このアプリはHELLO CYCLINGおよびNOLLの非公式ビューアです。