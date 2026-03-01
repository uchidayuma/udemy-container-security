# Section 4：安全なDockerイメージの作り方（ハンズオン）

このセクションでは、同じアプリケーション（Node.js）を使い、**「脆弱な設定（Before）」**と**「セキュアな設定（After）」**でビルド・実行し、その違いを比較します。

## 1. 事前準備

以下のファイルが `section4` ディレクトリにあることを確認してください。

* `app.js`：シンプルなWebサーバー
* `package.json`：依存関係の定義
* `Dockerfile.ng`：❌ 悪い例（root実行、単一ステージ、重い）
* `Dockerfile.ok`：✅ 良い例（非root、マルチステージビルド、軽量）

---

## 2. コンテナイメージのビルド

カスタム名（`.ng` / `.ok`）のDockerfileを指定して、2種類のイメージを作成します。

### ❌ 悪い例（NG版）をビルド

```bash
docker build -t section4-app:bad -f Dockerfile.ng .

```

### ✅ 良い例（OK版）をビルド

```bash
docker build -t section4-app:good -f Dockerfile.ok .

```

---

## 3. コンテナの起動

それぞれポートを分けて起動します。

```bash
# NG版をポート8081で起動
docker run -d -p 8081:8080 --name app-bad section4-app:bad

# OK版をポート8082で起動
docker run -d -p 8082:8080 --name app-good section4-app:good

```

---

## 4. セキュリティチェック（確認方法）

ここがこのレクチャーの最重要ポイントです。以下の3点を比較してください。

### ① 実行ユーザーの確認（最小権限の原則）

コンテナ内で動いているプロセスの所有者を確認します。

```bash
# ❌ NG版：root と表示される（危険！）
docker exec app-bad whoami

# ✅ OK版：node と表示される（安全）
docker exec app-good whoami

```

### ② 攻撃用ツールの有無（アタックサーフェスの縮小）

マルチステージビルドによって、実行環境に不要なツール（npm）が残っていないか確認します。

```bash
# ❌ NG版：パスが表示される（攻撃者にツールを貸している状態）
docker exec app-bad which npm

# ✅ OK版：何も表示されない（攻撃者の武器を奪っている状態）
docker exec app-good which npm

```

### ③ イメージサイズの比較（効率と安全性）

イメージの軽量化がどれだけ進んだか確認します。

```bash
docker images | grep section4-app

```

* **NG版**：数百MB〜1GB（不要なファイルが多いため）
* **OK版**：数十MB〜100MB台（必要なものだけをコピーしたため）

---

## 5. 後片付け

確認が終わったら、コンテナを停止・削除してください。

```bash
docker stop app-bad app-good
docker rm app-bad app-good

```
