# api-setup-practice

## 概要
COACHTECH 教材 Tutorial 11-1「API開発環境の構築と疎通確認」で作成した成果物です。
Tutorial 11専用のスターターキットを使用し、API開発専用のプロジェクトをセットアップし、「Hello, World!」レベルの疎通確認を行った。

## 使用技術
- PHP 8.5.10
- Laravel 10.50.0
- REST API（JSONレスポンス）
- Postman（動作確認）

## 学んだこと
- REST API のリソース、HTTPメソッド、ステータスコードといった基本概念について学びました。
- Laravel での API ルート（routes/api.php）の書き方について学びました。
- Postman を使った API リクエスト送信とレスポンス確認の方法について学びました。

## 動作確認
- Postman で、（http://localhost/api/hello）へGETリクエストを送信し、レスポンスで、
{
    "message": "Hello, World!"
}
と表示されたことを確認しました。
