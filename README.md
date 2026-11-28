# Game Feel Skill

Skill cho trợ lý AI giúp quy chuẩn hóa **cảm giác chơi (game feel)** thành các chỉ số đo lường cụ thể trước khi sửa code, đồng thời tự động hóa quy trình kiểm thử bằng máy (bot chơi, kiểm ảnh, ngân sách mili-giây).

Dùng khi dựng gameplay mới hoặc tinh chỉnh gameplay đang có, đặc biệt khi cảm thấy game chơi "chưa đã", "sai sai" hoặc thiếu cảm giác lực nhưng chưa rõ nguyên nhân kỹ thuật.

---

## Mục tiêu và ranh giới

Skill này trả lời hai câu hỏi cốt lõi:
1. **Game chơi có đúng cảm giác mong muốn không?**
2. **Làm sao để biết được điều đó bằng bằng chứng thực tế thay vì cảm tính?**

### Ranh giới với các skill khác
- **`blueprint`**: Đặt cổng kiểm soát giai đoạn sản xuất (màn chơi cần có, luồng người chơi, điều kiện lên bản alpha/beta). `blueprint` đặt đầu bài, `game-feel` cung cấp phương pháp và số đo để vượt qua các cổng kiểm soát đó.
- **Skill về UI (nếu có)**: Chịu trách nhiệm về bố cục không gian, căn gióng và thẩm mỹ giao diện. Không can thiệp vào cảm giác va chạm và gameplay.
- **`plan-tracker`**: Quản trị danh sách công việc trong `PLAN.md`.

---

## 7 quy tắc cứng

1. **Không có số thì không sửa:** Mỗi lần muốn chỉnh cảm giác chơi, phải ghi rõ giá trị hiện tại và giá trị đích trước khi đụng vào code. *"Cho cú đánh nặng tay hơn"* không phải là mục tiêu; *"Tăng hit-stop từ 0 lên 50 ms"* mới là mục tiêu.
2. **Không bịa số:** Mọi con số lấy từ tài liệu tham chiếu phải giữ nguyên nhãn nguồn (`[đã kiểm]`, `[tham khảo]`, `[suy luận]`, `[chưa có nguồn]`). Nếu chưa có nguồn thì thừa nhận là đang ước lượng và ghi chú rõ ràng.
3. **Lệnh chạy xong không phải bằng chứng:** Chỉ kết luận khi có bằng chứng chạy thật qua giao thức xác minh 6 điểm. Tuyệt đối không kết luận *"đã hoạt động tốt"* chỉ vì lệnh không báo lỗi console.
4. **Cảm giác là phán quyết của người chơi:** Máy chỉ kiểm tra được tính đúng đắn kỹ thuật (vượt qua màn, không tụt khung hình, đúng ngân sách thời gian). Trải nghiệm "vui" hay "đã tay" do con người tự trải nghiệm và quyết định.
5. **Một giá trị một chỗ:** Mọi hằng số gameplay nằm trong file số liệu của dự án, mỗi giá trị đúng một chỗ. Không rải rác giá trị ma thuật (magic numbers) vào nhiều file logic.
6. **Mỗi vòng chỉ đổi một thứ:** Thay đổi hai thông số cùng lúc sẽ không thể xác định thông số nào đem lại cải thiện. Chênh lệch đo lường dưới 5% so với lần trước được tính là nhiễu, không phải là tiến bộ.
7. **Không nới lỏng điều kiện kiểm thử:** Tuyệt đối không tự ý sửa, nới hoặc bỏ qua điều kiện pass/fail đã cam kết để "chữa cháy" cho bài kiểm tra qua được.

---

## Cấu trúc thư mục

```
.
├── .claude-plugin/marketplace.json   # Khai báo marketplace `gamefeel`
├── README.md                         # Tài liệu hướng dẫn sử dụng (bản tiếng Việt)
├── LICENSE                           # Giấy phép MIT
└── game-feel/                        # Plugin
    ├── .claude-plugin/plugin.json    # Tên và version của plugin
    └── skills/game-feel/
        ├── SKILL.md                  # Hướng dẫn quy trình vận hành chính
        ├── SOURCES.md                # Nguồn trích dẫn, khảo sát và độ tin cậy của số liệu
        └── references/
            ├── numbers.md            # Bảng số khởi điểm cho 8 nhóm (nhảy, juice, hoạt ảnh, hiệu năng, âm thanh...)
            ├── balance.md            # Cân bằng game: đòn bẩy an toàn, lệch đường cong, thử nghiệm kinh tế và biên độ
            ├── playtest.md           # Kiểm thử: bot giỏi/dở, kiểm tra khung hình bằng số, quan sát người dùng
            └── archetype-TEMPLATE.md # Khung mẫu chốt thông số sau khi đo đạc trên game thực tế
```

---

## Chi tiết các tài liệu tham chiếu

- **[SKILL.md](game-feel/skills/game-feel/SKILL.md)**: Định nghĩa quy trình 6 bước từ chốt động từ cốt lõi, lập mục tiêu số đo, chuẩn bị môi trường chạy thử, gom hằng số tập trung, đến giao thức xác minh 6 điểm và luật cắt lỗ.
- **[references/numbers.md](game-feel/skills/game-feel/references/numbers.md)**: Tra cứu nhanh khi cần đặt hoặc chỉnh **một giá trị cụ thể** (thời gian coyote time, jump buffer, hit-stop, camera shake, âm lượng LUFS, độ trễ input, FPS mục tiêu...).
- **[references/balance.md](game-feel/skills/game-feel/references/balance.md)**: Tra cứu khi rà soát **toàn bộ hệ thống game** (độ khó theo thời gian, kiểm tra chiến lược thống trị, mô phỏng dòng tài nguyên nguồn/bể chứa, kiểm tra biên độ công thức sát thương).
- **[references/playtest.md](game-feel/skills/game-feel/references/playtest.md)**: Hướng dẫn dựng bot QA tự chơi (bot giỏi phản xạ nhanh vs bot vụng phản xạ chậm), thiết lập kiểm tra hình ảnh bằng ngưỡng số, quan sát người chơi trong im lặng và biểu mẫu báo cáo kết quả.
- **[references/archetype-TEMPLATE.md](game-feel/skills/game-feel/references/archetype-TEMPLATE.md)**: Mẫu hồ sơ đóng gói archetype sau khi đã đo đạc chính xác trên game thật của dự án.
- **[SOURCES.md](game-feel/skills/game-feel/SOURCES.md)**: Bản ghi nguồn gốc trích dẫn, phân loại giấy phép và mức độ kiểm chứng thực tế của các số liệu.

---

## Hướng dẫn cài đặt và sử dụng

### 1. Claude Code
Repo này là một marketplace chứa plugin `game-feel`:
```
/plugin marketplace add sefxvn16/game-feel
/plugin install game-feel@gamefeel
```
Bật/tắt bằng `/plugin`. Plugin không có hook và không phụ thuộc plugin nào khác.

### 2. Claude Desktop / Giao diện Web
1. Tải repository này về máy.
2. Nén thư mục `game-feel/skills/game-feel` thành file `game-feel.zip` (thư mục `game-feel` chứa `SKILL.md` nằm ở cấp cao nhất trong file zip).
3. Trong Claude, chọn **Customize** → **Skills** → nhấn **+** (**Create skill**) → chọn **Upload a skill** và tải file `game-feel.zip` lên.

### 3. Google Antigravity & các AI Agent khác
Chép thư mục `game-feel/skills/game-feel` vào đường dẫn kỹ năng cấu hình của bạn (ví dụ: `~/.gemini/config/skills/game-feel` hoặc `.agent/skills/game-feel`).

---

## Ví dụ kích hoạt trong lúc làm việc

Bạn có thể kích hoạt skill bằng cách nhắc tới cảm giác chơi hoặc gọi trực tiếp:

> *"Nhân vật nhảy đang có cảm giác bị bay và trôi, hãy dùng skill game-feel rà soát lại thông số trọng lực, thời gian đạt đỉnh và rơi nhanh."*

> *"Dựng kịch bản bot chơi giỏi và bot chơi dở theo `playtest.md` để kiểm tra độ khó của màn 3."*

> *"Rà lại hệ thống kinh tế trong game xem có nguy cơ vỡ bể tài nguyên vô hạn không theo `balance.md`."*

---

## Giới thiệu & Tác giả

Được phát triển và duy trì bởi **[Seafox (sefxvn16)](https://github.com/sefxvn16)**.

## Giấy phép

Phát hành theo giấy phép mã nguồn mở **[MIT](LICENSE)**. Bản quyền © 2026 Seafox (sefxvn16).
