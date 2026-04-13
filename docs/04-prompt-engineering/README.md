[← Docs](../README.md)

# ✍️ 04. Prompt Engineering

**Prompt engineering** là nghệ thuật và khoa học viết input để mô hình ngôn ngữ (LLM) cho ra output mong muốn. Đó là lớp giao tiếp cơ bản nhất với Claude — trước khi bàn đến context, tool, agent loop.

## Vì sao vẫn quan trọng?

Nhiều người nghĩ "model càng xịn càng đỡ cần prompt engineering". Sự thật ngược lại: **model xịn càng phản ứng mạnh với prompt tốt**. Một prompt được cấu trúc rõ ràng, có ví dụ, có ràng buộc, có thể thay đổi chất lượng output hàng chục phần trăm.

Anthropic đặc biệt khuyến khích prompt engineering cho Claude vì Claude được huấn luyện để follow instruction cấu trúc (XML tags, headings) rất sát.

## Prompt engineering vs Context engineering

Quan điểm của Anthropic (2025):

> **Prompt engineering** là "viết câu hỏi/instruction đúng".  
> **Context engineering** là "sắp xếp toàn bộ thông tin trong context window cho model thấy được đúng thứ".  
> Context engineering là thế hệ tiếp theo của prompt engineering, không phải thay thế.

Xem [05-context-engineering](../05-context-engineering/README.md).

## Mục lục

| File | Mô tả |
|---|---|
| [nguyen-tac-co-ban.md](./nguyen-tac-co-ban.md) | 10 nguyên tắc cốt lõi |
| [ky-thuat-nang-cao.md](./ky-thuat-nang-cao.md) | CoT, few-shot, prefill, structured output |
| [xml-tags-anthropic.md](./xml-tags-anthropic.md) | XML tags — phong cách Claude |
| [system-prompts.md](./system-prompts.md) | Viết system prompt hiệu quả |
| [prompt-cho-agents.md](./prompt-cho-agents.md) | Prompt cho agentic workflow |
| [anti-patterns.md](./anti-patterns.md) | Sai lầm phổ biến, jailbreaks |

## 3 câu hỏi tự kiểm tra cho mọi prompt

1. **Rõ ràng**: một người mới đọc prompt có hiểu không?
2. **Đủ context**: model có cần biết gì mà không được cung cấp?
3. **Output rõ**: bạn có chỉ rõ format, độ dài, ngôn ngữ?

Nếu có câu nào "không", prompt còn cải tiến được.

---
**Bắt đầu:** [Nguyên tắc cơ bản →](./nguyen-tac-co-ban.md)
