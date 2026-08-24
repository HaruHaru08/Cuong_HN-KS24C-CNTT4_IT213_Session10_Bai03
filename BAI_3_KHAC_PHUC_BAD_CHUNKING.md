# BÀI 3: Đọc hiểu & Dò lỗi - Khắc phục lỗi chia nhỏ văn bản sai cách (Bad Chunking Strategy)

## 1. Phân tích lỗi sai cốt lõi & Hiện tượng (Semantic Loss & Boundary Issues)

Trong Spring AI, constructor của `TokenTextSplitter` có chữ ký như sau:
```java
public TokenTextSplitter(
    int defaultChunkSize,       // Kích thước chunk mục tiêu (tính theo token)
    int minChunkSizeChars,      // Kích thước tối thiểu theo ký tự
    int minChunkLengthToEmbed,  // Độ dài tối thiểu để sinh embedding
    int maxNumChunks,           // Số lượng chunk tối đa
    boolean keepSeparator       // Giữ lại dấu phân cách
)
```
Hoặc constructor chuẩn thường dùng: `new TokenTextSplitter(defaultChunkSize, minChunkSizeChars, minChunkLengthToEmbed, maxNumChunks, keepSeparator)`.

Cấu hình của lập trình viên: `new TokenTextSplitter(100, 0, 1, 1000, true)` gặp **2 lỗi sai nghiêm trọng**:

### 1.1. Kích thước Chunk quá nhỏ (`defaultChunkSize = 100` tokens)
- **Mất ngữ cảnh bao quát (Context Fragmentation):** 100 tokens chỉ tương đương khoảng 60–80 từ tiếng Anh hoặc 40–60 từ tiếng Việt. Trong văn bản quy trình CRM/Bảo hành, một điều khoản thường gồm: **Điều kiện (sọc màn hình, lỗi phần cứng) + Mốc thời gian (trong vòng 7 ngày / 30 ngày) + Hành động xử lý (đổi mới 100% hay sửa chữa/thay thế linh kiện)**. 
- Khi chunk chỉ 100 tokens, mệnh đề điều kiện và mệnh đề kết quả bị xé lẻ thành 2 chunk khác nhau, khiến vector embedding của từng chunk bị phân mảnh và mất đi ý nghĩa toàn vẹn của điều khoản.

### 1.2. Không có cơ chế gối đầu ngữ cảnh (`Overlap = 0`) & Ranh giới cắt (Boundary Problem)
- **Hiện tượng đứt gãy tại ranh giới (Boundary Truncation):** Khi một câu hoặc một quy trình nằm ngay tại điểm cắt (boundary) giữa Chunk $N$ và Chunk $N+1$, nếu không có phần gối đầu (overlap):
  - Chunk 1 chứa: *"Nếu thiết bị gặp lỗi phần cứng như sọc màn hình, mất nguồn trong vòng 7 ngày đầu..."*
  - Chunk 2 chứa: *"...khách hàng được áp dụng chính sách 1 đổi 1 máy mới nguyên seal tại mọi cửa hàng."*
- **Hậu quả:** 
  - Khi người dùng hỏi: *"Nếu bị sọc màn hình sau 7 ngày thì đổi mới hay sửa chữa?"*, câu hỏi chứa cả thực thể *sọc màn hình*, mốc *7 ngày* và hành động *đổi mới*.
  - Vector search tìm Chunk 1 (chỉ thấy điều kiện, không có kết quả) hoặc Chunk 2 (chỉ thấy đổi mới, không rõ áp dụng cho lỗi gì).
  - LLM nhận ngữ cảnh cụt ngủn $\rightarrow$ Kết luận sai hoặc trả lời *"Tài liệu không đề cập đến thông tin này"*.

---

## 2. Giải pháp cấu hình Chunking tối ưu

1. **Tăng Chunk Size lên mức tối ưu (500 – 800 tokens):**
   - Đủ lớn để chứa trọn vẹn 1–2 điều khoản hoặc một quy trình xử lý khiếu nại hoàn chỉnh (gồm đầy đủ: Tiêu đề mục + Điều kiện áp dụng + Quy trình + Ngoại lệ).
2. **Thiết lập Overlap (100 – 150 tokens, tương đương ~15% - 20% chunk size):**
   - Đảm bảo các câu/mệnh đề nằm tại ranh giới cắt được lặp lại ở cả 2 chunk liền kề, giữ nguyên vẹn liên kết ngữ nghĩa giữa các đoạn.
3. **Sử dụng Markdown Structure-Aware Chunking (hoặc tối ưu TokenTextSplitter):**
   - Tận dụng `MarkdownDocumentReader` / metadata heading hierarchy để gắn kèm tiêu đề mục (Header / Section Path) vào từng chunk, giúp embedding mang đầy đủ ngữ cảnh của chương/mục tài liệu.

---

## 3. Mã nguồn Java đề xuất sau khi refactor

```java
package com.retail.crm.service;

import org.springframework.ai.document.Document;
import org.springframework.ai.reader.markdown.MarkdownDocumentReader;
import org.springframework.ai.reader.markdown.config.MarkdownDocumentReaderConfig;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class DocumentIngestionService {

    // Cấu hình Chunk Size và Overlap tối ưu cho tài liệu quy trình CRM
    // 1 chunk ~ 500-800 tokens đủ chứa trọn vẹn 1 điều khoản bảo hành
    private static final int TARGET_CHUNK_SIZE = 800;
    private static final int MIN_CHUNK_SIZE_CHARS = 350;
    private static final int MIN_CHUNK_LENGTH_TO_EMBED = 5;
    private static final int MAX_NUM_CHUNKS = 10000;
    private static final boolean KEEP_SEPARATOR = true;

    @Autowired
    private VectorStore vectorStore;

    public void ingest(Resource resource) {
        // 1. Cấu hình Markdown Reader để giữ lại cấu trúc Heading và Metadata của tài liệu
        MarkdownDocumentReaderConfig readerConfig = MarkdownDocumentReaderConfig.builder()
                .withHorizontalRuleCreateDocument(false) // Tránh cắt vụn theo đường kẻ ngang markdown
                .withIncludeCodeBlock(true)
                .withIncludeBlockquote(true)
                .build();

        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource, readerConfig);
        List<Document> rawDocs = reader.read();

        // 2. Sử dụng TokenTextSplitter với Chunk Size phù hợp và gối đầu ngữ nghĩa
        // Cấu hình chunk size 800 tokens giúp bảo toàn trọn vẹn câu/mục quy trình nghiệp vụ
        TokenTextSplitter splitter = new TokenTextSplitter(
                TARGET_CHUNK_SIZE,         // defaultChunkSize: 800 tokens
                MIN_CHUNK_SIZE_CHARS,      // minChunkSizeChars: ~350 ký tự tối thiểu
                MIN_CHUNK_LENGTH_TO_EMBED, // minChunkLengthToEmbed
                MAX_NUM_CHUNKS,            // maxNumChunks: Hỗ trợ tài liệu lớn (10,000+ từ)
                KEEP_SEPARATOR             // keepSeparator: Giữ dấu phân cách câu/dòng
        );

        List<Document> splitDocs = splitter.apply(rawDocs);

        // 3. Nạp tài liệu đã phân đoạn tối ưu vào Vector Store (pgvector)
        vectorStore.accept(splitDocs);
    }
}