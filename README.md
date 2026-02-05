# Next.js 用語集

**最終更新日:** 2026年1月26日

**原文:** [https://nextjs.org/docs/app/glossary](https://nextjs.org/docs/app/glossary)

## A

### App Router

Next.jsバージョン13で導入された、React Server Componentsの上に構築されたルーター。ファイルシステムベースのルーティングを使用し、レイアウト、ネストされたルーティング、ローディング状態、エラーハンドリングなどをサポートする。詳細は[App Routerドキュメント](https://nextjs.org/docs/app)を参照。

## B

### Build time（ビルド時間）

アプリケーションがコンパイルされる段階。ビルド時間中、Next.jsはコードを本番用に最適化されたファイルに変換し、静的ページを生成し、デプロイ用のアセットを準備する。[`next build` CLIリファレンス](https://nextjs.org/docs/app/api-reference/cli/next#next-build-options)を参照。

## C

### Cache Components（キャッシュコンポーネント）

[`"use cache"`ディレクティブ](https://nextjs.org/docs/app/api-reference/directives/use-cache)を使用したコンポーネントおよび関数レベルのキャッシングを可能にする機能。Cache Componentsを使用すると、すぐに配信される静的HTMLシェルをプリレンダリングしながら、動的コンテンツが準備でき次第ストリーミングされることで、単一のルート内で静的コンテンツ、キャッシュされたコンテンツ、動的コンテンツを混在させることができる。キャッシュ期間は[`cacheLife()`](https://nextjs.org/docs/app/api-reference/functions/cacheLife)で設定し、キャッシュされたデータには[`cacheTag()`](https://nextjs.org/docs/app/api-reference/functions/cacheTag)でタグを付け、[`updateTag()`](https://nextjs.org/docs/app/api-reference/functions/updateTag)でオンデマンド無効化できる。詳細は[Cache Componentsガイド](https://nextjs.org/docs/app/getting-started/cache-components)を参照。

### Catch-all Segments（キャッチオールセグメント）

`[...folder]/page.js`構文を使用して複数のURLパーツにマッチできる動的ルートセグメント。これらのセグメントは残りのすべてのURLセグメントをキャプチャし、ドキュメントサイトやファイルブラウザなどの機能実装に便利である。詳細は[Dynamic Route Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes#catch-all-segments)を参照。

### Client Bundles（クライアントバンドル）

ブラウザに送信されるJavaScriptバンドル。Next.jsは[モジュールグラフ](#module-graphモジュールグラフ)に基づいてこれらを自動的に分割し、初期ペイロードサイズを削減し、各ページに必要なコードのみを読み込む。

### Client Component（クライアントコンポーネント）

ブラウザで実行されるReactコンポーネント。Next.jsでは、Client Componentsは初期ページ生成時にサーバー上でもレンダリングできる。state、effects、イベントハンドラ、ブラウザAPIを使用でき、ファイルの先頭に[`"use client"`ディレクティブ](#use-clientディレクティブ)を記述することで指定する。詳細は[Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)を参照。

### Client-side navigation（クライアントサイドナビゲーション）

フルページリロードなしでページコンテンツを動的に更新するナビゲーション技術。Next.jsは[`<Link>`コンポーネント](https://nextjs.org/docs/app/api-reference/components/link)を使用したクライアントサイドナビゲーションを使用し、共有レイアウトをインタラクティブに保ち、ブラウザ状態を維持する。詳細は[Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating#client-side-transitions)を参照。

### Code Splitting（コード分割）

アプリケーションをルートに基づいて小さなJavaScriptチャンクに分割するプロセス。すべてのコードを事前に読み込む代わりに、現在のルートに必要なコードのみが読み込まれ、初期読み込み時間を短縮する。Next.jsはルートに基づいて自動的にコード分割を実行する。詳細は[Package Bundlingガイド](https://nextjs.org/docs/app/guides/package-bundling)を参照。

## D

### Dynamic rendering（動的レンダリング）

[Request-time rendering](#request-time-renderingリクエスト時レンダリング)を参照。

### Dynamic route segments（動的ルートセグメント）

リクエスト時にデータから生成される[ルートセグメント](#route-segmentルートセグメント)。フォルダ名を角括弧で囲む（例：`[slug]`）ことで作成され、ブログ記事や商品ページなどの動的データからルートを作成できる。詳細は[Dynamic Route Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)を参照。

## E

### Environment Variables（環境変数）

ビルド時またはリクエスト時にアクセス可能な設定値。Next.jsでは、`NEXT_PUBLIC_`プレフィックスが付いた変数はブラウザに公開されるが、それ以外はサーバーサイドでのみ利用可能。詳細は[Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)を参照。

### Error Boundary（エラー境界）

子コンポーネントツリー内のJavaScriptエラーをキャッチし、フォールバックUIを表示するReactコンポーネント。Next.jsでは、[`error.js`ファイル](https://nextjs.org/docs/app/api-reference/file-conventions/error)を作成することで、ルートセグメントを自動的にエラー境界でラップする。詳細は[Error Handling](https://nextjs.org/docs/app/getting-started/error-handling)を参照。

## F

### Font Optimization（フォント最適化）

[`next/font`](https://nextjs.org/docs/app/api-reference/components/font)を使用した自動フォント最適化。Next.jsはフォントをセルフホストし、レイアウトシフトを排除し、パフォーマンスのベストプラクティスを適用する。Google Fontsとローカルフォントファイルで動作する。詳細は[Fonts](https://nextjs.org/docs/app/getting-started/fonts)を参照。

### File-system caching（ファイルシステムキャッシング）

実行間でコンパイラアーティファクトをディスクに保存するTurbopackの機能で、`next dev`または`next build`コマンド間の作業を削減し、コンパイル時間を大幅に短縮する。詳細は[Turbopack FileSystem Caching](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache)を参照。

## H

### Hydration（ハイドレーション）

サーバーでレンダリングされた静的HTMLをインタラクティブにするために、DOMにイベントハンドラをアタッチするReactのプロセス。ハイドレーション中、ReactはサーバーでレンダリングされたマークアップとクライアントサイドのJavaScriptを調整する。詳細は[Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components#how-do-server-and-client-components-work-in-nextjs)を参照。

## I

### Import Aliases（インポートエイリアス）

頻繁に使用するディレクトリへの簡略参照を提供するカスタムパスマッピング。Import Aliasesは相対インポートの複雑さを軽減し、コードをより読みやすく保守しやすくする。詳細は[Absolute Imports and Module Path Aliases](https://nextjs.org/docs/app/getting-started/installation#set-up-absolute-imports-and-module-path-aliases)を参照。

### Incremental Static Regeneration (ISR)（増分静的再生成）

サイト全体を再ビルドせずに静的コンテンツを更新できる技術。ISRにより、ページ単位で静的生成を使用しながら、トラフィックが来た際にバックグラウンドでページを再検証できる。詳細は[ISRガイド](https://nextjs.org/docs/app/guides/incremental-static-regeneration)を参照。

> **補足**: Next.jsでは、ISRは[Revalidation（再検証）](#revalidation再検証)とも呼ばれる。

### Intercepting Routes（インターセプトルート）

アプリケーションの別の部分からのルートを、現在のレイアウト内で読み込むことができるルーティングパターン。ユーザーがコンテキストを切り替えることなくコンテンツ（モーダルなど）を表示しながら、URLを共有可能に保つのに便利。詳細は[Intercepting Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes)を参照。

### Image Optimization（画像最適化）

[`<Image>`コンポーネント](https://nextjs.org/docs/app/api-reference/components/image)を使用した自動画像最適化。Next.jsはオンデマンドで画像を最適化し、WebPなどのモダンフォーマットで配信し、遅延読み込みとレスポンシブサイジングを自動的に処理する。詳細は[Images](https://nextjs.org/docs/app/getting-started/images)を参照。

## L

### Layout（レイアウト）

複数のページ間で共有されるUI。Layoutsは状態を維持し、インタラクティブであり続け、ナビゲーション時に再レンダリングされない。[`layout.js`ファイル](https://nextjs.org/docs/app/api-reference/file-conventions/layout)からReactコンポーネントをエクスポートすることで定義する。詳細は[Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)を参照。

### Loading UI（ローディングUI）

[ルートセグメント](#route-segmentルートセグメント)の読み込み中に表示されるフォールバックUI。フォルダに[`loading.js`ファイル](https://nextjs.org/docs/app/api-reference/file-conventions/loading)を追加することで作成され、自動的にページを[Suspense境界](#suspense-boundarysuspense境界)でラップする。詳細は[Loading UI](https://nextjs.org/docs/app/api-reference/file-conventions/loading)を参照。

## M

### Module Graph（モジュールグラフ）

アプリ内のファイル依存関係のグラフ。各ファイル（モジュール）がノードであり、import/export関係がエッジを形成する。Next.jsはこのグラフを分析して最適なバンドリングとコード分割戦略を決定する。詳細は[Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components#reducing-js-bundle-size)を参照。

### Metadata（メタデータ）

ブラウザや検索エンジンが使用するページに関する情報で、タイトル、説明、Open Graph画像などを含む。Next.jsでは、layoutファイルまたはpageファイルで[`metadata`エクスポート](https://nextjs.org/docs/app/api-reference/functions/generate-metadata)または[`generateMetadata`関数](https://nextjs.org/docs/app/api-reference/functions/generate-metadata)を使用してメタデータを定義する。詳細は[Metadata and OG Images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)を参照。

### Memoization（メモ化）

関数の戻り値をキャッシュし、レンダーパス（リクエスト）中に同じ関数を複数回呼び出しても1回だけ実行されるようにすること。Next.jsでは、同じURLとオプションを持つfetchリクエストは自動的にメモ化される。詳細は[React Cache](https://react.dev/reference/react/cache)を参照。

### Middleware（ミドルウェア）

[Proxy](#proxyプロキシ)を参照。

## N

### Not Found（ノットファウンド）

ルートが存在しない場合、または[`notFound()`関数](https://nextjs.org/docs/app/api-reference/functions/not-found)が呼び出された場合に表示される特別なコンポーネント。appディレクトリに[`not-found.js`ファイル](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)を追加することで作成する。詳細は[Error Handling](https://nextjs.org/docs/app/getting-started/error-handling#not-found)を参照。

## P

### Private Folders（プライベートフォルダ）

アンダースコアでプレフィックスされた（例：`_components`）、ルーティングシステムから除外されるフォルダ。これらのフォルダは、アクセス可能なルートを作成せずにコード整理や共有ユーティリティに使用される。詳細は[Private Folders](https://nextjs.org/docs/app/getting-started/project-structure#private-folders)を参照。

### Page（ページ）

ルートに固有のUI。`app`ディレクトリ内の[`page.js`ファイル](https://nextjs.org/docs/app/api-reference/file-conventions/page)からReactコンポーネントをエクスポートすることで定義する。詳細は[Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)を参照。

### Parallel Routes（パラレルルート）

同じレイアウト内で複数のページを同時にまたは条件付きでレンダリングできるパターン。`@folder`規約を使用した名前付きスロットで作成され、ダッシュボード、モーダル、複雑なレイアウトに便利。詳細は[Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes)を参照。

### Partial Prerendering (PPR)（部分プリレンダリング）

単一のルート内で静的レンダリングと動的レンダリングを組み合わせるレンダリング最適化。静的シェルはすぐに配信され、動的コンテンツは準備でき次第ストリーミングされるため、両方のレンダリング戦略の長所を活かせる。詳細は[Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)を参照。

### Prefetching（プリフェッチ）

ユーザーがナビゲートする前にバックグラウンドでルートを読み込むこと。Next.jsは[`<Link>`コンポーネント](https://nextjs.org/docs/app/api-reference/components/link)でリンクされたルートがビューポートに入った際に自動的にプリフェッチし、ナビゲーションを瞬時に感じさせる。詳細は[Prefetchingガイド](https://nextjs.org/docs/app/guides/prefetching)を参照。

### Prerendering（プリレンダリング）

コンポーネントが[ビルド時](#build-timeビルド時間)または[再検証](#revalidation再検証)中にバックグラウンドでレンダリングされること。結果はHTMLと[RSCペイロード](#rsc-payload)であり、CDNからキャッシュして配信できる。プリレンダリングは[Request-time APIs](#request-time-apisリクエスト時api)を使用しないコンポーネントのデフォルトである。

### Proxy（プロキシ）

リクエストが完了する前にサーバー上でコードを実行するファイル（[`proxy.js`](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)）。ロギング、リダイレクト、リライトなどのサーバーサイドロジックの実装に使用される。以前はMiddlewareと呼ばれていた。詳細は[Proxyガイド](https://nextjs.org/docs/app/getting-started/proxy)を参照。

## R

### Redirect（リダイレクト）

ユーザーをあるURLから別のURLに送ること。Next.jsでは、リダイレクトは[`next.config.js`](https://nextjs.org/docs/app/api-reference/config/next-config-js/redirects)で設定するか、[Proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)から返すか、[`redirect()`関数](https://nextjs.org/docs/app/api-reference/functions/redirect)でプログラム的にトリガーできる。詳細は[Redirecting](https://nextjs.org/docs/app/guides/redirecting)を参照。

### Request time（リクエスト時）

ユーザーがアプリケーションにリクエストを行う時点。リクエスト時には、動的ルートがレンダリングされ、cookiesとheadersにアクセスでき、リクエスト固有のデータを使用できる。

### Request-time APIs（リクエスト時API）

リクエスト固有のデータにアクセスし、コンポーネントを[リクエスト時レンダリング](#request-time-renderingリクエスト時レンダリング)にオプトインさせる関数。以下を含む：

- [`cookies()`](https://nextjs.org/docs/app/api-reference/functions/cookies) - リクエストcookiesにアクセス
- [`headers()`](https://nextjs.org/docs/app/api-reference/functions/headers) - リクエストheadersにアクセス
- [`searchParams`](https://nextjs.org/docs/app/api-reference/file-conventions/page#searchparams-optional) - URLクエリパラメータにアクセス
- [`draftMode()`](https://nextjs.org/docs/app/api-reference/functions/draft-mode) - ドラフトモードを有効化またはチェック

### Request-time rendering（リクエスト時レンダリング）

コンポーネントが[ビルド時](#build-timeビルド時間)ではなく[リクエスト時](#request-timeリクエスト時)にレンダリングされること。コンポーネントは[Request-time APIs](#request-time-apisリクエスト時api)を使用すると動的になる。

### Revalidation（再検証）

キャッシュされたデータを更新するプロセス。時間ベース（[`cacheLife()`](https://nextjs.org/docs/app/api-reference/functions/cacheLife)でキャッシュ期間を設定）またはオンデマンド（[`cacheTag()`](https://nextjs.org/docs/app/api-reference/functions/cacheTag)でデータにタグを付け、[`updateTag()`](https://nextjs.org/docs/app/api-reference/functions/updateTag)で無効化）で実行できる。詳細は[Caching and Revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)を参照。

### Rewrite（リライト）

ブラウザのURLを変更せずに、受信リクエストパスを別の宛先パスにマッピングすること。[`next.config.js`](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites)で設定するか、[Proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)から返す。外部サービスやレガシーURLへのプロキシに便利。

### Route Groups（ルートグループ）

URL構造に影響を与えずにルートを整理する方法。フォルダ名を括弧で囲む（例：`(marketing)`）ことで作成され、関連するルートの整理やグループごとの[レイアウト](#layoutレイアウト)を可能にする。詳細は[Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups)を参照。

### Route Handler（ルートハンドラ）

特定のルートのHTTPリクエストを処理する関数で、[`route.js`ファイル](https://nextjs.org/docs/app/api-reference/file-conventions/route)で定義される。Route HandlersはWeb RequestおよびResponse APIを使用し、`GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`HEAD`、`OPTIONS`メソッドを処理できる。詳細は[Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)を参照。

### Route Segment（ルートセグメント）

`app`ディレクトリ内のフォルダで定義される、URLパスの一部（2つのスラッシュの間）。各フォルダはURL構造内のセグメントを表す。詳細は[Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)を参照。

### RSC Payload

React Server Component Payload - レンダリングされたReact Server Componentsツリーのコンパクトなバイナリ表現。Server Componentsのレンダリング結果、Client Componentsのプレースホルダー、それらの間で渡されるpropsを含む。詳細は[Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components#how-do-server-and-client-components-work-in-nextjs)を参照。

## S

### Server Component（サーバーコンポーネント）

App Routerのデフォルトコンポーネントタイプ。Server Componentsはサーバー上でレンダリングされ、データを直接フェッチでき、クライアントJavaScriptバンドルに追加されない。stateやブラウザAPIは使用できない。詳細は[Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)を参照。

### Server Action（サーバーアクション）

Client Componentにpropsとして渡されるか、formアクションにバインドされる[Server Function](#server-functionサーバー関数)。Server Actionsは一般的にフォーム送信やデータミューテーションに使用される。詳細は[Server Actions and Mutations](https://nextjs.org/docs/app/getting-started/updating-data)を参照。

### Server Function（サーバー関数）

[`"use server"`ディレクティブ](https://nextjs.org/docs/app/api-reference/directives/use-server)でマークされた、サーバー上で実行される非同期関数。Server FunctionsはClient Componentsから呼び出すことができる。Client Componentにpropsとして渡されるか、formアクションにバインドされると、[Server Actions](#server-actionサーバーアクション)と呼ばれる。詳細は[React Server Functions](https://react.dev/reference/rsc/server-functions)を参照。

### Static Export（静的エクスポート）

HTML、CSS、JavaScriptファイルを含む完全な静的サイトを生成するデプロイモード。`next.config.js`で`output: 'export'`を設定することで有効化される。静的エクスポートは、Node.jsサーバーなしで任意の静的ファイルサーバーでホストできる。詳細は[Static Exports](https://nextjs.org/docs/app/guides/static-exports)を参照。

### Static rendering（静的レンダリング）

[Prerendering](#prerenderingプリレンダリング)を参照。

### Static Assets（静的アセット）

画像、フォント、ビデオ、その他のメディアなど、処理なしで直接配信されるファイル。静的アセットは通常`public`ディレクトリに保存され、相対パスで参照される。詳細は[Static Assets](https://nextjs.org/docs/app/api-reference/file-conventions/public-folder)を参照。

### Static Shell（静的シェル）

ブラウザにすぐに配信される、ページのプリレンダリングされたHTML構造。[Partial Prerendering](#partial-prerendering-ppr部分プリレンダリング)では、静的シェルには静的にレンダリング可能なすべてのコンテンツと、後でストリーミングされる動的コンテンツのための[Suspense境界](#suspense-boundarysuspense境界)フォールバックが含まれる。

### Streaming（ストリーミング）

ページ全体のレンダリングを待つのではなく、準備ができた部分からクライアントに送信できる技術。[`loading.js`](https://nextjs.org/docs/app/api-reference/file-conventions/loading)または手動の`<Suspense>`境界で自動的に有効化される。詳細は[Linking and Navigating - Streaming](https://nextjs.org/docs/app/getting-started/linking-and-navigating#streaming)を参照。

### Suspense boundary（Suspense境界）

非同期コンテンツをラップし、読み込み中にフォールバックUIを表示するReact [`<Suspense>`](https://react.dev/reference/react/Suspense)コンポーネント。Next.jsでは、Suspense境界は[静的シェル](#static-shell静的シェル)が終わり[ストリーミング](#streamingストリーミング)が始まる場所を定義し、[Partial Prerendering](#partial-prerendering-ppr部分プリレンダリング)を可能にする。

## T

### Turbopack

Next.js用に構築された、高速なRustベースのバンドラー。Turbopackは`next dev`のデフォルトバンドラーであり、`next build`でも利用可能。Webpackと比較して大幅に速いコンパイル時間を提供する。詳細は[Turbopack](https://nextjs.org/docs/app/api-reference/turbopack)を参照。

### Tree Shaking（ツリーシェイキング）

ビルドプロセス中にJavaScriptバンドルから未使用のコードを削除するプロセス。Next.jsはコードを自動的にツリーシェイクしてバンドルサイズを削減する。詳細は[Package Bundlingガイド](https://nextjs.org/docs/app/guides/package-bundling)を参照。

## U

### `"use cache"`ディレクティブ

コンポーネントまたは関数をキャッシュ可能としてマークするディレクティブ。ファイルの先頭に配置してファイル内のすべてのエクスポートをキャッシュ可能とするか、関数またはコンポーネントの先頭にインラインで配置してその特定のスコープをキャッシュ可能としてマークできる。詳細は[`"use cache"`リファレンス](https://nextjs.org/docs/app/api-reference/directives/use-cache)を参照。

### `"use client"`ディレクティブ

サーバーコードとクライアントコードの境界をマークする特別なReactディレクティブ。ファイルの先頭、インポートや他のコードの前に配置する必要がある。Reactコンポーネント、ヘルパー関数、変数宣言、およびインポートされたすべての依存関係が[クライアントバンドル](#client-bundlesクライアントバンドル)に含まれることを示す。詳細は[`"use client"`リファレンス](https://nextjs.org/docs/app/api-reference/directives/use-client)を参照。

### `"use server"`ディレクティブ

クライアントサイドコードから呼び出せる[Server Function](#server-functionサーバー関数)として関数をマークするディレクティブ。ファイルの先頭に配置してファイル内のすべてのエクスポートをServer Functionsとするか、関数の先頭にインラインで配置してその特定の関数をマークできる。詳細は[`"use server"`リファレンス](https://nextjs.org/docs/app/api-reference/directives/use-server)を参照。
