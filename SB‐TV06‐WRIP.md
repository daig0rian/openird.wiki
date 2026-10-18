地上・BS・CS の 3 波に対応した、録画機能付きのネットワークチューナーです。基板側の型番は POE-BR310L-SB1。**`v26.10-rc8` から、[リリース](https://github.com/daig0rian/openird/releases)で factory イメージと更新イメージを配っています。** 純正の更新機構で NAND に入れ、Linux・チューナー（地上・BS・CS）・カードスロット（PC/SC のリーダ）が動くこと、`sysupgrade` で更新・純正に戻せることを確かめました。

| | |
|---|---|
| ビルド名（`BOARD`） | `emma3sep_softbank_sb-tv06-wrip` |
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
| 導入（factory） | 動作 | 純正 1.0.2 の状態から、リリースの factory イメージを `openird-fwup` で投入（`v26.10-rc8`・`v26.10-rc9`・`v26.10-rc10`）。機器が受理 → ブートローダがカーネルと rootfs を書く → OpenIRD が NAND から起動（投入から約 32 秒）。純正に戻してから入れ直しても、書き込み層とアドオンは残った | 2026-10-18 |
| カーネル | 動作 | GPL から作った、BMMPX1301 と共通のカーネルが NAND から起動する。この機種の名前は GPL ソースに無いので、LED・再起動・USB の電源・MAC アドレスの読み取りは、機種ごとの部品で持つ | 2026-10-17 |
| ユーザランド | 動作 | 書き込み層（mtd9）・DHCP・ssh・LED。`reboot` で約 12.5 秒、電源の入れ直しで約 11 秒で起動し、書き込み層の中身は残る | 2026-10-17 |
| チューナー | 動作 | px4_drv 互換の `/dev/irdvideo0` で、地上 3 局・BS 3 つの TS・CS 2 つを 30 秒ずつ受け、どれも連続性エラー 0。BS/CS の番号付けと TS の選び方（TSID での指定も）は px4_drv と同じ。CS は毎秒約 2.3 万パケットあるので、取り出しの周期を CS のときだけ詰める | 2026-10-17 |
| 更新（sysupgrade） | 動作 | OpenIRD から OpenIRD へ書き、読み戻しがイメージと一致（約 17 秒）。純正のカーネルと rootfs を同じ形に包んだものを書いて、純正に戻せた | 2026-10-17 |
| TS サーバ（recpt1 のアドオン） | 地上・BS は動作 | recpt1 アドオンの HTTP サーバで、地上と BS は連続性エラー 0。**CS は機器の CPU が足りず、6 割ほどしか送れない**（`v26.10-rc10`。rc9 までは半分ほど）。地上を送るときの CPU は約 70%（rc9 は約 90%） | 2026-10-18 |
| カードスロット | 動作（PC/SC） | pcscd（pcsc-lite 2.1.0）のリーダ「OpenIRD card slot」として使える（カーネルの口は `/dev/irdcard0`）。B-CAS ではないカードで、在否・挿す/抜く・リセット・コマンドの往復・挿したままの起動を確認。ATR で通信の速さを変えるカードでも、リセットとつなぐところまで確認。受信と同時に使っても TS は欠けない | 2026-10-17 |

## 見通し

- **受信の後段は BMMPX1301 と同じです。** AV 処理を受け持つサブ CPU のファームウェアがバイト単位で同じで、TS の取り出し方も同じなので、BMMPX1301 のチューナードライバのうち、この部分はそのまま使えます。
- **違うのはフロントエンドです。** 復調器は TC90532 で、BMMPX1301 で必要だった復調器へのファームウェア転送がありません。手順は Linux の mainline（`tc90522.c`・`tda826x.c`）と対応します。電源は SoC の GPIO で入れます。
- **BS・CS のアンテナへの電源は、この機種からは供給できません**（製品のガイドに明記。端子の電圧も 0 V でした）。電源の要るアンテナは、別に電源を用意してください。
- **導入の手順は [BMMPX1301](BMMPX1301) と同じです。** ファイル名の機種の部分（`sb-tv06-wrip`）だけが違います。
- **カードを使うプログラムは機器の上で動かします。** PC/SC の API で pcscd と話します（SDK の `libpcsclite.a` を静的にリンクする・`pkg-config libpcsclite`）。確かめには `ird-pcsc` が使えます。カードをネットワーク越しに貸す口はありません。
- **カードリーダーで確かめていないこと**: 長い APDU、T=0 のカード、やり取りの最中に抜いたとき。カードの電源を切る手順は無く、使っていない間もカードは通電したままです。
- **CS をネットワークへ出すのは、いまは無理です。** 機器の中で受けるだけなら欠けませんが、HTTP で送ると CPU が足りません。
- **導入して起動しなかったときの戻り道はありません。** ブートローダの対話がロックされていて、解く方法が分かっていないためです。OpenIRD が起動していれば、`sysupgrade` で純正に戻せます。
- **カードスロットは、カードとの読み書きの経路として扱います**（PC/SC のリーダと同じ範囲）。OpenIRD はスクランブル解除を扱いません（[CONTRIBUTING.md](https://github.com/daig0rian/openird/blob/main/CONTRIBUTING.md) §0）。

## 関連する文書

- 仕様: [立ち上げと導入経路](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-bringup.md)・[信号経路の俯瞰](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-signal-flow.md)・[フロントエンド](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-frontend.md)・[カードスロット](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-card-slot.md)
