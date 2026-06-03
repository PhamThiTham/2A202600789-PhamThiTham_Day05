## 1. Chọn một sản phẩm để dùng thử

| Sản phẩm | AI feature | Cách truy cập |
|---|---|---|
| V-App — V-AI | Trợ lý voice/text, gợi ý theo ngữ cảnh | App V-App |

## 2. Dùng thử: promise vs reality

- Product hứa: trả lời các câu hỏi xung quanh hệ sinh thái công nghệ của Vingroup.
- User người dùng V-app được hứa sẽ được giúp.
- Mình kỳ vọng AI làm được task: trả lời câu hỏi về hệ sinh thái công nghệ của Vingroup.
- Khi dùng thật, điểm gãy xuất hiện ở các câu hỏi cụ thể sau:

![alt text](cauhoi1.jpg)

![alt text](cauhoi2.jpg)

## 3. Vẽ 4 paths

| Path | Câu hỏi cần trả lời |
|---|---|
| Happy | Khi AI đúng và tự tin, mình thấy V-AI trả lời chi tiết và cung cấp thêm nhiều thông tin|
| Low-confidence | Khi AI không chắc, hệ thống không hỏi lại mà sẽ thông báo hệ thống không hỗ trợ yêu cầu này|
| Failure | Khi AI sai, user biết bằng cách đọc câu trả lời và tự nhận thấy câu trả lời của AI bị sai và không tìm thấy nơi để user cập nhật câu trả lời đúng cho AI|
| Correction | Khi user sửa, thì không được AI ghi nhận lại câu trả lời đúng|

![alt text](sualoi02.jpg)

## 4. Viết finding thành quyết định

```text
Khi user hỏi "mình muốn sử dụng dịch vụ xe khác của Vin được không",
AI hiểu như keyword thay vì nhận ra intent phrase quan trọng,
hậu quả là user không thể sử dụng xe khác ngoài trừ Vin.
Lỗi thuộc Promise + Intent + UX Recovery.
Nên sửa bằng Requirement + Fallback + Test Case: hỏi lại mục đích hoặc đưa 2-3 nhóm mục đích để chọn
```

## 5. Sketch as-is / to-be

**As-is:**
```mermaid
flowchart TD

    A["User hỏi:
    Mình muốn sử dụng dịch vụ xe khác của Vin được không?"]

    A --> B["Intent Detection"]

    B --> C["AI focus vào keyword:
    xe khác của Vin"]

    C --> D["Intent bị map sai:
    Product Listing Intent"]

    D --> E["AI trả lời:
    VF3 / VF5 / VF8 / VF9"]

    E --> F["User nhận ra:
    AI trả lời sai"]

    F --> G["Không có clarification
    Không có correction flow"]

    B -. "Điểm gãy #1:
    hiểu sai intent" .-> D

    D -. "Điểm gãy #2:
    không ask follow-up" .-> E

    G -. "Điểm gãy #3:
    không learning loop" .-> G
```


**To-be:**
```mermaid
flowchart TD

    A[User Question]
        --> B[Intent + Confidence]

    B --> C[High Confidence]
    B --> D[Low Confidence]
    B --> E[Wrong Answer]

    C --> F[Happy Path]
    F --> G[User Satisfied]

    D --> H[Clarification]
    H --> I[Ask Follow-up]

    E --> J[Recovery]
    J --> K[User Feedback]
    K --> L[Learning Loop]
    L --> M[Improved AI]

    classDef happy fill:#d4f8d4,stroke:#2e8b57,color:#000;
    classDef warning fill:#fff4cc,stroke:#e0a800,color:#000;
    classDef fail fill:#ffd6d6,stroke:#cc0000,color:#000;

    class C,F,G happy;
    class D,H,I warning;
    class E,J,K,L,M fail;
```
