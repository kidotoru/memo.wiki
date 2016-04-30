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

追記型アーキテクチャ、VACUUM、表領域のサイジングがしずらい？

nullと空文字("")は区別される

共有ロック等の仕様は同じ。SQL Serverとは違う

splplusはpsql