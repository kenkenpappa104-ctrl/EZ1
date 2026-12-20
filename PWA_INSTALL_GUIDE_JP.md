# EZ 〜Evolution Zoo〜 個人用PWA インストール手順

このフォルダ一式をそのまま静的サイトとして公開すると、iPhone・Android・PCでアプリのようにホーム画面から全画面で遊べるようになります。

## 1. 一番かんたんな公開方法（無料・2分）
PWA（Service Worker）は **HTTPS** または **localhost** 上で動作します。

- **Netlify Drop（アカウント作成だけでドラッグ＆ドロップ公開）**
  1. `ez_evolution_zoo_pwa` フォルダごと Netlify Drop にドロップ
  2. 発行された `https://〜.netlify.app` のURLをスマホで開く
- **GitHub Pages / Cloudflare Pages** を使う場合も、フォルダの中身（`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, `assets/`）をそのままルートに配置するだけです。

※ ローカルPCで確認する場合：
```bash
cd ez_evolution_zoo_pwa
python3 -m http.server 8080
```
ブラウザで `http://localhost:8080` を開くと動作します。

## 2. ホーム画面への追加方法

### iPhone（Safari）
1. 公開したURLを **Safari** で開く
2. 下部の **共有ボタン（四角に上矢印）** をタップ
3. **「ホーム画面に追加」** → **「追加」**
4. 以降はホーム画面のアイコンから全画面で起動します

### Android（Chrome）
1. 公開したURLを **Chrome** で開く
2. 画面右下の **「📲 アプリとして追加」** ボタン、または右上メニュー **⋮** → **「ホーム画面に追加 / アプリをインストール」** をタップ

### PC（Chrome / Edge）
1. アドレスバー右端の **インストールアイコン** をクリック

## 3. オフライン動作とセーブデータについて
- 一度開いたUI・ロゴ・動物画像は端末にキャッシュされ、オフラインでも軽快に動きます。
- 進行データはこの端末のブラウザ保存領域（`localStorage`）に保存されます。更新時は `sw.js` の `CACHE_NAME` の番号を上げてください。
