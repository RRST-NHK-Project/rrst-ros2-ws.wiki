# CI と Docker

`.github/workflows/` に GitHub Actions のワークフローが 2 つあります。

## ROS 2 Jazzy Build（`main_jazzy_build_and_test.yml`）

| 項目 | 内容 |
|---|---|
| 実行タイミング | `main` / `develop` への push、`main` 向けの PR |
| 内容 | `ros:jazzy` コンテナ上で、サブモジュールを含めて `rosdep install` → `colcon build` |
| 結果 | README のバッジ、または GitHub の Actions タブで確認 |

**ビルドが赤（失敗）になったら、最優先で直してください。** 壊れたままだと、後から入った変更が原因なのかどうか切り分けられなくなります。

よくある失敗の原因：
- `package.xml` に依存パッケージを書き忘れた（自分の PC には入っているのでローカルでは通ってしまう）
- サブモジュールの参照先コミットが push されていない（→ [[サブモジュール]]）

## Docker イメージ（`docker-publish.yml`）

| 項目 | 内容 |
|---|---|
| 実行タイミング | `main` 向けの PR（`README.md` だけの変更は除く） |
| 内容 | `dockerfile` でワークスペースをビルドし、GitHub Container Registry に push |
| イメージ | `ghcr.io/rrst-nhk-project/rrst-ros2-ws:latest`（`amd64` / `arm64`） |

注意：このワークフローは **PR を作った時点で** `latest` を上書きします（マージ前でも上書きされる）。

### 使い方

```bash
docker pull ghcr.io/rrst-nhk-project/rrst-ros2-ws:latest
docker run -it --rm --net=host --privileged -v /dev:/dev \
  ghcr.io/rrst-nhk-project/rrst-ros2-ws:latest
```

- `--net=host`：ホスト PC の ROS 2 ノードと通信するため
- `--privileged -v /dev:/dev`：USB シリアル（マイコン）やゲームパッドを使うため

イメージを取得できない場合は、パッケージの公開設定か、`docker login ghcr.io` を確認してください。
