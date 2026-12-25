# Báo cáo kiểm tra dữ liệu

Nguồn: `916424740-NOTES-ĐỀ-NỘI-TRU-HOA-SINH-PNT-2024-PUARY-1.pdf` (15 trang, có lớp văn bản; không cần OCR).

## Đối chiếu số lượng

- Số câu đánh số trong PDF: **100** (01–100).
- Số mục trong dữ liệu website: **100 / 100**.
- Thứ tự ID: **đúng, liên tục 01–100**.
- Số mục đã xác minh đáp án: **0**.
- Số mục chưa xác minh đáp án: **100**.
- Số mục không có nội dung câu hỏi: **2** — 99, 100.
- Số mục có dưới 4 phương án trong PDF: **17** — 02, 05, 08, 19, 24, 32, 36, 46, 47, 77, 78, 80, 81, 86, 94, 99, 100. Đây là số phương án trích xuất được; không khẳng định mọi câu đều phải có đúng 4 lựa chọn.
- Số mục thuộc đoạn có ngữ cảnh ca bệnh/bảng dữ liệu thiếu hoặc không hiện trong văn bản PDF: **6** — 63–68.
- Số câu trùng khớp hoàn toàn theo phần thân câu hỏi: **0 nhóm**.
- Lỗi OCR: **không áp dụng**; PDF có văn bản trích xuất được.

## Trạng thái đáp án

Chỉ có một PDF và không có Answer Key riêng. Ký hiệu `@` được gắn sau mọi phương án, vì vậy không thể dùng để phân biệt đáp án đúng. Không câu nào được chấm đúng/sai và không có giải thích nào được tự tạo.

## Giới hạn cần lưu ý

Các câu 99–100 chỉ có số thứ tự, không có nội dung hoặc phương án trong PDF. Câu 63–68 có chỗ dựa vào dữ kiện hoặc bảng kết quả không xuất hiện trong phần văn bản trích xuất. Các mục này vẫn được giữ trong bộ dữ liệu và website với trạng thái cảnh báo. Những câu có 1–3 phương án phản ánh đúng số phương án thấy được trong PDF; cần đối chiếu bản trình bày gốc nếu muốn xác nhận có phương án bị thiếu.

## Tệp lưu vết

- `data/questions.json`: 100 mục có ID, nội dung, phương án, nguồn và trạng thái.
- `data/source-extracted.txt`: văn bản trích xuất theo thứ tự trang để tiện kiểm tra lại.

