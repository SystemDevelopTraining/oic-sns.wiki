# マイグレーションファイルの作成
`docker-compose run server npm run migration:generate -- [対象]`
## 例：userテーブルをマイグレーションファイルしたいとき
 
`docker-compose run server npm run migration:generate -- user`

# マイグレーションの実行  
`docker-compose run server npm run migration:up`
もしくは
`make migration:up`