terasoluna-gfw-web/Validation
================================================================================

org.terasoluna.gfw.common.validatorパッケージのテスト

Validation テスト
--------------------------------------------------------------------------------

テストケースクラス: org.terasoluna.gfw.functionaltest.app.validation.ValidationTest


`@ByteMin` アノテーションと属性の確認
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
     - | 指定したvalue,chasetの値で、バイト長最小チェックが行われること
     - * String型プロパティに対して、`@ByteMin(value = 6, charset = "shift-jis")` を指定する
       * 入力値に境界値となる値を入力する
     - * 入力値を指定したcharsetでエンコードしたバイト長が、指定したvalueの値以上である場合に、入力チェックをパスすることを確認する
     

`@ByteMax` アノテーションと属性の確認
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
     - | 指定したvalue,charsetの値で、バイト長最大チェックが行われること
     - * String型プロパティに対して、`@ByteMax(value = 6, charset = "shift-jis")` を指定する
       * 入力値に境界値となる値を入力する
     - * 入力値を指定したcharsetでエンコードしたバイト長が、指定したvalueの値以下である場合に、入力チェックをパスすることを確認する


`@Compare` アノテーションと属性の確認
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
     - | 指定したsource,destionationの値で、比較チェックが行われること
     - * String型プロパティ`source` ,`destination` を持ったクラスに対して、`@Compare(source = "source", destination = "destionation", operator = Operator.EQUAL)` を指定する
       * `source` と`destination` に同一の値、および異なる値を入力する
     - * `source` と`destination` に同一の値を入力した場合に、入力チェックをパスすることを確認する
