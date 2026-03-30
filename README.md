# 管理栄養士お助けアプリ PWA配布パッケージ

このフォルダをそのまま静的Webホスティングへアップロードすると、URLで開けるPWAとして動作します。

## 同梱ファイル
- `index.html` : PWA化済みの本体
- `manifest.webmanifest` : アプリ情報
- `sw.js` : オフライン用 Service Worker
- `icons/` : ホーム画面追加用アイコン

## 使い方
1. フォルダ内の**すべてのファイルを同じ階層構造のまま**アップロード
2. HTTPSで公開されるホスティングを使う
3. 公開URLをスマホで開く
4. ブラウザの「ホーム画面に追加」または画面内の「ホーム画面に追加」ボタンを使う

## 向いている公開先
- Netlify
- Cloudflare Pages
- GitHub Pages
- Vercel
- Firebase Hosting

## 注意
- PWA機能は通常、`https://` 配信が必要です（`localhost` は例外）
- 保存データは `localStorage` を使うため、**同じブラウザ・同じ端末** 内で保持されます
- 別端末へは自動同期されません

## 更新時
- 内容を更新したら `index.html` 等を上書きアップロード
- 強いキャッシュが残る場合は `sw.js` の `CACHE_NAME` を `v2` などに変更すると反映しやすくなります
