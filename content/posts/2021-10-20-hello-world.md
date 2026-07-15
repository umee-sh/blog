+++
date = '2021-10-20T09:00:00+09:00'
draft = false
title = 'Hello World'
+++

こんにちは。`umeesh` だよ。

俺はソフトウェアエンジニアとして生計を立てながら、アニメやVTuberの配信視聴を嗜むヲタクだよ。

このサイトでは、日々の何気ないことをなんとなく記すよ。

<!--more-->

## umee.sh作成の経緯
今までSNSをやるにしても、リアルな人間関係の人たち（特に職場）と繋がってしまっていた。
それで気が引けて、あまり投稿できないことが多かったように思う。特に職場の愚痴をね...

そこで、リアルから隔離したアカウント、ドメインを用意することにした。
ドメインを調べていたら、 [umee.sh](https://umee.sh/) が空いていた。梅酒好きだし、良いかと思って取った。
Twitterなど各種SNSアカウントも取得した。アイコンは梅重（<span style="background: #E7556A">　</span>#E7556A）一色とした。梅干しに見えると思って。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">梅重で調べると色んなRGBで出てくるから、どれが本当のそれなのか分からん</p>&mdash; umeesh (@umee_sh) <a href="https://twitter.com/umee_sh/status/1450479014024564741?ref_src=twsrc%5Etfw">October 19, 2021</a></blockquote> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

しかし、Twitterのフォロワーがゼロになってしまった。
また頑張ろう...（何を？）


## Cloudflare
せっかくなので、本サイトの構築・運用方法について記す。
本サイトは [Cloudflare](https://www.cloudflare.com/) を使ってホストし、世界中のエッジサーバから配信されている。
ドメインはGoDaddyで取得し、Cloudflareのネームサーバに向け、Cloudflareの設定をする。

ウェブサイトのコードは [Jekyll](https://jekyllrb.com/) を使用して構築し、GitHubのプライベートリポジトリでホストする。
[Cloudflare Pages](https://pages.cloudflare.com/) を使ってこのリポジトリと連携し、GitHubのmainブランチ（イマドキ！）にpushすると、自動的にビルドされ、CDNに反映される...というワケ。

かかる費用はドメイン代だけ（年間4,000円くらい）。それだけで超高速に配信されるウェブサイトが出来上がっているのだから、Cloudflare様様だ。


## というわけで
今後ともよろしくお願いします。
