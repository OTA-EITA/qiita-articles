---
title: 2時間動き続けるJobに、CronJobのアラートは鳴らなかった
tags:
  - prometheus
  - kubernetes
  - 監視
  - SRE
  - OSS
private: true
updated_at: '2026-12-25T07:40:08+09:00'
id: 492f90b05f7500d08e87
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

「CronJob が1時間以上終わらなければ知らせる」というアラートがあります。スターが8,000を超えるアラート集 [awesome-prometheus-alerts](https://github.com/samber/awesome-prometheus-alerts) に入っていたルールです。

ところが、2時間動き続けている Job を用意して `promtool` で試すと、このアラートは鳴りませんでした。ほかの Job が終わっていても、いなくても、どちらでも鳴りません。文法の検査は通るので、入れた人は気づけません。

原因は `absent()` の使い方です。直す PR を出し、2026年12月22日にマージされました。このルールを入れている人は式を差し替えてください。自分で `and absent(...)` と書いたことがある人にも、同じ落とし穴があります。

## 鳴らなかった式

直す前の式です。

```yaml
- alert: KubernetesCronjobTooLong
  expr: kube_job_status_start_time > 0 and absent(kube_job_status_completion_time) and (time() - kube_job_status_start_time) > 3600
```

日本語にすると、こう読めます。

1. 始まった時刻がある
2. 終わった時刻がない
3. 始まってから3600秒を過ぎている

読むかぎり、おかしな所はありません。自分も最初は、しきい値を直すだけのつもりで見ていました。

## promtool で再現する

Kubernetes のクラスタは要りません。`promtool` に「こういう値が入ってきたら、このアラートが鳴るはず」と書いて渡せば試せます。

式を `old.yml` に置きます。

```yaml
groups:
- name: k
  rules:
  - alert: CronJobTooLong
    expr: kube_job_status_start_time > 0 and absent(kube_job_status_completion_time) and (time() - kube_job_status_start_time) > 3600
```

試す内容は `old.test.yml` に書きます。`long-1` が2時間動き続けている Job です。1つ目の場面では、別の Job `done-2` がすでに終わっています。2つ目の場面では、終わった Job が1つもありません。

```yaml
rule_files: [old.yml]
evaluation_interval: 1m
tests:
- name: 終わったJobが1つある
  interval: 1m
  input_series:
  - {series: 'kube_job_status_start_time{namespace="ns",job_name="long-1"}', values: '60x130'}
  - {series: 'kube_job_status_active{namespace="ns",job_name="long-1"}', values: '1x130'}
  - {series: 'kube_job_status_completion_time{namespace="ns",job_name="done-2"}', values: '120x130'}
  promql_expr_test:
  - {expr: 'absent(kube_job_status_completion_time)', eval_time: 120m, exp_samples: []}
  alert_rule_test:
  - {eval_time: 120m, alertname: CronJobTooLong, exp_alerts: [{exp_labels: {namespace: ns, job_name: long-1}}]}
- name: 終わったJobが1つもない
  interval: 1m
  input_series:
  - {series: 'kube_job_status_start_time{namespace="ns",job_name="long-1"}', values: '60x130'}
  - {series: 'kube_job_status_active{namespace="ns",job_name="long-1"}', values: '1x130'}
  promql_expr_test:
  - {expr: 'absent(kube_job_status_completion_time)', eval_time: 120m, exp_samples: [{labels: '{}', value: 1}]}
  alert_rule_test:
  - {eval_time: 120m, alertname: CronJobTooLong, exp_alerts: [{exp_labels: {namespace: ns, job_name: long-1}}]}
```

`60x130` は「60という値が続く」という意味です。始まった時刻が60秒の時点で、120分後に調べるので、2時間近く動いていることになります。

## 文法の検査は通り、テストは落ちる

![promtool check rules は SUCCESS、promtool test rules は2つの場面とも got が空で FAILED](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/prometheus-absent-cronjob/promtool.png)

promtool 3.15.1 で動かしました。`exp` が鳴ってほしかったアラート、`got` が実際に鳴ったアラートです。2つの場面とも `got:[]`、つまり何も鳴っていません。

一方で `promtool check rules` は `SUCCESS` です。こちらが見るのは式として読めるかどうかで、鳴るかどうかは見ていません。CI に `check rules` だけを入れていると、鳴らないアラートも緑のまま通ります。

## 理由1: absent() は全体で1つでもあれば空になる

`absent()` を「その Job に終わった時刻がない」と読んでいたのが間違いでした。[公式の説明](https://prometheus.io/docs/prometheus/latest/querying/functions/#absent)では、渡したものに要素が1つでもあれば空を返し、1つもないときだけ値が1の要素を1つ返します。

Job ごとに調べるのではなく、全部まとめて「あるか、ないか」を答える関数です。クラスタの中でどれか1つでも Job が成功していれば、`absent()` は空になります。`and` の片方が空なので、式全体も空です。

普通に使っているクラスタなら、終わった Job はたいてい1つは残っています。1つ目の場面がこれです。

## 理由2: 何もないときもラベルが合わない

では、終わった Job が1つもなければ鳴るのでしょうか。2つ目の場面で試したとおり、これも鳴りません。

このとき `absent()` は値を返しますが、ラベルが付いていません。いっぽう左側の `kube_job_status_start_time` には `namespace` と `job_name` が付いています。

PromQL の `and` は、[両側のラベルがぴったり同じもの](https://prometheus.io/docs/prometheus/latest/querying/operators/#logical-set-binary-operators)だけを残します。`{namespace="ns", job_name="long-1"}` と `{}` は同じではないので、何も残りません。

| 場面 | `absent()` の結果 | 式全体 |
|---|---|---|
| 終わった Job が1つでもある | 空 | 空 |
| 終わった Job が1つもない | ラベルなしの 1 | ラベルが合わず空 |

どちらに転んでも空です。このラベルの形では、鳴る場面がありません。

## 直した式

「終わっていない」を調べる代わりに、「今動いている」を調べます。kube-state-metrics には、動いている Pod の数を表す `kube_job_status_active` があります。

```yaml
- alert: KubernetesCronjobTooLong
  expr: (time() - kube_job_status_start_time) > 3600 and on (namespace, job_name) kube_job_status_active > 0
```

`on (namespace, job_name)` は、この2つのラベルだけを見て突き合わせるという指定です。同じ場面をこの式で試すと、2つとも通りました。

```text
$ promtool check rules new.yml
Checking new.yml
  SUCCESS: 1 rules found

$ promtool test rules new.test.yml
  SUCCESS
```

## もう1つ、名前が空になっていた

通知の文も間違っていました。直す前の説明文は `{{ $labels.cronjob }}` を使っています。しかし kube-state-metrics の Job のメトリクスに付くラベルは `namespace` と `job_name` で、`cronjob` はありません。

もし鳴っていたとしても、「CronJob ns/ is taking more than 1h」のように、肝心の名前が抜けた通知が届いたはずです。一度も鳴らないので、文のほうの間違いにも誰も気づけません。

## 鳴ってはいけない場面も試す

PR には、鳴る場面だけでなく、静かでいてほしい場面のテストも付けました。

| 場面 | 期待 |
|---|---|
| 2時間動いていて、別の Job は終わっている | 鳴る |
| 2時間動いていて、終わった Job はない | 鳴る |
| 終わった Job、失敗した Job、始まったばかりの Job | 鳴らない |
| 動き始めて60分以内 | 鳴らない |
| 60分を過ぎた | 鳴る |

「鳴らないこと」のテストだけだと、直す前の式も合格します。何も返さない式は、いつでも静かだからです。鳴らないアラートを見つけるには、鳴る場面を1つ書くのが一番早い方法でした。

## なぜ気づきにくいのか

アラートが鳴らないとき、普段は「問題が起きていない」と受け取ります。式が壊れていて鳴らないのと、平和で鳴らないのとは、画面の上では同じに見えます。

このルールは名前も説明もまともで、文法の検査も通ります。疑うきっかけがありません。大きなアラート集に入っていて多くの人が見ていても、鳴る場面を試さないかぎり分からないものだと思いました。

## 自分のルールを探す

`absent()` そのものが悪いわけではありません。「監視の対象が丸ごと消えた」を知らせるには、これが正しい道具です。疑うのは `and` や `unless` で別のメトリクスとつないでいる所です。

```sh
grep -rnE '(and|unless)[^|]*absent\(' rules/
```

見つかったら、次の順で確かめます。

1. `absent()` に渡しているものが、クラスタのどこかに1つでもあれば空になる。それでよいか
2. `and` の左右で、ラベルの組がそろっているか。そろわないなら `on (...)` がいる
3. 「個々の対象にこれがない」を調べたいなら、`unless on (...)` か、状態を直接表すメトリクスに替える
4. 鳴る場面のテストを1つ書き、`promtool test rules` を CI に入れる

直したときの差分とテストは [PR #694](https://github.com/samber/awesome-prometheus-alerts/pull/694) にあります。古い式をコピーして使っている場合、アラート集が直っても手元の式は直りません。`absent(kube_job_status_completion_time)` で検索して、残っていないか見てください。
