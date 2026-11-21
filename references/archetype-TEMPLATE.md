# Khuôn file thể loại

Copy file này thành `references/archetype-<thể loại>.md` **sau khi** đã làm xong một game thuộc thể loại đó và đã đo được số.

Quy tắc điền:

- Chỉ điền số **đã thật sự đo trên game của bạn**. Số chưa đo thì để trống.
- Không chép số từ `numbers.md` sang đây. `numbers.md` là số của người khác; file này là số của bạn.
- Mỗi số ghi kèm điều kiện đo: thiết bị, bản engine, ngày.
- Đúng 6 mục dưới đây, không thêm mục.

---

# Thể loại: <tên>

**Đã đo trên:** <game nào> · <engine và bản> · <thiết bị> · <ngày>
**Kết quả kiểm lúc chốt:** <ví dụ: bot giỏi thắng 10/10, bot dở thua 10/10, p95 12,4 ms>

## 1. Controls

Động từ cốt lõi: <một động từ>

| Thao tác | Làm gì | Ghi chú |
|---|---|---|
| | | |

Người chơi mới hiểu động từ trong bao lâu: <đo bằng cách nào, kết quả>

## 2. Beat sheet

Nhịp của một lượt chơi, theo mốc thời gian.

| Mốc | Diễn ra gì |
|---|---|
| 0–<x> s | |
| | |

Các cách kết thúc: <đạt mục tiêu / hết giờ / bỏ cuộc / thua>

## 3. Tuning

Bảng hằng số đã chốt. Mỗi dòng là một giá trị trong file hằng số (`SKILL.md` §4).

| Tên | Giá trị | Dưới ngưỡng này thì hỏng vì | Trên ngưỡng này thì hỏng vì |
|---|---|---|---|
| | | | |

Nhật ký tinh chỉnh (giữ lại, đừng xóa):

| Ngày | Giá trị | Cũ → Mới | Lý do | Kết quả đo |
|---|---|---|---|---|
| | | | | |

## 4. QA bot

- Bot giỏi: nhịp <x> s · điều kiện thắng <...> · kết quả <n/n>
- Bot dở: nhịp <x> s · phải thua sát nút ở <...> · kết quả <n/n>
- Script chạy thử đường đi: <có / không áp dụng> · bắt được lỗi gì
- Cờ ảnh đã bật: <danh sách>
- Việc phải người chơi (nhóm D): <danh sách câu hỏi cụ thể>

## 5. Asset map

| Asset | Kích thước | Định dạng | Nguồn (sinh ra, tải về, tự làm) |
|---|---|---|---|
| | | | |

Placeholder đã dùng ở bản đầu: <những gì>

## 6. Mistakes seen

Lỗi thật đã gặp, một dòng mỗi lỗi, ghi ngay khi gặp. Mục này là phần giá trị nhất của file; đừng để trống khi đã gặp lỗi.

| Lỗi | Dấu hiệu nhận ra | Cách sửa |
|---|---|---|
| | | |
