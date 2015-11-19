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
     - | 指定したvalue,chasetの値で、検証が行われること（正常）
     - * String型プロパティに `@ByteMin` を付与する
     
        .. code-block:: java
        
            @ByteMin(value = 6,
                charset = "Shift_JIS")
            private String property;
     
       * 入力値に境界内となる値を入力する
     - * 検証をパスすることを確認する
   * - | 1.2 
     - | 40X系
     - | 指定したvalue,chasetの値で、検証が行われること（検証エラー）
     - * String型プロパティに `@ByteMin` を付与する
     
        .. code-block:: java
        
            @ByteMin(value = 6,
                charset = "Shift_JIS")
            private String property;
     
       * 入力値に境界外となる値を入力する
     - * 検証をパスせず、プロパティに対するエラーメッセージが表示されることを確認する
     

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
     - | 指定したvalue,charsetの値で、検証が行われること（正常）
     - * String型プロパティに `@ByteMax` を付与する
     
        .. code-block:: java
        
            @ByteMax(value = 6,
                charset = "Shift_JIS")
            private String property;
     
       * 入力値に境界内となる値を入力する
     - * 検証をパスすることを確認する
   * - | 2.2 
     - | 40X系
     - | 指定したvalue,chasetの値で、検証が行われること（検証エラー）
     - * String型プロパティに `@ByteMax` を付与する
     
        .. code-block:: java
        
            @ByteMax(value = 6,
                charset = "Shift_JIS")
            private String property;
     
       * 入力値に境界外となる値を入力する
     - * 検証をパスせず、プロパティに対するエラーメッセージが表示されることを確認する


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
     - | 指定したsource,destionation,operator,pathの値で、検証が行われること（正常）
     - * Integer型プロパティを持つクラスに `@Compare` を付与する
     
        .. code-block:: java
        
            @Compare(source = "source",
                destination = "destionation",
                operator = Compare.Operator.EQUAL,
                path = Compare.Path.DESTINATION)
            public class TestClass {
                private Integer source;
                private Integer destination;
            }
     
       * `source` と `destination` に同一の値を入力する
     - * 検証をパスすることを確認する
   * - | 3.2 
     - | 40X系
     - | 指定したsource,destionation,operator,pathの値で、検証が行われること（検証エラー）
     - * Integer型プロパティを持つクラスに `@Compare` を付与する
     
        .. code-block:: java
        
            @Compare(source = "source",
                destination = "destionation",
                operator = Compare.Operator.EQUAL,
                path = Compare.Path.DESTINATION)
            public class TestClass {
                private Integer source;
                private Integer destination;
            }
     
       * `source` と `destination` に異なる値を入力する
     - * 検証をパスせず、プロパティ `destination` に対するエラーメッセージが表示されることを確認する
