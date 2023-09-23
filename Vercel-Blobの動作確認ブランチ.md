[Vercel公式のVercelBlobのクイックスタート](https://vercel.com/docs/storage/vercel-blob/quickstart#)の内容を試しに実装したので、その実装を行ったブランチを共有します。  
利用感の確認など必要な方はご活用ください。

### ブランチ名
[feature/kimura0603/vercel-blob-trial](https://github.com/qin-team-recipe/08-recipe-app/tree/feature/kimura0603/vercel-blob-trial)

### 利用の手順
1. 上記ブランチへの切り替え
2. Vercelのログイン（未登録なら新規登録）やVercel Blobのストレージ作成
下記の「１. Create a Blob Store」の内容どおりやればOK
https://vercel.com/docs/storage/vercel-blob/quickstart#create-a-blob-store
 
3. パッケージvercelのインストール  
package.jsonに"@vercel/blob"はかかれているので、pnpm installのみで"@vercel/blob"入る想定  
```
pnpm install
```

4. VercelのサイトのVercelBlobの管理画面から、下記のピンクの箇所の環境変数をコピーして.envに貼り付ける
![スクリーンショット 2023-09-23 7 01 10のコピー](https://github.com/qin-team-recipe/08-recipe-app/assets/25321850/c98cfcc5-1a69-4f45-839b-6c19a7f23425)

5. 下記画面にアクセスして、画面操作から画像のアップ、画像のストレージからの取得が試せます  
http://localhost:3000/vercel-blob/avatar/get-blob