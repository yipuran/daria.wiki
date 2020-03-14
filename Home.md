# daria 説明

## ＤＢ接続の準備
ＤＢ接続情報を、Windows ユーザのホームフォルダ下に、**.daria** というフォルダを用意して、
そのフォルダ内に、ファイル名　**dbcon.json**　で、JSON書式で接続情報を記述する。

### dbcon.json
|JSONキー|項目|例（MySQLの例）|
|:------|:---|:--|
|driver|JDBCドライバ名|com.mysql.jdbc.Driver|
|url|接続URL|jdbc:mysql://127.0.0.1:3306|
|username|ユーザ名|root|
|password|パスワード|pass|
|scheme|スキーマ名|testDB|

## データExcel ファイル
- Excel 2010以上のExcel で記述する。
- シート名は INSERT対象のテーブル名でなければならない。
- シート内、１行目は挿入対象カラム名でなければならない。
- Excelのシート名は最大 31文字である為、テーブル名が 31文字を超える場合は機能しない、
### セルの書式、型の注意
- 対応する型は、整数、文字列、日付型、倍精度浮動小数点のみ。
- 文字列は、数字だけだと Excel 保存時に数値（NUMERIC）になりＤＢの列の型と一致しなくなる場合があるので、「'」シングルクォートを先頭に入力することで、数字だけの時でも文字列として保存でき問題は起きない。
- 日付は、書式 yyyy/MM/dd 、時刻は、yyyy/MM/dd HH:mm で記述しなければならない。
### 重複チェック（一意制約のチェック）
- **Excel １行目**のＤＢテーブル列名の書式を、太字にすることで対象の列データ一意制約チェックを実行して、一意制約に違反すれば該当シートのINSERT SQL文は一切実行されない。
- INSERT文をテキストファイルに出力するだけの場合も一意制約チェックは、この１行目列名を太字にすることで既存のＤＢに格納されているレコードとのチェックも行う。
- 一意制約チェックをするキーは複合キーにも対応しており、その場合は対象列１行目をすべて太字にする。
- 一意制約チェックをすることで実行終了まで遅くなるが、TRUNCATEを実行しないINSERT文をテキストファイルに出力するだけの場合は、対象１行が一意になるか既存ＤＢへのチェックがあるため
大量であれば遅くなりやすい。

## 起動

### TRUNCATE TABLE 実行して処理する場合、

java -jar daria.jar -b <i>excelfile</i>

### INSERT文を outfile に出力するだけの場合、

java -jar daria.jar -o <i>excelfile</i> <i>outfile</i>

**Excelファイルサイズが巨大な場合、java 実行オプション、ヒープサイズを指定した方が良い**

java -jar -Xms1024m -Xmx1024m daria.jar -b excelfile

### BATファイルサンプル
Windows拡張子 bat ファイルの例

```
@echo off

set excel=%1

@java -jar -Xms1024m -Xmx1024m daria.jar -b %excel%

pause
```
