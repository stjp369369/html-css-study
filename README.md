<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>SNS練習2</title>

  <link rel="stylesheet" href="style.css">
</head>

<body>

  <h1>SNS練習</h1>

  <!-- プロフィール -->
  <div class="profile">

    <img src="dog.jpg" alt="犬">

    <div class="text">
      <h2>下川徹也</h2>
      <p>HTML・CSS勉強中</p>

      <a href="https://google.com">Google</a>
    </div>

  </div>

  <!-- 投稿 -->
  <div class="post">

    <h3>いまなにしてる？</h3>

    <textarea placeholder="投稿を書く"></textarea>

    <button>投稿する</button>

  </div>

</body>
</html>



body {
  font-family: sans-serif;
  background: #f2f2f2;
}

/* タイトル */
h1 {
  text-align: center;
}

/* プロフィール */
.profile {
  display: flex;
  gap: 20px;

  width: 400px;
  margin: 20px auto;
  padding: 20px;

  background: white;

  border: 1px solid #ccc;
  border-radius: 10px;
}

/* 画像 */
img {
  width: 100px;
  height: 100px;

  border-radius: 50%;
}

/* 投稿 */
.post {
  width: 400px;

  margin: 20px auto;
  padding: 20px;

  background: white;

  border: 1px solid #ccc;
  border-radius: 10px;
}

/* 入力欄 */
textarea {
  width: 100%;
  height: 100px;

  margin-bottom: 10px;
}

/* ボタン */
button {
  width: 100%;

  padding: 10px;

  background: #0095f6;
  color: white;

  border: none;
  border-radius: 5px;

  cursor: pointer;
}

/* ボタンにマウスを乗せる */
button:hover {
  background: #0077cc;
}
