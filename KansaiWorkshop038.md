## 第38回 Ruby/Rails勉強会＠関西 (運営: [Ruby関西][1] )
- 日時:2009 年 10 月 31 日 (土) 13:00～17:30
- 場所:[京都女子大学][2]  S109教室 (予定)
- [交通アクセス][3] 
    - [キャンパスマップ][4] 
        - (19) が S 校舎。
        - (25) 付近がバス停。
- 費用
    - 実費（講師の交通費、配布物の印刷代等）の人数割をご負担ください。前回（同じ会場）は500円でした。
- 定員
    - 56名

## プログラム (発表順) ##

- **RSpec　ーその知られざる抹茶の世界（タイポ） by 西村友裕(Sixeight)さん**
    - 概要
        - RSpecが提供している便利マッチャたちを紹介します
    - 時間
        - 30分
    - 発表資料
        - [スライド][5] 

- **デスクトップアプリを作ってみよう by アジャイルかわばた**
    - 概要
        - 簡単なデスクトップアプリをwxRubyを使って皆と相談しながら作ってみる。せっかくなんで、DBとやり取りしたいから、ActiveRecordの代わりとして注目されているDataMapperを使ってみる。（初級）
    - 時間
        - 50分
    - 発表資料
        - [CustomerApp.rb][6]

- **Hacking parse.y by ujihisaさん**
    - 概要
        - parse.yは、まつもと氏が開発したRuby処理系本体のうち、Rubyのソースコードを解析するための処理が書かれているファイルであり、最もごちゃごちゃして敬遠されている部分でもある。本発表では、parse.yがいかにしてソースコードを解析していくかを、実際にパーサの挙動を上書きするなどして理解を進める。例えば、誰もが一度は何故存在しないのか疑問に思ったであろうインクリメンタル演算子++を実際に使えるよう改変に試みる。

        - One of the darkest sides of Ruby is the parser. I tried to fix the notation or the syntax of ruby so as to understand the MRI implementation more deeply. This talk will introduce how input codes are parsed, and how to cook the parser for a programmer who has never looked the ruby implementation's source codes. It would be better you fetch and build Ruby1.9.2dev in advance.
    - 時間
        - 45分
    - 発表資料

- **初級者向けレッスン第32回 by okkezさん**
    - 概要
        - Ruby での初歩的なテスト駆動開発
    - 時間
        - 90分
    - 発表資料
        - [print.pdf][7], [slide.pdf][8]
    - 解答例
        - http://gist.github.com/224851 [第30回 Ruby/Rails勉強会@関西][9]

## ログ ##
- [[KansaiWorkshop038Log]]

## トラックバック ##
- 自分で書いてくれると助かります。
- http://ujihisa.blogspot.com/2009/10/38th-kansai-ruby-workshop.html

## アンケート ##
- http://q.okkez.net/subjects/21


<!--     ここからリンク     -->
  [9]: KansaiWorkshop030
  [8]: https://github.com/rubykansai/workshops/raw/master/workshop/038/slide.pdf
  [7]: https://github.com/rubykansai/workshops/raw/master/workshop/038/print.pdf
  [6]: https://github.com/rubykansai/workshops/blob/master/workshop/038/CustomerApp.rb
  [5]: http://www.slideshare.net/Sixeight/introduce-rspecs-matchers
  [4]: http://www.kyoto-wu.ac.jp/student/campus/map/index.html
  [3]: http://www.kyoto-wu.ac.jp/access/index.html
  [2]: http://www.kyoto-wu.ac.jp/
  [1]: https://github.com/rubykansai/workshops/wiki