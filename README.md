# RADIX・CG HP リニューアル案モックアップ

PLAN.md に基づくトップページのリニューアル案です。
**目的**：①会社の信用を高める ②保守受付を分かりやすくする
**条件**：既存システム連携リンクは現行URLを完全維持、価格・他社比較は記載しない。

## ファイル構成
- `index.html` … トップページのモック（Tailwind CDN・レスポンシブ・スマホメニュー対応）
- `404.html` … GitHub Pages 用 404
- `.nojekyll` … GitHub Pages の Jekyll 処理を無効化（先頭`_`ファイル等を素通し）

## ローカルプレビュー
ダブルクリックでブラウザ表示可能（PHP不要のモック版）。
本番では `index.php` にPHPニュースループを差し戻す前提。

## GitHub Pages で公開する手順

### A. GitHub Desktop を使う場合（最も簡単）
1. https://desktop.github.com/ から GitHub Desktop をインストール
2. `File` → `Add Local Repository` → このフォルダ（`radix-renewal`）を選択
3. 「Create a repository」を選び `Publish` でGitHubへアップロード（Public）
4. GitHub のリポジトリ画面 → `Settings` → `Pages`
5. `Source` を **Deploy from a branch**、Branch を **main / root** に設定 → Save
6. 数十秒後、`https://<ユーザー名>.github.io/radix-renewal/` で公開される

### B. コマンドライン（git）の場合
```bash
cd radix-renewal
git init
git add .
git commit -m "Initial mockup"
git branch -M main
# GitHubで空リポジトリ radix-renewal を作成後
git remote add origin https://github.com/<ユーザー名>/radix-renewal.git
git push -u origin main
```
あとは A.4〜A.6 と同じ。

### 更新の流れ
1. `index.html` を編集して保存
2. GitHub Desktop の場合 → 左下に変更が出るので **Commit** → **Push**
3. コマンドラインの場合 → `git add . && git commit -m "update" && git push`
4. 1〜2分でGitHub Pagesに自動反映

## 本番（radix.ad.jp）への反映時の注意
- このモックは **HTML版**（プレビュー用）。本番サーバーに上げる際は `index.php` として、現行PHPの `<head>` タグ（GA/GTM/ChatPlus等）と**ニュースPHPループ**を組み込む。
- 内部リンクは現行URLのまま記述済み（`/regist/dedicated.html`、`/support/remote.html` 等）。
- 共有 `/css/base.css` は改修しない方針なので、対象ページのみ Tailwind を併用する形でOK。
- FTP/SFTP で本番にあげる前に必ず現行ファイルをバックアップ。`index_new.php` 等の別名で先行アップ → プレビューURLで確認 → 差し替えが安全。

## NG事項（モックでも守っていること）
- 具体的な商品・サービス価格の記載なし
- 同業他社の名称・比較なし
- 既存7系統のシステム連携URLは現行のまま
