# WHATWG HTML日本語訳Wiki
[![CC0](http://img.shields.io/badge/license-CC0-green.svg)][license]
[license]: https://creativecommons.org/publicdomain/zero/1.0/deed.ja
<a href="https://momdo.github.io/html/">HTML Standard 日本語訳</a>の補足情報あれやこれや。

書きかけ。いろいろ必要なものをここに付け足していく予定。

## 翻訳進行状況と方針
この翻訳は文書のすべてを訳出することを意図しません。<a href="https://html.spec.whatwg.org/multipage/">HTML Living Standard</a>におけるウェブ開発者向けの記述をすべて訳出することを意図します。言い換えると、WHATWGレポジトリーの`source`ファイル中にある、`w-nodev`とマークされてない箇所が当座の目標です。2016年2月末時点では更新が止まっている<a href="https://developers.whatwg.org/">developer.whatwg.org</a>が再始動すれば、このドメイン下にある記述のすべてとなります。

- 現状、翻訳が穴だらけなのは翻訳メモリから呼び出したW3C HTML5とほぼ同じものしか出力していないため。
 - <del>イニシャライズは4.10.7節までしか完了していないので、当面はこの作業を進める（2016年2月末時点での記述）。</del><ins>3月1週で対応完了。</ins>
- ウェブ開発者向けの記述をすべて訳出するまでの工数は、<a href="https://github.com/momdo/momdo.github.io/issues/64">#64</a>で検討中。
 - 5月に2章を、6月中旬に3章の該当箇所を訳出完了予定。
- <a href="http://www.hcn.zaq.ne.jp/___/WEB/">ウェブ関連仕様 日本語訳</a>に掲げられている訳文の箇所を参考にして、該当箇所の訳出を優先的に行う（？）

Living Standard（原文）が常に更新され続けているため、日本語訳は必ずタイムラグが生じるようになっています。これは訳者にはどうしようもありません。しかし、最大でも1週間（7日）の遅れに留める方針です。言い換えると、1週間に一度は原文と同期を取るようにするということになります。

## 訳出・訳語選定方針
原則として、
- <a href="https://www.jtf.jp/jp/style_guide/pdf/jtf_style_guide.pdf">JTF日本語標準スタイルガイド 第2.2版</a>
- <a href="http://www.jtca.org/standardization/katakana_guide_3_20150929.pdf">外来語（カタカナ）表記ガイドライン　第3版</a>

に従うものとする。上記の基準に逸脱する場合は、誤訳とみなす（ただし、このページで例外として列挙している場合を除く）。

### 例外

| 英単語   | ガイドライン表記 | 訳出         |
|----------|------------------|--------------|
| window   | ウインドウ       | ウィンドウ   |
| handler  | ハンドラー       | ハンドラ     |
| headphone| ヘッドホン       | ヘッドフォン |
| native   | ネイティブ       | ネイティヴ   |

## 日本語訳謝辞
<a href="https://github.com/momdo/momdo.github.io/tree/master/html#%E6%97%A5%E6%9C%AC%E8%AA%9E%E8%A8%B3%E8%AC%9D%E8%BE%9E">README.md</a>にGitHubで有益なコメント等を付けてくれた人は全員載せる方針で。（HTML5ではWikiで管理し切れてない、というか比較的最近にissueやらコメントをしてくれた人を載せてないので、W3C HTML5訳で抜けているという方は連絡ください…）