---
layout: post
title: "Go の中で Linux を動かす go-linux を、Mac と iPhone で試した — PostgreSQL まで動いた記録（Windows の補足つき）"
date: 2026-12-12 07:00:00 +0900
tags: [アプリ開発, Go]
description: Go のプロセスの中で本物の Linux カーネルを動かすライブラリ go-linux を、Mac mini と iPhone 16 Pro で試しました。ファイルと通信の閉じ方、速さ、Docker なしで PostgreSQL と Web サーバーを立てた結果、iOS で動かすために必要だった設定、使いどころとライセンスの注意点をまとめます。補足として、Windows で直接動かした結果も載せています。
---

[go-linux](https://github.com/goccy/go-linux) は、Go のプロセスの中で本物の Linux カーネル（arm64 をエミュレート）を動かすライブラリです。root も Docker も KVM も cgo も要らず、`go build` した 1 本のプログラムの中に Linux が入ります。

面白そうだったので、Mac mini（Apple M4）で一通り試し、最後は iPhone 16 Pro の中で PostgreSQL と Web サーバーまで動かしました。この記事はその記録です。補足として、開発版で対応が始まった Windows でも、WSL2 なしで直接動かしました。数字はすべて手元で実際に測ったものです。

<div class="shot-row">
  <figure><img src="/assets/images/blog/go-linux-iphone/01.jpg" alt="アプリの画面。上部に起動の4段階と Linux aarch64、PostgreSQL 17.12 の表示、下にメモの一覧" loading="lazy"><figcaption>メモは Linux の中の PostgreSQL に保存</figcaption></figure>
  <figure><img src="/assets/images/blog/go-linux-iphone/02.jpg" alt="アプリのターミナル画面。uname -a と ps の結果に postgres のプロセスが並ぶ" loading="lazy"><figcaption>ps で postgres のプロセスが見える</figcaption></figure>
</div>

## 目次

- [go-linux とは](#go-linux-とは)
- [Mac で動かす](#mac-で動かす)
- [ファイルと通信は本当に閉じているか](#ファイルと通信は本当に閉じているか)
- [Docker なしで PostgreSQL と Web サーバーを立てる](#docker-なしで-postgresql-と-web-サーバーを立てる)
- [iPhone で動かす](#iphone-で動かす)
- [補足: Windows でも直接動かした](#補足-windows-でも直接動かした)
- [使いどころと、向かないこと](#使いどころと向かないこと)
- [ライセンスの注意](#ライセンスの注意)
- [まとめ](#まとめ)
- [参考](#参考)

## go-linux とは

README の説明を短くまとめると、次のようなものです。

| 項目 | 内容 |
| --- | --- |
| 動かし方 | ライブラリとして Go のプロセスの中で動く |
| ホストに要るもの | プログラムだけ（cgo・root・デーモン・KVM 不要） |
| 対応ホスト | macOS・Linux（Windows は一部対応、2026-12-11 時点では main ブランチのみ） |
| ゲストの CPU | arm64 をエミュレート |
| イメージ | OCI イメージ（linux/arm64）をそのまま使える |
| 外とのつながり | `Config` で許可したフォルダ・通信先だけ。初期設定では何もない |

Linux カーネルを WebAssembly 経由で Go のコードに変換したもの（linuxwasm2go）を中に持っていて、それが Go のプロセスの中で動きます。引き換えに、計算は遅くなります。

## Mac で動かす

試した環境は macOS 27.2、Apple M4、Go 1.27.5、go-linux v0.1.1 です。最小のコードは次のとおりです。

```go
vm, err := linux.New(linux.Config{})
if err != nil {
	log.Fatal(err)
}
defer vm.Close()
res, err := vm.Exec(ctx, "sh", "-c", "uname -a")
fmt.Print(res.Stdout)
```

結果はこうなりました。

```text
Linux unkernel 7.3.8+ #a9be400c86b1 Sun Dec  6 00:19:17 UTC 2026 aarch64 Linux
```

Mac で直接 `uname -sm` を実行すると `Darwin arm64` ですが、Go のプロセスの中に入るだけで `Linux aarch64` に変わります。`whoami` は `root` でしたが、ホスト側は一般ユーザーのままです。

速さは次のとおりです。

| 測ったもの | 結果 |
| --- | --- |
| `linux.New` から最初のコマンドが終わるまで | 67〜90ms |
| 2 回目以降の簡単なコマンド（`whoami` など） | 1〜2ms |
| シェルで 10 万回ループ（ゲスト） | 8.26s |
| 同じループ（ホストの sh） | 0.28s |

起動は速いのですが、計算はホストの約 30 倍遅くなります。`Config` で JIT を有効にすると（arm64 の macOS と Linux のみ）、シェルのループは 4.9 秒まで縮みました。

## ファイルと通信は本当に閉じているか

go-linux の売りは、初期設定でゲストが外に何も触れないことです。実際に試しました。

### 初期設定

- `wget http://example.com` は `bad address` で失敗。ネットワークの口は `lo`（127.0.0.1）だけ
- `/Users` も `/home` もなく、`mount` の結果にホストのフォルダは出てこない

### フォルダを1つだけ見せる

`linux.OpenHostDir` でホストの作業フォルダを `/work` につなぎ、その外に置いたファイルを読もうとしました。

| ゲストで試したこと | 結果 |
| --- | --- |
| `cat /work/../secret.txt` | `No such file or directory` |
| ホストで作った `../secret.txt` への相対リンク | `No such file or directory` |
| ホストで作った絶対パスのリンク | `No such file or directory` |
| ゲストで `ln -s / /work/root-link` して中を見る | ゲスト自身の `/` が見えた |
| 読み取り専用にしたフォルダへの書き込み | `Read-only file system` |

外には出られませんでした。ただし、ゲストが作った `root-link -> /` は、ホスト側にも本物のシンボリックリンクとして残ります。ホストのツールがたどるとホストの `/` に行くので、作業フォルダを後でホストで扱うときは注意が要ります。

### 通信先を1つだけ許可する

```go
Network: linux.NetworkConfig{
	Allow: []*lnet.AllowPolicy{lnet.Allow("example.com").Port(80)},
},
```

| 接続先 | 結果 |
| --- | --- |
| `http://example.com` | 取得できた |
| `example.org`、`www.google.com` | 名前解決の時点で `bad address` |
| `example.com` の 443 番 | 失敗（ポートを絞ったとおり） |
| `1.1.1.1`、家の LAN のルーター | `Connection refused` |

許可を Go のコードで 1 行ずつ書ける作りなので、AI エージェントにスクリプトを試させるサンドボックスに向いていそうだと感じました。

## Docker なしで PostgreSQL と Web サーバーを立てる

go-linux は Docker Hub の OCI イメージをそのまま動かせます。`postgres:17-alpine` を中で動かし、ホストの Go の Web サーバー（`net/http`）からつなぎました。PostgreSQL を立ち上げる部分だけを抜き出すと、十数行です。

```go
image, _ := oci.Pull(ctx, "postgres:17-alpine", oci.Options{})
dir, _ := linux.OpenHostDir("./pgdata")
vm, _ := linux.New(linux.Config{
	Image:   image,
	Mounts:  []linux.Mount{{Path: "/var/lib/postgresql/data", FS: dir}},
	Process: linux.ProcessConfig{Env: []string{"POSTGRES_PASSWORD=pw"}, User: "1000"},
	Limits:  linux.Limits{MemoryBytes: 1 << 30},
})
vm.Entrypoint().Start(ctx)
vm.WaitFor(ctx, "tcp", "127.0.0.1:5432")
port, _ := vm.Publish("tcp", "127.0.0.1:0", "127.0.0.1:5432")
db, _ := sql.Open("pgx", "postgres://postgres:pw@"+port.Addr().String()+"/postgres?sslmode=disable")
```

（記事では短くするためにエラー処理を省いています。）

Mac mini での結果です。

| 測ったもの | 結果 |
| --- | --- |
| イメージの取得（初回） | 5.3s |
| PostgreSQL の起動（initdb 込み） | 10.5s |
| 起動から Web の受付開始まで | 16.2s |
| メモの追加（POST を 1 件ずつ 200 回） | 1 件 0.9ms |
| 全件取得（203 行を 200 回） | 1 回 2ms |

計算は遅くても、軽いクエリは数 ms で返ります。遅さが目立つのは起動時の initdb くらいでした。

### データを残すときにハマった点

データの置き場をホストのフォルダにすると、そのままでは起動しませんでした。

```text
chmod: /var/lib/postgresql/data: Operation not permitted
initdb: error: could not access directory "/var/lib/postgresql/data": Permission denied
```

go-linux のマウントは、ゲストから見るとすべてのファイルが uid 1000 の持ち物になり、`chown` も効きません。一方、PostgreSQL の公式イメージは postgres ユーザー（uid 70）で動きます。そこで、上のコードのように `ProcessConfig.User: "1000"` で PostgreSQL 自体を uid 1000 で動かすと、持ち主がそろって起動しました。プログラムを終えて起動し直しても、データは残っていました。

もう 1 つ、PostgreSQL を止めずにマシンを閉じると、次の起動で `database system was not properly shut down` と出て自動修復が走ります。閉じる前に `pg_ctl stop` を実行しておくと、きれいに止まります。

## iPhone で動かす

Go は iOS 向けにもビルドできるので、iPhone でも試しました。`GOOS=ios` と Xcode の SDK で静的ライブラリ（c-archive）にし、SwiftUI のアプリから呼び出します。コードの修正は要りませんでした。

### そのままでは起動しない

最初は `linux.New` が次のエラーで失敗しました。

```text
reserving linear memory: cannot allocate memory
```

go-linux は、ゲストのメモリ用に 4GiB 以上のアドレス空間を一度に予約します（実際のメモリではなく、番地の枠だけ）。ゲストの外へのアクセスを確実に止めるための仕組みです。iOS アプリは通常、この大きさの予約が許されていません。

次の 2 つの entitlement を付けると、改造なしで動きました。App ID にも同じ capability が要ります。

```xml
<key>com.apple.developer.kernel.extended-virtual-addressing</key>
<true/>
<key>com.apple.developer.kernel.increased-memory-limit</key>
<true/>
```

もう 1 つ、アプリが前面にないと iOS に一時停止されるので、時間のかかる処理は画面をつけたまま動かす必要があります。

### iPhone 16 Pro での結果

| 測ったもの | iPhone 16 Pro | Mac mini (M4) |
| --- | --- | --- |
| `linux.New` | 2〜5ms | 59〜116ms |
| シェルで 10 万回ループ | 13.95s | 8.26s |
| Python で 100 万回ループ | 6.96s | 4.04s |
| PostgreSQL の起動（初回、initdb 込み） | 17.1s | 10.5s |
| PostgreSQL の起動（2 回目、データあり） | 0.29s | 0.17s |
| メモの追加 1 件 | 1.4ms（データをメモリに置いたとき）／7ms（ストレージに置いたとき） | 0.9ms |

iPhone では Mac の 1.5〜2 倍ほど遅いものの、1GB のゲストメモリも確保でき、PostgreSQL 17.12 がそのまま動きました。データをアプリの Documents に置くと、アプリを閉じても残ります。2 回目からは、起動から Web の受付開始まで約 3 秒です。

### 動いているのが見えるアプリ

確認用に、次の画面を持つアプリを作りました（冒頭の画像。画面はシミュレータで撮影したものです）。

- **上部**: 起動の 4 段階（イメージ → Linux → Postgres → Web）と所要時間、稼働時間
- **メモ**: Linux の中の PostgreSQL に保存。操作のたびに応答時間を表示
- **ターミナル**: Linux の中でコマンドを実行（`ps`・`free`・`psql` など）
- **ログ**: PostgreSQL のログ

iPad や広い画面では、メモとターミナルを左右に並べます。アプリを裏に回すと PostgreSQL を止め、前面に戻ると起動し直します。

<div class="shot-row">
  <figure class="wide"><img src="/assets/images/blog/go-linux-iphone/03.jpg" alt="iPad の画面。左にメモ、右にターミナルで uname と ps の結果" loading="lazy"><figcaption>iPad では左右に並べる</figcaption></figure>
</div>

ターミナルで `ps` を打つと、iPhone の中で `postgres: checkpointer` や `walwriter` が並んで動いているのが見えます。いちばん「本当に動いている」と実感できた瞬間でした。

### メモアプリを作るなら普通に作るほうが短い

誤解のないように書いておくと、メモを保存するだけなら、go-linux を使うとかえって手数が増えます。今回のアプリは Go と Swift を合わせて約 1,000 行です。メモ機能に関わる部分だけでも約 350 行あります。iOS 標準の SwiftData を使えば、数十行で同じことができます。

go-linux で手数が減るのは、「すでにある Linux 用のソフト（PostgreSQL や Python、コマンドラインツール）を作り直さずに動かしたいとき」です。

## 補足: Windows でも直接動かした

README の対応表では、Windows は「一部対応」です。v0.1.1 には入っておらず、2026-12-11 以降の main ブランチにあります（`go get github.com/goccy/go-linux@main`）。そこで、WSL2 を使わずに Windows で直接、Mac と同じコードを動かしました。

試した環境は次のとおりです。

| 項目 | 内容 |
| --- | --- |
| OS | Windows 11 Pro（amd64） |
| CPU | Intel Core i5-8350U（第 8 世代のノート PC 向け） |
| メモリ | 16GB |
| Go | 1.27.5 |
| go-linux | v0.1.2-0.20261211081608-702a9ccccbb3（main） |

### 動いたもの

`uname -a` は Mac とまったく同じ `Linux unkernel 7.3.8+ ... aarch64 Linux` を返しました。`whoami` が `root` になるのも、初期設定でネットワークに出られないのも同じです。ファイルと通信の閉じ方も、Mac とほぼ同じ結果でした。

- 作業フォルダの外の `secret.txt` は、`..` でもリンク経由でも読めない
- `example.com` の 80 番だけを許可すると、それ以外の名前・ポート・IP にはつながらない
- 読み取り専用のフォルダは `Read-only file system`

PostgreSQL も、データをメモリ上に置く形なら `PostgreSQL 17.12 on aarch64-unknown-linux-musl` が起動し、Web サーバー経由の読み書きも通りました。

### 速さ

| 測ったもの | Windows（i5-8350U） | Mac mini（M4） |
| --- | --- | --- |
| `linux.New` から最初のコマンドが終わるまで | 166〜170ms | 67〜90ms |
| シェルで 10 万回ループ | 46.5s | 8.26s |
| 同じループ（ホスト側） | 0.27s（PowerShell） | 0.28s（sh） |
| Python で 100 万回ループ | 31.9s | 4.04s |
| PostgreSQL の起動（initdb 込み） | 1 分 33.7s | 10.5s |
| メモの追加 1 件 | 4.9ms | 0.9ms |
| 全件取得（203 行） | 17.7ms | 2ms |

ゲストの中の処理は、Mac の 5〜9 倍の時間がかかりました。ただし、CPU は 2017 年のノート PC 向けと 2024 年の M4 で世代がかなり違うので、この差がすべて Windows のせいとは言えません。README によると、Windows では JIT も使えません。`JIT: true` を指定してもエラーにはなりませんでしたが、速さは変わりませんでした。

PostgreSQL は initdb に 1 分半かかったので、起動待ちの時間を長くする必要がありました（90 秒では足りませんでした）。

### 動かなかったもの: データをホストのフォルダに置く

Mac では uid 1000 で動かして解決した「データをホストのフォルダに残す」使い方は、Windows では失敗しました。理由が違います。

```text
running bootstrap script ... FATAL:  data directory "/var/lib/postgresql/data/pgdata" has invalid permissions
DETAIL:  Permissions should be u=rwx (0700) or u=rwx,g=rx (0750).
```

Windows のフォルダは Linux の権限を持たないので、ゲストからはいつも `0777`（誰でも読み書きできる）に見えます。PostgreSQL は、権限が緩すぎるデータフォルダでは起動しません。uid を合わせても、サブフォルダにしても同じでした。Windows では、データはメモリ上に置くことになります。README にあるスナップショット（動いているマシンを保存して再開する機能）が回避策になりそうですが、まだ試していません。

### Windows で気をつけること

README には、Windows と Mac・Linux の違いとして次の点が挙げられています。

- ゲストのメモリを守る仕組みがない（Go のヒープに置かれる）。隔離の壁として頼らない
- マシンのメモリは、作った時点で確保される
- ホストのフォルダは `0777` に見える
- JIT なし

ほかに、手元で次の 2 点に気づきました。

- ホストのフォルダに置いたシンボリックリンクのうち、絶対パスのものは `No such file or directory` ではなく `Invalid argument` になりました（どちらにしても外のファイルは読めません）。
- ゲストが作ったシンボリックリンクがホストに残るのは、Mac と同じでした。

まとめると、Windows でも WSL2 なしで、`uname` から PostgreSQL の起動まで動きます。一方で、遅さと、データをホストに残せない点、メモリ保護がない点から、今のところは試す・遊ぶ用途向けだと感じました。

## 使いどころと、向かないこと

試してみて、向いていると感じたのは次の場面です。

- **AI エージェントのサンドボックス**: 作業フォルダと通信先を絞って、エージェントが書いたスクリプトを試させる
- **Go のテストで本物の DB を使う**: Docker Desktop なしで、テストのたびに PostgreSQL や Redis を立てて捨てる
- **Linux 用のツールを Mac や iPhone で手軽に動かす**: Alpine や BusyBox の環境でスクリプトを確かめる

逆に、向かないのは次の場面です。

- 本番のサーバーや、重い計算・ビルド（ホストの数十倍遅い）
- 普通のアプリの機能（ネイティブで作るほうが短く、速い）
- App Store で配るアプリ（次のライセンスの問題があります）

## ライセンスの注意

go-linux 本体は MIT ライセンスです。ただし、中に入っている Linux カーネルと BusyBox は GPL-2.0-only で、go-linux でビルドしたプログラムには必ず含まれます。README には次のように書かれています。

- 自分で動かすだけなら問題ない。サーバーやバックエンドで使う場合も義務は生じない
- バイナリを人に配るときは、GPL-2.0 の条件（完全なソースコードの提供など）がかかり、リンクされたほかの部分も縛られる可能性がある

iOS アプリとして配る場合、ソースの公開が必要になる見込みが高く、App Store の規約と GPL の相性の問題もあります。今回の iPhone のアプリは、自分の端末に開発ビルドで入れて試すだけにしています。

## まとめ

- go-linux を使うと、Go のプロセスの中で本物の Linux が数十 ms で起動し、Docker なしで PostgreSQL まで動く
- ファイルも通信も、許可したものにしか触れない。初期設定では何もできない
- 計算はホストの約 30 倍遅い。軽いクエリなら気にならない
- iOS でも、アドレス空間を広げる entitlement を付ければ改造なしで動く
- Windows でも開発版（main）なら WSL2 なしで動く。ただし遅く、データをホストのフォルダに残せず、メモリ保護もない
- 配布するときは GPL に注意。自分の環境で動かす分には自由

Go のコードの中に `uname` で `Linux aarch64` と返す環境があるのは、やはり不思議な感覚でした。まずはエージェントのサンドボックスとして、手元で使ってみるつもりです。

## 参考

- [goccy/go-linux（GitHub）](https://github.com/goccy/go-linux) — go-linux のリポジトリ。README に、対応する OS、`Config` の各項目、速さの目安、Windows での制限（Requirements）、ライセンス（License）がまとまっています。この記事では v0.1.1（Mac・iPhone）と、2026-12-11 時点の main（Windows）を使いました。
