# シャマル蘇我 ネイル訴求LP

[確認用プレビュー](https://miho-nakano-commits.github.io/shamal-nail-lp/) · [GitHubリポジトリ](https://github.com/miho-nakano-commits/shamal-nail-lp)

アイボリーとくすみピンクを基調に、紙の質感、細い植物の線画、曲線で切り抜いた写真を組み合わせています。最大768pxの縦長レイアウトで、画面幅に合わせて写真と本文の重なりや配置が変わります。

## ファイル

| ファイル | 内容 |
| --- | --- |
| `index.html` | LP本体。8つのセクション、FAQ、3か所の予約リンク、SEO・OGP設定 |
| `style.css` | 768pxの表示幅、配色、文字組み、レイアウト |
| `img/` | 生成写真14枚、公式サイトのロゴ画像、SVG5点 |
| `.nojekyll` | GitHub Pagesで静的ファイルをそのまま配信 |
| `README.md` | この編集・公開ガイド |

## 編集と更新

1. フォルダ内の `index.html` をブラウザで開くとローカルで確認できます。必要に応じて、このフォルダで `python3 -m http.server 8080` を実行し、[ローカルプレビュー](http://localhost:8080/)を開いてください。
2. 本文は `index.html` のセクションコメント、配色は `style.css` 冒頭の変数が目印です。画像は `img/` に入れ、相対パス、縦横の寸法、altを記載します。
3. 変更ブランチからプルリクエストを作成し、レビュー後に `main` にマージします。Pagesの公開元は `main` のルートです。Actionsの「pages build and deployment」が成功したら、確認用URLで表示を確認してください。[GitHub Pagesの公開元設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 共同編集とCodex連携

1. リポジトリ所有者が **Settings → Collaborators → Add people** から、担当者のGitHubユーザー名を指定して招待します。
2. 担当者が招待を承認すると、編集やプルリクエストの作成ができます。[GitHubの共同編集者招待手順](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)
3. Codexで編集する場合、担当者が自身のGitHubを接続し、このリポジトリを選択します。選択対象が制限されている場合は、GitHub側のCodexコネクタ設定で `shamal-nail-lp` へのアクセスを許可します。Codexデスクトップでは、クローンしたフォルダをプロジェクトとして開く方法も使えます。

## 本番化前の確認

- ネイルの作業・学習内容、工賃の金額と支給条件、利用条件、受給者証の取得サポートを事業所で確認してください。
- CTAは参考LPと同じTimeRexを使用しています。予約ページの表示名は「就労支援B型事業所シャマル　利用者面談」です。ネイルの説明会予約にも同じ受付を使うか確認してください。
- 利用者様の声3名分は参考LP掲載の文面です。
- 確認用のHTMLには検索除外用の `noindex, nofollow` を設定しています。本番公開時に掲載内容、予約先、OGPのURL、検索設定を更新してください。

## 画像素材

| ファイル | 配置・内容 |
| --- | --- |
| `main-visual.webp` | ファーストビュー・SNS共有用。笑顔でネイルチップに模様を描く人物 |
| `nail-tips.webp` | ファーストビュー。完成したネイルチップ |
| `nail-tools.webp` | ファーストビュー。ネイル用品 |
| `feature-01.webp` | 技術指導を受ける様子 |
| `feature-02.webp` | 仕上がったネイルを嬉しそうに眺める方 |
| `feature-03.webp` | 作品の完成を喜ぶ様子 |
| `feature-04.webp` | 初心者へのサポート |
| `feature-05.webp` | スタッフとの相談 |
| `work-joy.webp` | ネイリストとお客様が仕上がったネイルを一緒に見て笑顔になる場面 |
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

写真はCodexの組み込み画像生成で14枚を個別に作成し、WebPに圧縮しています。[シャマル公式ロゴ画像](https://shamal.jp/shamal-icon.png) · [構成・利用者様の声・予約導線の参照元](https://shamal.jp/LP3/)

<details>
<summary>画像生成プロンプト</summary>

初回の補助写真の生成では、各素材の指示文に以下の共通指示を加えました。ファーストビューのメイン写真と特徴01・02・04・05の写真は、一覧にある指示文で更新しました。「仕事のやりがい」の写真も一覧の指示文で制作しました。

> Photorealistic original editorial photography for a mobile landing page about learning nail work at a Japanese vocational support center. Soft clear natural window daylight, sophisticated ivory, oak, warm greige and dusty mauve palette, true skin tones and plausible nail practice tools, welcoming ordinary workshop, simple quiet background, no luxury salon atmosphere, no watermarks, no logos, no legible text, standalone photo only. Make the visual instantly readable on a small screen.

- `main-visual.webp` — Create a single original photorealistic horizontal 3:2 luxury Japanese beauty-magazine editorial photograph for the first view of a nail-making vocational support landing page. Bright airy warm ivory daylight, soft peach shadows, subtle dried cream flowers at far right, pale knit cream sleeves, realistic skin. A smiling adult Japanese woman, hair softly tied back with loose bangs, in an intimate three-quarter angle looking downward to her left, visibly enjoying painting a small pink practice nail on a short brass display stand with a fine brush. Gentle warm spontaneous smile and softly happy eyes. Wide ad composition: large visible face in the upper right, around 75% across, hands and brush at 65–80% across and center-lower; keep both the entire face and the activity visible, with the action and face arranged close enough to preserve in a right-side crop. Leave the left 38% quiet, seamless warm white linen and window bokeh, gently fading to off-white and suitable for overlaid Japanese text added later by the web editor. Tight fashion portrait, face and hands large enough to recognize at 320 px. Natural fingers and believable nail tools, one nail tip only on its stand. Elegant, warm, subtle blush colors. Photo only: absolutely no text, border, caption, graphic layout, logo or watermark.
- `nail-tips.webp` — Square top-down still life of a set of five finished press-on nail tips on an ivory ceramic dish, sophisticated sheer mauve, translucent beige, tortoiseshell and subtle gold flecks, compact flat lay.
- `nail-tools.webp` — Square still life of clean nail workshop equipment on an oatmeal cloth: one file, small brush, closed unbranded gel bottles and clear swatch fan. Tidy diagonal arrangement, simple sparse composition.
- `feature-01.webp` — Edit the provided existing LP photo only in the right-hand learner area. Replace the adult Japanese male learner on the right with an adult Japanese woman learner, with a simple shoulder-length dark hairstyle and a soft lavender-brown sweater and understated charcoal-brown apron. She should have the same natural attentive pose, leaning gently forward and observing the technique being demonstrated with an interested relaxed smile. Retain the woman instructor on the left, her face and gesture, the nail brush and tip in her hands, the workspace, camera angle and warm natural daylight. Retain horizontal near-16:9 composition, both faces and activity readable in centered mobile crop. Keep natural hand anatomy and the feel of a real Japanese community vocational training room. Standalone editorial photograph, no text or logos.
- `feature-02.webp` — Generate an original photorealistic horizontal 3:2 Japanese nail beauty editorial photograph, cheerful emotional close-up. An adult Japanese woman customer around her early thirties has just received a soft sheer blush-pink manicure. Seated at a pale oak table, she has a naturally delighted smile as she looks at her own neatly manicured fingertips, gently raising one relaxed hand in front of her upper chest, with dorsal side and neatly shaped glossy peach-pink natural length nails facing camera enough to see. Only one person, face and hand clearly visible, naturally elegant five-finger hand anatomy, no touching face and no forced pose. Keep the hand reasonably close to the face in the central 65% of the image so both stay visible in a 1.57:1 website crop. Warm cream sweater, softly blurred cream workshop and hints of dried flowers, diffuse clear window daylight, authentic skin and fabric textures and bright, refined cream, ivory and dusty blush colors. The point is the person's delight at their finished nails. Standalone photograph only, no text, logos, graphic elements or watermark.
- `feature-03.webp` — Wide documentary portrait of an adult Japanese woman in a muted greige apron with an understated proud smile, looking down at a finished small set of nail tips on an oak practice table.
- `feature-04.webp` — Generate a new original high-definition landscape 3:2 editorial photograph for a Japanese vocational support landing page section about reassuring beginners. A welcoming adult Japanese woman instructor in a warm white blouse and dusty rose apron is at a pale oak table alongside an adult Japanese woman novice with short dark hair and a light taupe apron. The instructor smiles kindly and points with a single finger at a small unlabeled practical nail-training worksheet on the table. The relaxed beginner looks at the indicated area and takes notes with a pencil. On the table are a short fan of pink and neutral nail colour samples, two fine brushes and a little ceramic dish, simple coherent equipment. Both faces, hands, worksheet and swatches clearly in the central crop-safe area with some headroom, sharp faces and sharp in-focus hands, gentle window daylight, pale ivory shelves and believable modest workshop in the background. Elegant warm ivory, mauve and blush colours consistent with a nail beauty editorial, strong photographic detail and natural skin, realistic anatomy. Subjects centered enough to survive a 1.57:1 web crop and slightly arched corners. Standalone photo only, no text overlay, lettering, watermarks or logo.
- `feature-05.webp` — Generate a new original high-definition landscape 3:2 Japanese editorial photo for a vocational support center about one-on-one employment support. Two adults sit at a small oak table in a calm, welcoming workshop consultation area. A Japanese woman advisor wearing a muted rose apron over a cream blouse sits on the right, smiling warmly and holding a pen above an open plain notebook while talking to an adult Japanese man seated left in three-quarter view, wearing a warm grey-brown knit, relaxed and engaged. Clear, friendly faces and naturally positioned hands, compose faces and notebook around the center with headroom and room around the edges. A small swatch fan sits unobtrusively off to the side to link to nail-making. Soft diffuse Japanese window daylight, sharp visible eyes, no motion blur, photographic detail, understated blush and ivory colors, realistic natural anatomy, casual office with cream walls and greenery in the background. Centered 1.57:1 crop must show the interaction, independent photo only, no words, watermarks or logos.
- `work-joy.webp` — Generate a single original photorealistic horizontal 3:2 heritage Japanese beauty editorial photograph for a landing page about a nail-making vocational support center. The moment after a manicure: two distinct adult Japanese women around a pale oak nail table, a professional nail technician in a dusty rose apron on the left and a customer in a soft cream knit on the right. The delighted customer raises one relaxed hand slightly to admire her own freshly finished, neat sheer rosy-pink manicure. The technician sits close at her left, looking at the same finished nails and smiling warmly with her; genuine shared happiness. Use a candid medium-wide three-quarter angle, keep both adult faces and the finished nails grouped within the center area so faces and nail details are clear on mobile. Realistic hands with five naturally posed fingers, believable almond nails of modest length, no extra digits or fused hands, no one looking at the camera. Welcoming real-looking modest nail workspace, translucent daylight from a nearby window, muted rose fabric, warm ivory walls, light wood, a few cream flowers and several understated nail equipment items softly in focus. Beautiful subtle tonal separation, airy, gorgeous natural smile, refined but human. One photograph only, no letterforms, borders, logos, captions, collage or watermark.
- `skill-01.webp` — Square close overhead view of a practical introductory nail study desk, an unlabelled clean diagram of a nail cross section, clear practice fingernail tips, a nail file, pencil and notebook. No hands, no readable text.
- `skill-02.webp` — Square medium macro of nail care practice, a nail technician gently filing the free edge of one short natural unpolished nail, only naturally positioned human hands and a beige emery board visible. No extra fingers or broken tools.
- `skill-03.webp` — Square close overhead composition of color swatch sticks arranged beside tiny gold nail charms and a cream sheet with simple color tests in greige and muted plum, laid out to plan a new design.
- `skill-04.webp` — Square medium macro photograph of fine brush painting a single minimal cream wavy line on a mauve artificial nail tip secured on a small brass nail stand. Brush held from frame edge, include realistic grip and scale.
- `skill-05.webp` — Square hands-in-action photograph of tweezers positioning one finished greige press-on nail in a aligned 5-piece set on a clean presentation board. Crop to show tools at actual size, natural hand anatomy.

</details>
