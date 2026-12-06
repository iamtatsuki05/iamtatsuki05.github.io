---
title: AI Agent 時代の盆栽 dotfiles
date: 2026-05-24
tags: [dotfiles, nix, mise, ai, codex]
summary: Nix、mise、chezmoi、AI Agent 設定を dotfiles に寄せながら、変化の速い開発環境を盆栽のように手入れしていく話です。
headerImage: https://images.unsplash.com/photo-1485955900006-10f4d324d411?auto=format&fit=crop&w=1600&q=80
headerAlt: 鉢植えの植物
aiAssisted: true
legacyAnchors:
  'agent-は-ai-に渡す前提である': 'agent-に-ai-用の前提を集める'
---

## はじめに

ホームディレクトリに置く各種ツールの設定ファイル群、いわゆる dotfiles が好きです。

好きというか、放っておけない存在になっています。昔はシェルの短縮コマンドである alias と、テキストエディタの Neovim の設定が入っていれば十分でした。ところが最近は、PC を増やしたり Linux 環境を触ったり、AI Agent を入れ替えたりしながら CLI ツールの更新を追ううちに、どの環境に何が入っているかが少しずつずれていくようになりました。

その感覚は、最近の `dotfiles` リポジトリの commit にもそのまま出ています。2026-04-25 に、ホームディレクトリの設定ファイルを展開・管理する chezmoi への移行と、パッケージや環境を宣言的に記述する Nix まわりの整理を入れました。それ以降も、Nix や開発ツール管理の mise に加えて、AI Agent の設定、作業手順をまとめた skill、その品質を測る eval、動作の前後に差し込む hook まわりを続けて触っています。

複数台の PC と複数の agent を行き来するうちに、dotfiles は日々の作業を支える生活基盤になり、手を入れ続けないとすぐ荒れると感じるようになりました。最近続けている手入れを、盆栽になぞらえて書いてみます。

## 問題設定

自分が普段行き来する環境は複数あります。普段使いの macOS に加えて Linux の CLI 環境があり、研究や授業の作業ディレクトリもそれぞれ分かれています。使う AI Agent も、`codex`、`claude-code`、`copilot`、`cursor-agent`、`devin`、`hermes`、`opencode` と複数あります。こうして道具が増えるほど、同じつもりで作業しているのに前提が違う、ということが起きます。

単純に済ませるなら、各 PC と各ツールの設定をその場で直せば動きます。ただ、そのやり方はすぐに破綻します。どの PC に何を入れたかや、どの agent がどの prompt を読んでいるかが追えなくなり、新しく入れたはずのツールも別の環境では古いまま残ってしまうからです。

人間だけが使う環境なら、多少のずれは記憶で補えます。一方、作業を AI Agent に任せるようになると、agent の出力はその場で読める設定とファイルに強く左右されます。環境がずれていれば、返ってくる結果もそのままずれます。

そこで、最近の dotfiles は次の三つを軸に整理しています。

- OS やマシンごとの差分は、宣言的なパッケージ管理の Nix でなるべく吸収する
- AI Agent の prompt、skill、hook は `.agent` ディレクトリに集める
- 更新の速い CLI ツールは、バージョン管理ツールの mise で管理する

どれも単体で見れば普通の話です。ただ、この三つが揃うと、別のマシンに移っても同じ前提から作業を始められます。

## Nix で揃える部分を決める

今の dotfiles では、macOS 向けを `full`、Linux 向けを `cli` という構成の profile に分けています。`full` には、Nix から macOS のシステム設定やアプリを管理する nix-darwin と、ユーザー単位のツールや設定を管理する Home Manager を組み込み、GUI アプリ、macOS のシステム設定である defaults、設定ファイル、mise、Neovim まで入れています。一方の `cli` は、Ubuntu などの Linux 環境でも使いやすい CLI 中心の profile です。

macOS と Linux を完全に同じ構成にしようとすると、GUI アプリや OS 固有の設定で無理が出ます。それでも CLI の使い勝手だけは揃えておきたいところです。シェルの `zsh`、バージョン管理の `git`、高速検索の `rg`、ツール管理の `mise`、Python パッケージ管理の `uv`、エディタの Neovim あたりが揃っているだけで、別マシンに入ったときの違和感はだいぶ減ります。

そのため、Nix の構成や依存をまとめる `flake.nix` では、macOS 向けの `aarch64-darwin` と `x86_64-darwin`、Linux 向けの `aarch64-linux` と `x86_64-linux` の 4 系統を扱っています。macOS では nix-darwin と Home Manager を併用し、Linux では Home Manager を使っています。

一方で、Nix と chezmoi の役割ははっきり分けています。`zsh` や Neovim のように宣言的に固定したいものは Nix 側に寄せ、ターミナル設定、bash の起動ファイル、`mise` の設定、ローカル設定のひな形のようにホームディレクトリへ自然に置きたいものは chezmoi に任せています。この分担があるので、設定を変えたいときにどこへ書くべきかで迷いにくくなります。

自分の場合、Nix はどの環境にも毎回同じように入ってほしいものを置く場所です。まだ試行錯誤したい設定までそこへ寄せると、変更するたびに手順が重く感じてしまいます。

## `.agent` に AI 用の前提を集める

AI CLI agent 関連のファイルは `dotfiles/.agent/` に集めています。中身は、どの agent にも共通で渡す指示書の `AGENTS.md`、agent ごとの個別設定を置く `apps/`、作業の前後に自動実行する共通 `hooks/`、Codex 互換の agent や skill 評価ツールの Waza で使う `skills/`、そして各 skill の動作を検証する `evals/` などです。

AI Agent を使うときは、モデルの性能や prompt の書き方に目が行きがちです。もちろんそれも重要ですが、実際に何度も使っていると、もっと地味なところで差が出ます。ある agent には最近の注意書きが入っているのに別の agent は古いままだったり、ある PC にだけ必要な skill が入っていて別の PC では使えなかったりします。さらに、hook の挙動がツールごとに食い違うと、同じつもりで頼んだ作業でもログや検証結果の残り方が変わってしまいます。

人間から見れば些細な差でも、agent にとっては読み込める前提そのものが異なる状態です。前提が違えば、返ってくる作業の結果も変わります。

そこで、prompt や skill をツールごとの設定ディレクトリへ直接置くのをやめ、dotfiles 側を原本にしました。`dotfiles/.agent/sync.sh` から `scripts/setup_agent_files.sh` を呼び出し、各ツールの設定ディレクトリへ実体ファイルを指すシンボリックリンク（symlink）を張っています。こうしておくと、どの PC のどの agent から見ても、参照する prompt と skill が同じ実体を指します。AI Agent を開発環境の一部として扱うなら、agent に渡す前提もバージョン管理しておくべきです。

## mise で速い変化を追う

agent まわりの CLI ツールは更新のペースが速いため、Nix と `.agent` に加えて mise を組み合わせています。`codex`、`claude-code`、`opencode`、`cursor-agent`、`devin` などは、少し放っておくだけで状況が変わります。OS のパッケージマネージャに任せるには変化が速すぎますし、毎回手動で入れ直すと更新を忘れがちです。

そこで、開発ツールと AI CLI のバージョン管理を mise に任せています。設定ファイルの `config/mise/config.toml` には、`bun`、`node`、`go`、`python`、`uv`、`rust`、`chezmoi` などの開発ツールに加えて、AI 向けの CLI も並べています。具体的には、`codex`、`claude-code`、`opencode`、`npm:@github/copilot`、`npm:openclaw`、Hermes Agent の `pipx` インストール、`http:devin`、`http:cursor-agent` などです。

mise に寄せると、どのツールをどのバージョン系統で使うかを設定ファイルに残せます。さらに、chezmoi のテンプレートである `home/.chezmoitemplates/mise-config.toml` と内容を揃えることで、ホームディレクトリに展開される実設定とも対応させています。

更新用のタスクも用途ごとに分けています。`mise run nix-update` で Nix 管理のツールを、`mise run mise-update` で mise 管理のツールを更新し、`mise run package-update` で両方をまとめて更新する仕組みです。`node@22` のようにメジャーバージョンの系統自体を上げるときは、先に `config/mise/config.toml` を明示的に書き換えることにしています。

更新との付き合い方は、このくらいがちょうどよいと思っています。更新を止めればすぐ古くなりますし、何も考えずに上げ続けると昨日まで動いていた前提が崩れます。mise の設定ファイルに書いておけば、少なくとも何がどう変わったかを差分として確認できます。

## 盆栽としての dotfiles

結局、dotfiles は盆栽に近いと思っています。盆栽は一度形を作ったあとも、伸びた枝を切ったり鉢を替えたりしながら、少しずつ手を入れ続けます。

新しいツールを足すだけでは、環境はすぐに混み合ってしまいます。そのため、使わなくなった GUI アプリはパッケージ一覧から外し、macOS 向けパッケージマネージャの Homebrew から Nix へ移せるものは移しています。agent の prompt を変えたら同期とテストまで確認し、外部の skill を取り込むときは `upstreams.json` に取得元と固定 commit を残したうえで、内容を確認してから更新するようにしています。

最近も、こうした細かな手入れをいくつも入れました。Nix 側でのユーザー名の解決を動的にしたり、nix-darwin の primary user 設定を直したりしたほか、管理対象のアプリ一覧から Discord、Cinebench、Bitwarden を外し、agent のログ記録や local wiki の運用ルールも明文化しています。

どれも一つずつ見れば地味で小さな変更です。それでも、こうした整理が積み重なると、開発環境が少しずつ今の生活に合ってきます。

## おわりに

AI Agent に任せる作業が増えるほど、人間が直接書くコードは減るかもしれません。一方で、作業の土台となる環境をどう整えるかの重要性は、むしろ上がっています。

具体的には、Agent が読む prompt の置き場所や skill のバージョン、別 PC でも同じように動く hook の仕組みが関わってきます。CLI ツールの更新単位と戻し方や、Nix・mise・chezmoi の役割分担も同じです。これらが曖昧なままだと、AI に任せた作業の再現性も曖昧になります。逆にここが整っていると、AI Agent は安定した道具になります。

今の自分にとって dotfiles は、複数台の PC にまたがる Nix のパッケージ構成、mise のツール群、chezmoi の設定ファイル、さらに AI Agent の prompt・skill・hook・eval をまとめて手入れする場所になっています。たまに見直して、今の生活に合わなくなった設定を外し、必要になったものを足す。そのくらいの普通の手入れを、これからも続けていきたいです。
