# sbifxt-compose

`sbifxtpy` のコンテナイメージ(`ghcr.io/hrkn/sbifxtpy:latest`)を Docker Compose で運用するための設定リポジトリです。

## 役割

- `compose.yaml` による `sbifxtpy` コンテナ（定期実行用 `crond`）の起動・常駐設定の管理
- 永続データおよび設定ファイル用ディレクトリ（`./data` → `/opt/sbifxt`）のマウント設定
- Git 連携用 SSH 秘密鍵（`./secrets/id_ed25519`）の Docker Secrets マウント設定

## 関連リポジトリ

- [hrkn/sbifxtpy](https://github.com/hrkn/sbifxtpy) (`git@github.com:hrkn/sbifxtpy.git`): SBI FXトレードの Web API を操作し、資産状況の追跡・自動レポート通知・自動決済などを行う本体ライブラリ／CLI およびコンテナイメージのソースリポジトリ
