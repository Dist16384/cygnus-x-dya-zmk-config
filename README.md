# Cygnus-X — ZMK config

このリポジトリは keypcb-zmkgen 0.3.6 で生成されました。

- ZMK: `main+dya` (DYA Studio 対応 (cormoran/zmk main+dya, Zephyr 4.1))
- ボード: `xiao_ble//zmk`
- キー数: 75
- レイヤー: base, function, num, arrow, mouse, scroll, system
- 追加モジュール: rgbled_widget
- トラックボール: ドライバ `cormoran` / CPI 1000 × 1/1 = 実効 1000
- スクロール分周: 16 × 4

## DYA Studio

ZMK 本体は cormoran 版(Custom Studio Protocol)です。Chrome か Edge で DYA Studio(https://studio.dya.cormoran.works/)を開き、USB か Bluetooth でつなぎます。

- 使えるタブ: Keymap(キー割り当て)、Keymap / Macro / Combo、Trackball、Connection、Settings、Troubleshooting(診断)
- つなぐ側: cygnus_x_right(セントラル)。USB はこちらに挿します
- `&studio_unlock` を押すとロックが外れ、Bluetooth での接続もそこから始まります。押さないと、キーの変更や Trackball タブは使えません
- DYA Studio で変えた値は本体に保存され、**このリポジトリの値(初期値)より優先**されます。初期値に戻すときは、画面の Reset か settings_reset を使います
- モジュールの版: 固定(2026-12-15 にビルドを確かめたコミット)。`config/west.yml` に書いてあります
- カーソルとスクロールは runtime input processor が処理します。キーで一時的に変えるときは `&rip_hdpi`(1.5 倍)・`&rip_ldpi`(0.5 倍)・`&rip_hscr` / `&rip_lscr`(スクロール)・`&rip_amka`(オートマウスを保つ)・`&rip_ysnap` / `&rip_xsnap`(軸の固定)が使えます

## キーマップを変える道具

- ZMK Studio: 対応(配列の形を入れてあります)。Studio で変えた内容はキーボード本体に保存され、**このリポジトリのキーマップより優先**されます。
  ビルドしたキーマップが反映されないときは、Studio の「Restore Stock Settings」か settings_reset を書き込んでください。
- Keymap Editor (nickcoutsos): 対応(`config/info.json` を入れてあります。キーのバインディングは、レイヤー番号と ZMK 標準のキー名だけで書いてあります)。
- Studio と、ビルドでの変更(Keymap Editor・このツール)の併用は、上の理由で混乱しやすいので、どちらか一方に決めるのが安全です。

## 設定値 (明示指定したもの)

| パラメータ | 値 |
|---|---|
| `automouse.timeout_ms` | 700 |
| `ble.interval_max_ms` | 7.5 |
| `ble.interval_min_ms` | 7.5 |
| `dya.connection` | True |
| `dya.devtool` | False |
| `dya.diagnostics` | True |
| `dya.keymap` | True |
| `dya.revisions` | pinned |
| `dya.settings` | True |
| `dya.trackball` | True |
| `encoder.scroll_value` | 120 |
| `encoder.steps` | 48 |
| `encoder.tap_ms` | 20 |
| `encoder.triggers_per_rotation` | 24 |
| `identity.keyboard_name` | Cygnus-X |
| `keys.mt_flavor` | balanced |
| `keys.quick_tap_ms` | 0 |
| `led.battery_critical` | 10 |
| `led.battery_high` | 30 |
| `led.show_layer_colors` | True |
| `pointing.cpi` | 1000 |
| `pointing.rotation` | 180 |
| `scroll.divisor` | 64 |
| `sensor.rest1_sample_ms` | 20 |
| `sensor.run_downshift_ms` | 3264 |

## ビルド

GitHub にプッシュすると Actions がファームウェア (.uf2) を作成します。
