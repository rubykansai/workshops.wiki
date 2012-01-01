## [第4回 Ruby/Rails勉強会＠関西][1]

### Ruby 初級者向けレッスン
- 資料
    - 配布資料: [print.pdf][2]
    - 1 行だけのログファイル: [log1.txt][3]
    - 53493 行のログファイル: [log3.txt.gz][4]
    - クラス定義ファイル: [apache_log.rb][5]

### 演習問題
1. '/index.rdf'へのアクセスは何回？
2. 最初のMacユーザのアクセスは？
3. Google経由のアクセスは何回？
4. 何曜日のアクセスが一番多い？
5. ブラウザごとのアクセス数ランキングは？

### 解答例
- 解答 [answer.rb][6]

<pre><code>
 A.1
 12323
 
 A.2
 Sun Jun 26 06:14:21 JST 2005
 
 A.3
 419
 
 A.4
 Mon
 
 A.5
 3448 ... NATSU-MICAN/3.1b(20010312)
 3354 ... rAntenna 0.0.5
 2935 ... Mozilla/5.0 (Windows; U; Windows NT 5.1; ja-JP; rv:1.7.8) Gecko/20050511 Firefox/1.0.4
 2699 ... TAMATEBAKO/1.1.66 (2002-03-10-12; http://www.wakaba.jp/~ikemo/soft/tama/)
 2228 ... Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; .NET CLR 1.1.4322)
 1733 ... Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.0)
 1646 ... Mozilla/5.0 (Windows; U; Windows NT 5.0; ja-JP; rv:1.7.8) Gecko/20050511 Firefox/1.0.4
 1559 ... Mozilla/2.0 (compatible; Ask Jeeves/Teoma; +http://sp.ask.com/docs/about/tech_crawling.html)
 1462 ... -
 1361 ... Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)
 1084 ... Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)
</code></pre>

<!--  ここからリンク -->

  [6]: https://github.com/rubykansai/workshops/raw/master/workshop/004/answer.rb
  [5]: https://github.com/rubykansai/workshops/raw/master/workshop/004/apache_log.rb
  [4]: https://github.com/rubykansai/workshops/raw/master/workshop/004/log3.txt.gz
  [3]: https://github.com/rubykansai/workshops/raw/master/workshop/004/log1.txt
  [2]: https://github.com/rubykansai/workshops/raw/master/workshop/004/print.pdf
  [1]: KansaiWorkshop004


