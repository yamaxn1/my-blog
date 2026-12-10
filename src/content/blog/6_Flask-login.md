---
title: "Flaskでログイン、ログアウトするだけのアプリをつくる"
description: "Flaskでログイン、ログアウトするアプリ"
pubDate: 2026-12-10
tags: ["Python", "Flask"]
---
### 概要<br>
Flaskでログイン、ログアウトするアプリを作ります。<br>
<br>
注意： 今回のアプリはローカル環境での学習専用です。
パスワードや秘密鍵の直接記述、CSRF対策の省略、デバッグモードの有効化などがあるため、そのままインターネットに公開しないでください。<br>

### Flaskのインストール

Flaskがインストールされていなければ、以下を実施する。<br>
```
pip install flask
```

<br>

### フォルダ、ファイルを準備する。<br>
以下のようにファイルとフォルダを作成します。<br>
![画像](/images/06_Flask_login/1.png)  

### Pythonを書く（app.py）<br>
まず、アプリの中心となるPythonコードを書きます。<br>
```

from flask import Flask, render_template, request, redirect, url_for, session

app = Flask(__name__)

# セッションに必要な秘密鍵（学習用）
app.secret_key = "my-secret-key"

# 学習用のユーザー情報
USERNAME = "admin"
PASSWORD = "password123"


# ログイン処理
@app.route("/", methods=["GET", "POST"])
def login():

    if request.method == "POST":

        username = request.form.get("username")
        password = request.form.get("password")

        if username == USERNAME and password == PASSWORD:
            session["username"] = username
            return redirect(url_for("mypage"))

        return render_template(
            "login.html",
            error="ユーザー名またはパスワードが違います"
        )

    return render_template("login.html")


# マイページ
@app.route("/mypage")
def mypage():

    if "username" not in session:
        return redirect(url_for("login"))

    return render_template(
        "mypage.html",
        username=session["username"]
    )


# ログアウト処理
@app.route("/logout", methods=["POST"])
def logout():

    session.clear()
    return redirect(url_for("login"))


# アプリの起動
if __name__ == "__main__":
    app.run(debug=True)

```

<br>

### ログイン画面を作る（login.html）<br>
templates フォルダの中のlogin.htmlファイルに、以下のように記述します。<br>
```

<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>ログイン</title>
</head>
<body>

    <h1>ログイン</h1>

    {% if error %}
        <p style="color: red;">{{ error }}</p>
    {% endif %}

    <form method="POST">

        <p>
            <label for="username">ユーザー名：</label>
            <input type="text" id="username"
                   name="username" required>
        </p>

        <p>
            <label for="password">パスワード：</label>
            <input type="password" id="password"
                   name="password" required>
        </p>

        <button type="submit">ログイン</button>

    </form>

</body>
</html>

```

<br>

### マイページを作る（mypage.html）<br>
templates フォルダの中のmypage.htmlファイルに、以下のように記述します。<br>

```

<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>マイページ</title>
</head>
<body>

    <h1>マイページ</h1>

    <p>ようこそ、{{ username }}さん！</p>

    <p>ログインに成功しました。</p>

    <form action="{{ url_for('logout') }}" method="POST">
        <button type="submit">ログアウト</button>
    </form>

</body>
</html>

```

<br>

### アプリを起動する<br>
ターミナルで login_app フォルダに移動します。<br>
```
cd <login_appフォルダのパス>
```

<br>

Pythonファイルを実行します。
```
python app.py
```

<br>

ブラウザで http://127.0.0.1:5000 にアクセスする。<br>
![画像](/images/06_Flask_login/2.png)<br>

ログイン情報は以下。<br>
ユーザ名：admin<br>
パスワード：password123<br>

入力してログインすると、マイページに移動します。<br>
![画像](/images/06_Flask_login/3.png)<br>
