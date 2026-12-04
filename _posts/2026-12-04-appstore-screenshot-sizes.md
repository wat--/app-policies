---
layout: post
title: "App Store のスクリーンショット: 枠ごとのサイズと、どのシミュレータで撮るか、UI テストで自動撮影する手順"
date: 2026-12-04 21:00:00 +0900
tags: [アプリ開発]
description: App Store Connect のスクリーンショット枠は「6.5 インチ」などの呼び名と実際の機種が一致しません。リサイズ不要で撮れるシミュレータの選び方と、simctl・UI テスト・xcresulttool で撮影を自動化する手順、写真ピッカーや iPad のタブでハマった点をまとめます。
---

iOS アプリを提出するたびに、App Store Connect（以下 ASC）のスクリーンショットを用意します。私は何本かアプリを出すうちに、**撮る機種を決め打ちし、撮影は UI テストに任せる**形に落ち着きました。この記事では、枠ごとのサイズ、どのシミュレータで撮るか、自動撮影の手順、途中でハマった点をまとめます。

## 目次

- [枠の名前と実際のサイズは一致しない](#枠の名前と実際のサイズは一致しない)
- [どのシミュレータで撮るか](#どのシミュレータで撮るか)
- [撮影の流れ](#撮影の流れ)
- [UI テストでスクリーンショットを撮る](#ui-テストでスクリーンショットを撮る)
- [xcresult から画像を取り出す](#xcresult-から画像を取り出す)
- [UI テストでハマった点](#ui-テストでハマった点)
- [iPad 用は縮小する](#ipad-用は縮小する)
- [iPhone Duo のスクリーンショット](#iphone-duo-のスクリーンショット)
- [まとめ](#まとめ)

## 枠の名前と実際のサイズは一致しない

ASC のスクリーンショット欄には「6.5 インチディスプレイ」「13 インチディスプレイ」のような枠があります。最初に戸惑ったのは、**枠の呼び名と、その画面サイズの実機が一致しない**ことでした。

たとえば「6.5 インチ」枠は、物理 6.5 インチの機種（iPhone XS Max など）の解像度 1242×2688 だけでなく、物理 6.7 インチの機種（iPhone 13 Pro Max / 14 Plus）の 1284×2778 も受け付けます。名前だけ見て「6.5 インチの機種を探さないと」と考える必要はありません。

私が使っている枠と、受け付けるサイズは次のとおりです。

| ASC の枠 | 受け付けるサイズ（px） |
|---|---|
| 6.5 インチディスプレイ | 1242×2688 または 1284×2778 |
| 6.9 インチディスプレイ | 1320×2868 |
| 13 インチディスプレイ（iPad） | 2048×2732 |

6.9 インチ枠は、アプリの設定によっては求められず、6.5 インチ枠だけで済むことがあります。

## どのシミュレータで撮るか

リサイズするとアスペクト比がわずかに変わり、画面が歪みます。そこで、**ネイティブ解像度が受付サイズとちょうど一致する機種**を選ぶのが基本方針です。

| ASC の枠 | 撮るシミュレータ | ネイティブ解像度 | 加工 |
|---|---|---|---|
| 6.5 インチ | iPhone 14 Plus | 1284×2778 | 不要 |
| 6.9 インチ | iPhone 16 / 17 Pro Max | 1320×2868 | 不要 |
| 13 インチ（iPad） | iPad Pro 13-inch | 2064×2752 | 2048×2732 へ縮小 |

ポイントは次の 2 つです。

- **6.5 インチ枠は iPhone 14 Plus で撮る**。ネイティブが 1284×2778 なので、そのまま上げられます。歪みもありません。
- **iPhone 14 Pro Max は使わない**。名前からは 6.5〜6.7 インチ枠向けに見えますが、解像度が 1290×2796 で、どの枠の受付サイズとも一致しません。結局リサイズが必要になります。

iPad だけは受付サイズと一致する現行のシミュレータがないため、iPad Pro 13-inch（2064×2752）で撮ってから縮小しています。縮小の方法は後述します。

## 撮影の流れ

全体の流れは次の 5 段階です。

1. シミュレータを初期化して起動し、テスト用の画像を写真ライブラリに入れる
2. UI テストで画面を遷移させ、`XCTAttachment` でスクリーンショットを残す
3. `xcresulttool` で、テスト結果（xcresult）から画像を書き出す
4. 必要なら ASC の受付サイズへリサイズする
5. プロジェクトの `Screenshots/` ディレクトリに保存する

手で撮ると、機種ごと・画面ごとに同じ操作を何度も繰り返すことになります。UI テストにしておけば、画面を直したあとに撮り直すのもコマンド 1 本で済みます。

最初の段階はシミュレータの準備です。前回の状態が残っていると画面が毎回変わるので、消してから起動します。写真を扱うアプリでは、`simctl addmedia` でテスト用の画像を入れておきます。

```bash
xcrun simctl shutdown "iPhone 14 Plus"
xcrun simctl erase "iPhone 14 Plus"
xcrun simctl boot "iPhone 14 Plus"
xcrun simctl addmedia "iPhone 14 Plus" flower.jpg
```

花の写真を判定するアプリでは、ここで花の画像を入れています。なお、`addmedia` は NSException を表示して異常終了することがありますが、私の環境では**それでも写真は追加されていることが多い**です。続く UI テストが写真を選べて通れば問題ないと判断しています。

## UI テストでスクリーンショットを撮る

UI テストのターゲットに、撮影専用のテストクラスを 1 つ作ります。画面を開くたびに `app.screenshot()` を `XCTAttachment` にして、名前を付けて残します。

```swift
import XCTest

final class ScreenshotUITests: XCTestCase {
    override func setUpWithError() throws {
        continueAfterFailure = false
    }

    func testTakeScreenshots() throws {
        let app = XCUIApplication()
        app.launchArguments += ["-seedDemo", "-hideAds"]
        app.launch()
        sleep(2)
        attach(app, name: "01_list")

        app.cells.firstMatch.tap()
        sleep(2)
        attach(app, name: "02_detail")
        // 以下、撮りたい画面の数だけ続ける
    }

    private func attach(_ app: XCUIApplication, name: String) {
        let shot = app.screenshot()
        let attachment = XCTAttachment(screenshot: shot)
        attachment.name = name
        attachment.lifetime = .keepAlways
        add(attachment)
    }
}
```

工夫しているのは次の点です。

- **起動引数でデモデータと広告を切り替える**。`-seedDemo` でデモ用のデータを入れ、`-hideAds` で広告バナーを消して起動します。アプリ側でこの引数を見て分岐させます。
- **`lifetime = .keepAlways` を付ける**。付けないと、テストが成功したときに添付が残らないことがあります。
- **名前に番号を付ける**（`01_list` など）。ASC に並べる順番と合わせておくと、あとで並べ替えずに済みます。
- **シミュレータで動かない機能はモックにする**。花の判定アプリでは、シミュレータで画像認識の処理が動かないため、起動引数で固定の判定結果を表示させています。環境変数を変えて再起動し、確信度が低いときの表示も同じテストで撮っています。

## xcresult から画像を取り出す

テストを実行すると、添付は結果バンドル（`.xcresult`）の中に入ります。`xcresulttool` の `export attachments` で、まとめて書き出せます。

```bash
xcrun xcresulttool export attachments \
  --path Result.xcresult \
  --output-path ./exported
```

書き出したファイルの名前は識別用の文字列になっていて、どれがどの画面かは分かりません。一緒に出力される `manifest.json` の `suggestedHumanReadableName` に、テストで付けた名前が入っています。これを見て名前を付け直します。

```python
import json, shutil, pathlib

out = pathlib.Path("exported")
dest = pathlib.Path("Screenshots/iphone65")
dest.mkdir(parents=True, exist_ok=True)

for test in json.loads((out / "manifest.json").read_text()):
    for a in test.get("attachments", []):
        shutil.copy(out / a["exportedFileName"],
                    dest / a["suggestedHumanReadableName"])
```

これで `Screenshots/` の下に、機種ごとの画像が名前付きでそろいます。

## UI テストでハマった点

### 写真ピッカーのサムネイルがタップできない

写真を選ぶ画面（システムの写真ピッカー）は、アプリとは別のプロセスで描画されています。そのため、サムネイルの `isHittable` が当てになりません。存在はしているのに「タップできない」と判定されます。

私は、サムネイルの識別子 `PXGGridLayout-Info` で要素を特定し、`coordinate(withNormalizedOffset:)` で要素の中央の座標をタップしています。画面の絶対座標を決め打ちするより、端末やピッカーの表示形式が変わっても安定します。

```swift
let photoThumbnail = app.descendants(matching: .image)
    .matching(NSPredicate(format: "identifier == %@", "PXGGridLayout-Info"))
    .firstMatch
XCTAssertTrue(photoThumbnail.waitForExistence(timeout: 10))
photoThumbnail.coordinate(withNormalizedOffset: CGVector(dx: 0.5, dy: 0.5)).tap()
```

### 「写真へのプライベートアクセス」のバナー

ピッカーの上部に「写真へのプライベートアクセス」の説明バナーが出ることがあります。これがサムネイルの 1 行目に重なり、タップを邪魔します。ラベルが「閉じる」のボタンを探して、先に閉じています。

```swift
let closeBanner = app.descendants(matching: .button)
    .matching(NSPredicate(format: "label == %@", "閉じる"))
    .firstMatch
if closeBanner.waitForExistence(timeout: 2) {
    closeBanner.tap()
}
```

### iPad ではタブバーが見つからない

iPhone では `app.tabBars.buttons["設定"]` でタブを押せますが、iPad では `TabView` が画面下部のタブバー以外の形で描画されます。同じ書き方では要素が見つかりません。タブバーで見つからなければ、`app.buttons["タブ名"].firstMatch` で探すようにしています。

```swift
private func tapTab(_ app: XCUIApplication, _ name: String) {
    let tabButton = app.tabBars.buttons[name]
    if tabButton.exists && tabButton.isHittable {
        tabButton.tap()
    } else {
        app.buttons[name].firstMatch.tap()
    }
}
```

1 本のテストを iPhone と iPad の両方で通すために、この関数は最初から入れておくのがおすすめです。

## iPad 用は縮小する

iPad Pro 13-inch で撮った 2064×2752 の画像を、13 インチ枠の 2048×2732 に縮小します。私は Pillow の `LANCZOS` を使っています。

```python
from PIL import Image
import pathlib

for p in pathlib.Path("Screenshots/ipad13").glob("*.png"):
    img = Image.open(p)
    img.resize((2048, 2732), Image.LANCZOS).save(p)
```

Python を使わない場合は、macOS 標準の `sips` でも縮小できます（引数は高さ、幅の順です）。

```bash
sips -z 2732 2048 Screenshots/ipad13/*.png
```

2064×2752 と 2048×2732 は縦横比がわずかに違うので、厳密には少し歪みます。iPad 用だけは許容し、iPhone 用はリサイズしない機種で撮る、という使い分けです。縮小したあとは、文字が潰れていないかを必ず目で確認しています。

## iPhone Duo のスクリーンショット

Apple が公開している iPhone Duo（折りたたみの iPhone）向けの情報では、Duo 用のスクリーンショットを提出できます。サイズは画面ごとに分かれています。

| 画面 | 縦向き（px） | 横向き（px） |
|---|---|---|
| 外側 | 1398×2034 | 2034×1398 |
| 内側 | 2007×2853 | 2853×2007 |

2027 年 4 月以降、iOS 27.1 SDK 以降でビルドするアプリは提出が必須になります。

Duo のシミュレータは、撮るディスプレイを指定する必要があります。私が試した範囲では、`simctl io` の既定は内側、`--display=1` で外側が撮れました。

```bash
# 内側（既定）
xcrun simctl io booted screenshot inner.png
# 外側
xcrun simctl io booted screenshot --display=1 outer.png
```

注意点として、**折りたたんでいる間は内側が真っ黒になり、開いている間は外側が消えます**。撮りたい画面に合わせてポーズを切り替えてから撮ります。ポーズの切り替えはシミュレータの GUI からしかできず、スクリプトだけでは自動化しきれませんでした。また、`--display=external` を指定すると応答が返ってこなくなったので使っていません。

## まとめ

- ASC の枠の呼び名と、実機の画面サイズは一致しない。受付サイズの数字で考える。
- 6.5 インチ枠は **iPhone 14 Plus**（1284×2778）で撮ればリサイズ不要。iPhone 14 Pro Max（1290×2796）はどの枠とも合わないので使わない。
- iPad の 13 インチ枠は iPad Pro 13-inch で撮り、2048×2732 へ縮小する。
- 撮影は `simctl` で初期化 → UI テストと `XCTAttachment` → `xcresulttool export attachments` と `manifest.json` で名前を復元、の流れで自動化できる。
- 写真ピッカーは `PXGGridLayout-Info` を座標タップ、プライベートアクセスのバナーは「閉じる」で閉じる、iPad のタブは `app.buttons` で探す。

一度この形にしてしまえば、画面を直すたびに全機種のスクリーンショットを撮り直す手間がほぼなくなります。これから提出の準備をする方の参考になればうれしいです。
