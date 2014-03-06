terasoluna-gfw-web/Redirect
================================================================================

Redirectのテスト
--------------------------------------------------------------------------------

テストケースクラス: 

1.redirectToの設定より認証後のリダイレクト先を変更できること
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
     - | ログインし、ログイン成功後、"redirectTo"に指定したURLにリダイレクトしてページに遷移すること。
     - * JSPでsubmitに対する遷移先をSpringSecurityを利用したログインとし、"redirectTo"のhidden項目にサイト内の対象ページ絶対パスを定義する。(遷移先URL(detail.jsp)を指定する。)
     - * ログイン成功後、detail.jspに遷移し、ユーザの名前とユーザのアドレスを確認する。
   * - | 1.2 
     - | 20X系
     - | ログインし、SpringSecurityにデフォルト遷移先として登録したURLに遷移すること。（RedirectAuthenticationHandlerによってデフォルトの挙動に悪影響がないかのテスト）。
     - * JSPでsubmitに対する遷移先をSpringSecurityを利用したログインとし、"redirectTo"のhidden項目を定義しないこと。
       * SpringSecurityの設定で、全てのリクエストに対する<sec:form-login>の"default-target-url"属性に「/」を指定する。
     - * ログイン後、"default-target-url"属性に指定した「/」（コンテキストルート）に遷移したことを確認する。
   * - | 1.3
     - | 40X系
     - | ログインフォームのhiddenの"redirectTo"にサイト外の絶対パスを設定し、ログインすると404エラーになること。
     - * JSPの"redirectTo"のhidden項目に外部の存在しないURLを定義する。
     - * ログイン後404エラーになることを確認する。
       * TODO-NOTE: https://criad-sdwb.x-network.jp/trac/terasolunaglobal/ticket/387/
         If a URL shorted than the context-root is specified, StringIndexOutOfBoundsException occurs. Hence this test is done by specifying a longer external URL (http://www.google.com/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa). 
   * - | 1.4
     - | 20X系
     - | SpringSecurityを利用したredirect先のhidden項目をデフォルトの"redirectTo"から変更した値でリダイレクトによって画面遷移すること。
     - * RedirectAuthenticationHandlerのBean定義のtargetUrlParameterに「goTo」を指定。
       * リクエスト遷移先をSpringSecurityに設定し、ログイン成功時のリダイレクト先にtargetUrlParameterに「goTo」を指定した遷移先を指定する。(遷移先URL(detail.jsp)を指定する。)
     - * ログイン後、goToで指定したdetail.jspに遷移し、ユーザの名前とユーザのアドレスを確認する。
   * - | 1.5 
     - | 20X系
     - | ログイン失敗後もログインフォームのhiddenにredirectToにサイト内の対象ページ絶対パスが指定されており、ログインすると対象ページに遷移すること。
     - * listWithInternalPath.jspにredirectToのhidden項目を定義する。
       * value値はログイン後遷移先URL(detail.jsp)を指定する。
       * login.jspにredirectToのhidden項目を定義する。
       * value値はRequestから取得したredirectToを指定する。
       * 一度ログインに失敗し、ログインに成功すること。
     - * ログイン後detail.jspに遷移したことを確認する。



2.RedirectStrategyの拡張により任意のパスへ遷移できること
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
     - | RedirectStrategyを拡張して特定の外部サイトにアクセスできること。
     - * RedirectAuthenticationHandlerのBean定義のredirectToRedirectStrategyプロパティに拡張RedirectStrategyを指定する
       * 拡張RedirectStrategyのアクセス許可外部サイトのWhite Listとして「http://terasolunaorg.github.io」を指定する。
       * listWithLinkInWhiteList.jspにredirectToのhidden項目を定義する。value値はログイン後遷移先URL(http://terasolunaorg.github.io)を指定する。
       * loginWithWhiteList.jspにredirectToのhidden tagを定義する。value値はRequestから取得したredirectToを指定する。
     - * egg.nttdata.co.jpに遷移したことを確認する。
   * - | 2.2 
     - | 40X系
     - | RedirectAuthenticationHandlerを拡張して登録した特定の外部サイト以外のサイトにアクセスできないこと。
     - * RedirectAuthenticationHandlerのBean定義のredirectToRedirectStrategyプロパティに拡張RedirectStrategyを指定する
       * 拡張RedirectStrategyのアクセス許可外部サイトのWhite Listとして「http://terasolunaorg.github.io」を指定する。
       * listWithLinkInWhiteList.jspにredirectToのhidden項目を定義する。value値はログイン後遷移先URL(http://www.yahoo.com)を指定する。
       * loginWithWhiteList.jspにredirectToのhidden tagを定義する。value値はRequestから取得したredirectToを指定する。
       * 拡張RedirectStrategyクラスは、Requestの遷移先がWhiteListに存在しなければHTTP STATUS 403 (Forbidden)を返す実装にする。
     - * 403エラーになることを確認する。
     

※インタネットに繋がらない環境やプロキシがある場合は、「http://terasolunaorg.github.io」の部分は、内部ネットワークのページに変更すること。「-Dapp.redirect.allowed.externalUrl=http://～」をAPサーバ及びseleniumのJavaVMに指定することで変更することが出来る。
