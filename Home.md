#OracleからPostgresSQLへの移行

##Oracleのメリット
* ブランド(Oracleでダメならしょうがない）
* 理解している人の多さ（各種資格）
* サポート

##SQL

###組み込み関数
rownumber(),decode(),nvl()

## 型
number
文字列型の最大値がPostgresは大きい

追記型アーキテクチャ、VACUUM、表領域のサイジングがしずらい？

nullと空文字("")は区別される>>>ただ、設計上、nullと空文字に別の意味を持たせない方がいいと思います。

共有ロック等の仕様は同じ。SQL Serverとは違う

splplusはpsql

statspack reportのようなものはあるのか？slow queryとかキャッシュヒット率とか見たい


