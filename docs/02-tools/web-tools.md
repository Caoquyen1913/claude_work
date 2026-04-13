[← Docs](../README.md) / [Tools](./README.md)

# 🌐 Web Tools — WebFetch · WebSearch

Hai tool để Claude lấy thông tin từ internet.

## WebFetch

Fetch nội dung 1 URL, convert HTML → markdown, rồi xử lý với prompt nhỏ.

### Schema
```
WebFetch(url, prompt)
```

### Đặc điểm
- URL tự auto-upgrade `http` → `https`.
- Kết quả được **tóm tắt** nếu quá dài.
- Có **15-phút cache** cho cùng URL.
- **KHÔNG dùng được với URL yêu cầu auth** (Google Docs, Confluence, Jira, GitHub private…). Với các service đó, dùng MCP tương ứng.
- Với URL GitHub public, ưu tiên `gh` CLI qua Bash (`gh pr view`, `gh issue view`).

### Ví dụ

```python
WebFetch(
  url="https://docs.claude.com/en/docs/claude-code/hooks",
  prompt="Liệt kê tất cả hook events và schema của từng cái"
)
```

```python
WebFetch(
  url="https://react.dev/reference/react/useEffect",
  prompt="Có gì thay đổi về useEffect trong React 19?"
)
```

### Redirect
Khi URL redirect sang host khác, tool báo lại và cho URL mới — bạn phải gọi WebFetch lần 2 với URL redirect.

---

## WebSearch

Search web và trả về kết quả kèm snippet.

### Schema
```
WebSearch(
  query,
  allowed_domains?,   # whitelist
  blocked_domains?    # blacklist
)
```

### Đặc điểm
- **Chỉ available ở Mỹ** (vùng IP).
- Query **phải dùng năm hiện tại** khi tìm thông tin mới.
- Trả về markdown links — **bắt buộc** Claude cite lại nguồn.
- Domain filter giúp limit kết quả đến nguồn tin cậy.

### Ví dụ

```python
WebSearch(query="Claude Code changelog April 2026")

WebSearch(
  query="React 19 server components",
  allowed_domains=["react.dev", "nextjs.org"]
)

WebSearch(
  query="Python asyncio patterns",
  blocked_domains=["w3schools.com", "geeksforgeeks.org"]
)
```

### Khi nào dùng?

| Cần | Tool |
|---|---|
| Thông tin mới sau knowledge cutoff | **WebSearch** |
| Nội dung cụ thể của 1 trang | **WebFetch** |
| Search rồi đọc sâu 2-3 link | **WebSearch** → **WebFetch** |
| API/service có auth | **MCP** tương ứng (ví dụ Atlassian, Notion) |

## Workflow điển hình

```
1. WebSearch(query="Anthropic Claude 4.6 release notes 2026")
   → list links

2. WebFetch(
     url="https://docs.claude.com/en/release-notes/claude-code",
     prompt="Tóm tắt các thay đổi lớn nhất 2026"
   )

3. (optional) Fetch thêm 1-2 nguồn để cross-check
```

## Lưu ý về citation

Khi dùng WebSearch, Claude **bắt buộc** phải thêm section "Sources" ở cuối response, list các URL đã dùng dưới dạng markdown link. Đây là quy ước built-in.

## Giới hạn

- **Không fetch** được trang cần JavaScript render nặng (SPA) — markdown sẽ thiếu nội dung. Dùng **Playwright MCP** cho trường hợp này.
- **Không fetch** được file nhị phân (PDF/video) — dùng Read nếu đã tải về local.
- WebSearch không control được ranking — kết quả có thể noisy.

## Kết hợp MCP web tools

Nếu cần web scraping mạnh, xem xét các MCP server:

| MCP | Dùng cho |
|---|---|
| **Firecrawl** | Crawl nhiều trang, render JS |
| **Playwright** | Browser automation, form interaction |
| **Exa** | Semantic web search |
| **Context7** | Tra cứu tài liệu thư viện (các version chính xác) |

Xem [mcp-tools.md](./mcp-tools.md).

---
**Tiếp theo:** [Task tools →](./task-tools.md)
