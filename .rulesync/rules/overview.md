---
root: true
targets: ["*"]
description: "Me personal site overview"
globs: ["**/*"]
---

# Me

自己紹介サイト。Hugo で作る。

`AGENTS.md` と各ツール用の rules は `.rulesync/` から `npx --yes rulesync@55.0.0 generate` で作る。`CLAUDE.md` は生成しない。Claude も Grok も `AGENTS.md` を毎回読む。直すときは `.rulesync/` を編集してから生成する。生成物は直接編集しない。

## 言語

やり取りとコミットメッセージは日本語で書く。コミットは粒度を細かくする。

## 開発

構成と手順は [README.md](README.md) を見る。開発サーバーはリポジトリ直下で `hugo server --noHTTPCache`。ページング検証用のダミー記事は `./scripts/manage-dummy.sh` で出し入れする。`content/blog/dummy-*.md` は git に入れない。
