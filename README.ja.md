# open-webui-ollama

Open WebUI を Docker Compose で起動し、必要に応じてngrok経由で外部公開する構成。

Open WebUI は通常、ホストの`127.0.0.1:3000`に公開する。ngrokを使う場合は、ngrokコンテナからDocker内部ネットワーク経由でも到達できる。
ngrok 側では Google OAuth などの前段認証を使い、Open WebUI 側では通常のログイン機構を使う。

また、Ollama も Compose に統合し、モデル・Open WebUI の会話履歴・ユーザー設定を名前付きボリュームに保存する。

## 構成概要

```text
Internet
  ↓
ngrok
  ↓
ngrok Google OAuth / Traffic Policy
  ↓
ngrok container
  ↓ Docker internal network
Open WebUI container
  ↓ Docker internal network
Ollama container
```

## ディレクトリ構成

```text
open-webui-ollama/
├── compose.yml
├── compose.gpu.yml
├── .env.example
├── .gitignore
├── docker/
│   └── docling/Dockerfile
├── config/
│   ├── litellm/config.yaml
│   ├── ngrok/ngrok-policy.example.yml
│   ├── postgres/init/01-pgvector.sql
│   └── searxng/settings.yml
├── README.md
├── README.ja.md
└── LICENSE
```

## Compose ファイル

`compose.yml` は CPU 対応の共通構成です。NVIDIA GPU を使う場合は `compose.gpu.yml` を override として重ねます。Doclingは初回起動時にカスタムイメージをビルドし、日本語用Tesseractデータを追加します。
イメージは再現性のため、検証時点の digest に固定しています。更新時は digest を意図的に更新してください。

```bash
# CPU 構成（ngrok なし）
docker compose up -d --build

# GPU 構成（ngrok なし）
docker compose -f compose.yml -f compose.gpu.yml up -d --build

# GPU 構成 + ngrok
docker compose --profile ngrok -f compose.yml -f compose.gpu.yml up -d --build

# GPU 構成 + ngrok + Uptime Kuma
docker compose --profile ngrok --profile monitoring \
  -f compose.yml -f compose.gpu.yml up -d --build
```

GPU 構成では NVIDIA Container Toolkit が必要です。ngrok と Uptime Kuma は profile のため、必要な profile を指定した場合だけ起動します。LiteLLM とバックアップサービスは通常構成で起動します。

GPU 構成では、Docling もCPU専用イメージからCUDA 12.8イメージへ切り替わり、GPUを使用します。

ngrokを使わない場合は、ブラウザで [http://127.0.0.1:3000](http://127.0.0.1:3000) を開く。localhost限定公開のため、別の端末からアクセスする場合は`compose.yml`のホストバインドアドレスを変更する。

Docling のOCRエンジンにはTesseractを使用し、日本語（`jpn`）と英語（`eng`）を指定しています。Tesseract自体はCPUで動作しますが、Doclingの対応する他のパイプラインモデルではGPUが使用されます。

Open WebUI のメインデータベースには PostgreSQL を使用します。PostgreSQL のデータは `postgres-data` ボリュームに保存され、Open WebUI のアップロードファイルやローカルベクトルデータなどは引き続き `open-webui` ボリュームに保存されます。

`DATABASE_URL`、`POSTGRES_PASSWORD`、`WEBUI_SECRET_KEY` は `.env` で設定してください。パスワードに `@`、`:`、`/` などを含める場合は、`DATABASE_URL` 内では URL エンコードが必要です。

## .env

```env
NGROK_AUTHTOKEN=your-ngrok-authtoken
NGROK_DOMAIN=your-subdomain.ngrok-free.app
OPENAI_API_KEY=
SEARXNG_SECRET=長いランダム文字列
WEBUI_SECRET_KEY=長いランダム文字列
POSTGRES_DB=open_webui
POSTGRES_USER=open_webui
POSTGRES_PASSWORD=長いランダム文字列
DATABASE_URL=postgresql://open_webui:パスワード@postgres:5432/open_webui
LITELLM_MASTER_KEY=sk-長いランダム文字列
BACKUP_INTERVAL_SECONDS=86400
BACKUP_RETENTION_DAYS=14
DOCLING_OMP_NUM_THREADS=2
DOCLING_MKL_NUM_THREADS=2
```

`.env.example` をコピーして値を設定する。`NGROK_DOMAIN` は ngrok profile を使う場合に必要。

## .gitignore

```gitignore
.env
```

`.env` には ngrok の authtoken などを置く。
`.env` と実運用用の `ngrok-policy.yml` は秘密情報・個人情報を含むため、Git にコミットしない。

`config/ngrok/ngrok-policy.example.yml` をコピーし、許可するメールアドレスを設定してから `ngrok-policy.yml` を作成する。

`LITELLM_MASTER_KEY` は LiteLLM の接続キーです。`BACKUP_INTERVAL_SECONDS` と `BACKUP_RETENTION_DAYS` はバックアップ周期と保持日数です。

## ngrok-policy.yml

Google OAuth で特定の Google アカウントだけ許可する例。

```yaml
on_http_request:
  - actions:
      - type: oauth
        config:
          provider: google

  - expressions:
      - "!(actions.ngrok.oauth.identity.email in ['your-email@gmail.com'])"
    actions:
      - type: deny
```

`your-email@gmail.com` は許可したい Google アカウントに置き換える。

ngrok 側の OAuth は Open WebUI のログインを置き換えるものではない。
この構成では、ngrok OAuth は公開 URL の境界防御として使い、Open WebUI 側の通常ログインはアプリ内ユーザー管理として使う。

## Ollama と永続化

Ollama は `ollama` コンテナとして起動し、モデルを `ollama:/root/.ollama` に保存する。
Open WebUI からは Docker 内 DNS の `http://ollama:11434` で接続するため、Ollama の API ポートをホストへ公開しない。

Open WebUI の会話履歴、ユーザー、設定などは `open-webui:/app/backend/data` に保存される。
通常のコンテナ再起動や `docker compose up -d` による再作成ではデータは消えない。
ただし、ボリュームを削除する `docker compose down -v` は実行しないこと。

初回起動後にモデルを取得する:

```bash
docker compose exec ollama ollama pull <モデル名>
docker compose exec ollama ollama list
```

### ホスト側で取得済みのモデルを移行する場合

ホスト側 Ollama のモデルディレクトリ（通常は `~/.ollama`）を、Compose のボリュームへコピーする。
ホスト側 Ollama を停止してから実行する。

```bash
docker compose down
docker run --rm \
  -v "$HOME/.ollama:/from:ro" \
  -v "$(basename "$PWD")_ollama:/to" \
  alpine sh -c 'cp -a /from/. /to/'
docker compose up -d
```

プロジェクト名を変更している場合は、`docker volume ls` で実際のボリューム名を確認してコピー先を置き換える。

## PostgreSQL への切り替え

この Compose 構成は PostgreSQL を使用します。ただし、既存の SQLite (`webui.db`) のチャット履歴は、`DATABASE_URL` を変更するだけでは PostgreSQL へ移行されません。切り替え直後の PostgreSQL は空のデータベースです。

既存データを保持する場合は、必ず次の順で作業します。

1. Open WebUI を停止する
2. `open-webui` ボリュームと `webui.db` をバックアップし、バックアップを検証する
3. PostgreSQL を起動する
4. SQLite から PostgreSQL へデータを移行する
5. PostgreSQL 側で Open WebUI を起動し、ユーザー・チャット・設定を確認する

バックアップ例:

```bash
mkdir -p backups
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml down
sudo docker run --rm \
  -v open-webui-ollama_open-webui:/data:ro \
  -v "$PWD/backups:/backup" \
  alpine tar czf /backup/open-webui-$(date +%Y%m%d-%H%M%S).tar.gz -C /data .
```

DB 種別をまたぐ移行は、Open WebUI の公式手順に従ってオフラインで実施してください。移行処理を誤るとデータベースを破損する可能性があるため、バックアップなしで `alembic stamp` などを実行しないでください。

移行完了後の起動:

```bash
sudo docker compose --profile ngrok \
  -f compose.yml -f compose.gpu.yml up -d
sudo docker compose logs -f open-webui
```

既存履歴が不要な場合は、PostgreSQL を空の状態で起動するだけで構いません。`docker compose down -v` は SQLite のバックアップを確認した後にだけ使用してください。

この構成で既存の SQLite 履歴を使わずに新規開始する場合は、移行作業は不要です。PostgreSQL の `postgres-data` ボリュームが新規作成され、Open WebUI は新しいユーザー・チャット DB として起動します。旧 `open-webui` ボリュームはアップロードファイルなどを残すため、そのまま保持できます。

### pgvector

PostgreSQL は `pgvector/pgvector:pg16` を使用し、初回 DB 作成時に `vector` 拡張を有効化します。Open WebUI では `VECTOR_DB=pgvector` と `PGVECTOR_DB_URL` を設定しています。

既存の `postgres-data` ボリュームを使用する場合、初期化 SQL は再実行されません。必要なら次で確認・有効化します。

```bash
sudo docker compose exec postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c 'CREATE EXTENSION IF NOT EXISTS vector;'
```

## バックアップ自動化

`backup` サービスは、デフォルトで24時間ごとに以下を `backup-data` ボリュームへ保存します。

- PostgreSQL のカスタム形式 dump
- Open WebUI のデータとアップロードファイル
- Docling のデータ

```bash
sudo docker compose logs -f backup
sudo docker volume inspect open-webui-ollama_backup-data
```

これは同一ホスト内のバックアップです。ディスク故障対策として、`backup-data` の内容を定期的に別ディスクまたは S3 互換ストレージへコピーしてください。Ollama のモデルはサイズが大きいため自動バックアップ対象外とし、必要なモデルを `ollama pull` で再取得する運用にしています。

## LiteLLM

LiteLLM は標準の OpenAI 互換ゲートウェイです。Open WebUI は `http://litellm:4000/v1` に接続し、LiteLLM が `config/litellm/config.yaml` に従って Ollama、OpenAI、Anthropic へ振り分けます。

現在の `config/litellm/config.yaml` には、ローカル Ollama の `qwen3:14b`、OpenAI、Anthropic の例を登録しています。実際に使用するモデルが異なる場合は、設定ファイルのモデル名を変更してください。

## 監視（Uptime Kuma）

Uptime Kuma は `monitoring` profile で起動し、ホストの `127.0.0.1:3001` だけに公開します。

```bash
sudo docker compose --profile monitoring up -d
```

初期設定後、同じ Docker ネットワーク内の監視対象として以下を登録できます。

```text
Open WebUI: http://open-webui:8080/health
Ollama:     http://ollama:11434/api/tags
SearXNG:    http://searxng:8080/search?q=healthcheck&format=json
Docling:    http://docling:5001/health
```

## NVIDIA Docker runtime

Open WebUI の CUDA イメージを GPU 対応で動かすため、NVIDIA Container Toolkit が必要。

ホスト側で NVIDIA GPU が見えることを確認:

```bash
nvidia-smi
```

Docker から GPU が見えることを確認:

```bash
sudo docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

失敗する場合は、Docker runtime を設定する。

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

再確認:

```bash
sudo docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

## 起動

```bash
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml up -d
```

状態確認:

```bash
sudo docker compose ps
```

期待値:

```text
open-webui-1       running
ollama-1           running
ngrok-1            running
```

ログ確認:

```bash
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml logs -f open-webui
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml logs -f ngrok
```

## 停止

```bash
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml down
```

Open WebUI のデータも削除する場合のみ:

```bash
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml down -v
```

通常運用では `-v` を付けない。

## 更新

イメージ更新:

```bash
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml pull
sudo docker compose --profile ngrok -f compose.yml -f compose.gpu.yml up -d
```

不要イメージの削除:

```bash
sudo docker image prune
```

## 疎通確認

### Open WebUI の内部疎通

ngrok と Open WebUI は同じ Docker network にいる必要がある。

```bash
sudo docker inspect "$(sudo docker compose ps -q open-webui)" \
  --format '{{range $name, $_ := .NetworkSettings.Networks}}{{$name}}{{"\n"}}{{end}}'

sudo docker inspect "$(sudo docker compose --profile ngrok ps -q ngrok)" \
  --format '{{range $name, $_ := .NetworkSettings.Networks}}{{$name}}{{"\n"}}{{end}}'
```

期待値:

```text
`docker compose config` で確認したネットワーク名
```

ネットワーク名は Compose プロジェクト名に応じて自動生成される。固定サブネットや固定ゲートウェイは指定していない。

Open WebUI に Docker network 内からアクセスできるか確認:

```bash
NETWORK=$(sudo docker inspect "$(sudo docker compose ps -q open-webui)" \
  --format '{{range $name, $_ := .NetworkSettings.Networks}}{{$name}}{{end}}')
sudo docker run --rm --network "$NETWORK" curlimages/curl:latest \
  -I http://open-webui:8080/
```

期待値:

```text
HTTP/1.1 200 OK
```

### Open WebUI から Ollama への疎通

Compose 内の Ollama コンテナが起動しているか確認:

```bash
sudo docker compose ps ollama open-webui
```

Ollama API に到達できるか確認:

```bash
sudo docker compose exec open-webui getent hosts ollama
sudo docker compose exec open-webui curl -fsS http://ollama:11434/api/tags
```

モデル一覧 JSON が返り、`ollama` が healthy なら成功。

## 外部アクセス

ngrok のドメイン（`.env` の `NGROK_DOMAIN`）:

```text
https://${NGROK_DOMAIN}
```

アクセス時の流れ:

```text
Google OAuth
  ↓
Open WebUI login
  ↓
Open WebUI
```

## トラブルシュート

### Docker API permission denied

症状:

```text
permission denied while trying to connect to the docker API at unix:///var/run/docker.sock
```

一時対応:

```bash
sudo docker compose up -d
```

恒久対応:

```bash
sudo usermod -aG docker $USER
newgrp docker
docker ps
```

注意: `docker` グループは実質 root 相当の権限を持つ。

### failed to discover GPU vendor from CDI

症状:

```text
failed to discover GPU vendor from CDI: no known GPU vendor found
```

対応:

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
sudo docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

### ERR_NGROK_8012

ngrok は起動しているが、upstream の Open WebUI に接続できない状態。

確認:

```bash
sudo docker compose ps
```

Open WebUI が healthy になるまで待つ。

```bash
sudo docker run --rm \
  --network open-webui-ollama_webui-net \
  curlimages/curl:latest \
  -I http://open-webui:8080/
```

これが通るなら、Docker network と Open WebUI は正常。

ngrok の実際の起動コマンドを確認:

```bash
sudo docker inspect "$(sudo docker compose --profile ngrok ps -q ngrok)" \
  --format '{{json .Config.Cmd}}'
```

期待値:

```json
[
  "http",
  "--url=${NGROK_DOMAIN}",
  "--traffic-policy-file=/etc/ngrok/ngrok-policy.yml",
  "http://open-webui:8080"
]
```

`open-webui:8080` ではなく、`http://open-webui:8080` とスキーム付きで指定する。

traffic policy が原因か切り分ける場合は、一時的に `--traffic-policy-file` を外して起動する。

### Ollama に接続できない

```bash
sudo docker compose logs ollama
sudo docker compose ps ollama
```

GPU 周りのエラーが出る場合は、NVIDIA Container Toolkit と Docker の GPU 設定を確認する。モデルが未取得の場合は、次のコマンドで取得する。

```bash
sudo docker compose exec ollama ollama pull <モデル名>
```

## 設計上の注意

* Open WebUI の `8080` はコンテナ内部ポートであり、ホスト側の `8080` とは競合しない。
* この構成では `ports:` を使っていないため、Open WebUI はホスト側ポートに公開されない。
* Open WebUI には ngrok コンテナ経由でのみアクセスする。
* Ollama は Compose 内ネットワークだけに接続し、ホストのポートへ公開しない。
* Ollama のモデルは `ollama` ボリューム、Open WebUI のデータは `open-webui` ボリュームに保存する。
* `.env` はコミットしない。
* Open WebUI の通常ログインを残し、ngrok OAuth は前段の境界防御として使う。
