# 環境セットアップ手順

このドキュメントは、コーディングテスト環境を構築する管理者向けの手順です。  
テスト実行者は、この手順が完了した環境でテストを実行します。

## 前提条件

- Ubuntu/Debian系のLinux環境 (WSL2を含む)
- sudo権限を持つユーザー

## セットアップ手順

### 1. Java

```sh
sudo apt-get update
sudo apt-get install -y default-jdk maven
cd java
mvn install
```

**確認方法:**
```sh
java -version
mvn -version
```

---

### 2. PHP

```sh
sudo apt-get update
sudo apt-get install -y php8.3-cli php8.3-xml php8.3-mbstring php-composer
cd php
composer install
```

**確認方法:**
```sh
php -v
composer --version
```

**トラブルシューティング:**
- `ext-dom` エラーが発生する場合は、`php8.3-xml` がインストールされているか確認してください

---

### 3. Go

```sh
sudo apt-get update
sudo apt-get install -y gccgo-go
cd go
go mod tidy
```

**確認方法:**
```sh
go version
```

---

### 4. JavaScript

```sh
# Node.js のインストール
sudo apt-get update
sudo apt-get install -y nodejs npm

cd javascript
npm install
```

**確認方法:**
```sh
node -v
npm -v
```

---

### 5. TypeScript

```sh
# Node.js のインストール (JavaScriptで実施済みの場合はスキップ)
sudo apt-get update
sudo apt-get install -y nodejs npm

cd typescript
npm install
```

**確認方法:**
```sh
node -v
npm -v
```

---

### 6. Kotlin

```sh
cd kotlin
./gradlew build
```

**確認方法:**
```sh
./gradlew --version
```

**注意:**
- Gradleラッパーが含まれているため、Kotlin/Gradleの個別インストールは不要です

---

### 7. Python

```sh
# Python3 と pip のインストール
sudo apt-get update
sudo apt-get install -y python3 python3-pip

cd python
pip install -r requirements.txt
```

**確認方法:**
```sh
python3 --version
pip --version
```

---

### 8. Ruby

```sh
sudo apt-get update
sudo apt-get install -y ruby-dev build-essential
cd ruby
bundle config set --local path 'vendor/bundle'
bundle install
```

**確認方法:**
```sh
ruby -v
bundle -v
```

**トラブルシューティング:**
- ネイティブ拡張のビルドエラーが発生する場合は、`ruby-dev` と `build-essential` がインストールされているか確認してください
- 権限エラーが発生する場合は、`bundle config set --local path 'vendor/bundle'` を実行してからインストールしてください

---

### 9. Ruby on Rails

```sh
sudo apt-get update
sudo apt-get install -y ruby-dev libsqlite3-dev build-essential
cd ruby-on-rails
bundle config set --local path 'vendor/bundle'
bundle install
bin/rails db:setup
```

**確認方法:**
```sh
ruby -v
bundle -v
bin/rails -v
```

**トラブルシューティング:**
- Rubyと同じトラブルシューティングを参照
- SQLite関連のエラーが発生する場合は、`libsqlite3-dev` がインストールされているか確認してください

---

### 10. Swift

```sh
# Swift は iOS 開発環境が必要なため、ローカル環境での実行はできません
# Python でコード検証を行います

# Python3 のインストール (Python環境で実施済みの場合はスキップ)
sudo apt-get update
sudo apt-get install -y python3
```

**確認方法:**
```sh
python3 --version
python3 swift/test_swift_output.py
```

---

## セットアップ確認

全ての環境が正しくセットアップされているか確認するには、各言語のディレクトリでテストを実行してください。

```sh
# Java
cd java && mvn test && cd ..

# PHP
cd php && composer test && cd ..

# Go
cd go && go test && cd ..

# JavaScript
cd javascript && npm test && cd ..

# TypeScript
cd typescript && npm test && cd ..

# Kotlin
cd kotlin && ./gradlew test && cd ..

# Python
cd python && pytest -v && cd ..

# Ruby
cd ruby && bundle exec rspec && cd ..

# Ruby on Rails
cd ruby-on-rails && bundle exec rspec && cd ..

# Swift
python3 swift/test_swift_output.py
```

すべてのテストが成功すれば、環境セットアップは完了です。

## トラブル時の対応

### 通信エラー

```sh
# パッケージマネージャのキャッシュをクリア
sudo apt-get clean
sudo apt-get update
```

### 依存関係の問題

```sh
# システムパッケージの修復
sudo apt-get install -f
```

### ディスク容量不足

```sh
# 不要なパッケージの削除
sudo apt-get autoremove
sudo apt-get autoclean
```

## 参考情報

各言語のテスト実行手順については、各ディレクトリ内の `README.md` を参照してください。
