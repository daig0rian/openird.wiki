地上デジタル専用のネットワークチューナーです。基板の型番は POE-BR100-YB1。OpenIRD で最初に受信まで到達した機種です。

| | |
|---|---|
| ビルド名（`BOARD`） | `emma3sep_softbank_poe-br100-yb1` |
| SoC | Renesas EMMA3SEP（MIPS32r2 ビッグエンディアン・FPU 無し） |
| メモリ / フラッシュ | DDR3 256MB / NAND 128MB |
| 復調 | MaxLinear MXL683（ISDB-T） |
| その他 | Fujitsu MB86H58A（トランスコーダ。OpenIRD は使わない）、Realtek RTL8201FL（Ether PHY） |
| カーネル | Linux 2.6.27.39（GPL の公開ソースから再ビルド。Device Tree は使わない世代） |
| ブートローダ | 純正の U-Boot をそのまま使う（OpenIRD は書き換えない） |
| B-CAS | スロット無し |

## 状態

| 項目 | 状態 | 確かめた内容 | 日付 |
|---|---|---|---|
| カーネル | 動作 | GPL の 2.6.27.39 を gcc 4.9.4 で再ビルドし、uImage にして NAND から起動 | 2026-10-10 |
| ユーザランド | 動作 | musl ＋ BusyBox ＋ dropbear。読み取り専用の squashfs に、書き込み可能な層（yaffs2）を unionfs で重ねた root。追加したファイルが電源の入れ直しをまたいで残る | 2026-10-10 |
| チューナー | 動作 | px4_drv 互換のキャラクタデバイス `/dev/irdvideo0`。未改造の recpt1 で録画でき、連続性エラー 0。別の受信機（PX-M1UR）で同時に録った TS とビット単位で一致 | 2026-10-10 |
| アドオン | 動作 | `ird-addon` で導入 → 電源の入れ直しをまたいで保持 → 削除。機器からの HTTPS 取得 | 2026-10-11 |
| 導入（factory） | 一部 | 自作のコンテナが純正の更新機構に受理され、NAND に書かれて起動することは確認済み。投入クライアント `openird-fwup` は実機での投入を確かめていない | 2026-09-21 |
| 導入後の更新 | 動作 | 動いている機器から rootfs を書き換える（`mtd`） | 2026-10-11 |
| 設定レイヤ・Web UI | 無し | 未実装 | — |

取り出せるのは、スクランブルされたままの TS です。OpenIRD はスクランブル解除を扱いません。

## 制約

- **機器に元から入っている 3 つの部品を、起動のたびに使います。** OpenIRD はこれらを配布しません。純正の区画（mtd4・mtd5）を残したまま、読み取り専用で参照します。
  - AV 用サブ CPU のファームウェア（mtd5 の `emma3sep_driver_std_op0.mem`）
  - それを起動するカーネルモジュール（mtd4 の `csd.ko`。起動時に 1 度だけ load して外す）
  - 復調器 MXL683 のファームウェア（mtd4 の純正アプリの中にあるものを、実行時に取り出す）
- **TS はヌルパケットを除いたものです。** 機器が忙しいときに、まれに 1 パケット欠けることがあります。
- **rootfs の区画（mtd3）は 1 面しかありません。** 起動しないイメージを書くと、戻すにはブートローダの解錠（所有者のパスワード）か、NAND を直接書く手段が要ります。
- **カーネルのイメージには大きさの上限があります**（uImage で `0x280000` バイト）。超えると起動しません。`openird-mkimage` が作るときに弾きます。
- **時計は起動のたびに 1970 年から始まります**（時刻合わせをしていない）。
- **録画や配信をするプログラムは入っていません。** recpt1 などは、アドオンとして後から載せます。

## ビルド

Linux（WSL2 なら ext4 上）で行います。前提は [docs/BUILDING.md](https://github.com/daig0rian/openird/blob/main/docs/BUILDING.md)。

```
make BOARD=emma3sep_softbank_poe-br100-yb1          # rootfs（先にこちら）
make kernel BOARD=emma3sep_softbank_poe-br100-yb1   # カーネル
```

- 出力は `output/<BOARD>/images/rootfs.img`（mtd3 用・squashfs 3.1 ビッグエンディアン）と `output/<BOARD>/vmlinux.img`（mtd2 用・uImage）。
- GPL のカーネルソースは各自で入手して `dl/` に置きます。ファイル名・入手先・sha256 は [kernel/build.env](https://github.com/daig0rian/openird/blob/main/br-ext-chip-renesas/board/emma3sep/kernel/build.env) にあります。

## 導入

純正の更新機構（UPnP）に、OpenIRD のカーネルと rootfs を入れたコンテナを渡します。書かれるのはカーネル（mtd2）と rootfs（mtd3）だけで、ほかの区画は残ります。

1. `openird-mkimage pack-factory` でコンテナを作る（[使い方](https://github.com/daig0rian/openird/blob/main/host/openird-mkimage/README.md)）。
2. `openird-fwup flash` で機器に渡す（[使い方](https://github.com/daig0rian/openird/blob/main/host/openird-fwup/README.md)）。

個々の部品（コンテナの形式、純正の更新機構による書き込み、起動）は実機で確かめてありますが、**OpenIRD のコンテナをこの 2 つの道具で投入して起動するまでの通しは、まだ実機で確かめていません。**

コンテナを作るには、更新用の鍵と ZIP パスワードが要ります。**OpenIRD はこれらを配布せず、取り出し方も扱いません。** 所有者が自分の機器から得た値を、ファイルで渡します。

OpenIRD を入れた後は、純正の更新機構は使えません。rootfs の更新は、動いている機器から行います（[手順](https://github.com/daig0rian/openird/blob/main/br-ext-chip-renesas/board/emma3sep/README.md)）。

## 受信を試す

チューナーは起動時に自動で立ち上がります（`/etc/init.d/S30tuner`）。recpt1 を載せてあれば、次のように使えます。

```
recpt1 --device /dev/irdvideo0 <ch> <秒> <file>     # 録画
recpt1 --http <port> --device /dev/irdvideo0        # TS サーバにする
```

recpt1 は OpenIRD の一部ではありません。検証用に、上流の recpt1 をこの機種向けにビルドするスクリプト（`tools/host/build-recpt1.sh`）があります。

## 区画

| mtd | 内容 | OpenIRD の扱い |
|---|---|---|
| 0 | U-Boot | 書かない |
| 1 | U-Boot の環境変数・MAC アドレス | 更新のときに環境変数の領域だけ書かれる。MAC アドレスは残る |
| 2 | カーネル（uImage） | **書き換える** |
| 3 | rootfs（squashfs） | **書き換える** |
| 4 | 純正アプリ | 残す（起動時に読む） |
| 5 | SoC のファームウェア | 残す（起動時に読む） |
| 6〜8 | 初期設定・ログ・アプリ設定 | 残す |
| 9 | 録画用の領域（yaffs2） | 残す。`openird/overlay` を root の書き込み層に使う |
| 10 | 不良ブロックの表 | 残す |

## 関連する文書

- [受け入れ検証の記録](https://github.com/daig0rian/openird/blob/main/docs/poe-br100-yb1-ts-drain.md)（recpt1 での録画、参照受信機との照合）
- 仕様: [生 TS の取り出し](https://github.com/daig0rian/openird/blob/main/docs/specs/poe-br100-yb1-ts-fifo.md)・[AV のコマンド経路](https://github.com/daig0rian/openird/blob/main/docs/specs/poe-br100-yb1-av-command.md)・[復調器のファームウェア容器](https://github.com/daig0rian/openird/blob/main/docs/specs/mbin-firmware-container.md)・[信号経路の俯瞰](https://github.com/daig0rian/openird/blob/main/docs/specs/poe-br100-yb1-signal-flow.md)
- 仕様: [更新コンテナ](https://github.com/daig0rian/openird/blob/main/docs/specs/update-v1b-container.md)・[UPnP の更新エンドポイント](https://github.com/daig0rian/openird/blob/main/docs/specs/emma3sep-upnp-update.md)・[NAND の書き込み機構](https://github.com/daig0rian/openird/blob/main/docs/specs/poe-br100-yb1-nand-update.md)
- [アドオン](https://github.com/daig0rian/openird/blob/main/docs/addon.md)
