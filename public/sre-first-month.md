---
title: SREで案件に入った初日は、15日で粗くなるデータから見る
tags:
  - SRE
  - AWS
  - CloudWatch
  - Terraform
  - キャリア
private: true
updated_at: '2026-12-25T07:40:08+09:00'
id: fa47416f25892ad4eab2
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

新しい案件に入ると、構成図、監視、権限、費用と、見るものが一度に押し寄せます。私は「待ってくれないもの」から順に見ます。構成図は来週も同じ場所にありますが、先月のピークの記録は、見ないうちに細かさが失われるからです。

この記事では、最初の1か月で何をどの順に見るのかを、期限の根拠と確認用のコマンドつきでまとめます。フリーランスや転職で、動いているシステムの運用に途中から入る人に向けて書きました。

![3分だけアクセスが跳ねた1日を、1分単位、5分単位、1時間単位でまとめたグラフ。その日のピークは1530、989、320 RPSと小さくなり、必要な台数は16台、10台、4台に変わる](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/sre-first-month/peak.png)

## 1か月の順番

先に全体の流れです。

| 時期 | 見るもの | 先に見る理由 |
|---|---|---|
| 初日〜3日目 | 消えるデータの期限 | 後からでは取り戻せない |
| 1週目 | 鳴っているアラート | 自分も受ける側になる |
| 2週目 | コードと実物の差、権限 | 変更を始める前に知っておきたい |
| 3週目 | 費用 | 使い方が分からないと、無駄かどうか判断できない |
| 4週目 | 直すものを1つ選んで直す | ここまでの材料で選べる |

## 初日に、消えるデータの期限を調べる

AWS と Kubernetes の既定の設定では、次の期限でデータが見られなくなるか、粗くなります。

| データ | 期限 |
|---|---|
| Kubernetes のイベント | [1時間](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/)（kube-apiserver の既定値） |
| 停止した ECS タスクのコンソール表示 | [1時間](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-errors.html) |
| RDS の Database Insights の性能履歴 | [7日](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.Overview.cost.html) |
| CloudWatch メトリクスの1分単位 | [15日](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html) |
| CloudWatch メトリクスの5分単位 | 63日 |
| CloudTrail のイベント履歴（証跡なしの場合） | [90日](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| CloudWatch メトリクスの1時間単位 | 455日 |

CloudWatch Logs は逆で、既定では[無期限](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)に残ります。ただし費用を下げるために短く設定されていることがあるので、ロググループごとに確かめます。

## 1分のピークは、1時間にまとめると16台が4台になる

CloudWatch のメトリクスは、15日を過ぎても消えるわけではありません。1分単位が5分単位になり、63日を過ぎると1時間単位になります。

「残っているなら十分では」と思うかもしれませんが、台数を見積もるときには大きな差になります。20時から3分間だけ約1500 RPS に跳ねる1日分のアクセスを作り、まとめる単位だけを変えて比べました。1台で100 RPS をさばけるとして、必要な台数も出しています。

| まとめる単位 | その日のピーク | 必要な台数 |
|---|---|---|
| 1分 | 1530 RPS | 16台 |
| 5分 | 989 RPS | 10台 |
| 1時間 | 320 RPS | 4台 |

1時間単位の320 RPS は、20時の山ではありません。昼間の普段のアクセスのほうが高く出ていて、3分間の山は1日のピークですらなくなっています。

63日より前のキャンペーンを今から調べると、手に入るのは一番下の行です。その数字で4台を用意すれば、次の同じキャンペーンで足りなくなります。

「最大値なら残るのでは」とも考えましたが、ALB の RequestCount は1分ごとの合計で見る値です。1時間単位になった後では、その中のどの1分が多かったのかは分かりません。

<details><summary>計算に使ったコード（Python 標準ライブラリだけで動きます）</summary>

```python
# 1日のうち3分だけ跳ねるアクセスを、1分・5分・1時間でまとめて比べる
import math, random
r = random.Random(1)
def rps(m):                                   # m = 0時からの分
    base = 200 + 120 * math.sin((m - 540) / 1440 * 2 * math.pi)
    return (1500 if 1200 <= m < 1203 else base) * r.uniform(0.97, 1.03)
req = [rps(m) * 60 for m in range(1440)]      # 1分ごとのリクエスト数（Sum）
for p in (1, 5, 60):
    peak = max(sum(req[i:i+p]) / (p * 60) for i in range(0, 1440, p))
    print(f"{p:>2}分単位のピーク {peak:6.0f} RPS  1台100 RPSなら {math.ceil(peak/100)} 台")
```

</details>

## 1年分しかなくて、傾向をつかむのに1年6か月かかった

この順番にしているのは、困ったことがあるからです。

BtoC のライブ配信サービスに入ったとき、CloudWatch には1年分のデータしかありませんでした。季節ごとのキャンペーンで負荷が大きく変わるサービスなのに、前の年と比べられません。キャンペーンのたびに見積もりを出し、終わったら答え合わせをして、傾向をつかむまでに1年6か月かかりました。

過去のデータは、後からお金を払っても買えません。だから今日から残すかどうかを、最初に相談します。

## 1分単位のデータを残しておく

読み取り権限があれば、今ある分は次のコマンドで取り出せます。例は ALB のリクエスト数です。日付は、実行する日から15日以内に置き換えてください。

```json:queries.json
[
  {
    "Id": "req",
    "MetricStat": {
      "Metric": {
        "Namespace": "AWS/ApplicationELB",
        "MetricName": "RequestCount",
        "Dimensions": [{ "Name": "LoadBalancer", "Value": "app/NAME/ID" }]
      },
      "Period": 60,
      "Stat": "Sum"
    }
  }
]
```

```sh
aws cloudwatch get-metric-data \
  --metric-data-queries file://queries.json \
  --start-time 2027-01-01T00:00:00Z \
  --end-time 2027-01-15T00:00:00Z > request-count.json
```

ロググループの保存期間は、次のコマンドで一覧にできます。`None` と出たものが無期限です。

```sh
aws logs describe-log-groups \
  --query 'logGroups[].[logGroupName,retentionInDays]' --output text
```

:::note warn
取り出したデータは、自分の PC ではなく、案件の環境の中に置きます。置き場所と、取り出してよいかどうかは先に確認します。API の呼び出しには料金がかかることがあります。
:::

これから先の分は、[メトリクスストリーム](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Metric-Streams.html)で S3 などへ流し続ける方法があります。費用がかかるので、全部ではなく、台数の見積もりに使うものに絞って提案します。

## 1週目は、鳴ったアラートを3つに分ける

次はアラートです。設定の一覧ではなく、直近に実際に鳴ったものから見ます。1件ずつ、次のどれに当たるかを書き込みます。

| 分け方 | 次にすること |
|---|---|
| 人が動いて直した | 手順が書かれているかを見る |
| 見たけれど何もしなかった | 条件を見直す候補にする |
| 誰も見ていなかった | 必要かどうかを担当者に聞く |

3つに分けると、チームの人に聞くことが具体的になります。「アラートが多いですね」と言うより、「この通知は先月何度か鳴って、対応の記録が見つかりませんでした。止めても大丈夫ですか」と聞くほうが、答える側も楽です。

反対に、鳴るべきなのに鳴っていないものも探します。定期実行の失敗は特に見落としやすく、「[2時間動き続けるJobに、CronJobのアラートは鳴らなかった](https://qiita.com/Nekorock/items/492f90b05f7500d08e87)」で実際に動かして確かめました。

## 2週目は、コードと実物の差を見る

Terraform のコードがあっても、実物と同じとは限りません。急ぎの対応で画面から直した設定が、コードに戻されていないことがあるからです。

```sh
terraform plan -refresh-only
```

`-refresh-only` は、最後に適用した状態と実物の差だけを見せてくれます。コードに書かれた変更は提案しません。普通の `plan` と違い、「外で変えられたもの」だけを読めるので、入ったばかりの時期に向いています。

差が見つかっても、すぐには戻しません。障害のときに誰かが助けた跡かもしれないので、理由を聞いてから、コードと実物のどちらに合わせるかを決めます。

## 権限は、自分の分から確かめる

権限は、まず自分に何ができるのかを見ます。本番を消せる権限を渡されていたら、減らしてもらえないか相談します。使わない権限を持たないことは、自分を守ることにもなります。

次に全体です。IAM ユーザーの MFA やアクセスキーの状態は、[認証情報レポート](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html)で一覧にできます。

```sh
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 --decode
```

権限は多すぎるだけでなく、足りないことでも困ります。EKS のクラスタを更新したとき、Kubernetes 側の権限が足りずに対応したことがあります。更新の前に「誰が何をできるはずか」の一覧があると、切り替えた後に同じ項目を試すだけで済みます。

## 3週目に費用を見る

費用を後に回すのは、使われ方を知らないと無駄かどうかが分からないからです。夜中に動いている大きなサーバーが、月に1度の締め処理のためのものかもしれません。

Cost Explorer では[過去13か月](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)まで見られます。合計額より、サービス別に見て増え続けているものを探します。ログの保存、ネットワークの転送量、使い終わった検証環境は、最初に確かめたいところです。

ここでも、見つけてすぐ止めることはしません。金額と、止めたときの影響を並べて渡し、決めてもらいます。

## 4週目に、直すものを1つだけ選ぶ

3週間も見ていると、直したいものはたくさん出てきます。最初は1つに絞ります。選ぶ基準は次の3つです。

- 失敗しても、すぐ元に戻せる
- チームの誰かが実際に困っている
- 直ったことを数字か画面で見せられる

決済系のサービスでは、スロークエリとデッドロックが多く起きていました。起きたら通知される仕組みを入れ、開発側と一緒に直していきました。

見えるようにする変更は、サービスの動きを変えずに入れやすく、入ったばかりの人が出す最初の1つに向いています。

## 1か月の終わりに渡すもの

最後に、見たことを1枚にまとめて渡します。長い報告書は要りません。私なら次の項目を埋めます。

| 項目 | 書くこと |
|---|---|
| 消えるデータ | 期限と、残すことにしたもの、残さないと決めたもの |
| アラート | 3つに分けた件数と、止める候補 |
| コードとの差 | 見つかった差と、どちらに合わせるか |
| 権限 | 減らす候補と、足りないもの |
| 費用 | 増えているものと、止めたときの影響 |
| 直したもの | 何がどう変わったか |
| 分からないこと | まだ答えが出ていない質問と、聞く相手 |

一番残しておきたいのは最後の行です。入ったばかりの人が分からなかったことは、次に入る人も分かりません。1か月たつと自分も慣れて、何が分かりにくかったのかを忘れてしまいます。これも、早く残さないと消えるデータの1つです。
