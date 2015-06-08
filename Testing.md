# 自動テスト

## ローカルでのテスト
本ページではOS環境として GNU/Linux (Arch Linux 3.19) を想定しております。

### 必須環境
* Node.js v1.10 or later
* MariaDB v5.5 or later (MySQLの互換性のあるバージョンを含む)

### テスト環境のインストール
    $ npm install

### テストの実行
    $ npm test

## Travis-CI でのテスト
本プロジェクトのリポジトリは Travis-CI によるCIが導入されています。
(定義ファイル: [.travis.yml](https://github.com/odentools/diagram/blob/master/.travis.yml))

リポジトリへのプッシュ または Pull Requestによって、自動テストが実行され、
テスト結果が https://travis-ci.org/odentools/diagram で公開されます。
