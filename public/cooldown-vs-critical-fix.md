---
title: 公開から7日待つルールで、critical の修正を5日待った
tags:
  - npm
  - Security
  - サプライチェーン攻撃
  - GitHubActions
  - CI
private: false
updated_at: '2026-12-15T08:17:32+09:00'
id: 01e02cabebacc2ca96d3
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
この記事は [GitHub Actions Advent Calendar 2026](https://qiita.com/advent-calendar/2026/github-actions) の 15 日目の記事です。

自分たちの TypeScript のリポジトリには「公開から7日たっていない版は入れない」というルールを CI で入れています。12 月 1 日に cross-spawn の critical の脆弱性が公表されたとき、このルールのせいで、修正版があるのに3つのリポジトリの CI が5日間赤いままになりました。

待つか、ルールを破って入れるかを、どう決めたかを書きます。npm のクールダウンを入れている人、これから入れる人向けに、「修正がいつ入れられるようになるか」の数え方と、`--before` で作り直すときにはまった所も載せます。

## 何が起きたか

対象は、自分たちの公開リポジトリのうち次の3つです。

- [gha-guard](https://github.com/OTA-EITA/gha-guard)（GitHub Actions の検査 CLI / Action）
- [alert-router](https://github.com/OTA-EITA/alert-router)（Alertmanager の通知を Slack に振り分けるサービス）
- [promrule-lint](https://github.com/OTA-EITA/promrule-lint)（Prometheus のルールのリンター）

どれも CI で次の2つを回しています。

- `npm audit --audit-level=moderate`：moderate 以上の勧告がある依存が入っていたら落とす
- [lockfile-guard](https://github.com/OTA-EITA/lockfile-guard) の LG005：`package-lock.json` に公開から7日未満の版があったら落とす

12 月 2 日の CI のログです。

```text
1 critical severity vulnerability
cross-spawn  7.0.0 - 7.0.6
Severity: critical
cross-spawn: Command injection on Windows when spawning batch files - https://github.com/advisories/GHSA-ghv9-86vm-4v8m
```

入っていたのは 7.0.6 で、直った 7.1.0 はすでに出ていました。ところが 7.1.0 を入れると、今度は LG005 で落ちます。片方を通すともう片方が落ちる状態でした。

## 修正版は、勧告より先に出ていた

日付を並べると、こうなっていました。時刻はすべて日本時間です。

| 日時 | 出来事 |
|---|---|
| 11/29 03:48 | cross-spawn 7.1.0 公開 |
| 11/29 08:09 | cross-spawn 7.1.1 公開 |
| 11/29 12:57 | cross-spawn 7.1.2 公開 |
| 12/1 11:58 | GHSA-ghv9-86vm-4v8m（critical）公表。7.1.0 で直る |
| 12/4 09:14 | GHSA-m6qr-m48x-3xhh（high）公表。7.1.0 で直る |
| 12/5 04:52 | GHSA-w3gc-668g-rf8f（high）公表。**7.1.1** で直る |
| 12/6 03:48 | 7.1.0 が公開から7日を過ぎる |
| 12/6 08:09 | 7.1.1 が公開から7日を過ぎる |

![cross-spawn の修正版の公開、勧告の公表、7日経過の時刻を並べた図](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/cooldown-vs-critical-fix/timeline.png)

修正版は、勧告が出る2日以上前に公開されていました。脆弱性を直す版を先に出し、少したってから勧告を出す、という順番です。

これは自分には意外でした。「勧告が出てから7日待つ」のではなく、7日は**修正版が公開された日から**数えます。なので、待つ日数は次のようになります。

```text
待つ日数 = 7日 −（勧告の公表 − 修正版の公開）
```

critical の勧告では、修正版の公開から公表まで約 2.3 日あったので、公表から入れられるまでは約 4.7 日でした。逆に、勧告と同時に修正版が出る場合は、まるまる7日待つことになります。

もう1つ気をつけることがありました。3つ目の勧告は 7.1.1 でないと直りません。最初は 12 月 5 日の朝に作り直す予定を組んでいましたが、当日に公開時刻を確かめると、7.1.0 もまだ7日たっておらず、3つ目の勧告には 7.1.1 が要ることも分かりました。それで、7.1.1 が7日を過ぎる 12 月 6 日の朝に延ばしました。**勧告ごとに「どの版で直るか」を見ないと、待ち終わる日を読み違えます。**

## 待つか、入れるか

選べる道は3つありました。

1. ルールを守って、7日たつまで待つ
2. cross-spawn だけクールダウンの例外にして、すぐ 7.1.x を入れる
3. `npm audit` のほうで、この勧告だけ例外にする

決めるために、この脆弱性が自分たちに当たるかを確かめました。

| 確かめたこと | 結果 |
|---|---|
| cross-spawn はどこから入っているか | 3つとも `eslint` の依存。本番の依存（`npm ls cross-spawn --omit=dev`）には入っていない |
| 配布物に含まれるか | gha-guard と promrule-lint の `dist/` に cross-spawn の文字列はない |
| 当たる条件 | 3件とも Windows でだけ起きる |
| CI の実行環境 | すべて `ubuntu-latest` |

当たるのは、Windows で eslint を動かして、そこに細工した引数が渡るときだけです。自分たちの CI も配布物も、その条件に当てはまりません。

一方で、2 を選ぶと「重大な修正なら例外にする」という前例ができます。乗っ取られた版が「緊急のセキュリティ修正」を装って出てくることもあり得るので、そのときに例外の判断を急がされるのが一番危ないと考えています。クールダウンは、急がされたときにこそ効くルールです。

3 を選ぶと、勧告の例外がリポジトリに残り続けます。7日後に外し忘れると、次に同じパッケージで本当に当たる勧告が出ても気づけません。

なので、今回は 1 を選びました。判断の材料にしたのは次の3点です。

- 当たる条件（Windows だけ）を、自分たちの CI も配布物も満たさない
- 本番の依存ではなく、開発用の依存の奥にある
- 待つのは最大でも5日で、その間に本番へ出すものは急ぎではない

逆に、本番の依存に入っている、当たる条件を満たす、のどちらかなら 2 を選んでいたと思います。そのときは、例外にした版の中身を差分で確かめたうえで入れ、7日後に例外を外す Issue を先に立てておきます。

## 7日後に、--before で作り直す

7.1.1 が7日を過ぎた 12 月 6 日の朝に、ロックファイルを作り直しました。npm の `--before` を使うと、指定した時刻より後に公開された版を選ばずに解決してくれます。

```bash
rm -rf node_modules package-lock.json
npx -y npm@latest install --before 2026-11-29T00:00:00Z --ignore-scripts
```

`--before` は UTC で書きます。7.1.1 は 11/28 23:09（UTC）公開、7.1.2 は 11/29 03:57（UTC）公開なので、11/29 00:00（UTC）を境にすると 7.1.1 が入り、まだ7日たっていない 7.1.2 は入りません。

ここで1つはまりました。最初は `package-lock.json` だけを消して作り直したところ、cross-spawn は 7.0.6 のままでした。

```text
node_modules/cross-spawn 7.0.6
```

`node_modules` に 7.0.6 が残っていると、npm はそれで依存の範囲（`^7.0.6`）を満たせるので、そのまま使います。**`node_modules` も消してから作り直す**と、7.1.1 が入りました。

```text
cross-spawn@7.1.1
```

あとは、`npm audit --audit-level=moderate`、型検査、テスト、lint、ビルドを手元で通してからコミットし、CI がすべて通ったのを見てマージしました。3つとも同じ手順です。

## 待っている間に困ったこと

5日間、困ったことが2つありました。

1つ目は、その間に入れたかった別の変更も、同じ CI で赤くなることです。gha-guard では自動修正の不具合の直しを入れたかったのですが、PR の CI が cross-spawn の勧告で落ち続けたので、マージを 12 月 6 日まで止めました。

2つ目は、Dependabot の PR が赤くなることです。自分たちは `dependabot.yml` に `cooldown: default-days: 7` を書いているので、普段は公開から7日たつまで PR は来ません。ところが待っている間に、minimatch 11.0.10 の PR が届き、lockfile-guard で落ちました。

```text
minimatch@11.0.10 was published 5 day(s) ago
```

GitHub Docs の Dependabot の設定のページを読むと、`cooldown` はバージョン更新だけのもので、セキュリティ更新には効かないと書かれています。

> The `cooldown` option is only available for *version* updates, not *security* updates.

minimatch 11.0.10 は、別の勧告を直す版でした。セキュリティ更新は公開直後の版でも PR を作るので、Dependabot のクールダウンを入れていても、CI 側のクールダウンでは止まります。仕様どおりの動きですが、両方を入れるなら、この組み合わせで赤い PR が出ることは知っておいたほうがよいです。

## 次から決めておくこと

今回のことで、次の3つを決めました。

- **勧告が出たら、まず「どの版で直るか」と「その版の公開日時」を見る**。待ち終わる日はそこから計算できる
- **当たるかどうかを、依存の経路・配布物・当たる条件で確かめる**。本番の依存で当たるなら、例外にして入れる。その場合も、例外を外す日を先に決めておく
- **作り直すときは `node_modules` ごと消す**。`--before` は UTC で書く
- **Dependabot のセキュリティ更新はクールダウンを素通りする**。CI 側のクールダウンで落ちる PR は、7日後に作り直す

クールダウンを入れると、修正をすぐ入れられない日が必ず出てきます。そのときに慌てて例外を作らないよう、待つか入れるかの決め方を先に決めておくのがよいと思いました。

クールダウンそのものの仕組みと、それだけでは防げないことは、[前に書いた記事](https://qiita.com/Nekorock/items/59fb9e0eb24eb3554be2)にまとめています。npm の公開直後フィルタの中で CVE の修正を取り込んだ手順は、[npmの公開直後フィルタと戦いながらPlaywrightのCVE修正を取り込んだ手順](https://qiita.com/freefreefree1222/items/fb7e6e4b7b6ef91f7dd9)にも書かれています。

## 参考

- [GHSA-ghv9-86vm-4v8m（GitHub Advisory Database）](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)
- [GHSA-m6qr-m48x-3xhh（GitHub Advisory Database）](https://github.com/advisories/GHSA-m6qr-m48x-3xhh)
- [GHSA-w3gc-668g-rf8f（GitHub Advisory Database）](https://github.com/advisories/GHSA-w3gc-668g-rf8f)
- [npm install の --before（npm Docs）](https://docs.npmjs.com/cli/commands/npm-install#before)
- [Dependabot options reference の cooldown（GitHub Docs）](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference#cooldown-)
- [lockfile-guard](https://github.com/OTA-EITA/lockfile-guard)
