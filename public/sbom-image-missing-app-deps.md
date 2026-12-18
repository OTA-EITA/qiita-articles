---
title: 自作イメージに付けた SBOM に、アプリの依存が1つも載っていなかった
tags:
  - Security
  - Docker
  - SBOM
  - npm
  - trivy
private: false
updated_at: '2026-12-18T10:56:27+09:00'
id: 3c83c624f596b58fbcd3
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
GitHub Actions でコンテナイメージに SBOM を付けて公開していましたが、中身を開いたらアプリが使っている hono も zod も載っていませんでした。載っていたのは Debian のパッケージと Node.js だけで、この SBOM を Trivy に渡すと「0 件」ではなく「検査していない」という結果になります。lockfile から作り直すと今度は `npm sbom` が依存を 1 つ落とし、別のツールでやっと 4 件そろいました。そろった SBOM で検査すると、公開中の版に勧告が 7 件出ました。

`sbom: true` を付けて安心している人、マルチステージビルドで最後のステージにバンドル済みの 1 ファイルだけを置いている人に読んでほしい記事です。どこで抜けるのか、どう確かめるのか、何で作り直すのかを、実際に動かした結果で書きます。

## 何をしていたか

対象は自作の [alert-router](https://github.com/OTA-EITA/alert-router) です。Alertmanager の webhook を受けて、ラベルで Slack のチャンネルに振り分ける小さなサービスで、TypeScript と Hono で書いています。

本番の依存は 4 つです。

```json:package.json
"dependencies": {
  "@hono/node-server": "^2.1.5",
  "hono": "^4.13.13",
  "yaml": "^2.9.1",
  "zod": "^4.6.7"
}
```

タグを打つと release.yml が `docker/build-push-action` でイメージを作って GHCR に push します。そのとき SBOM と provenance を付けています。

```yaml:.github/workflows/release.yml（抜粋）
      - uses: docker/build-push-action@10e90e3645eae34f1e60eeb005ba3a3d33f178e8 # v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          # Attach an SBOM and build provenance to the image.
          sbom: true
          provenance: mode=max
```

この設定で 0.1.1 を 2026-10-24 にリリースしていました。SBOM を付けたことで「依存の一覧は出している」と思い込み、中身は一度も開いていませんでした。

## SBOM を取り出して数えた

GHCR からは curl だけで取り出せます。イメージの index に、プラットフォームごとの attestation-manifest がぶら下がっていて、その中の in-toto のレイヤーが SBOM です。

```bash
TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:ota-eita/alert-router:pull" \
  | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')

# index を取り、attestation-manifest の digest を探す
curl -s -H "Authorization: Bearer $TOKEN" \
  -H 'Accept: application/vnd.oci.image.index.v1+json' \
  https://ghcr.io/v2/ota-eita/alert-router/manifests/0.1.1 > idx.json
```

index の `annotations` に `vnd.docker.reference.type: attestation-manifest` が付いたものが 2 つ（amd64 用と arm64 用）ありました。その manifest のレイヤーのうち、`in-toto.io/predicate-type` が `https://spdx.dev/Document` のものを blob として取ると、SBOM の入った in-toto の文書が返ります。

中身は SPDX-2.3 で、作ったツールは syft と BuildKit でした。

```text
Organization: Anchore, Inc
Tool: syft-v1.51.0
Tool: buildkit-v0.33.1
```

パッケージは amd64・arm64 とも 16 件でした。

```text
base-files, ca-certificates, gcc-14-base, libc6, libgcc-s1, libgomp1,
libssl3t64, libstdc++6, libzstd1, media-types, netbase, node,
sbom, tzdata, tzdata-legacy, zlib1g
```

Debian のパッケージが 14 件、`pkg:generic/node@24.22.1` が 1 件、残りの 1 件は SBOM 自身です。hono・@hono/node-server・zod・yaml は 1 件もありません。

![イメージに付いた SBOM のパッケージ名を一覧にし、hono・zod・yaml を grep しても見つからない様子](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/sbom-image-missing-app-deps/sbom-contents.png)

## 載らなかった理由は Dockerfile にあった

Dockerfile は 2 段です。build ステージで `npm ci` してから esbuild で `dist/server.js` の 1 ファイルにまとめ、実行ステージの distroless にはその 1 ファイルだけをコピーしています。

```dockerfile:Dockerfile（抜粋）
FROM --platform=$BUILDPLATFORM node:24-slim@sha256:... AS build
WORKDIR /src
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY tsconfig.json build.mjs ./
COPY src ./src
RUN npm run build

FROM gcr.io/distroless/nodejs24-debian13:nonroot@sha256:...
COPY --from=build /src/dist/server.js /app/server.js
```

```mermaid
flowchart LR
  subgraph build["build ステージ（スキャンされない）"]
    L["package-lock.json"] --> N["node_modules<br>hono / zod / yaml ..."]
    N --> B["esbuild"]
    B --> S["dist/server.js"]
  end
  subgraph run["実行ステージ（SBOM の対象）"]
    D["distroless<br>Debian パッケージ 14 件 + node"]
    S2["/app/server.js"]
  end
  S -- "COPY 1 ファイルだけ" --> S2
  run --> SB["SBOM 16 件<br>アプリの依存 0 件"]
```

最終イメージには `node_modules` も `package-lock.json` もありません。hono のコードは server.js の中に溶けているので、ファイルを見て依存を探す syft からは見えません。

Docker のドキュメントにも、BuildKit は既定では最終ステージしかスキャンしないと書かれています。

> By default, BuildKit only scans the final stage of an image.
> （[Docker Docs: SBOM attestations](https://docs.docker.com/build/metadata/attestations/sbom/)）

イメージを小さくするためにやったことが、そのまま SBOM から依存を消していました。

## この SBOM で検査すると「検査していない」になる

SBOM があれば、あとから脆弱性を検査できるはずです。取り出した SBOM（arm64）を Trivy 0.77.0 に渡しました。

```bash
trivy sbom spdx-0.1.1.spdx.json
```

```text
INFO  Detected SBOM format  format="spdx-json"
INFO  Detected OS  family="none" version=""
WARN  Unsupported os  family="none"
INFO  Number of language-specific files  num=0
WARN  [report] Supported files for scanner(s) not found.  scanners=[vuln]

┌────────┬──────┬─────────────────┐
│ Target │ Type │ Vulnerabilities │
├────────┼──────┼─────────────────┤
│   -    │  -   │        -        │
└────────┴──────┴─────────────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)
```

アプリの依存が載っていないだけでなく、Debian のパッケージも検査されていません。OS を判定できず（`family="none"`）、凡例のとおり `-` は「Not scanned」です。

ここは見落としやすいと感じました。CI で件数だけを見ていると、「0 件」も「検査していない」も同じに見えます。

## lockfile から作り直したら、今度は yaml が抜けた

イメージからは見えないので、lockfile から作ることにしました。まず npm に付いている `npm sbom` を使いました（npm 11.19.1、0.1.1 のタグの lockfile）。

```bash
npm sbom --sbom-format cyclonedx --omit dev --package-lock-only
```

```text
['@hono/node-server@2.1.5', 'hono@4.13.13', 'zod@4.6.7']
```

3 件で、yaml がありません。`npm ls` では 4 件とも出ます。

```bash
npm ls --omit dev
```

```text
alert-router@0.1.1
├── @hono/node-server@2.1.5
├── hono@4.13.13
├── yaml@2.9.1
└── zod@4.6.7
```

`--package-lock-only` を外して `npm ci` のあとに実行しても、SPDX 形式にしても、3 件のままでした。`--omit dev` を外すと 213 件になり、devDependencies まで全部入ります。

## 原因は npm の既知のバグだった

yaml が何に巻き込まれたのかを調べると、devDependencies の vite 8.3.4 が yaml を optional な peer として持っていました。

```bash
npm view vite@8.3.4 peerDependenciesMeta.yaml --json
```

```json
{
  "optional": true
}
```

最小の package.json で確かめました。どれも `--package-lock-only` です。

| 作った package.json | `npm sbom --omit dev` | `npm ls --omit dev` |
|---|---|---|
| dependencies に yaml、devDependencies に vite | 0 件 | yaml あり |
| dependencies に yaml だけ | yaml | yaml あり |
| dependencies に yaml、devDependencies に vitest | 0 件 | yaml あり |

開発用のツールが同じパッケージを peer として持っているだけで、本番の依存が SBOM から消えます。npm には [npm/cli#7909「[BUG] SBOM omit dev too greedy」](https://github.com/npm/cli/issues/7909)（2024-11-14 作成、2026-12-16 時点で open）が出ていて、コメントには `npm ls` では起きないこと、peer や optional がなくても起きる例があることが書かれています。

## cyclonedx-npm なら 4 件そろった

CycloneDX が出している npm 用のツールを使いました。@cyclonedx/cyclonedx-npm 7.0.1 を `--ignore-scripts` を付けて入れています。

```bash
npm ci --ignore-scripts
cyclonedx-npm --omit dev --output-format JSON
```

```text
['@hono/node-server@2.1.5', 'hono@4.13.13', 'yaml@2.9.1', 'zod@4.6.7']
```

`npm ls` と同じ 4 件で、yaml も入りました。

## そろった SBOM で検査すると 7 件出た

この SBOM を Trivy に渡しました。

```bash
trivy sbom cdx-prod.json
```

| パッケージ | 版 | 深刻度 | 直った版 |
|---|---|---|---|
| @hono/node-server | 2.1.5 | MEDIUM | 2.1.6 |
| @hono/node-server | 2.1.5 | MEDIUM | 2.1.6 |
| hono | 4.13.13 | MEDIUM | 4.13.16 |
| hono | 4.13.13 | MEDIUM | 4.13.16 |
| hono | 4.13.13 | MEDIUM | 4.13.16 |
| hono | 4.13.13 | MEDIUM | 4.13.16 |
| hono | 4.13.13 | LOW | 4.13.16 |

OSV の API（`api.osv.dev/v1/querybatch`）に purl で問い合わせても、同じ 7 件の GitHub Security Advisory が返りました。7 件とも公表は 2026-11-12 で、0.1.1 を出した 10-24 の時点では知られていなかったものです。出したあとに見つかる脆弱性を拾うのが SBOM の役目なので、まさにその場面で役に立っていませんでした。

![イメージに付いた SBOM は Not scanned、lockfile から作った SBOM は 7 件という Trivy の結果](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/sbom-image-missing-app-deps/trivy-compare.png)

## 自分のサービスに当たるかを確かめた

件数が出たら、次は当たるかどうかです。alert-router のソースを見ると、勧告にある csrf・validator・mount・css・WebSocket の機能は使っていません。bearerAuth は `/webhook` のルートに直接付けていて、ワイルドカードの `app.use` ではありません。ルートは `/healthz`・`/metrics`・`/webhook` の完全一致だけです。

そのため 7 件とも当たりにくいと見ています。ただ、当たるかどうかを考えられたのは SBOM を作り直したあとです。元の SBOM のままなら、検査の結果に出てこないので考えるきっかけもありませんでした。

## 依存は上げたが、SBOM はまだ見えない

main ではすでに `@hono/node-server` 2.1.6 以上・hono 4.13.16 以上に上げていたので、2026-12-15 に 0.1.2 をリリースしました。

ただ、0.1.2 のイメージに付いた SBOM も 16 件で、hono も zod も yaml もありません。依存を上げても、イメージの SBOM からは上がったことが見えないままです。SBOM の作り方は別に直す必要があります。

## 3 つの作り方を比べる

| 作り方 | 件数 | アプリの依存 | Trivy の結果（0.1.1） |
|---|---|---|---|
| `sbom: true`（BuildKit + syft、最終ステージ） | 16 件 | 0 / 4 | 検査していない |
| `npm sbom --omit dev` | 3 件 | 3 / 4（yaml なし） | 7 件 |
| `cyclonedx-npm --omit dev` | 4 件 | 4 / 4 | 7 件 |

今回は yaml に勧告がなかったので、`npm sbom` でも 7 件は出ています。抜けたのがたまたま勧告のないパッケージだっただけで、抜け方としては同じ問題です。

## 確かめていないこと

- Dockerfile に `ARG BUILDKIT_SBOM_SCAN_STAGE=true` を置くと build ステージもスキャンされると Docker のドキュメントにあります。build ステージには `node_modules` があるので依存は載るはずですが、devDependencies まで入ると思われます。手元では動かしていません。
- Trivy 以外（grype など）に同じ SBOM を渡したときの結果は見ていません。

## やること

- 付けている SBOM を一度開いて、本番の依存の名前で grep する。イメージの SBOM なら上の curl で取り出せる
- バンドルしてから最終ステージにコピーしているなら、イメージの SBOM にアプリの依存は載らないと考える
- アプリの依存の SBOM は lockfile から作る。npm なら今は `npm sbom --omit dev` の結果を `npm ls --omit dev` と突き合わせ、合わなければ cyclonedx-npm を使う
- 検査の結果は件数だけでなく「何を検査したか」を見る。Trivy なら `Not scanned` の行と `Detected OS` のログ
- SBOM の検査は出したあとも続ける。今回の 7 件はリリースから 19 日後に公表されたもの

`sbom: true` の 1 行で「出している」と思っていたのが、一番の落とし穴でした。付けるだけでなく、中身を開いて自分の依存が載っているかを見るところまでが作業だと考えを改めました。
