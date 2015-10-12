##User

|カラム名 | 物理名 | 型 |　NULL | インデックス|
|:-----:|:-----|-----:|-----:|:-----:|
|ID|id|int|Not null|PK|
|名前|name|varchar(255)|Not null||
|Eメール|email|varchar(255)|Not null||
|パースワード|password|text|Not null||

* これはUserテーブルの基本のカラムです。
* ほかの情報も次のバージョンでカラムとして入れる予定があります。

##Word

|カラム名 | 物理名 | 型 | NULL | インデックス|
|:-----:|:-----|-----:|-----:|:-----:|
|ID|id|int|Not null|PK|
|単語|word|varchar(63)|Not null||
|意味|meaning|text|Not null||

##Lesson

|カラム名 | 物理名 | 型 |　NULL | インデックス|
|:-----:|:-----|-----:|-----:|:-----:|
|ID|id|int|Not null|PK|
|レッソン内容|content|text|Not null||

##Problem

|カラム名 | 物理名 | 型 |　NULL | インデックス|
|:-----:|:-----|-----:|-----:|:-----:|
|ID|id|int|Not null|PK|
|問題内容|content|varchar(63)|Not null||
|間違い単語ID１|wrongwordid1|text|Not null||
|間違い単語ID２|wrongwordid2|text|Not null||
|間違い単語ID３|wrongwordid3|text|Not null||
|正しい単語ID|rightword|text|Not null||
|テストID|lessonid|int|Not null||

##Test

|カラム名 | 物理名 | 型 |　NULL | インデックス|
|:-----:|:-----|-----:|-----:|:-----:|
|ID|id|int|Not null|PK|
|レッソンID|lessonid|int|Not null||

##UserLesson

|カラム名 | 物理名 | 型 |　NULL | インデックス|
|:-----:|:-----|-----:|-----:|:-----:|
|ID|id|int|Not null|PK|
|ユーザーID|userid|int|Not null|PK|
|レッソンID|lessonid|int|Not null|PK|
|ステータス|status|int|Not null|PK|

* ステータスは「勉強中」や「完成」などです

##UserTest

|カラム名 | 物理名 | 型 |　NULL | インデックス|
|:-----:|:-----|-----:|-----:|:-----:|
|ID|id|int|Not null|PK|
|ユーザーID|userid|int|Not null|PK|
|テストID|lessonid|int|Not null|PK|
|スコア|lessonid|int|Not null|PK|