Webアプリケーションをローカル環境で実行するためには`Express.js`を使用してサーバーを起動する必要があります。<br>
起動は`app.js`にサーバー起動のためのコードが必要です。

以下[Express公式ドキュメント](https://expressjs.com/ja/starter/hello-world.html)からの引用です。

app.js
```js
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})
```

次のコマンドを使用してアプリケーションを実行します。

```
$ node app.js
```
次に、ブラウザーに http://localhost:3000/ をロードして、出力を確認します。