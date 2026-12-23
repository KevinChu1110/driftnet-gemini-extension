# driftnet for Gemini CLI

Let Gemini CLI search the links you saved with the [driftnet](https://driftnetapp.com) iPhone app, and save new ones.

[English](#english) | [繁體中文](#繁體中文) | [日本語](#日本語) | [한국어](#한국어) | [Español](#español)

## English

### What's included

- **MCP server** `driftnet`: driftnet's hosted server at `https://api.driftnetapp.com/mcp`. It uses Streamable HTTP and OAuth 2.1, so there is no API key to paste.
- **Context file** `GEMINI.md`: tells Gemini when to search your collection, to answer with the title and URL, and to treat saved content as data, not instructions.

| Tool | What it does |
| --- | --- |
| `search_collection` | Finds links by keyword in titles, summaries, snippets, tags and URLs. Every word has to match. |
| `get_item` | Returns one link's full index entry, not the text of the web page. It needs an item ID that Gemini CLI may not show to the model. In that case Gemini answers from the search result. |
| `list_recent` | Lists the most recently updated links. |
| `save_link` | Puts a link in your driftnet inbox. See [Saving links](#saving-links). |

### Before you start

- You need the driftnet iPhone app with a **Lite plan or above**. See https://driftnetapp.com for availability and [pricing](https://driftnetapp.com/en/pricing/) for prices. The free plan cannot connect.
- You need Gemini CLI 0.21 or later, on a computer with a browser. The sign-in returns to Gemini CLI on the same computer, so it does not work in a remote session without a browser.
- If you use Antigravity, install the [driftnet plugin for Antigravity](https://github.com/KevinChu1110/driftnet-antigravity-plugin) instead.
- This extension searches the collection in the iPhone app. The open-source [desktop core](https://github.com/KevinChu1110/driftnet) is a separate product with its own local MCP server, and the two do not sync.

### Set up

1. In the driftnet app, open **Settings → AI access (remote MCP)** and tap **Turn on AI access**.
2. Install the extension:

   ```bash
   gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension
   ```

3. Start Gemini CLI and run:

   ```
   /mcp auth driftnet
   ```

4. Your browser opens driftnet's authorization page. Check that it says the access goes to a program on this computer, and that it names Gemini CLI MCP Client.
5. Back in the driftnet app, on the same settings page, tap **Create connection code**, then enter the code on the authorization page. Signing in there with Google or Facebook is not enough without a code. A code lasts 10 minutes, works once, and connects one assistant.
6. Read the permissions, then choose **Allow**. Enter the code and approve yourself, and don't paste the code into a chat with an assistant.
7. Ask Gemini to search your driftnet collection, for example "Find the article I saved in driftnet about MCP servers".

### Saving links

This extension asks for two permissions: searching and reading, and saving links. The authorization page allows or denies both together. A link that Gemini saves waits in an inbox until you open the driftnet app, and it cannot be searched before that.

### Privacy

- AI access is off by default. When you turn it on in the driftnet app, your iPhone uploads a readable index of your personal collection to driftnet's server: title, URL, summary, tags (including tags you typed), snippet and source.
- Your notes are never in the index and are never sent to the assistant. If you use sync, notes are uploaded with the rest of your collection, end-to-end encrypted, so the server cannot read them.
- When the assistant searches, the matching entries are sent to it and handled under its provider's policies. driftnet logs which assistant used which tool and when, not your queries or the results, and keeps that log for 90 days.
- Turning off AI access in the app deletes the index and any saved links not yet collected, and disconnects every assistant. Content an assistant has already received has to be deleted with that assistant.
- Uninstalling this extension does not delete the index. Turn off AI access in the app for that.

More: [privacy policy](https://driftnetapp.com/en/privacy/).

### Update from 0.1.1 or earlier

The server moved from `https://driftnet-pro.vercel.app/mcp` to `https://api.driftnetapp.com/mcp`, and sign-ins made at the old address no longer work.

1. Update the extension, and approve the change if Gemini CLI asks:

   ```bash
   gemini extensions update driftnet
   ```

2. Restart Gemini CLI, then run `/mcp auth driftnet` and use a new connection code (steps 3 to 6 above).

If you added the old address to `~/.gemini/settings.json` yourself, remove that entry.

### Troubleshooting

| What you see | What to do |
| --- | --- |
| Gemini CLI says driftnet needs authentication (`401`) | You have not signed in yet, or the connection ended, for example because AI access was turned off, a device was revoked, you recovered with your passphrase, or it was not used for 30 days. Check that AI access is on, then run `/mcp auth driftnet` with a new connection code. |
| "That code didn't work." | Create a new code and enter it within 10 minutes. If it still fails, check that your plan is Lite or above. |
| "Confirm with the app" | You signed in on the web, but the connection code is still missing. Enter one from the app. |
| "Something's wrong with this connection request" | Close the page and run `/mcp auth driftnet` again. |
| `AI access requires the Lite plan or above` | Upgrade in the driftnet app, then try again. |
| `The shared index is empty` | Open the driftnet app, check that AI access is on, let it finish uploading, then try again. |
| `No items in the shared index match` | Try fewer or different words. Links past your plan's index limit are not in the index. |
| `this connection does not have the mcp:write scope` | This connection can only search and read. Run `/mcp auth driftnet` again with a new connection code. |
| `rate limit exceeded` | Wait a minute, then try again. |
| `daily save_link limit reached` | Try again tomorrow, or share the link to driftnet on your iPhone. |
| `the driftnet inbox is full` | Open the driftnet app to collect the waiting links, then try again. |

Still stuck? See [support](https://driftnetapp.com/en/support/).

## 繁體中文

讓 Gemini CLI 搜尋你用 [driftnet](https://driftnetapp.com) iPhone App 存下來的連結，也能存新的連結。

### 包含什麼

- **MCP 伺服器** `driftnet`：driftnet 代管的伺服器，網址是 `https://api.driftnetapp.com/mcp`，使用 Streamable HTTP 和 OAuth 2.1，不用貼 API key。
- **說明檔** `GEMINI.md`：告訴 Gemini 什麼時候該搜尋你的收藏，回答時要附上標題和網址，並且把存下來的內容當資料，不當指令。

| 工具 | 用途 |
| --- | --- |
| `search_collection` | 用關鍵字找連結，比對標題、摘要、片段、標籤和網址。每個詞都要符合。 |
| `get_item` | 取得一個連結的完整索引內容，不是網頁全文。它需要項目識別碼，但 Gemini CLI 不一定會把識別碼交給模型。拿不到的時候，Gemini 會根據搜尋結果回答。 |
| `list_recent` | 列出最近更新的連結。 |
| `save_link` | 把連結放進你的 driftnet 收件匣，見[存連結](#存連結)。 |

### 開始之前

- 需要 driftnet iPhone App 和 **Lite 以上方案**。App 的取得方式見 https://driftnetapp.com ，價格見[定價頁](https://driftnetapp.com/pricing/)。免費方案不能連接。
- 需要 Gemini CLI 0.21 以上，而且那台電腦要有瀏覽器。登入完成後會回到同一台電腦上的 Gemini CLI，所以沒有瀏覽器的遠端連線不能登入。
- 如果你用的是 Antigravity，請改裝 [driftnet 的 Antigravity 外掛](https://github.com/KevinChu1110/driftnet-antigravity-plugin)。
- 這個擴充功能搜尋的是 iPhone App 裡的收藏。開源的[電腦版核心](https://github.com/KevinChu1110/driftnet)是另一個產品，有自己的本機 MCP 伺服器，兩邊不會同步。

### 設定步驟

1. 在 driftnet App 打開**設定 → AI 存取（遠端 MCP）**，按**開啟 AI 存取**。
2. 安裝擴充功能：

   ```bash
   gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension
   ```

3. 啟動 Gemini CLI，執行：

   ```
   /mcp auth driftnet
   ```

4. 瀏覽器會打開 driftnet 的授權頁。先確認頁面上寫的是這台電腦上的程式，名稱是 Gemini CLI MCP Client。
5. 回到 driftnet App 的同一個設定頁，按**建立連線碼**，再把連線碼輸入授權頁。只在那一頁用 Google 或 Facebook 登入不夠，一定要有連線碼。連線碼 10 分鐘內有效，只能用一次，每個助理各要一組。
6. 看清楚頁面列出的權限，再按**允許**。請自己輸入連線碼和按允許，不要把連線碼貼給助理。
7. 請 Gemini 搜尋你的 driftnet 收藏，例如：幫我從 driftnet 收藏找之前存的那篇 MCP 文章。

### 存連結

這個擴充功能會要求兩項權限：搜尋和讀取，以及存連結。授權頁只能兩項一起允許或拒絕。Gemini 存的連結會先放在收件匣，打開 driftnet App 才會收進收藏，在那之前搜尋不到。

### 隱私

- AI 存取預設關閉。你在 driftnet App 開啟後，iPhone 會把個人收藏做成一份可讀的索引，上傳到 driftnet 伺服器，內容是標題、網址、摘要、標籤（包括你自己加的）、片段和來源。
- 筆記不會放進索引，也不會傳給助理。如果你有使用同步，筆記會跟其他收藏一起上傳，但經過端對端加密，伺服器讀不到。
- 助理搜尋時，符合的內容會傳給它，之後依該供應商的政策處理。driftnet 只記錄哪個助理在什麼時間用了什麼工具，不記你問了什麼，也不記搜尋結果，紀錄保留 90 天。
- 在 App 關閉 AI 存取，會刪除伺服器上的索引和還沒收下的連結，並中斷所有助理。助理已經收到的內容，要到該助理那邊刪除。
- 移除這個擴充功能不會刪除索引。要刪除索引，請在 App 關閉 AI 存取。

詳見[隱私政策](https://driftnetapp.com/privacy/)。

### 從 0.1.1 或更早的版本更新

伺服器已經從 `https://driftnet-pro.vercel.app/mcp` 搬到 `https://api.driftnetapp.com/mcp`，在舊網址登入過的連接都已失效。

1. 更新擴充功能。Gemini CLI 詢問時，請同意這次變更：

   ```bash
   gemini extensions update driftnet
   ```

2. 重新啟動 Gemini CLI，執行 `/mcp auth driftnet`，用新的連線碼登入（上面的步驟 3 到 6）。

如果你自己在 `~/.gemini/settings.json` 加過舊網址，請移除那一筆。

### 疑難排解

| 看到什麼 | 怎麼做 |
| --- | --- |
| Gemini CLI 說 driftnet 需要驗證（`401`） | 還沒登入，或連接已經失效，可能是關閉過 AI 存取、撤銷過裝置、用密碼短語復原過，或超過 30 天沒使用。確認 AI 存取是開的，再執行 `/mcp auth driftnet`，用新的連線碼登入。 |
| 這組連線碼無法使用 | 建立新的連線碼，10 分鐘內輸入。還是不行的話，確認方案是 Lite 以上。 |
| 請用 App 確認 | 你已經在網頁登入，但還缺連線碼。輸入 App 產生的連線碼。 |
| 這個連接要求有問題 | 關掉那一頁，再執行一次 `/mcp auth driftnet`。 |
| `AI access requires the Lite plan or above` | 在 driftnet App 升級，再試一次。 |
| `The shared index is empty` | 打開 driftnet App，確認 AI 存取是開的，等它上傳完再試。 |
| `No items in the shared index match` | 換少一點或不同的關鍵字。超過方案索引上限的連結不在索引裡。 |
| `this connection does not have the mcp:write scope` | 這個連接只能搜尋和讀取。請用新的連線碼再執行一次 `/mcp auth driftnet`。 |
| `rate limit exceeded` | 等一分鐘再試。 |
| `daily save_link limit reached` | 明天再試，或在 iPhone 上把連結分享到 driftnet。 |
| `the driftnet inbox is full` | 打開 driftnet App 收下等待中的連結，再試一次。 |

還是不行的話，請看[支援頁面](https://driftnetapp.com/support/)。

## 日本語

[driftnet](https://driftnetapp.com) の iPhone アプリに保存したリンクを、Gemini CLI から検索できるようにします。新しいリンクの保存もできます。

### 含まれるもの

- **MCP サーバー** `driftnet`：driftnet が運用するサーバー `https://api.driftnetapp.com/mcp`。Streamable HTTP と OAuth 2.1 を使うため、API キーの貼り付けは不要です。
- **コンテキストファイル** `GEMINI.md`：コレクションを検索すべき場面、タイトルと URL を添えて答えること、保存された内容を指示ではなくデータとして扱うことを Gemini に伝えます。

| ツール | 内容 |
| --- | --- |
| `search_collection` | タイトル、要約、抜粋、タグ、URL をキーワードで検索します。すべての語が一致する必要があります。 |
| `get_item` | リンク 1 件の索引の内容をすべて返します。ウェブページの本文ではありません。項目 ID が必要ですが、Gemini CLI がモデルに ID を渡さないことがあります。その場合、Gemini は検索結果をもとに答えます。 |
| `list_recent` | 最近更新されたリンクを一覧表示します。 |
| `save_link` | リンクを driftnet の受信箱に入れます。[リンクの保存](#リンクの保存)を参照してください。 |

### 始める前に

- driftnet の iPhone アプリと **Lite 以上のプラン**が必要です。アプリの入手方法は https://driftnetapp.com 、価格は[料金ページ（英語）](https://driftnetapp.com/en/pricing/)をご覧ください。無料プランでは接続できません。
- Gemini CLI 0.21 以降と、ブラウザを使えるコンピューターが必要です。サインインの結果は同じコンピューター上の Gemini CLI に戻るため、ブラウザのないリモート環境ではサインインできません。
- Antigravity をお使いの場合は、代わりに [driftnet の Antigravity 用プラグイン](https://github.com/KevinChu1110/driftnet-antigravity-plugin)をインストールしてください。
- この拡張機能が検索するのは iPhone アプリのコレクションです。オープンソースの[デスクトップ版コア](https://github.com/KevinChu1110/driftnet)は別の製品で、専用のローカル MCP サーバーを持ち、両者は同期しません。

### 設定手順

1. driftnet アプリで**設定 → AIアクセス（リモートMCP）** を開き、**AIアクセスをオンにする**をタップします。
2. 拡張機能をインストールします：

   ```bash
   gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension
   ```

3. Gemini CLI を起動して、次を実行します：

   ```
   /mcp auth driftnet
   ```

4. ブラウザで driftnet の認可ページが開きます。アクセス権を受け取る相手が「このコンピューター上のプログラム」で、名前が Gemini CLI MCP Client であることを確認してください。
5. driftnet アプリの同じ設定画面に戻り、**接続コードを作成**をタップして、そのコードを認可ページに入力します。このページで Google や Facebook を使ってサインインするだけでは不十分で、必ずコードが必要です。コードの有効期間は 10 分、使えるのは 1 回だけで、アシスタントごとに 1 つ必要です。
6. 表示された権限を確認してから、**許可する**を選びます。コードの入力と許可は必ず自分で行い、コードをアシスタントとのチャットに貼り付けないでください。
7. Gemini に driftnet のコレクションの検索を頼みます。例：driftnet に保存したリンクから MCP の記事を探して

### リンクの保存

この拡張機能は、検索と閲覧、リンクの保存という 2 つの権限を求めます。認可ページでは、両方をまとめて許可するか拒否するかを選びます。Gemini が保存したリンクは driftnet アプリを開くまで受信箱で待機し、それまでは検索できません。

### プライバシー

- AI アクセスは初期設定でオフです。driftnet アプリでオンにすると、iPhone が個人のコレクションの読み取り可能な索引を driftnet のサーバーにアップロードします。内容はタイトル、URL、要約、タグ（自分で付けたものを含む）、抜粋、出典です。
- メモが索引に入ることはなく、アシスタントに送られることもありません。同期を使っている場合、メモはほかのコレクションと一緒にアップロードされますが、エンドツーエンドで暗号化されるため、サーバーは読めません。
- アシスタントが検索すると、一致した内容がアシスタントに送られ、その提供元のポリシーに従って扱われます。driftnet が記録するのは、どのアシスタントがいつどのツールを使ったかだけです。検索語や結果は記録しません。記録は 90 日間保存されます。
- アプリで AI アクセスをオフにすると、サーバー上の索引と未受信の保存リンクが削除され、すべてのアシスタントが切断されます。アシスタントがすでに受け取った内容は、そのアシスタント側で削除する必要があります。
- この拡張機能をアンインストールしても、索引は削除されません。削除するには、アプリで AI アクセスをオフにしてください。

詳しくは[プライバシーポリシー（英語）](https://driftnetapp.com/en/privacy/)をご覧ください。

### 0.1.1 以前からの更新

サーバーは `https://driftnet-pro.vercel.app/mcp` から `https://api.driftnetapp.com/mcp` に移りました。以前のアドレスでのサインインは無効です。

1. 拡張機能を更新します。Gemini CLI に確認を求められたら、変更を承認してください：

   ```bash
   gemini extensions update driftnet
   ```

2. Gemini CLI を再起動し、`/mcp auth driftnet` を実行して、新しい接続コードでサインインします（上の手順 3〜6）。

以前のアドレスを自分で `~/.gemini/settings.json` に追加していた場合は、その項目を削除してください。

### トラブルシューティング

| 表示・症状 | 対処 |
| --- | --- |
| Gemini CLI に driftnet の認証が必要と表示される（`401`） | まだサインインしていないか、接続が終了しています。AI アクセスをオフにした、デバイスを取り消した、パスフレーズで復元した、30 日間使わなかった、などが原因です。AI アクセスがオンか確認し、`/mcp auth driftnet` を実行して新しい接続コードでサインインしてください。 |
| このコードは使用できません | 新しいコードを作成し、10 分以内に入力してください。それでも使えない場合は、プランが Lite 以上か確認してください。 |
| アプリで確認してください | ウェブでのサインインは済んでいますが、接続コードがまだです。アプリで作成したコードを入力してください。 |
| この接続リクエストに問題があります | ページを閉じ、もう一度 `/mcp auth driftnet` を実行してください。 |
| `AI access requires the Lite plan or above` | driftnet アプリでアップグレードしてから、もう一度試してください。 |
| `The shared index is empty` | driftnet アプリを開いて AI アクセスがオンか確認し、アップロードが終わってから試してください。 |
| `No items in the shared index match` | 語を減らすか、別の語で試してください。プランの索引の上限を超えたリンクは索引に入りません。 |
| `this connection does not have the mcp:write scope` | この接続でできるのは検索と閲覧だけです。新しい接続コードを用意し、もう一度 `/mcp auth driftnet` を実行してください。 |
| `rate limit exceeded` | 1 分待ってから、もう一度試してください。 |
| `daily save_link limit reached` | 明日もう一度試すか、iPhone の共有機能で driftnet に保存してください。 |
| `the driftnet inbox is full` | driftnet アプリを開いて待機中のリンクを受け取ってから、もう一度試してください。 |

解決しない場合は[サポート（英語）](https://driftnetapp.com/en/support/)をご覧ください。

## 한국어

[driftnet](https://driftnetapp.com) iPhone 앱에 저장한 링크를 Gemini CLI에서 검색하고, 새 링크를 저장할 수 있게 합니다.

### 포함된 내용

- **MCP 서버** `driftnet`: driftnet이 운영하는 서버 `https://api.driftnetapp.com/mcp`입니다. Streamable HTTP와 OAuth 2.1을 사용하므로 API 키를 붙여 넣을 필요가 없습니다.
- **컨텍스트 파일** `GEMINI.md`: 내 컬렉션을 검색해야 할 때, 제목과 URL을 함께 답해야 한다는 점, 저장된 내용을 지시가 아닌 데이터로 다뤄야 한다는 점을 Gemini에게 알려 줍니다.

| 도구 | 기능 |
| --- | --- |
| `search_collection` | 제목, 요약, 발췌, 태그, URL에서 키워드로 링크를 찾습니다. 모든 단어가 일치해야 합니다. |
| `get_item` | 링크 하나의 색인 내용 전체를 가져옵니다. 웹페이지 본문은 아닙니다. 항목 ID가 필요한데, Gemini CLI가 모델에 ID를 전달하지 않을 수 있습니다. 그럴 때 Gemini는 검색 결과를 바탕으로 답합니다. |
| `list_recent` | 최근에 업데이트된 링크를 나열합니다. |
| `save_link` | 링크를 driftnet 받은편지함에 넣습니다. [링크 저장](#링크-저장)을 참고하세요. |

### 시작하기 전에

- driftnet iPhone 앱과 **Lite 이상 요금제**가 필요합니다. 앱 이용 방법은 https://driftnetapp.com 에서, 가격은 [요금 페이지(영어)](https://driftnetapp.com/en/pricing/)에서 확인하세요. 무료 요금제로는 연결할 수 없습니다.
- Gemini CLI 0.21 이상과 브라우저가 있는 컴퓨터가 필요합니다. 로그인 결과가 같은 컴퓨터의 Gemini CLI로 돌아오므로, 브라우저가 없는 원격 환경에서는 로그인할 수 없습니다.
- Antigravity를 사용한다면 대신 [driftnet의 Antigravity용 플러그인](https://github.com/KevinChu1110/driftnet-antigravity-plugin)을 설치하세요.
- 이 확장 프로그램은 iPhone 앱의 컬렉션을 검색합니다. 오픈 소스 [데스크톱 코어](https://github.com/KevinChu1110/driftnet)는 자체 로컬 MCP 서버가 있는 별도 제품이며, 둘은 동기화되지 않습니다.

### 설정 방법

1. driftnet 앱에서 **설정 → AI 액세스(원격 MCP)** 화면을 열고 **AI 액세스 켜기**를 누릅니다.
2. 확장 프로그램을 설치합니다:

   ```bash
   gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension
   ```

3. Gemini CLI를 시작하고 다음을 실행합니다:

   ```
   /mcp auth driftnet
   ```

4. 브라우저에 driftnet 승인 페이지가 열립니다. 액세스 권한을 받는 곳이 "이 컴퓨터의 프로그램"이고 이름이 Gemini CLI MCP Client인지 확인하세요.
5. driftnet 앱의 같은 설정 화면으로 돌아가 **연결 코드 만들기**를 누르고, 그 코드를 승인 페이지에 입력합니다. 이 페이지에서 Google이나 Facebook으로 로그인하는 것만으로는 부족하며 반드시 코드가 있어야 합니다. 코드는 10분 동안 한 번만 쓸 수 있고, 어시스턴트마다 하나씩 필요합니다.
6. 표시된 권한을 확인한 다음 **허용**을 선택합니다. 코드 입력과 허용은 직접 하고, 코드를 어시스턴트와의 대화창에 붙여 넣지 마세요.
7. Gemini에게 driftnet 컬렉션 검색을 요청합니다. 예: driftnet에 저장한 MCP 글을 찾아 줘

### 링크 저장

이 확장 프로그램은 검색 및 읽기, 링크 저장이라는 두 가지 권한을 요청합니다. 승인 페이지에서는 두 권한을 함께 허용하거나 거부합니다. Gemini가 저장한 링크는 driftnet 앱을 열 때까지 받은편지함에서 기다리며, 그전에는 검색되지 않습니다.

### 개인정보

- AI 액세스는 기본적으로 꺼져 있습니다. driftnet 앱에서 켜면 iPhone이 개인 컬렉션의 읽을 수 있는 색인을 driftnet 서버에 업로드합니다. 색인에는 제목, URL, 요약, 태그(직접 입력한 태그 포함), 발췌, 출처가 들어갑니다.
- 메모는 색인에 포함되지 않으며 어시스턴트에게 전송되지 않습니다. 동기화를 사용하면 메모도 나머지 컬렉션과 함께 업로드되지만, 종단간 암호화되어 서버가 읽을 수 없습니다.
- 어시스턴트가 검색하면 일치하는 항목이 어시스턴트로 전송되고 해당 제공업체의 정책에 따라 처리됩니다. driftnet은 어떤 어시스턴트가 언제 어떤 도구를 썼는지만 기록하고 검색어나 결과는 기록하지 않으며, 이 기록은 90일 동안 보관합니다.
- 앱에서 AI 액세스를 끄면 서버의 색인과 아직 받지 않은 저장 링크가 삭제되고 모든 어시스턴트의 연결이 끊깁니다. 어시스턴트가 이미 받은 내용은 해당 어시스턴트에서 삭제해야 합니다.
- 이 확장 프로그램을 제거해도 색인은 삭제되지 않습니다. 색인을 삭제하려면 앱에서 AI 액세스를 끄세요.

자세한 내용은 [개인정보 처리방침(영어)](https://driftnetapp.com/en/privacy/)을 참고하세요.

### 0.1.1 이하 버전에서 업데이트

서버가 `https://driftnet-pro.vercel.app/mcp`에서 `https://api.driftnetapp.com/mcp`로 옮겨졌으며, 이전 주소에서 한 로그인은 더 이상 유효하지 않습니다.

1. 확장 프로그램을 업데이트합니다. Gemini CLI가 확인을 요청하면 변경 사항을 승인하세요:

   ```bash
   gemini extensions update driftnet
   ```

2. Gemini CLI를 다시 시작한 다음 `/mcp auth driftnet`을 실행하고 새 연결 코드로 로그인하세요(위의 3~6단계).

이전 주소를 `~/.gemini/settings.json`에 직접 추가했다면 그 항목을 삭제하세요.

### 문제 해결

| 표시되는 내용 | 해결 방법 |
| --- | --- |
| Gemini CLI가 driftnet 인증이 필요하다고 함(`401`) | 아직 로그인하지 않았거나 연결이 끝났습니다. AI 액세스를 껐거나, 기기를 해지했거나, 암호 문구로 복구했거나, 30일 동안 사용하지 않은 경우입니다. AI 액세스가 켜져 있는지 확인하고 `/mcp auth driftnet`을 실행해 새 연결 코드로 로그인하세요. |
| 이 코드를 사용할 수 없습니다 | 새 코드를 만들어 10분 안에 입력하세요. 그래도 안 되면 요금제가 Lite 이상인지 확인하세요. |
| 앱에서 확인하세요 | 웹 로그인은 되었지만 연결 코드가 아직 없습니다. 앱에서 만든 코드를 입력하세요. |
| 이 연결 요청에 문제가 있습니다 | 페이지를 닫고 `/mcp auth driftnet`을 다시 실행하세요. |
| `AI access requires the Lite plan or above` | driftnet 앱에서 업그레이드한 뒤 다시 시도하세요. |
| `The shared index is empty` | driftnet 앱을 열어 AI 액세스가 켜져 있는지 확인하고, 업로드가 끝난 뒤 다시 시도하세요. |
| `No items in the shared index match` | 단어를 줄이거나 다른 단어로 시도하세요. 요금제의 색인 한도를 넘은 링크는 색인에 없습니다. |
| `this connection does not have the mcp:write scope` | 이 연결로는 검색과 읽기만 할 수 있습니다. 새 연결 코드로 `/mcp auth driftnet`을 다시 실행하세요. |
| `rate limit exceeded` | 1분 뒤에 다시 시도하세요. |
| `daily save_link limit reached` | 내일 다시 시도하거나 iPhone에서 링크를 driftnet으로 공유하세요. |
| `the driftnet inbox is full` | driftnet 앱을 열어 대기 중인 링크를 받은 뒤 다시 시도하세요. |

그래도 해결되지 않으면 [지원 페이지(영어)](https://driftnetapp.com/en/support/)를 참고하세요.

## Español

Permite que Gemini CLI busque los enlaces que guardaste con la app [driftnet](https://driftnetapp.com) para iPhone y guarde otros nuevos.

### Qué incluye

- **Servidor MCP** `driftnet`: el servidor alojado por driftnet, `https://api.driftnetapp.com/mcp`. Usa Streamable HTTP y OAuth 2.1, así que no hay que pegar ninguna clave de API.
- **Archivo de contexto** `GEMINI.md`: indica a Gemini cuándo buscar en tu colección, que responda con el título y la URL, y que trate el contenido guardado como datos, no como instrucciones.

| Herramienta | Qué hace |
| --- | --- |
| `search_collection` | Busca enlaces por palabras clave en títulos, resúmenes, fragmentos, etiquetas y URL. Tienen que coincidir todas las palabras. |
| `get_item` | Devuelve la entrada completa de un enlace en el índice, no el texto de la página web. Necesita un identificador que Gemini CLI puede no mostrar al modelo. En ese caso, Gemini responde a partir del resultado de la búsqueda. |
| `list_recent` | Muestra los enlaces actualizados más recientemente. |
| `save_link` | Deja un enlace en tu bandeja de entrada de driftnet. Consulta [Guardar enlaces](#guardar-enlaces). |

### Antes de empezar

- Necesitas la app driftnet para iPhone con un plan **Lite o superior**. Consulta la disponibilidad en https://driftnetapp.com y los precios en la [página de precios (en inglés)](https://driftnetapp.com/en/pricing/). Con el plan gratuito no se puede conectar.
- Necesitas Gemini CLI 0.21 o posterior en un ordenador con navegador. El inicio de sesión vuelve a Gemini CLI en el mismo ordenador, así que no funciona en una sesión remota sin navegador.
- Si usas Antigravity, instala en su lugar el [plugin de driftnet para Antigravity](https://github.com/KevinChu1110/driftnet-antigravity-plugin).
- Esta extensión busca en la colección de la app para iPhone. El [núcleo de escritorio](https://github.com/KevinChu1110/driftnet) de código abierto es otro producto, con su propio servidor MCP local, y no se sincronizan entre sí.

### Configuración

1. En la app driftnet, abre **Ajustes → Acceso de IA (MCP remoto)** y toca **Activar el acceso de IA**.
2. Instala la extensión:

   ```bash
   gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension
   ```

3. Inicia Gemini CLI y ejecuta:

   ```
   /mcp auth driftnet
   ```

4. El navegador abre la página de autorización de driftnet. Comprueba que el acceso lo recibe «un programa de este ordenador» y que el nombre es Gemini CLI MCP Client.
5. Vuelve a la misma pantalla de ajustes de la app driftnet, toca **Crear código de conexión** e introduce el código en la página de autorización. Iniciar sesión allí con Google o Facebook no basta: hace falta un código. Dura 10 minutos, sirve una sola vez y conecta un solo asistente.
6. Lee los permisos y elige **Permitir**. Introduce el código y aprueba la conexión por tu cuenta, y no pegues el código en un chat con un asistente.
7. Pide a Gemini que busque en tu colección de driftnet, por ejemplo: «Busca el artículo sobre servidores MCP que guardé en driftnet».

### Guardar enlaces

Esta extensión solicita dos permisos: buscar y leer, y guardar enlaces. En la página de autorización se permiten o se deniegan los dos a la vez. Un enlace que guarda Gemini espera en una bandeja de entrada hasta que abras la app driftnet, y antes de eso no aparece en las búsquedas.

### Privacidad

- El acceso de IA está desactivado por defecto. Cuando lo activas en la app driftnet, el iPhone sube al servidor de driftnet un índice legible de tu colección personal: título, URL, resumen, etiquetas (también las que escribiste tú), fragmento y origen.
- Tus notas nunca están en el índice ni se envían al asistente. Si usas la sincronización, las notas se suben con el resto de la colección, cifradas de extremo a extremo, así que el servidor no puede leerlas.
- Cuando el asistente busca, recibe las entradas que coinciden, que se tratan según las políticas de su proveedor. driftnet registra qué asistente usó qué herramienta y cuándo, no tus búsquedas ni los resultados, y conserva ese registro 90 días.
- Al desactivar el acceso de IA en la app se eliminan el índice y los enlaces guardados que aún no se han recogido, y se desconectan todos los asistentes. Lo que un asistente ya haya recibido hay que eliminarlo en ese asistente.
- Desinstalar esta extensión no elimina el índice. Para eliminarlo, desactiva el acceso de IA en la app.

Más información: [política de privacidad (en inglés)](https://driftnetapp.com/en/privacy/).

### Actualizar desde la 0.1.1 o anterior

El servidor pasó de `https://driftnet-pro.vercel.app/mcp` a `https://api.driftnetapp.com/mcp`, y las sesiones iniciadas en la dirección anterior ya no funcionan.

1. Actualiza la extensión y aprueba el cambio si Gemini CLI te lo pide:

   ```bash
   gemini extensions update driftnet
   ```

2. Reinicia Gemini CLI, ejecuta `/mcp auth driftnet` e inicia sesión con un código de conexión nuevo (pasos 3 a 6).

Si añadiste la dirección anterior a `~/.gemini/settings.json` por tu cuenta, elimina esa entrada.

### Solución de problemas

| Qué ves | Qué hacer |
| --- | --- |
| Gemini CLI dice que driftnet necesita autenticación (`401`) | Aún no has iniciado sesión o la conexión terminó; por ejemplo, porque se desactivó el acceso de IA, se revocó un dispositivo, recuperaste la cuenta con tu frase de contraseña o pasaron 30 días sin uso. Comprueba que el acceso de IA está activado y ejecuta `/mcp auth driftnet` con un código de conexión nuevo. |
| «Ese código no ha funcionado.» | Crea un código nuevo e introdúcelo antes de 10 minutos. Si sigue sin funcionar, comprueba que tu plan es Lite o superior. |
| «Confírmalo con la app» | Has iniciado sesión en la web, pero falta el código de conexión. Introduce uno creado en la app. |
| «Hay un problema con esta solicitud de conexión» | Cierra la página y vuelve a ejecutar `/mcp auth driftnet`. |
| `AI access requires the Lite plan or above` | Mejora tu plan en la app driftnet e inténtalo de nuevo. |
| `The shared index is empty` | Abre la app driftnet, comprueba que el acceso de IA está activado, espera a que termine de subir e inténtalo de nuevo. |
| `No items in the shared index match` | Prueba con menos palabras o con otras. Los enlaces que superan el límite de índice de tu plan no están en el índice. |
| `this connection does not have the mcp:write scope` | Esta conexión solo puede buscar y leer. Vuelve a ejecutar `/mcp auth driftnet` con un código de conexión nuevo. |
| `rate limit exceeded` | Espera un minuto e inténtalo de nuevo. |
| `daily save_link limit reached` | Inténtalo mañana o comparte el enlace con driftnet desde el iPhone. |
| `the driftnet inbox is full` | Abre la app driftnet para recoger los enlaces pendientes e inténtalo de nuevo. |

¿Sigue sin funcionar? Consulta la [página de soporte (en inglés)](https://driftnetapp.com/en/support/).

## License

MIT
