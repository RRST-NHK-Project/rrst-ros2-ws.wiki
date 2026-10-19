# SSH 鍵の登録

RRST のリポジトリは、本体・サブモジュールとも **SSH（`git@github.com:...`）で統一**しています。
clone・pull・push のすべてに SSH 鍵が必要です。HTTPS（`https://github.com/...`）では clone しないでください。

## 1. 鍵を作る

すでに `~/.ssh/id_ed25519.pub` がある場合は、作らずに「2. GitHub に登録する」へ進んでください。

```bash
ls ~/.ssh/id_ed25519.pub                          # あれば作成不要
ssh-keygen -t ed25519 -C "your_email@example.com"
```

- 保存場所を聞かれたら、そのまま Enter（既定の `~/.ssh/id_ed25519`）
- パスフレーズは設定を推奨します。共用 PC では**必ず**設定してください

## 2. GitHub に登録する

```bash
cat ~/.ssh/id_ed25519.pub
```

表示された 1 行（`ssh-ed25519 AAAA... your_email@example.com`）をすべてコピーし、
GitHub の [Settings → SSH and GPG keys](https://github.com/settings/keys) → **New SSH key** に貼り付けます。

| 項目 | 入力 |
|---|---|
| Title | どの PC の鍵か分かる名前（例：`lab-desktop`, `my-laptop`） |
| Key type | Authentication Key |
| Key | コピーした公開鍵 |

**`.pub` が付いている方（公開鍵）を登録します。`.pub` なしの秘密鍵は、絶対に人に渡したり貼り付けたりしないでください。**

## 3. 接続を確認する

```bash
ssh -T git@github.com
```

初回は `Are you sure you want to continue connecting (yes/no)?` と聞かれるので `yes` と入力します。
次のように表示されれば完了です。

```
Hi <ユーザー名>! You've successfully authenticated, but GitHub does not provide shell access.
```

## 4. Organization へのアクセス

private リポジトリ（サブモジュールを含む）を取得するには、GitHub Organization
[RRST-NHK-Project](https://github.com/RRST-NHK-Project) のメンバーになっている必要があります。
招待が届いていない場合は、管理者に GitHub のユーザー名を伝えてください。

## HTTPS で clone してしまった場合

作り直さなくても、リモートの URL を SSH に切り替えれば大丈夫です。

```bash
cd ~/ros2_ws/src
git remote set-url origin git@github.com:RRST-NHK-Project/rrst-ros2-ws.git
git remote -v                       # git@github.com:... になっていれば OK
git submodule sync --recursive      # サブモジュールの URL も .gitmodules に合わせる
```

## 複数の PC を使う場合

PC ごとに鍵を作り、それぞれ GitHub に登録してください（1 つの鍵を PC 間でコピーして使い回さない）。
PC を手放したり共用 PC の利用をやめたりするときは、GitHub の設定画面からその鍵を削除します。

## うまくいかないとき

| 症状 | 原因 | 対処 |
|---|---|---|
| `Permission denied (publickey)` | 鍵が未登録、または別の鍵を使っている | 2. の登録を確認。`ssh -vT git@github.com` で、どの鍵を使っているか確認 |
| `ERROR: Repository not found` | Organization のメンバーではない / 権限がない | 4. を確認 |
| 毎回パスフレーズを聞かれる | ssh-agent に鍵が登録されていない | `eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519` |
| 学内ネットワークで 22 番ポートがつながらない | ファイアウォール | 下の設定で 443 番ポート経由にする |

443 番ポート経由にする場合は、`~/.ssh/config` に次を追記します。

```
Host github.com
    Hostname ssh.github.com
    Port 443
    User git
```
