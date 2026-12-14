# driftnet — Gemini CLI extension

Use your [driftnet](https://driftnetapp.com) collection from Gemini CLI:
search the links you saved from group chats, read an item in full, list
recent saves, and save new links. One collection, every AI assistant
you use can read it.

## Requirements

- A driftnet subscription at **Lite or above** (US$1.99/month).
  Subscriptions are not open yet — driftnet is still in development.
  This extension is published ahead of launch so it's ready when they
  are; until then the tools will return an upgrade error.
- **AI access enabled** in driftnet. It's opt-in, off by default, and
  revocable at any time (revoking deletes the shared index and revokes
  access tokens). Your private notes are never shared — only titles,
  URLs, summaries, tags, and snippets of items you saved.

## Install

```bash
gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension
```

Then start Gemini CLI and sign in (OAuth in your browser, no API key
to paste):

```
/mcp auth driftnet
```

## Use

Ask things like:

- "Search my driftnet collection for the local-first article"
- "What did I save this week?"
- "Save this link to driftnet: https://…"

Tools provided by the hosted driftnet MCP server
(`https://driftnet-pro.vercel.app/mcp`, Streamable HTTP, OAuth 2.1
with dynamic client registration):

| Tool | What it does |
| --- | --- |
| `search_collection` | Find saved items by keyword |
| `get_item` | Read one item in full |
| `list_recent` | Your most recent saves |
| `save_link` | Save a link into your collection (write) |

## Privacy

The extension itself stores no credentials and runs no local code; it
only declares the remote MCP server and the context instructions in
`GEMINI.md`. What the server can see is exactly the AI-access index
described above. Details: <https://driftnetapp.com/privacy/>

## Links

- Website & docs: <https://driftnetapp.com/docs/>
- Open-source core: <https://github.com/KevinChu1110/driftnet>

## Languages / 多國語系

### 繁體中文 (zh-TW)

driftnet 是你在群組裡隨手存下來的連結收藏。這個擴充讓 AI 助理直接搜尋、閱讀你的收藏，不用再翻聊天紀錄。

安裝：`gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension`

需要 driftnet Lite 以上訂閱（US$1.99/月），訂閱尚未開放，App 還在開發中。AI 存取是 opt-in，預設關閉，隨時可撤銷；你的私人筆記不會上傳。

### 日本語 (ja)

driftnet は、グループチャットなどで保存したリンクのコレクションです。この拡張機能を使うと、AIアシスタントがあなたのコレクションを直接検索・閲覧できます。

インストール：`gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension`

Lite以上のdriftnetサブスクリプション（月額US$1.99）が必要です。サブスクリプションはまだ開始しておらず、アプリは開発中です。AIアクセスはオプトイン方式で初期状態はオフ、いつでも取り消せます。プライベートなメモがアップロードされることはありません。

### 한국어 (ko)

driftnet은 그룹 채팅 등에서 저장한 링크 모음입니다. 이 확장을 사용하면 AI 어시스턴트가 내 컬렉션을 직접 검색하고 읽을 수 있습니다.

설치: `gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension`

driftnet Lite 이상 구독(월 US$1.99)이 필요합니다. 구독은 아직 시작되지 않았고 앱은 개발 중입니다. AI 접근은 옵트인 방식이라 기본값은 꺼져 있으며 언제든 철회할 수 있습니다. 개인 메모는 업로드되지 않습니다.

### Español (es)

driftnet es tu colección de enlaces guardados desde chats grupales y la web. Con esta extensión, tu asistente de IA puede buscar y leer tu colección directamente.

Instalación: `gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension`

Necesitas una suscripción driftnet Lite o superior (US$1.99/mes). Las suscripciones aún no están abiertas y la app sigue en desarrollo. El acceso de la IA es opt-in, viene desactivado y puedes revocarlo cuando quieras; tus notas privadas nunca se suben.

## License

MIT
