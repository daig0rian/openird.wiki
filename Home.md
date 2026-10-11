OpenIRD は、ネットワーク接続型のチューナー機器のための、オープンで共通のファームウェアです。プロジェクトの説明・スコープ・方針は[リポジトリの README](https://github.com/daig0rian/openird#readme) にあります。

この Wiki には、**機種ごとの話**を置きます。どの機種で何が動くか、どう導入し、どう復旧するかです。

## ページ

- **[対応機種](Supported-Devices)** — 機種ごとの対応状況の一覧
- 機種ごとのページ
  - [BMMPX1301](BMMPX1301)（POE-BR100-YB1）
  - [SB-TV02-WFPL](SB‐TV02‐WFPL)
  - [SB-TV06-WRIP](SB‐TV06‐WRIP)（POE-BR310L-SB1）
  - [SB-TV04-WRIP](SB‐TV04‐WRIP)

## Wiki とリポジトリの分担

| 知りたいこと | 見る場所 |
|---|---|
| どの機種で何が動くか、制約、導入と復旧の手順 | この Wiki |
| どの機種がビルドできるか | リポジトリで `make list-boards` |
| ビルドの前提と手順 | [docs/BUILDING.md](https://github.com/daig0rian/openird/blob/main/docs/BUILDING.md) |
| なぜそう言えるか（観察と検証の記録、機器の仕様） | [docs/specs/](https://github.com/daig0rian/openird/tree/main/docs/specs) |
| 貢献のルール（スコープ・DCO・clean-room） | [CONTRIBUTING.md](https://github.com/daig0rian/openird/blob/main/CONTRIBUTING.md) |

## この Wiki の決まり

- 編集できるのはメンテナだけです。動作報告や訂正は [Issue](https://github.com/daig0rian/openird/issues) で知らせてください。
- 次のものは置きません。リポジトリと同じ線です。
  - 機器から吸い出したダンプ・ファームウェア・ベンダのバイナリ
  - 更新用の鍵とパスワード、およびその取り出し方
  - 限定受信（B-CAS / ARIB のスクランブル解除）に関するもの
  - 個体を識別する情報（MAC アドレス・シリアル番号など）
- 対応状況には、実機で確かめた日を書きます。書いていないことは、確かめていないことです。
