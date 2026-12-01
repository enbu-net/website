---
title: はじめる
description: enbu をインストールし、ワークスペースの作成から最初の .env の共有まで試します。
sidebar:
  order: 1
---

enbu をインストールして、手元の `.env` を共有できる状態にします。
用途や他のツールとの違いは、[enbu とは](/ja/about/)を参照してください。
チームの管理者から招待コードを受け取っている場合は、インストール後に[チームへの参加手順](/ja/docs/team/#ワークスペースに参加する)へ進んでください。

<figure class="docs-flow">
<ol>
<li><strong>インストール</strong><span>アプリまたは CLI</span></li>
<li><strong>作成</strong><span>enbu init</span></li>
<li><strong>共有</strong><span>enbu add .env</span></li>
<li><strong>取得</strong><span>enbu pull</span></li>
</ol>
<figcaption>インストールしてワークスペースを作り、共有したいファイルを登録します。ほかの端末では enbu pull で受け取ります。</figcaption>
</figure>

## インストール

コマンドに慣れていない場合は、デスクトップアプリを使うと画面の案内に沿って進められます。
インストーラーは、[enbu のダウンロードページ](/ja/#download)または [GitHub Releases](https://github.com/enbu-net/enbu/releases/latest) から取得できます。

CLI をインストールする場合は、お使いの OS に合わせて次のコマンドを実行します。

**macOS / Linux**

```sh
curl -fsSL https://enbu.net/install.sh | sh
```

**Windows（PowerShell）**

```powershell
irm https://enbu.net/install.ps1 | iex
```

Go を使う場合は、次のコマンドで CLI をインストールできます。

```sh
go install github.com/enbu-net/enbu@latest
```

## ワークスペースを作る

シークレットとメンバーをまとめて管理する単位を **ワークスペース** と呼びます。
チームで最初に使う 1 人だけがワークスペースを作ります。
ほかのメンバーは作らずに、[招待コードで参加](/ja/docs/team/#ワークスペースに参加する)します。

デスクトップアプリでは、GitHub にログインしてプロジェクトのフォルダを開き、**新しいワークスペースを作る** を選びます。
CLI では、プロジェクトのフォルダで次のコマンドを実行します。

```sh
enbu auth login
enbu init
```

ログイン時は、表示されたコードをブラウザで承認します。
Git は必要ありません。
保存先には GitHub Container Registry（GHCR）が提案されます。
フォルダが GitHub のリポジトリなら、そのリポジトリの横に、そうでなければログイン中のアカウントとフォルダ名をもとに保存先を決めます。

別の保存先を使う場合は、`--storage` に URL を指定します。
OCI レジストリと S3 の選択は、[ストレージと移行](/ja/docs/storage/)を参照してください。

`enbu init` は保存先などを `enbu.toml` に書き出し、最初の端末を管理者として登録します。
`enbu.toml` に秘密の値は含まれません。

## ファイルを共有する

enbu では、`.env` も証明書や設定ファイルも同じように扱います。
共有したいファイルを `enbu add` で登録します。

```sh
enbu add .env
```

ファイルを編集したら、`enbu push` で変更を送ります。
送る前に、変更したファイルの一覧を表示して確認します。

```sh
enbu status
enbu push
```

ほかの端末では、`enbu pull` でファイルを受け取ります。
デスクトップアプリでは、**ファイル** の画面から **ファイルを追加** と **変更を上げる** で同じ操作を行えます。

```sh
enbu pull
```

受け取ったファイルは自分だけが読める権限で保存され、`.gitignore` に追加されます。
他の端末を追加する手順は、[チームと権限](/ja/docs/team/)を参照してください。

## FAQ

### SSH 接続先から GitHub にログインできますか？

CLI に表示されたコードを別の端末のブラウザで承認できます。
接続先が Linux の場合は、認証トークンを保存できる TPM か、ロックを解除した OS keyring が必要です。

### Git や GitHub を使っていなくても始められますか？

始められます。
GHCR を使う場合は GitHub のアカウントが必要ですが、Git のリポジトリは不要です。
GitHub のアカウントがない場合は、ほかの OCI レジストリや S3 互換ストレージを `--storage` で指定します。

### GitHub アカウントを切り替えられますか？

複数のアカウントを登録し、`enbu auth switch` で切り替えられます。
`GITHUB_TOKEN` が設定されている場合、GHCR への認証にはそのトークンが優先されます。
