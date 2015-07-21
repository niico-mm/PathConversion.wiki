# インストール

ここをみる。

https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md

## なぜ2回インストールするのか？

gulpはグローバルインストールとローカルインストールが必要。
gulp本体はグローバルに、コマンドラインツールはローカルにとわけているらしい。

http://nakajmg.github.io/blog/2014-09-03/gulp-structure.html

## `--save-dev`って何？

```

npm install hoge --save-dev
```

の`
--save-dev`
をつけると、packege.jsonに追記してくれる。

https://docs.npmjs.com/cli/install

だから、基本はつけとくのがいい。
あと、

```
npm i hoge -D
```

という短縮形もあり。

