terasoluna-gfw-web/CSRFToken
================================================================================
org.springframework.security.web パッケージのテスト

CSRF token テスト
--------------------------------------------------------------------------------

テストケースクラス: org.terasoluna.gfw.functionaltest.app.csrf.CsrfTest

1. フォームによるCSRFトークンの送信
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
     - | <form:form> タグを用い、HTTPメソッドGETでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにGETを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
     - * <input type="hidden"> タグが追加され、CSRFトークンが埋め込まれていること。
       * 正常に画面遷移可能なこと
   * - | 1.2 
     - | 20X系
     - | <form:form> タグを用い、HTTPメソッドGETでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにGETを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
       * CSRFトークンの値を任意の値に改竄すること
     - * <input type="hidden"> タグが追加され、CSRFトークンが埋め込まれていること。
       * 正常に画面遷移可能なこと
   * - | 1.3 
     - | 20X系
     - | <form:form> タグを用い、HTTPメソッドPOSTでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにPOSTを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
     - * <input type="hidden"> タグが追加され、CSRFトークンが埋め込まれていること。
       * 正常に画面遷移可能なこと
   * - | 1.4 
     - | 40X系
     - | <form:form> タグを用い、HTTPメソッドPOSTでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにPOSTを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
       * CSRFトークンの値を任意の値に改竄すること
     - * <input type="hidden"> タグが追加され、CSRFトークンが埋め込まれていること。
       * HTTPステータスコード 403 が返却されること
       * errorPageプロパティに指定されたエラー画面に遷移されること
   * - | 1.5 
     - | 20X系
     - | <form> タグを用い、HTTPメソッドPOSTでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form> タグを用い、methodにPOSTを指定する。
       * <input type="hidden" name="${f:h(_csrf.parameterName)}" value="${f:h(_csrf.token)}"/>  を追加する
     - * 正常に画面遷移可能なこと
   * - | 1.6 
     - | 40X系
     - | <form> タグを用い、HTTPメソッドPOSTでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form> タグを用い、methodにPOSTを指定する。
       * <input type="hidden" name="${f:h(_csrf.parameterName)}" value="${f:h(_csrf.token)}"/>  を追加する
       * CSRFトークンの値を任意の値に改竄すること
     - * HTTPステータスコード 403 が返却されること
       * errorPageプロパティに指定されたエラー画面に遷移されること

2. AjaxによるCSRFトークンの送信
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
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドGETでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにGETを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを設定する。
     - * HTTPステータスコード 200 が返却されること
       * 正常にリクエストの送信が可能なこと
   * - | 2.2 
     - | 20X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドGETでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにGETを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを任意の値に改竄して設定する。
     - * HTTPステータスコード 200 が返却されること
       * 正常にリクエストの送信が可能なこと
   * - | 2.3 
     - | 20X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドPOSTでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにPOSTを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを設定する。
     - * HTTPステータスコード 200 が返却されること
       * 正常にリクエストの送信が可能なこと
   * - | 2.4 
     - | 40X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドPOSTでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにPOSTを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを任意の値に改竄して設定する。
     - * HTTPステータスコード 403 が返却されること
   * - | 2.5 
     - | 20X系
     - | HTTPヘッダ、リクエストパラメータ両方CSRFトークンを指定した場合のテスト
       | (ヘッダにはCSRFトークン 正常値、リクエストパラメータは改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにPOSTを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを設定する。
       * リクエストパラメータに改竄した、CSRFトークンを設定する。
     - * HTTPステータスコード 200 が返却されること
       * 正常にリクエストの送信が可能なこと
   * - | 2.6 
     - | 20X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドPUTでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにPUTを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを設定する。
     - * HTTPステータスコード 200 が返却されること
       * 正常にリクエストの送信が可能なこと
   * - | 2.7 
     - | 40X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドPUTでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにPUTを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを任意の値に改竄して設定する。
     - * HTTPステータスコード 403 が返却されること
   * - | 2.8 
     - | 20X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドPATCHでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにPATCHを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを設定する。
     - * HTTPステータスコード 200 が返却されること
       * 正常にリクエストの送信が可能なこと
   * - | 2.9 
     - | 40X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドPATCHでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにPATCHを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを任意の値に改竄して設定する。
     - * HTTPステータスコード 403 が返却されること
   * - | 2.10 
     - | 20X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドDELETEでリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにDELETEを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを設定する。
     - * HTTPステータスコード 200 が返却されること
       * 正常にリクエストの送信が可能なこと
   * - | 2.11 
     - | 40X系
     - | HTTPヘッダにCSRFトークンを設定し、HTTPメソッドDELETEでリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * AjaxのリクエストtypeにDELETEを指定する。
       * <meta> タグに、${f:h(_csrf.token)} で取得したCSRFトークンを設定する。
       * <meta> タグに、${f:h(_csrf.headerName)} で取得したヘッダ名を設定する。
       * リクエストヘッダに<meta> タグで指定したCSRFトークンを任意の値に改竄して設定する。
     - * HTTPステータスコード 403 が返却されること

3. マルチパートリクエストの送信(ファイルアップロード)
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
     - | <form:form> タグを用い、HTTPメソッドPOSTでマルチパートリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにPOSTを指定し、enctypeにmultipart/form-dataを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
     - * <input type="hidden"> タグが追加され、CSRFトークンが埋め込まれていること。
       * 正常にファイルアップロードが実施されること
   * - | 3.2 
     - | 40X系
     - | <form:form> タグを用い、HTTPメソッドPOSTでマルチパートリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにPOSTを指定し、enctypeにmultipart/form-dataを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
       * CSRFトークンの値を任意の値に改竄すること
     - * <input type="hidden"> タグが追加され、CSRFトークンが埋め込まれていること。
       * errorPageプロパティに指定されたエラー画面に遷移されること
   * - | 3.3 
     - | 20X系
     - | <form> タグを用い、HTTPメソッドPOSTでマルチパートリクエストを投げた場合のテスト(CSRFトークン 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form> タグを用い、methodにPOSTを指定し、enctypeにmultipart/form-dataを指定する。
       * <input type="hidden" name="${f:h(_csrf.parameterName)}" value="${f:h(_csrf.token)}"/>  を追加する
     - * <input type="hidden"> タグに、CSRFトークンが設定されていること。
       * 正常にファイルアップロードが実施されること
   * - | 3.4 
     - | 40X系
     - | <form> タグを用い、HTTPメソッドPOSTでマルチパートリクエストを投げた場合のテスト(CSRFトークン 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form> タグを用い、methodにPOSTを指定し、enctypeにmultipart/form-dataを指定する。
       * <input type="hidden" name="${f:h(_csrf.parameterName)}" value="${f:h(_csrf.token)}"/>  を追加する
       * CSRFトークンの値を任意の値に改竄すること
     - * errorPageプロパティに指定されたエラー画面に遷移されること
   * - | 3.5 
     - | 20X系
     - | <form:form> タグを用い、HTTPメソッドPOSTでマルチパートリクエストを投げた場合のテスト(CSRFトークンをクエリパラメータで送信 正常値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにPOSTを指定し、enctypeにmultipart/form-dataを指定する。
       * actionパスに以下のクリエを追加する。
       * ?${f:h(_csrf.parameterName)}=${f:h(_csrf.token)}
     - * 正常にファイルアップロードが実施されること
   * - | 3.6 
     - | 40X系
     - | <form:form> タグを用い、HTTPメソッドPOSTでマルチパートリクエストを投げた場合のテスト(CSRFトークンをクエリパラメータで送信 改竄値)
     - * AccessDeniedHandlerImplのerrorPageプロパティにCSRFエラー時の遷移先パスを指定する。
       * <form:form> タグを用い、methodにPOSTを指定し、enctypeにmultipart/form-dataを指定する。
       * actionパスに以下のクリエを追加する。
       * ?${f:h(_csrf.parameterName)}=${f:h(_csrf.token)}
       * CSRFトークンの値を任意の値に改竄すること
     - * errorPageプロパティに指定されたエラー画面に遷移されること

4. 拡張ポイントの確認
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
     - | 40X系
     - | AccessDeniedHandlerImpl の errorPageプロパティを省略した場合のエラーハンドリングのテスト
     - * web.xml のerror-page 要素のerror-codeに403を指定し、locationに遷移先パスを指定する。
       * <form:form> タグを用い、methodにPOSTを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
       * CSRFトークンの値を任意の値に改竄すること
     - * HTTPステータスコード 403 が返却されること
       * locationに指定されたエラー画面に遷移されること
   * - | 4.2 
     - | 40X系
     - | カスタム AccessDeniedHandler を作成し、任意のステータスコードを返却できることを確認するテスト
     - * AccessDeniedHandler を実装したクラスを作成し、CSRFトークンエラー時に、406を返却すること。
       * <form:form> タグを用い、methodにPOSTを指定する。
       * requestDataValueProcessorにCsrfRequestDataValueProcessorを設定する。
       * CSRFトークンの値を任意の値に改竄すること
     - * HTTPステータスコード 406 が返却されること
