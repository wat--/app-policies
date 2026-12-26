---
layout: post
title: "Swift で日付が西暦 4044 年になった — 端末が和暦のときの Calendar.current の落とし穴と直し方"
date: 2026-12-27 00:00:00 +0900
tags: [アプリ開発]
description: iPhone の暦を「和暦」にしている端末では、Calendar.current に西暦の年を渡すと令和 2026 年、つまり西暦 4044 年の日付ができます。日記アプリで実際に起きた不具合をもとに、原因、直し方、DateFormatter や和暦の文字列の扱い、テストの方法をまとめます。
---

日記アプリで、取り込んだ日記の見出しが「4044年10月」になりました。シミュレータでは再現せず、自分の iPhone でだけ起きます。原因は、iPhone の暦の設定を「和暦」にしていたことでした。この記事では、何が起きていたかと、どう直したかをまとめます。

## 目次

- [症状](#症状)
- [原因: Calendar.current は端末の暦に従う](#原因-calendarcurrent-は端末の暦に従う)
- [直し方: 組み立てと取り出しは西暦に固定する](#直し方-組み立てと取り出しは西暦に固定する)
- [DateFormatter にも同じ問題がある](#dateformatter-にも同じ問題がある)
- [和暦で書かれた日付も読めるようにする](#和暦で書かれた日付も読めるようにする)
- [表示は端末の設定に任せる](#表示は端末の設定に任せる)
- [テストの方法](#テストの方法)
- [まとめ](#まとめ)

## 症状

- テキストから取り込んだ日記が、2026 年ではなく「4044 年 10 月」に入る。
- 曜日もずれる。
- シミュレータと、ほかの人の端末では起きない。

差は 2018 年でした。4044 − 2026 = 2018 で、令和元年が 2019 年であることに気づけば、原因に見当がつきます。

## 原因: Calendar.current は端末の暦に従う

iPhone の「設定 → 一般 → 言語と地域 → 暦法」は、西暦・和暦・タイ仏暦から選べます。和暦にしている端末では、`Calendar.current` が和暦のカレンダー（`.japanese`）になります。

問題のコードは次の形でした。

```swift
var comps = DateComponents()
comps.year = 2026
comps.month = 10
comps.day = 12
let date = Calendar.current.date(from: comps)
```

和暦のカレンダーでは、`year` は**現在の元号での年**として扱われます。元号を指定していないので、2026 は「令和 2026 年」と解釈され、西暦では 2018 + 2026 = 4044 年になります。

取り出す側も同じです。

```swift
let year = Calendar.current.component(.year, from: Date())
// 西暦の端末では 2026、和暦の端末では 8（令和 8 年）
```

この `year` を使ってファイル名を作ったり、サーバーに送ったり、「今年は何年か」を比べたりしていると、和暦の端末でだけ壊れます。タイ仏暦の端末では 543 年ずれます。

## 直し方: 組み立てと取り出しは西暦に固定する

**データとして日付を組み立てる・分解する処理は、西暦のカレンダーに固定します。**

```swift
enum Cal {
    /// データ処理用。端末の暦に関係なく西暦で計算する。
    static let gregorian: Calendar = {
        var cal = Calendar(identifier: .gregorian)
        cal.timeZone = .current
        cal.locale = Locale(identifier: "ja_JP")
        return cal
    }()
}

var comps = DateComponents()
comps.year = 2026
comps.month = 10
comps.day = 12
let date = Cal.gregorian.date(from: comps)   // 2026-10-12
```

直す対象は `Calendar.current` を使っている箇所すべてです。私は次のように分けて見直しました。

| 使い方 | 例 | 対応 |
|---|---|---|
| 年月日から日付を作る | `date(from:)` | 西暦に固定する |
| 年・月を数値で取り出す | `component(.year, from:)` | 西暦に固定する |
| 月ごとにまとめる見出しのキー | `dateComponents([.year, .month], from:)` | 西暦に固定する |
| 日数の差、同じ日かの判定 | `isDate(_:inSameDayAs:)`、`dateComponents([.day], from:to:)` | どちらでも結果は同じだが、そろえた |
| 画面に見せる日付の文字列 | `Text(date, format: .dateTime…)` | 端末の設定のまま |

日数の差や「同じ日か」の判定は、暦が違っても 1 日の区切りは同じなので壊れません。ただ、1 つのアプリの中で混ぜると見落としやすいので、データ処理はすべて固定のカレンダーに寄せました。

## DateFormatter にも同じ問題がある

`DateFormatter` に `dateFormat` で書式を渡す場合も、端末の暦の影響を受けます。

```swift
let f = DateFormatter()
f.dateFormat = "yyyy-MM-dd"
f.string(from: Date())   // 和暦の端末では "0008-12-26" のような文字列になる
```

ファイル名、サーバーとのやり取り、保存するキーなど、機械が読む文字列を作るときは、ロケールを `en_US_POSIX` に固定します。

```swift
let f = DateFormatter()
f.locale = Locale(identifier: "en_US_POSIX")
f.calendar = Calendar(identifier: .gregorian)
f.dateFormat = "yyyy-MM-dd"
```

ISO 8601 の形式でよければ、`ISO8601DateFormatter` や `Date.ISO8601FormatStyle` を使うと、端末の設定に左右されません。

## 和暦で書かれた日付も読めるようにする

日記のテキストを取り込む機能では、逆向きの対応も入れました。和暦を使っている人は、本文にも「令和8年10月12日」と書くことがあるためです。

```swift
/// 「令和8年」「平成30年」などを西暦の年に直す。西暦ならそのまま返す。
func gregorianYear(era: String?, year: Int) -> Int {
    switch era {
    case "令和": return 2018 + year
    case "平成": return 1988 + year
    case "昭和": return 1925 + year
    default:     return year
    }
}
```

「令和元年」のように数字でない書き方もあるので、「元」は 1 として読みます。年が省かれた「10月12日」は、取り込む時点の西暦の年で補います。このときの「今年」も、固定のカレンダーから取ります。

## 表示は端末の設定に任せる

画面に出す日付まで西暦に固定する必要はありません。和暦にしている人は、和暦で見たいからそう設定しています。

```swift
Text(entry.date, format: .dateTime.year().month().day())
// 西暦の端末: 2026年10月12日 ／ 和暦の端末: 令和8年10月12日
```

分ける基準は「人が読むか、機械が読むか」です。人が読む文字列は端末の設定に任せ、機械が読む値と計算は西暦に固定します。

1 つだけ注意があります。月ごとの見出しを、表示用の文字列でまとめていると、暦を切り替えたときに同じ月が別の見出しに分かれます。まとめるキーは西暦の年月（`2026-10` など）にして、見出しの文字列は表示のときに作ります。

## テストの方法

シミュレータでも再現できます。

- **設定アプリで変える**: 設定 → 一般 → 言語と地域 → 暦法 → 和暦。
- **スキームで変える**: Xcode のスキームの Run → Options に暦を直接選ぶ項目は無いので、起動引数で渡します。

  ```
  -AppleLocale ja_JP@calendar=japanese
  ```

単体テストでは、カレンダーを引数で受け取る作りにしておくと、和暦を渡して確かめられます。

```swift
func testBuildDateIgnoresDeviceCalendar() {
    let date = makeDate(year: 2026, month: 10, day: 12)
    let year = Calendar(identifier: .gregorian).component(.year, from: date)
    XCTAssertEqual(year, 2026)
}
```

私はこの不具合のあと、提出前の確認に「和暦の端末で日付が正しいこと」を加えました。日本向けのアプリでは、和暦の利用者は一定数います。

## まとめ

- 端末の暦が和暦だと、`Calendar.current` は和暦になる。西暦の年を渡すと 2018 年先の日付ができる。
- 日付の組み立て・分解・保存用の文字列は、`Calendar(identifier: .gregorian)` と `en_US_POSIX` に固定する。
- 画面に見せる日付は、端末の設定のままにする。
- 月ごとにまとめるキーは西暦の年月にする。
- 起動引数 `-AppleLocale ja_JP@calendar=japanese` で、シミュレータでも確かめられる。

シミュレータの既定は西暦なので、開発中には気づけません。自分の端末でだけ日付がおかしいときは、暦の設定を疑ってみてください。
