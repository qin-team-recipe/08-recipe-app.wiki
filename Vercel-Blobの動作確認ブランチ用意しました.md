[Vercel公式のVercelBlobのクイックスタート](https://vercel.com/docs/storage/vercel-blob/quickstart#)の内容を実装したブランチがあります。  
利用感確認など、必要でしたらご活用ください。

### ブランチ名
[feature/kimura0603/vercel-blob-trial](https://github.com/qin-team-recipe/08-recipe-app/tree/feature/kimura0603/vercel-blob-trial)

### 利用の手順
1. Vercelのログイン（未登録なら新規登録）やVercel Blobのストレージ作成
下記の「１. Create a Blob Store」の内容どおりやればOK
https://vercel.com/docs/storage/vercel-blob/quickstart#create-a-blob-store

2.パッケージvercelのインストール
```
pnpm install
```

3.VercelのサイトのVercelBlobの管理画面から、下記のピンクの箇所の環境変数をコピーして.envに貼り付ける
![スクリーンショット 2023-09-23 7 01 10のコピー](https://github.com/qin-team-recipe/08-recipe-app/assets/25321850/c98cfcc5-1a69-4f45-839b-6c19a7f23425)

4.下記画面にアクセスして、画面操作から画像のアップ、画像のストレージからの取得が試せます  
http://localhost:3000/vercel-blob/avatar/get-blob