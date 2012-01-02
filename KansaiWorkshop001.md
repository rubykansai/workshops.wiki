## 第1回 Ruby/Rails勉強会＠関西 (運営: [Ruby関西][1] )

- 日時: 2005-01-22(土) 14:30-17:30 (18:00- 宴会モード)
- 場所: ジェイズ・コミュニケーション株式会社 

## 勉強会 ##

- win32ole
るびまの記事に基づいて
    - COM とは
    - メソッドの調べ方
        - obj.methods - methods
        - ie.ole_methods
    - IE
        - ネットワーク環境が整わなかったので放置
    - Excel
        - オブジェクトモデル
        - Application, Workbook, Worksheet, Range, Rows, Columns
        - Workbook.Open() 絶対パス
        - Workbooks.Close だけでなく Applicatin#Quit も忘れずに
        - Cell.Text と Cell.Value
        - before-after パターン
    - Ruby での Delegate パターン
        - Delegate パターンとは。
            - C++ の pimpl イディオム
        - レシピブックの4つの例
        - オリジナル
            - def のネスト
            - 特異メソッド
            - method_missing
            - __send__

## 宴会モード ##
- 高橋さんが宴会の為だけに来阪！
- おみそれしました
- 30才以下限定勉強会はどうよ
- 昔話
- 昔はメモリが...HDDの容量が...
- 富豪プログラミングだと力がつかない？
- ruby-lang.org について
- 英語サイトはネイティブにおまかせの方向で。
- プロダクトの話は後回しにしてコンテンツの話をしよう！
    - 盛り上がっちゃって肝心な話ができないから
- イテレータとブロック付きメソッド呼び出し
- イテレータは良いとして、ブロック付きメソッド呼び出しは簡潔な言い方がないものか？
    - 既存用語を独自の文脈で使うのは、他の世界の人からいかがなものかと思われてイクナイ
- まつもとさんは Block を使っている(BlockInjection@LinuxMagazin2月号)
    - しかしブロックはコードブロックと被る

<!--   ここからリンク   -->
  [1]: https://github.com/rubykansai/workshops/wiki