---
layout: post
title: "iPhone Duo 対応でやったこと: 別置きの Xcode 27.1、シミュレータの開閉、内側の撮影、レイアウトの直し方"
date: 2026-12-27 00:15:00 +0900
tags: [アプリ開発]
description: 折りたたみの iPhone Duo に手持ちのアプリを対応させたときの記録です。Xcode 27.1 を今の Xcode と並べて入れる方法、シミュレータの開閉をスクリプトで切り替える方法、開いた内側の画面を撮る方法、レイアウトと UI テストで直した点をまとめます。
---

折りたたみの iPhone Duo が出てから、公開中のアプリを順に Duo 対応させています。やってみると、レイアウトよりも**シミュレータの扱いと撮影**で時間を使いました。この記事では、環境の用意から、開閉の切り替え、内側の画面の撮影、レイアウトと UI テストで直した点までをまとめます。

## 目次

- [Xcode 27.1 を今の Xcode と並べて入れる](#xcode-271-を今の-xcode-と並べて入れる)
- [画面は 2 枚あり、片方ずつしか映らない](#画面は-2-枚あり片方ずつしか映らない)
- [開閉をスクリプトで切り替える](#開閉をスクリプトで切り替える)
- [開いた内側の画面を撮る](#開いた内側の画面を撮る)
- [レイアウトで直した点](#レイアウトで直した点)
- [UI テストと接続処理で直した点](#ui-テストと接続処理で直した点)
- [まとめ](#まとめ)

## Xcode 27.1 を今の Xcode と並べて入れる

Duo のシミュレータは Xcode 27.1 以降に入っています。普段のビルドに使っている Xcode を入れ替えたくなかったので、27.1 は別の場所に置きました。

1. Apple Developer のダウンロードページから `Xcode_27.1.xip`（約 1.9GB）を取得する。
2. `xip --expand` で展開し、外付けドライブなど好きな場所に置く（展開後は約 4GB）。
3. `xcode-select` は変えず、使うときだけ環境変数 `DEVELOPER_DIR` で切り替える。

```bash
export DEVELOPER_DIR=/path/to/Xcode-27.1.app/Contents/Developer
xcodebuild -version
```

ここで 1 つ詰まりました。Duo のデバイス種別は Xcode 27.1 に入っていますが、**iOS 27.1 のランタイムは別に必要**です。27.0 のランタイムで端末を作ろうとすると `Incompatible device` になります。

```bash
xcodebuild -downloadPlatform iOS -buildVersion 27.1
```

ランタイムは約 7.9GB あり、Xcode を外付けに置いていてもシステムのドライブに入ります。空き容量を先に確かめてください。

もう 1 つ、27.1 には Simulator.app がありません。画面を出すアプリは `Contents/Applications/DeviceHub.app` に変わっています。

ビルドは SDK と端末を明示します。

```bash
xcodebuild build -scheme MyApp \
  -sdk iphonesimulator27.1 \
  -destination "id=<Duo の UDID>"
```

## 画面は 2 枚あり、片方ずつしか映らない

Duo には、閉じたときに使う外側の画面と、開いたときに使う内側の画面があります。

| 画面 | 状態 | 大きさ（px） |
|---|---|---|
| 外側 | 閉じている | 1398×2034 |
| 内側 | 開いている | 2853×2007（横向き） |

シミュレータでも**閉じている間は内側が真っ黒、開いている間は外側が消えます**。撮った画像が真っ黒だったら、まずポーズを疑ってください。

閉じた状態の外側は、画面の番号を渡すと撮れます。

```bash
xcrun simctl io <UDID> screenshot --display=1 outer.png
```

`--display=external` は返ってこなくなるので使いません。

## 開閉をスクリプトで切り替える

開閉は DeviceHub の窓の下にあるボタン（`Closed` / `Partially Open` / `Open`）で切り替えます。最初は手で押すしかないと思っていましたが、AppleScript の System Events から押せました。ボタンにはラベルが無く、`help` の文字列で見分けます。

```bash
#!/bin/bash
# 使い方: duo_pose.sh Closed | Open
osascript - "$1" <<'OSA'
on run argv
set pose to item 1 of argv
with timeout of 30 seconds
tell application "System Events" to tell process "DeviceHub"
set w to missing value
repeat with candidate in windows
if (name of candidate) contains "Duo" then set w to candidate
end repeat
if w is missing value then return "Duo の窓がありません"
set bar to UI element 4 of UI element 1 of UI element 1 of UI element 1 of UI element 1 of w
repeat with b in (buttons of bar)
try
if ((help of b) as text) is pose then
click b
return "OK " & pose
end if
end try
end repeat
return "ボタンがありません"
end tell
end timeout
end run
OSA
```

ここでハマった点が 3 つあります。

- **`entire contents of window` でボタンを探さない。** 開いた状態だと、画面に映っているアプリの中身（Web ページの要素など）までたどってしまい、何分も返ってきません。上のように場所を決め打ちにします。
- **窓が 0 個と返るときは、Mac の画面ロックを疑う。** DeviceHub が起動して前面にあっても、Mac がロックされていると System Events からは窓が見えません。モニターをつないでいない Mac では、画面を実際に出しておく必要もあります。
- **`simctl io … screenConfig power` を開閉の代わりにしない。** 内側の電源を入れても真っ黒のままで、その後は開いても黒いままになりました。シミュレータを shutdown して boot し直すと戻ります。

切り替えたあとは、外側を撮って黒一色かどうかを見れば、閉じたかどうかを確かめられます。

## 開いた内側の画面を撮る

### simctl で撮る

開いた状態では、既定の `simctl io <UDID> screenshot` が `Invalid argument` で失敗し、`--display=0` や `--display=2` は返ってきませんでした。番号の代わりに**画面の UUID** を渡すと撮れます。

```bash
xcrun simctl io <UDID> enumerate          # Display class: 0 の Port の UUID を探す
xcrun simctl io <UDID> screenshot --display=<UUID> inner.png
```

この UUID は開閉のたびに変わるので、撮る直前に調べます。

### UI テストで撮る

UI テストで撮るときは、`XCUIScreen.main` が開いていても外側を指したままです。そのまま撮ると、外側の大きさの真っ黒な画像になります。`XCUIScreen.screens` の中からいちばん大きい画面を選びます。

```swift
private var screen: XCUIScreen {
    guard ProcessInfo.processInfo.environment["DUO_INNER"] == "1" else { return XCUIScreen.main }
    return XCUIScreen.screens.max { a, b in
        let sa = a.screenshot().image.size, sb = b.screenshot().image.size
        return sa.width * sa.height < sb.width * sb.height
    } ?? XCUIScreen.main
}
```

環境変数で切り替えているのは、ほかの機種の撮影に影響させないためです。`TEST_RUNNER_` を頭に付けて渡すと、テスト側に `DUO_INNER` として届きます。

```bash
TEST_RUNNER_DUO_INNER=1 xcodebuild test -scheme MyApp \
  -sdk iphonesimulator27.1 -destination "id=<Duo の UDID>"
```

この方法で撮った画像は**横倒し**（縦長）で保存されます。Pillow で回して横長に戻します。

```python
from PIL import Image
Image.open("inner.png").rotate(-90, expand=True).save("inner_landscape.png")
```

App Store Connect に上げるときの枠とサイズは、[スクリーンショットの記事](/blog/2026/12/04/appstore-screenshot-sizes/)にまとめています。

## レイアウトで直した点

iOS 27.1 の SDK でビルドすると、開いた内側ではステータスバー（時刻や Wi‑Fi）が右端に移り、**ツールバーの項目とタブバーが右端に縦に並びます**。中身はその左側に収まります。

直した点は次のとおりです。

- **端末の種類ではなく、使える幅で切り替える。** `userInterfaceIdiom` や `horizontalSizeClass == .regular` で iPad 扱いにしていた箇所を、`GeometryReader` で測った幅に変えました。私は幅 700pt 以上で二ペインにしています。
- **縦の領域を節約する。** 内側は横向きなので、高さは約 670pt しかありません。タイトル行、広告、ツールバーを積み上げると中身が見えなくなります。広い画面では背の低い横向き用の広告サイズを使い、タイトル行は省きました。
- **下の余白の決め打ちをやめる。** `.padding(.bottom, 90)` のようにタブバーの高さを決め打ちした箇所は、タブバーが右へ移ると余白だけが残ります。セーフエリア基準に直しました。
- **広告の幅は作成時に 1 回測るだけにしない。** 開閉で幅が変わるので、`GeometryReader` の幅を `updateUIView` で受け取り、変わったらサイズを設定し直して読み込み直します。

広告については、横向き用のアダプティブサイズに広すぎる幅を渡すと読み込みに失敗することがありました（iPad 13 インチの横向き、幅 1376pt）。関数と SDK の版によって挙動が違ったので、横向きの広い画面で一度確かめてから、幅に上限を付けるかを決めるのがよいです。

## UI テストと接続処理で直した点

### 戻るボタンの探し方

既存の UI テストが Duo だけ失敗しました。戻るつもりで押したボタンが別のもので、シートごと閉じていました。ツールバーが右端の縦並びになり、`app.navigationBars.buttons.firstMatch` が戻るボタンを指さなくなったためです。識別子で探すように変えました。

```swift
let back = app.buttons["BackButton"].firstMatch
if back.exists {
    back.tap()
} else {
    app.navigationBars.buttons.firstMatch.tap()
}
```

### scenePhase が .inactive になる

チャットのアプリで、Duo を開いたとたんに接続が切れました。`scenePhase == .active` の間だけ接続を保つ作りにしていたところ、開いた状態では `.inactive` になる場面があったためです。通知を引き下ろしたときも同じです。**止めるのは `.background` になったときだけ**に変えました。

## まとめ

- Xcode 27.1 は別置きにして `DEVELOPER_DIR` で切り替える。iOS 27.1 のランタイムも要る。
- 画面は 2 枚あり、閉じていれば外側、開いていれば内側しか映らない。真っ黒ならポーズを確かめる。
- 開閉は System Events からボタンを押して切り替えられる。Mac の画面ロック中は効かない。
- 内側は、simctl なら画面の UUID、UI テストならいちばん大きい `XCUIScreen` で撮る。
- レイアウトは幅で切り替え、縦の領域を節約し、決め打ちの余白をなくす。
- 戻るボタンの探し方と `scenePhase` の扱いは、Duo で初めて表に出た不具合だった。

対応そのものは、端末の種類や画面の大きさを決め打ちしていた箇所を直す作業でした。iPad の可変ウィンドウでも同じ箇所が効くので、まとめて直すと手間が減ります。
