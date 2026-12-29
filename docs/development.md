# 開発・品質確認

ソースからローカルイメージをビルドして利用することもできます。

```sh
docker build -t mizucopo/samba-client:latest .
```

検証では実サーバーや資格情報に接続せず、プロジェクトの smoke test を使います。

```sh
docker buildx build --check --file Dockerfile .
docker buildx build --load --file Dockerfile --tag samba-client-smoke:local .
bash -- tests/docker_smoke.sh samba-client-smoke:local
```

- [Docker のビルド入力と品質検証](docker-build-context.md)

## 変更管理

- [エージェントの作業指針](../AGENTS.md)
  - [プロジェクト固有のルール](../.codex/project.md)
  - [Codex スキルの選び方](agents/skills.md)
  - [README と詳細文書の書き方](agents/readme.md)
  - [用語・設計の参照先](agents/domain.md)
- [変更・PR の進め方](../CONTRIBUTING.md)
  - [Issue の管理](agents/issue-tracker.md)
    - [Issue と PR のラベル](agents/triage-labels.md)
  - [コミットの作成](agents/commits.md)
  - [既存コミットからの PR 作成](agents/create-pr.md)
  - [必須 CI と Codex レビュー](agents/codex-review.md)
