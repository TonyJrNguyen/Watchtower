# Góp ý của khách — 18/11/2026 (sheet tab 12.17)

> Bản chính là tiếng Anh: [`2026-11-18-client-feedback.md`](2026-11-18-client-feedback.md).
> Sửa bản này thì sửa bản kia cho khớp. "Role" trong lời khách là *vị trí*
> (PRD §3.3).

Trạng thái: **đã chốt một phần.** Mục 1, 5 và 6 được đưa vào PRD v1.21 đúng
như khách đề nghị, Tony đồng ý ngày 30/11 (phần 0). Mục 2 là góp ý mà v1.20
đã giải quyết. Mục 3 và 4 nói tới các clip khách gửi qua Messenger và vẫn còn
mở (phần 2).

Nguồn: sheet chung *FEEDBACK-WATCHTOWER*, tab *12.17*. Mọi mục do đầu mối của
khách (huyhoang.tran0703) viết. Sheet được sửa lần cuối ngày 18/11, nên tab
được ghi theo ngày đó.

---

## 0. Quyết định (đã đưa vào PRD v1.21)

| # | Chủ đề | Quyết định | Nguồn | PRD |
|---|---|---|---|---|
| J1 | Lối tắt trong panel | Bỏ nút **Tất cả**. *+ Ca đăng ký* và *Bỏ hết* giữ nguyên chỗ, khoảng giữa để trống (mục 1) | Khách, Tony (đồng ý) | FR-O43 |
| J2 | Vị trí thường đảm nhiệm trong panel | Panel không còn liệt kê vị trí thường đảm nhiệm, nên ngắn hơn và đỡ phải cuộn. Danh sách nhân viên, form nhân viên và Thêm vẫn hiện, và chip vị trí trong panel vẫn đánh dấu vị trí chưa có kinh nghiệm (mục 5) | Khách, Tony (đồng ý) | FR-O43, FR-A12 |
| J3 | Giờ đăng ký trên chip | Chip đã đăng ký, chưa xếp không còn ghi giờ lưu đăng ký lần đầu, và công tắc **Giờ đăng ký** bỏ khỏi thanh công cụ của lịch. Thứ tự và giờ đăng ký vẫn có khi di chuột lên chip, trong panel và trong thứ tự của danh sách Thêm (mục 6) | Khách, Tony (đồng ý) | FR-S23, FR-O42 |

Không mục nào được thêm vào danh sách chờ xác nhận.

---

## 1. Góp ý gốc

| # | Người viết | Nội dung |
|---|---|---|
| 1 | Khách | Có thể lược bỏ nút "Tất cả" được không vì nút này hầu như không cần dùng đến -> bỏ để không gian thoáng hơn. Giữ nguyên vị trí của "ca đăng ký" và "bỏ hết", để khoảng giữa trống. |
| 2 | Khách | Feedback về assign vị trí trong clip bên mess anh đã gửi. |
| 3 | Khách | Feedback về highlight nhân sự đã được xếp vào lịch trong clip anh gửi + bỏ dấu tick được không. |
| 4 | Khách | Feedback về bộ lọc trong clip anh gửi. |
| 5 | Khách | Cụm "vị trí thường đảm nhiệm" có thể bỏ cho gọn panel, panel dài quá phải kéo lên kéo xuống làm thao tác bị gián đoạn. |
| 6 | Khách | Nút "Giờ đăng ký" không cần mặc định hiển thị. Vì trong panel khi bấm vào tên nhân viên đã có. Có thể loại bỏ luôn ở màn hình chính. Khi nào cần xem thông tin của nhân sự nào thì bấm vào nhân sự đó là được. |

---

## 2. Phân tích

**Mục 1 (J1).** Chỗ của *Tất cả* được để trống như khách muốn, nên hai nút
còn lại không xê dịch và tay quen chỗ cũ vẫn bấm đúng.

**Mục 5 (J2).** Chỉ bỏ phần liệt kê trong panel. Vị trí thường đảm nhiệm vẫn
là kinh nghiệm của nhân viên: cảnh báo ngoài kinh nghiệm (FR-O32), dấu "!"
trên chip vị trí trong panel và bộ lọc kinh nghiệm vẫn đọc nó như trước.

**Mục 6 (J3).** Khách đưa hai cách: tắt sẵn, hoặc bỏ hẳn. Bản này theo cách
thứ hai, cách khách nghiêng về ("có thể loại bỏ luôn ở màn hình chính"). Khi
di chuột lên chip vốn đã thấy thứ tự và giờ lưu đầu tiên, nên trên máy tính
không mất gì; trên màn hình cảm ứng thì panel có đủ. Nếu khách muốn giữ công
tắc, tắt sẵn, thì có thể đưa lại.

**Mục 2 (v1.20 đã giải quyết).** Tony xác nhận ngày 30/11 đây là góp ý mà
v1.20 đã giải quyết ngày 20/11: bấm chip vị trí là gán luôn.

**Mục 3 và 4 (còn mở).** Mỗi mục trỏ tới một clip không có trong sheet, nên
chưa viết được cho tới khi Tony tả lại. Câu hỏi bỏ dấu tick ở
mục 3 chạm tới mô hình của panel: ô tick là lịch của ngày sau khi Lưu
(ADR 0031), nên bỏ tick thì cần một cách khác để thấy và đổi người đó làm ca
nào.
