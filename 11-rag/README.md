# RAG

DoclingとQdrantをまとめた文書処理・ベクトル検索stack。

- Docling: 文書変換APIとUIを提供する。
- Qdrant: Open WebUIなどから利用するベクトル検索databaseを提供する。

QdrantはhostのTCP port `31101`でAPIを公開し、`QDRANT_API_KEY`による認証を要求する。Compose network内のserviceは従来どおり`http://qdrant:6333`で接続する。

## Docling資材の準備

Doclingはhost上の次の資材をread-onlyで利用する。

- `/srv/docling/`: `Download-Docling.ps1`で取得したHugging Faceのmodel repository。
- `/srv/docling/tesseract/`: 英語・日本語のTesseract traineddata。

Docling Serve v1.41.0の既定VLMはGranite Docling v2 500Mである。旧Granite Docling 258Mはコード・数式処理用、SmolVLMは画像説明用として引き続き取得する。

オンライン端末のrepository rootで実行する。

```powershell
# 配布用treeをout/doclingへ取得する。
.\scripts\Download-Docling.ps1 -OutputDir out
```

期待結果:

- `out/docling/`直下にレイアウト、表、画像分類、コード・数式用のmodel directoryと、Docling Serve v1.41.0の既定VLM用の`ibm-granite--granite-docling-v2-500m`が作成される。
- `out/docling/tesseract/`に`eng`、`jpn`、`jpn_vert`、`osd`、`script/Japanese`、`script/Japanese_vert`のtraineddataが作成される。
- traineddataのSHA-256検証が成功する。

失敗条件:

- `hf`を利用できない、またはHugging Faceからmodelを取得できない。
- traineddataのdownloadまたはSHA-256検証に失敗する。
- airgap serverへ資材を転送した後、bind mount元のdirectoryまたはfileが不足する。

## 起動

repository rootで実行する。

```bash
# RAG stackを起動する。
sudo docker compose --env-file .env --profile rag up -d
```

期待結果:

- `docling`が`http://${PUBLIC_HOST}:31100`で応答する。
- `qdrant`がhostの`http://${PUBLIC_HOST}:31101`とCompose network内の`http://qdrant:6333`で応答する。
- `docling`と`qdrant`がhealthyになる。
- Doclingがbind mountしたmodelを起動時に読み込む。

失敗条件:

- Doclingのmodel cache初期化またはdownloadで起動が止まる。
- `/srv/docling/`のmodel directoryまたは`/srv/docling/tesseract/`が存在しない。
- Qdrantが`11-rag/qdrant/config.yaml`を読み込めない。
- hostの`31100`または`31101` portが他processと競合する。

## 確認手順

repository rootで実行する。

```bash
# rag profileのcontainer状態を確認する。
sudo docker compose --env-file .env --profile rag ps

# .envのAPI keyと接続先hostを現在のshellに読み込む。
set -a; . ./.env; set +a

# hostからDoclingのhealth endpointを確認する。
curl -fsS -H "X-Api-Key: ${DOCLING_SERVE_API_KEY}" "http://${PUBLIC_HOST:-localhost}:31100/readyz" >/dev/null

# Docling container内からDoclingのhealth endpointを確認する。
sudo docker compose --env-file .env --profile rag exec docling curl -fsS -H "X-Api-Key: ${DOCLING_SERVE_API_KEY}" http://127.0.0.1:5001/readyz >/dev/null

# Docling containerがhost側modelをread-only mountしていることを確認する。
sudo docker compose --env-file .env --profile rag exec docling findmnt -T /opt/app-root/src/.cache/docling/models -o TARGET,SOURCE,OPTIONS

# Docling containerで利用可能なTesseract言語を確認する。
sudo docker compose --env-file .env --profile rag exec docling tesseract --list-langs

# Docling containerからQdrantのhealth endpointを確認する。
sudo docker compose --env-file .env --profile rag exec docling curl -fsS -H "api-key: ${QDRANT_API_KEY}" http://qdrant:6333/readyz >/dev/null

# Docling containerからQdrantのcollection一覧APIを確認する。
sudo docker compose --env-file .env --profile rag exec docling curl -fsS -H "api-key: ${QDRANT_API_KEY}" http://qdrant:6333/collections

# hostへ公開したQdrantのcollection一覧APIを確認する。
curl -fsS -H "api-key: ${QDRANT_API_KEY}" "http://${PUBLIC_HOST:-localhost}:31101/collections"
```

期待結果:

- `docling`と`qdrant`が`healthy`になる。
- Doclingの`readyz`がHTTP 200を返す。
- model mountのoptionに`ro`が含まれる。
- Tesseract言語一覧に`eng`、`jpn`、`jpn_vert`、`osd`、`script/Japanese`、`script/Japanese_vert`が含まれる。
- Qdrantの`readyz`がHTTP 200を返す。
- Qdrantの内部・host公開双方のcollection一覧APIがJSONを返す。

失敗条件:

- `docling`または`qdrant`が再起動を繰り返す。
- Doclingの`readyz`がHTTP 200を返さない。
- DoclingのAPI key不一致によりHTTP 401になる。
- model mountがread-onlyではない。
- 必要なTesseract言語が表示されない。
- QdrantのAPI key不一致によりHTTP 401になる。
- `docling` containerから`qdrant:6333`を名前解決できない。
- HostからTCP port `31101`へ接続できない。

## rollback

```bash
# RAG stackを停止する。
sudo docker compose --env-file .env --profile rag down
```

期待結果:

- `docling`と`qdrant`が停止する。
- `/srv/docling/`の資材とnamed volumeは削除されない。

失敗条件:

- `docker compose down`が非ゼロ終了する。

## References

- [Docling Serve v1.41.0](https://github.com/docling-project/docling-serve/releases/tag/v1.41.0)
- [Docling Serve v1.41.0の既定モデル設定](https://github.com/docling-project/docling-serve/blob/v1.41.0/docling_serve/settings.py)
- [Docling model prefetching and offline usage](https://docling-project.github.io/docling/usage/advanced_options/#model-prefetching-and-offline-usage)
- [Docling CLI reference](https://github.com/docling-project/docling/blob/main/docs/reference/cli.md#docling-tools-models)
- [Docling model catalog](https://github.com/docling-project/docling/blob/main/docs/usage/model_catalog.md)
- [Tesseract tessdata_best](https://github.com/tesseract-ocr/tessdata_best)
