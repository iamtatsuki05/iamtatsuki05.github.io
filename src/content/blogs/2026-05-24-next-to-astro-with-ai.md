---
title: Next.js から Astro への移行を AI にほぼ丸投げした
date: 2026-05-24
tags: [astro, nextjs, ai, codex, migration]
summary: このサイトを Next.js から Astro へ移行する作業を、実装から検証まで Codex にほぼ任せてみた記録です。
headerImage: https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1600&q=80
headerAlt: コードが表示された画面
aiAssisted: true
legacyAnchors:
  '数字': '移行前後の数字'
---

## はじめに

このサイトを Next.js から Astro に移しました。

今のサイトにあるのは、ブログ、リンク集、公開物一覧、言語切り替え、ダークモードくらいで、実態はほぼ静的サイトです。それに対して、Next.js の App Router や静的 export、画像最適化、Cloudflare Pages 向けの設定まで抱えており、サイトの規模に対して構成が大げさになっていました。問題なく動いてはいましたが、仕組みを抱えすぎている感じがありました。

今回は自分で少しずつ書き換えるのをやめて、Codex にほぼ任せました。実装から移行前後の計測、テスト、失敗した箇所の修正、reviewer の指摘対応まで、一連の作業として渡しています。タイトルには「ほぼ丸投げ」と書きましたが、こちらが受け持ったのは、壊してはいけない条件を細かく伝えて最後まで通させる役目でした。

## 何を変えたかったのか

このサイトはほとんどのページがビルド時に決まり、ログイン機能も、サーバ側でページを動的に組み立てる必要もほぼありません。画面には React component を使っていますが、ページ全体で常にブラウザ側の JavaScript を動かし続ける必要はありません。それなら、静的サイトをそのまま素直に扱える構成にした方が楽だと考えました。

Astro なら、各ページを `src/pages/**` に置き、共通 layout も Astro 側で管理できます。さらに、ページ全体は静的な HTML として出力しつつ、クリック操作などブラウザ側で動かす必要がある React component だけを独立した部品として組み込めます。Astro ではこの仕組みを island と呼びますが、自分のサイトにはこの分け方がしっくりきました。

ただ、framework の移行では、見た目を合わせることに加えて、URL、SEO、OGP、sitemap、RSS、Cloudflare Pages の設定、アクセシビリティ、言語切り替え、theme toggle といった見落としやすい箇所まで維持する必要があります。

## Codex への頼み方

Codex には「Astro に移行して」の一言で済ませず、最初から次の条件をまとめて渡しました。

- 既存の見た目、URL、SEO、アクセシビリティ、Cloudflare Pages のデプロイ経路を維持すること
- 移行前後で build time、出力サイズ、Lighthouse の値を比較すること
- lint、型チェック、Vitest、E2E、preview 環境での動作確認まで通すこと
- 最後に、コードを変更せず差分だけを見る別の read-only reviewer に確認してもらうこと

AI に作業を任せるとき、実装の方針だけ伝えても移行作業では安心できません。画面がひと通り表示されていても、sitemap の中身が崩れていたり、OGP の meta 情報が抜けていたり、Cloudflare の cache header が古い path のまま残っていたりするからです。そのため、細かい実装手順よりも完了条件の方を先に固めて渡しました。

## まず baseline を取る

移行を始める前に、比較の基準値となる baseline として、Next.js 版の状態を Codex に測らせました。対象にしたのは、`bun run build`、出力サイズ、主要な HTML のサイズ、lint、Vitest、Playwright の E2E テスト、そして Lighthouse の mobile と desktop の結果です。

地味な工程ですが、振り返るとこの計測が一番役に立ったかもしれません。移行はすでに動いているものを置き換える作業なので、比較対象がないと、本当に良くなったのか、どこかを壊したのか、たまたま動いているだけなのか判断がつきません。結果として build time と出力サイズがはっきり改善したため、最初に baseline を取っておいて良かったです。

## 実際に変わったところ

Next.js App Router の `src/app/**` はなくなり、Astro の `src/pages/**` に置き換わりました。共通 layout は `BaseLayout.astro` に移し、既存の React component は操作が必要なところだけ Astro island として残しています。UI component 自体はできるだけそのまま生かし、framework と接する境界部分だけを入れ替えました。

`next/link`、`next/image`、`next/navigation` の代わりには小さな local wrapper を置きました。テーマ切り替えに使っていた `next-themes` や、URL のクエリパラメータを状態として扱うライブラリの `nuqs` も外し、このサイトで必要な分だけ local 実装にしています。あわせて、RSS、sitemap、robots、metadata、OGP、JSON-LD も Astro 側で生成する形に改め、Cloudflare Pages の workflow も Astro のビルドを前提とした設定に変えました。

どれも地味な作業ですが、依存していた framework の前提を一つずつ外していく工程は、こうした置き換えが中心でした。

## 詰まったところ

一番引っかかったのは、静的な HTML にブラウザ側の JavaScript を結びつけて操作できるようにする処理、いわゆる hydration でした。Next.js ではそのまま client component として動いていた部品も、Astro では読み込み時にブラウザ側で動かす `client:load` のような指定を明示しないと反応しません。そのため、最初の E2E テストでは普通に落ちました。

出てきたのは、画面をざっと見るだけでは見落としそうな不具合ばかりです。

- 英語ページで language switch の active state がずれる
- theme toggle が placeholder のままになる
- Publications の filter が動かない
- 英語ページから blog detail に入ったとき、日付だけ日本語表記になる

Codex は E2E の failure log を読みながら、Astro 側から Header に現在の pathname を渡し、theme provider を Header island の中に移し、Publications page 自体を hydrate するといった形で一つずつ直していきました。やっている手順自体は自分で直す場合と同じですが、違ったのはその回転の速さでした。ログを読んで仮説を立て、修正してもう一度テストする作業を粘り強く回してくれました。

## reviewer が拾ったもの

一通り動くようになったあと、別の read-only reviewer に差分を見てもらうと、いくつか漏れが見つかりました。sitemap には実際には存在しない publication detail URL が残っており、blog article の `article:published_time` などの OGP meta も抜けていました。さらに、Cloudflare の headers も `/_next/static/*` のままで、Astro の `/_astro/*` を指していませんでした。

どれも普通にページを触っているだけでは気づきにくく、画面が表示されてリンクも押せるのに、SEO やデプロイの細部だけが壊れている状態でした。

指摘を受けて、sitemap、article meta、cache header、base path の扱いを修正し、最後は生成された HTML を直接開いて meta tag が本当に出力されているところまで確認しています。AI が書いたものを AI が見直しても、同じ前提のまま見落とすことがあります。別の視点を挟むだけで見つかる問題の種類が変わるので、この review は入れて良かったです。

## 移行前後の数字

最終的には、次の検証がすべて通りました。

- TypeScript
- lint
- Vitest: 42 files / 152 tests
- Chromium E2E: 50 tests
- Storybook build
- Astro build
- Playwright での visual smoke

移行前後のビルド時間と出力サイズは次のとおりです。

| 項目 | Next.js | Astro |
| --- | ---: | ---: |
| build time | 26.74s | 3.41s |
| static output | 11M | 5.5M |
| framework cache/output | `.next` 184M | `.astro` 12K |

build time は 8 分の 1 になり、出力サイズも半分に減りました。

Lighthouse の計測結果も、desktop は対象とした全 route で改善し、mobile もほとんどの route で良くなっています。blog detail だけ performance score が `72 -> 71` と 1 点下がりましたが、ページの主要な要素が表示されるまでの時間である LCP は `11040ms -> 8836ms`、処理の負荷で操作を受け付けられない合計時間である TBT は `65ms -> 28ms` にそれぞれ改善していました。この規模の個人サイトとしては、十分な結果です。

## おわりに

今回の移行を通して感じたのは、AI に任せる範囲が広いほど、完了条件を丁寧に書いておくべきだということです。「Astro に移行して」と頼むだけでも、おそらく画面が表示されるところまではたどり着けます。ただ、URL、SEO、デプロイ設定、パフォーマンス、E2E テスト、review まで含めて品質を保つには、最初に条件を明文化しておく意味が大きいです。

今回、人間側の一番大きな仕事は「何を壊してはいけないか」を決めることで、コード自体はほとんど書いていません。個人サイトくらいの規模で、ビルドとテストがきちんと回る環境があれば、AI 主導の framework migration は十分に現実的です。その一方で、何をもって終わりとするかの基準を人間が持っていないと、たぶん見た目だけ動いている移行になってしまいます。

次に同じような移行をするときは、SEO metadata と sitemap URL の snapshot test を先に入れてから始めます。今回 reviewer が見つけてくれた箇所なので、最初から機械的に守れるようにしておきたいです。
