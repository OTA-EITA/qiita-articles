---
title: Argo CD のヘルスチェック306本中12本は status なしで落ちた
tags:
  - ArgoCD
  - kubernetes
  - OSS
  - Lua
  - SRE
private: false
updated_at: '2026-12-24T08:21:55+09:00'
id: c33922743489bfaafb70
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

Argo CD に入っている組み込みのヘルスチェック306本を、作ったばかりで `status` がまだないリソースに対して動かすと、2026年12月18日の時点で12本が Lua のエラーで落ちていました。落ちたリソースの健康状態は Unknown になり、同じアプリの中ではほかのリソースが Healthy でも、アプリ全体が Unknown に引っ張られます。

この12本のうち8本を直して PR を出し、1本はマージされ、7本はレビュー中です。同じやり方でリソースのアクションも調べ、1本を直してマージされました。Argo CD でカスタムリソースを扱っている人には「作った直後に Unknown になるのはなぜか」と「直るまでの逃げ方」が、OSS に PR を出してみたい人には「どこから手を付けたか」が持ち帰れると思います。

## 何が起きるのか

Argo CD は、Deployment などの標準のリソースは Go のコードで、カスタムリソースは `resource_customizations/<group>/<kind>/health.lua` の Lua で健康状態を判定します。この Lua の多くは `obj.status.xxx` を読んで判定します。

ところが、リソースを作った直後は、そのリソースを担当するコントローラーがまだ `status` を書いていません。`obj.status` が `nil` のまま `obj.status.xxx` を読むと、Lua は次のエラーで止まります。

```text
attempt to index a non-table object(nil) with key 'lastScheduleTime'
```

このとき Argo CD は、エラーの文をそのままメッセージにして、そのリソースを Unknown にします（`gitops-engine/pkg/health/health.go` の `GetResourceHealth`）。

```go
health, err := healthOverride.GetResourceHealth(obj)
if err != nil {
	health = &HealthStatus{
		Status:  HealthStatusUnknown,
		Message: err.Error(),
	}
	...
}
```

## アプリ全体まで Unknown になる理由

アプリの健康状態は、中のリソースのうち一番悪いものに合わせて決まります。その「悪さ」の順番は次のとおりで、Unknown は Degraded よりも後ろ、つまり一番悪い扱いです（`gitops-engine/pkg/health/health.go` の `healthOrder`）。

```go
var healthOrder = []HealthStatusCode{
	HealthStatusHealthy,
	HealthStatusSuspended,
	HealthStatusProgressing,
	HealthStatusMissing,
	HealthStatusDegraded,
	HealthStatusUnknown,
}
```

そのため、作ったばかりのカスタムリソースが1つあるだけで、ほかが全部 Healthy でもアプリは Unknown と表示されます。コントローラーが `status` を書けば判定は元に戻りますが、コントローラーが動いていない、まだ起動していないといった状況では、Unknown のまま残ります。

## 306本をまとめて試すテストがある

2026年12月18日に master に入ったコミット（#31670）で、すべてのヘルスチェックを `status` なしで動かすテスト `TestLuaHealthScriptWithoutStatus` が `util/lua/health_test.go` に入りました。各リソースのテスト用 YAML から `status` を消して Lua を動かし、エラーにならないことを確かめます。

```go
obj := getObj(t, filepath.Join(dir, resourceTest.Tests[0].InputPath))
unstructured.RemoveNestedField(obj.Object, "status")
script, _, err := vm.GetHealthScript(obj)
require.NoError(t, err)
_, err = vm.ExecuteHealthLua(obj, script)
if knownHealthScriptsFailingWithoutStatus[name] {
	assert.Error(t, err, "%s now handles a missing status; remove it from knownHealthScriptsFailingWithoutStatus", name)
	return
}
assert.NoError(t, err)
```

すでに落ちると分かっているものは `knownHealthScriptsFailingWithoutStatus` という一覧に入っていて、テストを通すために例外扱いになっています。一覧の上には「直したら一覧から外すこと、足さないこと」とコメントがあります。

この一覧がよくできていて、直したのに一覧に残したままだと、今度は `assert.Error` が失敗して「一覧から外せ」と教えてくれます。直す側から見ると、直す場所の一覧と、直したことを確かめるテストが最初からそろっていたことになります。

## 12/18 時点で落ちていた12本

一覧を空にして、12/18 のコミットでテストを流しました。

```sh
go test ./util/lua/ -run 'TestLuaHealthScriptWithoutStatus$' -count=1
```

![306本中12本が status なしで Lua エラーになったテスト結果](https://raw.githubusercontent.com/OTA-EITA/qiita-articles/main/images/argocd-health-without-status/without-status-1218.png)

12本の内訳と、2026年12月23日時点の状態です。

| リソース | 落ちたキー | 状態 |
|---|---|---|
| `apiextensions.k8s.io/CustomResourceDefinition` | `conditions` | ほかの方の PR #31854（レビュー中） |
| `apps.kruise.io/AdvancedCronJob` | `lastScheduleTime` | 自分の PR #31874（マージ済み） |
| `core.humio.com/HumioCluster` | `message` | ほかの方の PR #31855（マージ済み） |
| `lifecycle.keptn.sh` の5種類 | `status` / `overallStatus` | 自分の PR #31920（レビュー中） |
| `metrics.keptn.sh` の2種類 | `pass` / `errMsg` | 自分の PR #31920（レビュー中） |
| `postgresql.cnpg.io/Cluster` | `phaseReason` | ほかの方の PR #29055（レビュー中） |
| `rollouts.kruise.io/Rollout` | `observedGeneration` | ほかの方の PR #31647（レビュー中） |

Keptn の `KeptnAppVersion` などで落ちたキーが `status` なのは、Keptn のリソースが `status.status` という形で状態を持っているためです。

今の master では、マージ済みの2本が一覧から外れ、残りは10本です。

## 落ちていたのは status を確かめずに読む1行

12本とも、原因の形は同じでした。たとえば Kruise の AdvancedCronJob は、最初の判定でいきなり `obj.status.lastScheduleTime` を読んでいました。

```lua
if obj.status.lastScheduleTime ~= nil then
```

Keptn の KeptnTask も、1行目で `obj.status.status` を読んでいます。

```lua
local hs = {}
if obj.status.status == "Succeeded" then
    hs.status = "Healthy"
```

テスト用の YAML には、どれも `status` が入っています。`status` がない場合のテストがなかったので、これまで誰も気付かなかったのだと思います。

## 直し方は status がなければ Progressing を返すこと

`status` がないのは「コントローラーがまだ書いていない」状態なので、すでに `status` の欠けに対応している Kruise のほかのヘルスチェックに合わせて、Progressing を返すことにしました。KeptnTask は先頭に4行を足しただけです。

```lua
local hs = {}
if obj.status == nil then
    hs.status = "Progressing"
    hs.message = "Waiting for the KeptnTask status"
    return hs
end
if obj.status.status == "Succeeded" then
```

Keptn の7本は、メッセージのリソース名だけを変えて同じ形にしました。それぞれに `status` のないテスト用 YAML（`testdata/noStatus.yaml`）を足し、直す前のコードでは落ち、直した後は通ることを確かめています。

## AdvancedCronJob は一時停止中なら Suspended のまま

Kruise の AdvancedCronJob だけは、もう一段考える必要がありました。このヘルスチェックは `spec.paused: true` のときに Suspended を返す分岐を持っていて、その分岐は `status` を読む前にあります。

`status` がなければ一律で Progressing を返す、とすると、一時停止したまま作ったリソースが Suspended ではなく Progressing になってしまいます。そこで、一時停止の判定の後ろに `status` の確認を置きました。

```diff
-if obj.status.lastScheduleTime ~= nil then
+if obj.status ~= nil and obj.status.lastScheduleTime ~= nil then
   ...
 end
 ...
+-- The Kruise controller has not written a status yet, for example right after the AdvancedCronJob is created
+if obj.status == nil then
+    hs.status = "Progressing"
+    hs.message = "Waiting for the AdvancedCronJob status"
+    return hs
+end
```

テストは「`status` なし」と「`status` なしで一時停止中」の2つを足しました。

## アクションの探索も同じ形で落ちていた

ヘルスチェックのほかに、リソースごとの「アクション」（Rollout の再開や AnalysisRun の中止など、画面のメニューに出る操作）も Lua で書かれていて、`actions/discovery.lua` がどの操作を出すかを決めています。こちらには `status` なしのテストがなかったので、同じ形のテストを手元で足して試しました。

```go
obj := getObj(t, filepath.Join(dir, rt.DiscoveryTests[0].InputPath))
unstructured.RemoveNestedField(obj.Object, "status")
vm := VM{UseOpenLibs: true}
s, err := vm.GetResourceActionDiscovery(obj)
if err == nil {
	_, err = vm.ExecuteResourceActionDiscovery(obj, s)
}
```

`discovery.lua` は42本あり、そのうちテスト用 YAML のある32本で試すと、落ちたのは `argoproj.io/AnalysisRun` の1本だけでした。

```text
FAIL argoproj.io/AnalysisRun: <string>:3: attempt to index a non-table object(nil) with key 'phase'
discovery tried=32 failed=1
```

`status` がまだない AnalysisRun は終わっていないので、「中止」を押せる状態で出すように直しました（PR #31921、マージ済み）。今の master では、同じテストで落ちるものは0本です。

## issue を立てて担当になってから PR を出した

Argo CD では、PR の前に issue を立て、メンテナーに受け入れてもらう流れにしました。日時は日本時間です。

| 日時 | 出来事 |
|---|---|
| 12/18 17:49 | `status` なしのテストと既知の一覧が master に入る（#31670） |
| 12/20 13:56 | AdvancedCronJob の issue #31850 を立てる |
| 12/21 13:59 | PR #31874 を出す |
| 12/21 19:48 | Approve。同じ時間帯に HumioCluster の修正が先にマージされ、一覧の行が競合 |
| 12/21 20:58 | rebase して競合を解き、マージ |
| 12/21 23:30〜23:45 | Keptn の issue #31888 と AnalysisRun の issue #31889 を立てる |
| 12/23 0時台 | メンテナーが2件とも自分を担当にする |
| 12/23 20:43 | PR #31920（Keptn）と #31921（AnalysisRun）を出す |
| 12/23 21:04 | #31921 がマージ |

一覧の12本のうち4本は、ほかの方が直していました。CNPG と Kruise Rollout は自分が見る前から PR があり、CRD と HumioCluster は自分が最初の issue を立てたのと同じ日に PR が出ています。重ねて出さないように、issue を立てる前に PR を探し、そこには手を付けていません。HumioCluster の件のように、同じ時期に一覧の同じ場所を直すと競合も起きるので、出す前に master を取り込み直すのは毎回やっておいたほうがよさそうです。

## 直る前にできること

自分の Argo CD で、作った直後のカスタムリソースがアプリ全体を Unknown にしていて困っている場合は、公式ドキュメント（Resource Health）にある2つの方法が使えます。

1つ目は、`argocd-cm` でそのリソースのヘルスチェックを上書きすることです。キーは `resource.customizations.health.<group>_<kind>` で、たとえば KeptnTask なら次のように書けます。中身は今回の修正と同じです。

```yaml
data:
  resource.customizations.health.lifecycle.keptn.sh_KeptnTask: |
    local hs = {}
    if obj.status == nil then
      hs.status = "Progressing"
      hs.message = "Waiting for the KeptnTask status"
      return hs
    end
    if obj.status.status == "Succeeded" then
      hs.status = "Healthy"
      hs.message = "KeptnTask is healthy"
      return hs
    end
    if obj.status.status == "Failed" then
      hs.status = "Degraded"
      hs.message = "KeptnTask is degraded"
      return hs
    end
    hs.status = "Progressing"
    hs.message = "KeptnTask is progressing"
    return hs
```

2つ目は、そのリソースに `argocd.argoproj.io/ignore-healthcheck: "true"` の注釈を付けて、アプリの健康状態の計算から外すことです。手軽ですが、本当に壊れたときにも気付けなくなるので、上書きのほうがおすすめです。

## 自分の環境で確かめるには

Argo CD のリポジトリを取ってきて、次を流せば、今どのヘルスチェックが例外扱いかが分かります。

```sh
git clone https://github.com/argoproj/argo-cd.git
cd argo-cd
grep -A12 'knownHealthScriptsFailingWithoutStatus = map' util/lua/health_test.go
```

自分のクラスタで使っているカスタムリソースが一覧に入っていたら、上の上書きを検討する目安になります。`argocd-cm` で独自のヘルスチェックを書いている場合も、`obj.status` を読む前に `nil` を確かめているかは見ておくとよいと思います。

## やってみて思ったこと

最初の issue を立ててからマージされるまで、約1日半でした。直したのは数行で、テストの追加のほうが行数は多いくらいです。それでも、作ったばかりのリソースでアプリ全体が Unknown になる、という利用者から見て分かりやすい問題が消えます。

小さく済んだのは、メンテナーが「既知の失敗」をテストの一覧として残してくれていたからです。直す場所がはっきりしていて、直したら一覧から外すだけで、テストが正しさを確かめてくれます。自分のリポジトリでも、すぐに直せない既知の問題は、黙って skip するのではなく「直したら外す一覧」としてテストに残すようにしたいと思いました。
