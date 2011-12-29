## 第26回 Ruby/Rails勉強会＠関西 (運営: [Ruby関西][1] )
- 日時: 2008 年 05 月 17 日 (土) 13:00～17:00
- 場所: [京都女子大学][2]  S108 教室
- アクセス
    - http://www.kyoto-wu.ac.jp/access/index.html
    - http://www.cs.kyoto-wu.ac.jp/~konami/map/s-tou/
- 費用
    - 実費（講師の交通費、配布物の印刷代等）の人数割をご負担ください。前回（同じ会場）は500円でした。
- 定員(注意!!)
    - 56名（今回は会場の都合で定員が設定されています）

## プログラム ##
- **Rubyで快適に連投する11の方法 by ujihisaさん**
    - 概要
        - ruby, mechanize, hpricot, vim, twitter, mixi, nowa
    - 発表資料
        - http://www.slideshare.net/ujihisa/agile-web-posting-with-ruby-langja

- **Ruby on Rails で作られたアプリを動かす5つの方法 by okkezさん**
    - 概要
        - Ruby on Rails で作られたアプリを動かす5つの方法を解説します
    - 資料
        - [rails_app.pdf][3], [rails_app_print.pdf][4]

- **Ruby off Rails by ストヤンさん**
    - 概要
        - 1. 新しい ORMs: sequel, data mapper
        - 2. Web Evolution: webric->mongrel->thin->ebb
        - 3. Rack: rackup, middleware, フレームワークス
        - 4. Ramaze
    - 発表資料
        - http://www.slideshare.net/zhesto/ruby-off-rails-japanese/
        - [rubyoffrails_jp.pdf][5]

- **Ruby初級者向けレッスン第20回 by okkezさん**
    - 概要
        - Ruby のリテラル表記と制御構造について学びます。
    - 資料
        - [print.pdf][6], [slide.pdf][7]

- お知らせ
    - 演習の回答をブログに書いて「添削希望」って書いておくと okkez が添削するかもしれません。(このページにトラックバックしてください)勉強会後、一週間くらいが目安です。当日アナウンスを忘れてたのでここでお知らせしておきます。

## ログ ##
- Ruby on Rails で作られたアプリを動かす5つの方法 (logger: ひがき)
    - いつも初級者レッスンの講師をしてくれている okkez さんに Rails アプリケーションを動かすための様々な方法とその特徴、それぞれのベンチマークを報告していただきました。
    - 以下、紹介された方法の一部抜粋。
        - CGI による実行は勧められない。
            - 遅い
            - リクエストを取り零す
        - WEBrick が意外と速い。
            - 起動するまでが遅いので開発には向かない
        - mod_rails
            - 設定の例がよろしくない
                - 正しく設定すれば問題ない? (識者のフォロー求む)
        - ebb はうまく動かなかったらしい。
            - (会場には、うまく動いているという方が数名おられました)
    - **Q&A**
        - *Q.* okkez さんは、どれを使っていますか?
        - *A.* mongrel (無意識に script/server と手が動いてしまうから)

        - *Q.* オススメのものはありますか?
        - *A.* 簡単に使えて情報が多いものを選びましょう。<br>   (会場から、Windows で動かすなら Mongrel がよいという意見がありました)

- Rubyで快適に連投する11の方法 (logger: ひがき)
    - ujihisa さんに Web サービスを快適に使うための工夫についてお話ししていただきました。彼の発表は非常に楽しいのですが、このログからそれが伝わらないのが残念です。<br>
以下は私の気になったキーワードです。
        - output の最適化
        - 開発時間と使用時間の和を最小化する
        - WWW::Mechanize が便利
        - いくつかのおまじないと設定をするだけ
        - 空気読めるライブラリ

    - UI に Vim (エディタ) を使う
        - vimscript の中にヒアドキュメントで Ruby のコードが書ける
        - 自分のメインの入力環境から実行できることが重要
        - Ruby スクリプトを外部コマンドにすることで再利用できる

    - 最後に演習問題がありました。<br>解答は http://coderepos.org へ。

    - **Q&A**
        - *Q.* おまじない部分を自動生成できないか?
        - *A.* スクリプトがあるので後で公開する。
        - *Q.* Web API じゃないのにどうやって自分の欲しい情報が取れるの? 自分のしたいことができるの?
        - *A.* 実際に動かしてみる (試行錯誤?)
        - *Q.* テストはどうやっているのか?
        - *A.* 実際の Web サービスにアクセスする (なんて大胆な!)

- Ruby初級者向けレッスン第20回 (logger: ひがき)
    - okkez さんとモリさんに Ruby の基礎としてデータ型と制御構造についてお話しいただきました。
        - データ型
            - 数値
            - 文字列
            - 範囲
            - 配列
            - ハッシュ
            - シンボル
            - 正規表現
    - 各型のリテラルについて教えてもらいました。
        - 制御構造
            - if/unless
            - case
            - 三項演算子 (制御構造じゃない :-)
            - while
            - loop
            - until
    - **演習問題**
        - 説明が終わるとグループに別れて演習問題を解きました。<br>TA とペアプログラミングで問題を解く人、golf を始める人、テストから書き始める人、ひとりで黙々と解く人など様々でした。<br>FizzBuzz問題を音声合成で読み上げている人が何人かいました。

## 懇親会 ##
- 日時
    - 2008 年 05 月 17 日 (土) 18:00～
- 場所
    - [さざんか亭　本店][8] 

## Lingr ##
- [Ruby勉強会@関西 > Archives > May 17, 2008][9] 

## アンケート ##
- [アンケート & 集計結果][10] 

## 反応リンク集 ##
- [第26回 Ruby/Rails勉強会＠関西に参加 (ekurodaの日記) ][11]
- [というわけで、Ruby勉強会＠関西でした。 (サイログ。MiyakoとかRubyとかなんとか＋Miyako ACCESS MAP) ][12]
- [26th Ruby Kansai Workshop in Kyoto (ZHlog) ][13]
- [第26回 Ruby/Rails勉強会＠関西の初級者レッスンの３問目を解いてみた (hitode909のダイアリー) ][14]
- [第26回 Ruby/Rails勉強会＠関西に行ってみた件とMacでsayを使うときの注意点など (hitode909のダイアリー)][15]
- [Ruby/Rails勉強会@関西 #26 (チナミニ) ][16]
- [第 26 回 Ruby/Rails 勉強会 (初学者の箸置) ][17]
- [第 26 回 Ruby/Rails 勉強会 (ひがきの日記) ][18]
- [第 26 回 Ruby/Rails 勉強会（感想） (winplusの日記) ][19]

<!--   ここからリンク   -->
  [19]: http://d.hatena.ne.jp/winplus/20080517/1211029137
  [18]: http://d.hatena.ne.jp/mas-higa/20080517/1211031545
  [17]: http://d.hatena.ne.jp/tkuro/20080518/1211069093
  [16]: http://d.hatena.ne.jp/Sixeight/20080518/1211101822
  [15]: http://d.hatena.ne.jp/hitode909/20080517/1211066669
  [14]: http://d.hatena.ne.jp/hitode909/20080518/1211123048
  [13]: http://d.hatena.ne.jp/zhesto/20080519/1211185274 
  [12]: http://d.hatena.ne.jp/cyross/20080519/1211202521
  [11]: http://d.hatena.ne.jp/e-kuroda/20080519/1211213291
  [10]: http://q.okkez.net/
  [9]: http://www.lingr.com/room/ruby-kansai/archives/2008/05/17
  [8]: http://www.klb.co.jp/sazanka/sazanka.htm
  [7]: https://github.com/rubykansai/workshops/raw/master/workshop/026/slide.pdf
  [6]: https://github.com/rubykansai/workshops/raw/master/workshop/026/print.pdf
  [5]: https://github.com/rubykansai/workshops/raw/master/workshop/026/rubyoffrails_jp.pdf
  [4]: https://github.com/rubykansai/workshops/raw/master/workshop/026/rails_app_print.pdf
  [3]: https://github.com/rubykansai/workshops/raw/master/workshop/026/rails_app.pdf
  [2]: http://www.kyoto-wu.ac.jp/
  [1]: https://github.com/rubykansai/workshops/wiki

