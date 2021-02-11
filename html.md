# WHATWG HTML日本語訳Wiki
<a href="https://momdo.github.io/html/">HTML Standard 日本語訳</a>の補足情報というか、頻出しそうなFAQです。

## これはHTML5ですか？

一口に言えば：はい。（[1\.2 これはHTML5か？](https://momdo.github.io/html/introduction.html#is-this-html5?)）

## なぜW3CではなくWHATWGのHTML仕様なのですか？

もともと、「HTML5」はWHATWGが主導して策定していたものでした。W3Cと共同で策定していた時期もありましたが、勧告を出したいW3Cと、仕様を更新し続けたいWHATWGの方針の違いにより、それぞれが独自に仕様の策定を行っていました。（仕様の<a href="https://momdo.github.io/html/introduction.html#history-2">1.6 歴史</a>も参照）

しかし、2つの組織が、同じHTMLという技術に対して、例えばある要素の定義が両者で違うといったことが起き、どちらの仕様に従えばよいのか？という混乱を招くことになりました。

W3CとWHATWGの両者が協議した結果、2019年の5月に、W3Cはそれまでに勧告していたHTMLの仕様とその関連文書をすべて廃止し、WHATWGのHTMLに一本化することを発表しました。（<a href="https://www.w3.org/blog/2019/05/w3c-and-whatwg-to-work-together-to-advance-the-open-web-platform/">参考W3C Blog記事</a>）

[HTML Review Draft — Published 29 January 2020](https://html.spec.whatwg.org/review-drafts/2020-01/)が2021年1月にレビュードラフトとしてW3C Recommendationとなったことで、W3Cから発行されたすべてのHTML仕様はSuperseded Recommendationと呼ばれるステータスとなり廃止されました。（[参考W3C Blog記事](https://www.w3.org/blog/news/archives/8909)）

したがって、WHATWG HTMLが唯一の参照すべきHTML仕様です。

## Living Standardとはどういうステータスですか？
W3CであればW3Cの文書プロセスに従って、Recommendation（勧告）になれば文書の策定が終了します。

しかし、現実問題として、勧告文書にtypoがあったり、新しい機能を追加したり、ということが起こりえます。

これを解消する一つの方策がLiving Standardです。これは、バージョンを設けず、1つの文書を更新し続けるものです。つまり、https://html.spec.whatwg.org/multipage/ は常に最新の仕様であり続けます。

## いろいろあって、原文の特定時点のスナップショットを参照したいのですが。

https://html.spec.whatwg.org/commit-snapshots/ から特定のコミットを参照できます。

もっと大まかには、[レビュードラフト](https://html.spec.whatwg.org/review-drafts/)を参照できます。

## 日本語訳は常に最新の状態ですか？
Living Standardという性質上、日本語訳についてもできるだけ最新の状態を維持したいと考えていますが、全自動の更新システムを整えてないので、更新に時差が出てしまいます。

30日以上の差が生じないようにしていますが、30日以上原文と日本語訳の日付が異なる場合はご連絡ください。

## 日本語訳で英語のままの箇所があるのですが？
当初からこの翻訳は文書のすべてを訳出することを意図しません。ウェブ開発者向け（<a href="https://html.spec.whatwg.org/dev/">Developer&apos;s Edition原文</a>、<a href="https://momdo.github.io/html/dev/">Developer&apos;s Edition訳文</a>）リソースの未訳出箇所を訳出することが目標でしたが、2018年7月現在は訳者のリソース不足により、その作業を積極的に行っていません。

上記ウェブ開発者向けについて、英語のままになっている箇所があれば、翻訳リクエストを受け付けます（ただし、翻訳を保証するものではありませんし、たとえ翻訳したとしても、原文が更新されるために英語になってしまう可能性があることはご了承ください）。

また、翻訳について訳がおかしいのでは等の指摘も受け付けています。<a href="https://github.com/momdo/momdo.github.io/issues">Issue</a>を立てるなどして、訳者まで連絡いただければ幸いです。

## このFAQでは解決しない疑問があります

原文に関しては、HTML Living Standardに関するFAQがあります。公式の[HTML Standard FAQ](https://github.com/whatwg/html/blob/master/FAQ.md)や[WHATWG FAQ](https://whatwg.org/faq)を参照してください。

翻訳に関する質問については、[コンタクト](https://github.com/momdo/momdo.github.io/wiki#%E3%82%B3%E3%83%B3%E3%82%BF%E3%82%AF%E3%83%88)にある方法で訳者に質問ください。