# Hướng dẫn sử dụng Veyra

Tài liệu này mô tả gói plugin Claude `veyra-1.3.2-claude.plugin` trong bản phát hành nháp chưa công bố `v1.3.2`. Tài liệu không khẳng định Veyra tương thích với ChatGPT.

## Veyra làm gì

Veyra tạo in-text citation hoặc footnote và mục reference từ liên kết nguồn, URL hoặc DOI. Hướng dẫn trong gói yêu cầu đối chiếu chi tiết thư mục với nguồn gốc và nêu rõ thông tin chưa xác minh được thay vì tự điền phần còn thiếu.

## Cách dùng

1. Gửi liên kết nguồn, DOI hoặc reference cần kiểm tra.
2. Nêu kiểu trích dẫn muốn dùng.
3. Yêu cầu Veyra tạo hoặc kiểm tra citation. Thông tin chưa xác minh được sẽ được đưa vào mục **“Cần bạn bổ sung”**, kèm thông tin còn thiếu.
4. Đối chiếu kết quả với nguồn gốc, RMIT Library Easy Cite nếu phù hợp, và yêu cầu của môn học.
5. Với từ 10 liên kết trở lên, tài liệu trong gói mô tả thêm chức năng xuất `.docx` có chữ nghiêng thật.

Các ví dụ trong README của gói:

- `Làm reference APA 7 cho các link này: …`
- `IEEE references for these links: …`
- `Check trích dẫn đoạn này giúp mình`

## Các kiểu trích dẫn

| Kiểu | Skill trong gói |
|---|---|
| RMIT Harvard | `rmit-harvard-reference` |
| APA 7th | `apa7-reference` |
| Chicago A (notes and bibliography) | `chicago-a-reference` |
| Chicago B (author-date) | `chicago-b-reference` |
| IEEE | `ieee-reference` |
| Vancouver | `vancouver-reference` |
| AGLC4 | `aglc4-reference` |

## Lưu ý

Định dạng đúng không đảm bảo nguồn đáng tin cậy hoặc mọi chi tiết citation đều chính xác. Hãy kiểm tra reference với nguồn gốc và hướng dẫn trích dẫn phù hợp. Tuân thủ quy định của trường về sử dụng AI và trung thực học thuật.

Gói hiện có là plugin Claude. Chưa có gói ChatGPT riêng được cung cấp hoặc xác minh.
