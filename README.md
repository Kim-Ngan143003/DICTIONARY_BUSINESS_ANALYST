# Từ điển thuật ngữ Business Analysis

Trang web tra cứu song ngữ Anh – Việt cho hơn 1.000 thuật ngữ Business Analysis. Trang chạy tốt trên điện thoại: chỉ cần mở link, không phải cài gì.

🔗 **Mở trang:** `https://<tên-tài-khoản>.github.io/tu-dien-ba/`

## Nội dung

- **1.041 thuật ngữ**, chia thành 12 chương và 63 nhóm
- Mỗi thuật ngữ có nghĩa tiếng Việt, định nghĩa tiếng Anh, bản dịch tiếng Việt của định nghĩa và ký hiệu nguồn
- Các mảng: nền tảng nghề BA, yêu cầu, khai thác và phân tích, mô hình hóa (BPMN, UML), tài liệu, Agile/Scrum, kiểm thử, triển khai và vận hành, dữ liệu, dự án và chiến lược, kiến thức miền nghiệp vụ (y tế, ngân hàng, ERP, logistics, bán lẻ, bảo hiểm, sản xuất), và một chương riêng về ngân hàng

| Chương | Chủ đề |
|---|---|
| I | Nền tảng của nghề |
| II | Thuật ngữ về yêu cầu |
| III | Khai thác và phân tích |
| IV | Mô hình hóa |
| V | Tài liệu |
| VI | Agile |
| VII | Kiểm thử |
| VIII | Triển khai và vận hành |
| IX | Dữ liệu |
| X | Dự án và chiến lược |
| XI | Kiến thức miền nghiệp vụ |
| XII | Domain ngân hàng — chuyên sâu |

## Cách dùng

- **Tìm kiếm:** gõ tiếng Anh hoặc tiếng Việt. Gõ không dấu vẫn tìm được, ví dụ `so cai` ra *general ledger*. Nếu gõ có dấu, trang khớp đúng dấu nên kết quả sẽ gọn hơn.
- **Xem định nghĩa:** chạm vào một thuật ngữ để mở định nghĩa và xem thuật ngữ thuộc chương, nhóm nào.
- **Lọc:** chọn chương, chọn nguồn (BABOK, Scrum, ISTQB…), hoặc bấm chữ cái A–Z để xem theo vần.
- **Chép định nghĩa:** chép thuật ngữ, định nghĩa và nguồn để dán vào tài liệu.
- **Chia sẻ:** gửi link mở thẳng vào đúng thuật ngữ đó.
- **Dùng như ứng dụng:** mở trang trên điện thoại rồi chọn *Thêm vào Màn hình chính* (Safari: nút Chia sẻ; Chrome: menu ⋮).

Trang tự đổi sang nền tối khi điện thoại đang để chế độ tối.

## Ký hiệu nguồn

| Ký hiệu | Nguồn |
|---|---|
| BABOK | BABOK Guide v3 của IIBA |
| Scrum | Scrum Guide 2020 (Ken Schwaber, Jeff Sutherland) |
| ISTQB | Giáo trình ISTQB Certified Tester Foundation Level |
| OMG | Đặc tả BPMN 2.0 hoặc UML 2.5 của Object Management Group |
| ISO | Tiêu chuẩn ISO hoặc ISO/IEC/IEEE liên quan |
| TOGAF | Khung kiến trúc doanh nghiệp của The Open Group |
| HL7 | Chuẩn trao đổi dữ liệu y tế của HL7 International (HL7 v2, FHIR) |
| WHO | Bảng phân loại của Tổ chức Y tế Thế giới |
| ICC | Incoterms của Phòng Thương mại Quốc tế |
| GS1 | Bộ tiêu chuẩn định danh hàng hóa toàn cầu của GS1 |
| NHNN | Văn bản của Ngân hàng Nhà nước / pháp luật ngân hàng Việt Nam |
| Basel | Bộ khung của Ủy ban Basel về Giám sát Ngân hàng |
| PCI | PCI DSS của Hội đồng Tiêu chuẩn Bảo mật Ngành thẻ |
| — | Thuật ngữ thông dụng trong ngành, không thuộc một tiêu chuẩn cụ thể |

## Lưu ý khi trích dẫn

Định nghĩa trong từ điển được diễn đạt lại cho ngắn gọn, **không phải trích nguyên văn** tiêu chuẩn. Khi dùng cho mục đích học thuật hoặc tài liệu chính thức, hãy trích dẫn tài liệu gốc. Riêng các quy định của Việt Nam thay đổi khá nhanh, nên kiểm tra lại số hiệu văn bản trước khi trích.

## Cấu trúc repo

```
tu-dien-ba/
├── index.html   # toàn bộ trang web: giao diện, mã tìm kiếm và dữ liệu thuật ngữ
└── README.md
```

Trang chỉ gồm một file HTML tĩnh: không cần server, không cần cài thư viện, không cần build. Font chữ (Be Vietnam Pro, Source Serif 4) tải từ Google Fonts. Nếu không tải được font, trang tự dùng font có sẵn của máy.
