# Acrylic Photo & Ticket Display Stand

**DIY acrylic display stand for a photo + keepsake ticket, laser-cut ready.**

自立式・二窓のアクリルディスプレイパネル（写真＋チケット用）の設計・製作記録です。

> 🇯🇵 日本語（このすぐ下）・ 🇬🇧 [English version](#english)
>
> **ステータス / Status:** 🚧 設計確定（v2）・制作中 / Design finalized (v2), fabrication in progress.
> **ライセンス / License:** 未設定・完成後に追記予定 / Not yet set — will be added once the build is finalized (see [ライセンス](#ライセンス) / [License](#license)).

---

## 目次

- [概要](#概要)
- [自立の仕組み](#自立の仕組み)
- [仕様](#仕様)
- [部品表](#部品表)
- [ファイル構成](#ファイル構成)
- [マット紙テンプレートの印刷について](#マット紙テンプレートの印刷について)
- [組み立て手順](#組み立て手順)
- [ライセンス](#ライセンス)
- [English](#english)

---

## 概要

- **構造:** 前面アクリル → マット紙 → 写真・チケット → 背面アクリル、の「サンドイッチ構造」
- **窓は2つ:**
  - L判写真用の窓（横向き・大きめ）
  - チケット・半券用の窓（コンサートチケット、搭乗券、各種イベントの半券、馬券など）（小さめ）
- **組み立て:** 四隅の化粧ビスでサンドイッチ全体を圧着。写真・チケットの固定に接着剤やテープは不要
- **自立式:** 背面の脚により、専用スタンドやイーゼルなしでそのまま自立

## 自立の仕組み

背面の脚穴は、他の化粧ビス穴と同様にパネル面に対して**垂直**に開けます（特殊な斜め加工は不要）。脚自体も面から垂直・まっすぐ後ろに突き出します。フレーム全体を後ろに少し傾けて置くことで、「パネル下端」と「脚の先端」の2点が同時に机につき、自立します。三脚やイーゼルというより、本を斜めに立てかけるブックスタンドに近いイメージです。

脚穴の高さ（パネル下端から）：**15〜25mm**（本設計では**20mm**を採用）。

## 仕様

**パネル本体**

| 項目 | 値 |
|---|---|
| 全体サイズ | 250mm × 100mm |
| 前面・背面アクリル厚 | 各3mm |
| マット紙厚 | 約1.4〜1.7mm |
| 四隅の角R | R3 |
| 座標系 | 左下原点（mm） |

**窓**

| 窓 | サイズ | X座標 | Y座標 |
|---|---|---|---|
| 写真窓（L判横向き） | 127 × 89mm | 13〜140mm | 5.5〜94.5mm |
| チケット窓 | 85 × 53mm | 152〜237mm | 14〜67mm |

**文字入れスペース**（チケット窓の上、タイトル・日付用）

| 項目 | 値 |
|---|---|
| 使用可能範囲 | 約80 × 14mm |
| 位置 | X: 154.5〜234.5mm / Y: 70〜84mm |
| 目安フォントサイズ | タイトル14〜15pt（文字数に応じて調整）、日付10〜11pt |

**化粧ビス穴**（前面・背面アクリル共通、四隅4箇所）

| 位置 | X | Y |
|---|---|---|
| 左下 | 10mm | 10mm |
| 右下 | 240mm | 10mm |
| 左上 | 10mm | 90mm |
| 右上 | 240mm | 90mm |

穴径：Φ5.5mm、貫通、端から10mm。

**脚穴**（背面アクリルのみ、貫通）

| 位置 | X | Y |
|---|---|---|
| 左脚 | 70mm | 20mm |
| 右脚 | 180mm | 20mm |

穴径：Φ4.5mm（M4クリアランス）。背面アクリルの外側面にM4高ナット（長ナット）をエポキシ接着し（3mm厚のアクリルは直接タップ加工できないため）、脚を外側からねじ込みます。

## 部品表

| 部品 | 仕様 | 数量 | 備考 |
|---|---|---|---|
| 化粧ビス | M5×14mm トラス小ねじ 小頭、ステンレス/艶消し黒 | 4 | ハードウェア専門店（大阪魂）で購入 |
| 装飾ナット | M5、縦目ローレット、有効深さ5.5mm | 4 | ハードウェア専門店（TRUSCO DN-AB301）で購入 |
| 脚 | M4×8mmネジ部、全長50mm、Φ6mmシャフト | 2 | フォトスタンド金具セット |
| 高ナット（長ナット） | M4×長さ8mm前後、ステンレス推奨 | 2 | 背面アクリル外側に接着 |
| エポキシ系接着剤 | 汎用エポキシ | 適量 | 高ナットの接着用 |
| 前面・背面アクリル | 250×100mm×3mm、セミオーダー加工済み | 各1 | 発注図面を参照 |
| マット紙 | 250×100mm×約1.4〜1.7mm | 1 | 同梱テンプレートでDIY裁断 |

> 購入先の具体的なURLはリンク切れしやすいため、このREADMEには記載していません。上記の仕様で検索してください。

## ファイル構成

```
├── README.md
├── LICENSE                      (完成後に追加予定)
├── drawings/
│   ├── front-acrylic.pdf        M5化粧ビス穴 ×4（貫通）
│   ├── back-acrylic.pdf         M5化粧ビス穴 ×4 ＋ M4脚用クリアランス穴 ×2（貫通）
│   └── label-area.pdf           文字入れスペースの位置参考図
├── templates/
│   └── mat-paper-template.pdf   マット紙 実寸大（1:1）型紙
└── src/
    └── panel-guide.svg          Illustrator用ガイド（外形・窓・穴レイヤー分け）
```

> 上記はリポジトリ公開用の仮ファイル名です。作業中のファイルは日本語名のため、公開前に分かりやすい英数字名へリネームすることを想定しています。

3枚の図面（前面アクリル・背面アクリル・マット紙）はすべて同じ座標系（左下原点、250×100mm）なので、重ねればそのまま整合します。

## マット紙テンプレートの印刷について

`templates/mat-paper-template.pdf` は**必ず実寸（100%・等倍）で印刷**してください。

1. 印刷設定は**実寸／100%／等倍**を選択し、「用紙に合わせて縮小」等のオプションは使わないでください。サイズがずれると穴・窓の位置が全てずれます。
2. テンプレートには**20mmのスケールバーと十字の位置合わせマーク**を入れてあります。印刷後は裁断前に定規でスケールバーを確認してください。
3. コンビニのマルチコピー機（セブン-イレブンのネットプリント、ファミリーマート/ローソンのPrintSmashなど）でも、「ちょっと小さめ」のような縮小オプションをOFFにすれば問題なく使えます。

## 組み立て手順

1. 印刷・検寸済みの1:1テンプレートでマット紙を裁断する
2. 発注図面通りに加工済みの前面・背面アクリルを用意する
3. 背面アクリルの外側面、脚穴の位置にM4高ナットをエポキシ接着し、しっかり硬化させる
4. サンドイッチを重ねる：前面アクリル → マット紙 → 写真・チケット → 背面アクリル
5. 四隅を化粧ビスで装飾ナットに締結し、全層を固定する
6. 背面の高ナットに脚をねじ込む
7. パネルを少し後ろに傾け、下端と脚先の両方が接地する角度で自立させる

窓部分で写真・チケットがカタつく場合（四隅締結のみのため中央の圧着力がやや弱いことがあります）、窓の縁に薄いフェルトや発泡スポンジのスペーサーを追加すると保持力が上がります。写真・チケット自体には接着剤が触れないため、引き続き自由に出し入れできます。

## ライセンス

現時点では未設定です。このリポジトリは現在、進捗管理と興味のある方への公開・閲覧用です。設計・製作が完了し内容が固まった時点で、型紙・図面を自由に使えるライセンス（CC0やCC BYなど）を追記し、`LICENSE` ファイルも追加する予定です。

---

## English

**DIY acrylic display stand for a photo + keepsake ticket, laser-cut ready.**

A self-standing, two-window acrylic panel. A layered "sandwich" of front acrylic → mat board → photo & ticket → back acrylic is held together with four decorative corner screws, and stands on its own thanks to two rear legs.

### Overview

- **Construction:** front acrylic → mat paper → photo / ticket → back acrylic, in that order ("sandwich" structure).
- **Two display windows:**
  - A landscape L-size photo window (larger)
  - A smaller window sized for a keepsake ticket / stub (concert ticket, boarding pass, event stub, betting slip, etc.)
- **Assembly:** four decorative screws through the corners clamp the whole sandwich together — no glue or tape needed to hold the photo/ticket in place.
- **Self-standing:** two rear legs let the panel lean back and stand on its own, without a separate stand or easel.

### How it Stands Up

The two rear leg holes are drilled straight through the back panel, perpendicular to its face — the same as the screw holes, no angled drilling required. The legs themselves point straight out the back. Tilting the whole panel backward lets the **bottom edge of the panel** and the **tips of the legs** touch the table at the same time, so it self-stands like a book leaning on a bookstand rather than a tripod or easel.

Leg height from the bottom edge: **15–25 mm** (this design uses **20 mm**).

### Specifications

**Panel**

| Property | Value |
|---|---|
| Overall size | 250 mm × 100 mm |
| Front / back acrylic thickness | 3 mm each |
| Mat paper thickness | ~1.4–1.7 mm |
| Corner radius | R3 |
| Coordinate origin | Bottom-left, in mm |

**Windows**

| Window | Size | X range | Y range |
|---|---|---|---|
| Photo (landscape L-size) | 127 × 89 mm | 13–140 mm | 5.5–94.5 mm |
| Ticket / stub | 85 × 53 mm | 152–237 mm | 14–67 mm |

**Label area** (for a printed title/date, above the ticket window)

| Property | Value |
|---|---|
| Usable area | ~80 × 14 mm |
| Position | X: 154.5–234.5 mm / Y: 70–84 mm |
| Suggested type size | Title 14–15 pt (varies with length), date 10–11 pt |

**Decorative screw holes** (front & back acrylic, 4 corners, shared layout)

| Position | X | Y |
|---|---|---|
| Bottom-left | 10 mm | 10 mm |
| Bottom-right | 240 mm | 10 mm |
| Top-left | 10 mm | 90 mm |
| Top-right | 240 mm | 90 mm |

Hole diameter: Φ5.5 mm, through-hole, 10 mm in from each edge.

**Leg holes** (back acrylic only, through-hole)

| Position | X | Y |
|---|---|---|
| Left leg | 70 mm | 20 mm |
| Right leg | 180 mm | 20 mm |

Hole diameter: Φ4.5 mm (M4 clearance). A stainless M4 long nut is epoxy-bonded to the **outside** face of the back panel over each hole (3 mm acrylic is too thin to tap directly), and the leg screws into that nut from outside.

### Bill of Materials

| Part | Spec | Qty | Notes |
|---|---|---|---|
| Decorative screws | M5 × 14 mm truss head, small head, stainless / matte black | 4 | Sourced from a hardware retailer |
| Decorative nuts | M5, knurled, effective depth 5.5 mm | 4 | Sourced from a hardware retailer |
| Legs | M4 × 8 mm thread, 50 mm total length, Φ6 mm shaft | 2 | Photo-stand leg hardware |
| Long nut (standoff nut) | M4 × ~8 mm, stainless recommended | 2 | Epoxy-bonded to the outside of the back panel |
| Epoxy adhesive | Any general-purpose epoxy | — | For bonding the long nuts |
| Front / back acrylic panels | 250 × 100 mm × 3 mm, semi-custom drilled | 2 | See order drawings |
| Mat board | 250 × 100 mm × ~1.4–1.7 mm | 1 | Hand-cut using the included template |

> Exact supplier links are omitted here since retailer URLs tend to go stale — search by the spec columns above.

### Files in this Repository

```
├── README.md
├── LICENSE                      (added after the build is finalized)
├── drawings/
│   ├── front-acrylic.pdf        M5 screw holes ×4 (through)
│   ├── back-acrylic.pdf         M5 screw holes ×4 + M4 leg clearance holes ×2 (through)
│   └── label-area.pdf           Text/label placement reference
├── templates/
│   └── mat-paper-template.pdf   1:1 scale cutting template (print at 100%)
└── src/
    └── panel-guide.svg          Illustrator guide (outline, windows, hole layers)
```

> Filenames above are suggested ASCII names for the public repo — the working files currently use Japanese names and should be renamed before upload for readability outside Japan.

All three drawings (front acrylic, back acrylic, mat board) share the same 250 × 100 mm / bottom-left-origin coordinate system, so they line up when overlaid.

### Printing the Mat Paper Template

1. Print at **actual size / 100% / equal scale** — never "fit to page" or any auto-shrink option, or every hole and window will be the wrong size.
2. The template includes a **20 mm scale bar and crosshair alignment marks** — after printing, check the scale bar with a ruler before cutting anything.
3. Convenience-store multifunction printers (in Japan: 7-Eleven net-print, FamilyMart/Lawson PrintSmash) work fine for this as long as the "slightly reduce to fit" option is turned **off**.

### Assembly Overview

1. Cut the mat board using the printed 1:1 template (after verifying scale).
2. Have the front and back acrylic panels cut/drilled per the order drawings.
3. Epoxy-bond the M4 long nuts to the **outside** face of the back panel, over the leg holes. Let the adhesive cure fully.
4. Stack the sandwich: front acrylic → mat board → photo & ticket → back acrylic.
5. Fasten the four corner decorative screws through all layers into the decorative nuts.
6. Screw the two legs into the bonded long nuts on the back panel.
7. Lean the panel back so the bottom edge and leg tips both touch the surface — it should stand on its own.

If the photo/ticket feels loose at the window (clamping force is a bit weaker at the center than at the corners), thin felt or foam spacers can be added at the window edges for extra grip — no adhesive needs to touch the photo/ticket itself, so it stays swappable.

### License

Not yet assigned. This repository is currently for tracking progress and for others to view the design. Once the design and build are finalized, a license (most likely one that allows the template/drawings to be freely used, e.g. CC0 or CC BY) will be added here and as a `LICENSE` file.
