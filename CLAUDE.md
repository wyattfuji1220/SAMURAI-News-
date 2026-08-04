# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

「SAMURAIニュース」— HTML / CSS / JavaScript のみで構成する静的サイト（提出用課題）。
ビルドツール・パッケージマネージャ・テストランナーは使用しない。トランスパイルもバンドルも行わないため、**ブラウザがそのまま解釈できる構文のみ**を書くこと（`import` を使う場合は `<script type="module">` が前提）。

## 開発コマンド

ビルド不要。ブラウザで HTML を直接開けば動作確認できる。

```bash
start kadai_008/kadai_008.html
```

**このPCに Python は入っていない**（`python` は Windows ストアのスタブで実体なし）。`python -m http.server` は使えないので注意。Node.js は利用可（`C:\Program Files\nodejs\node.exe`）。

`fetch` や ES モジュールを使う場合は `file://` では動かないためローカルサーバが必要になる。その場合は Node で立てる:

```bash
node -e "const h=require('http'),f=require('fs'),p=require('path'),t={'.html':'text/html;charset=UTF-8','.css':'text/css','.js':'text/javascript','.mp3':'audio/mpeg'};h.createServer((q,s)=>{const c=p.join(process.cwd(),decodeURIComponent(q.url.split('?')[0]));f.stat(c,(e,x)=>{if(e||x.isDirectory())return s.writeHead(404).end();s.writeHead(200,{'Content-Type':t[p.extname(c)]||'application/octet-stream'});f.createReadStream(c).pipe(s)})}).listen(8000,()=>console.log('http://localhost:8000'))"
```

## Git 運用ルール（必須）

**コードを変更したら、そのたびに GitHub へプッシュする。** 変更をローカルに溜めない。

作業ブランチは切らず `main` に直接コミット・プッシュする運用とする。

1ファイルでも編集・追加・削除したら、その作業単位が終わった時点で必ず以下を実行する:

```bash
git add -A && git commit -m "変更内容の要約" && git push origin main
```

- コミットメッセージは日本語で、何を変えたかが分かる具体的な内容にする（「更新」「修正」だけの一語メッセージにしない）。
- ユーザーに「プッシュしますか？」と確認を取る必要はない。変更完了＝プッシュまでが1セット。
- `git push` が拒否された場合は `git pull --rebase origin main` してから push し直す。`--force` は使わない。
- 動作確認が済んでいない変更でもコミットしてよいが、その旨をコミットメッセージに書く。

## 構成

課題ごとに `kadai_XXX` ディレクトリを切り、その中にHTMLと素材を置く。

```
kadai_008/
├── kadai_008.html  8章課題「SAMURAIニュース」
└── ichi.mp3        audioタグで埋め込む音声素材
```

素材は教材リポジトリ https://github.com/TeamSamurai/html-css-basic-sozai から取得する。
課題を追加した際は、このセクションに追記して最新に保つこと。
