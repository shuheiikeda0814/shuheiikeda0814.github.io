# shuheiikeda0814.github.io

医師・池田周平の個人ホームページ(GitHub Pages で公開)。

- 日本語版: `index.html` → https://shuheiikeda0814.github.io/
- 英語版: `en/index.html` → https://shuheiikeda0814.github.io/en/
- デザイン(共通): `css/style.css`

ビルド不要の素の HTML/CSS だけで構成しているので、HTML ファイルを直接編集すればそのまま反映されます。

## 公開手順(初回のみ)

1. このブランチの内容をデフォルトブランチ(`main`)にマージする
2. リポジトリの **Settings → Pages** を開き、`Build and deployment` の Source が
   `Deploy from a branch` / `main` / `/ (root)` になっていることを確認する
   (`ユーザー名.github.io` という名前のリポジトリは、通常 main に push するだけで自動公開されます)
3. 数分後に https://shuheiikeda0814.github.io/ にアクセスして表示を確認する

## 内容の編集方法

`index.html`(日本語)と `en/index.html`(英語)の 2 ファイルを編集します。
「○○」「20XX」などはすべて仮の内容(プレースホルダー)なので、ご自身の情報に書き換えてください。
HTML 内の `<!-- ... -->` はコメント(画面には表示されません)で、編集のヒントを書いてあります。

主な編集ポイント:

| 箇所 | 内容 |
|---|---|
| `<h1>` 付近 | 氏名(漢字表記もご確認ください)・学位・所属・専門分野 |
| `id="about"` | 自己紹介文 |
| `id="cv"` | 学歴・職歴・資格・所属学会(`<tr><th>年月</th><td>内容</td></tr>` を行単位でコピーして増減) |
| `id="publications"` | 論文・学会発表など(`<li>...</li>` をコピーして増減) |
| `id="contact"` | 公開用メールアドレス・ORCID・researchmap など |
| 「編集用メモ」の青い枠 | 編集が終わったら `<div class="note">...</div>` ごと削除 |

### 顔写真を載せる場合(任意)

1. `images/` フォルダを作り、`portrait.jpg` を置く
2. `index.html` の `<div class="portrait portrait-placeholder">...</div>` を
   `<img class="portrait" src="images/portrait.jpg" alt="池田周平の写真">` に差し替える
3. `en/index.html` では `src="../images/portrait.jpg"` にする(パスが 1 階層深いため)

### 色を変えたい場合

`css/style.css` 冒頭の `--accent: #1a5276;` を好きな色コードに変えるだけで全体の配色が変わります。

## 更新の流れ(2 回目以降)

GitHub 上で直接ファイルを編集(鉛筆アイコン)→ Commit changes で main に保存すれば、数分で公開ページに反映されます。
