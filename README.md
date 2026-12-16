# シャマル蘇我 ネイル訴求LP

[確認用プレビュー](https://miho-nakano-commits.github.io/shamal-nail-lp/) · [GitHubリポジトリ](https://github.com/miho-nakano-commits/shamal-nail-lp)

アイボリーとくすみピンクを基調に、紙の質感、細い植物の線画、曲線で切り抜いた写真を組み合わせています。最大768pxの縦長レイアウトで、画面幅に合わせて写真と本文の重なりや配置が変わります。

## ファイル

| ファイル | 内容 |
| --- | --- |
| `index.html` | LP本体。8つのセクション、FAQ、4か所の予約リンク、SEO・OGP設定 |
| `style.css` | 768pxの表示幅、配色、文字組み、レイアウト |
| `img/` | 生成写真13枚、公式サイトのロゴ画像、SVG5点 |
| `.nojekyll` | GitHub Pagesで静的ファイルをそのまま配信 |
| `README.md` | この編集・公開ガイド |

## 編集と更新

1. フォルダ内の `index.html` をブラウザで開くとローカルで確認できます。必要に応じて、このフォルダで `python3 -m http.server 8080` を実行し、[ローカルプレビュー](http://localhost:8080/)を開いてください。
2. 本文は `index.html` のセクションコメント、配色は `style.css` 冒頭の変数が目印です。画像は `img/` に入れ、相対パス、縦横の寸法、altを記載します。
3. 漫画が完成したら、`index.html` の `.story-panels` 内に画像を追加します。分割する場合も読む順番に並べ、各画像に寸法と内容に合うaltを設定してください。
4. 変更ブランチからプルリクエストを作成し、レビュー後に `main` にマージします。Pagesの公開元は `main` のルートです。Actionsの「pages build and deployment」が成功したら、確認用URLで表示を確認してください。[GitHub Pagesの公開元設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 共同編集とCodex連携

1. リポジトリ所有者が **Settings → Collaborators → Add people** から、担当者のGitHubユーザー名を指定して招待します。
2. 担当者が招待を承認すると、編集やプルリクエストの作成ができます。[GitHubの共同編集者招待手順](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)
3. Codexで編集する場合、担当者が自身のGitHubを接続し、このリポジトリを選択します。選択対象が制限されている場合は、GitHub側のCodexコネクタ設定で `shamal-nail-lp` へのアクセスを許可します。Codexデスクトップでは、クローンしたフォルダをプロジェクトとして開く方法も使えます。

## 本番化前の確認

- ネイルの作業・学習内容、工賃の金額と支給条件、利用条件、受給者証の取得サポートを事業所で確認してください。
- CTAは参考LPと同じTimeRexを使用しています。予約ページの表示名は「就労支援B型事業所シャマル　利用者面談」です。ネイルの説明会予約にも同じ受付を使うか確認してください。
- 漫画の差し込み後に通読とサイズを確認してください。利用者様の声3名分は参考LP掲載の文面です。
- 確認用のHTMLには検索除外用の `noindex, nofollow` を設定しています。本番公開時に掲載内容、予約先、OGPのURL、検索設定を更新してください。

## 画像素材

| ファイル | 配置・内容 |
| --- | --- |
| `main-visual.webp` | ファーストビュー・SNS共有用。笑顔でネイルチップに模様を描く人物 |
| `nail-tips.webp` | ファーストビュー。完成したネイルチップ |
| `nail-tools.webp` | ファーストビュー。ネイル用品 |
| `feature-01.webp` | 技術指導を受ける様子 |
| `feature-02.webp` | チップを梱包する作業 |
| `feature-03.webp` | 作品の完成を喜ぶ様子 |
| `feature-04.webp` | 初心者へのサポート |
| `feature-05.webp` | スタッフとの相談 |
| `skill-01.webp` | 基礎知識・教材と道具 |
| `skill-02.webp` | ネイルケア |
| `skill-03.webp` | ネイルデザイン |
| `skill-04.webp` | ネイルアート |
| `skill-05.webp` | ネイルチップ制作 |
| `logo.png` | シャマル公式サイトの画像をそのまま使用 |
| `check.svg` | 対象者リストのチェックマーク |
| `calendar.svg` | 予約ボタンのカレンダー |
| `sparkle.svg` | ファーストビューの装飾 |
| `botanical.svg` | 植物の線画 |
| `paper-grain.svg` | 背景に重ねる紙の質感 |

写真はCodexの組み込み画像生成で13枚を個別に作成し、WebPに圧縮しています。[シャマル公式ロゴ画像](https://shamal.jp/shamal-icon.png) · [構成・利用者様の声・予約導線の参照元](https://shamal.jp/LP3/)

<details>
<summary>画像生成プロンプト</summary>

補助写真の生成では、各素材の指示文に以下の共通指示を加えました。ファーストビューのメイン写真は一覧にある指示文で再生成しました。

> Photorealistic original editorial photography for a mobile landing page about learning nail work at a Japanese vocational support center. Soft clear natural window daylight, sophisticated ivory, oak, warm greige and dusty mauve palette, true skin tones and plausible nail practice tools, welcoming ordinary workshop, simple quiet background, no luxury salon atmosphere, no watermarks, no logos, no legible text, standalone photo only. Make the visual instantly readable on a small screen.

- `main-visual.webp` — Create a single original photorealistic horizontal 3:2 luxury Japanese beauty-magazine editorial photograph for the first view of a nail-making vocational support landing page. Bright airy warm ivory daylight, soft peach shadows, subtle dried cream flowers at far right, pale knit cream sleeves, realistic skin. A smiling adult Japanese woman, hair softly tied back with loose bangs, in an intimate three-quarter angle looking downward to her left, visibly enjoying painting a small pink practice nail on a short brass display stand with a fine brush. Gentle warm spontaneous smile and softly happy eyes. Wide ad composition: large visible face in the upper right, around 75% across, hands and brush at 65–80% across and center-lower; keep both the entire face and the activity visible, with the action and face arranged close enough to preserve in a right-side crop. Leave the left 38% quiet, seamless warm white linen and window bokeh, gently fading to off-white and suitable for overlaid Japanese text added later by the web editor. Tight fashion portrait, face and hands large enough to recognize at 320 px. Natural fingers and believable nail tools, one nail tip only on its stand. Elegant, warm, subtle blush colors. Photo only: absolutely no text, border, caption, graphic layout, logo or watermark.
- `nail-tips.webp` — Square top-down still life of a set of five finished press-on nail tips on an ivory ceramic dish, sophisticated sheer mauve, translucent beige, tortoiseshell and subtle gold flecks, compact flat lay.
- `nail-tools.webp` — Square still life of clean nail workshop equipment on an oatmeal cloth: one file, small brush, closed unbranded gel bottles and clear swatch fan. Tidy diagonal arrangement, simple sparse composition.
- `feature-01.webp` — Wide shot of a Japanese woman staff member seated beside an adult Japanese male learner, demonstrating detailed work on a single artificial practice tip at a pale wooden table in an everyday vocational support workshop.
- `feature-02.webp` — Wide top-down view of an adult worker arranging uniform finished mauve-colored press-on nails into a small kraft order box, clear row of naturally sized press-on nails and packing paper.
- `feature-03.webp` — Wide documentary portrait of an adult Japanese woman in a muted greige apron with an understated proud smile, looking down at a finished small set of nail tips on an oak practice table.
- `feature-04.webp` — Square documentary image of staff at a Japanese vocational workshop giving individual guidance to a beginner, two Japanese adults, pointing at a paper worksheet on a table with a small swatch fan.
- `feature-05.webp` — Square documentary image of a supportive one-on-one consultation at a modest vocational facility, Japanese male participant and Japanese woman staff member warmly talking across a table, notebook and pen, candid side angle.
- `skill-01.webp` — Square close overhead view of a practical introductory nail study desk, an unlabelled clean diagram of a nail cross section, clear practice fingernail tips, a nail file, pencil and notebook. No hands, no readable text.
- `skill-02.webp` — Square medium macro of nail care practice, a nail technician gently filing the free edge of one short natural unpolished nail, only naturally positioned human hands and a beige emery board visible. No extra fingers or broken tools.
- `skill-03.webp` — Square close overhead composition of color swatch sticks arranged beside tiny gold nail charms and a cream sheet with simple color tests in greige and muted plum, laid out to plan a new design.
- `skill-04.webp` — Square medium macro photograph of fine brush painting a single minimal cream wavy line on a mauve artificial nail tip secured on a small brass nail stand. Brush held from frame edge, include realistic grip and scale.
- `skill-05.webp` — Square hands-in-action photograph of tweezers positioning one finished greige press-on nail in a aligned 5-piece set on a clean presentation board. Crop to show tools at actual size, natural hand anatomy.

</details>
