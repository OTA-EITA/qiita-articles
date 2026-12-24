---
title: 赤いDependabotのPR10本に、壊れた更新は1本もなかった
tags:
  - GitHub
  - dependabot
  - GitHubActions
  - CI
  - Security
private: true
updated_at: '2026-12-25T07:40:08+09:00'
id: f4daa631029e985aa546
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

ためていた Dependabot の PR を片づけました。開いたままの41本のうち、11本は CI が赤くなっていました。「新しい版で何かが壊れたのだろう」と思い込んで、後回しにしていたものです。

公開リポジトリの10本を1つずつ開いてみると、上げたパッケージが原因で壊れたものは1本も見つかりませんでした。インフラの設定ツールを上げる PR が、まったく関係のない検査ツールに新しい版が出たせいで落ちていた例もあります。

赤い PR が積み上がっている人に、どこを見れば早く片づくかと、そもそも赤くしない CI の組み方を持ち帰ってもらえればと思います。

## 10本の内訳

| 上げたもの | 赤くなった検査 | 本当の原因 |
|---|---|---|
| bootsnap | bundler-audit | Rails などの脆弱性の公表 |
| cuprite | bundler-audit | 同じ |
| rspec-rails | bundler-audit | 同じ |
| Terraform の AWS プロバイダ | Brakeman と npm audit | Brakeman の新版と、JavaScript 側の脆弱性の公表 |
| Node.js のイメージ（1つ目） | npm audit | hono などの脆弱性の公表 |
| Node.js のイメージ（2つ目） | npm audit | Vite の脆弱性の公表 |
| hono | 公開から7日待つ検査 | 出てから1日たっていない |
| @lezer/lr | 配布ファイルの検査 | ビルドし直していない |
| @lezer/common | 配布ファイルの検査 | 同じ |
| @prometheus-io/lezer-promql | 配布ファイルの検査 | 同じ |

まとめると3種類です。

| 種類 | 本数 |
|---|---:|
| PR の外の世界が変わった | 6 |
| 自分で入れた待ち時間の決まり | 1 |
| Dependabot にはできない手順がある | 3 |

残る1本は非公開のリポジトリで、ここには含めていません。

## Terraform の PR を止めた Brakeman

一番驚いたのがこれです。`hashicorp/aws` を上げる PR なので、変わるのは Terraform のファイルだけです。それなのに Ruby の静的解析が落ちていました。

![Brakeman 8.1.0 is not the latest version 8.1.1 と出て終了コード5で落ちている CI の記録](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/dependabot-red-prs/brakeman.png)

脆弱性が見つかったのではありません。「自分が最新版ではない」という理由で、Brakeman が終了コード5を返しています。

`bin/brakeman` を開くと、理由が書いてありました。

```ruby
#!/usr/bin/env ruby
require "rubygems"
require "bundler/setup"

ARGV.unshift("--ensure-latest")

load Gem.bin_path("brakeman", "brakeman")
```

自分で書いた覚えはありません。Rails が新しいアプリを作るときの[ひな形](https://github.com/rails/rails/blob/main/railties/lib/rails/generators/rails/app/templates/bin/brakeman.tt)に入っているものです。8.0.0 と 8.1.0、今の main で確かめましたが、どれも同じ内容でした。

`--ensure-latest` が付いていると、Brakeman の新しい版が出た時点で、何も変えていないリポジトリの CI も赤くなります。静的解析は最新の決まりで見たい、という考えは分かります。ただ、その日にたまたま開いた無関係の PR が止まります。

## 脆弱性の公表は PR を選ばない

6本に共通するのは、検査の答えが「コード」ではなく「実行した日」で変わることです。

bootsnap の PR で落ちた bundler-audit は、`actionpack` や `nokogiri` など10個の gem について、64件の脆弱性を並べていました。bootsnap は1件もありません。cuprite の PR も rspec-rails の PR も、同じように `actionmailbox` や `actionpack` から始まる一覧で落ちています。

`npm audit` も同じです。Node.js のイメージのハッシュを書き換えただけの PR が、Vite の脆弱性で赤くなっていました。この脆弱性が公表されたのは12月16日、PR ができたのは17日です。

## main は緑のままだった

ここで怖いのは、赤い PR よりも main のほうです。

Vite の件のリポジトリでは、main の CI が最後に動いたのは12月8日で、結果は成功でした。公表は16日なので、main にも同じ Vite が入ったまま、表示だけは緑だったことになります。

CI を push と PR のときだけ動かしていると、誰も触らないリポジトリは、最後に動いた日の答えを出し続けます。Dependabot の PR が赤くなって、初めて分かりました。PR が壊れていたのではなく、PR が知らせてくれていたのです。

それを「どうせ更新で壊れたのだろう」と後回しにしていました。通知としては働いていたのに、自分の読み方が間違っていました。

## 7日待つ決まりと、待たない更新

hono の PR を止めたのは、自分で入れた検査です。公開から7日たっていない版が lockfile に入ると落とします。乗っ取られた版が出ても、たいていは数日で取り下げられるので、少し待ってから入れるための決まりです。

Dependabot の側にも `cooldown` で7日待つ設定を入れてあります。それでも出たばかりの版の PR が来たのは、[公式の説明](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#cooldown-)にあるとおり、`cooldown` が効くのは普段の版上げだけで、セキュリティの更新には効かないからです。hono の版には、実際にセキュリティの修正が入っていました。

どちらの設定も正しく動いた結果、赤い PR になりました。ここは機械に任せず、修正の中身を読んで、待つか急ぐかを人が決める所だと思っています。

## Dependabot には最後の一手ができない

残る3本は、GitHub Actions として配っている道具のリポジトリです。GitHub Actions は、ビルドした `dist/` をリポジトリに入れて配ります。そのため CI で「ソースからビルドし直した結果と `dist/` が同じか」を確かめています。

```sh
npm run build
git diff --exit-code dist/
```

依存を上げれば、まとめたファイルの中身も変わります。Dependabot は `package.json` と lockfile は書き換えますが、`npm run build` はしてくれません。つまり、この組み方だと、中身に影響する更新は必ず赤くなります。

結局、自分で3つをまとめて上げ、ビルドし直した1本の PR に置き換えました。

## 赤い PR を開く順番

10本を見終わって、次の順で見れば早いと分かりました。

1. 落ちた手順の名前を見る。テストか、監査か、書式の検査か
2. 監査なら、出てきた名前が、上げたパッケージかどうかを見る
3. 違う名前なら、main を今日もう一度動かしたらどうなるかを考える。たいてい同じように落ちる
4. main を先に直してから、PR を最新の main に合わせ直す

4番の順番が大事です。赤い PR を1本ずつ直そうとすると、同じ脆弱性の対応を PR の数だけ繰り返すことになります。main を1回直せば、残りはまとめて緑に近づきます。

なお、監査で先に落ちた PR では、その後ろに並んでいるテストが動いていないことがあります。赤い理由が無関係でも、更新が安全だと確かめられたわけではありません。直してから、テストの結果をもう一度見る必要があります。

## 赤くしない組み方

原因を見ると、直す場所は PR ではなく CI の組み方です。

- 日付で答えが変わる検査は、毎日か毎週の定期実行にも入れる。main の状態は PR を待たずに分かるようにする
- PR では、その PR が増やした脆弱性だけを止める。GitHub の [dependency-review-action](https://github.com/actions/dependency-review-action) は、変わった依存だけを見る
- Brakeman は、CI では `bundle exec brakeman --no-pager` で呼ぶ。新しい版の確認は Dependabot に任せる
- `dist/` を配るリポジトリは、依存の更新だけ自分でまとめて行い、ビルドまで1つの PR にする

全部をいっぺんに変えるつもりはありません。まずは定期実行を足して、main の緑が「今日の緑」になるようにします。

赤い PR が11本たまっている画面は、見るだけで気が重くなります。でも開いてみれば、原因は数えるほどでした。次に赤い印を見たら、「何が壊れたか」の前に「いつから壊れていたか」を見ようと思います。
