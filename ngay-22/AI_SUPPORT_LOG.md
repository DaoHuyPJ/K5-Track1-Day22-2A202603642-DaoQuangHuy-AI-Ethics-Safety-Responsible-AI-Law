# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn ngành và gợi ý case | Claude (Claude Code) gợi ý ngành Mobility và 3 sự cố: Uber ATG Tempe 2018, Tesla Autopilot EA22-002, Cruise San Francisco 2023 | Đồng ý chọn ngành; kiểm tra 3 sự cố là 3 sự kiện khác nhau, cùng ngành | Cả 3 đều có báo cáo chính thức hoặc bài báo có thật (NTSB, NHTSA, California DMV, TechCrunch, CBS) |
| Đọc và trích số liệu từ nguồn gốc | Tải và trích văn bản từ PDF báo cáo NTSB HAR-19/03, ODI Resume EA22-002 và hồ sơ thu hồi 23V-838; đọc bài TechCrunch, CBS, trang DMV | Mở lại từng đường dẫn, dò từng con số ở mục 5 trong nguồn | Một số con số AI nhớ sẵn nhưng nguồn đã đọc không có (tốc độ 7 mph và số xe thu hồi của Cruise; con số "34%" chỉ được giữ sau khi thấy trong PDF NTSB) nên đã bỏ hoặc chỉ giữ khi thấy trong nguồn. Trang DOJ và NHTSA chặn truy cập tự động nên dùng bài TechCrunch, CBS dẫn lại |
| Soạn Snapshot, Brief Case, Harm Map | Soạn bản nháp các bảng | Đọc lại, chỉnh lý lẽ ở phần "Nhận định của tôi" và mức Severity, Scale, Probability, Frequency | Trường không có số liệu ghi "Chưa đủ dữ liệu để đánh giá"; layer không được nguồn xác nhận (case Cruise) ghi là giả thuyết |
| Bảng tổng hợp của bàn | Điền dòng ngành Mobility từ bài cá nhân | Bổ sung dòng của các thành viên khác và kết luận phần B sau buổi thảo luận | Chép đúng kết quả cả bàn đã chốt |
