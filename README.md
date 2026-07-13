# setup-app-practice

## 概要
COACHTECH 教材 Tutorial 9-1「環境構築ハンズオン」で作成した成果物です。
Laravel Sail と Docker を使って、Tutorial 9〜10 のハンズオンで使う開発環境を構築しました。

## 使用技術
- PHP 8.5.8
- Laravel 10.50.2
- Laravel Sail（Docker Compose）
- MySQL, phpMyAdmin

## 学んだこと
- （**自分の言葉で2〜3項目書きましょう**）
- laravelのプロジェクトを作った後にsailをインストールする流れ
- envファイルでデータベースが正しく設定されている確認する手順と、データベースのホストはmysqlになっていること
- データベースをブラウザから確認できるようにするためにcompose.yamlのファイルにmysqlを設定を追加する（その時にインデントに注意すること）
- 最終確認としてurlを使ってlarabelとphpmyadminが表示されること
- phpとLaravelのバージョンの確認方法（コマンド）

- 疑問点（後で確認）…　データベースと関連のあるphpmyadminとsqlの違い？
- 疑問点（後で確認）…　laravelとsailの違い？

## 動作確認
（ローカル側で）コマンドやcompose.ymlなどのファイルに入力することで環境構築をして、それがちゃんとブラウザ上と連携して表示するようになったかをurlを使って確認した。