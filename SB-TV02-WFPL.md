地上・BS・CS の 3 波に対応した、Wi-Fi 付きのネットワークチューナーです。OpenIRD では「Linux が動くネットワーク機器」として使えます。**チューナーは提供できません**（下記）。

| | |
|---|---|
| ビルド名（`BOARD`） | `mb86h61_softbank_sb-tv02-wfpl`（救助用は `…_firstaid`） |
| SoC | Fujitsu MB86H61（ARM1176・リトルエンディアン） |
| フラッシュ | SPI-NOR 16MB（Macronix MX25L12845E） |
| チューナ / 復調 | Xceive XC5200C（地上）、Sony CXD2818（衛星）、Toshiba TC90532XBG（復調） |
| その他 | Fujitsu MB86H58A（トランスコーダ。mini B-CAS カードはこの配下）、Realtek RTL8192DU（Wi-Fi）、Realtek RTL8201EL（Ether PHY） |
| カーネル | Linux 2.6.31.6-rt19（GPL の公開ソースから再ビルド） |
| ブートローダ | 純正の libooter をそのまま使う（ロック無し） |

## 状態

| 項目 | 状態 | 確かめた内容 | 日付 |
|---|---|---|---|
| カーネル | 動作 | GPL の 2.6.31.6-rt19 を再ビルドし、純正の容器（RDHB）に包んで起動。overlayfs と jffs2 を移植して有効化 | 2026-09-16 |
| 区画の切り直し | 動作 | rootfs 5MB / 書き込み層 7MB / 救助用 1MB。カーネルを差し替えて再起動するだけで移行できる | 2026-09-16 |
| ユーザランド | 動作 | musl ＋ BusyBox ＋ dropbear。squashfs ＋ jffs2 を overlayfs で重ねた書き込み可能な root | 2026-09-17 |
| リモートシェル | 動作 | SSH（dropbear）。DHCP でアドレスを取得。設定したパスワードは再起動をまたいで残る | 2026-09-17 |
| 復旧 | 動作 | 救助用の区画（firstaid）から起動して、rootfs を書き直す | 2026-09-16 |
| チューナー | **提供できない** | 下記 | — |
| アドオン | 未対応 | この機種向けの識別子（Arch id）をまだ決めていない | — |
| 導入後の更新（sysupgrade） | 無し | いまは救助用の区画から手で書く | — |

## チューナーを提供できない理由

この機種では、復調器の出力が外付けのトランスコーダ IC（MB86H58A）に入り、スクランブル解除がその IC の中で行われます。SoC に届くのは解除後の出力だけで、スクランブルされたままの TS をソフトウェアから取り出す経路がありません。

OpenIRD が提供するのはスクランブルされたままの TS で、スクランブル解除は扱いません。したがって、この機種でチューナーのインターフェースは提供できません。調べた内容は[信号経路の俯瞰](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv02-wfpl-signal-flow.md)（§5）にあります。

## 制約と注意

- **導入にはシリアルコンソールが要ります。** ブートローダのシェルから入る、開発者向けの経路です。一般の利用者向けの経路（USB メモリからの更新）は、形式に未解明の部分が残っています。
- **カーネルの区画（mtd5）は 1 面しかありません。** 書き込む前に、SPI フラッシュを直接書ける復旧手段を用意してください。
- **MAC アドレスは、ブートローダの環境変数の中のカーネルコマンドライン（`mac_adrs=`）にしかありません。** コマンドラインを組み立て直して保存すると、その個体の MAC アドレスは失われます。既存の行の一部だけを書き換えてください。

## ビルド

Linux（WSL2 なら ext4 上）で行います。前提と手順は [docs/BUILDING.md](https://github.com/daig0rian/openird/blob/main/docs/BUILDING.md)。

```
make kernel BOARD=mb86h61_softbank_sb-tv02-wfpl            # カーネル
make BOARD=mb86h61_softbank_sb-tv02-wfpl                   # rootfs（本番）
make BOARD=mb86h61_softbank_sb-tv02-wfpl_firstaid          # rootfs（救助用）
```

GPL のカーネルソースは各自で入手して `dl/` に置きます（ファイル名と sha256 は BUILDING.md）。

## 導入と復旧

区画の配置、導入の順番（新しいカーネル → 再起動 → rootfs）、起動の流れ、復旧の手順は、[board/mb86h61/README.md](https://github.com/daig0rian/openird/blob/main/br-ext-chip-fujitsu/board/mb86h61/README.md) にあります。救助用の rootfs の中身は [firstaid/README.md](https://github.com/daig0rian/openird/blob/main/br-ext-chip-fujitsu/board/mb86h61/firstaid/README.md)。

## 関連する文書

- 仕様: [カーネルの容器（RDHB）](https://github.com/daig0rian/openird/blob/main/docs/specs/rdhb-kernel-container.md)・[ブートローダの環境変数](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv02-wfpl-libooter-env.md)・[起動の連鎖](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv02-wfpl-vendor-boot.md)・[USB からの更新](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv02-wfpl-usb-update.md)
- [overlayfs の移植](https://github.com/daig0rian/openird/blob/main/docs/kernel-overlayfs.md)
