# The foobar Keyboard 用 ZMK ファームウェア

40% Club の The foobar Keyboard（30キー分割キーボード）を BLE Micro Pro（nRF52840）で無線化するための ZMK ファームウェアです。
左手側がセントラル、右手側がペリフェラルとして動作します。

## 特徴

- **ZMK main（Zephyr 4.1）** ベース
- **ディープスリープ**: 15分無操作で移行
- **ZMK Studio対応**（セントラル側のみ）: キーマップをGUIで編集可能
- **1200bps CDC ACMブートローダトリガー**: 左右とも、シリアルポートを1200bpsで開くとブートローダへ自動遷移
- **コイン電池（非LiPo）残量管理**: sekigon-gonnoc氏のモジュールで電圧から残量を推定し、右手側の残量も左手経由で通知
- **Prospector対応**: ステータスアドバタイズメントでレイヤー・電池残量などを外部表示
- **Dvorak配列**ベースのキーマップ（Mod-Tap / Layer-Tap多用、QMK風の tap-preferred 設定）

## ブランチ

- `main`: 安定版（リリース対象）
- `dev`: 検証版。新機能はdevで確認してからmainへマージします

## キーマップ構成

| レイヤー | 内容 | 入り方 |
|---|---|---|
| 0 | Dvorakベース（ホームロウMod-Tap） | - |
| 1 | 未使用（透過） | - |
| 2 | 数字・記号、Alt+` マクロ | `B` 長押し |
| 3 | Fキー・カーソル・Home/End/PageUp/PageDown | `X` 長押し |
| 4 | 数字・記号（2系統目） | `K` 長押し |
| 5 | 記号・PrintScreen/Pause/Insert | `M` 長押し |
| 6 | Bluetoothプロファイル選択・クリア | レイヤー4/5から `mo 6` |
| 7 | マウス（クリック・ホイール・カーソル移動） | `.` 長押し |
| 8 | ブートローダ | レイヤー2/3/4/5から `mo 8` |

キーマップの正本は `config/keymap.keymap` です。Keymap Editor / ZMK Studio でも編集できます。

## ファームウェア書き込み方法

1. [Releases](https://github.com/ld50themetaler/zmk-foobar/releases) から左右のuf2をダウンロードします
   （左: `foobar_left_central`、右: `foobar_right_peripheral`）
2. 書き込みたい側をブートローダモードにします（1200bpsトリガー、レイヤー8の `&bootloader`、またはリセットボタン）
3. PCに認識された `BLEMICROPRO` ドライブへ、対応する側のuf2をドラッグ＆ドロップします
4. 左右とも書き込んだら完了です

## ディレクトリ構成

```
.
├── boards/shields/the_foobar_keyboard/
│   ├── Kconfig.shield / Kconfig.defconfig
│   ├── layouts.dtsi                       # 物理レイアウト定義（ZMK Studio表示用）
│   ├── the_foobar_keyboard.dtsi           # コイン電池監視・ブートローダトリガー定義
│   ├── the_foobar_keyboard.zmk.yml        # ZMK Studioメタデータ
│   ├── the_foobar_keyboard.keymap         # シールド側キーマップ（configをinclude）
│   ├── the_foobar_keyboard_left.overlay   # 左手側ハードウェア定義
│   ├── the_foobar_keyboard_left.conf      # 左手側設定（セントラル・Studio・Prospector）
│   ├── the_foobar_keyboard_right.overlay  # 右手側ハードウェア定義
│   └── the_foobar_keyboard_right.conf     # 右手側設定（ペリフェラル）
├── config/
│   ├── west.yml                           # 外部モジュール管理（ZMK main、BLE Micro Pro、コイン電池、1200bpsトリガー、Prospector v2.2.3）
│   ├── keymap.keymap                      # キーマップ定義（正本）
│   ├── the_foobar_keyboard.conf           # 共通設定（スリープ・電池・1200bpsトリガー）
│   └── info.json                          # Keymap Editor用レイアウト定義
├── .github/workflows/
│   ├── build.yml                          # ブランチpush時の自動ビルド
│   └── release.yml                        # タグpushでリリース作成
├── build.yaml                             # ビルドマトリックス（左右）
├── LICENSE                                # MIT License
└── zephyr/module.yml                      # Zephyrモジュールエントリー
```

## ライセンス

MIT License（[LICENSE](LICENSE) 参照）
