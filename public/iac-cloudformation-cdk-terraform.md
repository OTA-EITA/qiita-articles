---
title: CloudFormationとCDKとTerraformを現場で使って比べた
tags:
  - AWS
  - CloudFormation
  - CDK
  - Terraform
  - IaC
private: false
updated_at: '2026-12-28T23:51:02+09:00'
id: e3607f75e856cfff9446
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

CloudFormation、CDK、Terraform を、それぞれ別の案件で使ってきました。書き方の違いには、そのうち慣れます。慣れたあとも差が残るのは、動いている環境を変えるときです。

この記事では、同じ変更を3つに当てたときに何が起きるかを比べます。名前を変える、作り直しになる項目を変える、反映が途中で失敗する、の3つです。これから IaC の道具を選ぶ人と、使ったことのない道具の案件に入る人に向けて書きました。

![コード上の名前だけを変えたときの比較図。CloudFormation は論理 ID、CDK はコンストラクト ID、Terraform はリソースの名前を変えると、どれも作成と削除になる。引き継ぐ手段は順に、スタックのリファクタリング、プレビュー版の cdk refactor、moved ブロック](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/iac-three/rename.png)

## どこで何を使ったか

| 道具 | 使った場面 | 担当したもの |
|---|---|---|
| CloudFormation | EC サイトの基盤 | VPC、ECS、RDS を設計から |
| CDK（Python、TypeScript） | 大規模システムのクラウド移行 | インフラ全般の設計から運用まで |
| Terraform | BtoB の SaaS（Google Cloud） | 開発、検証、本番、DR の4環境 |
| Terraform | 決済系のサービス（AWS） | ALB、WAF、CloudFront など |

同じシステムを3つで作り比べたわけではありません。そこで、以下の比較は公式ドキュメントの記述をもとにし、Terraform の動きは手元の v1.5.7 で実行して確かめました。CloudFormation と CDK の動きは、ドキュメントで確認した内容です。

## 先に結論

| 条件 | 選ぶもの |
|---|---|
| AWS 以外も同じ道具で管理したい | Terraform |
| AWS だけで、アプリの開発者もインフラを書く | CDK |
| AWS だけで、変更の回数が少なく、差分をそのまま読みたい | CloudFormation |
| すでに動いているものがある | 今の道具を続ける |

一番効くのは最後の行です。動いているリソースの管理を別の道具に移す作業は、新しく作るより気を使います。理由は、このあとの「名前」の話とつながっています。

## CDK は CloudFormation の上で動いている

比べる前に、関係を整理しておきます。CDK で書いたコードは CloudFormation のテンプレートに変換され、[反映は CloudFormation が行います](https://docs.aws.amazon.com/cdk/v2/guide/deploy.html)。

つまり、3つのうち2つは反映の仕組みが同じです。CDK の案件に入っても、失敗したときに読むのは CloudFormation のイベントです。1つのスタックに置けるリソースが[500個まで](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html)という上限も、CDK に引き継がれます。

## 変更1 名前だけを変える

`db` という名前が分かりにくいので、`orders_db` に直したいとします。設定は何も変えません。普通のコードなら、いちばん安全な変更です。

Terraform で試します。AWS のアカウントがなくても動く、組み込みの `terraform_data` を使いました。

```hcl
resource "terraform_data" "db" {
  input = "orders"
}
```

一度反映してから、名前を `orders_db` に変えて `terraform plan` を実行した結果です。

```text
  # terraform_data.db will be destroyed
  # (because terraform_data.db is not in configuration)

  # terraform_data.orders_db will be created

Plan: 1 to add, 0 to change, 1 to destroy.
```

Terraform から見ると、`db` が消えて、知らない `orders_db` が増えただけです。これがデータベースなら、空のものが新しく作られ、中身の入ったほうが削除の対象になります。

CloudFormation も同じです。リソースを論理 ID で見分けているので、論理 ID を変えると[新しいものを作り、古いものを消します](https://docs.aws.amazon.com/cdk/v2/guide/identifiers.html)。

### CDK では、名前を変えたつもりがなくても起きる

気をつけたいのは CDK です。論理 ID を自分で書かず、コンストラクトの ID と、その置き場所から自動で作るためです。

```ts
// 変更前: スタックの直下にある
new rds.DatabaseInstance(this, 'Db', props)

// 変更後: 自作のクラスの中に移した
class Storage extends Construct {
  constructor(scope: Construct, id: string) {
    super(scope, id)
    new rds.DatabaseInstance(this, 'Db', props)
  }
}
new Storage(this, 'Storage')
```

ID は `Db` のままですが、置き場所が `Storage` の下に変わりました。論理 ID も変わるので、作り直しの対象になります。アプリのコードなら歓迎される共通化が、データベースの置き換えにつながります。

### 引き継ぐ手段は3つとも違う

| 道具 | 手段 | 状態 |
|---|---|---|
| Terraform | [`moved` ブロック](https://developer.hashicorp.com/terraform/language/moved) | コードに書いて残せる |
| CloudFormation | [スタックのリファクタリング](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stack-refactoring.html) | 対応していないリソースもある |
| CDK | [`cdk refactor`](https://docs.aws.amazon.com/cdk/v2/guide/refactor.html) | プレビュー版。`--unstable=refactor` の指定が必要 |

Terraform では、次の4行を足します。

```hcl
moved {
  from = terraform_data.db
  to   = terraform_data.orders_db
}
```

もう一度 `terraform plan` を実行すると、作成も削除も0になりました。

```text
  # terraform_data.db has moved to terraform_data.orders_db

Plan: 0 to add, 0 to change, 0 to destroy.
```

`moved` はコードに残るので、レビューでも見えますし、ほかの環境にも同じように効きます。コードの整理を繰り返すなら、ここは Terraform が楽です。

## 変更2 作り直しになる項目を変える

次は、設定そのものを変える場合です。RDS の `StorageEncrypted` を `false` から `true` にします。監査で「暗号化してください」と言われたら、やりたくなる変更です。

CloudFormation の[RDS のページ](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-rds-dbinstance.html)では、この項目は「Update requires: Replacement」です。新しい DB インスタンスを作り、参照先を切り替え、古いほうを消します。先にスナップショットを取らなければデータは失われる、とも書かれています。

### DeletionPolicy だけでは守れない

ここに分かりにくい点があります。CloudFormation には、消し方を決める指定が2つあります。

| 指定 | 効く場面 | RDS の DB インスタンスで書かなかったとき |
|---|---|---|
| [`DeletionPolicy`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html) | スタックやテンプレートから消したとき | スナップショットを取る（クラスターに属さない場合） |
| [`UpdateReplacePolicy`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-updatereplacepolicy.html) | 項目の変更で置き換わったとき | 消す |

`DeletionPolicy: Retain` を書いてあっても、項目の変更による置き換えには効きません。データを持つリソースには、両方を書きます。

```yaml
OrdersDb:
  Type: AWS::RDS::DBInstance
  DeletionPolicy: Retain
  UpdateReplacePolicy: Retain
```

### Terraform の prevent_destroy にも穴がある

Terraform には、消える計画をエラーにする `prevent_destroy` があります。作り直しになる変更を当てると、計画の段階で止まりました。

```text
Error: Instance cannot be destroyed

Resource terraform_data.db has lifecycle.prevent_destroy set, but the plan
calls for this resource to be destroyed.
```

ところが、リソースのブロックごと消すと、止まりません。

```text
  # terraform_data.db will be destroyed
  # (because terraform_data.db is not in configuration)

Plan: 0 to add, 0 to change, 1 to destroy.
```

`prevent_destroy` の指定も一緒に消えるからです。[公式の説明](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)にもある動きですが、ブロックを消したときこそ止まってほしいので、覚えておく価値があります。

どの道具でも、最後の守りは道具の外に置くのが確実です。RDS なら、削除保護（`DeletionProtection`）を有効にしておきます。

### 反映の前に見る場所

| 道具 | 見るもの | 作り直しの印 |
|---|---|---|
| CloudFormation | 変更セット | [`Replacement`](https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/API_ResourceChange.html) が `True` か `Conditional` |
| CDK | [`cdk diff`](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-diff.html) | 置き換えの表示 |
| Terraform | `terraform plan` | `-/+` と `must be replaced` |

`cdk diff` は、既定では裏で変更セットを作って置き換えを判定します。権限が足りないなどの理由で作れないと、テンプレートだけの比較に切り替わります。CI で差分を出すなら、その権限があるかを一度見ておくと安心です。

また、CloudFormation で論理 ID が変わった場合は「追加」と「削除」に分かれて出ます。`Replacement` だけを探すと見落とすので、「削除」も必ず見ます。

## 変更3 反映が途中で失敗する

3つ目は、10個のリソースを変える途中で、6個目が失敗した場合です。ここは考え方がはっきり分かれます。

| 道具 | 失敗したとき |
|---|---|
| CloudFormation、CDK | 既定では、[最後に安定していた状態まで自動で戻す](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stack-failure-options.html) |
| Terraform | [自動では戻さない](https://developer.hashicorp.com/terraform/tutorials/cli/apply)。成功した分はそのまま残る |

Terraform で、2つ目が必ず失敗する構成を反映してみました。

```text
terraform_data.network: Creation complete after 0s
terraform_data.service: Provisioning with 'local-exec'...

Error: local-exec provisioner error
```

このあとの `terraform plan` は、成功した `network` には触れず、失敗した `service` だけを作り直す計画になります。

```text
  # terraform_data.service is tainted, so must be replaced

Plan: 1 to add, 0 to change, 1 to destroy.
```

どちらが良いかは場面によります。自動で戻る仕組みは、夜間の反映では心強いものです。一方で、時間のかかるリソースが多いと、戻し終わるまで次の手が打てません。Terraform は直してすぐ続きから進められますが、直すまでは中途半端な状態の環境が残ります。

手順書に書くことも変わります。CloudFormation なら「戻し終わったことの確認」、Terraform なら「直して前に進めるか、前のコードを当て直すか」の判断が要ります。

## CDK は、書いていないものも作る

CDK の良さは、短く書けることです。次の1行で、サブネットもルートテーブルも NAT ゲートウェイもそろいます。

```ts
new ec2.Vpc(this, 'Vpc')
```

その代わり、決めた覚えのない値が入ります。[既定値](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_ec2.Vpc.html)は、最大で3つのアベイラビリティゾーン、NAT ゲートウェイはゾーンごとに1つです。NAT ゲートウェイは置いているだけで料金がかかるので、検証環境でも本番と同じ数が並びます。

費用と台数に関わる値は、既定と同じでも書いておくほうが、あとから読む人が助かります。

```ts
new ec2.Vpc(this, 'Vpc', { maxAzs: 2, natGateways: 1 })
```

レビューでは、CDK のコードだけでなく `cdk synth` で出るテンプレートか `cdk diff` を見ます。1行の変更が、何個のリソースの変更になるかは、コードからは読み取れないためです。

## Terraform は、状態の置き場所も自分で面倒を見る

CloudFormation と CDK では、今の状態を AWS が持っています。Terraform では、状態のファイルをどこに置き、誰が触れて、同時に実行されたらどうするかを自分で決めます。

S3 に置く場合、以前は同時実行を防ぐために DynamoDB の表を用意していました。今は S3 だけでできます。[DynamoDB を使う方法は非推奨](https://developer.hashicorp.com/terraform/language/backend/s3)になり、将来なくなる予定です。`use_lockfile` の既定は `false` なので、自分で有効にします。

```hcl
terraform {
  backend "s3" {
    bucket       = "example-tfstate"
    key          = "prod/network.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}
```

環境が増えると、状態を分ける単位も決めることになります。手間は増えますが、クラウドをまたいで同じ書き方と同じ確認手順を使えるのは、Terraform を選ぶ大きな理由です。

なお、プログラミング言語で Terraform を書く CDK for Terraform は、[2025年12月10日に非推奨](https://developer.hashicorp.com/terraform/cdktf)になりました。新しく選ぶ候補からは外してよいと思います。

## 初めての道具の案件に入ったら見ること

道具を選べる場面より、すでに決まっている場面のほうが多いはずです。そのときは、書き方を覚える前に次の順で見ます。

1. データを持つリソースに、消えないための指定があるか。CloudFormation なら `DeletionPolicy` と `UpdateReplacePolicy` の両方、Terraform なら `prevent_destroy`、共通で RDS の削除保護
2. 反映の前の差分を、誰がどこで見ているか
3. 差分に「削除」と「置き換え」が出たとき、止める人がいるか
4. 途中で失敗したときの手順が、その道具の動きに合っているか
5. 手で変えられた設定が残っていないか。Terraform なら、何も変えずに `terraform plan` を実行すると分かる

3つとも、書けるようになるのは難しくありません。差がつくのは、差分を見て「これは作り直しになる」と気づけるかどうかです。だから私は、どの道具でも、まず名前を1つ変えたときに何が起きるかを確かめるところから始めるのがよいと考えています。
