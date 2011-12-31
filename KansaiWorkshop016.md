## 第16回 Ruby/Rails勉強会＠関西 (運営: [Ruby関西][1] )
- 日時: 2007 年 6 月 16 日 (土) 13:00～17:30
- 場所: 京都女子大 J校舎4F J420教室
- アクセス
    - http://www.cs.kyoto-wu.ac.jp/~konami/map/J/
- 費用
    - 実費（講師の交通費、配布物の印刷代等）の人数割をご負担ください。前回（同じ会場）は500円でした。
- 定員
    - 定員は設定しません。

## プログラム ##

- **「Ruby初級者向けレッスン第13回」 by okkezさん & サカイさん**
    - セッション概要
        - メソッド定義の方法と前回扱わなかった例外を解説します。<br/>
          時間があればどういうことを考えてこれらを使用すれば、良いプログラムを書くことができるかということまでお話できればいいなあと、考えています。
    - プロフィール
        - okkez
            - 社会人三年目。仕事に飽きると、Rubyでツールを作ります。どんなツールかは機会があれば、お話ししたいと思います。Rubyリファレンスマニュアル(るりま)のお手伝いをぼちぼちやっています。また、最近は関数型言語(Erlang, Haskell)を勉強中です。 
        - サカイ
            - 「いつになっても、Ruby初心者です。今年最後の学生生活を学生という身分をフルに活用して満喫したいです！」 
    - 配布資料 & 演習課題解答例
        - [print.pdf][2]
        - [slide.pdf][3]
        - [answer.pdf][4]

- **「丸投げシリーズ: Ruby ＋ Win32OLE ＋ Adobe Illustrator」 by 志村さん**
    - セッション概要
        - Ruby から Adobe Illustrator を操作して図や絵を書くことについて解説します。マウスで図を書くのは難しいものです「座標なんて三角関数で計算すればいいのに。コンピュータだったら座標計算くらい機械がやれよ !」
    - [Adobe Illustrator CS2 体験版][5] 
    - プロフィール
        - 学生時代は京都に 15年くらいいました。今は印刷会社に勤める (Web系) プログラマーです。ちょっと前のはなしです、折り紙の図が欲しいと頼まれました。後工程のイラストレーターさんやデザイナーさんのために、 Adobe Illustrator 形式のファイルが望ましいと言われました。もう、Ruby でやるしかないと思いました。

- **「RubyKaigi2007レポート」 by 有志一同**
    - セッション概要
        - RubyKaigi2007の様子を、参加者がレポートします。

- **「純粋関数型言語Ruby」 by 氏久**
    - セッション概要
        - Ruby初心者に送る、純粋関数型言語Rubyの入門。Hello, Worldから遅延評価・部分適用まで。

- **「30分で分かる継続の使い方(仮)」 by yharaさん**
    - プロフィール
        - yhara
            - [京大マイコンクラブ][6] に所属する大学院生。RubyとはC Magazineのスクリプト言語特集で出合って以来6年目の付き合いとなる。代表作はたぶん[Ruby/SDLスターターキット][7] 。

## 懇親会 ##
- 日時
    - 2007 年 6 月 16 日 (土) 18:00～（予定）
- 場所
    - [酔心 京都駅前店][8] 

会費
およそ社会人:学生 = 2:1 の比率でご負担ください。前回は 3500 円、2000 円でした。

締切
2007 年 6 月 15 日 (金) 17:00 まで

## ログ ##
- 丸投げシリーズ: Ruby + WIN32OLE + Illustrator by 志村さん
    - Illustratorでプレゼン作成中、大きい文字が出ては消えていく。
    - 実例
        - 豆本。
        - 実物をまわす。
    - 自己紹介
        - 欧文印刷という会社でプログラマ。
        - 印刷受発注、自動組版など。
    - 作品紹介
        - 漫画のキャラクタ
            - http://www.geocities.co.jp/technopolis9587/chiyochichi/tiyotiti.htm
            - この頃はまだ Ruby/GD だった
        - ハロの展開図
            - http://www.geocities.co.jp/technopolis9587/rubyillustrator/halo/halo.html
            - これはもう Illustrator/Ruby。以下も
        - 雪の結晶
            - http://www.geocities.co.jp/technopolis9587/snow/
        - かえる
        - 猫
    - はじまり
        - 早川文庫JA、北野勇作著「どうぶつ図鑑」
        - 動物折り紙の展開図がほしい、後工程にデザイナさんがかかわるので、Illustrator形式でほしいといわれた。
        - Illustratorがスクリプトで操作できる。Rubyでやるしかない。
    - コードの説明
<pre><code>
@illustrator = WIN32OLE.connect Application
@document = @illustrator.Documents.Add AiDocument
@magenta = WIN32OLE.new CMYKColor
@magenta.Cyan, @magenta.Magenta ... = 0, 100, ...
</code></pre>
<pre><code>
@document.Layers.Add.Name = ...
</code></pre>
        - Adobe系のアプリケーションはWIN32OLE.connectでつなげるのがよい。
            - Illustrator を WIN32OLE.new で生成すると、95-Me系ではちゃんと生成できなかったり、NT系では可視性に問題が出たりする。
        - 文字のスタイルを指定するときは、TextRangeというオブジェクトを使用する(ver10)。(CS以降では (TextRange.)CaracterAttributes)
        - RasterImage?で画像を貼り付けられる。
<pre><code>
if $0 == __FILE__
</code></pre>
        - ActiveScriptRubyはテンポラリファイルを作って実行するので、↑が使えないらしい。
            - デスクトップやどこかでの、右クリックからの Run...起動は、cscript や wscript 経由の起動になり、 が RSC.tmp.rb みたいな感じになります。ダブルクリックや Open での起動、コマンドラインからの起動なら従来通りで大丈夫と思います。
    - MyBooks.jp
        - ブログを本にするサービス。
        - http://mybooks.jp/
        - WebObjects + Java
        - 豆本サービスを企画中。
    - 参考サイト
        - [Win32OLE 活用法 【第 4 回】 Adobe Illustrator][9] 
        - [ActiveScriptRubyでIllustrator10][10] 
        - [Developer Resources][11] 
        - [Illustrator10 自動化作戦][12] 
        - [イラレで便利][13] 
    - もっとデモ
        - 雪の結晶
        - IllustratorでERb。LLのお題？
            - LLDN キミならどう書く「Ruby」(規定演技)の発表資料
            - http://ll.jus.or.jp/2005/files/IlluCalc-LLDN2005a.zip
    - 質疑応答
    - Macでも使いたい
        - [RubyOSA: Ruby/AppleEvent Bridge][14] とかJavaScriptとか。
        - JavaScriptだと、OS周りの機能が使えない。
    - 変なプロセスが残ったりしない？
        - 手で消したり、コマンドラインツールが増えたのでそれを使えばよい？
        - Tasklist: ローカル コンピュータまたはリモート コンピュータのどちらかで実行されているすべてのタスクについて、アプリケーションとサービスの一覧をプロセス ID (PID) と共に表示します。
    - 参考資料
        - プレゼンソース
            - [RubyOleIllustrator.rb][15]
            1. 当日の物とは若干の修正があります
                - 「I」と「l」の見分けがつくようなフォントにしました
                - その際、字詰めや表現等若干の修正をしています、ロジックも
            2. 実行はなかなか難しいと思います、ごめんなさい
                - 指定のフォントがないとエラーになり、実行が止まります
                - イメージファイルはローカルパスにしています(きっとファイルがなくてエラーになり、実行が止まります)
                - ver 10.0.3 での実行しか確認していません
                - CS2 体験版でも実行できるように改造しようかと思ったんですが、現在のコードでは両対応(フォントも大変) は難しいです、あきらめました。御免なさい。
                - CS版でも駄目だと思います

- 「20分で分かる継続の使い方」 by yharaさん
    - 時間の都合で30分から20分に短縮
    - 内容:
        - 継続って何?
        - 継続はすごい
        - 継続は危ない
    - 継続(continuation, callcc)って何?:
        - プログラムは順次実行、分岐、繰り返しで構成されている。
        - rubyは上記3つに加えてワープがある→このワープを実現するのがcallcc
    - ゲームで考えてみよう:
        - class Matsumotoというクラスがあるとする(Matsumotoは勇者の名前です)
            - 王様と話すとセーブ出来る
            - 死亡→セーブポイントから再開
    - このセーブ機能を実現するのがcallcc:
        - callccでセーブ
        - cc.callでロード
<pre><code>
  $cc = nil
  def test
    print 2
    callcc{|cc| $cc=cc}
    print 3
    print 4
  end
  print 1
  test
  $cc.call
</code></pre>
        - callcc{|cc| $cc=cc}で$ccに状態を保存(ccはContinuationクラスのインスタンス)
        - $cc.callでcallccの次の行からを実行
        - call時に引数を指定した場合、再開時のcallccの戻り値になる。
    - 継続はすごい:
        - 3重ループを一発で脱出出来る
<pre><code>
callcc{|cc|
         for
           for
            for
              cc.call
            end
          end
        end
      }
</code></pre>
        - throw,catchでも出来てしまうけど
    - メソッドを少しずつ実行する:
        - callccが呼ばれた時点でセーブしてreturn
        - 次回呼出時にセーブしたところから再開
    - 全探索を簡単に:
        - Baker, Cooper, Fletcher, MillerとSmithは五階建てアパートの異なる階に住んでいる。
        - Bakerは最上階に住むのではない。
        - Cooperは最下階に住むのではない。 
        - Fletcherは最上階にも最下階にも住むのではない。
        - MillerはCooperより上の階に住んでいる。
        - SmithはFletcherの隣の階に住むのではない。
        - FletcherはCooperの隣の階に住むのではない。
        - それぞれはどの階に住んでいるか。
             - 元はSICPらしい
    - その他:
        - generator.rb
        - ppp
            - pデバッグを自動化する
            - 1.8.5以降では動かない
    - 継承は危ない:
        - バグの温床になる
    - まとめ:
        - 継続を使うとスパゲッテイコードが簡単に書ける
        - 処理は強力
        - 他人に読めないコードになりやすい
        - 楽しい、けど思いもよらないバグを生成
        - 将来なくなるかも…

## コメント 
- 2007-06-16 (土) 22:48:05 mish : 初級者向けレッスン面白かったです。上級者のコードも見てみたい。
- 2007-06-17 (日) 01:46:51 Raito : http://valkyrja.ddo.jp/~raito/hiki/?2007-06-16

## 反応リンク集
- [Ruby関西勉強会第１６回に参加 (会者定離で以降) ][16]
- [第16回Ruby勉強会＠関西に行ってきた (Kanasansoft Web Lab.)][17]
- [Ruby勉強会＠関西-16 (Nov's daily? report) ][18]
- http://d.hatena.ne.jp/hakobe932/20070616/1182015552
- [MDD (サイログ。MiyakoとかRubyとかなんとか＋Miyako ACCESS MAP) ][19]
- [第16回Ruby勉強会とAMB (はこべにっき#)][20]
- [【Ruby関西】RubyプログラムからJavaの匂いを消したい (プログラマの思索) ][21]

<!--  ここからリンク   --> 
  [21]: http://forza.cocolog-nifty.com/blog/2007/06/rubyrubyjava_93e5.html
  [20]: http://d.hatena.ne.jp/hakobe932/20070616/1182015552
  [19]: http://d.hatena.ne.jp/cyross/20070617/1182076198
  [18]: http://nov.tdiary.net/20070616.html#p01
  [17]: http://www.kanasansoft.com/weblab/2007/06/16ruby.html
  [16]: http://d.hatena.ne.jp/murase_syuka/20070620/1182347865
  [15]: https://github.com/rubykansai/workshops/raw/master/workshop/016/RubyOleIllustrator.rb
  [14]: http://rubyosa.rubyforge.org/
  [13]: http://d-p.2-d.jp/ai-js/
  [12]: http://www.amazon.co.jp/Illustrator10%E8%87%AA%E5%8B%95%E5%8C%96%E4%BD%9C%E6%88%A6with-JavaScript-%E5%8F%A4%E7%B1%8F-%E4%B8%80%E6%B5%A9/dp/4839913544
  [11]: http://partners.adobe.com/public/developer/photoshop/sdk/index_scripting.html
  [10]: http://www.geocities.co.jp/Technopolis/9587/rubyillustrator/memo.html
  [9]: http://jp.rubyist.net/magazine/?0006-Win32OLE
  [8]: http://www.suishin.co.jp/suishin/
  [7]: http://mono.kmc.gr.jp/~yhara/w/?RubySDLStarterKit
  [6]: http://www.kmc.gr.jp/
  [5]: http://www.adobe.com/jp/products/illustrator/demodnld.html
  [4]: https://github.com/rubykansai/workshops/raw/master/workshop/016/answer.pdf
  [3]: https://github.com/rubykansai/workshops/raw/master/workshop/016/slide.pdf
  [2]: https://github.com/rubykansai/workshops/raw/master/workshop/016/print.pdf
  [1]: https://github.com/rubykansai/workshops/wiki