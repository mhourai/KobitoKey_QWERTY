# KobitoKey_QWERTY

小人キーや人キーのケース、TypeSurfer各種の3DデータはReleasesよりダウンロード出来ます。
ダサい使い方はしないこと。

ZMKファームウェア + トラックボール×2（左右分割）搭載のカスタムキーボード用コンフィグです。

> [!NOTE]
> **現在のブランチ: `feature/trackball-text-cursor-no-prospector`**
> `feature/trackball-text-cursor` からProspector連携（BLE広告）だけをOFFにした構成。LEDウィジェットはON。

## キーマップ

`config/KobitoKey.keymap` を変更すると、GitHub Actionsが自動でキーマップ図を再生成します（[keymap-drawer](https://github.com/caksoylar/keymap-drawer)使用）。

![KobitoKey keymap](keymap-drawer/KobitoKey.svg)

## ブランチ一覧と使い分け

| ブランチ | 用途 | おすすめ |
|---|---|---|
| **`main`** | 標準構成。LED・Prospectorを切った安定重視版 | 安定性を優先したいとき |
| **`feature/trackball-text-cursor`** | `main` ＋ テキストカーソル・水平スクロール等の追加機能。LED・Prospector ON | 機能を使いたいとき |
| **`feature/trackball-text-cursor-no-prospector`** | `feature/trackball-text-cursor` からProspector連携だけを外した版 | 機能を使いたいがProspectorを使わないとき |

※ 左側がセントラル（`CONFIG_ZMK_SPLIT_ROLE_CENTRAL=y`）です。キーマップや左の設定だけの変更なら、左側だけ書き込めば反映されます。

## 機能比較

| 機能 | `main` | `feature/trackball-text-cursor` | `feature/trackball-text-cursor-no-prospector` |
|---|:-:|:-:|:-:|
| 右トラボ：カーソル操作＋オートマウスレイヤー | ○ | ○ | ○ |
| 右トラボ：低速時の自動減速（0.4倍） | ○ | ○ | ○ |
| 右トラボ：7+8同時押しで縦スクロール | ○ | ○ | ○ |
| 左トラボ：縦スクロール（速さに応じて最大4倍） | ○ | ○ | ○ |
| 左トラボ：Y+U同時押しで水平スクロール（タブ切替用） | ○ | ○ | ○ |
| **左トラボ：Q長押し（0.5秒）で水平スクロール** | － | ○ | ○ |
| **右トラボ：C長押し（0.5秒）で矢印キー（テキストカーソル）** | － | ○ | ○ |
| **Win長押し（1秒）でBluetooth再接続** | － | ○ | ○ |
| D/F長押しの判定 | 他キーを押して離すと即ホールド（balanced） | 200ms押し続けた時だけ（tap-preferred、直前入力から150ms以内は必ずタップ） | 同左 |
| オートマウス中のA/S/D/F | GUI/Shift/Ctrl/Altのワンショット修飾 | 通常の文字 | 通常の文字 |
| LEDウィジェット（バッテリー・レイヤー色） | OFF | ON | ON |
| Prospector連携（BLE広告） | OFF | ON | **OFF** |

## 機能詳細

### トラックボール

- **左トラックボール**: 縦スクロール専用（CPI 1200。低速は等倍、速く動かすほど最大4倍まで加速）
  - Y+U同時押し中は左右movementが水平スクロールに切替（ブラウザのタブ切替用、PC側の常駐ツールと組み合わせて使用）
  - 【feature系のみ】Qキーを0.5秒長押し中（layer9）は左右movementが水平スクロールに切替
- **右トラックボール**: 通常はカーソル操作。動かすと自動でオートマウスレイヤー(layer3)に入る
  - 低速で動かすと自動で0.4倍に減速（精密操作用）。速く動かすと等倍
  - オートマウスレイヤーのタイムアウトは5秒。トラボ操作・マウスキー(&mkp)押下でリセットされ、通常キー入力では即解除
  - キー入力から350ms以内のトラボの動きではオートマウスレイヤーに入らない（タイピング中の誤爆防止）
  - オートマウスレイヤー中は I=左クリック、O=右クリック
  - 【mainのみ】オートマウスレイヤー中、左手ホームロウ(A/S/D/F)はGUI/Shift/Ctrl/Altのワンショット修飾
  - 7+8同時押し（オートマウス中も可）でスクロールレイヤー(layer6)に切替（速度に応じた加速つき）
  - 【feature系のみ】Cキーを0.5秒長押し中（layer8）は、トラボの動きを矢印キー（↑↓←→）に変換してテキストカーソルを移動。マウスポインタ・スクロールは止まる。I/Oでクリック可
- カーソル速度・スクロール速度・加速の強さは左右独立で調整可能

### キーマップ

- **Positional Hold-Tap（HRM）**: ホームロウのMod-Tapは、反対の手のキーが押されたときだけホールド判定。同じ手のロール入力での誤Shiftを防止
- **レイヤータップ**:
  - D（layer5）/ F（layer2）: 【main】balanced（他キーを押して離すと即ホールド）／【feature系】tap-preferred（200ms押し続けた時だけホールド、直前の入力から150ms以内は必ずタップ。ローマ字の「desu」等でDが消える誤爆対策）
  - Enter/Space: hold-preferred で他キー押下時に即レイヤー発動
  - Grave/Shiftキーも他キー押下で即Shift発動
- **Sticky Shift（ダブルタップ）**: 2箇所のShiftキーで、素早く2回タップすると次の1キーだけ大文字化
- **Combo（同時押し）**: Q+W=Esc、7+8=スクロールレイヤー、R+T=Bluetooth/ファンクションレイヤー、Y+U=タブ切替レイヤー
- 【feature系のみ】**Winキー長押し（1秒）**: Bluetooth接続を一度切ってつなぎ直す（タップは通常のWin）

### レイヤー構成

| # | ラベル | 起動方法 | 内容 |
|---|---|---|---|
| 0 | (default) | 常時 | QWERTY配列 + HRM |
| 1 | character | Spaceホールド | 記号 |
| 2 | arrow | F または Enterホールド | 矢印キー・ページ送り・ファンクションキー |
| 3 | MOUSE | 右トラボ操作で自動 | マウスクリック（mainのみ片手修飾キーも） |
| 4 | shortcut | R+Tコンボ(`&sl 4`) | Bluetooth切替・ファンクションキー・ブートローダー |
| 5 | (Mac/Numpad) | Dホールド | テンキー・Mac向けウィンドウ操作ショートカット |
| 6 | scroll | 7+8コンボ | 右トラボを縦スクロールに切替 |
| 7 | tabswitch | Y+Uコンボ | 左トラボを水平スクロールに切替（タブ切替用） |
| 8 | text_cursor | C長押し（feature系のみ） | 右トラボを矢印キーに変換 |
| 9 | left_hscroll | Q長押し（feature系のみ） | 左トラボを水平スクロールに切替 |

### その他

- [Prospector](https://github.com/t-ogura/zmk-config-prospector)対応: BLE接続スロットを使わずにバッテリー・レイヤー等のステータスを外部表示器へブロードキャスト（`CONFIG_ZMK_STATUS_ADVERTISEMENT`。ONは `feature/trackball-text-cursor` のみ）
- LEDウィジェット: バッテリー残量・レイヤー色を表示（`CONFIG_RGBLED_WIDGET`。mainは入力フリーズ・遅延の切り分けのためOFF）
- 【feature系のみ】テキストカーソル機能に外部モジュール [zmk-input-processor-keybind](https://github.com/zettaface/zmk-input-processor-keybind) を使用

## 既知の問題

- スクロールレイヤー用コンボ(7+8)とlayer3のマウスクリック位置(7,8)が重なっており、オートマウス中にドラッグ操作が不安定になることがある（対応検討中）
- LEDウィジェット・Prospector ONの構成では、入力フリーズ・遅延が起きる可能性がある（mainでOFFにした理由）。気になる場合は `main` か `-no-prospector` 版を試す
