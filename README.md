# いやしのおうち 公式サイト

大阪府大東市の女性専用グループホーム「いやしのおうち」の公式ウェブサイトです。

- 作業フォルダ: `etc/iyashinouchi-site/`
- GitHub: https://github.com/resumecor-lang/iyashinouchi-site

## ファイル構成

```
iyashinouchi-site/
├── index.html        … TOPページ
├── about.html        … ホームのご案内
├── day.html          … 1日の流れ
├── use.html          … ご入居の流れ・費用
├── recruit.html      … 採用情報
├── contact.html      … お問い合わせ
├── css/
│   └── style.css     … 共通スタイル
├── images/           … 手書き風イラスト・マスコット置き場
└── README.md         … このファイル
```

## 反映済み（チラシ確定情報）

- 事業所: いやしのおうち／共同生活援助（女性専用）／定員4名
- 所在地: 〒574-0011 大阪府大東市北条5-8-31
- 最寄り: JR学研都市線「四条畷駅」徒歩約13分（「野崎駅」徒歩約23分）
- TEL: 080-6619-2027（受付 9:00〜18:00／土日祝も可）
- メール: iyashiya.a1@gmail.com
- 開設予定: 2026年11月
- 運営: 株式会社 癒し家（代表：加賀谷 徹／臨床心理士）
- 実費目安: 家賃 39,000円〜、昼食 430円×週8回×4週（任意・13,760円）、敷金0円、家賃補助 −10,000円、合計目安 69,700円〜（昼食なし）／83,460円〜（昼食あり）。人や状況で前後する旨を注記

## まだ手元の情報が必要な箇所

- LINE友だち追加URL
- 施設紹介は手書き風イラスト（写真ではなく SVG／マスコット）
- 採用の給与額（いまは「お問い合わせください」）

キャラクターロゴは TOP（`index.html`）のヘッダーとフッターに入れ済み（`images/logo-capybara.png`）。

## Google検索に出す方法

**済み（Resume 2026-09-15）。** サイト側の準備（`robots.txt` / `sitemap.xml` / 検索用メタ）と Search Console の登録（所有権確認・sitemap・インデックスリクエスト）は終わっています。Google の検索結果に出るまで数日かかることがあります。

あとから手順を見直すときは:

1. https://search.google.com/search-console を開く
2. URLプレフィックス  
   `https://resumecor-lang.github.io/iyashinouchi-site/`
3. 所有権は HTMLタグ（サイトに meta 済み）
4. サイトマップは `sitemap.xml`
5. URL検査でトップを「インデックス登録をリクエスト」

## フォーム（Formspree）

- 送信先: `https://formspree.io/f/xzepkwvy`
- 受信: `iyashiya.a1@gmail.com`
- 初回送信時、Formspree から確認メールが届くことがある。届いたら承認する

## GitHub Pagesでの公開方法

1. https://github.com/resumecor-lang/iyashinouchi-site/settings/pages を開く
2. Source で **Deploy from a branch** を選ぶ
3. Branch を `main`、フォルダを `/ (root)` にして Save
4. 数分後に `https://resumecor-lang.github.io/iyashinouchi-site/` で公開

## ローカルでの確認方法

`index.html` をダブルクリックするだけでブラウザで開けます。
