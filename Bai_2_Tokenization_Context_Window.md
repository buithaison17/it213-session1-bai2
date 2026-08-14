# Bài 2: Tính toán — Cơ chế Tokenization & Context Window

## 1. Đáp án tổng quan

Trong bài toán này, tài liệu tiếng Việt có khoảng **8.000 từ**, tương đương khoảng **12.000 tokens**, trong khi mô hình **Qwen2.5-Coder:7B** chạy qua Ollama có **Context Window 8.192 tokens**.

Như vậy:

```text
Tokens của tài liệu ≈ 12.000
Context Window       =  8.192
--------------------------------
Vượt giới hạn        ≈  3.808 tokens
```

Do đó, nếu gửi toàn bộ tài liệu cùng prompt tóm tắt trong một request, tổng số tokens đầu vào đã vượt quá Context Window.

**Giải pháp phù hợp nhất là chia nhỏ tài liệu (Chunking) và xử lý theo kiểu MapReduce.** Ngoài ra có thể tăng Context Window của Ollama nếu phần cứng cho phép, nhưng việc tăng context không phải lúc nào cũng là lựa chọn tối ưu vì sẽ làm tăng yêu cầu RAM/VRAM và chi phí tính toán.

---

# 2. Tokenization là gì?

## 2.1. Khái niệm

**Tokenization** là quá trình chuyển văn bản đầu vào thành các đơn vị nhỏ gọi là **token** để mô hình ngôn ngữ có thể xử lý.

LLM không trực tiếp đọc văn bản theo cách con người đọc từng "từ". Thay vào đó, văn bản được tokenizer phân tách thành các token dựa trên vocabulary và thuật toán tokenization của mô hình.

Ví dụ đơn giản:

```text
"Hello world"
```

có thể được tách thành các token tương ứng với:

```text
["Hello", " world"]
```

Một từ dài hoặc từ ít phổ biến có thể tiếp tục bị chia thành nhiều token nhỏ hơn.

Sau đó token được ánh xạ thành ID:

```text
Text
  ↓
Tokenizer
  ↓
Tokens
  ↓
Token IDs
  ↓
LLM
```

---

# 3. Vì sao Tokenization của tiếng Việt có thể tốn nhiều token?

Cần lưu ý rằng **không phải mọi câu tiếng Việt đều luôn sử dụng nhiều token hơn tiếng Anh**. Số token thực tế phụ thuộc vào tokenizer, vocabulary, cách viết và nội dung cụ thể.

Tuy nhiên, với nhiều tokenizer phổ biến của LLM, tiếng Việt có thể có tỷ lệ token/word cao hơn tiếng Anh trong một số trường hợp.

## 3.1. Đặc điểm tiếng Việt

Tiếng Việt sử dụng hệ thống chữ Latin nhưng có nhiều:

- Dấu thanh.
- Dấu phụ.
- Tổ hợp ký tự Unicode.
- Từ ghép nhiều âm tiết.
- Từ kỹ thuật và tên riêng.
- Thuật ngữ tiếng Anh xen kẽ.

Ví dụ:

```text
"cấu hình"
"quản lý"
"môi trường"
"tích hợp"
```

Tokenizer không nhất thiết coi mỗi từ cách nhau bởi khoảng trắng là một token.

Một từ hoặc cụm từ có thể được chia thành nhiều subword token.

---

## 3.2. Tokenizer sử dụng subword

Các LLM hiện đại thường sử dụng các phương pháp tokenization dựa trên subword hoặc các biến thể tương tự.

Ý tưởng là:

```text
Từ phổ biến
    ↓
Có thể được biểu diễn bằng ít token

Từ hiếm / thuật ngữ / chuỗi Unicode phức tạp
    ↓
Có thể bị chia thành nhiều token
```

Ví dụ minh họa:

```text
"authentication"
        ↓
["authentication"]
```

nhưng một thuật ngữ ít phổ biến có thể bị chia nhỏ:

```text
"thuậtngữhiếmgặp"
        ↓
["thuật", "ngữ", "hiếm", "gặp"]
```

Đây chỉ là minh họa về nguyên lý; token thực tế phụ thuộc tokenizer cụ thể.

---

# 4. Vì sao điều này quan trọng?

LLM tính toán dựa trên **tokens**, không phải số lượng từ.

Do đó khi ước lượng kích thước prompt, không nên chỉ nhìn vào:

```text
8.000 words
```

mà phải quan tâm đến:

```text
≈ 12.000 tokens
```

Trong bài toán này:

```text
8.000 words
        ↓
Tokenizer
        ↓
≈ 12.000 tokens
```

Đây chính là nguyên nhân tài liệu tưởng như chỉ có 8.000 từ nhưng lại vượt giới hạn context của model.

---

# 5. Context Window là gì?

**Context Window** là tổng lượng token mà model có thể xử lý trong một lần request.

Có thể hiểu đơn giản:

```text
Context Window
=
Input tokens
+
Output tokens
+
các thành phần context khác mà runtime/model tính vào giới hạn
```

Vì vậy, không nên hiểu:

```text
8.192 tokens
```

là:

> Có thể gửi tối đa 8.192 tokens input và vẫn luôn có đủ chỗ cho output.

Nếu model cần sinh thêm output, phần output cũng cần nằm trong giới hạn context mà runtime/model hỗ trợ.

---

# 6. Phân tích bài toán cụ thể

Thông số đề bài:

```text
Tài liệu:
8.000 từ
≈ 12.000 tokens

Context Window:
8.192 tokens
```

So sánh:

```text
12.000 > 8.192
```

Phần vượt giới hạn tối thiểu:

```text
12.000 - 8.192 = 3.808 tokens
```

Tức là riêng phần tài liệu đã vượt context khoảng:

```text
3.808 tokens
```

Chưa tính:

- System prompt.
- User prompt.
- Instruction yêu cầu tóm tắt.
- Các message khác nếu có.
- Output summary cần sinh ra.

Vì vậy request thực tế còn vượt giới hạn nhiều hơn.

---

# 7. Điều gì xảy ra khi gửi toàn bộ tài liệu?

Khi chatbot gửi toàn bộ 12.000 tokens vào model có context 8.192 tokens, request có thể không được xử lý như mong muốn.

Tùy runtime, phiên bản model và cách cấu hình, có thể xảy ra các trường hợp:

1. Request bị từ chối do vượt context.
2. Runtime/model báo lỗi context length.
3. Input có thể bị truncate nếu cơ chế runtime cho phép.
4. Nếu bị cắt context, model mất một phần nội dung tài liệu.

Một lỗi điển hình về mặt ý nghĩa có thể giống:

```text
context length exceeded
```

hoặc:

```text
prompt is too long
```

Không nên phụ thuộc vào một thông báo lỗi cụ thể vì thông báo thực tế phụ thuộc phiên bản Ollama/model/runtime.

---

# 8. Hậu quả đối với chất lượng tóm tắt

Nếu toàn bộ tài liệu không thể được đưa vào context, chatbot không thể đảm bảo tóm tắt đầy đủ toàn bộ 8.000 từ.

Ví dụ tài liệu có:

```text
Chương 1 ───────┐
Chương 2        │
Chương 3        │
Chương 4        ├──> Tổng cộng ≈ 12.000 tokens
Chương 5        │
Chương 6 ───────┘
```

Nếu input bị giới hạn/cắt:

```text
Chương 1 ───────┐
Chương 2        │
Chương 3        ├──> được xử lý
Chương 4        │
----------------
Chương 5        ├──> có thể bị mất
Chương 6        ┘
```

Khi đó summary có thể:

- Bỏ sót thông tin quan trọng.
- Không phản ánh toàn bộ tài liệu.
- Mất các kết luận ở cuối tài liệu.
- Thiếu các ví dụ hoặc hướng dẫn kỹ thuật.
- Tóm tắt không cân bằng giữa các chương.

Đặc biệt, nếu phần quan trọng nằm ở cuối tài liệu nhưng bị cắt khỏi context, model sẽ không thể sử dụng phần đó để tạo summary.

---

# 9. Giải pháp 1 — Chunking + MapReduce

Đây là giải pháp **phù hợp và an toàn nhất** cho tài liệu dài.

Thay vì gửi:

```text
12.000 tokens
      ↓
Qwen 8.192 context
      ↓
OVERFLOW
```

ta chia tài liệu thành nhiều chunk nhỏ.

Ví dụ:

```text
Tài liệu 12.000 tokens
          |
          v
       Chunking
          |
    +-----+-----+-----+
    |     |     |     |
    v     v     v     v
Chunk 1 Chunk 2 Chunk 3 Chunk 4
~3k     ~3k     ~3k     ~3k
tokens  tokens  tokens  tokens
    |     |     |     |
    v     v     v     v
   Qwen  Qwen  Qwen  Qwen
    |     |     |     |
    +-----+-----+-----+
          |
          v
   Partial Summaries
          |
          v
      Reduce Step
          |
          v
    Final Summary
```

## 9.1. Bước Map

Mỗi chunk được gửi cho model độc lập.

Ví dụ:

```text
Chunk 1
   ↓
Tóm tắt chunk 1

Chunk 2
   ↓
Tóm tắt chunk 2

Chunk 3
   ↓
Tóm tắt chunk 3

Chunk 4
   ↓
Tóm tắt chunk 4
```

Mỗi request chỉ chứa một lượng token nhỏ hơn 8.192.

---

## 9.2. Bước Reduce

Sau khi có các summary nhỏ:

```text
Summary 1
Summary 2
Summary 3
Summary 4
```

chúng được đưa vào một request khác:

```text
Summary 1
+
Summary 2
+
Summary 3
+
Summary 4
        ↓
      Qwen
        ↓
Final Summary
```

Vì summary của từng chunk ngắn hơn tài liệu gốc nên tổng context của bước Reduce có thể nằm trong giới hạn model.

---

## 9.3. Nên chọn kích thước chunk bao nhiêu?

Không nên chia đúng:

```text
8.192 tokens
```

vì request còn phải chứa prompt và cần chỗ cho output.

Ví dụ có thể chọn khoảng:

```text
2.500 - 3.500 tokens/chunk
```

tùy độ dài output mong muốn và cấu hình runtime.

Ví dụ:

```text
12.000 tokens
÷ 4 chunks
≈ 3.000 tokens/chunk
```

Sau đó dành phần context còn lại cho instruction và summary output.

---

## 9.4. Ưu điểm

Chunking + MapReduce có các ưu điểm:

- Không cần tăng Context Window.
- Hoạt động tốt với tài liệu rất dài.
- Có thể xử lý tài liệu lớn hơn nhiều lần context window.
- Có thể chạy các chunk độc lập.
- Có thể parallel processing để tăng throughput.
- Phù hợp với kiến trúc local LLM.

## 9.5. Nhược điểm

- Cần nhiều lần gọi model.
- Tổng thời gian xử lý tăng.
- Cần thiết kế chiến lược chunking.
- Thông tin liên kết giữa hai chunk có thể bị mất.
- Bước Reduce cần được thiết kế tốt để tránh summary bị suy giảm qua nhiều tầng.

Có thể dùng **overlap** giữa các chunk để giảm mất ngữ cảnh:

```text
Chunk 1: [1 -------- 3000]
Chunk 2:           [2500 -------- 5500]
Chunk 3:                         [5000 -------- 8000]
```

Phần overlap giúp giữ các câu/chủ đề nằm ở ranh giới giữa hai chunk.

---

# 10. Giải pháp 2 — Tăng Context Window của Ollama

Một giải pháp khác là tăng context mà Ollama sử dụng nếu model và phần cứng cho phép.

Có thể tạo một `Modelfile`.

Ví dụ:

```text
FROM qwen2.5-coder:7b

PARAMETER num_ctx 16384
```

Sau đó tạo model:

```bash
ollama create qwen-summary -f Modelfile
```

Chạy model:

```bash
ollama run qwen-summary
```

Khi đó context được cấu hình lớn hơn:

```text
8192
  ↓
16384
```

Với 16.384 tokens, tài liệu khoảng 12.000 tokens có khả năng nằm trong context, đồng thời vẫn có thêm không gian cho prompt và output.

---

# 11. Tuy nhiên, tăng Context Window không phải lúc nào cũng tốt

Tăng:

```text
num_ctx 8192
```

thành:

```text
num_ctx 16384
```

không có nghĩa là model sẽ tự động chạy tốt hơn.

Context lớn hơn thường làm tăng yêu cầu về tài nguyên, đặc biệt là:

- RAM.
- VRAM.
- KV cache.
- Thời gian xử lý.
- Băng thông bộ nhớ.

Với máy local có tài nguyên hạn chế, việc tăng context quá lớn có thể khiến:

```text
RAM/VRAM không đủ
        ↓
Swap / giảm tốc độ
        ↓
Inference chậm
```

Vì vậy cần kiểm tra khả năng phần cứng trước khi tăng context.

---

# 12. So sánh hai giải pháp

| Tiêu chí | Chunking + MapReduce | Tăng Context Window |
|---|---|---|
| Không cần thay đổi model context | ✅ | ❌ |
| Phù hợp tài liệu rất dài | ✅ | ⚠️ |
| Dễ mở rộng lên tài liệu lớn | ✅ | ❌ |
| Số lần gọi model | Nhiều | Ít hơn |
| Yêu cầu RAM/VRAM | Thấp hơn | Cao hơn |
| Kiến trúc phức tạp | Cao hơn | Đơn giản hơn |
| Có thể xử lý > context window | ✅ | ⚠️ |
| Phù hợp local machine yếu | ✅ | ⚠️ |
| Có thể parallel processing | ✅ | Không liên quan |
| Phù hợp bài toán này | **✅ Rất phù hợp** | **✅ Có thể sử dụng** |

---

# 13. Có thể kết hợp cả hai giải pháp

Trong hệ thống thực tế, không nhất thiết phải chọn chỉ một giải pháp.

Có thể kết hợp:

```text
Tăng context vừa phải
        +
Chunking
        +
MapReduce
```

Ví dụ:

```text
Context = 16K
```

nhưng vẫn chia tài liệu:

```text
12.000 tokens
      ↓
4 chunks × ~3.000 tokens
      ↓
Map
      ↓
4 partial summaries
      ↓
Reduce
      ↓
Final summary
```

Cách này có ưu điểm là mỗi request vẫn có kích thước an toàn và hệ thống có thể mở rộng cho tài liệu lớn hơn trong tương lai.

---

# 14. Giải pháp nào nên chọn?

Đối với chatbot tóm tắt tài liệu kỹ thuật dài, **Chunking + MapReduce nên là giải pháp chính**.

Lý do:

1. Tài liệu có thể tiếp tục tăng từ 12.000 lên 30.000 hoặc 100.000 tokens.
2. Không phụ thuộc hoàn toàn vào context của một model cụ thể.
3. Không yêu cầu máy local phải có lượng RAM/VRAM rất lớn.
4. Có thể xử lý từng phần độc lập.
5. Có thể mở rộng thành pipeline xử lý tài liệu.

Tăng Context Window nên được xem là **giải pháp bổ sung** khi phần cứng đáp ứng được yêu cầu.

---

# 15. Kiến trúc đề xuất

Một pipeline phù hợp có thể là:

```text
                 Technical Document
                         |
                         v
                    Tokenization
                         |
                         v
                      Chunking
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       Chunk 1        Chunk 2        Chunk N
          |              |              |
          v              v              v
       Qwen 7B        Qwen 7B        Qwen 7B
          |              |              |
          v              v              v
      Summary 1      Summary 2      Summary N
          |              |              |
          +--------------+--------------+
                         |
                         v
                      Reduce
                         |
                         v
                  Final Summary
```

Đây là kiến trúc phù hợp với local LLM và có thể tích hợp vào backend Spring Boot.

---

# 16. Kết luận

Trong bài toán được đưa ra:

```text
Tài liệu       ≈ 12.000 tokens
Context Window =  8.192 tokens
```

Ta có:

```text
12.000 - 8.192 = 3.808 tokens
```

Do đó, **toàn bộ tài liệu không thể được đưa trực tiếp vào một context 8.192 tokens mà vẫn đảm bảo đủ không gian cho prompt và output**.

Nguyên nhân cốt lõi là:

> **LLM xử lý token chứ không xử lý trực tiếp số lượng từ. Context Window giới hạn tổng lượng token mà model có thể xử lý trong một lần request.**

Hai giải pháp chính:

### Giải pháp 1 — Chunking + MapReduce

```text
Document
   ↓
Chunks
   ↓
Individual summaries
   ↓
Reduce
   ↓
Final summary
```

**Đây là giải pháp được khuyến nghị cho tài liệu dài.**

### Giải pháp 2 — Tăng Context Window

Ví dụ:

```text
FROM qwen2.5-coder:7b
PARAMETER num_ctx 16384
```

Giải pháp này có thể giúp chứa tài liệu 12.000 tokens trong một context lớn hơn, nhưng phải cân nhắc RAM/VRAM và hiệu năng inference.

## Đáp án cuối cùng

**Nên ưu tiên Chunking + MapReduce để xử lý tài liệu dài; có thể kết hợp tăng Context Window nếu phần cứng đáp ứng.**

```text
Tokenization
     ↓
12.000 tokens
     ↓
Context 8.192 tokens
     ↓
     ❌ Overflow
     ↓
Chunking + MapReduce
     ↓
     ✅ Hoàn thành tóm tắt
```

**=> Bài toán được giải quyết mà không phụ thuộc vào việc nhồi toàn bộ tài liệu vào một Context Window duy nhất.**
