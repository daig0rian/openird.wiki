地上・BS・CS の 3 波に対応した、録画機能付きのネットワークチューナーです。基板側の型番は POE-BR310L-SB1。**OpenIRD のイメージはまだありません。** 調査の段階です。

| | |
|---|---|
| ビルド名（`BOARD`） | まだ無い |
| SoC | Renesas EMMA3SEP（[BMMPX1301](BMMPX1301) と同じ） |
| メモリ / フラッシュ | DDR3 256MB / NAND 128MB（BMMPX1301 と同じ部品） |
| 復調 | Toshiba TC90532XBG |
| チューナ | MaxLinear MxL601RF（地上）・MxL135RF、Philips TDA8263HN（衛星） |
| その他 | Fujitsu MB86H58A（トランスコーダ）、Realtek RTL8192DU（Wi-Fi）、B-CAS カードスロット、USB ホスト 1 口 |
| カーネル | Linux 2.6.27.39（純正） |
| ブートローダ | 純正の U-Boot（対話の入力は実行がロックされている） |

## 状態

| 項目 | 状態 | 確かめた内容 | 日付 |
|---|---|---|---|
| 導入経路 | 確認済み | 純正の更新機構（UPnP）で自作のコンテナを書き込み、再起動後に起動することを確認。書き込みの仕組みと区画の配置は BMMPX1301 と同じ | 2026-09-26 |
| カーネル | 未対応 | この機種の板サポートは、公開されている GPL ソースに入っていない | — |
| ユーザランド | 未対応 | — | — |
| チューナー | 未対応 | — | — |

## 見通し

- **BMMPX1301 の成果を多く使い回せる見込みです。** SoC・NAND・AV の構成が同じです。
- **復調器が違います。** MXL683 ではなく TC90532 で、BMMPX1301 で必要だった復調器へのファームウェア転送がありません。TC90532 は Linux の mainline（`tc90522.c`）に参照があります。
- **板サポートが GPL に入っていない**ので、カーネルの立ち上げには BMMPX1301 より手間がかかります。
- **B-CAS カードスロットがあります。** OpenIRD はスクランブル解除を扱いません（[CONTRIBUTING.md](https://github.com/daig0rian/openird/blob/main/CONTRIBUTING.md) §0）。

## 関連する文書

- 仕様: [立ち上げと導入経路](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-bringup.md)・[信号経路の俯瞰](https://github.com/daig0rian/openird/blob/main/docs/specs/sb-tv06-wrip-signal-flow.md)
