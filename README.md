# zmk-config

自作キーボードのZMKファームウェア設定（本家 [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk) ベース）。
キーマップは **ZMK Studio** でBLE/USB経由の実行時編集に対応。

| キーボード | 構成 | ハードウェア |
|-----------|------|-------------|
| mk1 | 48キー・完全無線分割・XIAO nRF52840・右手central | 別リポジトリ（private）で管理 |

## ビルド

GitHub Actions（push時 or 手動実行）で `.uf2` が生成される。
Actionsの実行結果 → Artifacts → `firmware` をダウンロード。

| artifact | 用途 |
|----------|------|
| `mk1_right.uf2` | 右手（central・ZMK Studio接続側） |
| `mk1_left.uf2` | 左手（peripheral） |
| `mk1_right_studio_unlocked.uf2` | Studioロック解除済みの右手ビルド |
| `mk1_{right,left}_reset.uf2` | 設定リセット用（ペアリング不調時に一度書き込む） |

## 書き込み

1. XIAO nRF52840 のRSTボタンを**ダブルタップ** → USBドライブ（XIAO-SENSE）として認識
2. 対応する `.uf2` をドラッグ&ドロップ（左右を間違えないこと）
3. 初回は両手とも書き込み後、電源を入れ直すと左右が自動ペアリングされる

## ZMK Studio（キーマップ編集）

[https://zmk.studio/](https://zmk.studio/)（Chrome/Edge）またはネイティブアプリから、
**BLEまたはUSBで右手側に接続**する。

- キーマップ編集にはロック解除が必要: Fnレイヤーの `&studio_unlock`（Fn+Esc位置）を押す
  （`studio_unlocked` ビルドならロック解除不要）
- キーマップ変更は再ビルド不要・即時反映

## デフォルトキーマップ（config/mk1.keymap）

```
左: Esc Q W E R T / Tab A S D F G / Ctl Z X C V B / Sft Alt Win L3 Low Spc
右: Y U I O P Bsp / H J K L ; Ent / N M , . / Sft / Spc Rai L4 Win ' Fn
```

- Lower(1): 数字行・記号列 / Raise(2): シフト記号・カーソル
- L3(3)/L4(4): 空き（ZMK Studioで編集する枠）
- Fn(5): BT機器切替（BT_SEL 0-4）・BT_CLR・出力切替・studio_unlock・bootloader

## メモ

- `config/west.yml` は ZMK `main` を追従（Zephyr 4.1移行後のボード名 `xiao_ble//zmk` を使うため）。
  Zephyr 4.1対応の安定版タグが出たらそこに固定する
- 以前は DYA Studio 対応の cormoran フォーク構成だったが、本家 ZMK Studio が
  BLE接続に対応しているため本家ベースへ切替（履歴参照）

## ローカルビルド（任意）

```sh
west init -l config
west update
west zephyr-export
west build -s zmk/app -d build/right -b "xiao_ble//zmk" -- -DSHIELD=mk1_right -DZMK_CONFIG="$(pwd)/config"
```
