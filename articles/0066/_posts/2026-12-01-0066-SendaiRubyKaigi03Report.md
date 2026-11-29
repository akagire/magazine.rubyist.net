---
layout: post
title: RegionalRubyKaigi レポート (NUM) 仙台 Ruby 会議 03
short_title: RegionalRubyKaigi レポート (NUM) 仙台 Ruby 会議 03
tags: 0066 SendaiRubyKaigi03Report regionalRubyKaigi
post_author: akagire
created_on: 2026-12-01
---
{% include base.html %}

> [!FIXME] 刊行対象号数・刊行予定号は現時点で未定 https://github.com/rubima/magazine.rubyist.net/discussions/693
> TokyuRubyKaigi の discussion を見ると、 0066 は締めたいらしいので、 0067 になる公算が高そう。

## RegionalRubyKaigi 仙台 Ruby 会議 03

2026 年 11 月 21 日 に 仙台 Ruby 会議 03 が開催されました。
本記事は、その様子をレポートしたものです。

## 開催概要

### テーマ

rubyist.send(:❤️)

### 開催日

2026 年 11 月 21 日 (土曜日) 13:00 〜 18:15

### 会場

[誰も知らない劇場](https://www.edward.co.jp/theater/){:target="_blank"}

### 主催

[Sendai.rb](https://sendairb.connpass.com/){:target="_blank"}

### 参加者

60 名

### 公式サイト

[https://regional.rubykaigi.org/sendai03/](https://regional.rubykaigi.org/sendai03/){:target="_blank"}

### 公式タグ

[#sendairk03](https://x.com/search?q=%23sendairk03){:target="_blank"}

![会場の様子]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/0.webp){: width="767px" }

![エントランスの様子]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/1.webp){: width="767px" }

## オープニングトーク

実行委員長の [thatblue](https://x.com/_thatblue_) のオープニングトークです。
前説を兼ねた喜久水庵への偏愛トークから始まりました。

![喜久福への愛を語る]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/2.webp){: width="767px" }

## 【特別講演】会社は好きじゃなかった。コードは好きだった ― rubyist.send(:❤️) が社内で通るまで

* 発表者：[emorima](https://x.com/emorima) (江森 真由美)
* 資料：未公開

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/emorima2.webp){: width="767px" }

1 つめのセッションは、Rails Girls Tokyo オーガナイザーの emorima さんによる特別講演。
仙台 Ruby 会議 03 実行委員長である thatblue さんとの繋がりや、なぜ今回特別講演に至ったのかといった Ruby コミュニティとのつながりをキーにして、社内での仲間の作り方・転職以外の方法で環境を変えていく方法といったテーマを、自身の個人的体験を交え刺激的に語っていただきました。

Ruby コミュニティに参加された経緯が偶然だったことや、その際の出会いから今に至るまでの人生の変化や、今の江森さんのバイタリティからは想像しにくい過去の経験など、後述する諸橋さんのセッションと抽象的なレイヤーで大きくつながっているとはこのタイミングでは思いもよらずでした。

Ruby コミュニティの具体的な「良さ」を言語化されていたのも非常に印象的でした。

Rabbit の伊達政宗がどんどん増える様子が、意図的だったのか、はたまたこのカンファレンスを通して発生する「Rabbit の魔物」を示唆するものだったのか、最後まで謎のままでした。

## 手のひら美術館 ― 自分の❤️を自分でつくる

* 発表者：[chobishiba](https://x.com/chobishiba)
* 資料：[手のひら美術館 ― 自分の❤️を自分でつくる](https://speakerdeck.com/chobishiba/palm-art-museum){:target="_blank"}

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/chobishiba2.webp){: width="767px" }

Ruby を使ったクリエイティブコーディングをされている SmartBank の chobishiba さんによるセッションです。
ATOM Matrix v1.1 を利用した LED ディスプレイを用いた作品制作の方法について紹介いただきました。

ハードウェア制作に関する経験がなくても、今はブラウザだけで、ファームウェアインストールから ROM 書き込みといった一連の流れができることとその方法を紹介いただきました。

登壇に至る経緯についても触れられており、実行委員長の thatblue さんとの関わりや、今回のカンファレンスでの発表に至った背景、クリエイティブ活動を始めたことで起こった人生の変化についても語られていました。

スライドで紹介されている猫ちゃん (アトムニャン) の現物を懇親会で触れさせていただいたのですが、センサー類による反応によって表情が変化する様子などが非常に可愛く、個人的にクリエイティブ方面のスイッチを刺激されました。


## Ruby で学ぶ Windows システムプログラミング

* 発表者：[hsbt](https://x.com/hsbt)
* 資料：[Ruby で学ぶ Windows システムプログラミング](https://www.hsbt.org/slide/20261121-SendaiRubyKaigi03/){:target="_blank"}

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/hsbt1.webp){: width="767px" }

Ruby コミッタ / ANDPAD フェローの柴田さんによるセッションです。

Windows x WSL 環境で制約になる 260 文字のファイルパス上限、2 GB のファイルサイズ上限の壁との奮闘の様子を AI や MS Learn MCP を活用しながら試行錯誤して解決していく過程を躍動感たっぷりに紹介いただきました。

Windows x WSL で開発している人を挙手制でアンケートを取られていましたが、数人だけの様子で、Ruby コミュニティでは Mac や Linux を使った開発環境が主流であることを実感しました。逆に言えば、このようなニッチな環境から得られるコミュニティへの Issue レポートは、AI 全盛の時代になっても重要になりそうです。

Bundler の脆弱性対応版のインストール推奨のアナウンスメントもあり、業界全体がセキュリティ対応に苦慮している様子も垣間見えました。

> [!NOTE] このセクションは切り出した方がいいかもしれない

今回、ANDPAD さんには OMIYAGE スポンサーとして、参加者の皆様へ [「玉沢総本店」の黒糖饅頭](https://tamazawa.co.jp/kuromanjyu/){:target="_blank"} を提供いただきました (柴田さんも配布ブースに立たれていました)。ANDPAD 社内の仙台出身のメンバーからのご提案ということでしたが、仙台在住の私からしても非常に嬉しいチョイスで、日本各地を飛び回る Ruby コミュニティの皆様も満足できたと思います。改めてお土産のご提供ありがとうございました！

## スポンサー LT

休憩を挟んだあとはスポンサー LT タイムです。株式会社 hacomono 様・株式会社 Ruby 開発様に LT を発表いただきました。

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/hacomono.webp){: width="767px" }

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/ruby_dev.webp){: width="767px" }

## Building a Unified Ecosystem for ERB Development

* 発表者：[tk0miya](https://x.com/tk0miya) (小宮 健)
* 資料：[Building a Unified Ecosystem for ERB Development](https://drive.google.com/file/d/10VfwUZFDNheDv4ekku51KKoctHoDe-1M/view){:target="_blank"}

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/tk0miya1.webp){: width="767px" }

タイムインターメディア CTO の小宮さんによるセッションです。

ERB テンプレートにおける Ruby コードに対して RuboCop を実行するツールである rubocop-erb の仕組みや、その内部アーキテクチャと、仕様上無視せざるを得ない Cop の存在、その弱点を克服できる可能性のある RuboCop プラグイン `rubocop-herb` と `rubocop-erb` それぞれの現在地を紹介いただきました。
ERB を一度 Ruby コードに変換してから RuboCop を実行するアイデアや、そのアイデアの弱点と回避策の模索について詳しく語られており、特に弱点克服のための模索はまさにエンジニアリングで「自分ならどうするだろう」という開発者の心に火を灯すような発表でした。

AI コーディングやソフトウェアファクトリーの概念が急速に進む中で、ハーネスの一部として RuboCop をはじめとした静的解析ツールによる決定論的機構による AI へのルール強制の仕組みの重要度が増してきており、今後の発展が期待されます。

## 「使う Rails」から「共に育てる Rails」へ 〜コミュニティから受け取った❤️を、次の誰かへと巡らせて〜

* 発表者：[むぎ](https://x.com/mugi_1359) (麦倉 柊太)
* 資料：[「使う Rails」から「共に育てる Rails」へ 〜コミュニティから受け取った❤️を、次の誰かへと巡らせて〜](https://speakerdeck.com/mugitti9/sendai-ruby-kaigi){:target="_blank"}

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/mugi1.webp){: width="767px" }

Giftee / Kaigi on Rails オーガナイザーのむぎさんによるセッションです。

Rails コミュニティでの経験 (具体的には Kaigi on Rails 2025 の Urushiyama さんのセッション [「非同期 job を transaction 内で呼ぶなよ！　絶対に呼ぶなよ！」](https://speakerdeck.com/alstrocrack/fei-tong-qi-jobwotransactionnei-de-hu-bunayo-jue-dui-nihu-bunayo?slide=21){:target="_blank"} から得た知見) をもとに、 Active Job の `enqueue_after_transaction_commit` のデフォルトを true に変更する PR を出した経験をきっかけとし、Ruby コミュニティとのやり取りで得た 「OSS に貢献することとはなにか」を、むぎさんの視点から語っていただきました。

Ruby コミュニティとの接触が、 「Rails が自分ごとになる」「同僚による新たな OSS Contribution に繋がっていく」といった話はとても感動的で、非常に心温まるセッションとなりました。

## ruby/uri meets WHATWG

* 発表者：[jinroq](https://x.com/jimlock)
* 資料：[ruby/uri meets WHATWG](https://speakerdeck.com/jinroq/sendairk03){:target="_blank"}

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/jinroq1.webp){: width="767px" }

BizteX CTO / Fukuoka.rb オーガナイザーの jinroq さんによるセッションです。

Ruby における HTTP 通信でお世話になるモジュールの `URI` ですが、 現在は [RFC 3986](https://www.rfc-editor.org/info/rfc3986/){:target="_blank"} に準拠しているため、 WHATWG と挙動が異なるケースがある課題を解決してきた経緯を語っていただきました。
Ruby 標準のモジュールでもある `URI` のデフォルト値を WHATWG 仕様に寄せることで起こる破壊的変更を受け入れるか、後方互換性を優先するか、後方互換性を採用した場合でも発生する既存仕様との共存のあり方をどうするべきか……といった、低レイヤー・至る所から依存されている箇所を修正する際に必要になる、既存仕様や設計思想との向き合い方・難局の乗り切り方を考える上で、非常に参考になる示唆に富んだ内容でした。

## How to craft YOUR handmade PicoRuby Instrument

* 発表者：[bash](https://x.com/bash0C7)
* 資料：[How to craft YOUR handmade PicoRuby Instrument](https://speakerdeck.com/bash0c7/koukaiban-picoruby-instrument){:target="_blank"}

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/bash1.webp){: width="767px" }

> [!NOTE] 公表資料からあえて社名を抜いているので、所属会社は掲載しない方がいい可能性がある。必要に応じて本人に確認を入れる

今回のカンファレンスで、最も熱量を感じる CfP を提出いただいた bash さんによるセッションです。

今回の会場である「誰も知らない劇場」は、ライブハウスであり、 bash さんの推しがライブを行なった会場でもあり、 bash さんにとって特別な場所での発表となりました ([ご本人の公式ブログでその思いが語られています](https://bash0c7-homepage.bash0c7.workers.dev/posts/2026-11-21-135453.html){:target="_blank"} ので、合わせてご覧ください)。

PicoRuby を用いた楽器を作る活動の中で、大切にした設計思想・ハードウェア選定・ソフトウェア開発における勘所といった点を具体的かつ茶目っ気たっぷりに紹介いただきました。
実際に制作した楽器 (といってもマイコンボードは iPhone！) によるデモ演奏が行われ、ライブハウスらしい熱気と臨場感の中で bash さんのこだわりが存分に発揮されました。

時間の関係で一部発表内容が割愛されてしまったので、ぜひどこか別なカンファレンスで続きを聞きたい、そんな気持ちにさせられるセッションでした。

## スポンサー LT

休憩を挟んだあとはスポンサー LT タイムです。株式会社 mov 様・株式会社 Gaji-Labo 様に LT を発表いただきました。

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/mov.webp){: width="767px" }

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/gaji_labo.webp){: width="767px" }

## メンテナンス可能な全部入りライブラリは可能なのか？　Ruby 製 xlsx ライブラリ作成の現場から

* 発表者：[niku](https://x.com/niku_name)
* 資料：非公開

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/niku1.webp){: width="767px" }

本カンファレンスの登壇者のなかで、唯一の仙台より北側の地域在住 (北海道) の登壇者である ディグルの niku さんによるセッションです。

Excel を扱う Ruby 製ライブラリは数あれど、速度・メモリ・互換性・機能などのバランスでトレードオフがあり、このトレードオフを全部解決する (全部入りの) ライブラリ `xlsxrb` を制作した際の気づきを紹介いただきました。

gem のようなライブラリでは CLI ツールでの提供が多いですが、AI の登場により wasm 化しブラウザで動くプレイグラウンドを提供できるようになったり VRT も行うことができるようになったなど、これまでは「あれば便利」というものは AI によりすぐ作れるようになったことを改めて実感した発表内容でした。

一方で、人間が使いやすいプロダクトという視点に加え、AI が使いやすいプロダクトといったこれまでとは異なる観点の登場により、人間の本質的なプロダクトの価値を深く考える重要性がより増してきていると感じました。

## 5 分でつくる！　Funicular on Rails チャットアプリ

* 発表者：[hasumikin](https://x.com/hasumikin)
* 資料：[5 分でつくる！　Funicular on Rails チャットアプリ](https://slide.rabbit-shocker.org/authors/hasumikin/SendaiRubyKaigi03/){:target="_blank"}

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/hasumikin1.webp){: width="767px" }

PicoRuby 作者 / mruby & mruby/c コミッター / ANDPAD の hasumikin さんによるセッションです。

PicoRuby ベースの SSR 対応 SPA フレームワーク Funicular について、 チャットアプリの構築デモを交えて紹介いただきました。

アプリ自体は Bootstrap からチャットアプリデモまで本当に 5 分かからなかったという点では非常にセットアップが容易であり、 PicoRuby ベースで動くことからメモリも動作も非常に軽快で驚くパフォーマンスで、フロントエンド開発に経験がある方なら比較的理解しやすい Ruby DSL が提供されていることを紹介いただきました。
Ruby を愛する全てのエンジニアにおける ERB や Hotwire に並ぶ、新たな Ruby ベースのフロントエンド開発基盤の選択肢に成長してほしいですね。

フロントエンドも開発する私としては、状態管理のフレームワークが内包していることや、wasm で高速に動作するため Cloudflare Workers でホスト可能な点は非常に魅力的に映りました。

今回の登壇で語られなかったバリデーションや Object-Rest Mapper の話題は RubyWorld Conference 2026 で発表予定とのことです。

(発表中に接続トラブルがあり、駆け足で発表いただくことになり大変申し訳ありませんでした……。)

## 【特別講演】 You deserve that

* 発表者：[moro](https://x.com/moro) (諸橋 恭介)
* 資料：非公開

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/moro1.webp){: width="767px" }

カンファレンスを締める最後のセッションは、 17 年前の [仙台 Ruby 会議 01](https://regional.rubykaigi.org/sendai01/) ([レポート]({{base}}{% post_url articles/0026/2009-06-30-0026-SendaiRubyKaigi01Report %})) でも講演いただいた諸橋さんによる特別講演です。

「達人プログラマー」の著者である Dave Thomas 氏の最新著書「シンプリシティ」をフックに、ソフトウェア開発におけるシンプルさの本質や、諸橋さん自身の生い立ち・仙台に対する思い・大学で学んだ心理学の知見・ソフトウェアエンジニアとしてのキャリアの中での経験を交えて、「自己」とは何か、「自分自身の価値」とはなにか、といったテーマで語られました。

この講演では、いっさい「AI」というワードが登場しませんでした。しかし、ここで諸橋さんが伝えたいこととして「FOMO ( "Fear of Missing Out" の略。『自分だけ世界に取り残されているのでは感』)」を発表に含めていることから AI を意識していないはずがなく、私はこれは意図的に避けたと考えています。

実際に、FOMO を感じているエンジニアは多いはずです。これまで築いてきたキャリアや経験といった光の当たる部分はもちろん、過去の失敗や、現在進行形で不安を感じている不完全な自分自身も含めて「自分である」と認めること、それが「シンプリシティ」原著の結びの言葉「You deserve that」である、という結論を述べられました。

この基調講演では、今後の全 IT 産業従事者が乗り越えていくべき課題や感情との向き合い方について、大きな示唆を与える結果となったと確信しています。

## クロージング

再び実行委員長 [thatblue](https://x.com/_thatblue_) さんの登壇で、クロージングが行われました。

ここで、仙台 Ruby 会議 03 のテーマである「rubyist.send(:❤️)」の種明かしが行われました。

![]({{base}}{{site.baseurl}}/images/0066-SendaiRubyKaigi03Report/closinggitup.webp){: width="767px" }

X や会場の反応を見るからに、気づいていた人とそうでない人が半々くらいといった印象で、会場ではどっと笑いが巻き起こっていました。

## アンケート結果

> [!TODO] 集計間に合えば掲載する

## 謝辞

スポンサーいただいた皆様に、心より御礼申し上げます。

### ゴールドスポンサー様

- [株式会社 hacomono](https://www.hacomono.co.jp/)
- [株式会社 Ruby 開発](https://www.ruby-dev.jp/)
- [株式会社 mov](https://mov.am/)
- [株式会社 Gaji-Labo](https://www.gaji.jp/)

### お土産スポンサー様

- [株式会社 ANDPAD](https://andpad.co.jp/)

### シルバースポンサー様

- [株式会社ケーシーエスキャロット](https://www.carrot.co.jp/)

## 著者について

### 江口 拓弥 / しぃる ([@\_akagire\_](https://x.com/_akagire_))

Sendai.rb メンバー。仙台 Ruby 会議 03 実行委員。 Sendai Front-End User Group メンバー。 TSKaigi Sendai 2026 現地メンバー。

RubyKaigi が 仙台で行われた 2018 年に東京から仙台へ移住。RubyKaigi 当日へルパーを経験したことで IT コミュニティ活動を始めた Web ソフトウェアエンジニア。

### 堀内 明子 ([@ho__3b](https://x.com/ho__3b))

Sendai.rb メンバー。仙台 Ruby 会議 03 実行委員。
