# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## リポジトリ概要

自作キーボード mk1（48キー・完全無線分割・XIAO nRF52840・右手central）のZMKファームウェア設定（public）。ハードウェア設計は別リポジトリ YutaSugimura/keyboards（private）で管理している。

本家ZMK main追従（`config/west.yml`）。Zephyr 4.1移行後のボード名 `xiao_ble//zmk` を使うため main を追従しており、Zephyr 4.1対応の安定版タグが出たらそこに固定する予定。以前は DYA Studio（cormoranフォーク）構成だったが、本家 ZMK Studio がBLE接続に対応したため本家ベースへ切替済み。

## 構成

- `boards/shields/mk1/` — シールド定義
  - `mk1.dtsi` — matrix transform（48キー）
  - `mk1-layouts.dtsi` — physical layout（**ZMK Studioの盤面表示に必須**）
  - `mk1_left.overlay` / `mk1_right.overlay` — kscan・GPIO。右手側は `col-offset = <6>`（ミラー基板のCOL反転を吸収）
  - `Kconfig.defconfig` — central役（右手）の指定
- `config/mk1.keymap` — キーマップ。レイヤー3・4はZMK Studioで実行時編集する空き枠
- `build.yaml` — 5 artifact: `mk1_right`（central・Studio接続側）/ `mk1_right_studio_unlocked` / `mk1_left` / `mk1_{right,left}_reset`（設定リセット用）

## ビルド

GitHub Actions（push時 or 手動実行）で `.uf2` を生成 → Actionsの実行結果 → Artifacts → `firmware` をダウンロード。

ローカルビルド:

```sh
west init -l config && west update && west zephyr-export
west build -s zmk/app -d build/right -b "xiao_ble//zmk" -- -DSHIELD=mk1_right -DZMK_CONFIG="$(pwd)/config"
```

## 書き込み

1. XIAO nRF52840 のRSTボタンをダブルタップ → USBドライブ（XIAO-SENSE）として認識
2. 対応する `.uf2` をドラッグ&ドロップ（**左右を取り違えないこと**）
3. 初回は両手とも書き込み後、電源を入れ直すと左右が自動ペアリング
4. ペアリング不調・設定破損時は `*_reset` を一度書き込んでから本番ファームを入れ直す

## キーマップ運用

ZMK Studio（https://zmk.studio/ ・Chrome/Edge またはネイティブアプリ）から**BLEまたはUSBで右手側に接続**。編集にはFnレイヤーの `&studio_unlock` によるロック解除が必要（`studio_unlocked` ビルドなら不要）。変更は再ビルド不要・即時反映。

## 検証

kscan・matrix transform・keymapの構造を変更したら、ハードウェア側リポジトリの `keyboards/mk1/tools/verify_fw_vs_pcb.py`（KiCad付属Pythonで実行）でPCB配線との全チェーン照合を行うこと（48キー全一致を検証済みの状態を維持する）。

## ドキュメント慣習

すべて日本語。設計判断・経緯は日付つきで `README.md` に追記していく方式。
