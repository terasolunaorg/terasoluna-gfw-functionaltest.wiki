terasoluna-gfw-web/CodeList
====================================================================================================

SimpleMapCodelistテスト
----------------------------------------------------------------------------------------------------

テストケースクラス: 

1.CodeListを画面に取得され、submitしたらkeyの値が送られることをテストする
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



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
     - | CodeListのBean定義にコードの定義がある。
     - * Bean定義ファイルにCL_CODELIST01_01の定義がある。
       * CL_CODELIST01_01に「Key1->label1, key2->label2, key3->label3」の定義がある。
       * JSPにCL_CODELIST01_01を利用されている。
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
       * 「label1」を選択し、Submitボタンを押下時、次の画面で「key1」を表示されることを確認する。
       * 「label2」を選択し、Submitボタンを押下時、次の画面で「key2」を表示されることを確認する。
       * 「label3」を選択し、Submitボタンを押下時、次の画面で「key3」を表示されることを確認する。
   * - | 1.2 
     - | 20X系
     - | CodeListのBean定義にコードの定義がない。
     - * Bean定義ファイルにCL_CODELIST01_02の定義がある。
       * CL_CODELIST01_02の定義に「Map」propertyが存在しない。（コードの定義はない）
       * JSPにCL_CODELIST01_02を利用されている。
     - * 確認画面に空のセレクトボックスが表示されることを確認する。


NumberRangeCodeListテスト
----------------------------------------------------------------------------------------------------

テストケースクラス: 

2.CodeListを画面に取得され、submitしたらkeyの値が送られることをテストする
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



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
     - | FromとTo属性の指定がある。From < To。Intervalの指定がない。
     - * Bean定義ファイルにCL_CODELIST02_01の定義がある。
       * CL_CODELIST02_01のfromプロパティのvalue属性の値は「1」。
       * CL_CODELIST02_01のfromプロパティのvalue属性の値は「5」。
       * CL_CODELIST02_01にintervalプロパティの指定はない。
       * JSPにCL_CODELIST02_01を利用されている。
     - * 確認画面のセレクトボックスに「1,2,3,4,5」を表示されることを確認する。
       * 「1」を選択し、Submitボタンを押下時、次の画面で「1」を表示されることを確認する。
       * 「2」を選択し、Submitボタンを押下時、次の画面で「2」を表示されることを確認する。
       * 「3」を選択し、Submitボタンを押下時、次の画面で「3」を表示されることを確認する。
       * 「4」を選択し、Submitボタンを押下時、次の画面で「4」を表示されることを確認する。
       * 「5」を選択し、Submitボタンを押下時、次の画面で「5」を表示されることを確認する。
   * - | 2.2 
     - | 20X系
     - | FromとTo属性の指定がある。From > To。Intervalの指定がない。
     - * Bean定義ファイルにCL_CODELIST02_02の定義がある。
       * CL_CODELIST02_02のfromプロパティのvalue属性の値は「5」。
       * CL_CODELIST02_02のfromプロパティのvalue属性の値は「1」。
       * JSPにCL_CODELIST02_02を利用されている。
     - * 確認画面のセレクトボックスに「5,4,3,2,1」を表示されることを確認する。
       * 「3」を選択し、Submitボタンを押下時、次の画面で「3」を表示されることを確認する。 
   * - | 2.3 
     - | 20X系
     - | FromとTo属性の指定がある。From > To。Intervalの指定がある。
     - * Bean定義ファイルにCL_CODELIST02_03の定義がある。
       * CL_CODELIST02_03のfromプロパティのvalue属性の値は「5」。
       * CL_CODELIST02_03のfromプロパティのvalue属性の値は「1」。
       * CL_CODELIST02_03の intervalプロパティのvalue属性の値は「3」。
       * JSPにCL_CODELIST02_03を利用されている。
     - * 確認画面のセレクトボックスに「5,2」を表示されることを確認する。
       * 「2」を選択し、Submitボタンを押下時、次の画面で「2」を表示されることを確認する。
   * - | 2.4
     - | 20X系
     - | FromとTo属性の指定がある。From > To。Intervalの指定がある。labelFormatとvalueformatの指定がある。
     - * Bean定義ファイルにCL_CODELIST02_04の定義がある。
       * CL_CODELIST02_04のfromプロパティのvalue属性の値は「5」。
       * CL_CODELIST02_04のfromプロパティのvalue属性の値は「1」。
       * CL_CODELIST02_04の intervalプロパティのvalue属性の値は「3」。
       * CL_CODELIST02_04の labelFormatプロパティのvalue属性の値は「%02d」。
       * CL_CODELIST02_04の valueFormatプロパティのvalue属性の値は「%03d」。
       * JSPにCL_CODELIST02_04を利用されている。
     - * 確認画面のセレクトボックスに「05,02」を表示されることを確認する。
       * 「02」を選択し、Submitボタンを押下時、次の画面で「002」を表示されることを確認する。



JdbcCodeListテスト
----------------------------------------------------------------------------------------------------

テストケースクラス: 

3.CodeListを画面に取得され、submitしたらkeyの値が送られることをテストする
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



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
     - | 複数レコードを返すqueryが指定されていて、lazyInitが無効になっている
     - * Bean定義ファイルにCL_CODELIST_ITEM1の定義がある。
       * CL_CODELIST_ITEM1のquerySQLプロパティのvalue属性の値は「select code, label from item1 ORDERBY code」。
       * codelist4テーブルに「Key1->label1, key2->label2, key3->label3」が登録されている。
       * CL_CODELIST_ITEM1にlazyInitプロパティが指定されてない。
       * JSPにCL_CODELIST_ITEM1を利用されている。
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
       * 「label1」を選択し、Submitボタンを押下時、次の画面で「key1」を表示されることを確認する。
   * - | 3.2 
     - | 20X系
     - | 0レコードを返すqueryが指定されていて、lazyInitが無効になっている
     - * Bean定義ファイルにCL_CODELIST_ITEM2の定義がある。
       * CL_CODELIST_ITEM2のquerySQLプロパティのvalue属性の値は「select code, label from item2 ORDERBY code」。
       * CL_CODELIST_ITEM2にlazyInitプロパティが指定されてない。
       * JSPにCL_CODELIST_ITEM2を利用されている。
     - * 確認画面に空のセレクトボックスが表示されることを確認する。
   * - | 3.3
     - | 20X系
     - | 例外を発生させるQueryが指定されていて、lazyInitが有効になっている
     - * Bean定義ファイルにCL_CODELIST_WRONG_ITEMの定義がある。
       * CL_CODELIST_WRONG_ITEMのquerySqlプロパティのvalue属性の値は「select code, label_wrong from item2 ORDERBY code」
       * CL_CODELIST_WRONG_ITEMのlazyInitプロパティのvalue属性の値は「true」になっている。
       * JSPにCL_CODELIST_WRONG_ITEMを利用されている。
     - * DB例外が発生することを確認する。


4.refresh機能によってCodeList内容が更新されたことを確認する
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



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
     - | schedulerを使ってrefreshメソッドを呼ぶ
     - * TODO
     - * TODO
   * - | 4.2 
     - | 20X系
     - | ビジネスロジックでrefreshメソッドを呼ぶ(更新した場合)
     - * Bean定義ファイルにCL_CODELIST_ITEM1の定義がある。
       * CL_CODELIST_ITEM1のquerySQLプロパティのvalue属性の値は「select code, label from item1 ORDERBY code」。
       * CL_CODELIST_ITEM1テーブルに「Key1->label1, key2->label2, key3->label3」が登録されている。
       * JSPにCL_CODELIST_ITEM1を利用されている。
       * 確認画面で更新ボタンを押下時、テーブル管理画面へ遷移し、そこからテーブル登録データを更新する
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
       * 「テーブル更新」ボタンを押下してテーブル管理画面へ遷移する。
       * そこで「key2 -> label2」を「bbb -> aaa」に変更して「確認画面へ」を押す。
       * 確認画面セレクトボックスに「label1, label2, label3」を表示されることを確認する。
       * 「refresh」ボタンを押下し、確認画面へ遷移する
       * 確認画面でセレクトボックスは「label1, aaa, label3」になっていることを確認する。
   * - | 4.3 
     - | 20X系
     - | ビジネスロジックでrefreshメソッドを呼ぶ(追加した場合)
     - * Bean定義ファイルにCL_CODELIST_ITEM1の定義がある。
       * CL_CODELIST_ITEM1のquerySQLプロパティのvalue属性の値は「select code, label from item1 ORDERBY code」。
       * CL_CODELIST_ITEM1テーブルに「Key1->label1, key2->label2, key3->label3」が登録されている。
       * JSPにCL_CODELIST_ITEM1を利用されている。
       * 確認画面で更新ボタンを押下時、テーブル管理画面へ遷移し、そこからテーブル登録データを追加する
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
       * 「テーブル更新」ボタンを押下してテーブル管理画面へ遷移する。
       * そこでkeyが「key4」、labelが「label4」で追加して「確認画面へ」を押す。
       * 確認画面セレクトボックスに「label1, label2, label3」を表示されることを確認する。
       * 「refresh」ボタンを押下し、確認画面へ遷移する
       * 確認画面でセレクトボックスは「label1, label2, label3、label4」になっていることを確認する。



5.CodeListへのアクセスはThread-safeであることを確認する
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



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
     - | TODO
     - * TODO
     - * TODO



SimpleI18nCodeListテスト
----------------------------------------------------------------------------------------------------

テストケースクラス: 

6.CodeListを画面に取得され、ロケールに応じたラベルが表示されることをテストする
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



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
     - | CodeListはen、ja locale をrowsで定義する。画面のLocaleはenに設定する。
     - * Bean定義ファイルにCL_CODELIST06_01がrowsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_01を利用されている。
       * リクエストのLocaleはenにしてある。
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
   * - | 6.2 
     - | 20X系
     - | CodeListはen、ja locale をrowsで定義する。画面のLocaleはja_JPに設定する。
     - * Bean定義ファイルにCL_CODELIST06_01がrowsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_01を利用されている。
       * リクエストのLocaleはja_JPにしてある。
     - * 確認画面のセレクトボックスに「ラベル1, ラベル2, ラベル3」を表示されることを確認する。 
   * - | 6.3
     - | 20X系
     - | CodeListはen、ja locale をrowsで定義する。画面のLocaleはfrに設定する。fallbackToの設定はしない。
     - * Bean定義ファイルにCL_CODELIST06_01がrowsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_01を利用されている。
       * SimpleI18nCodeListの設定でfallbackToの設定は行ってない。
       * リクエストのLocaleはfr。
     - * 確認画面のセレクトボックスにシステムのlocaleによって「ラベル1, ラベル2, ラベル3」が表示されることを確認する。 
   * - | 6.4
     - | 20X系
     - | CodeListはen、ja locale をrowsで定義する。画面のLocaleはfrに設定する。fallbackToはenに設定する。
     - * Bean定義ファイルにCL_CODELIST06_04がrowsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_04を利用されている。
       * SimpleI18nCodeListの設定でfallbackToの設定はen。
       * リクエストのLocaleはfr。
     - * 確認画面のセレクトボックスに「label1, label2, label3」が表示されることを確認する。
   * - | 6.5
     - | 50X系
     - | CodeListはen、ja locale をrowsで定義する。画面のLocaleはcnに設定する。fallbackToはfrに設定する。
     - * Bean定義ファイルにCL_CODELIST06_05がrowsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_05を利用されている。
       * SimpleI18nCodeListの設定でfallbackToの設定はfr。
       * リクエストのLocaleはcn。
     - * システムエラー画面が表示されることを確認する。
   * - | 6.6
     - | 20X系
     - | CodeListはen、ja locale をrowsByCodeListで定義する。画面のLocaleはenに設定する。
     - * Bean定義ファイルにCL_CODELIST06_06がrowsByCodeListで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_06を利用されている。
       * リクエストのLocaleはenにしてある。
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
   * - | 6.7 
     - | 20X系
     - | CodeListはen、ja locale をrowsByCodeListで定義する。画面のLocaleはja_JPに設定する。
     - * Bean定義ファイルにCL_CODELIST06_06がrowsByCodeListで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_06を利用されている。
       * リクエストのLocaleはja_JPにしてある。
     - * 確認画面のセレクトボックスに「ラベル1, ラベル2, ラベル3」を表示されることを確認する。 
   * - | 6.8
     - | 20X系
     - | CodeListはen、ja locale をrowsByCodeListで定義する。画面のLocaleはfrに設定する。fallbackToの設定はしない。
     - * Bean定義ファイルにCL_CODELIST06_06がrowsByCodeListで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_06を利用されている。
       * SimpleI18nCodeListの設定でfallbackToの設定は行ってない。
       * リクエストのLocaleはfr。
     - * 確認画面のセレクトボックスにシステムのlocaleによって「ラベル1, ラベル2, ラベル3」が表示されることを確認する。
   * - | 6.9
     - | 20X系
     - | CodeListはen、ja locale をcolumnsで定義する。画面のLocaleはenに設定する。
     - * Bean定義ファイルにCL_CODELIST06_09がcolumnsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_09を利用されている。
       * リクエストのLocaleはenにしてある。
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
   * - | 6.10 
     - | 20X系
     - | CodeListはen、ja locale をcolumnsで定義する。画面のLocaleはja_JPに設定する。
     - * Bean定義ファイルにCL_CODELIST06_09がcolumnsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_09を利用されている。
       * リクエストのLocaleはja_JPにしてある。
     - * 確認画面のセレクトボックスに「ラベル1, ラベル2, ラベル3」を表示されることを確認する。 
   * - | 6.11
     - | 20X系
     - | CodeListはen、ja locale をcolumnsで定義する。画面のLocaleはfrに設定する。fallbackToの設定はしない。
     - * Bean定義ファイルにCL_CODELIST06_09がcolumnsで定義されている。
       * 「en」Localeのコード定義は「key1->label1, key2->label2, key3->label3」
       * 「ja」Localeのコード定義は「key1->ラベル1, key2->ラベル2, key3->ラベル3」
       * JSPにCL_CODELIST06_09を利用されている。
       * SimpleI18nCodeListの設定でfallbackToの設定は行ってない。
       * リクエストのLocaleはfr。
     - * 確認画面のセレクトボックスにシステムのlocaleによって「ラベル1, ラベル2, ラベル3」が表示されることを確認する。
   * - | 6.12
     - | 20X系
     - | CodeListはen_US、en_GB、en locale をrowsByCodeListで定義する。画面のLocaleはen_USに設定する。
     - * Bean定義ファイルにCL_CODELIST06_12がrowsByCodeListで定義されている。
       * 「en_US」Localeのコード定義は「key1->Gas, key2->Cookie, key3->Sweater」
       * 「en_GB」Localeのコード定義は「key1->Petrol, key2->Biscuit, key3->Jumper」
       * 「en」Localeのコード定義は「key1->Gas, key2->Cookie, key3->Sweater」
       * JSPにCL_CODELIST06_12を利用されている。
       * リクエストのLocaleはen_USにしてある。
     - * 確認画面のセレクトボックスに「Gas, Cookie, Sweater」を表示されることを確認する。
   * - | 6.13
     - | 20X系
     - | CodeListはen_US、en_GB、en locale をrowsByCodeListで定義する。画面のLocaleはen_GBに設定する。
     - * Bean定義ファイルにCL_CODELIST06_12がrowsByCodeListで定義されている。
       * 「en_US」Localeのコード定義は「key1->Gas, key2->Cookie, key3->Sweater」
       * 「en_GB」Localeのコード定義は「key1->Petrol, key2->Biscuit, key3->Jumper」
       * 「en」Localeのコード定義は「key1->Gas, key2->Cookie, key3->Sweater」
       * JSPにCL_CODELIST06_12を利用されている。
       * リクエストのLocaleはen_GBにしてある。
     - * 確認画面のセレクトボックスに「Petrol, Biscuit, Jumper」を表示されることを確認する。
   * - | 6.13
     - | 20X系
     - | CodeListはen_US、en_GB、en locale をrowsByCodeListで定義する。画面のLocaleはen_AUに設定する。
     - * Bean定義ファイルにCL_CODELIST06_12がrowsByCodeListで定義されている。
       * 「en_US」Localeのコード定義は「key1->Gas, key2->Cookie, key3->Sweater」
       * 「en_GB」Localeのコード定義は「key1->Petrol, key2->Biscuit, key3->Jumper」
       * 「en」Localeのコード定義は「key1->Gas, key2->Cookie, key3->Sweater」
       * JSPにCL_CODELIST06_12を利用されている。
       * リクエストのLocaleはen_AUにしてある。
     - * 確認画面のセレクトボックスに「Gas, Cookie, Sweater」を表示されることを確認する。


CodeListInterceptorテスト
----------------------------------------------------------------------------------------------------

7.CodeListInterceptorのCodeListPatternへの変更で読み込まれるCodeListの変更を確認する。
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

テストケースクラス: 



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
     - | CodeListInterceptorの定義にCodeListPattern属性の指定がある。
     - * Bean定義ファイルに「CL」からはじまるBeanとそうではないBeanが存在する。「CL_CODELIST01_01, CL_CODELIST01_02,..., SAMPLE_CODELIST」が定義されている。
       * CodeListInterceptorのcodeListPattern属性に「CL\_.+」が指定されている。
       * JSPに「CL_CODELIST01_01, SAMPLE_CODELIST」を利用されている。
     - * 確認画面でCL_CODELIST01_01に対するセレクトボックスに該当するコードが表示されることを確認する。
       * SAMPLE_CODELISTに対するセレクトボックスは空ということを確認する。
   * - | 7.2 
     - | 20X系
     - | CodeListInterceptorの定義にCodeListPattern属性の指定がない。
     - * Bean定義ファイルに「CL」からはじまるBeanとそうではないBeanが存在する。「CL_CODELIST01_01, CL_CODELIST01_02,..., SAMPLE_CODELIST」が定義されている。
       * Bean定義ファイルにCodeListInterceptorの定義がある。codeListPattern属性の指定がいない。
       * JSPに「CL_CODELIST01_01, SAMPLE_CODELIST」を利用されている。
     - * 確認画面でCL_CODELIST01_01, SAMPLE_CODELISTに対するセレクトボックスに該当するコードが表示されることを確認する。
       * NOTE：codeListPatternを指定しないと「3.3」の例外を発生させるコードリストも読み込まれて例外が発生するのでテストできない。
   * - | 7.3 
     - | 20X系
     - | 複数パターンのBeanが取得されるようにCodeListInterceptorの定義にCodeListPattern属性を指定する
     - * Bean定義ファイルに「CL」からはじまるBeanとそうではないBeanが存在する。「CL_CODELIST01_01, CL_CODELIST01_02,..., SAMPLE_CODELIST, NOPATTERN_CODELIST」が定義されている。
       * Bean定義ファイルにCodeListInterceptorの定義がある。codeListPattern属性に「CL\_.+|SAMPLE_.+」が指定されている。         * JSPに「SAMPLE_CODELIST, NOPATTERN_CODELIST」を利用されている。
     - * 確認画面でSAMPLE_CODELISTに対するセレクトボックスに該当するコードが表示されることを確認する。
       * NOPATTERN_CODELISTに対するセレクトボックスは空ということを確認する。
     
10.エラー発生後の画面でコードリストが表示できることを確認する
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 10.1
     - | 40X系
     - | エラーが発生してもCodeListオブジェクトが生成され、コードリストが表示できること。
     - * Bean定義ファイルにCL_CODELIST10_01の定義がある。
       * CL_CODELIST10_01に「Key1->label1, key2->label2, key3->label3」の定義がある。
       * JSPにCL_CODELIST10_01を利用されている。
       * Contoller の処理で例外が発生する。
     - * エラーが発生している状況でも、確認画面のセレクトボックスに「label1, label2, label3」が表示されることを確認する。
       * 「label1」を選択し、Submitボタンを押下時、次の画面で「key1」が表示されることを確認する。


ExistInCodeListテスト
----------------------------------------------------------------------------------------------------

テストケースクラス: 

8.ExistInCodeList annotationを利用して入力チェック行われることを確認する
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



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
     - | Fieldの型はStringの場合。
     - * Bean定義ファイルにSAMPLE_CODELISTが定義されている。
       * SAMPLE_CODELISTに「Key1->label1, key2->label2, key3->label3」の定義がある
       * 入力画面のForm beanのfieldに対して「@ExistInCodeList(codeListId = "SAMPLE_CODELIST")」を使用する
     - * key1入力の場合エラーが発生しないこと。key5入力の場合「Does not exist in SAMPLE_CODELIST」が表示されること。
   * - | 8.2
     - | 20X系
     - | Fieldの型はCharacterの場合。
     - * Bean定義ファイルにCHARACTER_CODELISTが定義されている
       * CHARACTER_CODELISTに「a->character1, b->character2, c->character3」の定義がある。
       * 入力画面のForm beanのfieldに対して「@ExistInCodeList(codeListId = "CHARACTER_CODELIST")」を使用する
       * 入力画面のForm beanのfieldの型はcharacterである。
     - * 入力画面で「a」を入力するとエラーが表示されないこと。「h」を入力するとエラーが表示されること
   * - | 8.3
     - | 40X系
     - | 指定のCodeListが存在しない。
     - * 入力画面のForm beanのfieldに対して「@ExistInCodeList(codeListId = "WRONG_CODELIST")」を使用する
       * Bean定義ファイルにWRONG_CODELISTは存在しない。
     - * システムエラーが発生すること。
   * - | 8.4
     - | 40X系
     - | メソッドに対してAnnotationを利用する。
     - * ExistInCheckFormのitem4はJSPに使用する
       * item4のgetterメソッドに対して@ExitInCodeListを使用する
     - * key1入力の場合エラーが発生しないこと。key5入力の場合「Does not exist in SAMPLE_CODELIST」が表示されること。
   * - | 8.5
     - | 20X系
     - | @ExistInCodeListにカスタムメッセージを定義する。
     - * ExistInCheckFormのitem5はJSPに使用する。
       * @ExistInCodeList(codeListId = "SAMPLE_CODELIST", message = "This is a custom message notifying that value doesn't exist in sample codelist")をitem5に適用する。
     - * key5入力の場合「This is a custom message notifying that value doesn't exist in sample codelist」が表示されること。
   * - | 8.6
     - | 20X系
     - | Annotation-typeにExistInCodeListを利用する。
     - * ExistInCheckFormのitem6はJSPに使用する。
       * 
       * @ExistInSampleCodeListをitem6に適用する。
       * @ExistInSampleCodeListの定義に@ExistInCodeList(codeListId = "SAMPLE_CODELIST", message = "This message comes from extended codelist notifying that value doesn't exist in sample codelist")を使用する。
     - * key5入力の場合「This message comes from extended codelist notifying that value doesn't exist in sample codelist」が表示されること。
   * - | 8.7
     - | 20X系
     - | @ExistInCodeListにカスタムメッセージを複数定義する。
     - * ExistInCheckFormのitem7はJSPに使用する。
       * Bean定義ファイルにSAMPLE_CODELISTが定義されていること。
       * SAMPLE_CODELISTに「Key1->label1, key2->label2, key3->label3」の定義があること。
       * Bean定義ファイルにSAMPLE_MULTIPLE_CODELISTが定義されていること。
       * SAMPLE_MULTIPLE_CODELISTに「Key1->label1, key4->label4, key5->label5」の定義があること。
       * @ExistInCodeListをitem7に適用する。
       * @ExistInCodeListの定義に複数@ExistInCodeListを使用する。 
     - * 「key1」を入力した場合エラーが発生しないこと。
       * 「key2」を入力した場合SAMPLE_MULTIPLE_CODELISTのエラーが発生すること。
       * 「key4」を入力した場合SAMPLE_CODELISTのエラーが発生すること。
       * 「key6」を入力した場合SAMPLE_CODELISTとSAMPLE_MULTIPLE_CODELISTのエラーが発生すること。
   * - | 8.8
     - | 20X系
     - | パラメータに対してAnnotationを利用する。
     - * CodeListFormのitem1はJSPに使用する。
       * Bean定義ファイルにCL_CODELIST08_08が定義されている。
       * CL_CODELIST08_08に「Key1->label1, key2->label2」の定義がある。
       * Serviceインターフェースのメソッドのパラメータに対して「@ExistInCodeList(codeListId = "CL_CODELIST08_08")」を使用する。
     - * key1入力の場合エラーが発生しないこと。key5入力の場合「Does not exist in CL_CODELIST08_08」が表示されること。
     



EnumCodelistテスト
----------------------------------------------------------------------------------------------------

テストケースクラス: 

9.CodeListを画面から取得され、submitしたらkeyの値が送られることをテストする
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^



.. list-table::
   :header-rows: 1
   :widths: 5 5 30 20 20

   * - 項番
     - 観点
     - 試験項目
     - 試験条件
     - 確認内容
   * - | 9.1 
     - | 20X系
     - | Enumクラスから、CodeListオブジェクトが作成されること。
     - * Enumクラスがある。
       * Enumクラスに「Key1->label1, key2->label2, key3->label3」の定義がある。
       * JSPにEnumCodeListから生成されたMapを利用している。
     - * 確認画面のセレクトボックスに「label1, label2, label3」を表示されることを確認する。
       * 「label1」を選択し、Submitボタンを押下時、次の画面で「key1」を表示されることを確認する。
       * 「label2」を選択し、Submitボタンを押下時、次の画面で「key2」を表示されることを確認する。
       * 「label3」を選択し、Submitボタンを押下時、次の画面で「key3」を表示されることを確認する。



