<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SNS練習</title>

  <link rel="stylesheet" href="style.css">
</head>

<body>

  <h1>SNS風プロフィール</h1>

  <div class="card">
    <img src="dog.jpg" alt="犬">

    <h2>下川徹也</h2>
    <p>HTML・CSS勉強中</p>

    <a href="https://google.com">Google</a>

    <button>フォロー</button>
  </div>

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
  font-size: 18px;
  line-height: 1.6;
}

h1 {
  text-align: center;
  color: #003580;
}

.card,
.post {
  width: 350px;
  margin: 20px auto;
  padding: 20px;

  background: white;
  border: 2px solid #003580;
  border-radius: 10px;

  transition: 0.3s;
}

.card:hover,
.post:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 53, 128, 0.2);
}

img {
  width: 100px;
  border-radius: 50%;
  display: block;
  margin: 0 auto 10px;
}

h2 {
  text-align: center;
  color: #003580;
}

p {
  text-align: center;
  color: #333;
}

a {
  display: block;
  text-align: center;
  margin: 10px 0;
  color: #003580;
}

textarea {
  width: 100%;
  height: 100px;
  padding: 12px;
  margin-bottom: 10px;
  box-sizing: border-box;

  border: 2px solid #003580;
  border-radius: 5px;

  font-size: 16px;
}

button {
  width: 100%;
  padding: 12px;

  background: #003580;
  color: white;

  border: none;
  border-radius: 5px;

  cursor: pointer;
  transition: 0.3s;

  font-size: 16px;
}

button:hover {
  background: #002a66;
  transform: scale(1.03);
}

button:focus,
textarea:focus {
  outline: 3px solid orange;
}
