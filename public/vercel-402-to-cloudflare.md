---
title: 402で止まったNext.jsのサイトを36分でCloudflareに移した
tags:
  - Next.js
  - Vercel
  - cloudflare
  - 初心者
  - SRE
private: false
updated_at: '2026-12-28T23:07:07+09:00'
id: aaa4793235fd762da28c
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

12月24日の朝7時39分、運営しているサイトの全ページが `402 Payment Required` を返していました。Vercel の無料プランで、1か月に使える CDN リクエスト100万回を使い切ったのが原因です。Cloudflare Workers に移し、8時15分に全ページが開くところまで戻しました。

ただ、戻ったのはページの表示だけです。フォームの通知や時刻の表示、ファイルの保存は、そのあとに1つずつ壊れているのが見つかりました。この記事では、36分でやったこと、表示が戻ったあとに見つかった不具合、通信の回数を何が増やしていたのかを書きます。Next.js のサイトを無料プランに置いている人に向けた記事です。

![6種類のページで、対策の前と後の通信回数を比べた横棒グラフ。トップは119回から45回、お知らせ一覧は84回から21回に減った。減った分の多くはリンク先の先読み](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/vercel-402-cloudflare/requests.png)

## 止まっていたのはアカウント全体だった

最初に気づいたのは、前日に公開した動画のページが開かないことでした。25MB と 29MB の動画を載せたばかりだったので、転送量の超過を疑いました。

管理画面に出ていたのは、別の理由です。

```text
Your account has been paused
Your free team ... has used 101% of the included free tier usage
for CDN Requests (1,000,000 Requests).
```

転送量ではなく、リクエストの回数でした。動画を1本見られるより、小さなファイルを何十個も読まれるほうが、この枠には効きます。

選べる道は3つありました。

| 選択肢 | 復旧まで | 見送った理由、選んだ理由 |
|---|---|---|
| 待つ | 約30日 | その間ずっとサイトが見られない |
| Vercel Pro に上げる | すぐ | 一番早い。ただし回数が多い原因は残る |
| ほかへ移す | 未知 | 静的ファイルの配信が無料で、回数の制限もない置き場がある |

待つ場合も、勝手には戻りません。Vercel の[フェアユースのガイドライン](https://vercel.com/docs/limits/fair-use-guidelines)には、30日が過ぎても一時停止は自動で解除されないと書かれています。

もう1つ、見落としていたことがあります。[利用規約](https://vercel.com/legal/terms)では、Hobby プランを使えるのは個人の用途か、非商用の用途だけです。事業のサイトを置いてよい場所ではありませんでした。上限に当たらなくても、もっと早く有料プランに上げるか、移すべきでした。

急いで直すだけなら、Pro に上げるのが正解だと思います。今回は、サイトの多くがビルド時に作る静的なページで、Cloudflare の[静的ファイルの配信は無料で回数の制限もない](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)ため、移すほうを選びました。

## 36分の内訳

変換には [OpenNext の Cloudflare 版](https://opennext.js.org/cloudflare)を使いました。Next.js のビルド結果を、Workers で動く形に作り替える道具です。

| 時刻 | やったこと |
|---|---|
| 7:39 | 402 に気づく |
| 7:41 | 管理画面で、リクエスト数の超過だと分かる |
| 7:43 | 移すと決めて、手元でビルドを始める |
| 7:51 | 手元の Workers の環境で全部通る |
| 7:55 | アップロードが容量の上限を約3MB超えて失敗 |
| 7:58 | 仮の URL で動く |
| 8:02 | 作業中の Mac の空き容量がなくなり中断 |
| 8:15 | 本番のドメインで576ページと素材1,560個が開くのを確認 |

時間を取られたのは、変換そのものより容量でした。

### Google の API を全部入りで読み込んでいた

Workers に上げられるプログラムは、[圧縮前で64MiBまで](https://developers.cloudflare.com/workers/platform/limits/)です。最初のビルドは約68MBあり、弾かれました。

大きかったのは `googleapis` です。Google のほぼ全サービス分のコードが入っていますが、使っていたのはカレンダー、ドライブ、スプレッドシートの3つだけでした。個別のパッケージに替えると、34MBまで減りました。

```diff
- import { google } from 'googleapis'
+ import { calendar } from '@googleapis/calendar'
+ import { drive } from '@googleapis/drive'
+ import { sheets } from '@googleapis/sheets'
```

Vercel では困っていなかったので、気づく機会がありませんでした。

### DNS は消さずに向け先だけ変える

ドメインの DNS はもともと Cloudflare にありました。Vercel 向けのレコードは消さず、プロキシを有効にして、Workers のルートを本番のドメインに割り当てています。

```jsonc
"routes": [
  { "pattern": "www.example.com/*", "zone_name": "example.com" },
  { "pattern": "example.com/*", "zone_name": "example.com" }
]
```

こうすると、戻したいときはプロキシを切るだけで済みます。切り替える前に、元の値もファイルに書き出しておきました。

## 表示が戻ったあとに見つかった不具合

ここからが本題です。576ページが全部開いても、サイトは直っていませんでした。

| 見つけた時刻 | 起きていたこと | 原因 |
|---|---|---|
| 8:30 | カレンダーの連携だけ動かない | 移した鍵が途中で切れていた |
| 8:39 | 予約済みの時刻が9時間ずれる | サーバーの時計が UTC だった |
| 8:51 | 自動デプロイが失敗する | `npm ci` が通らない書き方をしていた |
| 9:06 | 問い合わせの Slack 通知が届かない | 登録した鍵を Slack が受け付けなかった |
| 13:34 | PDF をドライブに保存できない | Node.js の stream で送っていた |
| 翌日 | デプロイがたまに失敗する | 起動時間の上限に近かった |

### 改行の入った鍵が途中で切れていた

環境変数は、書き出したファイルを読んで1件ずつ登録するスクリプトで移しました。失敗したのは、JSON の形をした Google のサービスアカウントの鍵です。値の中に改行があり、1行ずつ読む作りだったため、途中までしか登録されていませんでした。

登録の処理は成功と表示されます。「49件入りました」という件数の確認では、中身が欠けていることは分かりません。鍵は、件数ではなく、その鍵を使う機能を1回動かして確かめる必要がありました。

### getHours() が9時間ずれていた

予約の空き状況を出す処理で、時刻を `getHours()` で取り出していました。この関数は、動いている場所のタイムゾーンで時刻を返します。サーバーは UTC なので、10時の予約が1時と判定されます。

日本時間だと明示する形に直しました。

```ts
const fmt = new Intl.DateTimeFormat('ja-JP', {
  timeZone: 'Asia/Tokyo',
  hour: '2-digit',
  minute: '2-digit',
  hourCycle: 'h23',
})

export function jstTime(dateTime: string): string {
  return fmt.format(new Date(dateTime))
}
```

手元の Mac は日本時間なので、開発中は正しく見えてしまいます。

### ファイルの保存だけが失敗していた

気づくのが一番遅れたのは、確定した PDF を Google ドライブに保存する処理でした。Google の公式ライブラリは、ファイルの中身を Node.js の stream で送ります。これが Workers の上では失敗していました。

中身を1つのバイト列にまとめ、標準の `fetch` で送る形に替えて直しています。画面も途中の操作も正常で、最後の「確定」を押したときにだけエラーになるため、朝の確認では見つけられませんでした。「最後まで通す確認はまだ」と記録に残していた機能です。

### 起動に1秒以上かかると、デプロイが断られる

翌日のデプロイで、次のエラーが出ました。

```text
Script startup exceeded CPU time limit [code: 10021]
```

Workers には、プログラムの読み込みを[1秒以内](https://developers.cloudflare.com/workers/platform/limits/)に終えるという上限があります。同じ版でもう一度デプロイすると通ったので、上限のすぐ近くだったのだと思います。

サイト全体が1本の25.9MBのプログラムになっていました。`wrangler.jsonc` に `"minify": true` を足すと20.4MBになり、今のところ再発していません。余裕ができただけで、ページが増えればまた近づきます。

## 1ページの通信の半分はリンクの先読みだった

復旧したあと、1ページを開くと何回の通信が起きるのかを数えました。スマホの幅で開き、下までスクロールしたときの回数です。

| ページ | 合計 | うちリンク先の先読み |
|---|---|---|
| トップ | 119 | 66 |
| お知らせ一覧 | 84 | 52 |
| 教材一覧 | 95 | 50 |
| 動画つきの記事 | 86 | 50 |
| 会社案内のトップ | 73 | 29 |
| 店舗のページ | 124 | 6 |

Next.js の `<Link>` は、リンクが[画面に入った時点で、行き先のデータを先に読みます](https://nextjs.org/docs/app/api-reference/components/link)。押したときに速く開くための仕組みです。リンクの多いページでは、読まれないページの分まで通信が増えます。

1回の表示で約100回なら、100万回は約1万回の表示で届く計算です。大きなサイトでなくても、月の途中で当たりえます。

なお、店舗のページは先読みが6回だけで、87回は日本語フォントでした。文字の範囲ごとに細かく分かれたフォントを読んでいたためです。

## 触れたときだけ先に読む

先読みを全部止めると、ページの移動が遅くなります。そこで、マウスを乗せるか、指で触れるか、キーボードで選んだときにだけ読む部品を作りました。考え方は [Next.js のガイド](https://nextjs.org/docs/app/guides/prefetching)にあるものと同じで、タッチとキーボードの操作を足しています。

```tsx
'use client'
import NextLink from 'next/link'
import { useState, type ComponentProps } from 'react'

export default function HoverPrefetchLink({
  prefetch,
  onMouseEnter,
  onTouchStart,
  onFocus,
  ...rest
}: ComponentProps<typeof NextLink>) {
  const [active, setActive] = useState(false)
  return (
    <NextLink
      {...rest}
      prefetch={prefetch ?? (active ? null : false)}
      onMouseEnter={(e) => { setActive(true); onMouseEnter?.(e) }}
      onTouchStart={(e) => { setActive(true); onTouchStart?.(e) }}
      onFocus={(e) => { setActive(true); onFocus?.(e) }}
    />
  )
}
```

`prefetch={null}` は、既定の動きに戻す指定です。Next.js のガイドは、`<Link>` を包むと先読みやアクセシビリティの面倒を自分で見ることになるので、既定で足りないときだけにするよう注意しています。

最初は `next.config.ts` の `resolveAlias` で `next/link` をまとめて差し替えようとしましたが、測り直すと回数が1回も減っていませんでした。結局、各ファイルの読み込み元を書き換えています。

本番で測り直した結果は次のとおりです。ページを開いてスクロールしただけでは、先読みは1回も起きなくなりました。

| ページ | 前 | 後 |
|---|---|---|
| トップ | 119 | 45 |
| お知らせ一覧 | 84 | 21 |
| 教材一覧 | 95 | 19 |
| 動画つきの記事 | 86 | 24 |
| 会社案内のトップ | 73 | 25 |
| 店舗のページ | 124 | 112 |

画像の読み込みは測るたびに少し変わるので、合計は目安です。

この対策を先に入れていれば、12月に止まることはなかったかもしれません。移した先でも、先読みはプログラムを通るので回数に数えられます。[有料プランは月5ドルから](https://developers.cloudflare.com/workers/platform/pricing/)で、1,000万回までが含まれます。

## 移す前に確かめること

同じことが起きたときのために、順番にまとめておきます。

1. 使っているプランで、そのサイトを置いてよいかを規約で確かめる
2. 上限のある項目を書き出し、今月どこまで使ったかを見る
3. 1ページを開いたときの通信回数を、ブラウザの開発者ツールで数える
4. DNS の今の値をファイルに残し、戻し方を決めてから切り替える
5. ページの表示とは別に、書き込みのある機能を1つずつ最後まで動かす

5番が、今回いちばん足りなかったところです。576ページが開くことは機械で確かめられましたが、壊れていたのは、鍵を使う処理、時刻を計算する処理、ファイルを書き込む処理でした。ページを何枚開いても、そこは通りません。

次に移すことがあれば、ページの一覧より先に、書き込みのある機能の一覧を作ります。
