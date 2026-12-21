---
name: record-demo
description: ブラウザの操作を、マウスカーソルと字幕つきの動画（WebM）に録画する。「動作確認を録画して」「操作の動画を撮って」「PR に貼る動画を作って」「デモ動画を作って」と頼まれたときに使う
allowed-tools: Bash(playwright-cli:*)
---

# ブラウザの操作を録画する

`playwright-cli` で画面を操作し、録画する。カーソルと操作名は Playwright が描く。ffmpeg は要らない。
コマンドの詳細は playwright-cli skill の `references/video-recording.md` にある。

## 守ること

- 録画する前に、録画なしで同じ操作を最後まで通す。失敗や迷いを動画に残さないため
- パスワード、トークン、顧客の実データを映さない。ログインは録画を始める前に済ませる
- 動画はリポジトリの外に保存する。コミットしない
- PR や issue への添付は、ユーザーに頼まれたときだけ行う

## 手順

1. **操作を通す**

   ```bash
   playwright-cli -s=demo open <URL>
   playwright-cli -s=demo resize 1280 720
   playwright-cli -s=demo snapshot
   ```

   `snapshot` の ref（`e15` など）で操作する。操作名は動画に出るので、本番では
   `"getByRole('button', { name: '保存' })"` のように、読んで分かる指定を使う。

2. **最初の状態に戻して録画する**

   ```bash
   playwright-cli -s=demo video-start <保存先>/demo.webm --size=1280x720
   playwright-cli -s=demo video-show-actions --duration=800
   playwright-cli -s=demo video-chapter "全角の９９９９を打つ" --duration=2000
   playwright-cli -s=demo click "getByLabel('数量')"
   playwright-cli -s=demo type "９９９９"
   playwright-cli -s=demo video-chapter "欄から離れると半角になる" --duration=2000
   playwright-cli -s=demo press Tab
   playwright-cli -s=demo video-stop
   playwright-cli -s=demo close
   ```

   - `--size` を省くと 800x800 に収まる大きさに縮み、文字が読みにくくなる
   - 字幕には、次に何をするか、何を見てほしいかを書く
   - コマンドの間の待ち時間も録画される。間を詰めたいときは、操作を1つのスクリプトに書き、
     `playwright-cli run-code --filename=<ファイル>` で実行する

3. **確かめて渡す**

   動画のフレームを画像にして、カーソル、字幕、操作の結果が映っていることを見る。
   確かめたら、動画の絶対パスとファイルサイズを伝える。

## PR に添付する（頼まれたとき）

`gh` 2.99 以上で添付できる。

```bash
gh pr comment <番号> --body "<動画の説明>" --attach <保存先>/demo.webm
```

## 起動しないとき

- `Chromium distribution 'chrome' is not found`: `~/.playwright/cli.config.json` がない。dotfiles の `install.sh` を実行するか、`open` に `--browser=chromium` を付ける
- ブラウザがない: `playwright-cli install-browser chromium`
- 共有ライブラリ（`lib*.so`）がない: `playwright-cli install-browser chromium --with-deps`（sudo を使う）
