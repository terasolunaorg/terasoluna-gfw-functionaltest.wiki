terasoluna-gfw-web/ELfunctions
================================================================================

org.terasoluna.gfw.web.elパッケージのテスト

EL式の出力テスト
--------------------------------------------------------------------------------

テストケースクラス:

1. XSS 対策確認
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 1.1 
     - | 20X系
     - | XSSを引き起こす値が入力された場合のテスト(alert(""))
     - * 入力値が、<script>alert("XSS Attack")</script>
       * 入力値をf:h()で出力する
     - * 出力された値が、<script>alert("XSS Attack")</script> であること
       * alertのダイアログが出力されていないこと
   * - | 1.2 
     - | 20X系
     - | XSSを引き起こす値が入力された場合のテスト(alert(''))
     - * 入力値が、<script>alert('XSS Attack')</script>
       * 入力値をf:h()で出力する
     - * 出力された値が、<script>alert('XSS Attack')</script> であること
       * alertのダイアログが出力されていないこと
   * - | 1.3 
     - | 20X系
     - | エスケープ対象外の値の場合のテスト
     - * 入力値が、「Spring Framework」 
       * 入力値をf:h()で出力する
     - * 出力された値が、Spring Framework であること


2. URL文字列のエンコードの出力確認
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 2.1 
     - | 20X系
     - | URL文字列がエンコードが行われるかを確認するテスト
     - * 入力値が、http://localhost:8080/spring?hl=ja&tab=Tw#hl=ja&q=あいうえお
       * 入力値をf:u()で出力する
     - * 出力された値が、http://localhost:8080/spring?hl%3Dja%26tab%3DTw%23hl%3Dja%26q%3D%E3%81%82%E3%81%84%E3%81%86%E3%81%88%E3%81%8A であること
   * - | 2.2 
     - | 20X系
     - | URL文字列対象外の文字列がエンコードされないことを確認するテスト
     - * 入力値が、http://localhost:8080/spring
       * 入力値をf:u()で出力する
     - * 出力された値が、http://localhost:8080/spring であること
   * - | 2.3 
     - | 20X系
     - | URLエンコードを確認するテスト(記号)
     - * 入力値が、TEST[]#+=&TEST
       * 入力値をf:u()で出力する
     - * 出力された値について、RFC3986で定義されたqueryで使用できない記号 [,],# がURLエンコードされて出力されていること
       * 出力された値について、queryのvalueとしてURLエンコードする必要のある記号 &,+,= がURLエンコードされて出力されていること

3. 改行文字の出力確認
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 3.1 
     - | 20X系
     - | 改行文字が入力された場合、<br/>タグに置換されることのテスト
     - * 入力値が、Spring<改行>mvc<改行>spring mvc
       * 入力値をf:br()で出力する
     - * 出力された値が、Spring<br />mvc<br />spring mvc であること
   * - | 3.2 
     - | 20X系
     - | 改行文字が入力されていない場合、<br/>タグに置換されないことのテスト
     - * 入力値が、Spring_Mvc
       * 入力値をf:br()で出力する
     - * 出力された値が、Spring_Mvc であること


4. 指定文字数での出力確認
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 4.1 
     - | 20X系
     - | 指定文字数で文字列が表示されることのテスト
     - * 入力値が、SpringSpringSpringSpringSpringS
       * 入力値をf:cut("表示文字", 30)で出力する
     - * 出力された値が、SpringSpringSpringSpringSpring が出力されていること
   * - | 4.2 
     - | 20X系
     - | 指定文字数以下の場合、文字列が表示されることのテスト
     - * 入力値が、SpringSpringSpringSpringSprin
       * 入力値をf:cut("表示文字", 30)で出力する
     - * 出力された値が、SpringSpringSpringSpringSprin が出力されていること
   * - | 4.3 
     - | 20X系
     - | 指定文字数と同数の場合文字列が表示されることのテスト
     - * 入力値が、SpringSpringSpringSpringSpring
       * 入力値をf:cut("表示文字", 30)で出力する
     - * 出力された値が、SpringSpringSpringSpringSpring が出力されていること
   * - | 4.4 
     - | 20X系
     - | 指定文字数で文字列が表示されることのテスト(マルチバイト文字の入力)
     - * 入力値が、スプリングエムブイシー（ＳＰＲＩＮＧ　ＭＶＣ）、スプリングセキュリティー
       * 入力値をf:cut("表示文字", 30)で出力する
     - * 出力された値が、スプリングエムブイシー（ＳＰＲＩＮＧ　ＭＶＣ）、スプリングセ であること



5. リンク文字列の出力確認
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 5.1 
     - | 20X系
     - | 文字列内のURL部分(http～)がリンク表示されることのテスト
     - * 入力値が、"123456789http://example.com/tour/ 01234567890"
       * 入力値をf:link()で出力する
     - * 出力された値が、 "123456789<a href="http://example.com/tour/">http://example.com/tour/</a> 01234567890" で出力されていること
   * - | 5.2 
     - | 20X系
     - | 文字列内のURL部分(https～)がリンク表示されることのテスト
     - * 入力値が、"123456789https://example.com/tour/ 01234567890"
       * 入力値をf:link()で出力する
     - * 出力された値が、 "123456789<a href="https://example.com/tour/">https://example.com/tour/</a> 01234567890" で出力されていること
   * - | 5.3 
     - | 20X系
     - | 文字列がURLパターンにマッチしない場合、リンク表示されないことのテスト
     - * 入力値が、"123456789ttps://example.com/tour/ 01234567890"
       * 入力値をf:link()で出力する
     - * 出力された値が、"123456789ttps://example.com/tour/ 01234567890" で出力されていること
   * - | 5.4 
     - | 20X系
     - | f:u()関数を用いてURLエンコーディングした文字を含むURL文字列が、f:link()でリンク表示されることのテスト
     - * 入力値(クエリパラメータ値)が、"tera&1"
       * 入力値(クエリパラメータ値)をf:u()関数でURLエンコードする
       * URLパスとf:u()関数でURLエンコードした入力値(クエリパラメータ値)を組み合せた文字列を、f:link()で出力する
     - * 出力された値が、<a href="http://localhost:8080/terasoluna-gfw-functionaltest-web/el/output_05_04?name=tera%261">http://localhost:8080/terasoluna-gfw-functionaltest-web/el/output_05_04?name=tera%261</a> で出力されていること
       * 指定した値がページ検索時に引き継がれること。




6. クエリ表示の出力確認
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 6.1 
     - | 20X系
     - | Mapがクエリ表示されることを確認するテスト
     - * 出力値(Map)をf:query()で出力する
       * 出力するMapの値は以下のパターンを設定する
       * java.util.Date、String、int
     - * クエリ形式(&Key=Value)で表示されること
   * - | 6.2 
     - | 20X系
     - | 表示されるqueryの先頭の「&」が出力されていること、Mapがクエリ表示されることを確認するテスト
     - * 出力値(Map)をf:query()で出力する
       * 出力するMapの値は以下のパターンは以下を設定する
       * String、Long、Boolean、DateTime
       * クエリ表示される先頭に & を設定しておく
     - * クエリ形式(&Key=Value)で表示されること
       * 先頭の&がURLエンコードして表示されていること
   * - | 6.3 
     - | 20X系
     - | JavaBeanがクエリ表示されることを確認するテスト
     - * 出力値(JavaBean)をf:query()で出力する
       * 出力するJavaBeanの値は任意、型は以下のパターンを設定する
       * String、List<String>、boolean、int、java.util.Date
       * 検索フォーム + PaginationTag を使用
     - * クエリ形式(&Key=Value)で表示されること
   * - | 6.4 
     - | 20X系
     - | JavaBeanがクエリ表示されることを確認するテスト(値=null)
     - * 出力値(JavaBean)をf:query()で出力する
       * 出力するJavaBeanの値はNULL、型は以下のパターンを設定する。
       * String、List<String>、java.util.Date
       * 検索フォーム + PaginationTag を使用
     - * クエリ形式(&Key=Value)で表示されること
   * - | 6.5 
     - | 20X系
     - | XSS対策を確認するテスト
     - * 出力値(JavaBean)をf:query()で出力する
       * 出力するJavaBeanの値は <script>alert('XSS Attack')</script> を指定する。
     - * 出力値がエスケープされて出力されていること
   * - | 6.6 
     - | 20X系
     - | URLエンコードを確認するテスト(3バイト文字)
     - * 出力値(JavaBean)をf:query()で出力する
       * 出力するJavaBeanの値は あいうえお を指定する。
     - * 出力された、クエリの値がURLエンコードされて出力されていること
   * - | 6.7 
     - | 20X系
     - | Map、JavaBean以外のオブジェクトを指定してクエリが表示されないことを確認するテスト
     - * 出力値(List<String>)をf:query()で出力する
     - * 何も出力されないこと
   * - | 6.8 
     - | 20X系
     - | URLエンコードを確認するテスト(記号)
       | 試験参照　https://github.com/terasolunaorg/terasoluna-gfw/issues/9
     - * 出力値(JavaBean)をf:query()で出力する
       * 出力するJavaBeanの値は、RFC3986で定義されたqueryで使用できない記号 [,],# を指定する。
       * 出力するJavaBeanの値は、web上でエスケープする必要がある記号 &,+,= を指定する。
     - * 出力されたクエリの値について、RFC3986で定義されたqueryで使用できない記号がURLエンコードされて出力されていること
       * 出力されたクエリの値について、web上でエスケープする必要がある記号がURLエンコードされて出力されていること



7. XSS 対策確認(Javascript)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 7.1 
     - | 20X系
     - | Javascriptの出力値にXSSを引き起こす値が入力された場合のテスト(alert(''))
     - * 入力値が、"</script><script>alert('XSS Attack');</script>"
       * 入力値をf:js()で出力する
     - * 出力された値が、"</script><script>alert('XSS Attack');</script>" であること
   * - | 7.2 
     - | 20X系
     - | Javascriptの出力値にXSSを引き起こす値が入力された場合のテスト(alert(""))
     - * 入力値が、"</script><script>alert("XSS Attack");</script>"
       * 入力値をf:js()で出力する
     - * 出力された値が、"</script><script>alert("XSS Attack");</script>"であること
   * - | 7.3 
     - | 20X系
     - | エスケープ対象外の値の場合のテスト
     - * 入力値が、「Spring Framework」 
       * 入力値をf:js()で出力する
     - * 出力された値が、Spring Framework であること


8. XSS 対策確認(Event Handler)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 8.1 
     - | 20X系
     - | Event Handlerの出力値にXSSを引き起こす値が入力された場合のテスト(alert(''))
     - * ハンドラの入力値が、"');alert(\'XSS Attack\');// . )"
       * 入力値をf:hjs()で出力する
     - * 出力された値が、"input ');alert('XSS Attack');// . )"" であること
   * - | 8.2 
     - | 20X系
     - | Event Handlerの出力値にXSSを引き起こす値が入力された場合のテスト(alert(""))
     - * ハンドラの入力値が、"');alert(\"XSS Attack\");// . )"
       * 入力値をf:hjs()で出力する
     - * 出力された値が、"input ');alert("XSS Attack");// . )"であること
   * - | 8.3 
     - | 20X系
     - | エスケープ対象外の値の場合のテスト
     - * ハンドラの入力値が、「Spring Framework」 
       * 入力値をf:hjs()で出力する
     - * 出力された値が、Spring Framework であること


