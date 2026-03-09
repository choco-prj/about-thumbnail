# About-Thumbnail

## YouTube サムネイルURL構造まとめ

YouTubeの画像サーバー（`i.ytimg.com`）から特定の動画のサムネイルを取得するためのURLパターン一覧です。

### 基本URLフォーマット
URLは以下の構造になっています。
`https://i.ytimg.com[動画ID]/[ファイル名]`

---

### 1. サイズ・解像度別一覧

動画の解像度や投稿設定に応じて、以下のファイル名でアクセス可能です。


| ファイル名 | 解像度 (px) | 特徴 |
| :--- | :--- | :--- |
| **maxresdefault.jpg** | 1280 x 720 | **最高画質**。HD動画で生成されます。 |
| **sddefault.jpg** | 640 x 480 | 標準画質。 |
| **hqdefault.jpg** | 480 x 360 | 高画質（多くの動画で安定して存在します）。 |
| **mqdefault.jpg** | 320 x 180 | 中画質。 |
| **default.jpg** | 120 x 90 | 最小サイズ（検索結果などのサムネイル用）。 |

---

### 2. 動画内カット（自動生成）
動画本編から自動的に切り出された画像です。

- **0.jpg**: `hqdefault.jpg` とほぼ同じ内容。
- **1.jpg**: 動画の序盤から抽出。
- **2.jpg**: 動画の中盤から抽出。
- **3.jpg**: 動画の終盤から抽出。

---

### 3. 次世代画像形式 (WebP)
最新のブラウザやアプリ向けに、`.jpg` を **`.webp`** に書き換えることで、より軽量な画像を取得できる場合があります。

- 例: `https://i.ytimg.com[動画ID]/maxresdefault.webp`

---

### 注意点
- **404エラー**: 低画質の動画（例: 480p以下）の場合、`maxresdefault.jpg` は生成されません。その場合は `hqdefault.jpg` を使用します。
- **動画ID**: 動画URLの `v=xxxxxxx` の部分（11桁）を正確に入力してください。
***


## youtubeが使うもの
- https://img.youtube.com
- https://i.ytimg.com
- https://i1.ytimg.com
- https://i2.ytimg.com
- https://i3.ytimg.com
- https://i4.ytimg.com
- https://i9.ytimg.com
- https://s.ytimg.com
***
## サムネイルプロキシ
- https://image-proxy.poketube.fun/proxy?url=https://i.ytimg.com
- https://wsrv.nl/?url=https://i.ytimg.com
***
## Api by woolisbest
<https://github.com/wista-project/wista-thumb>
- https://wista-thumb-01.onrender.com
***
Deploy by choco
