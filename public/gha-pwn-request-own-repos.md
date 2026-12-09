---
title: Actions 162 本を調べたら非公開側の 8 割が権限未指定だった
tags:
  - GitHubActions
  - Security
  - CI
  - zizmor
  - サプライチェーン攻撃
private: false
updated_at: '2026-12-10T08:17:30+09:00'
id: 9ae8ea3ddf6e4527096c
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
この記事は [GitHub Actions Advent Calendar 2026](https://qiita.com/advent-calendar/2026/github-actions) の 10 日目の記事です。

公開リポジトリの `pull_request_target` を GitHub が既定で止める、という予告に合わせて、自分たちのアカウントにある 51 リポジトリ、162 本のワークフローを全部調べました。`pull_request_target` は 0 本でした。危なかったのは、外から PR が来ない非公開リポジトリのほうです。非公開の 69 本のうち 55 本は `permissions` を書いておらず、アクションの指定は 93% がタグのままでした。

同じ 162 本に [zizmor](https://docs.zizmor.sh/) と、自分たちで作っている [gha-guard](https://github.com/OTA-EITA/gha-guard) の 2 つをかけ、結果を 1 件ずつ突き合わせました。自分のリポジトリを点検したい人向けに、数え方、2 つの道具で結果がずれた理由、手元で再現したスクリプト注入、直す差分を順に書きます。突き合わせの途中で gha-guard の自動修正に穴が見つかったので、それを直して v0.3.1 として出しました。どこが穴で、直したあとも何が残るかも載せます。

## 公開リポジトリの pull_request_target は 12 月 2 日から既定で止まる

GitHub の Changelog は、11 月 2 日にこう告知しています。

> Starting December 2, 2026, GitHub Actions will block pull_request_target events by default in all public repositories, unless an applicable Actions event policy explicitly allows them. Enforcement was previously scheduled for November 2, 2026.

同じ告知には、非公開のリポジトリは対象外だとも書かれています。

> Private and internal repositories aren't affected.

もとは 11 月 2 日の予定で、1 か月延びて 12 月 2 日になりました。GitHub Docs の「Securely using pull_request_target」にも、12 月 2 日に確かめた時点で同じ日付が書かれています。

つまり、GitHub が止めてくれるのは公開リポジトリの `pull_request_target` だけです。非公開のリポジトリは、これまでどおり自分で見るしかありません。自分たちにはワークフローのある非公開リポジトリが 16 個あるので、公開と非公開をまとめて数えることにしました。

## pull_request_target とスクリプト注入のおさらい

`pull_request_target` は、fork からの PR でも、ベースのリポジトリの書き込みトークンとシークレットを持って動くトリガーです。動くワークフローはデフォルトブランチのものなので、それだけなら安全です。危ないのは、PR の中身を checkout して実行したときです。GitHub Security Lab の記事は、冒頭でこうまとめています。

> TL;DR: Combining pull_request_target workflow trigger with an explicit checkout of an untrusted PR is a dangerous practice that may lead to repository compromise.

これが「pwn request」と呼ばれる形です。

もう 1 つのスクリプト注入は、`${{ }}` の値がシェルのスクリプトに文字列として埋め込まれることで起きます。GitHub Docs の「Script injections」には次のように書かれています。

> Before the shell script is run, the expressions inside `${{ }}` are evaluated and then substituted with the resulting values, which can make it vulnerable to shell command injection.

どう危ないのかを手元で確かめました。`run:` の中の `${{ }}` を先に文字列で埋めてから bash に渡す、という順番だけを Python で真似し、ドキュメントの例と同じ値 `a"; ls $GITHUB_WORKSPACE"` を PR のタイトルとして入れています。GitHub の上で動かしたものではありません。

```yaml
- run: |
    title="${{ github.event.pull_request.title }}"
    echo "PR title: $title"
```

```text
----- 実際に bash に渡る中身 -----
title="a"; ls $GITHUB_WORKSPACE""
echo "PR title: $title"
----- 実行結果 -----
README.md
package.json
PR title: a
```

`"` で文字列が閉じられ、`ls` が実行されています。同じ値を `env:` 経由で渡すと、`PR title: a"; ls $GITHUB_WORKSPACE"` と文字列のまま表示されるだけでした。

![run に直接埋めた場合と env 経由の場合の結果](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/gha-pwn-request/injection-demo.png)

## 調べ方

数えたのは 2026 年 12 月 2 日です。

- 対象は、自分たちのアカウントのリポジトリのうち fork を除いた 69 個です。ワークフローがあったのは 51 個で、公開が 35 個、非公開が 16 個でした。公開のうち 5 個はアーカイブ済みです
- 各リポジトリを `--depth 1` で clone し、`.github/workflows/` だけを取り出しました
- zizmor は 12 月 2 日時点の最新の 1.33.1 を、`--offline` で使いました。ネットワークが要る検査は動いていません
- gha-guard は 12 月 2 日に 0.3.0 で数え、12 月 6 日に 0.3.1 で数え直しました。ルールは zizmor より少なく、そのかわり `--fix` で直せるものを直します
- 2 つとは別に、YAML を読んでトリガー・`permissions`・`uses:` を数える小さなスクリプトも書き、道具の結果と突き合わせました

取り方と実行の仕方はこれだけです。

```bash
gh repo list OTA-EITA --limit 200 --json name,isFork \
  -q '.[] | select(.isFork==false) | .name' > repos.txt

while read n; do
  git clone -q --depth 1 --filter=blob:none --sparse \
    "https://github.com/OTA-EITA/$n.git" "$n"
  git -C "$n" sparse-checkout set --no-cone "/.github/workflows/"
done < repos.txt

npx github:OTA-EITA/gha-guard#v0.3.1 --format json --fail-on none . > gha-guard.json
uvx zizmor@1.33.1 --offline --format json */ > zizmor.json
```

gha-guard はディレクトリを渡すと下を再帰的にたどるので、clone したものを並べたディレクトリをそのまま渡せます。

## 数えた結果

| 見たところ | ワークフロー | リポジトリ |
|---|---|---|
| 調べた数 | 162 本 | 51 個 |
| `pull_request_target` を使う | 0 本 | 0 個 |
| `workflow_run` を使う | 3 本 | 2 個 |
| PR・Issue のタイトルや本文、`github.head_ref`、コメントを `run:` に直接書く | 0 本 | 0 個 |
| PR の `base.ref` を `run:` に直接書く | 1 本 | 1 個 |
| 手動実行の入力を `run:` に直接書く | 11 本 | 3 個 |
| そのうち自由に文字を入れられる `string` の入力 | 9 本 | 3 個 |
| 全シークレットを 1 か所に渡す | 3 本 | 3 個 |
| `permissions` を書いていない | 57 本 | 15 個 |
| `uses:` をタグで指定している | 259 / 654 か所 | 20 個 |

全シークレットを渡していた 3 本は、`${{ toJSON(secrets) }}` が 1 本、`secrets[matrix.secret_key]` のように名前を組み立てて引くものが 2 本でした。後者も、どの名前が来てもよいように全シークレットがランナーに読み込まれます。

`pull_request_target` を調べるつもりで始めたので、0 本だったのは少し拍子抜けでした。12 月 2 日の切り替えで止まるワークフローは、自分たちにはありません。

## 公開と非公開で分けると差がはっきりした

同じ数字を、公開と非公開に分けました。

| | 公開 | 非公開 |
|---|---|---|
| リポジトリ | 35 個 | 16 個 |
| ワークフロー | 93 本 | 69 本 |
| `permissions` を書いていない | 2 本、2% | 55 本、80% |
| `uses:` をタグで指定 | 55 / 434 か所、13% | 204 / 220 か所、93% |
| `run:` への直埋め | 1 本 | 11 本 |

公開リポジトリは 35 個のうち 18 個で OpenSSF Scorecard を CI で回していて、`permissions: contents: read` と SHA での固定がほぼそろっていました。人に見られる前提で作ったリポジトリは整っていて、業務で使う非公開のリポジトリのほうが手つかずでした。

非公開のほうは外から PR が来ないので、正直「関係ない」と思って見ていませんでした。ただ、業務で使う非公開のワークフローは本番のシークレットを持っています。一番大きい業務のリポジトリ A は、45 本のうち 43 本がシークレットを使っていました。

`permissions` を書いていないワークフローは、リポジトリの設定にある既定の権限で動きます。そこで、`permissions` のないワークフローがある 15 個について、既定の設定を API で見ました。

```bash
gh api repos/OTA-EITA/<repo>/actions/permissions/workflow \
  -q '.default_workflow_permissions'
```

14 個は `read` でしたが、業務のリポジトリ A だけ `write` でした。A は 45 本のうち 37 本に `permissions` がありません。この 37 本は、読み書きできるトークンを持って動いていたことになります。`read` の 14 個も、設定を誰かが変えれば同じことになるので、ワークフローの中に書いておくほうが確実です。

## zizmor と gha-guard を同じ 162 本にかけた

2 つの道具の結果を、見ているものごとに並べました。zizmor は 599 件、gha-guard は 0.3.1 で 469 件です。

![zizmor と gha-guard の検出件数を種類ごとに比べた棒グラフ](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/gha-own-repos/zizmor-vs-gha-guard.png)

| 見ているもの | zizmor 1.33.1 | gha-guard 0.3.1 | 突き合わせた結果 |
|---|---|---|---|
| アクションをタグで指定 | unpinned-uses 253 | GHA005 259 | 253 か所は同じ。gha-guard だけの 6 か所は `actions.lock` で固定済みのもの |
| コンテナイメージが未固定 | unpinned-images 2 | GHA005 21 | タグをどこまで信じるかの方針の違い。下の節で説明 |
| checkout がトークンを残す | artipacked 112 | GHA006 112 | ファイルごとの件数まで同じ |
| `permissions` がない | excessive-permissions 100 | GHA003 57 | 同じ 57 本。zizmor はジョブごと、gha-guard はワークフローごとに 1 件 |
| ワークフロー全体に書き込み権限 | excessive-permissions 4 | 0 | gha-guard は `write-all` しか見ていない |
| 手動実行の入力の直埋め | template-injection 23 | GHA012 17 | 下の節で説明 |
| PR の `base.ref` の直埋め | template-injection 2 | 0 | gha-guard の見落とし |
| 前の step の出力などの直埋め | template-injection 55 | 0 | zizmor も 54 件は参考扱い、1 件は `matrix` |
| 全シークレットを渡す | overprovisioned-secrets 3 | GHA011 3 | 同じ 3 本 |
| `workflow_run` を使う | dangerous-triggers 3 | 0 | gha-guard は checkout して実行するときだけ出す |
| リリースでキャッシュを使う | cache-poisoning 8 | 0 | gha-guard にこのルールはない |
| パッケージをその場で入れる | adhoc-packages 8 | 0 | 同上 |
| ローカルのアクションを `./` で書く | self-repository 26 | 0 | 同上 |
| 合計 | 599 | 469 | |

重大度は道具ごとに付け方が違います。zizmor はタグ指定 253 件をすべて High にし、gha-guard は `actions/` と `github/` のものを low、それ以外を medium にしています。件数の多さより、何を出して何を出さなかったかを見るほうが役に立ちました。

## 片方だけが出したものを YAML で確かめた

ずれた所は、1 つずつ YAML を開いて確かめました。

- **`actions.lock` の 6 か所**: GitHub のワークフロー用のロックファイルを試しているリポジトリで、gha-guard だけがタグ指定として出しました。ロックファイルに載っているアクションは記録したコミットで動くので、これは gha-guard の誤検出です。zizmor は対応していて、ロックファイルでは固定できない再利用ワークフローの呼び出しだけを出していました
- **コンテナイメージ**: 最初に 0.3.0 で数えたときは、zizmor だけが `container: semgrep/semgrep` と、`services:` の `victoria-metrics:latest` の 2 か所を出しました。gha-guard は `uses: docker://` の形しか見ていなかったので見落としで、0.3.1 で `container:` と `services:` も見るようにしました。すると今度は gha-guard が 21 か所を出しました。数の違いは下で説明します
- **PR の `base.ref` の 2 か所**: `git fetch origin ${{ github.event.pull_request.base.ref }}` を zizmor は High で出し、gha-guard は出しませんでした。ドキュメントの「Script injections」は、気をつける値の名前の終わり方として `ref` も挙げています。base ブランチはリポジトリに書き込める人しか作れないので、自分たちの場合の危険は低いと見ていますが、gha-guard 側は見落としです
- **リリースでのキャッシュ 8 本**: 公開リポジトリの Go の CLI のリリース用ワークフローで、`actions/setup-go` の `cache` を省いていたため、キャッシュが有効のままでした。zizmor のドキュメントは、リリース用のワークフローでキャッシュを読むことを汚染の入口として挙げています。これは zizmor に教えてもらった本物の指摘で、`cache: false` を足します

`workflow_run` の 3 本は、zizmor が High で出し、gha-guard は出しませんでした。`workflow_run` は、前のワークフローに権限がなくても、シークレットと書き込みトークンを持って動きます。

> The workflow started by the `workflow_run` event is able to access secrets and write tokens, even if the previous workflow was not.

中を読むと、3 本とも前のワークフローは `schedule` と `workflow_dispatch` だけで動き、checkout は `ref` を指定せずデフォルトブランチを取り、artifact も受け取っていませんでした。PR の中身が入ってくる道がないので、今のままにしました。3 本のうち 2 本はアーカイブ済みのリポジトリのものです。ただ、前のワークフローに `pull_request` を足した瞬間に危なくなる形なので、そのときは見直します。

## コンテナイメージのタグをどこまで信じるか

0.3.1 で数え直すと、コンテナイメージの未固定は zizmor が 2 か所、gha-guard が 21 か所でした。21 か所の中身は、テスト用の `services:` に置いた `postgres:16-alpine` や `mysql:8.0`、`redis:7-alpine` などが大半で、ジョブそのものを動かす `container:` は `semgrep/semgrep` と `alpine:3` の 2 か所でした。

zizmor のドキュメントを読むと、これは見落としではなく方針でした。標準の設定で出すのは、タグのないイメージと `latest` のものだけです。`latest` 以外のタグは、厳しめの `pedantic` の設定にしたときだけ出します。

> Pedantic findings are created for all image references using a tag (!= latest) rather than SHA256 hash.

`--persona pedantic` を付けて同じ 162 本にかけ直すと、zizmor も 21 か所を出し、場所は gha-guard と同じでした。

| 設定 | zizmor 1.33.1 | gha-guard 0.3.1 |
|---|---|---|
| 標準 | 2 | 21 |
| zizmor を pedantic | 21 | 21 |

gha-guard は、アクションのタグと同じように、イメージのタグも持ち主が付け替えられるものとして扱っています。`postgres:16-alpine` は、同じ名前のまま中身が新しいビルドに変わり続けるタグです。zizmor は、バージョンを書いてあれば普段は許し、気にする人だけ厳しくする、という線の引き方です。どちらが正しいというより、どこまでを指摘として見たいかの違いです。

自分たちは、ジョブの手順をその中で動かす `container:` の 2 か所と、`latest` の 1 か所を先にダイジェストで固定します。残りの 18 か所は、テストの間だけ横で動かすデータベースなどで、手順やシークレットをその中で扱うわけではないので後回しにします。ダイジェストは、zizmor のドキュメントにあるとおり `docker inspect` の `RepoDigests` で取れます。

## 入力の型の見方が 2 つの道具で違った

手動実行の入力の直埋めは、数え方の違いが一番大きく出た所です。

zizmor の 23 件のうち 19 件は、自由に文字を入れられる `string` の入力でした。gha-guard の 17 件と同じ場所で、同じ行に同じ入力が 2 回出る所を gha-guard が 1 件にまとめている分だけ少なくなっています。

残りの 4 件は `boolean` と `choice` の入力で、gha-guard は型を見て対象から外しています。気になったのは、zizmor が同じ `choice` の入力を、書き方によって出したり出さなかったりしたことです。小さなワークフローで確かめました。

```yaml
on:
  workflow_dispatch:
    inputs:
      target:  { type: choice, options: [a, b] }
      dry_run: { type: boolean }
      note:    { type: string }
jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - run: echo "${{ inputs.target }}"                # 18 行目
      - run: echo "${{ github.event.inputs.target }}"   # 19 行目
      - run: echo "${{ inputs.dry_run }}"               # 20 行目
      - run: echo "${{ github.event.inputs.dry_run }}"  # 21 行目
      - run: echo "${{ inputs.note }}"                  # 22 行目
      - run: echo "${{ github.event.inputs.note }}"     # 23 行目
```

| 行 | 書き方 | zizmor 1.33.1 | gha-guard 0.3.1 |
|---|---|---|---|
| 18 | `inputs.target`、choice | 出さない | 出さない |
| 19 | `github.event.inputs.target`、choice | High | 出さない |
| 20 | `inputs.dry_run`、boolean | 出さない | 出さない |
| 21 | `github.event.inputs.dry_run`、boolean | High | 出さない |
| 22 | `inputs.note`、string | High | low |
| 23 | `github.event.inputs.note`、string | High | low |

zizmor は `inputs.*` と書けば型を見て外し、`github.event.inputs.*` と書くと型を見ずに High にしていました。古い書き方の `github.event.inputs.*` が残っているリポジトリでは、zizmor の件数が多めに出ます。

もう 1 件の Medium は、`choice` の入力から作った `matrix` の値の直埋めでした。もとが `choice` なので、自分たちは問題なしと判断しています。

## 見つかった直埋めは手動実行の入力だった

自分たちの `run:` への直埋めは 12 本で、1 本が PR の `base.ref`、11 本が手動実行の入力でした。

手動実行は、リポジトリに書き込みできる人しか起動できません。ドキュメントの「Manually running a workflow」にも次のようにあります。

> Write access to the repository is required to perform these steps.

なので、PR のタイトルの直埋めほど危なくはありません。gha-guard が GHA012 を low にしているのもこのためです。それでも直すことにしたのは、次の 2 つが理由です。

- 入力に `"` や `$(` が入るだけでスクリプトが壊れる。わざとでなくても、打ち間違い 1 つで思わぬコマンドになりうる
- 書き込み権限のあるアカウントやトークンが 1 つ漏れると、その先でシークレットを持ったシェルを自由に動かされる

公開リポジトリの [tech-article-summarizer](https://github.com/OTA-EITA/tech-article-summarizer) の手動実行は、入力を `python -c "..."` の中に埋めていました。

```yaml
config['qiita']['days_back'] = int('${{ github.event.inputs.days_back }}')
```

入力に `1$(echo INJECTED >&2)` を入れた場合を、最初と同じやり方で再現しました。

```text
----- 実際に bash に渡る中身 -----
python -c "
...
config['qiita']['days_back'] = int('1$(echo INJECTED >&2)')
...
"
----- 実行結果 -----
INJECTED
```

Python に届く前に、bash が `$(...)` を実行しています。`int()` で数字か確かめているつもりでも、その手前で通ってしまいます。

## 直し方 1 入力は env 経由で渡す

GitHub Docs の「Secure use reference」は、インラインのスクリプトでは中間の環境変数を使うのがよいとしています。

> For inline scripts, the preferred approach to handling untrusted input is to set the value of the expression to an intermediate environment variable.

まず gha-guard 0.3.0 の `--fix` に任せました。書き換えたあと、gha-guard も zizmor もこの step を出さなくなりました。ところが、同じ再現で値を変えて試すと、穴が 2 つ見つかりました。

1 つ目は、0.3.0 の `--fix` が変数を必ず `"${INPUTS_DAYS_BACK}"` のように引用符で囲んでいたことです。ここは `python -c "` のダブルクォートの中なので、足した `"` が外側の引用符を閉じてしまい、変数が引用符の外で展開されていました。空白を含む値を入れると、Python が `SyntaxError` で落ちました。

2 つ目は、環境変数にしても、bash がその値を Python のプログラムの文字列に埋め込むことに変わりがないことです。シェルの注入は止まっても、Python のコードとしての注入は残ります。

1 つ目は gha-guard の誤りなので、引用符の外・ダブルクォートの中・シングルクォートの中のどこにあるかを見て書き換えるように直し、0.3.1 として出しました。2 つ目はシェルの書き換えでは直せないので、`python -c` などに渡すコードの中だと分かったときは、書き換えたうえで警告を出すようにしました。0.3.1 の `--fix` の差分と出力です。

```diff
           with open('config/config.yaml', 'r') as f:
               config = yaml.safe_load(f)
-          config['qiita']['days_back'] = int('${{ github.event.inputs.days_back }}')
-          config['qiita']['min_likes'] = int('${{ github.event.inputs.min_likes }}')
+          config['qiita']['days_back'] = int('${INPUTS_DAYS_BACK}')
+          config['qiita']['min_likes'] = int('${INPUTS_MIN_LIKES}')
           with open('config/config.yaml', 'w') as f:
               yaml.dump(config, f)
           "
+        env:
+          INPUTS_DAYS_BACK: ${{ github.event.inputs.days_back }}
+          INPUTS_MIN_LIKES: ${{ github.event.inputs.min_likes }}
```

```text
fixed GHA012 tas/.github/workflows/manual-run.yml:35 github.event.inputs.days_back -> $INPUTS_DAYS_BACK (the value is still expanded inside python code; read it from the environment there, e.g. os.environ / process.env)
```

同じ 3 つの値で、直す前、0.3.0 と 0.3.1 の `--fix` のあと、手で直したあとを比べました。

| 入れた値 | 直す前 | 0.3.0 の `--fix` | 0.3.1 の `--fix` | 手で `os.environ` に直したあと |
|---|---|---|---|---|
| `1$(echo INJECTED >&2)` | `INJECTED` が出る | 出ない。`SyntaxError` で落ちる | 出ない。`ValueError` で止まる | 出ない。`ValueError` で止まる |
| `1');print('PY-INJECTED');x=('` | `PY-INJECTED` が出る | **`PY-INJECTED` が出る** | **`PY-INJECTED` が出る**。警告は出る | 出ない。`ValueError` で止まる |
| `3` | 3 が入る | 3 が入る | 3 が入る | 3 が入る |

0.3.1 でシェルの注入はスクリプトを壊さずに止まるようになりましたが、Python のコードとしての注入は残ります。自動修正が見ているのはシェルの層だけで、その先でもう一度コードとして読まれる所までは直せません。警告が出た step は手で直します。

```diff
       - name: Update config with inputs
         if: ${{ github.event.inputs.days_back != '' || github.event.inputs.min_likes != '' }}
+        env:
+          DAYS_BACK: ${{ inputs.days_back }}
+          MIN_LIKES: ${{ inputs.min_likes }}
         run: |
           python -c "
-          import yaml
+          import os, yaml
           with open('config/config.yaml', 'r') as f:
               config = yaml.safe_load(f)
-          config['qiita']['days_back'] = int('${{ github.event.inputs.days_back }}')
-          config['qiita']['min_likes'] = int('${{ github.event.inputs.min_likes }}')
+          config['qiita']['days_back'] = int(os.environ['DAYS_BACK'])
+          config['qiita']['min_likes'] = int(os.environ['MIN_LIKES'])
           with open('config/config.yaml', 'w') as f:
               yaml.dump(config, f)
           "
```

値は Python が環境変数から読むので、どんな文字が来てもプログラムの一部にはなりません。あわせて入力の型を `string` から `number` にします。`workflow_dispatch` の入力の型は `boolean`・`choice`・`number`・`environment`・`string` から選べ、選択肢が決まっている入力は `choice` にしておくと、画面から変な値を入れにくくなります。

シークレットと入力が同じ `run:` に並んでいる所は、特に急いで直します。業務のリポジトリ A には、Slack に通知するワークフローが 7 本ありました。名前を伏せて形だけ書くと、こうです。

```yaml
- name: Notify Slack
  if: always()
  run: |
    curl -s -X POST "https://slack.com/api/chat.postMessage" \
      -H "Authorization: Bearer ${{ secrets.SLACK_BOT_TOKEN }}" \
      -H "Content-Type: application/json" \
      -d "{\"channel\": \"C0XXXXXXX\", \"text\": \"対象: ${{ inputs.site }}\"}"
```

0.3.0 の `--fix` は、ここでもダブルクォートの中に `"${INPUTS_SITE}"` を入れていました。0.3.1 では引用符を足さずに `${INPUTS_SITE}` を入れるようになり、シェルの注入は止まります。ただ、トークンは `run:` の中に残ったままで、JSON の文字列の中に値を入れている以上、入力の `"` で JSON を壊せる点も変わりません。手で次のように直しました。

```diff
       - name: Notify Slack
         if: always()
+        env:
+          SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
+          SITE: ${{ inputs.site }}
         run: |
-          curl -s -X POST "https://slack.com/api/chat.postMessage" \
-            -H "Authorization: Bearer ${{ secrets.SLACK_BOT_TOKEN }}" \
-            -H "Content-Type: application/json" \
-            -d "{\"channel\": \"C0XXXXXXX\", \"text\": \"対象: ${{ inputs.site }}\"}"
+          jq -n --arg text "対象: $SITE" '{channel: "C0XXXXXXX", text: $text}' |
+            curl -s -X POST "https://slack.com/api/chat.postMessage" \
+              -H "Authorization: Bearer $SLACK_BOT_TOKEN" \
+              -H "Content-Type: application/json" \
+              --data-binary @-
```

JSON は `jq` に組み立てさせて、入力の中の `"` や改行で壊れないようにしています。

## 直し方 2 permissions を最小にする

`permissions` を 1 つでも書くと、書かなかったものは `none` になります。ワークフローの構文のドキュメントにそう書かれています。

> If you specify the access for any of these permissions, all of those that are not specified are set to none.

ワークフローの先頭に `contents: read` を置き、書き込みが要るジョブだけジョブ単位で足します。gha-guard の `--fix` は、この `contents: read` の追加を自動でやります。Slack 通知のワークフローに当てた結果はこうでした。

```diff
         required: true
         default: "all"
+permissions:
+  contents: read

 jobs:
   register:
```

ここは機械的に入れてよい所です。ただ、業務のリポジトリ A では、37 本に書き終わってから、リポジトリの既定の権限を `read` に変えます。`git push` しているワークフローが 6 本あり、順番を逆にするとどれかが黙って落ちるので、先にワークフロー側を直します。

## 直し方 3 アクションは SHA で固定する

タグは、そのアクションの持ち主が別のコミットに付け替えられます。タグで指定していると、付け替えられた先のコードがそのまま動きます。tech-article-summarizer の場合は、今のタグが指しているコミットに固定します。

```diff
       - name: Checkout repository
-        uses: actions/checkout@v4
+        uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
+        with:
+          persist-credentials: false

       - name: Set up Python
-        uses: actions/setup-python@v5
+        uses: actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065 # v5.6.0
```

SHA は `gh api repos/actions/checkout/git/ref/tags/v4` などで、12 月 2 日時点で `v4` が指していたコミットを取りました。`v4` は `v4.4.0` と、`setup-python` の `v5` は `v5.6.0` と同じコミットを指していました。

このワークフローはあとで `git push` するので、`persist-credentials: false` を付けると push の所でトークンを渡し直す必要があります。push する step だけ `GITHUB_TOKEN` を環境変数で渡す形に変えます。

固定したあとの更新は、Dependabot か Renovate に任せます。10 月 28 日に一般提供になったワークフロー用のロックファイル `actions.lock` を使えば、タグの書き方のまま記録したコミットで動かせます。ただし zizmor のドキュメントにあるとおり、再利用ワークフローの呼び出しやコンテナイメージはロックファイルでは固定できず、別に SHA やダイジェストで固定する必要があります。ロックファイルで防げたことと素通りしたことは、[以前試した記事](https://qiita.com/Nekorock/items/56e1a736dc61a6863326)に書いています。

## 直す順番と、やってみて思ったこと

全部を一度には直せないので、次の順に進めます。

1. 入力の直埋めを env 経由にする。`--fix` に任せたあと、`python -c` や JSON のように値がもう一度コードとして読まれる所は手で直す
2. 業務のリポジトリ A の 37 本に `permissions` を書き、そのあと既定の権限を `read` にする
3. 公開リポジトリのリリース用ワークフロー 8 本に `cache: false` を足す
4. 非公開のタグ指定 204 か所を SHA にする。コンテナイメージは `container:` と `latest` の 3 か所を先に固定する
5. 非公開リポジトリにも zizmor と gha-guard を CI で回し、新しい直埋めが入ったら落とす

`pull_request_target` を使いたくなったときの決め方も、ドキュメントと Security Lab の記事から拾っておきます。

- シークレットも書き込みも要らないなら `pull_request` で足りる
- PR のコードを動かして、その結果で書き込みもしたいなら、`pull_request` で動かして artifact に結果を残し、`workflow_run` で受け取る。受け取った artifact の中身はデータとして扱う
- `pull_request_target` の中で PR の head を checkout しない。`actions/checkout` は v7 と v4.4.0 などから fork の PR の head を既定で取らなくなったが、`git fetch` や `gh pr checkout` で取る場合は止まらない

2 つの道具を並べてみて分かったのは、どちらか 1 つの結果をそのまま信じると、その道具の見方がそのまま自分たちの結論になってしまうことです。zizmor はルールが多く、リリースでのキャッシュのように自分たちでは気づかなかった指摘をくれました。その一方で、入力の書き方によって件数が増えるような癖もありました。gha-guard は自分たちで作ったものですが、コンテナイメージと `base.ref` を見落とし、自動修正には引用符の穴がありました。イメージと引用符は 0.3.1 で直しましたが、`base.ref` の見落としと、Python のコードとしての注入はまだ残っています。手で数える物差しと 2 つの道具の結果を 1 回は突き合わせ、ずれた所だけでも YAML を読むと、件数の多さに振り回されずに済みます。

12 月 2 日に GitHub が止めてくれるのは、公開リポジトリの `pull_request_target` だけです。自分たちの場合、危なかったのはその手前の `permissions` と SHA での固定で、それが非公開のリポジトリでほとんどできていませんでした。公開リポジトリは「見られるから」整えていて、非公開は「外から来ないから」放っていた、というのが正直なところです。シークレットを多く持っているのは非公開のほうなので、そちらは自分で数えて、自分で直すしかありません。

## 参考

- [pull_request_target blocked by default December 2（GitHub Changelog）](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)
- [Safer pull_request_target defaults for GitHub Actions checkout（GitHub Changelog）](https://github.blog/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout/)
- [GitHub Actions workflow lockfiles are generally available（GitHub Changelog）](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/)
- [Securely using pull_request_target（GitHub Docs）](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- [Secure use reference（GitHub Docs）](https://docs.github.com/en/actions/reference/security/secure-use)
- [Script injections（GitHub Docs）](https://docs.github.com/en/actions/concepts/security/script-injections)
- [Events that trigger workflows（GitHub Docs）](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
- [Manually running a workflow（GitHub Docs）](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
- [Workflow syntax for GitHub Actions（GitHub Docs）](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Keeping your GitHub Actions and workflows secure Part 1: Preventing pwn requests（GitHub Security Lab）](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)
- [actions/checkout v4.4.0 のリリースノート](https://github.com/actions/checkout/releases/tag/v4.4.0)
- [zizmor の監査ルール一覧](https://docs.zizmor.sh/audits/)
- [zizmor の使い方、ワークフローのロックファイルの節](https://docs.zizmor.sh/usage/#github-actions-workflow-lockfiles)
- [gha-guard](https://github.com/OTA-EITA/gha-guard)
- [そのリポジトリ、住めますか？ GitHub Actionsを「内見」する（Qiita）](https://qiita.com/hondo232/items/ceffe458b99614d59ea6)
- [GitHub Actions専用セキュリティスキャナ「zizmor」でワークフローの脆弱性を自動検知する（Qiita）](https://qiita.com/divertissement215/items/46dc02f4ae8d65291dc6)
