---
title: 大晦日の日付が「2027年」になるコードがある
tags:
  - Java
  - Swift
  - Python
  - GoogleAppsScript
  - 初心者
private: false
updated_at: '2026-12-31T12:25:42+09:00'
id: f7428d7258657a61b95f
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

2026年12月31日を `YYYY-MM-dd` で表示すると、Java と Swift では `2027-12-31` になりました。1年先の大晦日です。しかも設定をイギリスに変えると、大晦日は正しく出て、今度は元日が `2026-01-01` に戻ります。

年末年始に日付がおかしいと言われた人と、来年のうちに直しておきたい人に向けて、どの言語で、どの日にずれるのかを動かして確かめました。

![年末年始の10日間に出る年の比較](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/year-week-yyyy/calendar.png)

## 先に直し方

Java、Kotlin、Swift、Google Apps Script なら、年は小文字の `yyyy` で書きます。

```diff
- YYYY-MM-dd
+ yyyy-MM-dd
```

ただし、大文字の `YYYY` がいつも間違いというわけではありません。PostgreSQL や Day.js では大文字が正解です。まとめて置き換える前に、下の表を見てください。

## 大文字のYは「週の年」

`y` は暦の年です。`Y` は、その日が入っている週がどの年のものかを表します。

年末の週は、12月と1月の両方にまたがります。週は途中で分けられないので、週ごとどちらかの年に入れます。そのため、週の年は暦の年と数日だけずれます。

どちらに入れるかの決まりは、国で違います。

| 設定 | 週の始まり | 1月の日が何日あれば新しい年の週か |
|---|---|---|
| 日本、アメリカ | 日曜 | 1日 |
| イギリス、ドイツ | 月曜 | 4日 |

2027年の元日は金曜です。日本の決まりでは、12月27日の日曜から始まる週に元日が入るので、その週は丸ごと2027年です。イギリスの決まりでは、この週に1月の日は3日しかないので、1月3日まで2026年のままです。

Java の細かい仕組みと、国ごとの決まりがどこに書かれているかは、[SimpleDateFormatのYYYYとyyyyの違い、DateTimeFormatterのuuuu](https://qiita.com/urgm/items/6b1dcda7bdab98e25229) が詳しいです。この記事では、ほかの言語と、逆向きのずれも並べます。

## Javaで確かめる

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.Locale;

public class Y {
    public static void main(String[] args) {
        for (String tag : new String[]{"ja-JP", "en-GB"}) {
            var f = DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.forLanguageTag(tag));
            System.out.println(tag
                + " " + f.format(LocalDate.of(2026, 12, 31))
                + " " + f.format(LocalDate.of(2027, 1, 1)));
        }
    }
}
```

```text
ja-JP 2027-12-31 2027-01-01
en-GB 2026-12-31 2026-01-01
```

Java 21 と 27 で同じ結果でした。古い `SimpleDateFormat` でも同じです。

書式の文字は1文字も変えていません。変えたのは国の設定だけです。手元の Mac と、別の設定で動くサーバーとで、違う日に違う向きへずれることになります。

## Swiftでも同じ

`DateFormatter` でも、同じ日にずれました。

| 設定 | 12月31日 | 1月1日 |
|---|---|---|
| `ja_JP` | 2027-12-31 | 2027-01-01 |
| `en_US_POSIX` | 2027-12-31 | 2027-01-01 |
| `en_GB` | 2026-12-31 | 2026-01-01 |

日付の処理では、結果を固定するために `en_US_POSIX` を指定することがあります。それでも `YYYY` のずれは防げませんでした。

## Python、Ruby、PHPは元日にずれる

こちらは、暦の年と週の年で書く文字がはっきり分かれています。週の年は国際規格の ISO 8601 の決まりで、日本の設定でも変わりません。

| 言語 | 暦の年 | 週の年 | 週の年で書いた2027年1月1日 |
|---|---|---|---|
| Python 3.14 | `%Y` | `%G` | 2026-01-01 |
| Ruby 4.0 | `%Y` | `%G` | 2026-01-01 |
| PHP 8.5 | `Y` | `o` | 2026-01-01 |
| PostgreSQL 18 | `YYYY` | `IYYY` | 2026-01-01 |

普通に書いていれば踏みません。気をつけたいのは、週番号といっしょに使うときです。

```python
import datetime
d = datetime.date(2027, 1, 1)
print(d.strftime("%Y-W%V"))  # 2027-W53
print(d.strftime("%G-W%V"))  # 2026-W53
```

正しいのは下です。上は、暦の年と週番号を混ぜたせいで、2027年の頭なのに第53週になっています。週報のファイル名や、週ごとの集計でやりがちな形です。週番号の `%V` には、週の年の `%G` を合わせます。

## 同じYYYYでも意味が違う

ここが一番ややこしい所です。

| 使うもの | `YYYY` の意味 | 年月日で使うなら |
|---|---|---|
| Java、Kotlin | 週の年 | `yyyy` |
| Swift の `DateFormatter` | 週の年 | `yyyy` |
| Google Apps Script の `Utilities.formatDate` | 週の年 | `yyyy` |
| date-fns | 週の年 | `yyyy` |
| Day.js | 暦の年 | `YYYY` |
| PostgreSQL の `to_char` | 暦の年 | `YYYY` |
| Go | 意味を持たない | `2006` |

Google Apps Script は動かしていませんが、[公式の説明](https://developers.google.com/apps-script/reference/utilities/utilities)に、書式は Java の `SimpleDateFormat` に従うとあります。

date-fns は、[`YYYY` をそのままでは受け付けません](https://github.com/date-fns/date-fns/blob/v4.1.0/docs/unicodeTokens.md)。使うには専用のオプションが要ります。間違いやすい書き方を先に止めてくれる、親切な作りです。

Go で `YYYY` と書くと、そのまま `YYYY-12-31` と出ました。これなら大晦日まで待たなくても気づけます。

## 自分のコードを探した

手元のコードを `YYYY` で探すと、6,810行見つかりました。作業用の写しも混ざった数です。

中を見ると、3,031行は PostgreSQL の `to_char` でした。これは大文字で正しい書き方です。Java、Kotlin、Swift、Google Apps Script の日付の書式で使っている所は、ありませんでした。

もし大文字を全部小文字にそろえていたら、直す必要のない所を大量に触っていました。探すときは、言語で絞ります。

```bash
grep -rn 'YYYY' --include='*.java' --include='*.kt' --include='*.swift' --include='*.gs' .
```

Python と Ruby は `%G` を、PHP は `format` の中の `o` を見ます。

## テストが通ってしまう理由

日本の設定でずれるのは、1年のうち数日だけです。

| 年末 | 日本の決まりでずれる日 | ISO 8601 でずれる日 |
|---|---|---|
| 2026年から2027年 | 12月27日から31日 | 1月1日から3日 |
| 2027年から2028年 | 12月26日から31日 | 1月1日と2日 |
| 2028年から2029年 | 12月31日 | なし |

残りの360日ほどは、`YYYY` でも `yyyy` でも同じ結果になります。今日の日付を使うテストは、年末に動かさない限り通ります。

日付を固定したテストを2つ足しておくと、どちら向きのずれも捕まえられます。

- 2026年12月31日が `2026-12-31` になる
- 2027年1月1日が `2027-01-01` になる

元日だけを試すと、日本の設定では通ってしまいます。大晦日だけを試すと、イギリスの設定や `%G` で通ってしまいます。

## 年が明ける前に見る所

- Java、Kotlin、Swift、Google Apps Script に `YYYY` がないか
- 週番号を使う所で、`%Y` と `%V` を混ぜていないか
- 12月27日からのログ、請求書、ファイル名に `2027-12` がないか

最後の1つは、コードを読まなくても確かめられます。未来の日付のファイルがあったら、たぶんこれです。
