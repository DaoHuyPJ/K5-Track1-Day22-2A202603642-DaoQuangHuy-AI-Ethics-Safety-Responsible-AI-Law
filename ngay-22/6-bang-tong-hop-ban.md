# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 1
- Thành viên và ngành: Đào Quang Huy — Mobility / autonomous driving; Vũ Văn Chủ — Y tế / symptom checker / health assistant

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Mobility / autonomous driving (Đào Quang Huy) | Cao: AI trực tiếp lái, phanh trong thời gian thực; hậu quả là tính mạng, không đảo ngược; người đi đường không biết và không phản đối được | Injury (tử vong, thương tích) · Accountability gap (Uber Tempe 2018, Tesla Autopilot EA22-002, Cruise SF 2023) | Safety system và UX giám sát tài xế (có căn cứ NTSB, NHTSA ở case Uber và Tesla); Model (có căn cứ ở case Uber); Safety system ở case Cruise là giả thuyết | Rất cao: duyệt độc lập trước triển khai; tài xế / người giám sát được giám sát mức chú ý và có quyền giành lái; trung tâm điều hành từ xa cho xe không người lái; điều tra dữ liệu sau sự cố |
| Y tế / symptom checker / health assistant (Vũ Văn Chủ) | Cao: điểm hoặc cảnh báo AI ảnh hưởng phát hiện bệnh, quyết định điều trị và phân bổ hỗ trợ; sai sót có thể ảnh hưởng sức khỏe, tính mạng, cơ hội chăm sóc | Nguy cơ injury và opportunity loss (Epic Sepsis Model); thiên lệch phân bổ chăm sóc (Obermeyer); chưa có bằng chứng tổn hại cơ thể do AI trong hai nghiên cứu này | Epic: Model là giả thuyết, chưa xác định lớp khởi phát · Obermeyer: mục tiêu dự đoán chi phí làm đại diện cho nhu cầu là cơ chế nghiên cứu xác định; xếp vào lớp Model là phân tích của Chủ | Rất cao: bác sĩ hoặc điều dưỡng xem xét lâm sàng trước quyết định, có quyền bỏ qua AI; kiểm định độc lập tại cơ sở và theo nhóm bệnh nhân trước và sau triển khai; theo dõi, sửa hoặc dừng khi phát hiện lỗi |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai ngành đều high stakes ở mức Cao vì cùng chạm tới sức khỏe và tính mạng; chưa đủ dữ liệu để xếp hạng chắc chắn ngành nào cao hơn. Khác biệt: ở Mobility AI trực tiếp hành động trong vài giây và tác hại đã xảy ra (tử vong); ở Y tế AI chủ yếu cảnh báo, gợi ý cho nhân viên y tế và tác hại trong hai nghiên cứu là nguy cơ | Uber Tempe 2018 (Huy — Mobility) · Epic Sepsis Model (Chủ — Y tế) |
| Harm nào hay lặp lại? | Injury lặp lại ở cả hai ngành: đã xảy ra ở Mobility, là nguy cơ ở Y tế. Ngoài ra mỗi ngành có harm riêng: accountability gap ở Mobility, opportunity loss / bất công trong cơ hội chăm sóc ở Y tế | Tesla Autopilot EA22-002 (Huy — Mobility) · Epic Sepsis Model, Obermeyer (Chủ — Y tế) |
| Layer nào hay bắt đầu lỗi? | Không chỉ ở Model. Mobility: lỗi có căn cứ ở Safety system và UX giám sát người dùng. Y tế: lỗi nằm ở việc chọn mục tiêu dự đoán và dữ liệu (Obermeyer, xếp vào Model là phân tích của Chủ); Epic chưa đủ dữ liệu xác định lớp. Kết luận chung của bàn còn một phần là giả thuyết vì nhiều case không công bố kiến trúc hệ thống | Uber Tempe 2018, Tesla EA22-002 (Huy — Mobility) · Obermeyer (Chủ — Y tế) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Cả hai cần mức Rất cao, nhưng kiểu khác nhau. Mobility cần guardrail tự động và chuyển cho người kịp thời (trong vài giây), cùng báo cáo sự cố trung thực, vì con người khó can thiệp kịp. Y tế cần nhân viên y tế kiểm tra độc lập ngay cả khi AI không cảnh báo, và kiểm định tại cơ sở, theo nhóm bệnh nhân trước khi triển khai | Cruise SF 2023 (Huy — Mobility) · Epic Sepsis Model (Chủ — Y tế) |
