---
title: "Docker ComposeでHermes Agentを使用する"
emoji: "⚕️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["agent","AI","docker","self-host"]
published: false
---

Open Crawは試しませんでしたがHermesはそれよいよいらしいので試してみました。
[公式ドキュメント](https://hermes-agent.nousresearch.com/docs/user-guide/docker?_highlight=docker)に従い行いました。

## 使用環境
試すだけであればlocalのPC上でもdocker composeがあれば動きます。

- raspi5 8GB:
PC上で常に起動させずにスマホなど他のデバイスからも使用できるようにするためです。他にもクラウドホストなども使えます。
- cloudflare tunnel:
サーバーが2重ルータのアクセントポイントに接続されているなどしてPORT公開できない/したくない場合でもトンネルを作ることで指定した所有しているドメインと繋げられます。
- OPENROUTER:
基本すべてのLLMモデルを同価格か安く提供しています。従量課金ですが無料で使えるモデルもありますし、はじめは1$分どのモデルでも無料で使えたりします。


## 入れ方

hermesのためのフォルダを作成しまず`.hermes`フォルダを作成します。

```sh
mkdir -p ~/.hermes
docker run -it --rm \
  -v ~/.hermes:/opt/data \
  nousresearch/hermes-agent setup
```
を実行してhermesをセットアップします。


以下を`docker-compose.yaml`に書き込みます。
```yaml
services:
  hermes:
    image: nousresearch/hermes-agent:latest
    container_name: hermes
    restart: unless-stopped
    command: gateway run
    ports:
      - 8642:8642 # gateway API
      - 9119:9119 # dashboard (only reached when HERMES_DASHBOARD=1)
    volumes:
      - ~/.hermes:/opt/data
    environment:
      - HERMES_DASHBOARD=1
      # Uncomment to forward specific env vars instead of using .env file:
      # - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      # - OPENAI_API_KEY=${OPENAI_API_KEY}
      # - TELEGRAM_BOT_TOKEN=${TELEGRAM_BOT_TOKEN}
    deploy:
      resources:
        limits:
          memory: 4G
          cpus: "2.0"
```

以下を実行して起動します。(2.7GB)
```sh
docker compose up -d
```

