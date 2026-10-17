地上・BS・CS の 3 波に対応した、録画機能付きのネットワークチューナーです。基板側の型番は POE-BR310L-SB1。**OpenIRD のイメージはビルドできますが、まだ配っていません。** フラッシュは書かずに、ブートローダに RAM から起動させて、Linux とチューナー（地上・BS・CS）が動くことを確かめました。NAND への導入はこれからです。

| | |
|---|---|
| ビルド名（`BOARD`） | `emma3sep_softbank_sb-tv06-wrip`（リリースの配布物はまだ無い） |
| SoC | Renesas EMMA3SEP（[BMMPX1301](BMMPX1301) と同じ） |
| メモリ / フラッシュ | DDR3 256MB / NAND 128MB（BMMPX1301 と同じ部品） |
| 復調 | Toshiba TC90532XBG（地上と衛星の 2 系統） |
| チューナ | MaxLinear MxL601RF（地上）、Philips TDA8263HN（衛星） |
| その他 | Fujitsu MB86H58A（トランスコーダ）、Realtek RTL8192DU（Wi-Fi）、B-CAS カードスロット、USB ホスト 1 口 |
| カーネル | Linux 2.6.27.39（純正） |
| ブートローダ | 純正の U-Boot（対話の入力は実行がロックされている） |

## 状態

| 項目 | 状態 | 確かめた内容 | 日付 |
|---|---|---|---|
| 導入経路 | 確認済み | 純正の更新機構（UPnP）で自作のコンテナを書き込み、再起動後に起動することを確認。書き込みの仕組みと区画の配置は BMMPX1301 と同じ | 2026-09-26 |
| カーネル | 動作（RAM から起動） | GPL から作った、BMMPX1301 と共通のカーネルが起動した。カーネルの区画は書かず、ブートローダに 1 回だけ RAM から起動させて確かめた。この機種の名前は GPL ソースに無いので、LED・再起動・USB の電源・MAC アドレスの読み取りは、機種ごとの部品で持つ | 2026-10-16 |
| ユーザランド | 動作（RAM から起動） | OpenIRD の rootfs を RAM から起動し、書き込み層（mtd9）・DHCP・ssh・LED・`reboot` まで確認 | 2026-10-16 |
| チューナー | 動作（RAM から起動） | px4_drv 互換の `/dev/irdvideo0` で、地上・BS（同じトランスポンダの別の TS も）・CS を受信。BS/CS の番号付けと TS の選び方は px4_drv と同じ。地上・BS・CS とも連続性エラー 0（CS は毎秒約 2.3 万パケットあるので、取り出しの周期を CS のときだけ詰める） | 2026-10-17 |
| 導入（NAND） | まだ | カーネルと rootfs の区画には書いていない。起動しなかったときに純正の更新機構では戻せず、ブートローダもロックされているので、戻し方を決めてから進める | — |
| カードスロット | 未対応（観察は済み） | 純正のカーネルモジュールを外した状態で、カードのリセット・応答（ATR）の受け取り・コマンドの往復・抜き挿しの検出までを確認（B-CAS ではないカードで） | 2026-10-15 |

## 見通し

- **受信の後段は BMMPX1301 と同じです。** AV 処理を受け持つサブ CPU のファームウェアがバイト単位で同じで、TS の取り出し方も同じなので、BMMPX1301 のチューナードライバのうち、この部分はそのまま使えます。
- **違うのはフロントエンドです。** 復調器は TC90532 で、BMMPX1301 で必要だった復調器へのファームウェア転送がありません。手順は Linux の mainline（`tc90522.c`・`tda826x.c`）と対応します。電源は SoC の GPIO で入れます。
- **BS・CS のアンテナへの電源は、この機種からは供給できません**（製品のガイドに明記。端子の電圧も 0 V でした）。電源の要るアンテナは、別に電源を用意してください。
- **次は NAND への導入です。** factory イメージ（純正の更新機構に渡す形）を作るか、ブートローダの更新の仕組みで書くかを、失敗したときの戻し方と合わせて決めます。
- **カードスロットは、カードとの読み書きの経路として扱います**（PC/SC のリーダと同じ範囲）。OpenIRD はスクランブル解除を扱いません（[CONTRIBUTING.md](https://github.com/daig0rian/openird/blob/main/CONTRIBUTING.md) §0）。

## 関連する文書

- 仕様: [立ち上げと導入経路](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-bringup.md)・[信号経路の俯瞰](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-signal-flow.md)・[フロントエンド](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-frontend.md)・[カードスロット](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-card-slot.md)
