https://qiita.com/magaya0403/items/e292cd250184ea3fe7b0

npm install --global vue-cli
$ vue init webpack todo
$ npm add firebase  --save

vueを作った後にfirebaseとの接続をする必要あり
https://qiita.com/ebat/items/f52d2b0b4a68e4686403
Firebase CLIのインストール＆ログイン
$ npm install -g firebase-tools
$ firebase login

初期化コマンド
$ firebase init
Vueをビルドする
$ npm run build

Firebaseにデプロイ
$ firebase deploy

firebaseのdatabaseをRealTime Database に変えて設定をtrueにする
{
  /* Visit https://firebase.google.com/docs/database/security to learn more about security rules. */
  "rules": {
    ".read": true,
    ".write": true
  }
}

src/main.js
の設定ファイルを変更する
