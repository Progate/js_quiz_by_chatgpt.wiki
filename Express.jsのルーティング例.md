## 1. 基本的なルーティング

### ルート (`/`) に対する `GET` リクエスト

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('ホームページです');
});

app.listen(3000, () => {
    console.log('サーバーが起動しました: http://localhost:3000');
});
```

- **説明**: このルートは、ユーザーが `http://localhost:3000/` にアクセスしたときに、「ホームページです」というメッセージを表示します。

### `/about` ルートに対する `GET` リクエスト

```javascript
app.get('/about', (req, res) => {
    res.send('Aboutページです');
});
```

- **説明**: このルートは、ユーザーが `http://localhost:3000/about` にアクセスしたときに、「Aboutページです」というメッセージを表示します。

## ２. フォームデータを処理する `POST` リクエスト

### `/submit` ルートに対する `POST` リクエスト

```javascript
app.use(express.urlencoded({ extended: true })); // フォームデータを解析するミドルウェア

app.post('/submit', (req, res) => {
    const name = req.body.name;
    res.send(`送信された名前: ${name}`);
});
```

- **説明**: このルートは、フォームから送信されたデータを受け取り、その内容を表示します。`express.urlencoded`ミドルウェアを使用して、`req.body`からフォームデータを取得します。
- 💡 `express.urlencoded`ミドルウェアがないとフォームデータの取得ができません。
