## [第8回 Ruby/Rails勉強会＠関西][1]

### Ruby ＋ Win32OLE ＋ InternetExplorer & iTunes by cuzic さん
- サンプルスクリプト:[アーカイブ(ZIP)][2]
- プレゼン資料:[スライド(PPT)][3]　(PDF)[IE_iTunes.pdf][4]
- iTunesライブラリについて:[iTunes のRDoc][5]
- cuzicが使っている日本語音声合成ソフト:[ドキュメントトーカ 日本語音声合成エンジン][6]
- cuzic が使っている音声ファイル速度変更ソフト:[EasyPitchPlus][7]
- cuzic が使っている 遊び用 Rails レンタルサーバ:[RailsPlayground][8]

- irbからiTunesで現在演奏中の曲情報を取得したり、Googleイメージ検索の結果を、iTunesのアートワークに表示したりする手順と、デモを披露してしていただきました。
- 他にWindowsの音声合成機能を利用して、テキストデータを音声データに変換し、iTunesに登録してしまうというデモ実演していただきました。
- 勉強会に使った資料とデモは、下のアドレスから参照できます。
    - http://cuzic.net/kansai-workshop8/index.html

### 多言語連携 by 西本 さん

- 配布資料:[資料(HTML)][9], [資料(PDF)][10]
- サンプルコード:[アーカイブ(ZIP)][11]

- 西本さんがお正月の三が日で作ったという言語間ブリッジDRUMについて説明していただきました。現在のところ、RubyとJavaの間で連携するそうです。
- DRUMの概念、基本的な仕組みの解説から、実際に動作させたデモまでを披露していただきました。
- RubyのソースでJavaのクラスを自然にインスタンス化したり、irbからLookingGlass上で表示されている3Dオブジェクトを操作したり、JavaのGUIからRubyのコードをコールバックで呼び出すなど、強烈な内容です。
- 非常に興味深いプログラムですが、現在は未公開だそうです。ただし近日中に公開される予定とのことですので、期待しましょう！

### 未踏プロジェクト Ruby/TkORCA が目指すもの by 永井秀利さん
- サーバ上で動いているローカルGUIアプリを、ネットワーク経由でクライアントに公開するフレームワーク、Ruby/TkORCAについて説明していただきました。
- 単なる遠隔連携システムではなく、特定のアプリのみを公開し、また、セキュリティ上危険な操作は制限することもできるそうです。GUIプログラム公開の、新たな手段になりそうです。
- サンプルデモは http://131.206.154.81 にブラウザでアクセスするか、vncクライアントで 131.206.154.81 port:5933 にアクセスすることで体験できます。

### Ruby 初級者向けレッスン「Ruby で学ぼう継承と委譲」 by かずひこさん
- 配布資料: [print.pdf][12]
- 演習の解答: [answer.pdf][13]

Forwardableモジュールを使った、他のクラスへの機能委譲について説明していただきました。



<!--   ここからリンク -->
  [13]: https://github.com/rubykansai/workshops/raw/master/workshop/008/answer.pdf
  [12]: https://github.com/rubykansai/workshops/raw/master/workshop/008/print.pdf
  [11]: http://cappuccino.jp/keisuken/ruby/learn-ruby-in-kansai-8/drum-samples.zip
  [10]: http://cappuccino.jp/keisuken/ruby/learn-ruby-in-kansai-8/learn-ruby-in-kansai-8.pdf
  [9]: http://cappuccino.jp/keisuken/ruby/learn-ruby-in-kansai-8/learn-ruby-in-kansai-8.html
  [8]: http://www.railsplayground.com/
  [7]: http://www.vector.co.jp/soft/win95/art/se353931.html
  [6]: http://www.createsystem.co.jp/DTalkerSapi1.html
  [5]: http://cuzic.net/iTunesLib/index.html
  [4]: https://github.com/rubykansai/workshops/raw/master/workshop/008/IE_iTunes.pdf
  [3]: http://cuzic.net/kansai-workshop8/IE_iTunes.ppt
  [2]: http://cuzic.net/kansai-workshop8/samples.zip
  [1]: KansaiWorkshop008
