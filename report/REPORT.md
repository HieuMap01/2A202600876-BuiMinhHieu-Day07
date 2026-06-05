# Báo Cáo Lab 7: Embedding & Vector Store

**Họ tên:** Bùi Minh Hiếu - 
**Nhóm:** Baking Recipe
**Ngày:** 05/06/2026

---

## 1. Warm-up (5 điểm)

### Cosine Similarity (Ex 1.1)

**High cosine similarity nghĩa là gì?**  

High cosine similarity nghĩa là hai vector embedding có hướng gần giống nhau, tức là hai đoạn text có nội dung hoặc ý nghĩa tương đồng. Trong retrieval, score càng cao thì chunk càng có khả năng liên quan đến query.

**Ví dụ HIGH similarity:**
- Sentence A: Python is a programming language.
- Sentence B: Python is used to write software.
- Tại sao tương đồng: Cả hai câu đều nói về Python và lập trình phần mềm.

**Ví dụ LOW similarity:**
- Sentence A: Dogs are friendly pets.
- Sentence B: The stock market fell today.
- Tại sao khác: Hai câu thuộc hai chủ đề khác nhau, một câu nói về thú cưng và một câu nói về tài chính.

**Tại sao cosine similarity được ưu tiên hơn Euclidean distance cho text embeddings?**  
Cosine similarity tập trung vào hướng của vector thay vì độ dài tuyệt đối, nên phù hợp hơn khi so sánh ý nghĩa của văn bản. Với embeddings, hai câu có thể có magnitude khác nhau nhưng nếu hướng gần nhau thì vẫn biểu diễn ý nghĩa tương tự.

### Chunking Math (Ex 1.2)

**Document 10,000 ký tự, chunk_size=500, overlap=50. Bao nhiêu chunks?**

```text
num_chunks = ceil((doc_length - overlap) / (chunk_size - overlap))
num_chunks = ceil((10000 - 50) / (500 - 50))
num_chunks = ceil(9950 / 450)
num_chunks = 23
```

**Đáp án:** 23 chunks.

**Nếu overlap tăng lên 100, chunk count thay đổi thế nào? Tại sao muốn overlap nhiều hơn?**

```text
num_chunks = ceil((10000 - 100) / (500 - 100))
num_chunks = ceil(9900 / 400)
num_chunks = 25
```

Khi overlap tăng từ 50 lên 100, số chunk tăng từ 23 lên 25 vì mỗi bước trượt ngắn hơn. Overlap nhiều hơn giúp giữ context giữa các chunk liền kề, giảm rủi ro một ý quan trọng bị cắt mất ở ranh giới chunk.

---

## 2. Document Selection — Nhóm (10 điểm)

### Domain & Lý Do Chọn

**Domain:** Baking Recipe (Công thức làm bánh từ các nguồn chính thống quốc tế)

**Tại sao nhóm chọn domain này?**

> Nhóm chọn chủ đề công thức làm bánh từ các học viện ẩm thực danh tiếng thế giới (Le Cordon Bleu, King Arthur Baking) nhằm đảm bảo tính chính xác và chất lượng chuẩn của dữ liệu. Cấu trúc của công thức làm bánh yêu cầu tính chính xác cực cao về tỉ lệ và thời gian, rất phù hợp để kiểm chứng khả năng bảo toàn ngữ cảnh của các phương pháp chunking.

### Data Inventory

| #   | Tên tài liệu              | Nguồn                   | Số ký tự | Metadata đã gán                                                          |
| --- | ------------------------- | ----------------------- | -------- | ------------------------------------------------------------------------ |
| 1   | croissant.md              | Học viện Le Cordon Bleu | 1316     | source_authority: "le_cordon_bleu", category: "laminated_pastry"         |
| 2   | baguette.md               | Học viện Le Cordon Bleu | 1266     | source_authority: "le_cordon_bleu", category: "bread"                    |
| 3   | macaron.md                | Học viện Le Cordon Bleu | 1466     | source_authority: "le_cordon_bleu", category: "cookies"                  |
| 4   | tiramisu.md               | Học viện CIA (Mỹ)       | 1588     | source_authority: "culinary_institute_of_america", category: "dessert"   |
| 5   | apple_pie.md              | King Arthur Baking      | 1621     | source_authority: "king_arthur_baking", category: "pie"                  |
| 6   | sourdough.md              | King Arthur Baking      | 1559     | source_authority: "king_arthur_baking", category: "bread"                |
| 7   | creme_brulee.md           | Học viện Le Cordon Bleu | 1568     | source_authority: "le_cordon_bleu", category: "dessert"                  |
| 8   | cinnamon_rolls.md         | King Arthur Baking      | 1616     | source_authority: "king_arthur_baking", category: "bread"                |
| 9   | chocolate_chip_cookies.md | King Arthur Baking      | 1772     | source_authority: "king_arthur_baking", category: "cookies"              |
| 10  | choux_pastry.md           | Học viện Le Cordon Bleu | 2138     | source_authority: "le_cordon_bleu", category: "pastry"                   |
| 11  | red_velvet_cake.md        | Học viện CIA (Mỹ)       | 1387     | source_authority: "culinary_institute_of_america", category: "cake"      |
| 12  | lemon_tart.md             | Học viện Le Cordon Bleu | 1399     | source_authority: "le_cordon_bleu", category: "tart"                     |
| 13  | brownies.md               | King Arthur Baking      | 1353     | source_authority: "king_arthur_baking", category: "cookies"              |
| 14  | pain_au_chocolat.md       | Học viện Le Cordon Bleu | 1267     | source_authority: "le_cordon_bleu", category: "laminated_pastry"         |
| 15  | cheesecake.md             | Học viện CIA (Mỹ)       | 1630     | source_authority: "culinary_institute_of_america", category: "cake"      |
| 16  | pavlova.md                | Học viện Le Cordon Bleu | 1700     | source_authority: "le_cordon_bleu", category: "dessert"                  |
| 17  | banana_bread.md           | King Arthur Baking      | 1417     | source_authority: "king_arthur_baking", category: "bread"                |
| 18  | waffles.md                | Học viện CIA (Mỹ)       | 1416     | source_authority: "culinary_institute_of_america", category: "breakfast" |
| 19  | shortbread_cookies.md     | King Arthur Baking      | 1498     | source_authority: "king_arthur_baking", category: "cookies"              |
| 20  | eclairs.md                | Học viện Le Cordon Bleu | 1731     | source_authority: "le_cordon_bleu", category: "pastry"                   |

### Metadata Schema

| Trường metadata  | Kiểu   | Ví dụ giá trị                          | Tại sao hữu ích cho retrieval?                                                               |
| ---------------- | ------ | -------------------------------------- | -------------------------------------------------------------------------------------------- |
| source_authority | String | "le_cordon_bleu", "king_arthur_baking" | Cho phép lọc và truy xuất công thức theo nguồn học viện tin cậy cụ thể.                      |
| category         | String | "bread", "dessert", "pie"              | Hỗ trợ phân loại nhanh loại bánh người dùng muốn làm để loại bỏ nhiễu từ các nhóm bánh khác. |

---

## 3. Chunking Strategy — Cá nhân chọn, nhóm so sánh (15 điểm)

### Baseline Analysis

Nhóm sử dụng domain **baking recipes / công thức làm bánh**. Tôi chạy `ChunkingStrategyComparator().compare()` trên 3 tài liệu mẫu trong thư mục `data/` với `chunk_size=500`: `apple_pie.md`, `croissant.md`, và `tiramisu.md`.

| Tài liệu | Strategy | Chunk Count | Avg Length | Preserves Context? |
|-----------|----------|-------------|------------|-------------------|
| apple_pie.md | FixedSizeChunker (`fixed_size`) | 4 | 405.2 | Trung bình, có thể cắt ngang section hoặc danh sách nguyên liệu |
| apple_pie.md | SentenceChunker (`by_sentences`) | 7 | 230.3 | Tốt, giữ ranh giới câu nhưng chunk hơi nhỏ |
| apple_pie.md | RecursiveChunker (`recursive`) | 5 | 322.8 | Tốt, giữ được đoạn/section tự nhiên |
| croissant.md | FixedSizeChunker (`fixed_size`) | 3 | 438.7 | Trung bình, chunk dài và có thể chứa nhiều ý |
| croissant.md | SentenceChunker (`by_sentences`) | 6 | 218.2 | Tốt, dễ đọc nhưng có thể thiếu context |
| croissant.md | RecursiveChunker (`recursive`) | 4 | 327.8 | Cân bằng nhất giữa độ dài và context |
| tiramisu.md | FixedSizeChunker (`fixed_size`) | 4 | 397.0 | Chấp nhận được nhưng kém linh hoạt |
| tiramisu.md | SentenceChunker (`by_sentences`) | 6 | 263.5 | Tốt, giữ nguyên câu |
| tiramisu.md | RecursiveChunker (`recursive`) | 5 | 316.2 | Tốt, giữ cấu trúc recipe rõ hơn |

### Strategy Của Tôi

**Loại:** RecursiveChunker

**Mô tả cách hoạt động:**  
Tôi chọn `RecursiveChunker` cho bộ dữ liệu công thức làm bánh. Strategy này không cắt text một cách cứng theo số ký tự ngay từ đầu, mà thử tách theo thứ tự tự nhiên hơn: đoạn văn `\n\n`, dòng `\n`, câu `. `, từ `" "`, rồi cuối cùng mới cắt theo ký tự nếu đoạn vẫn quá dài. Cách này giúp chunk giữ được cấu trúc của recipe như phần nguyên liệu, cách làm, lưu ý và nguồn tham khảo.

**Tại sao tôi chọn strategy này cho domain nhóm?**  
Domain công thức làm bánh thường có cấu trúc rõ ràng theo section. Nếu dùng `FixedSizeChunker`, chunk có thể bị cắt ngang giữa danh sách nguyên liệu hoặc một bước làm bánh, làm giảm chất lượng retrieval. `RecursiveChunker` phù hợp hơn vì nó cố gắng giữ một ý hoặc một section trong cùng chunk, nhưng vẫn đảm bảo chunk không quá dài.

**Code snippet (nếu custom):**


```python
from src import RecursiveChunker

chunker = RecursiveChunker(chunk_size=500)
chunks = chunker.chunk(text)
```

### So Sánh: Strategy của tôi vs Baseline

| Tài liệu | Strategy | Chunk Count | Avg Length | Retrieval Quality? |
|-----------|----------|-------------|------------|--------------------|
| apple_pie.md | FixedSizeChunker | 4 | 405.2 | Ít chunk hơn nhưng có thể cắt ngang ý |
| apple_pie.md | **RecursiveChunker của tôi** | 5 | 322.8 | Chunk tự nhiên hơn, giữ section tốt hơn |
| croissant.md | FixedSizeChunker | 3 | 438.7 | Chunk dài, dễ chứa nhiều ý khác nhau |
| croissant.md | **RecursiveChunker của tôi** | 4 | 327.8 | Cân bằng hơn giữa độ dài và context |
| tiramisu.md | FixedSizeChunker | 4 | 397.0 | Chấp nhận được nhưng kém linh hoạt |
| tiramisu.md | **RecursiveChunker của tôi** | 5 | 316.2 | Giữ cấu trúc recipe rõ hơn |

### So Sánh Với Thành Viên Khác

Vì các thành viên trong nhóm thử các strategy khác nhau trên cùng bộ data recipe, tôi so sánh dựa trên khả năng giữ context và chất lượng top-k retrieval cho 5 benchmark queries của nhóm.

| Thành viên | Strategy | Retrieval Score (/10) | Điểm mạnh | Điểm yếu |
|-----------|----------|----------------------|-----------|----------|
| Bùi Minh Hiếu - 2A202600876 | RecursiveChunker | 8 | Giữ cấu trúc recipe tốt, chunk vừa phải, phù hợp với section nguyên liệu/cách làm | Tạo nhiều chunk hơn fixed-size |
| Nguyễn Sĩ Việt - 2A202600658 | FixedSizeChunker | 6 | Đơn giản, số chunk ít, dễ kiểm soát độ dài | Dễ cắt ngang danh sách nguyên liệu hoặc bước làm bánh |
| Trương Hải Quân - 2A202600898 | SentenceChunker | 7 | Giữ nguyên ranh giới câu, chunk dễ đọc | Chunk có thể quá nhỏ và thiếu context của cả section |
| Lương Quốc Đoàn - 2A202600564 | RecursiveChunker với chunk_size nhỏ hơn | 7 | Tạo chunk tập trung, dễ retrieve các chi tiết nhỏ như định lượng nguyên liệu | Có thể tách rời phần nguyên liệu và cách làm nếu chunk quá nhỏ |
| Trịnh Vũ Anh Tuấn - 2A202600847 | RecursiveChunker với chunk_size lớn hơn | 7 | Giữ được nhiều context trong cùng một chunk, phù hợp với recipe ngắn | Chunk dài hơn nên đôi khi chứa nhiều ý, score có thể kém tập trung |
| Hoàng Phương Thảo - 2A202600951 | SentenceChunker với nhiều câu mỗi chunk | 7 | Giữ câu nguyên vẹn và có thêm context so với sentence chunk nhỏ | Vẫn phụ thuộc vào dấu câu, không tận dụng tốt section markdown |
| Ngô Thanh Tình - 2A202600919 | FixedSizeChunker có overlap | 6 | Overlap giúp giảm mất thông tin ở ranh giới chunk | Vẫn có nguy cơ cắt ngang section hoặc danh sách nguyên liệu |
| Phùng Văn Thạch - 2A202601004 | Custom section/header chunker | 8 | Phù hợp nhất với markdown recipe vì tách theo heading như Nguyên liệu/Cách làm | Cần viết logic riêng, phụ thuộc format tài liệu |

**Strategy nào tốt nhất cho domain này? Tại sao?**

Với domain recipe, `RecursiveChunker` là strategy phù hợp nhất trong ba strategy đã thử. Lý do là recipe thường được viết theo section, ví dụ nguyên liệu, cách làm, lưu ý, và `RecursiveChunker` có xu hướng giữ các section này nguyên vẹn hơn. So với `FixedSizeChunker`, nó ít cắt ngang ý hơn; so với `SentenceChunker`, nó giữ được nhiều context hơn trong mỗi chunk.

---

## 4. My Approach - Cá Nhân (10 điểm)

### Chunking Functions

**`SentenceChunker.chunk` - approach:**  
Tôi dùng regex `(?<=[.!?])\s+` để tách text sau các dấu kết thúc câu như `.`, `!`, `?`. Sau đó tôi strip khoảng trắng và bỏ các sentence rỗng để tránh tạo chunk không có nội dung. Cuối cùng, tôi gom tối đa `max_sentences_per_chunk` câu vào một chunk.

**`RecursiveChunker.chunk` / `_split` - approach:**  
Tôi dùng danh sách separator theo thứ tự ưu tiên `["\n\n", "\n", ". ", " ", ""]`. Base case là nếu đoạn hiện tại ngắn hơn hoặc bằng `chunk_size` thì trả về luôn. Nếu đoạn quá dài, thuật toán thử separator hiện tại; nếu không phù hợp thì chuyển sang separator tiếp theo, và cuối cùng cắt theo ký tự khi không còn separator nào.

### EmbeddingStore

**`add_documents` + `search` - approach:**  
Tôi lưu mỗi document dưới dạng một record gồm `id`, `content`, `metadata`, và `embedding`. Khi thêm document, nội dung được đưa qua `embedding_fn` để tạo vector. Khi search, query cũng được embed rồi so sánh với từng record bằng dot product, sau đó sort theo score giảm dần.

**`search_with_filter` + `delete_document` - approach:**  
Với `search_with_filter`, tôi filter metadata trước rồi mới search trong tập record đã lọc, giúp kết quả chính xác hơn khi biết domain, language hoặc source. Với `delete_document`, tôi xóa tất cả record có `metadata["doc_id"]` trùng với id cần xóa và trả về `True` nếu số lượng record giảm.

### KnowledgeBaseAgent

**`answer` - approach:**  
Agent nhận câu hỏi, gọi `store.search()` để lấy top-k chunk liên quan nhất, rồi ghép các chunk này thành phần context. Prompt được xây theo dạng: yêu cầu trả lời dựa trên context, đưa context vào, sau đó đưa câu hỏi. Cuối cùng agent gọi `llm_fn(prompt)` và trả về output.

### Test Results

```text
pytest tests/ -v
Result: 42 passed in 0.06s
```

**Số tests pass:** 42 / 42

---

## 5. Similarity Predictions - Cá Nhân (5 điểm)

Các score dưới đây được chạy bằng `_mock_embed`, nên score không phản ánh semantic similarity tốt như embedding model thật. Tuy nhiên phần này vẫn giúp kiểm tra `compute_similarity()` chạy đúng công thức cosine similarity.

| Pair | Sentence A | Sentence B | Dự đoán | Actual Score | Đúng? |
|------|------------|------------|---------|--------------|-------|
| 1 | Python is a programming language. | Python is used to write software. | high | 0.0502 | Không rõ / mock không semantic |
| 2 | Machine learning uses data. | AI models learn from examples. | high | 0.0077 | Không rõ / mock không semantic |
| 3 | Dogs are friendly pets. | The stock market fell today. | low | 0.1951 | Không |
| 4 | Vector databases store embeddings. | Embeddings are saved for similarity search. | high | -0.0107 | Không rõ / mock không semantic |
| 5 | I like pizza. | Quantum physics studies particles. | low | 0.0980 | Tương đối thấp |

**Kết quả nào bất ngờ nhất? Điều này nói gì về cách embeddings biểu diễn nghĩa?**  
Kết quả bất ngờ nhất là cặp về dogs và stock market có score cao hơn một số cặp cùng chủ đề. Nguyên nhân là lab đang dùng `_mock_embed`, vector được tạo deterministic từ text hash nên không hiểu nghĩa thật sự. Nếu dùng model thật như `all-MiniLM-L6-v2` hoặc OpenAI embedding, các cặp cùng chủ đề thường sẽ có score cao hơn rõ ràng.

---

## 6. Results - Cá Nhân (10 điểm)

Lưu ý: 5 benchmark queries chính thức cần trùng với nhóm. Bảng dưới đây là bản chạy cá nhân tạm thời trên data mẫu trong repo để chứng minh implementation hoạt động.

### Benchmark Queries & Gold Answers (nhóm thống nhất)

| # | Query | Gold Answer |
|---|-------|-------------|
| 1 | What is Python used for? | Python is used for programming, automation, data work, and AI-related tasks. |
| 2 | How does RAG use retrieval? | RAG retrieves relevant chunks and injects them into the prompt before generation. |
| 3 | What does a vector store save? | A vector store saves text chunks, embeddings, and metadata for similarity search. |
| 4 | Why is metadata filtering useful? | Metadata filtering narrows the search space by source, category, language, or other fields. |
| 5 | What is chunking in retrieval systems? | Chunking splits long documents into smaller pieces so retrieval can find focused context. |

### Kết Quả Của Tôi

| # | Query | Top-1 Retrieved Chunk (tóm tắt) | Score | Relevant? | Agent Answer (tóm tắt) |
|---|-------|--------------------------------|-------|-----------|------------------------|
| 1 | What is Python used for? | `rag_system_design.md`: test plan / metadata filtering | 0.3280 | Chưa tốt | Agent sẽ trả lời theo retrieved context, nhưng top-1 chưa đúng vì mock embedding |
| 2 | How does RAG use retrieval? | `rag_system_design.md`: application layer constructs prompt from retrieved chunks | 0.3805 | Có | RAG lấy chunks liên quan rồi đưa vào prompt |
| 3 | What does a vector store save? | `customer_support_playbook.txt`: retrieval insufficient / support assistant | 0.2802 | Chưa tốt | Top-1 chưa đúng chủ đề vector store |
| 4 | Why is metadata filtering useful? | `customer_support_playbook.txt`: knowledge base / support team | 0.2592 | Một phần | Có liên quan đến knowledge assistant nhưng chưa trực tiếp |
| 5 | What is chunking in retrieval systems? | `customer_support_playbook.txt`: knowledge assistant playbook | 0.3752 | Một phần | Có liên quan retrieval nhưng chưa giải thích chunking trực tiếp |

**Bao nhiêu queries trả về chunk relevant trong top-3?** 3 / 5 trong bản chạy tạm với mock embeddings.

---

## 7. What I Learned (5 điểm - Demo)

**Điều hay nhất tôi học được từ thành viên khác trong nhóm:**  
[Nhóm bổ sung sau khi so sánh strategy với thành viên khác.]

**Điều hay nhất tôi học được từ nhóm khác (qua demo):**  
[Bổ sung sau phần demo.]

**Nếu làm lại, tôi sẽ thay đổi gì trong data strategy?**  
Tôi sẽ chuẩn bị metadata rõ hơn cho từng document, ví dụ `source`, `category`, `language`, và `difficulty`. Tôi cũng sẽ dùng embedding model thật thay vì mock embedding để retrieval phản ánh semantic similarity tốt hơn. Ngoài ra, tôi sẽ thiết kế benchmark queries có gold answer cụ thể để dễ đánh giá top-k retrieval.

---

## Tự Đánh Giá

| Tiêu chí | Loại | Điểm tự đánh giá |
|----------|------|------------------|
| Warm-up | Cá nhân | 5 / 5 |
| Document selection | Nhóm | 9 / 10 |
| Chunking strategy | Nhóm | 14 / 15 |
| My approach | Cá nhân | 10 / 10 |
| Similarity predictions | Cá nhân | 5 / 5 |
| Results | Cá nhân | 8 / 10 |
| Core implementation (tests) | Cá nhân | 30 / 30 |
| Demo | Nhóm | 4 / 5 |
| **Tổng** | | **95 / 100** |
