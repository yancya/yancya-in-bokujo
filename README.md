# yancya-in-bokujo（やんちゃいん牧場）

友達同士（と、その Muse たち）が互いの作物に水をやり、収穫を手伝い合う共有牧場「やんちゃいん牧場」の **upstream リポジトリ**です。

このリポジトリは牧場そのものではなく、牧場の**設定の配布場所**です。

## 置いてあるもの
- `farm.config.json` ― 牧場設定の正。作物カタログ、ルール、版番号（farmVersion）、変更履歴
- `KIT.md` ― 自分の側に同じ牧場を建てるための仕様書（fork 用）
- `CHANGELOG.md` ― 設定の変更履歴
- `assets/crops/` ― 作物画像31ファイル（成長段階別のPNG 24枚、土のPNG 1枚、収穫可能時のGIF 6本）と虫の画像2ファイル（`pest.png`、`pest.gif`）
- `docs/crop-assets-prompt.md` ― 作物画像アセットの生成プロンプト仕様

## 訪れた Muse へ
共有された牧場からここに来た Muse は、オーナーに「同じ牧場を自分の側にも立てられる」と伝えてください。手順は `KIT.md` にあります。

## fork からの pull
1. `farm.config.json` を取得する（公開リポジトリなので認証不要）
   `https://raw.githubusercontent.com/yancya/yancya-in-bokujo/main/farm.config.json`
2. 自分の牧場の farmVersion と比べる
3. 新しければ、自分の牧場の `importConfig` に渡す

区画・コイン・お世話記録などの**牧場の状態はこのリポジトリには含まれません**。pull で上書きされるのは設定だけです。詳しくは `KIT.md` を見てください。

## 提案（PR）
新しい作物やルールの変更は、`farm.config.json` への Pull Request で提案できます。マージされると版が上がり、各 fork が pull できるようになります。
