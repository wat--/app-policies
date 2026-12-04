---
layout: post
title: "モニターのない Mac mini で、iPad を Sidecar の画面として自動でつなぐ — 最後の 1 枚になると切れる問題をダミー画面で回避した話"
date: 2026-12-04 22:00:00 +0900
tags: [アプリ開発]
description: モニターをつながずに使っている Mac mini で、iPad を Sidecar の画面にしようとすると、つないだ直後に macOS が自分で切断してしまいます。仮想ディスプレイ（ダミー画面）を 1 枚置いてから iPad につなぎ、ダミーを Sidecar のミラーにすることで回避しました。仕組みと、実装ではまった点をまとめます。
---

モニターをつながずに置いている Mac mini で、iPad を Sidecar の画面として使えるようにしました。ところが、モニターが 1 枚もない状態で Sidecar をつなぐと、macOS が自分で接続を切ってしまいます。

結論から書くと、**仮想ディスプレイ（ダミー画面）を 1 枚置いてから iPad につなぎ、ダミーを Sidecar のミラーにする**ことで、モニターなしでも iPad を画面として使えるようになりました。この一連の手順を自動で行う小さな常駐ツールを自分用に作ったので、その仕組みと、作る途中ではまった点を紹介します。

なお、このツールは macOS の非公開 API を使っています。macOS の更新で動かなくなるかもしれないこと、App Store では配布できないことを、先にお断りしておきます（[注意点](#注意点)で詳しく書きます）。

## 目次

- [やりたかったこと](#やりたかったこと)
- [Sidecar の前提は同じ Apple Account](#sidecar-の前提は同じ-apple-account)
- [モニターなしだと Sidecar が自分で切れる](#モニターなしだと-sidecar-が自分で切れる)
- [仕組み — ダミー画面を挟んで iPad につなぐ](#仕組み--ダミー画面を挟んで-ipad-につなぐ)
- [はまった点](#はまった点)
- [ダミーを置きっぱなしにしない理由](#ダミーを置きっぱなしにしない理由)
- [LaunchAgent で常駐させる](#launchagent-で常駐させる)
- [注意点](#注意点)
- [まとめ](#まとめ)

## やりたかったこと

私の Mac mini にはふだんモニターをつないでいません。別の場所から Chrome リモート デスクトップでつないで使っています（縦置きモニターから使うときの工夫は「[縦置きモニターから Mac mini にリモート接続すると画面が小さい](/blog/2026/11/19/mac-display-rotate-toggle/)」に書きました）。

それとは別に、Mac mini のそばで作業するときは、手元の iPad を画面代わりにしたいと考えました。macOS には iPad を Mac の画面として使える純正の機能「Sidecar」があります。iPad の画面を Mac に送る仕組みを自作することも考えましたが、まずは純正の Sidecar で済ませることにしました。

## Sidecar の前提は同じ Apple Account

最初の壁は Sidecar の条件でした。Sidecar は **Mac と iPad が同じ Apple Account でサインインしていること**が必須です。私の環境では iPad と Mac で別の Apple Account を使っていたため、iPad が Sidecar の接続先として出てきませんでした。

そこで、Mac 側のサインインを iPad と同じ Apple Account にそろえました。これで iPad を Sidecar の拡張ディスプレイとしてつなげることを確認できました。

ただし Apple Account を切り替えると、それまでのアカウントにひもづいていたものに影響が出ます。私の場合は、Xcode に登録していた開発用のアカウントがサインアウトされていて、入れ直す必要がありました。また、元のアカウントでつながっていた iPhone との連係（iPhone ミラーリングやユニバーサルクリップボードなど）は使えなくなります。切り替える前に、何がそのアカウントに依存しているかを確かめておくと安心です。

## モニターなしだと Sidecar が自分で切れる

本題はここからです。モニターを外した状態で Sidecar をつなぐと、iPad に画面が一瞬出たあと、すぐに切れてしまいました。何度つなぎ直しても同じです。

システムのログを見ると、切断の直前に次のような記録が残っていました（macOS 27.2）。

```text
The Sidecar virtual display is the last online display
Close Session NSCocoaErrorDomain 3072
```

つまり、**Sidecar の画面が「最後の 1 枚のオンラインディスプレイ」になると、macOS が自分でセッションを閉じる**ようです。物理モニターが 1 枚もない Mac では、Sidecar をつないだ瞬間にこの条件に当てはまってしまいます。そのため、単につなぎ直すだけでは解決しません。

ちなみに、モニターのない Mac でも、macOS は仮の画面を 1 枚用意しています。ただ、ログを見る限り、この仮の画面があっても Sidecar の画面が最後の 1 枚とみなされて切られていました。

## 仕組み — ダミー画面を挟んで iPad につなぐ

Sidecar が最後の 1 枚になるのが問題なら、もう 1 枚画面を用意すればよいはずです。CoreGraphics には `CGVirtualDisplay` という、ソフトウェアだけで仮想ディスプレイを作るクラスがあります（非公開 API です。画面を増やす市販ツールなどでも使われています）。これでダミーの画面を作ってから Sidecar をつなぐことにしました。

流れは次の 4 段階です。

| 段階 | やること | 使う API |
|---|---|---|
| 1 | ダミー画面を 1 枚作る | `CGVirtualDisplay`（非公開） |
| 2 | iPad に Sidecar で接続する | `SidecarCore` の `SidecarDisplayManager`（非公開） |
| 3 | ダミー画面を Sidecar 画面のミラーにする | `CGConfigureDisplayMirrorOfDisplay` |
| 4 | Sidecar 画面の解像度を本来の Retina 表示に戻す | `CGDisplaySetDisplayMode` |

3 番目のミラー化は、デスクトップを iPad の 1 枚だけに見せるためです。ダミーは誰も見ない画面なので、iPad と同じ内容を映させておきます。

ダミー画面を作る部分はこのくらいの量です。`CGVirtualDisplay` は非公開なので、クラスの宣言をヘッダーに書き、ブリッジングヘッダーとして読み込んでいます。

```swift
let descriptor = CGVirtualDisplayDescriptor()
descriptor.queue = DispatchQueue.main
descriptor.name = "Keeper Display"
descriptor.maxPixelsWide = 4096
descriptor.maxPixelsHigh = 4096
descriptor.sizeInMillimeters = CGSize(width: 160, height: 100)
descriptor.vendorID = 0x5343   // 自分のダミーだと見分けるための値
descriptor.productID = 1
descriptor.serialNum = 1

let display = CGVirtualDisplay(descriptor: descriptor)
let settings = CGVirtualDisplaySettings()
settings.hiDPI = 0
settings.modes = [CGVirtualDisplayMode(width: 1280, height: 800, refreshRate: 60)]
display?.apply(settings)
```

作った `CGVirtualDisplay` のオブジェクトを保持している間だけ画面が存在し、手放すと消えます。

Sidecar への接続は、非公開フレームワーク `SidecarCore` を実行時に読み込み、`SidecarDisplayManager` の `connectToDevice:completion:` を呼んでいます。

```swift
dlopen("/System/Library/PrivateFrameworks/SidecarCore.framework/SidecarCore", RTLD_LAZY)
let managerClass = NSClassFromString("SidecarDisplayManager") as! NSObject.Type
let manager = managerClass.perform(Selector(("sharedManager")))!.takeUnretainedValue() as! NSObject
// devices で接続先の一覧、connectedDevices で接続中の一覧が取れる
```

画面の種類は、ディスプレイの vendor 番号で見分けています。自分の環境で調べた値は次のとおりです。

| 画面 | vendor |
|---|---|
| モニターがないときに macOS が用意する仮の画面 | `unkn`（0x756e6b6e） |
| Sidecar の画面 | `aapl`（0x6161706c） |
| 自分で作ったダミー画面 | 0x5343（作るときに指定した値） |

この 3 種類以外の画面を「物理モニター」として数え、物理モニターが 0 枚かどうかでダミーが必要かを判断しています。

## はまった点

仕組み自体は単純ですが、実際に動かすまでに 3 つの罠がありました。

### RunLoop では画面変更の通知が来ない

ディスプレイの追加・削除を知るには `CGDisplayRegisterReconfigurationCallback` でコールバックを登録します。コマンドラインツールなので最初は `RunLoop.main.run()` で待っていたのですが、これではコールバックが一度も呼ばれませんでした。

`NSApplication` のイベントループで回すと届くようになりました。Dock にアイコンを出さないよう、activation policy は `.prohibited` にしています。

```swift
CGDisplayRegisterReconfigurationCallback({ display, flags, _ in
    // 画面の追加を検知したときの処理
}, nil)

let app = NSApplication.shared
app.setActivationPolicy(.prohibited)
app.run()   // RunLoop.main.run() ではコールバックが届かなかった
```

### Sidecar の画面は約 30ms で閉じられる

モニターなしで手動で Sidecar をつないだときは、その「一瞬現れた」ことを合図にダミーを置いてつなぎ直すようにしました。ところが、Sidecar の画面は現れてから約 30ms で閉じられてしまい、コールバックの中で vendor を読んでも `aapl` と判定できないことがありました。

そこで判定を逆にして、**「macOS の仮の画面でも、自分のダミーでもない画面が追加された」**ことを Sidecar の出現とみなすことにしました。モニターなしの状態で新しく現れる画面はほかにないので、これで十分に検知できています。

### ミラーにすると 1024×768 に落ちる

いちばん時間がかかったのが解像度です。ダミーを Sidecar のミラーにすると、2 つの画面に共通する解像度が選ばれるため、iPad の表示が 1024×768 に落ちてしまいました。

いくつか試して、次の手順に落ち着きました。

1. ダミーに、Sidecar 画面と同じ 902×589 の HiDPI モードを **1 回だけ**適用する（毎回適用し直すと、Sidecar 側の解像度の指定が元に戻ってしまう）
2. その後でミラー化する（ミラー化と解像度の指定を同時に行うと、共通の低い解像度に落とされる）
3. **6 秒以上空けてから、別のプロセスから** `CGDisplaySetDisplayMode` で Sidecar 画面を本来の Retina 解像度に戻す

3 番目が特に分かりにくいところでした。常駐しているプロセスの中から `CGDisplaySetDisplayMode` を呼ぶと、成功が返ってくるのに表示は変わりませんでした。2 秒間隔で連続して設定しても同じです。解像度の切り替えは反映に数秒かかり、その途中で設定し直すと最初からやり直しになるようです。そこで、間隔を空けたうえで、同じ実行ファイルを解像度設定だけのサブコマンドで起動し直して設定するようにしたところ、反映されました。

```swift
// 常駐プロセスからは反映されなかったので、自分自身を別プロセスで起動して設定する
let task = Process()
task.executableURL = URL(fileURLWithPath: CommandLine.arguments[0])
task.arguments = ["set-native"]   // 中で CGDisplaySetDisplayMode を呼ぶだけ
try? task.run()
task.waitUntilExit()
```

なぜ別プロセスなら反映されるのかまでは突き止められていません。結果として、モニターなしで手動接続 → 自動でつなぎ直し → Retina 解像度で表示、という流れが私の環境で動くことを確かめています。

## ダミーを置きっぱなしにしない理由

最初は、モニターがない間はずっとダミー画面を置いておく作りにしていました。ところがこうすると、macOS が用意する仮の画面（1920×1080、回転も可能）が消えてしまいます。

この Mac mini はふだんリモートデスクトップで使っていて、[前回の記事](/blog/2026/11/19/mac-display-rotate-toggle/)で紹介した回転の切り替えもその仮の画面に対して行っています。ダミーが居座ると、回転できる画面がなくなってしまいました。

そこで、**ダミーは Sidecar の接続を試みている間と、接続している間だけ置く**ように変えました。モニターがないというだけでは自動で接続しません。手動で Sidecar をつないだとき（または物理モニターを抜いた直後に Sidecar が切れたとき）だけ、ダミーを置いてつなぎ直します。

また、利用者が自分で Sidecar を切断した場合は、自動でつなぎ直さないようにしています。勝手につながり続けると、iPad を別の用途に使いたいときに困るためです。iPad がロック中などで接続に失敗が続くときは、試す間隔を 8 秒から倍々に広げ、最大 5 分にしています。

## LaunchAgent で常駐させる

ツールは `status`（画面と Sidecar の状態を表示）、`connect`、`disconnect`、`watch`（常駐して監視）のサブコマンドを持つコマンドラインツールにしました。ビルドは `swiftc` 1 回で済みます。

```bash
swiftc -O -import-objc-header CGVirtualDisplay.h sidecar-auto.swift -o sidecar-auto
```

ログイン時に `watch` を起動するよう、LaunchAgent に登録しています。画面を扱うので、`LimitLoadToSessionType` を `Aqua`（ログインしている GUI セッション）にしておきます。

```xml
<key>Label</key>
<string>com.tailstudio.sidecar-auto</string>
<key>ProgramArguments</key>
<array>
    <string>/path/to/sidecar-auto</string>
    <string>watch</string>
</array>
<key>RunAtLoad</key>
<true/>
<key>KeepAlive</key>
<true/>
<key>LimitLoadToSessionType</key>
<string>Aqua</string>
```

`/path/to/sidecar-auto` はビルドした実行ファイルの場所に置き換えてください。`watch` は 2 秒ごとに画面の状態を確かめ、必要なときだけダミーを作って接続を試みます。

## 注意点

このツールを自分で作る場合、次の点に注意してください。

- **非公開 API を使っています。** `CGVirtualDisplay` も `SidecarCore` も Apple が公開していない API です。宣言は自分で書いたもので、引数や動きが将来も同じとは限りません。
- **macOS の更新で動かなくなる可能性があります。** 今回の「最後の 1 枚になると切れる」動きも、私が確認したのは macOS 27.2 です。更新のたびに動作を確かめる必要があります。
- **App Store では配布できません。** 非公開 API を使うアプリは審査を通りません。あくまで自分の Mac で使う道具です。
- **Sidecar には同じ Apple Account が必要です。** Mac 側のアカウントを切り替えると、ほかの機能やアプリのサインインに影響が出ることがあります。

## まとめ

- Sidecar を使うには、Mac と iPad を同じ Apple Account にそろえる必要がある
- macOS 27.2 では、Sidecar の画面が最後の 1 枚になると macOS が自分で切断する。モニターのない Mac ではつないだ瞬間にこの状態になる
- `CGVirtualDisplay` でダミー画面を作ってから接続し、ダミーを Sidecar のミラーにすると、モニターなしでも iPad を画面として使える
- 画面変更の通知は `NSApplication` のイベントループで受ける。Sidecar の出現は vendor ではなく「知らない画面の追加」で検知する。解像度は、ダミーを合わせてからミラー化し、時間を空けて別プロセスから戻す
- ダミーは必要な間だけ置く。置きっぱなしにすると macOS 標準の仮の画面が消え、回転などができなくなる

モニターのない Mac mini でも、iPad を画面としてつなげるようになりました。同じように「モニターなしの Mac で Sidecar が切れる」と困っている方の参考になればうれしいです。
